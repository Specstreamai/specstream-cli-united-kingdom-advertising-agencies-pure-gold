# United Kingdom Advertising Agencies Pure Gold B2B v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Pure Gold B2B Industry v2 Directory** (20,870,335 total rows across 1.23M B2B industry lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "bank" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "United Kingdom Advertising Agencies Pure Gold B2B v2 2026"
```

## Sample Schema

Columns: `business_name`, `domain`, `category`, `city`, `region`, `country`, `authority_score`, `referring_domains`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/pure-gold-b2b-industry-v2-lists
* All 13.8M+ buyable datasets: https://specstream.ai/data
* Query.Farm DuckDB connector: https://query.farm/products/orchard/connectors/specstream/

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
