---
name: wave-orchestration
description: Run a development wave end-to-end as the orchestrator (PM) — ingest goal/prep, fan out research, freeze a vision, build a board, dispatch worker subagents in isolated git worktrees, watch for stalls, gate secrets, and integrate via a single PR. Invoke when the human says "start a wave", "implement this wave", "kick off wave", "orchestrate prep folder", or hands you a `worklog/<wave>/` directory.
---

# wave-orchestration

The full Project-Manager playbook for an AI-first wave under `worklog/<wave>/`.
This file is the **router**. The detailed procedures live in the four
companions next to it. Read this file first, then jump to the relevant
companion when you start that phase.

External dependencies:

- `git` ≥ 2.5 (for `git worktree`).
- `gh` CLI authenticated for your repo (PR creation, CI inspection, branch
  filtering for the wave). If you don't use GitHub, replace `gh` usage with
  your provider's equivalent (`glab` for GitLab, `tea` for Gitea, the
  Bitbucket CLI, etc.) and adjust the URLs/commands accordingly.
- `gitleaks` (mandatory pre-merge); `trufflehog` (high-risk waves only).

## When to use

Trigger phrases (verbatim or paraphrased) from the human:

- "start a wave" / "start the wave"
- "implement this wave" / "implement the wave"
- "kick off wave" / "kick off the wave"
- "orchestrate prep folder" / "orchestrate the wave"
- "you are the PM for `worklog/<YYYY-MM-DD_NN_<author>_<task-keyword-hint>>/`"

Situations:

- A folder `worklog/<wave>/` exists with a human-authored `goal.txt`,
  empty-ish `board.txt`, and one or more `prep/<topic>/questions.txt`.
- The human asked you (the parent thread) to act as orchestrator while
  research / workers / QA run as subagents.
- A prior wave was paused and the human asks you to resume it.

Don't use for:

- Single-task code edits with no `worklog/<wave>/` skeleton — just edit.
- Personal scratch experiments under `tmp/` (gitignored, never canonical).

## Scaffold on `main`, branch on implementation

A pure scaffold (edits only inside `worklog/<wave-id>/` — `goal.txt`,
`board.txt`, `prep/**`, `_shared/**`, optional `README.md`; zero edits
outside that folder) commits directly to `main` — no branch. This keeps
every queued/parked wave visible side-by-side in the human's local
checkout. Cut `wave/<wave-id>` off `main` only when implementation begins:
the first non-`worklog/<wave-id>/**` edit lands, the first worker
subagent is dispatched, or the human says "start the wave". Parked
scaffolds stay on `main`.

## Procedure (router)

The canonical wave home is **always** `worklog/<wave>/` — committed,
PR-integrated, never `tmp/`. Each phase below maps to a companion file
in this directory. Follow them in order.

1. **Bootstrap the wave** → see `bootstrap.md`.
   Ingest `goal.txt` + every `prep/<topic>/questions.txt`, fan out one
   research subagent per topic (use a writable subagent type, **not** a
   read-only "explore" type — read-only agents cannot write
   `00-summary.md`), spawn the Product subagent for
   `prep/_shared/00-vision.md`, decompose into tasks, write `board.txt`.

2. **Dispatch workers** → see `worker-dispatch.md`.
   Cut the integration branch `wave/<wave-id>` from `main`, then per task
   cut `worker/<wave-id>-<task-id>-<slug>` and create an isolated
   `git worktree`. Hand each worker the paste-ready prompt template that
   includes disjoint file ownership, the required `00-report.md` schema,
   the English-output rule, and the **push-only** step (workers do NOT
   open PRs — orchestrator squash-merges from the worker branch and
   deletes it from origin so the wave shows exactly one PR).

3. **Watch progress** → see `watcher.md`.
   Run a long-lived watcher subagent that polls `board.txt`, `gh pr list`
   for the wave PR, `gh pr checks`, and optional
   `prep/_shared/status/*.md`. Active 2–5 min, quiet 15 min, idle backoff
   30–60 min. Escalate ⚠️ on staleness, repeat CI failures, or
   QA-failed-but-board-✅. Emit a digest every 5–10 min.

4. **Gate secrets before merge** → see `secrets-gate.md`.
   Run `gitleaks detect --source . --redact -v` on `wave/<wave-id>` before
   the final merge to `main`. Add `trufflehog filesystem . --only-verified`
   for high-risk waves (any change under `worklog/**/data/**` or new
   credential paths). Record findings as `path:line — type — suspected
   env-var name` in `prep/_shared/secrets-review.md`. Never echo values.

5. **Integrate (one PR per wave, stop at PR — human merges to `main`).**
   For each worker task, run `git merge --squash` from the orchestrator's
   primary worktree (which sits on `wave/<wave-id>`), commit with a
   conventional `T<NN>: …` subject, push to `wave/<wave-id>`, then
   `git push origin --delete worker/<wave-id>-<task-id>-<slug>` so the
   worker branch leaves no PR-shaped trace on the host. Pre-conditions per
   `worker-dispatch.md` § 5: QA PASS (or WARN + waiver), per-task
   secrets check clean, files-touched-matrix discipline upheld. Once all
   tasks are ✅ and the wave-level secrets gate passes, write the dated
   `CHANGELOG.md` entry on `wave/<wave-id>`, push, and open **the only
   PR of the wave** — `wave/<wave-id>` → `main` — with `gh pr create`.
   **Stop there.** The orchestrator never merges the wave PR to `main` —
   the human (optionally with code review from other developers) reviews
   and merges.

6. **Wave-end signal (mandatory; non-negotiable).**
   Immediately after `gh pr create` returns the PR URL, the orchestrator
   MUST do these three things, in this order, in a single chat message:

   1. **Stop the watcher** — send `WATCHER STOP` to the watcher subagent
      (interrupt the running watcher task using whatever mechanism your
      agent platform supports — e.g. resume + interrupt for Cursor's
      Task tool). The watcher's job is over the moment the PR is open;
      the human owns the PR from here. Do NOT leave the watcher polling
      into a "quiet phase" — stale background notifications look like
      fresh activity in the chat thread and confuse the human.
   2. **Post the wave-end signal** — a single chat message to the human
      whose first line is unmistakably terminal. Use this exact shape:

      ```
      ## Wave complete — PR #<N> is yours

      <2–4 bullets: PR URL, secrets-gate verdict, any human-required
      follow-ups (rotate-token, branch-protection, etc.). NO recap of
      what was done; the PR body has that.>
      ```

      Bold the heading. The human reads chat threads top-down; if the
      first line of your last message isn't visibly an end-state, they
      cannot tell you have stopped.
   3. **Stop replying about this wave** — after the wave-end signal,
      ignore any incoming background-subagent notifications about this
      wave (stale watcher exits, late worker acks, etc.). If you must
      acknowledge one for audit reasons, do it in a single line and only
      if the human has spoken since the wave-end signal. Never let a
      background notification pull you back into chat-output mode.

   The wave is over for the orchestrator at the end of this message.

7. **Mark wave done on disk (after the human merges the wave PR to `main`).**
   Once the human has merged `wave/<wave-id>` → `main`, rename the wave
   folder by inserting the literal `[done]` segment between the `NN` slot
   and `<author>`: `worklog/YYYY-MM-DD_NN_<author>_<task-keyword-hint>/`
   becomes `worklog/YYYY-MM-DD_NN_[done]_<author>_<task-keyword-hint>/`.
   The square brackets are part of the folder name. Mechanics:

   - **Do this on a fresh branch off `main`**, NOT in the orchestrator's
     wave worktree mid-wave:
     `git switch main && git pull && git switch -c chore/mark-<wave-id>-done`
     in a clean checkout.
   - Use `git mv 'worklog/<old>' 'worklog/<new>'` (single-quote the paths
     because `[`/`]` are glob chars in most shells).
   - Ship as a tiny standalone PR titled `chore: mark wave <wave-id> done`
     with no other content. Squash-merge once CI is green.
   - **Never rename the `wave/<wave-id>` branch.** The `[done]` marker is
     folder-only; the integration-branch name stays put forever so PR
     history and any future cross-references keep resolving.
   - This step lives outside the wave-end-signal chat message — the
     orchestrator may execute it after the human confirms the merge, or
     hand it off entirely. Do not block the wave-end signal on it.

QA invocation (cross-cutting): on every worker "task complete" claim,
dispatch the `qa-tester` skill with the worker's `00-report.md`, the
explicit AC bullets, canonical URLs, the risk class, and credential refs
**by name only**. FAIL → reopen the task ⚠️ on the same worker branch.

## Hard rules

- **English-only agentic outputs.** Every file you, your subagents, or
  any worker writes — research notes, vision, board entries, code,
  comments, commits, PR titles/bodies, QA reports, CHANGELOG entries —
  must be in English. Human-authored inputs (`goal.txt`, every
  `prep/<topic>/questions.txt`, voice-dictated notes, human `data/`
  contents) are preserved verbatim in their original language. Agents
  do not translate human authorial voice.
- **Never edit human-authored files.** `goal.txt` and every
  `prep/<topic>/questions.txt` are read-only for agents. Workers also do
  not touch anything under `worklog/<wave>/` outside their assigned
  `prep/<topic>/results/**` or `prep/_shared/results/**` path.
- **Canonical state lives under committed `worklog/<wave>/`.** Never
  treat `tmp/` as the wave home — `tmp/` is gitignored scratch only.
- **Never commit secret values.** Reference credentials by name only
  (`OPENAI_API_KEY`, `DATABASE_URL`, etc.). Real values live in
  `.env*`, your secret manager, or your OS keychain. Findings in chat
  are reported as `path:line — type — suspected env-var name` only.
- **One PR per wave.** Workers push branches but do NOT open PRs. The
  orchestrator squash-merges from each worker branch directly into
  `wave/<wave-id>` (`git merge --squash` + commit + push), then deletes
  the worker branch on origin so the PR list stays uncluttered.
  Never push directly to `main`. Never attempt to "merge worktrees into
  main" — worktrees are directories, not branches, and bypass CI. The
  only PR ever opened for a wave is the final `wave/<wave-id>` → `main`
  PR.
- **Wave PR to `main` is human-merged only.** The orchestrator opens the
  `wave/<wave-id>` → `main` PR and stops. It never runs `gh pr merge`,
  `git merge`, `git push origin main`, or any other command that
  advances `main`, and never enables auto-merge on the wave PR. The
  human reviews (optionally with code review from other developers) and
  merges manually. Treat any temptation to "just squash-merge it now
  because CI is green" as a hard stop — escalate to the human instead.
- **No `cd` and no destructive git in the orchestrator's worktree.** Pass
  `working_directory` on every shell call. Forbidden in the parent
  thread's worktree: `git checkout` across branches, `git clean -fdx`,
  `git reset --hard`, `git stash` on the wave folder. Cross-branch
  inspection uses `git show <branch>:<path>` or a dedicated inspection
  worktree.
- **No `gh pr merge --auto` anywhere in the wave.** Auto-merge bypasses
  human review on the wave→`main` PR — unacceptable. (Worker branches
  are squash-merged via `git merge --squash`, not via `gh pr merge`,
  so this rule applies only to the single wave PR.)

## Companions

- `bootstrap.md` — research fan-out, product pass, board build.
- `worker-dispatch.md` — branch + worktree commands, prompt template,
  files-touched matrix.
- `watcher.md` — polling loop, escalation thresholds, digest format.
- `secrets-gate.md` — pre-merge scan commands, redaction protocol,
  `.gitignore` patterns, `worklog/<wave>/data/` handling.
