# Version 6
- [x] Read the complete original brief and continuation; preserve Versions 1–5.
- [x] Implement historical portfolio engine, calendar/alignment, validated API and deterministic backend tests.
- [x] Add the minimal Ukrainian backtest form and separate real results, with frontend tests.
- [x] Verify browser flow, document methodology and exact test/live results, commit Version 6; do not start Version 7.

# Deployed backend connection
- [x] Configure the public frontend backend URL using the existing central API client.
- [x] Set the known Lovable preview origin in the Render Blueprint.
- [ ] Apply FRONTEND_ORIGINS to the existing Render service (requires Render environment settings access).
- [ ] Add the published frontend origin to FRONTEND_ORIGINS (blocked until a published URL exists).

# Version 7 — transfer to new Lovable project
- [ ] Set FRONTEND_ORIGINS on the Render service to this project's preview origin (backend currently rejects it — blocking; needs Render access).

# Version 8 — risk & drawdown
- [x] Backend risk module (volatility, max drawdown with dates/recovery, Sharpe, Sortino, drawdown series) with tests.
- [x] Frontend risk block and drawdown chart; tolerates backends without risk data.
- [ ] Redeploy the Render backend so the live app returns risk metrics (needs Render access).
