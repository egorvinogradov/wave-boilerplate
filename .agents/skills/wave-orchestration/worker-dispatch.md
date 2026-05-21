# Worker dispatch — branches, worktrees, and the prompt template

Use this companion once `board.txt` is committed and you are ready to
fan out implementation. Workers run as writable, general-purpose
subagents in their own git worktrees.

## 1. Wave branch (once per wave)

Cut the integration branch from `main` and push it before any worker
worktree is created — workers must see the wave files at checkout.

```bash
git fetch origin
git switch main
git pull --ff-only origin main
git switch -c wave/<wave-id>
git push -u origin wave/<wave-id>
```

Commit `worklog/<wave>/{goal.txt,board.txt,prep/**}` to `wave/<wave-id>`
**before** creating worker worktrees. Cross-branch checkouts on a single
working tree have caused wave-state loss in the past; isolated worktrees
plus committed wave state eliminate that class of bug.

Hard ban in the orchestrator's primary worktree: `git checkout` across
branches, `git clean -fdx`, `git reset --hard`, `git stash` over the
wave folder. Cross-branch inspection uses `git show <branch>:<path>`.

## 2. Worker branch + worktree (per task)

Worker branch name: `worker/<wave-id>-T<NN>-<slug>`.
Worktree directory: a sibling of the repo root, **never** inside it.
Recommended pattern: `<repo-parent>/.wave-<wave-id>-worktrees/T<NN>-<slug>`.

```bash
WAVE_ID=2026-05-12_02_alex_dark-mode-toggle
TASK_ID=T03
SLUG=settings-toggle
REPO_ROOT=$(git rev-parse --show-toplevel)
WORKTREE_DIR="$(dirname "$REPO_ROOT")/.wave-${WAVE_ID}-worktrees/${TASK_ID}-${SLUG}"
BRANCH="worker/${WAVE_ID}-${TASK_ID}-${SLUG}"

git fetch origin
git worktree add -b "$BRANCH" "$WORKTREE_DIR" "wave/${WAVE_ID}"
```

Subagent invocation runs every shell call with
`working_directory: "$WORKTREE_DIR"`. Never `cd`.

When the worker is fully done, the orchestrator removes the worktree
**only after** the branch has been squash-merged into `wave/<wave-id>`
and deleted on origin (see § 5).

## 3. Files-touched matrix

Disjoint ownership is mandatory. Maintain
`worklog/<wave>/prep/_shared/04-files-touched-matrix.md` listing every
file each task may write to. Two workers in the same layer must not
share a file. Conflicts are resolved at planning time, not via merge.

Example row:

```
T03 · settings toggle component   | src/components/SettingsToggle.tsx
T06 · theme provider plumbing     | src/lib/theme.ts, src/app/layout.tsx
T08 · per-page theme overrides    | src/app/<route>/page.tsx (read-only elsewhere)
```

If a task discovers it must touch a file outside its row, it pauses,
posts to the watcher, and the orchestrator either re-scopes or
serializes the task in a later layer.

## 4. Worker prompt template (paste-ready)

```
You are worker <TASK-ID> for wave `<WAVE-ID>` in repo
`<your-org>/<your-repo>`.

## Worktree
- Working directory: `<WORKTREE_DIR>`
- Branch: `worker/<WAVE-ID>-<TASK-ID>-<SLUG>`

## Hard rules
- ALL agentic outputs (code, comments, commits, docs, reports) MUST be
  in English. Human-authored inputs are preserved verbatim in their
  original language.
- Disjoint file ownership: ONLY write to the paths listed in
  `worklog/<WAVE-ID>/prep/_shared/04-files-touched-matrix.md` for your
  task row. If you need anything outside that, STOP and report.
- NEVER commit secret values. Reference credentials by name only
  (`OPENAI_API_KEY`, `DATABASE_URL`, …). Real values live in your
  project's secret store (`.env*`, a secret manager, OS keychain).
- Conventional-commit messages with `feat:` / `fix:` / `chore:` /
  `docs:` prefix. No emojis. No tool-generated sign-off lines.
- Pass `working_directory` on every shell call. Never `cd`.
- Do NOT edit `worklog/<WAVE-ID>/goal.txt` or any
  `prep/<topic>/questions.txt` — those are human-authored.

## Task scope
<copy from board.txt's per-task expansion + cite `prep/<topic>/0N-*.md`
for full acceptance criteria>

## Definition of done
1. Files in scope created/edited.
2. Run any local checks called out in the AC (lint/build/test).
3. Write `worklog/<WAVE-ID>/prep/<topic>/results/<TASK-ID>/00-report.md`
   with the schema below.
4. Commit (one or more conventional commits) and push:
   `git push -u origin worker/<WAVE-ID>-<TASK-ID>-<SLUG>`.
5. **Do NOT open a PR.** The orchestrator squash-merges your branch
   into `wave/<WAVE-ID>` directly and then deletes the worker branch on
   origin. Only one PR per wave is ever opened (the wave→`main` PR at
   the end).
6. Reply with: pushed branch name, final HEAD SHA, and a 1-paragraph
   summary that the orchestrator can paste into the squash commit body.

## 00-report.md required fields
- task_id
- summary (2–3 lines, English)
- scope_surfaces (which surfaces from .agents/skills/qa-tester/surfaces.md)
- canonical_urls (or N/A)
- auth_mode (public-only | authenticated | paired-device | N/A)
- code_paths_touched (bulleted list)
- deploy_target (+ confirmation command, or "none")
- test_data_ids (or N/A)
- known_limitations
- suggested_qa_battery_ids
- merged_into_wave_sha (filled by the orchestrator after squash-merge)
```

## 5. Worker integration (one-PR-per-wave policy)

Workers do **not** open PRs. Per-task PRs clutter the host's PR list
and add no review value when CI only fires on PRs to `main` (the most
common setup); human review happens on the single wave PR.

The orchestrator integrates each worker as follows, run from inside the
orchestrator's primary worktree (which sits on `wave/<wave-id>` — never
`main`):

```bash
git fetch origin
git merge --squash origin/worker/<wave-id>-<task-id>-<slug>
# inspect with `git status` + `git diff --cached`. If anything is
# outside the worker's files-touched-matrix row, abort the squash with
# `git restore --staged . && git restore .` and reopen the task ⚠️.
git commit -m "T<NN>: <imperative one-liner> (closes worker branch)

<paste worker's 1-paragraph summary>

Wave: <wave-id>. Report: worklog/<wave-id>/prep/<topic>/results/T<NN>/00-report.md."
git push origin wave/<wave-id>
git push origin --delete worker/<wave-id>-<task-id>-<slug>
git branch -D worker/<wave-id>-<task-id>-<slug>     # local cleanup; safe even
                                                    # if the branch was created
                                                    # in a separate worktree
git worktree remove "<worktree-dir>"                # detach the worker's worktree
```

Deleting the worker branch on origin is what keeps the PR list clean:
no PR ever existed, and the head ref is gone, so nothing lingers in
"open" or "closed". The audit trail lives entirely in the squash
commit on the wave branch + the per-task `00-report.md` committed
under `worklog/<wave-id>/prep/<topic>/results/T<NN>/`.

Pre-conditions for the squash-merge — orchestrator MUST verify all of:

1. QA verdict is `PASS` (or `WARN` with explicit human waiver).
2. Per-task secrets check is clean (gitleaks scoped to the worker
   branch's diff: `gitleaks detect --source . --redact -v
   --log-opts="wave/<wave-id>..origin/worker/<wave-id>-<task-id>-<slug>"`).
3. Disjoint file ownership upheld (every file in the squash diff is in
   the task's row of `04-files-touched-matrix.md`).

If any condition fails, do NOT squash — reopen the task ⚠️ on the same
worker branch and let the worker push a fix-up commit.

After all worker tasks land, the orchestrator opens **one** PR — the
wave→`main` PR — per `secrets-gate.md` § "Final wave PR checklist".
That is the only PR a human ever sees for the wave.

## 6. Failure modes to watch for

- Worker writing outside its files-touched row → abort the squash
  (`git restore --staged . && git restore .`), reopen the task as ⚠️
  with a tighter scope. Do not delete the worker branch.
- Worker editing a human-authored file → abort the squash; revert;
  reopen the task ⚠️.
- Worker pasting a real secret in chat or in a tracked file → see
  `secrets-gate.md` redaction protocol; rotate the credential.
- Worker output not in English → abort the squash; reopen with the
  language rule re-stated.
- Worker accidentally opens a PR (overrode the rule above) → close it
  immediately with a short comment pointing at this section. Then run
  the squash-merge as usual.
