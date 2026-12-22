# Changelog

## [1.25.0](https://github.com/arossia94/career-ops/releases/tag/career-ops-v1.25.0) (2026-12-22)

First release of the AEIB distribution of career-ops, built on upstream
[career-ops v1.24.0](https://github.com/santifer/career-ops/releases/tag/career-ops-v1.24.0).
Upstream's own changes are listed in its changelog; this list covers only what
this fork adds or changes.

### Features

* new 0-100 scoring system, with harder penalties for missing minimum requirements or keywords, new scoring-matrix weights, and a README section on tuning it ([#8](https://github.com/arossia94/career-ops/pull/8))
* scanner: Recruitee, Workable and Workday ATS parsers ([#9](https://github.com/arossia94/career-ops/pull/9)) and a Rippling ATS scanner ([#17](https://github.com/arossia94/career-ops/pull/17))
* scanner v2: published-date and location columns in `pipeline.md`, optional `location_filter` in `portals.yml`, and a `--verbose` flag that names the dedup source of each skipped duplicate ([#12](https://github.com/arossia94/career-ops/pull/12))
* new CV format and naming ([#16](https://github.com/arossia94/career-ops/pull/16))
* tailored CVs reflect the candidate's portfolio projects more accurately, looking them up on the online portfolio, LinkedIn and GitHub ([#23](https://github.com/arossia94/career-ops/pull/23))
* interview question bank: `interview-prep/question-bank.example` and `story-bank.example` templates, copied to private `.md` files on first run ([#31](https://github.com/arossia94/career-ops/pull/31))
* upgraded the fork from upstream v1.7.0 to v1.24.0; `UPGRADE-NOTES.md` lists where the fork deliberately differs from upstream ([#32](https://github.com/arossia94/career-ops/pull/32))

### Bug Fixes

* replace every remaining reference to the old 0-5 scoring scale with the 0-100 one ([#28](https://github.com/arossia94/career-ops/pull/28))
* stray "git" typo appended to a CSS margin line in the CV template ([eb210df](https://github.com/arossia94/career-ops/commit/eb210df))
* keep the user's story bank out of git ([#15](https://github.com/arossia94/career-ops/pull/15))

### Documentation

* README and docs describe the goal and scope of the AEIB spin-off ([#35](https://github.com/arossia94/career-ops/pull/35))
* correct how authorship of the code is credited ([#25](https://github.com/arossia94/career-ops/pull/25))
