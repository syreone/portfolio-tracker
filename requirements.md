# Requirements

Replace the example answers below with your own holdings and reports before starting milestone 1.1.

| Question | Answer |
|---|---|
| What do I own? | 6 stocks, 3 ETFs, a little cash (example) |
| Which currencies? | EUR (base currency), USD |
| What must the first version show? | Total value, profit/loss per holding, allocation |
| Which reports do I need? | Yearly realized gains, dividends received |
| What can wait? | Alerts, company pages, benchmark comparison |
| How do I get my trades in? | Export CSV from broker, or type them into a CSV |

## Rules

- Real trades and real portfolio data stay on this machine; only `data/sample_transactions.csv` is public.
- API keys and database passwords live in `.env`, which is git-ignored. Commit `.env.example` with fake values.
- Never connect a broker account with a password or trading permissions; a CSV export is enough.
