# Provenance: Colorado 2025 First Extraordinary Session

This repo is the archive of one finished legislative session: **Colorado 2025 First Extraordinary Session**
(OpenStates session id `2025B`, 2025-08-26 to 2025-08-30). It holds only that session's folder:

    country:us/state:co/sessions/2025B/

| | |
|---|---|
| Bills | 35 |
| Files | 104 |
| Bills with roll-call votes | 34 |
| OpenStates' count when copied | 35 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/co-legislation-scraper`](https://github.com/govbot-history/co-legislation-scraper) |
| Source commit | [`9eb8ed9895341cddc14ff7ac0e4ac97e2c615e03`](https://github.com/govbot-history/co-legislation-scraper/tree/9eb8ed9895341cddc14ff7ac0e4ac97e2c615e03) (2026-01-14T08:37:27+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/co/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (270 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
