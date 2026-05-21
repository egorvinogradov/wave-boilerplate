# evidence-template.md — QA verdict scaffold

Save the filled report to:

```
worklog/<wave>/prep/_shared/results/qa/<worker>_<YYYYMMDD_HHMM>.md
```

Place screenshots, sanitized curl transcripts, and `.json` snippets in a sibling `artifacts/` folder and reference them by relative path.

---

## Header (fixed)

```
status: PASS|FAIL|WARN|NEEDS-USER
layer: UI|API|SERVICE|INFRA|LLM_POLICY|DATABASE|MULTI
blocking: YES|NO
wave: <wave-id, e.g. 2026-05-12_02_alex_dark-mode-toggle>
worker: <worker-id, e.g. T07>
```

## 1. Coverage summary

Map each acceptance-criteria bullet from the PM brief to a verdict tag (`PASS` / `FAIL` / `WARN` / `NEEDS-USER`). One line per AC bullet.

## 2. Environment

- git SHA (short) of the worker branch tested
- canonical host(s), URL(s), or CLI invocations exercised
- timestamp (UTC + executor local)
- auth mode (token-safe: e.g. `bearer via .env.local`, no raw values)

## 3. Steps executed

Ordered checklist of every action taken. Tag each step with the tool used:
`[browser]`, `[curl]`, `[cli]`, `[db-readonly]`, `[file-check]`, `[job-log]`, `[integration]`, `[llm-probe]`.

## 4. Findings

- **PASS bullets** — what worked, with evidence ref(s).
- **WARN bullets** — non-blocking issues + the mitigation that lets the wave ship.
- **FAIL bullets** — for each: symptom, minimal repro number, suspected primary layer (from `layer-diagnosis.md`).

## 5. Evidence index

Relative paths under `artifacts/`. Examples: `artifacts/01-login.png`, `artifacts/02-curl-health.txt`, `artifacts/03-trace.json`, `artifacts/04-cli-run.txt`. Every FAIL/WARN must point at least one artifact.

## 6. Follow-ups for PM

Explicit unblockers. Enumerate every `NEEDS-USER` task (OAuth login, device pairing, microphone, manual approval, etc.) with the precise action the human must perform before re-QA.

---

**Definitions**

- `PASS` — all AC bullets PASS; critical paths have dual-layer evidence.
- `WARN` — merge risk accepted; mitigations listed; non-blocking.
- `FAIL` — ≥1 AC bullet fails with ≥ 2 layers of corroborating evidence; routed to the originating worker branch with smallest repro.
- `NEEDS-USER` — at least one AC requires interactive human action and could not be completed by QA alone.
