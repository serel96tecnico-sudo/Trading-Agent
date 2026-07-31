# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Operator-local state (not in this repo)

The live operator context — portfolio balances, trade history, watchlist,
day-to-day working notes, and the tuned risk-policy parameters — lives in a
gitignored `contex/` directory and a local `docs/estrategia_riesgo.md` that
each deployment maintains for itself. None of that is checked in here; this
repo is the engine, not one operator's live state. See "What's not included"
in [README.md](README.md).

## Strategy & risk policy (READ FIRST for any change to scoring/sizing/exposure)

`PORTFOLIO_VALUE` is computed dynamically from broker balances at
`config._compute_portfolio_value()` each run — see `contex/portfolio.json`
(gitignored, operator-supplied) for the expected shape. The risk policy is a
layered set of gates, wired into the orchestrator, that a change to
scoring/sizing/exposure should go through rather than bypass:

- **R1** — dynamic high-beta exposure cap by market regime.
- **R2** — per-sub-theme concentration limit, to avoid correlated blow-ups
  from names in the same trade (tier/sub-theme taxonomy in
  `utils/risk_policy.py`, an editable seed — review it periodically).
- **R3** — per-trade risk sized inversely to VIX (roughly 1–3% of
  portfolio), via `risk_pct_for_regime()`.
- **R4** — short-specific gates in `orchestrator._merge_and_rank`.
- **R5** — entry quality: longs weaker than a threshold above EMA9 use a
  stop-entry instead of a market order (`risk_manager.py`, calibrated by
  `backtest_entry_quality.py`).
- **R6** — aggregate portfolio risk cap across all open positions
  (`open_position_risk()`), the main brake on correlated clusters.
- **R7** — re-entry cooldown: a ticker that closed at a loss recently is
  demoted to WATCH in the same direction (`recent_loss_cooldown()`) — a
  prototype whose window/threshold are pending calibration.
- **R8** — bullish-catalyst guard for shorts: a short is demoted to WATCH
  when the sentiment analyst flags a recent bullish catalyst above a
  sentiment threshold (`short_bullish_catalyst_guard()`), applied ahead of
  the other R4 short guards.

R1/R2/R3/R6 parameters live in `config.py` §4 and rule logic in
`utils/risk_policy.py`, applied in `risk_manager.py` (R3/R5 sizing) and
`orchestrator._apply_exposure_caps` / `_apply_recent_loss_cooldown` (R1/R2/R6/R7
demotion to WATCH). Tests in `tests/test_risk_policy.py`,
`tests/test_entry_quality.py`, and `tests/test_earnings_parsing.py`. Do not
silently override these — they encode operator risk decisions, not model
defaults.

## What this project does

A swing trading agent that runs a daily multi-agent AI pipeline over a custom
stock watchlist, performs fundamental and technical analysis, assesses news
sentiment, and generates ranked trade recommendations (long and short) with
full risk parameters. Results are delivered via text/JSON reports and
optionally via Telegram.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run the full morning pipeline immediately
python main.py --session morning

# Run the evening pipeline
python main.py --session evening

# Skip Claude API calls (test data pipeline only)
python main.py --dry-run

# Run end-to-end test (real Claude API, mocked market data)
python main.py --test

# Run all tests
python -m pytest tests/ -v

# Run a single test file
python -m pytest tests/test_indicators.py -v

# Start TradingView webhook server (requires ngrok to expose publicly)
python main.py --webhook

# Install Windows Task Scheduler tasks (morning + evening, weekdays)
# Must run as Administrator
python main.py --setup-scheduler

# Run on schedule (blocking loop, alternative to Task Scheduler)
python main.py --schedule
```

## Environment variables (.env)

See `.env.example` for the full list and format.

## Architecture

The pipeline runs sequentially through 6 agents, each feeding the next:

```
MarketScanner → FundamentalAnalyst → TechnicalAnalyst → NewsSentimentAnalyst → RiskManager → ReportWriter
```

**[agents/orchestrator.py](agents/orchestrator.py)** — `TradingOrchestrator.run_daily_pipeline()` drives the whole flow. Each phase is wrapped in a try/except so a failure in one phase doesn't abort the run (except scan, which is fatal). The composite score is computed in `_merge_and_rank()` using weights from `config.py:SCORE_WEIGHTS` (scan 15%, fundamental 15%, TA 35%, sentiment 15%, risk 20%).

**[agents/base_agent.py](agents/base_agent.py)** — All agents extend `BaseAgent`. Key methods:
- `_call_claude()` — raw text call with retry/backoff for rate limits and overload
- `_call_claude_json()` — JSON call with 3-attempt retry and markdown fence stripping
- System prompts use `cache_control: ephemeral` for prompt caching

**[agents/market_scanner.py](agents/market_scanner.py)** — Downloads quotes for the full universe in batches of 50, applies price/volume filters, scores candidates by momentum signals, then asks Claude to prioritize the top candidates (accounting for current portfolio sector exposure).

**[agents/fundamental_analyst.py](agents/fundamental_analyst.py)** — First filter and discovery phase. Fetches fundamental data from Finviz (earnings date, short float, analyst recommendations, insider/institutional transactions, target price, leverage). Blocks candidates with earnings too close. Scores 0–10 and also runs a Finviz screener to discover new candidates not in the watchlist.

**[agents/technical_analyst.py](agents/technical_analyst.py)** — Fetches OHLCV per ticker, runs Python-computed indicators, then asks Claude for pattern detection and a ta_score. For long setups, the final score averages Python score and Claude score; for short setups, Claude score is used directly.

**[agents/risk_manager.py](agents/risk_manager.py)** — Calculates position sizing, stop-loss via ATR multiplier, and profit targets. Enforces a minimum risk/reward ratio.

**[data/market_data.py](data/market_data.py)** — `MarketDataFetcher` handles all market data. Alpaca Markets API is the primary source (batch quotes, OHLCV, crypto); yfinance is the fallback and is used for ^VIX. Ticker universe: if `contex/watchlist.json` exists with a `tickers` array, it's used exclusively; otherwise falls back to a scraped index universe cached in `contex/`. `StockBarsRequest` calls should pass `adjustment=Adjustment.ALL` — without it, splits within the lookback window corrupt every derived indicator (EMAs, high_52w, Bollinger, support/resistance).

**[data/indicators.py](data/indicators.py)** — Pure pandas/numpy computation of RSI, MACD, EMAs, Bollinger Bands, ATR, ADX, support/resistance levels, and a Python-only TA score.

**[utils/context_manager.py](utils/context_manager.py)** — Reads/writes JSON state files in `contex/`. Uses atomic writes (write to `.tmp`, then `os.replace`). Key files (all operator-local, gitignored):
- `contex/portfolio.json` — current holdings; scanner uses this to avoid sector concentration
- `contex/daily_state_YYYY-MM-DD[_evening].json` — persisted pipeline output used as context for the next run
- `contex/watchlist.json` — optional custom ticker universe override

**[models/schemas.py](models/schemas.py)** — All data structures are `@dataclass` with `to_dict()` / `from_dict()` for JSON serialization. The scoring chain: `ScanCandidate.initial_score` → `TAResult.ta_score` → `SentimentResult.sentiment_score_normalized` → `RiskResult.risk_score` → `FinalCandidate.composite_score`.

**[webhook_server.py](webhook_server.py)** — Flask server that receives TradingView alerts (`POST /webhook`) and runs a single-ticker pipeline in a background thread. Deduplicates concurrent alerts for the same ticker.

## Scoring thresholds

| composite_score | recommendation |
|---|---|
| ≥ 7.5 | STRONG BUY |
| ≥ 6.0 | BUY |
| < 6.0 | WATCH |

## Output files

Reports are written to `output/report_YYYY-MM-DD[_evening].{txt,json}`. Logs go to `output/logs/trading_agent.log`. Old state files are cleaned up after 30 days.

## Broker context (embedded in scanner prompt)

The scanner system prompt is written for a two-broker setup: one long-only broker and one long+short broker, with short candidates only routed to the broker that supports them. This context lives in `agents/market_scanner.py:SCANNER_SYSTEM` and is meant to be adapted to your own brokerage setup.
