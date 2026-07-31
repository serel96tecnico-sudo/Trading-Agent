# Trading Agent

A swing-trading research agent that runs a daily multi-agent AI pipeline over a
custom stock watchlist: fundamental screening, technical analysis, news
sentiment, and risk-managed position sizing, producing ranked long/short trade
recommendations with full risk parameters (entry, stop, targets).

Built on the [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview),
using Claude for the qualitative judgment calls (pattern detection, sentiment,
prioritization) and plain Python/pandas for the deterministic parts (indicators,
position sizing, risk gates).

## Pipeline

```
MarketScanner → FundamentalAnalyst → TechnicalAnalyst → NewsSentimentAnalyst → RiskManager → ReportWriter
```

Each stage is a separate agent (see [agents/](agents/)) feeding a shared,
serializable candidate object (see [models/schemas.py](models/schemas.py))
through to the next. Market data comes from Alpaca Markets (primary) and
yfinance (fallback / VIX). See [agents/orchestrator.py](agents/orchestrator.py)
for the orchestration logic and [CLAUDE.md](CLAUDE.md) for a fuller
architecture tour.

## Risk management

Position sizing and portfolio-level risk gates (regime-based exposure caps,
per-sub-theme concentration limits, VIX-scaled per-trade risk, an aggregate
portfolio risk cap, and a few narrower guards — earnings-proximity blocks,
re-entry cooldowns, a bullish-catalyst veto on shorts) live in
[utils/risk_policy.py](utils/risk_policy.py) and
[agents/risk_manager.py](agents/risk_manager.py). These are wired into the
orchestrator and are the main defense against correlated blow-ups and
overtrading.

## Getting started

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in your own keys
python main.py --dry-run       # data pipeline only, no Claude calls
python main.py --test          # end-to-end with mocked market data
python main.py --session morning
```

### Required environment variables

See `.env.example` for the full list. At minimum you'll need an
`ANTHROPIC_API_KEY` and Alpaca Markets API credentials. Telegram delivery is
optional.

## Testing

```bash
python -m pytest tests/ -v
```

## What's not included

This repo ships the engine, not the operator's live state: no portfolio
balances, no trade history, no watchlist, no tuned risk parameters. Those
live in a gitignored `contex/` directory and a local `.env` — see
`config.py` and `utils/context_manager.py` for how that state is read and
written. Bring your own.

## Disclaimer

This is a research/automation tool, not financial advice. It executes no
trades on its own — it produces recommendations for a human to review. Use
at your own risk.

## License

MIT — see [LICENSE](LICENSE).
