# German Legal Calculators

BETA. Statutory German calculators: Verzugszinsen (par. 288 BGB, Bundesbank Basiszinssatz as of 2026-12-08, last value 1.52 % from 2026-07-01), Grunderwerbsteuer by state (rates as of 2026-11-09), Kuendigungsfrist (par. 622 BGB, statutory periods only) and Duesseldorfer Tabelle 2026 lookup (need only, not the payment amount). Values are updated by hand from official sources, so check the as-of dates. **Not legal or tax advice.**

## Endpoints
- `GET /health`
- `GET /v1/basiszinssatz`
- `POST /v1/verzugszinsen`
- `GET /v1/grunderwerbsteuer/rates`
- `POST /v1/grunderwerbsteuer`
- `POST /v1/kuendigungsfrist`
- `GET /v1/duesseldorfer-tabelle`
- `POST /v1/duesseldorfer-tabelle/lookup`

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/german-legal-calculators . The free host may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
