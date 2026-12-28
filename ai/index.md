# Biotech Catalyst Radar — FDA PDUFA Dates, Biotech 13F & Clinical Trials API

US biotech FDA dates, clinical trial timing and specialist-fund 13F changes, as static JSON. Raw public-filing metadata only, in chronological or alphabetical order.
Plain GET requests, no key or login. Generated 2026-12-28T22:35Z; normally updated Tuesday to Saturday, around 07:00 Taipei time.

## Free vs. Paid comparison

| Dataset / Endpoint | Free (`/ai/v1/...`) | Paid (`/paid/v1/...`, x402 USDC on Base or 30-day API key) |
| --- | --- | --- |
| **PDUFA (`pdufa.json`)** | Compact preview only: `id`, `ticker`, `company`, `month` (`YYYY-MM`) | **$0.02** (`https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/pdufa.json`): full 6-month exact `date`, `first_disclosed`, `flags` & `flag_meanings`, SEC 8-K `evidence` verbatim quotes & `url`, `fda_news` |
| **13F (`funds_13f.json`)** | Aggregate counts only: `filings_increased_count`, `filings_decreased_count` | **$0.02** (`https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/funds_13f.json`): 23 specialist biotech fund names, `shares_before`, `shares_after`, `share_delta`, `from_period`, `to_period` |
| **Single-ticker bundle (`tickers/{TICKER}.json`)** | Historical expired sample only (`https://pent1162.github.io/biotech-catalysts/ai/v1/sample_ticker.json`) | **$0.04** (`https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/tickers/{TICKER}.json`): active company PDUFA + 13F fund details + SEC 8-K excerpts + FDA news in one JSON request |
| **90-day catalyst + 13F overlap (`overlap_90d.json`)** | Count teaser only (23 tickers currently) | **$0.04** (`https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/overlap_90d.json`): companies with a public-filing catalyst within 90 days and >=1 specialist fund 13F share-count increase |
| **Daily changes (`changes.json`)** | Count teaser only (33 recorded changes) | **$0.02** (`https://biotech-agent-gateway.pent1162.workers.dev/paid/v1/changes.json`): 60-day filing diff log (returns 404 without charge while 0 changes) |
| **Trials, Guided events, Conferences** | Full dataset free (`/ai/v1/trials.json`, `/ai/v1/guided_events.json`, `/ai/v1/conferences.json`) | Free (requests to `/paid/v1/` redirect 307 without charge) |
| **30-day API key (`POST /keys/monthly`)** | — | **$20 USDC** (`POST https://pent1162.github.io/biotech-catalysts/keys/monthly`): 30-day Bearer / `X-API-Key` access to all paid endpoints |

## Which file to read

- Free historical sample of the paid single-ticker bundle format: https://pent1162.github.io/biotech-catalysts/ai/v1/sample_ticker.json (expired PDUFA date; shows full SEC 8-K excerpt & 13F fund schema)
- Counts, update time and all URLs: https://pent1162.github.io/biotech-catalysts/ai/v1/index.json
- Machine description: https://pent1162.github.io/biotech-catalysts/ai/v1/openapi.json

## Free datasets

- [FDA PDUFA target action months (compact preview), next 6 months](https://pent1162.github.io/biotech-catalysts/ai/v1/pdufa.json): 39 records
- [Company-guided clinical and regulatory events](https://pent1162.github.io/biotech-catalysts/ai/v1/guided_events.json): 9 records
- [Estimated primary completion dates from ClinicalTrials.gov, next 6 months](https://pent1162.github.io/biotech-catalysts/ai/v1/trials.json): 74 records
- [Upcoming medical and investor conferences](https://pent1162.github.io/biotech-catalysts/ai/v1/conferences.json): 3 records
- [Differences in reported share counts between consecutive 13F filings of 23 specialist biotech funds](https://pent1162.github.io/biotech-catalysts/ai/v1/funds_13f.json): 389 records

Records are in chronological or alphabetical order only; each file states which one in `ordering`. `generated_at` is the export time, `retrieved_at` is when the source data was last fetched.

## Flags

A flag means that the record needs a check before use. It does not mean that the record is wrong.

- `multiple_dates_for_ticker`: The ticker has more than one PDUFA date here. They may be different drugs, or an old and a revised date. Read the source filing.
- `possible_fda_action`: A primary-source item published after first_disclosed mentions an FDA approval, complete response letter or review extension for this company. It may concern another product. Check recent FDA news before treating the date as pending.
- `not_mentioned_recently`: No SEC filing found by the scanner has repeated this date in the last 120 days.
- `pdufa_extended`: The PDUFA date has been extended, or the company has said it expects an extension.
- `review_stale`: The guided event was last checked against its SEC source more than 45 days ago.
- `date_unconfirmed`: Taken from a secondary page, not confirmed on the organiser's own site.

## Known limits

- `pdufa`: PDUFA dates are FDA goal dates, not decision dates; the FDA can act early or extend. Dates are extracted by script from SEC 8-K filings and can be wrong. Decided applications can remain listed: check the flags.
- `guided_events`: Timing stated by the company in SEC filings. A period such as 2026-Q4 means any time in that quarter; period_end is only its last day.
- `trials`: Estimated primary completion dates from ClinicalTrials.gov. This is when the last participant is measured for the primary endpoint, not when results are published.
- `conferences`: Maintained by hand. Check the organiser's site.
- `funds_13f`: Share counts compared between each fund's two most recent 13F filings, which can be up to 45 days late. Differences within 10% are left out. Holdings are matched by US ticker, so a change of CUSIP alone is not shown as an exit plus a new holding. Notes and other debt reported as principal amounts are left out, and so are holdings without a US ticker match. A holding that is missing from the earlier filing can also be a private holding that became reportable after an IPO. Not adjusted for stock splits.
- `overlap_90d`: Factual cross-reference of public filings only: companies with a PDUFA, company-guided event, or ClinicalTrials.gov primary completion date within 90 days AND at least one specialist biotech fund reporting a >10% share-count increase in its latest consecutive 13F filings. 13F filings can be up to 45 days late and are not adjusted for stock splits. Chronological order only; not investment advice.

## Paid data

Paid raw-filing datasets (SEC 8-K verbatim excerpts, FDA news sources, 23 specialist-fund 13F share counts, 90-day catalyst+13F overlap at $0.04, per-ticker bundles at $0.04, full PDUFA / 13F / daily changes at $0.02, or a 30-day API key at $20 in USDC on Base via x402) are available at https://biotech-agent-gateway.pent1162.workers.dev/paid/index.md (Free historical sample ticker: https://biotech-agent-gateway.pent1162.workers.dev/ai/v1/sample_ticker.json; Terms: https://biotech-agent-gateway.pent1162.workers.dev/terms).

## Citing

Cite the record's own source link for the fact, and https://pent1162.github.io/biotech-catalysts/ai/ for the compilation. Dates are extracted automatically and can be wrong; the company's announcement prevails.
This is a compilation of public information, not investment advice. It contains no price targets, ratings or valuations.

中文：這是「生技催化劑雷達」給 AI 讀的版本，只有公開申報資料的整理，依時間或字母排序。給人看的中文版在 https://pent1162.github.io/biotech-catalysts/zh/
