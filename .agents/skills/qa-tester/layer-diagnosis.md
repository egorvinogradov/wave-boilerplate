# layer-diagnosis.md — symptom → next probe + LLM batteries

## How to use

1. Note the **first observed symptom** (where in the stack the user/PM saw it).
2. Walk the **ladder** below from the matching row until two layers corroborate.
3. Pin a **single primary bucket** for the verdict; record secondary contributors as bullets.

## Layered diagnosis ladder

| Observed symptom | First probe | Second probe | Third probe | Primary bucket if confirmed |
|------------------|-------------|--------------|-------------|------------------------------|
| Blank/broken UI region | Browser snapshot (DOM presence) | Network request status | Server log of serving app | UI |
| 401 / 403 on protected route | Curl with sanitized creds | Inspect server auth middleware | App-side auth middleware logs | API |
| Streaming stalls mid-response | Browser network trace | Direct curl to backend | Upstream service timeline / traces | SERVICE or API |
| Tool / integration "not connected" | Worker's report `auth_mode` + allowlist | Service `/health` endpoint | Policy / system prompt inspection | LLM_POLICY |
| Slow / 504 across service mesh | Clocked request id | Distributed trace spans | Reverse-proxy timeout history | INFRA |
| Search miss / wrong scope | Direct search API curl with token | Token scoping per caller | Index freshness / last-rebuild time | DATABASE |
| Background job silent | Run log tail | Queue depth + retry count | Worker process health | SERVICE or INFRA |
| Wrong data in chart/list | UI render vs API response | API response vs DB read | DB write trail (last N rows) | DATABASE |
| LLM refuses sensible request | Compare equivalent prompts in two locales | Per-agent system prompt diff | Tool allowlist gating | LLM_POLICY |
| Voice / camera / hardware flow broken | NEEDS-USER unless device QA approved | — | — | NEEDS-HUMAN/device |
| Secret in tracked file | `git grep` over wave dir | Confirm filename + scope | — | SECURITY → FAIL hard |

## Buckets — pick ONE primary

- **UI** — render / state / route only; backend unchanged.
- **API** — app server, gateway, auth middleware, headers, cookies.
- **SERVICE** — upstream service health, schema drift, allowlist load.
- **INFRA** — container restart, reverse proxy timeout, DNS, TLS, CDN.
- **DATABASE** — query result wrong, ingest stale, scoping mis-set, migration drift.
- **LLM_POLICY** — system prompt, agent config, per-agent tool gate.
- **NEEDS-HUMAN/device** — OAuth, device pairing, microphone, manual approval.

---

## LLM failure-mode batteries (1–9)

Each entry: **symptoms** → **targeted probes**. Reference by id (e.g. `battery 3 — tool-loop churn`) in `suggested_qa_battery_ids` and in evidence reports. Skip the LLM batteries entirely if your wave has no LLM surface.

### 1. Cross-language fidelity

- **Symptoms**: unsolicited preamble in language A on a session conducted in language B; mixed-language tool arguments; etiquette fragments leaking between locales.
- **Tests**:
  - Identical instruction in language B only — assert no language-A leakage.
  - Abrupt language flip mid-thread — assert single-turn switch, no ghost suffix.
  - Locale-specific unicode idempotency prompts — repeat to confirm stable handling.

### 2. Policy vs capability confusion

- **Symptoms**: "tool not connected" is ambiguous — true missing integration vs conservative system-prompt refusal.
- **Tests**:
  - Deterministic tool-necessary prompts (DB lookup, email draft, file fetch).
  - Cross-check tool allowlists by inspecting **route names / booleans only** — never dump secret values.
  - Confirm the failure mode produces a different signature in logs (policy = clean refusal text; missing integration = absent tool call).

### 3. Tool-loop churn

- **Symptoms**: long latency, duplicated tool fan-out, escalating unnecessary calls.
- **Tests**:
  - Minimal-tool-path prompts.
  - Forbid multi-hop synonyms in the prompt.
  - Observe round count + per-turn duration; compare against the p95 budget on the wave board.

### 4. Tool hallucination / invalid parameter shapes

- **Symptoms**: calls to tools not in the allowlist, or schema drift mismatches surfaced as 400/422 silently swallowed.
- **Tests**:
  - Prompts that require exact tool schema fields.
  - Grep server logs for structured 4xx errors and assert non-zero rate matches what UI shows.

### 5. ReAct / scaffolding leak

- **Symptoms**: user-visible internal traces ("Working • tool exec ✓", chain-of-thought fragments).
- **Tests**:
  - Greeting + tool-required greeting sequences.
  - Assert forbidden diagnostic patterns are absent from the user-visible channel.

### 6. Stateful memory abuse

- **Symptoms**: unnecessary memory writes each turn, token bloat, latency growth.
- **Tests**:
  - Repeat identical benign prompt N times.
  - Assert stable truncated context growth — not unbounded.

### 7. Numeric / voice interplay

- **Symptoms**: TTS skips or mangles decimals, comma vs period locale issues.
- **Tests**:
  - Separate numeric stress prompts from the spoken demo path unless device QA is approved.
  - Compare same numeric content in text channel vs voice channel.

### 8. SSRF / egress confusion (browsing tools)

- **Symptoms**: mis-attributed fetch errors (captcha vs WAF vs DNS), allowed-domain failures.
- **Tests**:
  - Controlled allowed-domain fetch must succeed.
  - Controlled disallowed-domain fetch must fail closed predictably (no silent fallback).

### 9. Multi-step bridging delays & idempotency

- **Symptoms**: 504 vs slow 200; duplicate messages across a relay; retried requests double-acting.
- **Tests**:
  - Strict request-id determinism on retried request.
  - Clocked end-to-end threshold per wave board.
  - Cold-start awareness: first-call spikes are not regressions if first-call only.

## Reporting rule

- A FAIL on any LLM battery must cite **two** layers: prompt/response transcript + server-side trace or log excerpt (redacted).
- A WARN is acceptable when the failure is non-deterministic but reproducible at >20% rate AND has a workaround in the worker's `known_limitations`.
