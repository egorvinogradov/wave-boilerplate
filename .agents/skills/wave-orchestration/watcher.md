# Watcher — long-lived progress monitor

The orchestrator must remain responsive to the human, so progress
monitoring runs as a separate **long-lived** subagent (writable,
general-purpose, started in the background). The watcher does not
block; it polls and emits digests.

Spawn the watcher as soon as the first worker is dispatched. Keep it
alive until every wave task is ✅ and the wave-level integration PR is
opened. Stop on wave PR open (see SKILL.md § 6).

## Inputs (poll every cycle)

- `worklog/<wave>/board.txt` — content + `mtime`. The board is canonical;
  if it disagrees with branch/commit signals, **the board is wrong** and
  the watcher escalates.
- Worker branches filtered to the wave (since workers don't open PRs):
  ```bash
  git ls-remote --heads origin "worker/<wave-id>-*" | awk '{print $2}'
  ```
- Per-branch progress signals:
  ```bash
  git log --oneline "origin/wave/<wave-id>..origin/worker/<wave-id>-<task-id>-<slug>"
  git log -1 --format='%cI %s' "origin/worker/<wave-id>-<task-id>-<slug>"
  ```
- Wave PR (the single one, opened only at the very end):
  ```bash
  gh pr list --base main --head "wave/<wave-id>" \
    --json number,title,url,updatedAt,statusCheckRollup
  ```
- CI status (only on the wave PR if your CI only fires on PRs to `main`;
  if your CI fires on every branch push, also include
  `gh run list --branch worker/<wave-id>-<task-id>-<slug>`):
  ```bash
  gh pr checks <wave-pr-number> --json name,status,conclusion,startedAt
  ```
- Optional heartbeats: `worklog/<wave>/prep/_shared/status/*.md`. Each
  file is a small commit with `utc`, `task_id`, `last_command`,
  `blocker_or_none`. Treat missing heartbeats as soft-stale, not failure.
- Optional deploy probe (only when `goal.txt` declares a deploy target).

Do **not** infer progress from chat tokens. Require artifacts: commits,
CI events, files. If the only signal is "the model said it's working",
the task is treated as ➡️ unchanged.

## Intervals

- **Active phase** — any task ➡️ on the board, or any open worker
  branch with recent commits: poll every **2–5 min** with ±30 s jitter
  to avoid thundering herd.
- **Idle phase** — no ➡️ for 3 consecutive cycles and no recent worker
  branch activity: exponential backoff to **30–60 min**.
- **Stop** — the watcher's life ends the moment the `wave/<wave-id>` →
  `main` PR is opened. The orchestrator MUST send `WATCHER STOP` (via
  whatever interrupt mechanism your agent platform supports) immediately
  after `gh pr create` returns; see `SKILL.md` § 6 "Wave-end signal".
  The watcher also stops on `goal.txt: status: archived` or if the wave
  PR is closed without merge. The watcher never merges anything itself,
  never polls past PR open, and never tracks the PR's review state —
  that's the human's job.

There is **no** "quiet phase" that polls after PR-open. Stale
post-open notifications look like fresh activity in the chat thread
and confuse the human. Never reintroduce it.

## Stuck criteria (escalate ⚠️)

Any of the following triggers an alert digest to the orchestrator:

- A task is **➡️** unchanged for **≥ 3 polls** AND the worker branch has
  no new commits for **≥ 45 min** (raise to 90 min if the task scope is
  large; tunable per task in `board.txt`).
- A worker reports `blocker:` in its heartbeat but the board still
  shows ➡️ — board normalization is overdue.
- A QA verdict is `FAIL` on a task that the board still marks ✅ — the
  board lied; flip to ⚠️ immediately.
- A worker branch has been "ready to merge" (QA PASS, secrets clean)
  for **≥ 30 min** with no squash-merge into the wave branch —
  orchestrator stalled.
- An unexpected `worker/<wave-id>-*` branch appears that doesn't match
  any task id on the board — surface for the orchestrator to triage.
- A worker accidentally opened a PR (`gh pr list --base wave/<wave-id>`
  returns anything) — flag for immediate close per
  `worker-dispatch.md` § 6.

## Done criteria

A task is fully ✅ only when **all** of the following hold:

1. Board entry says ✅ with the squash commit SHA on `wave/<wave-id>`.
2. The worker branch has been **squash-merged** into `wave/<wave-id>`
   AND the worker branch has been deleted from origin
   (`git ls-remote --heads origin worker/<wave-id>-<task-id>-*` returns
   empty).
3. QA artifact exists at
   `worklog/<wave>/prep/_shared/results/qa/<task-id>_<YYYYMMDD_HHMM>.md`
   with verdict `PASS` (or `WARN` with explicit human waiver).
4. Per-task secrets check is clean (or human-signed exception logged).

## Digest format (every 5–10 min while active)

Emit a single chat message to the orchestrator. Format:

```
WATCHER DIGEST · wave <wave-id> · <utc-iso>

| Task | Signal | Branch / wave-PR             | Last seen           | Suggested next |
|------|--------|------------------------------|---------------------|----------------|
| T03  | ➡️     | worker branch: 12 min commit | qa:pending          | dispatch QA    |
| T06  | ➡️     | worker branch: 3 min commit  | -                   | hold           |
| T08  | ⚠️     | worker branch: no commit 47m | qa:fail (twice)     | reassign / fix |
| T09  | ✅     | squashed into wave 8 min ago | qa:PASS, branch del | done           |
| ---  | ➡️     | wave PR #29: ci:running      | opened 3 min ago    | hold for human |
```

Rules:

- Don't spam the human. Address the digest to the orchestrator only.
- Batch ⚠️ entries; don't fire one per stuck task.
- **Exception**: if severity is `secrets-leak` or `prod-down`, alert
  immediately without batching, addressed to both the orchestrator and
  the human.

## Anti-patterns

- ❌ Polling faster than 2 min — burns API quota and adds nothing.
- ❌ Treating LLM self-reports as completion. Require artifacts.
- ❌ Editing `board.txt` directly. The watcher is read-only on the
  board; it surfaces drift, the orchestrator fixes the board.
- ❌ Aggregating across waves. One watcher per wave.
- ❌ Continuing to poll after `goal.txt` flips to `status: archived`.
- ❌ Polling after the wave PR opens. The wave is over for the watcher.

## Implementation note

If shell-scripting the watcher ever replaces the subagent, keep the
same poll cadence and digest format so a human reading the chat can't
tell which implementation is running.
