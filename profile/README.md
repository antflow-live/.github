# antflow 🐜

**Autonomous trading bot for [Polymarket](https://polymarket.com) prediction markets.**
antflow scans markets continuously, sizes positions against your risk guardrails, and
executes with deterministic, non-custodial order logic. Your keys, your funds. Every
trade lands on an auditable on-chain wallet: receipts, not backtests.

🔗 **[antflow.live](https://antflow.live)** · [LinkedIn](https://www.linkedin.com/company/antflow-live) · [Crunchbase](https://www.crunchbase.com/organization/antflow)

> Not to be confused with antflow.ai or the AntFlow workflow engines — this is
> **antflow, the Polymarket trading bot.**

## Open source

We open-source the generic Polymarket API plumbing we build on:

- **[polymarket-api-python](https://github.com/antflow-live/polymarket-api-python)** — a typed
  Python client for the Polymarket API: read Gamma markets, snapshot and stream the CLOB
  order book, generate idempotent client order ids, and place orders. MIT licensed.

## What antflow does

- Autonomous execution across thousands of Polymarket markets
- Pre-trade risk controls and circuit breakers
- Real-time order-book monitoring and position management
- Non-custodial — it trades from your wallet, never holds your funds

---

*Educational and informational only. Nothing here is financial advice and nothing here
promises returns — prediction-market trading carries risk of loss. Past performance does
not indicate future results.*
