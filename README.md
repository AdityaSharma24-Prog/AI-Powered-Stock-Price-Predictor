# Stock Predictor AI

A full-stack web app that predicts short-term stock price trends using linear regression on historical price data. Pick a ticker, and the app pulls recent price history, fits a trend line, and returns a projected price with a simple buy/hold/sell style recommendation.

## Features

- **Price prediction** — fetches 30 days of historical data for a given ticker and fits a linear regression model to project where the price is headed
- **Trending tickers** — a curated dashboard of popular stocks with current price and an at-a-glance recommendation
- **REST API** — clean Express-based API layer with schema-validated requests/responses (Zod)

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Radix UI, TanStack Query, Recharts
- **Backend:** Node.js, Express 5, TypeScript
- **Data:** [yahoo-finance2](https://github.com/gadicc/node-yahoo-finance2) for market data
- **Validation:** Zod, with API contracts generated via Orval from an OpenAPI spec
- **Database:** PostgreSQL + Drizzle ORM
- **Tooling:** pnpm workspaces (monorepo), esbuild

## Project Structure

```
artifacts/
  api-server/      # Express API — stock prediction & trending endpoints
  stock-predictor/ # React frontend
lib/
  api-spec/        # OpenAPI spec (source of truth for API contracts)
  api-zod/         # Generated Zod schemas from the spec
  api-client-react/# Generated React Query hooks
  db/              # Drizzle schema & DB client
scripts/           # Repo maintenance scripts
```

## Getting Started

```bash
pnpm install

# Run the API server (port 5000 by default, see .env)
pnpm --filter @workspace/api-server run dev

# Run the frontend
pnpm --filter @workspace/stock-predictor run dev
```

Required environment variable:

- `DATABASE_URL` — PostgreSQL connection string

Useful scripts:

```bash
pnpm run typecheck                                       # typecheck everything
pnpm run build                                           # typecheck + build all packages
pnpm --filter @workspace/api-spec run codegen             # regenerate API hooks/schemas from the OpenAPI spec
pnpm --filter @workspace/db run push                      # push DB schema changes (dev only)
```

## How the prediction works

The `/api/stocks/predict` endpoint pulls the last 30 days of daily closing prices for a ticker, fits a simple linear regression line through that history, and projects it forward to estimate a near-term price. The API also derives a lightweight recommendation (e.g. buy/hold/sell) from the direction and strength of that trend. This is a statistical trend model for demonstration purposes, **not financial advice**.

## Author

Built by **Aditya Sharma**.

## License

MIT
