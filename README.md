# Portfolio Tracker

A personal investment analytics app that knows what you own, fetches prices, keeps an auditable record of every trade, and shows real profit and loss.

Status: setup complete (Project 1, milestones 1.1–1.6 not started).

## Run locally

```bash
cp .env.example .env
docker compose up -d
```

PostgreSQL is then available on `localhost:5432`. Connect with DBeaver using the values in `.env`.

## Stack

Python 3.12+, pandas, PostgreSQL 16, Docker Compose. Project 1 will add psycopg, pytest, Streamlit and yfinance/Frankfurter as each milestone needs them.

## Roadmap

- [x] Setup: Git, uv, Docker, DBeaver, requirements
- [ ] 1.1 Ledger schema
- [ ] 1.2 CSV import and validation
- [ ] 1.3 Prices and FX
- [ ] 1.4 Calculations and realized-gains report
- [ ] 1.5 Streamlit dashboard
- [ ] 1.6 Containerize and document
- [ ] Project 2: Market Data Platform

## Documentation

- [Requirements](requirements.md)
- Architecture diagram, screenshots, return calculations and design decisions: added as the milestones are completed.
