# Worked examples

Four short illustrative first waves, one per project class. Each shows `goal.txt`, a sample `board.txt` after PM decomposition, and 1–2 `prep/<topic>/questions.txt` files. The examples are **illustrative, not exhaustive** — your actual `board.txt` will have more detail per task.

Folder names use `<your-handle>` as the author slot; replace with your real handle.

---

## A. Next.js web app feature — add a dark mode toggle

Folder: `worklog/2026-05-12_01_<your-handle>_dark-mode-toggle/`

### `goal.txt`

```
owner:               <your-handle>
integration_branch:  wave/2026-05-12_01_<your-handle>_dark-mode-toggle
deploy_target:       staging
success_definition:  A header toggle that flips theme without a flash of wrong theme on first paint, preference persists, prefers-color-scheme is respected on first visit.

Users want dark mode. Add a toggle in the site header that persists their
preference and falls back to the OS-level prefers-color-scheme on first
visit. No flash-of-wrong-theme on initial render. Tailwind-based.

In scope:
- Theme state + persistence (cookie OR localStorage — decide in prep/theme-system).
- Toggle component in the header.
- Per-component dark: variants for the homepage, app shell, and existing forms.

Non-goals:
- A theme picker beyond light/dark (no custom palettes).
- Theming for the admin app (separate wave).

Detailed asks: prep/theme-system/questions.txt
```

### `prep/theme-system/questions.txt` (human-authored)

```
- Cookie vs localStorage for theme persistence? What about SSR hydration?
- How do we avoid flash-of-wrong-theme on first paint? Inline <script> in <head>?
- Tailwind dark: variant strategy — class-based or media-query-based?
- Any a11y constraints we should encode (prefers-contrast, prefers-reduced-motion handoff)?
```

### Sample `board.txt` after PM decomposition

```
# Wave:    2026-05-12_01_<your-handle>_dark-mode-toggle
# Branch:  wave/2026-05-12_01_<your-handle>_dark-mode-toggle
# Updated: 2026-05-12T14:20:00Z
# Icons:   ✅ done · ➡️ in-progress · ⚠️ needs input · ⏳ blocked

➡️ T01 · theme provider + persistence (worker, worker/...-T01-theme-provider)
       Files: src/lib/theme.ts, src/app/layout.tsx
       DOD:   useTheme() hook; cookie-based; no FOUC; prefers-color-scheme fallback.

⏳ T02 · header toggle component (worker, worker/...-T02-header-toggle)
       Files: src/components/ThemeToggle.tsx, src/components/Header.tsx
       DOD:   Toggle visible, accessible label, calls useTheme().toggle().
       Depends on T01.

⏳ T03 · dark: variants across home + app shell (worker, worker/...-T03-dark-variants)
       Files: src/app/page.tsx, src/app/(app)/layout.tsx, src/styles/*
       DOD:   Both routes pass visual diff in light AND dark.
       Depends on T01.

⏳ T04 · CHANGELOG + screenshots (PM)
       DOD:   CHANGELOG.md entry; before/after screenshots in PR body.
```

---

## B. Python ETL pipeline — daily CSV → Parquet job

Folder: `worklog/2026-05-12_01_<your-handle>_csv-import/`

### `goal.txt`

```
owner:               <your-handle>
integration_branch:  wave/2026-05-12_01_<your-handle>_csv-import
deploy_target:       none
success_definition:  A scheduled job that picks up new vendor CSVs from S3, validates, transforms, writes Parquet partitioned by date, and emits a summary metric.

Vendor drops daily CSVs into s3://<our-bucket>/inbox/<vendor>/YYYY-MM-DD.csv.
Build a pipeline that:
1. Validates schema (column names + types) against a frozen contract.
2. Cleans known mess (trailing whitespace, mixed-case enum values).
3. Writes Parquet to s3://<our-bucket>/curated/<vendor>/date=YYYY-MM-DD/.
4. Emits row count + error count to our metrics endpoint.

In scope: the pipeline + a CLI to backfill historical dates.
Non-goals: dashboards, alerting, downstream consumers (separate waves).

Detailed asks:
- prep/schema-contract/questions.txt
- prep/error-handling/questions.txt
```

### `prep/schema-contract/questions.txt` (human-authored)

```
- Where does the schema live? Pydantic model, JSON Schema, dbt-style YAML?
- How do we version it? Renames vs additions vs removals?
- What's the policy on extra unknown columns — drop, fail, warn?
- Vendor occasionally renames columns silently. Detection strategy?
```

### Sample `board.txt` after PM decomposition

```
# Wave:    2026-05-12_01_<your-handle>_csv-import
# Branch:  wave/2026-05-12_01_<your-handle>_csv-import
# Updated: 2026-05-12T14:20:00Z

➡️ T01 · schema model + validator (worker)
       Files: src/schemas/vendor.py, tests/test_vendor_schema.py
       DOD:   Pydantic model; ValidationError on missing/typed-wrong columns; tests cover all column types.

➡️ T02 · S3 source → Parquet writer (worker)
       Files: src/io/s3_csv.py, src/io/parquet_writer.py, tests/test_io.py
       DOD:   Reads CSV from s3, writes Parquet by date; idempotent on rerun.

⏳ T03 · cleaning transforms (worker)
       Files: src/transforms/clean.py, tests/test_clean.py
       DOD:   Whitespace + enum normalization; transforms covered by tests.
       Depends on T01.

⏳ T04 · backfill CLI (worker)
       Files: src/cli/backfill.py
       DOD:   `python -m src.cli.backfill --vendor X --from 2026-01-01 --to 2026-05-01` works.
       Depends on T01, T02, T03.

⏳ T05 · CHANGELOG + README run-section (PM)
```

---

## C. Single AI agent / prompt engineering project — customer-support triage bot

Folder: `worklog/2026-05-12_01_<your-handle>_triage-bot/`

### `goal.txt`

```
owner:               <your-handle>
integration_branch:  wave/2026-05-12_01_<your-handle>_triage-bot
deploy_target:       none
success_definition:  Given a customer email, the agent classifies it into {billing, technical, refund-request, other}, drafts a one-paragraph reply suggestion, and flags PII. End-to-end eval on the labeled set lands ≥85% category accuracy.

We have 200 labeled customer emails. Build an agent that classifies +
drafts a reply suggestion. Includes a small eval harness that runs the
labeled set, reports per-class precision/recall, and flags any PII the
agent didn't redact.

In scope: prompts, structured output, eval harness, the 200-email run.
Non-goals: production deployment, inbox integration, training data
expansion.

Detailed asks: prep/prompt-strategy/questions.txt
```

### `prep/prompt-strategy/questions.txt` (human-authored)

```
- Single-shot classify+draft vs two-stage (classify then draft)?
- Few-shot examples — how many and chosen how (representative, hard cases)?
- Output schema — function calling, JSON mode, or pydantic-via-instructor?
- PII detection — regex baseline, model-based, or both?
- Eval: what's the failure mode of "looks good but wrong category"?
```

### Sample `board.txt` after PM decomposition

```
# Wave:    2026-05-12_01_<your-handle>_triage-bot
# Branch:  wave/2026-05-12_01_<your-handle>_triage-bot
# Updated: 2026-05-12T14:20:00Z

➡️ T01 · prompt + output schema (worker)
       Files: src/prompts/triage.py, src/schemas/triage.py
       DOD:   System prompt + 4 few-shot examples; pydantic output schema; sample-of-5 sanity check.

➡️ T02 · agent runner (worker)
       Files: src/agent.py, tests/test_agent.py
       DOD:   classify_and_draft(email) -> TriageResult; mocked LLM in tests.

⏳ T03 · eval harness (worker)
       Files: src/eval/run.py, src/eval/metrics.py
       DOD:   Reads labeled CSV, runs agent, emits per-class P/R + confusion matrix + PII-leak count.
       Depends on T01, T02.

⏳ T04 · run on 200-email set + write-up (worker)
       Files: prep/prompt-strategy/results/T04/00-report.md, eval-output/<timestamp>.json
       DOD:   Numbers + qualitative failure-mode breakdown.
       Depends on T03.

⏳ T05 · CHANGELOG + README "how to run eval" (PM)
```

---

## D. CLI tool — `monorepo-scan` to surface stale dependencies

Folder: `worklog/2026-05-12_01_<your-handle>_monorepo-scan/`

### `goal.txt`

```
owner:               <your-handle>
integration_branch:  wave/2026-05-12_01_<your-handle>_monorepo-scan
deploy_target:       none
success_definition:  `monorepo-scan ./` walks the repo, finds every package.json/requirements.txt/Cargo.toml/go.mod, and emits a colored table of dependencies that are ≥N major versions behind upstream. Exit code: 0 (none stale), 1 (any stale ≥ severity threshold).

A small CLI that surfaces stale dependencies across mixed-language
monorepos. Read-only, no auto-updating. Output: terminal table + JSON
(via --json).

In scope: JS/Python/Rust/Go ecosystems. Severity = major-version delta.
Non-goals: security advisories (separate wave), auto-update PRs.

Detailed asks: prep/registry-lookups/questions.txt
```

### `prep/registry-lookups/questions.txt` (human-authored)

```
- Public registry endpoints: npm, PyPI, crates.io, proxy.golang.org. Auth needed for any?
- Rate limits and how we cache (file-based, TTL)?
- Lockfile vs manifest as source of truth — which one drives "current version"?
- How do we handle pre-release / dev versions in the delta calc?
```

### Sample `board.txt` after PM decomposition

```
# Wave:    2026-05-12_01_<your-handle>_monorepo-scan
# Branch:  wave/2026-05-12_01_<your-handle>_monorepo-scan
# Updated: 2026-05-12T14:20:00Z

➡️ T01 · manifest discovery walker (worker)
       Files: src/discover.rs, tests/discover.rs
       DOD:   Walks tree, returns Vec<ManifestRef>; ignores node_modules/.venv/target/vendor.

➡️ T02 · per-ecosystem parsers (worker)
       Files: src/parsers/{npm,pypi,cargo,gomod}.rs, tests/parsers.rs
       DOD:   Each parser yields Vec<DependencyRef> from its manifest type.

⏳ T03 · registry client + cache (worker)
       Files: src/registry.rs, src/cache.rs
       DOD:   Pluggable client per ecosystem; file-based cache with 24h TTL; respects rate limits.
       Depends on T02.

⏳ T04 · delta + severity + reporter (worker)
       Files: src/delta.rs, src/report/{table,json}.rs
       DOD:   `monorepo-scan ./` and `monorepo-scan --json ./` work end-to-end on a fixture monorepo.
       Depends on T01, T02, T03.

⏳ T05 · README + CHANGELOG + sample fixture (PM)
```

---

## Patterns to notice across all four

- **2–5 worker tasks per wave**. Smaller is fine; bigger usually means you're trying to do two waves at once.
- **Each task owns a disjoint set of files**. The PM tracks this in `prep/_shared/04-files-touched-matrix.md`. No two T-rows share a file.
- **The PM's own tasks** (CHANGELOG, README, integration commit) get task IDs too.
- **Dependencies are explicit** (`Depends on T01`). The PM uses them to gate worker dispatch.
- **DOD lines are user-visible outcomes**, not internal artifacts ("a CLI exit code", "a passing test", "a visible UI element"), not "wrote some code".
