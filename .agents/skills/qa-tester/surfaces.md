# surfaces.md — per-surface test matrix

Compact reference. For LLM regressions, see `layer-diagnosis.md`.

Letter codes used in `00-report.md:scope_surfaces` and worker prompts:
`A`=Web UI, `B`=HTTP/JSON API, `C`=CLI, `D`=Database/storage,
`E`=File artifacts, `F`=Background jobs / queues, `G`=Third-party
integrations, `H`=LLM / agent behavior, `I`=Infra read-only,
`J`=Repo / skill correctness.

## A. Web UI

- **Primary tool**: a browser automation MCP / library your platform supports (e.g. Cursor's `cursor-ide-browser`, Playwright, Puppeteer). Loop: list tabs → lock → navigate → snapshot → action → fresh snapshot.
- **Screenshots**: only when layout / visual regression is disputed, or as paired evidence on a critical-path PASS.
- **Flows to cover**:
  - Login / session cookies. Verify cookie attributes (`HttpOnly`, `Secure`, `SameSite`) via response headers, not DOM.
  - Critical interactive flows: form submit, navigation, async state updates.
  - Streaming / live-update render — first-token / first-event latency and final closure.
  - Voice / camera / hardware affordances → usually `NEEDS-USER` (device-bound).
- **Fallback** when the browser MCP is flaky: capture a failure screenshot first, then deterministic `curl` + source-bundle grep. Document the MCP failure in the evidence file.

## B. HTTP / JSON APIs

- **Endpoints**: pull canonical URLs from the worker `00-report.md`. Probe `/health`, the AC-listed routes, and any `*_status` rollups.
- **Patterns**:
  - Sanitized auth references from wave `data/` notes — never commit raw secrets.
  - Cross-check schema drift: send a known-good request, assert response shape against the documented contract.
  - Probe idempotency: replay the same request with the same request id; assert no duplicate side-effects.
- **Cycle through**: per-service `/health` endpoints, observability ingest smoke (single trace, look for it back in the dashboard), rate-limit headers.

## C. CLI tools

- Invoke with the exact flags from the worker report. Capture stdout, stderr, exit code, and any side-effect output files.
- Verify help text matches documented surface (`--help`, `-h`).
- Confirm exit codes: `0` on success, non-zero on documented failure modes.
- Redact any secrets in transcripts before saving to `artifacts/`.

## D. Database / storage

- **Read-only by default**. Capture row count + sample row hashes — not raw rows that may contain PII.
- Verify scoping: per-tenant / per-agent / per-user queries return only the scope's data.
- Compare read vs write trail when chart/list disagrees with expected: latest N rows, ordering by `created_at`/`updated_at`.
- For migrations: confirm the worker-reported version matches DB-side `schema_migrations` (or your equivalent).

## E. File artifacts

- Verify shape: paths exist, expected size/extension, checksum if the AC pins one.
- For configuration files: parse cleanly (YAML/JSON/TOML), required keys present.
- For generated code: spot-check that the schema matches the source-of-truth (codegen drift is common).

## F. Background jobs / queues

- Verify the job ran (last-run timestamp).
- Queue depth + retry count not spiking.
- For cron-like jobs: next-run is scheduled, not paused.
- Tail logs (bounded, e.g. `--tail=200`) for unhandled exceptions during the test window.

## G. Third-party integrations

- Use **documented sandbox endpoints** when available. Never spend real credits without PM approval.
- For OAuth / pairing / device flows: if the worker report says `paired-device`, expect a `NEEDS-USER` outcome unless the human has pre-paired.
- Validate webhook reachability with a single ping; verify signature/auth headers.
- Confirm rate-limit awareness in the worker code (look for backoff / retry-after handling).

## H. LLM / agent behavior

- Drive from the worker's `suggested_qa_battery_ids` (referencing `layer-diagnosis.md` failure-mode ids 1–9).
- Observe cross-surface duplicates (same prompt on two channels must yield consistent shape).
- Correlate traces in your observability tool of choice when instrumentation is in scope.
- Distinguish **policy decline** ("tool not available", `400`/`403` from allowlist) from **infrastructural failure** (timeout, 401, `502`). Use both HTTP status and tool-call telemetry.

## I. Infra (read-only probes only)

- **Read-only**: `uname -a`, `df -h`, `free -h`, process listing, container listing, listener parity, bounded log tails.
- Correlate reverse-proxy timeout history vs slow 504s.
- Restic / backup freshness (if claimed in task scope).
- Container restart loops (`docker ps --filter status=restarting` or equivalent for your runtime).
- Never `install`, write, or modify anything on the host without explicit PM-authorized scope.

## J. Repo / skill correctness

- Spot-check SKILL frontmatter parses cleanly (YAML valid, `name` matches folder).
- Confirm `metadata` blocks (if any) align with the skill's actual tool / env needs.
- When QA scope includes authoring validation, verify supporting files referenced in `SKILL.md` actually exist.

## Quick routing table

| Symptom surface | Try first | Then | Last |
|-----------------|-----------|------|------|
| UI region broken | Browser snapshot | Network panel via MCP | Server log of serving app |
| Auth fails | Curl health + login | Inspect cookies | Check reverse-proxy auth block |
| Integration silent | Verify creds present | Send canned probe | NEEDS-USER if pairing required |
| Slow upstream | Clocked request id | Distributed trace | Container log tail |
| Search/list miss | Direct API curl | Token scoping check | Index ingest logs |
| Tool "not connected" | Check allowlist load | Distinguish policy vs missing | Service `/health` |
