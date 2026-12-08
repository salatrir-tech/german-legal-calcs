# German Legal Calculators

BETA. Free host may sleep (about 1 min cold start). Statutory German calculators: Verzugszinsen (par. 288 BGB, Bundesbank Basiszinssatz as of 2026-12-08, last value 1.52 % from 2026-07-01), Grunderwerbsteuer by state (rates as of 2026-11-09), Kuendigungsfrist (par. 622 BGB, statutory periods only) and Duesseldorfer Tabelle 2026 lookup (need only, not the payment amount). Not legal or tax advice.

## Endpoints
- GET /health: Health check
- GET /v1/basiszinssatz: Basiszinssatz history
- POST /v1/verzugszinsen: Late-payment interest
- GET /v1/grunderwerbsteuer/rates: Real estate transfer tax rates by state
- POST /v1/grunderwerbsteuer: Real estate transfer tax
- POST /v1/kuendigungsfrist: Statutory notice period
- GET /v1/duesseldorfer-tabelle: Duesseldorfer Tabelle 2026
- POST /v1/duesseldorfer-tabelle/lookup: Duesseldorfer Tabelle lookup

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
