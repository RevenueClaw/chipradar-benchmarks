# ChipRadar Open Data

Machine-readable snapshots of ChipRadar's live hardware/LLM benchmark and SBC price
tables, republished nightly for developers, researchers and agent crawlers.

- `benchmarks.json` / `benchmarks.md` — hardware LLM tokens/sec benchmarks (153 rows)
- `sbc-prices.json` / `sbc-prices.md` — SBC best-price snapshot (100 products)

**Snapshot:** 2026-12-07 19:02 UTC
**Source of truth:** <https://chipradar.io/benchmarks/llm> · <https://chipradar.io>

All figures are cited from community/vendor-published sources; no figures are
invented. No Amazon price or feed data is included (Amazon Associates ToS).

Regenerate: `scripts/data_repo_publish.py --emit --push`
