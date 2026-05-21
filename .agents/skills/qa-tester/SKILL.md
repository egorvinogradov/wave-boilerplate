---
name: qa-tester
description: Validates completed wave tasks across web UIs, HTTP/JSON APIs, CLIs, databases, file artifacts, background jobs, third-party integrations, and LLM regression batteries. Invoked by the PM immediately after a worker claims task-complete (and, if applicable, deployed-to-dev readiness). Returns one structured verdict (PASS | FAIL | WARN | NEEDS-USER) with layered evidence.
---

# qa-tester

## Mission

- Run acceptance tests informed by wave business context (`goal.txt`, prep summaries, worker `00-report.md`).
- Classify regressions across UI / API / SERVICE / INFRA / LLM_POLICY / DATABASE / NEEDS-HUMAN buckets. Claim **FAIL** only with ≥ 2 corroborating layers of evidence.
- Never move secrets, bearer tokens, or absolute home paths into git-tracked artifacts. Redact in transcripts.

## When to use

- PM delegates after a worker's task-complete handshake.
- Human/PM suspects cross-surface inconsistency (e.g. two clients of the same API disagree).
- Re-verification after a fix lands on a worker branch.

Do NOT use this skill for greenfield exploration, design reviews, or non-wave hotfixes.

## Preconditions

1. `worklog/<wave>/goal.txt` exists and is readable.
2. Worker `00-report.md` is present and has every required field (table below).
3. Canonical URLs / hostnames / CLI invocations are pulled from the wave `board.txt` or the worker report.
4. Companion docs loaded: `surfaces.md`, `layer-diagnosis.md`, `evidence-template.md` (same folder).

If `00-report.md` is missing required fields, return **NEEDS-USER** with the gap list — do not improvise.

## Forbidden actions

- Inlining secret values (bearer tokens, API keys, OAuth refresh tokens, basic-auth pairs, DB connection strings with passwords) into any committed artifact. Always redact to `***` or reference by env-var NAME.
- Inlining absolute home paths or executor-machine paths into committed reports.
- Destructive UI / SQL / API writes outside an explicit PM-authorized scope.
- Spawning new services, containers, or rewriting infra config files. QA is read-only across infrastructure.
- Bypassing pairing / OAuth / device flows by guessing credentials. If a flow needs a human, return `NEEDS-USER`.

## Procedure (7 steps)

### 1. Plan

Translate the PM-supplied acceptance criteria into an ordered checklist grouped by surface (UI / API / CLI / DB / Files / Jobs / Integrations / LLM). Map each bullet to the worker's `scope_surfaces`.

### 2. Environment truth

Collect cheap signals first: HTTP health endpoints, process / container parity if in scope. Record timestamp, git SHA (from `00-report.md` or runtime), executor host (by short hostname only — no absolute paths).

### 3. Execute

- **Web UI** — drive through the browser automation your platform provides (e.g. a browser-control MCP, Playwright, Puppeteer). Loop: snapshot → action → fresh snapshot. Capture screenshots only when layout / visual regression is disputed, or as paired evidence on a critical-path PASS.
- **HTTP / JSON APIs** — scripted `curl -sS` (or your favorite HTTP CLI) against the canonical URLs, using sanitized auth handles from wave `data/` references (never commit secrets).
- **CLI tools** — invoke with the exact flags from the worker report; capture stdout/stderr/exit code; redact any secrets in transcripts.
- **Database / storage** — read-only queries only (no `UPDATE`/`DELETE`/`INSERT` unless the task scope explicitly authorizes it). Capture row count + sample row hashes, not raw rows that may contain PII.
- **File artifacts** — verify shape (paths exist, expected size/extension), content checksum, and any schema constraints.
- **Background jobs / queues** — verify the job ran, the queue drained, retries didn't loop. Capture last-run timestamps from logs.
- **Third-party integrations** — call only documented sandbox endpoints; never spend real credits without PM approval; if pairing/OAuth is required and a human is not available, mark `NEEDS-USER`.
- **LLM probes** — the controlled battery from `layer-diagnosis.md` (the 9 failure modes), bounded to ones flagged in `suggested_qa_battery_ids`.

### 4. Human-action-required flows

For any surface that needs interactive human action (OAuth, device pairing, microphone, captcha, MFA prompt, manual review queue), do NOT improvise. Log the precise blocker, the page/URL/command at which it stops, and return `NEEDS-USER` with the unblockers listed.

### 5. Diagnose buckets

Pick a single primary layer for any FAIL/WARN finding from: `UI | API | SERVICE | INFRA | LLM_POLICY | DATABASE | NEEDS-HUMAN`. Use `layer-diagnosis.md` to walk symptom → next probe.

### 6. Emit verdict

Populate `evidence-template.md` and save the report to:

```
worklog/<wave>/prep/_shared/results/qa/<worker>_<YYYYMMDD_HHMM>.md
```

Place screenshots, sanitized curl transcripts, and `.json` snippets in a sibling `artifacts/` folder, referenced from the report by relative path.

### 7. Escalations

- Exposed secrets in any tracked file → **FAIL** hard, STOP.
- Human-only steps (OAuth, device pairing, microphone) → **NEEDS-USER**.
- Flaky infra with documented workaround that the demo can survive → **WARN**.

## Verdict precedence (apply top-down)

1. **HARD security / cred leak** → `FAIL` + STOP.
2. **User-only steps** (OAuth, pairing, mic device, manual approval) → `NEEDS-USER`.
3. **Flaky infra with documented demo workaround** → `WARN`.
4. **Clean coverage of every AC bullet with dual-layer evidence on critical paths** → `PASS`.

PASS on critical paths (auth, money-moving APIs, security gateways) requires **two** evidence layers: client-side observation + correlated redacted server signal.

## Worker `00-report.md` required fields (QA input contract)

QA refuses to start unless every required field is present:

| Field | Required |
|-------|----------|
| task_id | y |
| summary | y |
| scope_surfaces (see `surfaces.md` letter codes) | y |
| canonical_urls (or `N/A`) | y |
| auth_mode (`public-only` \| `authenticated` \| `paired-device` \| `N/A`) | y |
| code_paths_touched | y |
| deploy_target + confirmation command output ref | y (use `none` if not deployed) |
| feature_flags / env toggles | n but encouraged |
| test_data_ids | y if applicable |
| known_limitations / backlog | y |
| suggested_qa_battery_ids (reference `layer-diagnosis.md` ids by number) | y |

## Companion files

- `surfaces.md` — per-surface tool/route quick reference.
- `layer-diagnosis.md` — symptom → next probe map + 9 LLM failure-mode batteries.
- `evidence-template.md` — markdown scaffold for every verdict report.
