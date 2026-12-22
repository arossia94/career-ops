# Upgrade Notes — career-ops v1.7.0 → v1.24.0

**Branch:** `update_to_1.24.0` · **Baseline:** `3799e59` (main) · **Completed:** 2026-08-10
**Scope:** 24 commits · 540 files · +99,564 / −3,005

This document exists because a `git diff` cannot explain *why* this fork differs
from upstream. Most of the remaining differences are deliberate. Read the
[Maintained deltas](#maintained-deltas) section before any future sync.

---

## 1. What upstream commit we track

We track **`santifer/career-ops@e5c9a3a`**, not the v1.24.0 release tag.

| | Commit | Date | Notes |
|---|---|---|---|
| The v1.24.0 release | `35faacc` | 2026-07-30 | `chore: release main (#2245)` |
| **What we synced from** | **`e5c9a3a`** | **2026-08-04** | **73 commits later on `main`** |

Both files read `VERSION = 1.24.0`, because release-please only bumps at release
time and post-release work keeps the old number. So this fork is really at
**"v1.24.0 + 73 commits"**.

This was a deliberate choice. Switching to the release tag would have reverted 64
files to older versions — including `providers/workday.mjs` and `workable.mjs`
(13 tracked companies), the CV-rendering chain, and the whole `test/cv-visual/`
suite — to buy a tidier label.

**Rule:** use `e5c9a3a` for every remaining checkout, so the fork never becomes a
blend of two upstream states.

Also note: upstream moved from `arossia94/career-ops` to `santifer/career-ops`.
This fork continues to update from **arossia94** (see maintained deltas).

---

## 2. Commit history

| # | Commit | What it did |
|---|--------|-------------|
| 1 | `5c5bbad` | Seed v1.24.0 user-layer config/data scaffolds (16 files) |
| 2 | `5e6bc45` | Spanish and Italian locale packs |
| 3 | `33b84d2` | Headless evaluators + multi-CLI entrypoints, `XX/100` patched |
| 4 | `3c62ac2` | **CRITICAL** — canonical agent spec: `AGENTS.md`, `CLAUDE.md`, shared `SKILL.md` router |
| 5 | `263f663` | Dashboard TUI, rescaled `×20` |
| 6 | `c773f61` | Test suites, upgrade fixtures, eval goldens |
| 7 | `e31fc2f` | The 16 new modes, rescaled |
| 8 | `ea04728` | Scripts behind those modes + `Hired` state |
| 9 | `389f797` | **Rehome fork house rules into `modes/_custom.md`** + triage brief |
| 10 | `9dc2241` | `modes/`, `batch/` and the full 76-file provider layer |
| 11 | `fb8e519` | **CRITICAL** — `modes/pdf.md` + CV-rendering dependencies |
| 12 | `52175dc` | `scan.mjs` + `generate-pdf.mjs`; retires `detectApi()` |
| 13 | `5ecfc4a` | Tracker, analytics and liveness scripts |
| 14 | `d0521d8` | `company-history` + `salary-gap` — unblocks the evaluation core |
| 15 | `fc9324f` | Analytics, tracker and contacts scripts (25 files) |
| 16 | `c5b3538` | Discovery layer: `scan-ats-full`, `seeds/`, portal validators |
| 17 | `5cde410` | Jurisdiction tables + remaining application/build scripts |
| 18 | `335c170` | The 7 protective CI workflows (decision 1.3) |
| 19 | `5f6b29f` | Seven operational docs |
| 20 | `9662e86` | `package.json`: 55 scripts, Playwright 1.62, js-yaml security fix |
| 21 | `bcef04a` | Updater closeout: version 1.24.0, coverage validators, harnesses |
| 22 | `f12eccd` | **Score-scale guard** + finish the `XX/100` migration |
| 23 | `e582855` | Pin the CV filename convention in `_custom.md` |
| 24 | `2e7c867` | `data/scan-runs.tsv` from the first real v1.24 pipeline run |

---

## 3. Maintained deltas

**Everything in this section must be re-applied after any future upstream sync.**
`node validate-score-scale.mjs` catches the first one automatically; the rest need
a human.

### 3.1 Scoring: `XX/100`, not `X.X/5`

Upstream scores `X.X/5`. This fork uses **integer 0–100** with a **70/100**
apply/discourage threshold. Roughly **280 references** were converted across
modes, scripts, Go dashboard code, tests and locale packs.

Why it matters: a missed rescale **fails silently**. A `/5` threshold read on a
0–100 scale passes everything — `triage_threshold: 3.5` admits every posting,
`auto_pdf_score_threshold: 4.0` renders a PDF for every offer — with no error.

Load-bearing points (not just cosmetics):
- `tracker-parse.mjs` → `SCORE_CELL_RE` — the single shared gate that
  `verify-pipeline`, `merge-tracker`, `set-status` and `sync-pdf-flags` inherit.
- `tracker.mjs` → `SCORE_RE` — the SQLite index would reject every tracker row.
- `reconcile-pipeline.mjs` — formats scores when writing back to `pipeline.md`.
- `dashboard/internal/data/career.go` — score-distribution buckets.
- `dashboard/internal/ui/screens/pipeline.go` — colour bands and TOP filter.

**Guard:** `node validate-score-scale.mjs` (wired into `.github/workflows/test.yml`).
It matches numeric `/5`, `/5` placeholders (`{X/5}`, `Score/5`) and bare-decimal
thresholds — that last class hid twice, in `modes/pdf.md` and `batch-tailor.mjs`,
where a plain `/5` grep found nothing. Add allowlist entries **with a stated
reason** rather than loosening the patterns.

### 3.2 Repository pointers → `arossia94`

| File | Constants |
|---|---|
| `update-system.mjs` | `CANONICAL_REPO`, `RAW_VERSION_URL`, `RELEASES_API` |
| `upgrade-tests.mjs` | `CANONICAL` |
| `.github/workflows/welcome.yml` | two doc links |

`update-system.mjs` lists **itself** in `SYSTEM_PATHS` and re-execs from
`FETCH_HEAD` during `apply` — so if it is ever re-synced from a santifer-tracking
source, re-patch the three URLs immediately after.

`upgrade-tests.mjs`'s `CANONICAL` must match `update-system.mjs`'s: the harness
writes a git config with `insteadOf = <CANONICAL>` to redirect the updater's fetch
at a local mirror. Mismatched, the redirect never fires.

**Left pointing upstream on purpose:** `scaffolder/bin/cli.mjs` (`REPO`,
`LATEST_RELEASE`) — the `npx` installer path, never run in an existing checkout.
`scaffolder/package.json` is marked `private: true` to block accidental publish.

**Attribution is preserved deliberately** — `package.json` author/homepage,
`.claude-plugin/plugin.json` author, and the `MIT ©` line in the scaffolder README
all credit Santiago Fernández de Valderrama. That is the MIT copyright notice.

### 3.3 Files deliberately held at v1.7

**`modes/oferta.md`, `modes/ofertas.md`, `modes/auto-pipeline.md`** are byte-identical
to `3799e59`. They produce no diff, so without this note they look un-synced.

Their v1.24 versions were rolled back because they depended on scripts absent at
the time. **Those blockers are now cleared** (`browser-extract`, `company-history`,
`salary-gap`, `reserve-report-num` are all present, `batch-prompt.md` defines the
Machine Summary schema, `analyze-patterns.mjs` reads it). Re-syncing is **story
3.10**, deferred — see [To-do](#to-do).

⚠️ `modes/ofertas.md` carries **fork customizations upstream does not have** and
must not be blind-synced:
- Custom dimension weights (CV Match **30%** vs upstream 15%; Remote and Cultural
  zeroed out)
- A keyword penalty rule (−5 points per JD keyword missing from the CV)
- An ATS minimum-requirements cap at 50

Migrate those into `modes/_custom.md` → Scoring Rules **before** syncing that file.
The v1.24 `oferta.md:586` already reads that hook.

### 3.4 `modes/interview-prep.md` — Step 8, the question bank

**Step 8 — Questions previously received** is a fork feature with no upstream
equivalent. It came from arossia94's `interview_questions_bank` branch (merged to
`main` in `d88d8b3`) and reads `interview-prep/question-bank.md` to draft 60–120
second answers into the prep report.

Syncing `modes/interview-prep.md` from upstream **deletes it** — which is exactly
what happened during this upgrade, and it had to be re-applied by hand. The file
carries a `FORK ADDITION` comment marking the block.

Related pieces, also fork-only:
- `interview-prep/question-bank.example` and `story-bank.example` — templates the
  modes copy on first run. `.gitignore` ignores `interview-prep/*` and re-includes
  `!interview-prep/*.example`, so only these templates are tracked. Step 8 copies
  the question bank and uses it in the same run (it no longer skips the first run).
- Story-bank bootstrap lines ("if it does not exist, copy the `.example`") in
  `modes/interview-prep.md` Step 5, `modes/oferta.md` and `modes/de/angebot.md`.
- `interview-prep/question-bank.md` in `update-system.mjs` → `USER_PATHS`.
- `templates/active-interviews.example.md` plus one `FORK ADDITION` entry in
  `doctor.mjs` → `onboardingState()` that seeds `data/active-interviews.md` (read by
  `process-quality.mjs`) when it is missing. Re-apply after syncing `doctor.mjs`.

### 3.5 `templates/cv-template.html`

Your own design — Helvetica font stack, from commits `4a4eeae` and `6009772`.
Not synced. Upstream's version uses CSS custom properties (`:root`, 16 `var(--)`)
so `theme-style.mjs` can inject fonts and colours from a `style:` block in
`profile.yml`.

Consequence: `theme-style.mjs` finds no tokens and no-ops, so the profile style
block is inert — and `tests/theme-style.test.mjs` fails on that one assertion.
Not a bug; a documented trade-off. To gain theming later, port the Helvetica
choice into upstream's `--font-family` token rather than swapping templates.

### 3.6 `.github/workflows/test.yml`

Three fork deltas, each commented in the file:
- **`test` job** runs `node --test "tests/**/*.test.mjs"` instead of
  `node test-all.mjs --quick`. Our `test-all.mjs` is still v1.7 and a v1.7 harness
  judging v1.24 scripts produces *false* failures (it asserts `verify-pipeline`
  exits 0; the v1.24 script correctly exits 1 on real data errors). Note the glob
  is required — `node --test tests/` resolves the path as a module and dies.
- **`cv-visual` job** omitted — needs the `test:cv-visual` npm script and baseline
  screenshots rendered from upstream's `cv-template.html`.
- **`upgrade-gate` job** omitted — needs release tags, which this fork has none of.
- Plus a **score-scale guard** step added.

### 3.7 Other

- `modes/_custom.md` holds the fork's house rules (see §4).
- `config/profile.yml` pins `auto_pdf_score_threshold: 70` and
  `pipeline.triage_threshold: 70` so the values survive a `modes/` sync.
- `update-system.mjs` `USER_PATHS` adds `config/cv-facts.json` and
  `config/benchmarks.yml` (upstream gitignores them, so its validator never
  sees them).

---

## 4. Where customization lives now

The single most important structural change. Before this upgrade, fork
customizations lived scattered inside system-layer mode files, where every sync
would silently delete them. They are now in the **user layer**, which
`update-system.mjs` is structurally forbidden from touching.

| File | Holds |
|---|---|
| `modes/_custom.md` | Procedural house rules: never drop an experience, never rename a project, source projects from portfolio/GitHub/LinkedIn, the six-point CV verification checklist, the `XX/100` rule, the CV filename convention |
| `modes/_profile.md` | Archetypes, framing, negotiation scripts, location policy |
| `modes/_brief.md` | The ~2K-token triage brief (`modes/triage.md` cannot run without it) |
| `config/profile.yml` | Identity, comp, thresholds |

This was validated twice during the upgrade: syncing `modes/` (`9dc2241`) and
replacing `modes/pdf.md` wholesale (`fb8e519`) both arrived with **zero** of the
fork's customizations — and every one survived in `_custom.md`.

⚠️ `config/profile.yml` and `modes/_profile.md` are **gitignored**, so several
real changes made during this upgrade exist on disk only and are not in any
commit: the threshold keys, the `_profile.md` location-score rescale (`3.0` → `60`),
and the `config/profile.yml` proofread (including the `proof points:` → `proof_points:`
key fix, which had made all eight proof points invisible to every mode).

---

## 5. Deliberate exclusions

Not adopted, on purpose. None of these are outstanding work.

| Excluded | Why |
|---|---|
| `web/` (143 files) | Opt-in alpha web UI; upstream isolates it and exempts it from its own coverage guard |
| `plugins/` + `plugins-registry/` | Plugin subsystem declined. **Exception:** `plugins/_engine.mjs`, `_lock`, `_net`, `_registry` were pulled **inert** because `scan.mjs` hard-imports `_engine`. With no `config/plugins.yml`, `mergeProviderPlugins()` returns immediately. Taking four dead files beat carrying a patched-out import forever |
| Docker (`Dockerfile`, `docker-compose.yml`, `DOCKER.md`) | Not needed locally |
| `manifesto.mjs` + its npm script | Upstream's community-signing flow |
| 9 community CI workflows | `ledger-bot`, `manifesto-guestbook`, `signature-ci`, `gh-events-feed`, `plugin-registry-validate`, `web-ci`, `auto-triage-scan-output`, and 2 PR templates. They depend on upstream's bots, secrets and declined subsystems — adopting them buys permanently red CI |
| Upstream identity files | `CODEOWNERS`, `FUNDING.yml`, `.github/plugin/plugin.json`, plugin/web issue templates |
| Marketing docs | `docs/press/*`, banners, logos, wordmarks, `PLUGINS.md`, `PLUGIN_REVIEW.md`, `REVIEWING.md`, `COWORK.md`, `docs/CODEX.md` (duplicates the root file) |
| Community/governance docs | `MANIFESTO.md`, `SIGNATURES.md`, `CONTRIBUTORS.md`, `MAINTAINERS.md`, `GOVERNANCE.md`, `TRADEMARK.md`, `CODE_OF_CONDUCT.md` |
| 13 locale packs | `ar`, `da`, `fr`, `hi`, `id`, `ja`, `ko`, `nl`, `pl`, `pt`, `ru`, `tr`, `ua`, `zh`, `zh-TW`. **Adopted:** `de` (pre-existing), `es`, `it` |

---

## 6. Operational warnings

### ⛔ Do not run `node update-system.mjs apply` until this branch is merged

`VERSION` now says **1.24.0** and the updater points at **arossia94/career-ops**,
whose `main` is still at **1.7.0**. An `apply` would pull the repository
*backwards*.

### ⚠️ Snapshot `data/` before running `test-all.mjs`

It runs tracker-mutating scripts. Upstream added `--dry-run` guards, but the
standing rule here is to copy `data/applications.md` first and diff afterwards.
That practice caught nothing during this upgrade — because it was always applied.

### ⚠️ `tracker-columns-tests.mjs` collides with real `batch-state.tsv`

It sandboxes `CAREER_OPS_TRACKER`, `CAREER_OPS_ADDITIONS` and the tracker lock,
but **not** `batch/batch-state.tsv`. It writes fixtures for reports #42/#43, which
collide with this repo's real Zebra rows at those numbers, so the merge correctly
refuses them and 2 assertions fail.

With `batch-state.tsv` moved aside: **36 passed, 0 failed**. Upstream test-isolation
gap, not a regression.

### ⚠️ Never put `//` comments inside `SYSTEM_PATHS` / `USER_PATHS`

`extractArrayFromSource()` in `update-system.mjs` parses those arrays naively. An
apostrophe inside a comment (in "upstream's") was read as a string delimiter and
silently produced 23 garbage entries. `validate-system-paths-coverage.mjs` catches it.

### ⚠️ Classify before checking out a root script

Before any `git checkout` of a `.mjs`, compare it against **both** upstream
(`e5c9a3a`) and the v1.7 baseline (`3799e59`). Files matching neither are
already-synced-**and**-patched — re-pulling silently reverts the `/100` work, and
no test catches it. This nearly happened to `gemini-eval.mjs`.

---

## 7. Known-red checks

| Check | Status | Cause |
|---|---|---|
| `tests/user-layer-gitignored.test.mjs` | ✅ passes | Green since the `.gitignore` rules landed — it checks directory-level ignore rules, not whether individual files are tracked. So it passes even though the user layer is still committed. Decision 1.4 is only half done — see §8 |
| `node verify-pipeline.mjs` | 🔴 exit 1 | 3 pre-existing errors: tracker rows #51/#52/#64 reference report files absent from disk. Plus 3 orphan reports (#38, #66, #105). Predates this upgrade |
| `tests/theme-style.test.mjs` | 🔴 1 assertion | `templates/cv-template.html` has no `:root`/`var(--)` tokens — the documented trade-off in §3.4 |
| `validate-untrusted-content-coverage.mjs` | 🔴 2 files | `modes/oferta.md` and `auto-pipeline.md` lack the "Untrusted External Content" directive — they are the v1.7 rollbacks. The rule still applies via `AGENTS.md` and `_shared.md`; what is missing is upstream's per-mode restatement |
| `validate-system-paths-coverage.mjs` | 🔴 1 file | `COMPARISON.md` — resolves when that file is deleted |

Everything else is green: **114/115 node suites**, all 4 Go dashboard packages,
`doctor.mjs`, `validate-portals.mjs` (0 errors across 176 companies),
`validate-score-scale.mjs`, and the standalone harnesses
(`set-status` 75, `followup-seed` 42, `paste-reply` 33, `tracker-writer-lock` 27,
`agent-inbox` 16, `test-salary-filter` 124, `test-trust-validator` 90).

---

## 8. To-do

### Decisions

- [ ] **User-data privacy policy (decision 1.4) — HALF DONE, needs a call.**

      `.gitignore` now carries the rules (upstream's contents-ignored /
      scaffolding-kept pattern):
      ```
      data/*                       config/cv-facts.json
      !data/.gitkeep               config/benchmarks.yml
      !data/offers/  (+ outcomes/, upskill/, each with .gitkeep)
      modes/_custom.md
      modes/_brief.md
      ```

      ⚠️ **But the files are still TRACKED.** A `.gitignore` rule has no effect
      on a file git already tracks, so `config/`, `data/`, `modes/_custom.md`,
      `modes/_brief.md` and `interview-prep/story-bank.md` continue to be
      committed exactly as before. The repository currently says "private" in
      `.gitignore` while still versioning the user layer.

      Untracking needs an explicit `git rm --cached`. That was applied on
      2026-08-10 and then deliberately reverted: git renders the operation as
      `D` in `git status` — visually identical to a real deletion — and that is
      not a state to leave in a working tree unexamined. Every file survived;
      the index was restored to match `9413e76`.

      Pick one before opening the PR:
      - **(a) Finish option (a)** — ignore *and* untrack:
        ```
        git rm --cached -r --ignore-unmatch \
          modes/_custom.md modes/_brief.md interview-prep/story-bank.md \
          config/cv-facts.json config/benchmarks.yml \
          $(git ls-files data/ | grep -v '\.gitkeep$')
        ```
        Files stay on disk. Note this makes `_custom.md` (house rules, CV
        verification checklist, filename convention) and `_brief.md` (comp
        floor, DQ criteria) **disk-only** — put them in the same backup as
        `cv.md` and `config/profile.yml`.
      - **(b) Keep committing everything** — revert the `.gitignore` additions
        so the file stops contradicting the actual behaviour.
      - **(c) Split** — untrack only the third-party PII and comp data
        (`data/contacts.tsv`, `data/offers/`, `modes/_brief.md`); keep the rest
        tracked.

      Either way, history is **not** rewritten. Files committed earlier were
      empty or near-empty scaffolds, so nothing sensitive is exposed; scrubbing
      would be a separate `git filter-repo` job.

- [ ] **Story 3.10 — re-sync the evaluation core.** `oferta.md` (216 → 611 lines),
      `auto-pipeline.md` (71 → 100), `ofertas.md`. All blockers cleared; 6 rescales
      needed. Gains: Block G at 12 signals instead of 5 (the jurisdiction tables are
      inert until then), Risk Summary, `advertised_comp` feeding `salary-gap.mjs`,
      the `_custom.md` Scoring Rules hook, and the untrusted-content directive.
      **Migrate `ofertas.md`'s custom weights to `_custom.md` first** (§3.3).

- [ ] **`templates/cv-template.html` — sync or keep?** Keeping it preserves your
      Helvetica design; syncing gains `theme-style.mjs` theming. Middle path: port
      the Helvetica choice into upstream's `--font-family` token.

- [ ] **`test-all.mjs` — ⚠️ DO NOT RUN IT AS-IS. Fixes issue
      [arossia94/career-ops#30](https://github.com/arossia94/career-ops/issues/30).**

      Our copy is the v1.7 version (331 lines). Its `scripts` array (~line 65)
      executes `normalize-statuses.mjs`, `dedup-tracker.mjs` and
      `merge-tracker.mjs` **for real, against the live `data/applications.md`** —
      no `--dry-run`, no fixture copy. That is a DATA_CONTRACT violation, and a
      silent one: the suite reports green while rows move into a `.bak` file.

      **Status of issue #30, verified 2026-08-10:**
      - *Row-deletion half — already fixed.* The v1.24 `dedup-tracker.mjs`
        (synced in `5ecfc4a`, carrying upstream's #1458 "require exact
        company+role match") removed **0 of 108 rows** when run against a
        sandbox copy of the real tracker. The specific rows the issue reported
        as lost — the Intuitive "Senior/Sr. Mechanical Design Engineer …"
        cluster and the Boston Dynamics Atlas postings — all survive. Today's
        tracker has 15 Apptronik, 11 Intuitive and 5 Tesla rows and none were
        touched.
      - *Live-mutation half — still open here.* Only `test-all.mjs` is at fault.

      **The fix is three flags, not a 13k-line sync.** All three scripts already
      support `--dry-run` (verified by running `node dedup-tracker.mjs --dry-run`
      → "(dry-run — no changes written)"), and upstream's v1.24 `test-all.mjs`
      does exactly this, with a comment describing this same failure:
      ```
      { name: 'normalize-statuses.mjs --dry-run', expectExit: 0 },
      { name: 'dedup-tracker.mjs --dry-run',      expectExit: 0 },
      { name: 'merge-tracker.mjs --dry-run',      expectExit: 0 },
      ```
      Worth also marking `verify-pipeline.mjs` as `allowFail: true`: it is
      read-only, but the v1.24 script correctly exits 1 on the three real data
      errors, which a v1.7 harness reports as "crashed".

      Until that lands: run it only in a throwaway copy —
      `cp -R . /tmp/co-test && cd /tmp/co-test && node test-all.mjs --quick` —
      and remember the v1.7-harness-vs-v1.24-scripts failures are noise. The
      `tests/` tree (115/115, and what CI actually runs) is the real coverage.

      Syncing upstream's full `test-all.mjs` remains deferred: 13,142 lines with
      149 `/5` fixtures to rescale, and it largely duplicates `tests/`.

- [ ] **`data/scan-history.tsv`** — ours is 7 columns with no header; v1.24 writes
      11 with one. Additive, so old rows keep parsing. Recommendation: leave it.

### Tasks

- [x] **Add `.playwright-mcp/` to `.gitignore`** — done 2026-08-10.

- [ ] **Update `docs/ARCHITECTURE.md`, `CUSTOMIZATION.md`, `SETUP.md`, `SCRIPTS.md`.**
      All four exist here at v1.7 and now describe a system that has changed
      substantially. ⚠️ `SCRIPTS.md` carries this fork's PR #28 `/100` migration —
      re-patch after any sync.

- [ ] **Populate `config/cv-facts.json`.** Seeded with four empty arrays, so
      `verify-cv-facts.mjs` validates nothing. Filling `allow_metrics` from real
      numbers (`$0.7M pilot`, `60+ interviews`, `±1mm`, `12-second cycle`,
      `99% OEE`, `1,000-part`, `$1.9B`, patent `US20250155056A1`) turns it into a
      genuine fabrication gate. Depends on the `profile.yml` proofread (done).

- [ ] **Launch the dashboard.** `npm run build:dashboard`, then
      `npm run serve:dashboard`. It builds and all 4 Go packages pass, but nobody
      has actually looked at it against the real 114-row tracker. Check the score
      buckets (rescaled to 90/80/70/60), the `Hired` state colour, and the report
      viewer.

- [ ] **Add 2–3 golden eval fixtures** from your own robotics reports. Upstream's
      ten are all AI-archetype JDs and measure the wrong thing. Good candidates
      where you already know the answer: OpenAI Mechanical Design 82, Charge
      Robotics 74, Carnegie Robotics ME I 27.

- [ ] **Resolve the 3 tracker errors.** Rows #51/#52/#64 point at report files not
      on disk; #38/#66/#105 are orphan reports. `verify-pipeline` exits 1 until
      then, and other tooling respects that gate.

- [x] **Delete `COMPARISON.md`** — done in `d0d15fd`. Recoverable with
      `git show 744f33a:COMPARISON.md` if the original row list is ever needed.

- [x] **Clear `.update-dismissed`** — done 2026-08-10. `update-system.mjs check`
      now returns `{"status":"up-to-date","local":"1.24.0","remote":"1.7.0"}`: this
      branch is ahead of `arossia94/main`, so no update is offered. That flips to a
      real check once this work is merged.

- [ ] **Open the PR** `update_to_1.24.0` → `main`. No longer gated — decision 1.4
      is resolved and CI is green (115/115 suites). Note the branch is based on
      `3799e59`; `main` has since advanced to `d88d8b3`, whose changes were
      reconciled by hand (commit `9413e76` plus the Step 8 / `.example`
      re-application), so the merge should be clean.

---

## 9. Notable finds

Things this upgrade uncovered that were not on the original plan:

- **`narrative.proof points:`** in `config/profile.yml` had a **space instead of an
  underscore**. The system reads `proof_points`, so all eight quantified proof
  points — MIXOT's $0.7M pilot, the ±1mm/12s inspection system, patent
  US20250155056A1, the $1.9B ADNOC agreement — were **invisible to every mode in
  every locale**. One character.

- **FEEDBACK D1 was still live.** `batch/batch-prompt.md` hardcoded upstream's six
  AI archetypes and never read `modes/_profile.md`, so batch runs would have scored
  every robotics posting against AI/LLMOps archetypes. Fixed by the v1.24 sync
  (`9dc2241`) and confirmed working in the smoke test.

- **`dashboard/internal/data/career.go` score buckets** were still `/5` after the
  dashboard sync — every application collapsed into one histogram bar. Caught by
  `validate-score-scale.mjs`, not by any test.

- **`modes/oferta.md:192`** carried a `>= 4.5` gate that this fork's own PR #28
  `/100` migration missed, as did `modes/pdf.md`'s `below 4.0/5`. Both were
  bare-decimal thresholds invisible to a `/5` grep.

- **Your `detectApi()` contributions were absorbed upstream.** BambooHR, Recruitee,
  Workable, Workday, SmartRecruiters and Rippling all exist as first-class provider
  modules — superseded by hardened versions with SSRF guards and pagination fixes,
  not lost.

- **Dover (Azalea Robotics) has no viable provider.** Cloudflare-Turnstile-protected
  SPA, API keyed on internal ids rather than the public slug. Upstream has no Dover
  provider either. The `scan_method: playwright` entry in `portals.yml` is correct;
  `docs/local-parser-cookbook.md` is the route if you want coverage.
