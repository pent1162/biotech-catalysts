# Biotech Catalyst Radar

US biotech FDA PDUFA target dates, clinical trial milestones, upcoming conferences, and specialist-fund SEC 13F share-count differences. Every record links to its primary public source.

- English site: https://pent1162.github.io/biotech-catalysts/en/
- 中文網站: https://pent1162.github.io/biotech-catalysts/zh/

## Data for AI agents

Machine-readable JSON is served by the agent gateway: https://biotech-agent-gateway.pent1162.workers.dev

### Discovery

- llms.txt: https://biotech-agent-gateway.pent1162.workers.dev/llms.txt
- Root OpenAPI 3.1 (free): https://biotech-agent-gateway.pent1162.workers.dev/openapi.json
- Paid OpenAPI 3.1 (free): https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/openapi.json
- x402 manifest: https://biotech-agent-gateway.pent1162.workers.dev/.well-known/x402

### Free endpoints (no key, no payment)

- Index (counts, update time, URLs): https://biotech-agent-gateway.pent1162.workers.dev/ai/v1/index.json
- Guide: https://biotech-agent-gateway.pent1162.workers.dev/ai/index.md
- Free OpenAPI: https://biotech-agent-gateway.pent1162.workers.dev/ai/v1/openapi.json

```bash
curl https://biotech-agent-gateway.pent1162.workers.dev/ai/v1/index.json
```

### Paid endpoints (x402 USDC on Base or 30-day API key)

- One ticker (`$0.04 USDC` per request): `GET https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/tickers/{TICKER}.json`
- Full PDUFA with SEC 8-K excerpts (`$0.02 USDC`): `GET https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/pdufa.json`
- Full 13F share-count differences (`$0.02 USDC`): `GET https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/funds_13f.json`
- 30-day API key (`$20 USDC` via x402): `POST https://biotech-agent-gateway.pent1162.workers.dev/keys/monthly`
- Paid docs (free): https://biotech-agent-gateway.pent1162.workers.dev/paid/index.md
- Terms of use: https://biotech-agent-gateway.pent1162.workers.dev/terms

```bash
curl -i https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/tickers/AGIO.json
# HTTP/2 402, payment requirements + Bazaar discovery metadata in PAYMENT-REQUIRED header
```

## Disclaimer

Records contain raw fields and excerpts from public documents (SEC EDGAR, FDA, ClinicalTrials.gov, conference organisers), with source links and timestamps. Records are in chronological or alphabetical order only.

Not investment advice. Not a securities research report, and not a solicitation to buy or sell any security.
