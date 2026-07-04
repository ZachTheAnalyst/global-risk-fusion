# Global Risk Fusion

An open-source intelligence & macroeconomic risk pipeline — ingests 
macro/geopolitical event data, applies quantitative risk modeling 
(historical simulation VaR, indicator-based forecasting), and outputs 
an LLM-generated intelligence-style briefing.

**Status:** Phase 0 — Setup

## Project Structure
- `/sql` — schema DDL
- `/ingestion` — one script per data source (World Bank, IMF, EIA, ACLED/GDELT)
- `/analysis` — VaR model, indicator matrix, anomaly detection
- `docker-compose.yml` — local Postgres

## Setup
1. Copy `.env.example` to `.env` and fill in your DB password
2. `docker compose up -d`
3. Run schema: `psql -h localhost -U grf_admin -d global_risk_fusion -f sql/schema.sql`

## Decisions & Dead Ends
_(Update this as you go — this is the section that makes the repo 
worth reading, not just running.)_

## Data Sources
| Source | Auth | Status |
|---|---|---|
| World Bank | None | Not started |
| IMF | None | Not started |
| EIA | Free key | Not started |
| ACLED | Approval required | Applied — pending |
