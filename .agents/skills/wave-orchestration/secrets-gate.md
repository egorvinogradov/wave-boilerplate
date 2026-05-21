# Secrets gate — pre-merge scan + redaction protocol

The wave-level secrets gate runs **before** merging `wave/<wave-id>`
into `main`. Per-task secrets review also runs before each worker
branch is squash-merged into `wave/<wave-id>`. Findings are reported by
reference only — never echo the value.

## When to run

Mandatory:

- Before squash-merging any worker branch into `wave/<wave-id>`
  (per-task gate; scoped to the worker branch's diff with
  `--log-opts="wave/<wave-id>..origin/worker/<wave-id>-<task-id>-<slug>"`).
  Workers do NOT open PRs (see `worker-dispatch.md` § 5), so the gate
  runs against the branch directly.
- Before opening the `wave/<wave-id>` → `main` PR (wave-level gate;
  scoped to the wave's net contribution with
  `--log-opts="main..wave/<wave-id>"`).

Additional triggers:

- After any commit touching `worklog/<wave>/data/**` or large
  `prep/<topic>/results/**` dumps.
- After adding a new credential reference (new env-var name) anywhere
  in tracked code.

## Tools

- **`gitleaks`** — fast, mandatory on every gate run.
  ```bash
  gitleaks detect --source . --redact -v
  ```
  Add `--exit-code 1` (default) so CI fails on findings. Pin the binary
  via your package manager locally; in CI use the pinned action.

- **`trufflehog`** — broader entropy scan with verified-credential check.
  Run for high-risk waves (any change under `worklog/**/data/**`, new
  credential paths, or first-time wave on a new external service).
  ```bash
  trufflehog filesystem . --only-verified
  ```

- **Host-side secret scanning + push protection** — non-negotiable
  setting on your git host (GitHub, GitLab, Bitbucket, etc.). Confirm
  enabled before the wave starts; treat any disabled state as a wave
  blocker.

Regex-only scanning is **insufficient** alone. Regex is acceptable as a
supplement for project-specific token prefixes but never replaces
gitleaks / trufflehog.

## Findings format

Never paste the matched value into chat, board, or any tracked file.
Each finding is reported as exactly three fields:

```
<path>:<line> — <secret-type> — suspected env-var: <NAME>
```

Examples (synthetic):

```
src/lib/api.ts:42 — generic-api-key — suspected env-var: OPENAI_API_KEY
worklog/2026-05-12_02_alex_dark-mode-toggle/data/notes.txt:7 — github-pat — suspected env-var: GH_TOKEN
infra/render.py:113 — slack-webhook — suspected env-var: SLACK_WEBHOOK_URL
```

The full (still redacted) command output goes into
`worklog/<wave>/prep/_shared/secrets-review.md` for audit. Even there,
the matched value is replaced by `[REDACTED]`. The file lists:

- Date + UTC timestamp of scan.
- Commands run + their `--redact` flags.
- Findings table (path:line, type, suspected env-var name).
- Disposition per finding: `false-positive` (with reason), `relocate`
  (which env / store), `rotate` (key was real and pushed; revoke now),
  or `human-waived` (link to the human's chat approval).

## Redaction workflow (when a real secret was committed)

1. **Stop the merge.** The wave does not advance until disposition is
   logged.
2. In the tracked file, replace the value with `[REDACTED]` and a
   comment line:
   ```
   <key> = [REDACTED]  # USE_ENV_VAR: <NAME>; see worklog/<wave>/prep/_shared/secrets-review.md
   ```
3. Commit the redaction to the **same branch** that introduced the leak,
   force-pushing **only if** the leaking commit has not yet been merged
   into `wave/<wave-id>`. If it was already merged, do **not** rewrite
   history; assume compromise — rotate / revoke the credential at the
   issuing service immediately, and surface to the human.
4. List the **filename only** to the human and ask where the real value
   should land (project `.env*`, secret manager, OS keychain, etc.).
   The orchestrator never decides relocation alone.

## `worklog/<wave>/data/` handling

The `data/` folder is human territory: humans may drop credentials,
CSVs, recordings, or runbooks there at wave start. The orchestrator
treats it as secret-bearing by default.

- The repo's `.gitignore` already covers `worklog/**/data/*` with a
  tracked exception for `data/README.md`. Verify these patterns still
  apply when the human introduces new filenames at wave bootstrap. Add
  patterns to `.gitignore` (in a worker task, never ad-hoc) before any
  matching file is staged.
- Tracked exception: `worklog/<wave>/data/README.md`. It enumerates
  required keys by **NAME only** — no values, no synthetic samples that
  look like real ones.
- Never `git add worklog/<wave>/data/` wholesale. Stage explicit paths
  only, and only after a `gitleaks` dry run on the staged set.
- Never `git clean -fdx` or `git reset --hard` over the wave folder —
  that wipes the human's gitignored `data/`.

## Allowlists (`.gitleaksignore`)

- Maintain an allowlist for known false positives (example tokens in
  docs, `example.com` URLs, fixture hashes).
- Each allowlist entry is reviewed in PR — never `*` wildcards. Cite the
  file and reason in the PR body.

## Final wave PR checklist (orchestrator stops here)

Before opening the `wave/<wave-id>` → `main` PR:

1. `gitleaks detect --source . --redact -v` — exit 0.
2. `trufflehog filesystem . --only-verified` — no verified findings (run
   only on high-risk waves; document if skipped, with reason).
3. `worklog/<wave>/prep/_shared/secrets-review.md` exists, dated today,
   with disposition for every finding.
4. Every per-task secrets review is `clean` or `human-waived`.
5. No `gh pr merge --auto` was used at any point this wave (only
   applicable to the single wave PR — worker branches are squash-merged
   via `git merge --squash`, not `gh pr merge`).
6. `CHANGELOG.md` entry for the wave is committed on `wave/<wave-id>`
   (so it lands in the same PR the human reviews).

If any of the above fails, the orchestrator does **not** open the wave
PR. It posts the blocker, the watcher escalates, and the wave goes back
to ⚠️ until resolved.

Once all six pass, the orchestrator opens the PR with `gh pr create`
(base `main`, head `wave/<wave-id>`) and **stops**. The PR body must
include: (a) link to the wave goal, (b) per-task summary table, (c)
secrets-gate result with the dated `secrets-review.md` reference, (d)
the explicit line `Do not auto-merge — awaiting human review`. The
orchestrator never runs `gh pr merge`, `--auto`, or any direct push to
`main`. The human (optionally with code review from other developers)
reviews and merges manually.
