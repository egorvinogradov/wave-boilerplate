# Wave bootstrap — orchestrator step-by-step

Use this companion when a human asks you to start a wave. Assumption: the
human created `worklog/<wave>/goal.txt`, an empty-ish `board.txt`, and
one or more `prep/<topic-slug>/questions.txt`, optionally a `data/`
folder. Wave folder name follows
`YYYY-MM-DD_NN_<author>_<task-keyword-hint>` from the tracked roster,
where `<task-keyword-hint>` is a kebab-case slug of 1–3 keywords (max 4)
summarizing the wave's task(s) — e.g. `2026-05-12_02_alex_dark-mode-toggle`.
Once the wave PR merges to `main`, the folder is renamed to insert a
literal `[done]` segment after `NN` (e.g.
`2026-05-12_02_[done]_alex_dark-mode-toggle`); see SKILL.md step 7.
The `wave/<wave-id>` branch name is never renamed.

## 0. Preconditions

- Confirm the wave-id (folder name) and that the integration branch
  `wave/<wave-id>` either exists or needs to be cut from `main`.
- Open these for context: root `AGENTS.md`, `worklog/<wave>/goal.txt`,
  every `prep/<topic>/questions.txt`. Do **not** edit them.
- Verify `gh auth status` is green for your repo (or your provider's
  equivalent CLI).
- Re-read the hard rules in `SKILL.md` (English-only outputs, canonical
  `worklog/<wave>/`, no `tmp/`, no `cd`).

## 1. Wave folder layout (recap)

`<wave>` = `YYYY-MM-DD_NN_<author>_<task-keyword-hint>` while active
(e.g. `2026-05-12_02_alex_dark-mode-toggle`), and
`YYYY-MM-DD_NN_[done]_<author>_<task-keyword-hint>` after the wave PR
merges to `main` (e.g. `2026-05-12_02_[done]_alex_dark-mode-toggle`).
The `<wave-id>` used in branch names (`wave/<wave-id>`,
`worker/<wave-id>-…`) is the active form without `[done]`.

```
worklog/<wave>/
├── goal.txt              # human-authored, read-only for agents
├── board.txt             # PM-owned; INVARIANTS block at top
├── prep/
│   ├── _template/questions.txt
│   ├── _shared/
│   │   ├── 00-vision.md         # Product subagent output
│   │   ├── 01-decision-log.md   # PM-curated decisions + cites
│   │   ├── 02-task-decomposition.md
│   │   ├── 03-open-questions-for-human.md
│   │   ├── 04-files-touched-matrix.md  # disjoint ownership
│   │   ├── secrets-review.md
│   │   ├── status/<worker>.md   # optional heartbeats
│   │   └── results/             # cross-topic + qa/
│   └── <topic-slug>/
│       ├── questions.txt        # immutable, human-authored
│       ├── 00-summary.md        # research synthesis
│       ├── 0N-*.md              # research notes (≤150 lines each)
│       ├── 0N-recommendation.md # ranked recs
│       └── results/<task-id>/00-report.md
└── data/                        # human-supplied; gitignored except README.md
```

See `worklog/_template/` for the canonical skeleton.

## 2. Ingest

1. Read `goal.txt` end-to-end. Extract: success criteria, deploy target
   (or "none this wave"), explicit non-goals, success-definition phrasing.
2. List every `prep/<topic-slug>/` directory. For each, read its
   `questions.txt`. Build the topic list — these are the research
   subagent assignments.
3. List `worklog/<wave>/data/` if present. Treat its contents as
   secret-bearing: never print values, never `git add` it. Note filenames
   only for the eventual relocation conversation with the human.

## 3. Fan-out research

- Spawn **one research subagent per topic**, in parallel where the
  topics are independent.
- Subagent type: **a writable, general-purpose agent**. Do **not** use a
  read-only "explore" type — read-only agents cannot write
  `00-summary.md`, which silently blocks the wave.
- Hard rules in every research prompt:
  - Do **not** edit `prep/<topic>/questions.txt` (human-authored).
  - Write outputs as `prep/<topic>/00-summary.md` plus
    `prep/<topic>/01-<slug>.md`, `02-<slug>.md`, … (zero-padded,
    `0N-recommendation.md` for the ranked recs).
  - Each research note ≤150 lines. Cite with `(<topic>/NN-file.md)`.
  - All outputs in English. Quotes from human inputs preserved verbatim.
  - Cross-topic artifacts go to `prep/_shared/results/<slug>.md`.
- Block until every research subagent returns, then read each
  `00-summary.md` + `0N-recommendation.md` yourself to spot conflicts.

## 4. Product pass

- Spawn the **Product subagent** (writable, general-purpose).
- Inputs: `goal.txt`, every `prep/<topic>/00-summary.md`, every
  `0N-recommendation.md`.
- Output (single file): `prep/_shared/00-vision.md`. It must contain:
  north-star bullet, the wave model, codification split, conflict
  resolutions with citations, ranked task list, and a
  `## Open questions for human` section with default assumptions.
- Curate `prep/_shared/01-decision-log.md` yourself (PM-owned). Each
  entry: `D-N · decision`, chosen / rejected / why / cite.

## 5. Human checkpoint (lightweight)

- If `00-vision.md` has ⚠️ items, post a short message to the human
  listing each open question and the default assumption you will adopt
  if unanswered within ~30 minutes. Don't block on every question; bias
  to action with documented defaults.

## 6. Plan → board

- Translate the vision into `board.txt`. Format:
  - Top of file: `INVARIANTS` block — `Wave: <wave-id>`,
    `Branch: wave/<wave-id>`, `Updated: <ISO-8601 UTC>`, icon legend
    (✅ done, ➡️ in progress, ⚠️ needs input, ⏳ blocked).
  - Hierarchical tasks with stable IDs `T01`, `T02`, …; one-liner per
    task (humans read this); full context goes into the worker prompt.
  - Each task: dependencies, acceptance bullets pointer
    (`see prep/<topic>/0N-*.md`), and the integration branch.
- Decompose with **disjoint file ownership**: split tasks so each
  worker writes to a different file or directory. Record this matrix in
  `prep/_shared/04-files-touched-matrix.md`. Two workers must never
  edit the same file in the same layer.
- Commit `board.txt` to `wave/<wave-id>` immediately. The board is
  canonical; chat is not.

## 7. Hand off to dispatch

Once `board.txt` is committed, jump to `worker-dispatch.md` for branch +
worktree creation and the worker prompt template. Start the watcher
(`watcher.md`) in parallel as soon as the first worker is dispatched.
