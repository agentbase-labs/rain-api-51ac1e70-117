# JoniBetSport API

Backend for JoniBetSport prediction market site.

## Environment
- **RAIN_ENVIRONMENT** — must match the frontend **VITE_RAIN_ENVIRONMENT** (default `production`). Set on Render by `deploy-rain-backend.cjs`.
- **DATABASE_URL** — PostgreSQL connection string (injected by AgentBase on deploy).
- **GEMINI_API_KEY** — for `/markets/ai-draft` and logo generation routes (set on Render if needed).
- **ARBITRUM_RPC_URL** — optional; defaults to public Arbitrum RPC.

## Endpoints
- GET /health
- GET /markets
- POST /markets
- GET /users/:address
- POST /users/connect
