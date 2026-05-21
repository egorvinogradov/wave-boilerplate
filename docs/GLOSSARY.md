# Glossary

Wave-orchestration terms, alphabetical.

## acceptance criteria (AC)

The bullet list a task must satisfy to be considered done. Lives in `board.txt`'s per-task expansion or in `prep/<topic>/0N-*.md`. The QA-tester maps every AC bullet to a verdict tag (`PASS` / `FAIL` / `WARN` / `NEEDS-USER`).

## board (`board.txt`)

The canonical, PM-owned task board for a wave. Tasks have stable IDs (`T01`, `T02`, …) and one of four left-margin icons:

- ✅ done
- ➡️ in progress
- ⚠️ needs input
- ⏳ blocked

The board is canonical; if chat and the board disagree, the board wins.

## bootstrap

Phase 1 of a wave. The PM ingests `goal.txt` + every `prep/<topic>/questions.txt`, fans out research subagents, spawns the Product subagent, decomposes into tasks, writes `board.txt`. Details in `.agents/skills/wave-orchestration/bootstrap.md`.

## CHANGELOG entry

A dated, prose entry the PM writes on `wave/<wave-id>` as the final task before opening the wave PR. Format: `## YYYY-MM-DD — brief title` followed by one bullet per substantial change.

## decision log (`01-decision-log.md`)

PM-curated list of decisions the wave made (`D-1 · decision`, chosen / rejected / why / cite). Lives in `prep/_shared/`. Stops "we already discussed this" loops.

## disjoint file ownership

The rule that two workers in the same layer never edit the same file. Conflicts are resolved at planning time, not via merge. Tracked in `prep/_shared/04-files-touched-matrix.md`.

## `[done]` marker

The literal segment inserted between the `NN` slot and `<author>` in a wave folder's name **after** the wave PR merges to `main`. Square brackets are part of the name. The integration branch (`wave/<wave-id>`) is NOT renamed.

## evidence-template

The markdown scaffold every QA verdict report follows. Saved to `worklog/<wave>/prep/_shared/results/qa/<worker>_<YYYYMMDD_HHMM>.md`. Defined in `.agents/skills/qa-tester/evidence-template.md`.

## files-touched matrix (`04-files-touched-matrix.md`)

The disjoint-ownership ledger. Lists every file each task may write to. Mandatory before workers fan out.

## goal (`goal.txt`)

Human-authored wave intent. Immutable for the duration of the wave. Plain prose, 5–25 lines, optional front-matter slots (`owner`, `integration_branch`, `deploy_target`, `success_definition`, `status`).

## integration branch

`wave/<wave-id>` — cut from `main` when implementation begins. Receives squash-merges from every worker branch. The single PR opened for the wave goes from this branch to `main`.

## layer (QA)

The primary bucket the QA-tester pins a FAIL/WARN to: `UI`, `API`, `SERVICE`, `INFRA`, `LLM_POLICY`, `DATABASE`, `NEEDS-HUMAN`. Defined in `.agents/skills/qa-tester/layer-diagnosis.md`.

## NEEDS-USER

A QA verdict (and a watcher escalation flag) meaning a human must take an action the agent can't perform (OAuth login, device pairing, microphone, manual approval, etc.).

## one PR per wave

The integration policy: workers push branches but never open PRs. The PM squash-merges each worker into `wave/<wave-id>` and deletes the worker branch on origin. The single PR a human sees is `wave/<wave-id>` → `main`.

## orchestrator (PM)

The parent thread. Plans, dispatches subagents, integrates worker branches, opens the wave PR. The orchestrator never merges to `main` — the human does.

## prep topic

A subdirectory under `worklog/<wave>/prep/` named after a question cluster (e.g. `theme-system/`, `migration-strategy/`). Holds a human-authored `questions.txt` and per-topic research outputs.

## Product subagent

The arbiter subagent. Reads `goal.txt` + every `prep/<topic>/00-summary.md` and writes a single `prep/_shared/00-vision.md` with the wave's north star, conflict resolutions, ranked task list, and open questions.

## QA-tester

The validation subagent. Invoked by the PM after every worker "task complete" claim. Returns one structured verdict per task using `.agents/skills/qa-tester/evidence-template.md`.

## research subagent

One per prep topic. Reads `questions.txt`, produces `00-summary.md` + `01-<slug>.md` notes + `0N-recommendation.md`. Never edits `questions.txt`.

## scaffold-only wave

A wave folder committed to `main` with zero edits outside `worklog/<wave-id>/`. Parked scaffolds live on `main`; `wave/<wave-id>` is cut only when implementation begins.

## secrets gate

The mandatory pre-merge scan. Runs `gitleaks` (and `trufflehog` for high-risk waves) at two points: per-worker-branch (before squash-merge into the wave) and wave-level (before opening the wave PR). Findings live in `prep/_shared/secrets-review.md`.

## squash-merge

How the PM integrates worker branches into the wave branch (`git merge --squash` + commit + push, then `git push origin --delete worker/…`). Keeps the wave PR diff small and review-friendly.

## task ID

Stable per-wave identifier: `T01`, `T02`, … . Used in worker branch names (`worker/<wave-id>-T<NN>-<slug>`) and in QA / report filenames.

## task-keyword-hint

The last slot of a wave folder name: 1–3 kebab-case keywords (max 4) summarizing the wave's task(s). Pick something a teammate could grep for a week from now. Example: `dark-mode-toggle`, `csv-importer`, `auth-rate-limits`.

## vision (`00-vision.md`)

The single Product-subagent output. Lives in `prep/_shared/`. Contains: north-star bullet, the wave model, codification split, conflict resolutions with citations, ranked task list, open questions for human.

## watcher

A long-lived background subagent. Polls `board.txt`, worker branches, the wave PR, CI, and optional heartbeats. Emits digests every 5–10 min when active, backs off when idle, stops the moment the wave PR opens.

## wave

One focused business push (typically half a day to a few days). One wave = one folder under `worklog/` + one integration branch (`wave/<wave-id>`) + one PR to `main`.

## wave-end signal

The mandatory single chat message the orchestrator sends after `gh pr create` returns, with a "Wave complete — PR #N is yours" heading. The wave is over for the agent at the end of this message.

## wave-id

The full folder name of the active wave: `YYYY-MM-DD_NN_<author>_<task-keyword-hint>` (without `[done]`). Used in branch names.

## worker

A subagent that owns one task. Lives in its own git worktree, on its own branch (`worker/<wave-id>-T<NN>-<slug>`). Pushes commits, writes a `00-report.md`, does NOT open a PR.

## worktree

A separate working directory on a different branch, created with `git worktree add`. Lives as a sibling of the repo root, never inside it. Convention: `<repo-parent>/.wave-<wave-id>-worktrees/T<NN>-<slug>/`.
