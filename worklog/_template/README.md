# `worklog/_template/` — start here when you start a new wave

This folder is the canonical skeleton for a **wave** of autonomous development in this repo. A wave is a single business-task push (typically half a day to a few days), executed by a Project Manager (PM) agent fanning work out to research, worker, QA, and watcher subagents — see [`../../.agents/skills/wave-orchestration/SKILL.md`](../../.agents/skills/wave-orchestration/SKILL.md) for the full playbook.

## How to start a new wave (10-bullet quickstart)

- Copy this template into a fresh wave folder under `worklog/`:

  ```bash
  cp -R worklog/_template "worklog/$(date +%Y-%m-%d)_01_<your-handle>_<task-keyword-hint>"
  ```

  Bump the `_01_` suffix if you've already started a wave today (`_02_`, `_03_`, …). Use a `<your-handle>` from your tracked roster of choice (`AUTHORS.md`, git `user.name`, etc.), NOT from a gitignored personal file. The trailing `<task-keyword-hint>` is a kebab-case slug of 1–3 keywords (max 4) summarizing the wave's task(s) — pick something a teammate could grep for a week from now (e.g. `dark-mode-toggle`, `csv-importer`, `auth-rate-limits`). The four slots are separated by `_`, and only the keyword slot uses `-` between words.

- Open the new `goal.txt`, fill the optional front-matter slots that apply, and write the wave goal in plain prose. Voice-dictation is fine.

- For each topic that needs research before implementation, create `prep/<topic-slug>/` (copy `prep/_template/` if you want a starting point) and write `prep/<topic-slug>/questions.txt` with your focused questions.

- Leave `board.txt` as-is — keep the INVARIANTS comment block intact. The PM agent will fill in the body once it has decomposed the wave into tasks.

- Cut the wave's integration branch from `main` (do this only when implementation is about to begin; pure scaffolds stay on `main`):

  ```bash
  git switch main && git pull && git switch -c "wave/$(basename worklog/<your-new-wave>)"
  ```

- Hand off to a PM agent (a fresh chat works) and point it at the new wave folder. The PM reads `goal.txt` + each `prep/<topic>/questions.txt`, dispatches research subagents, then a Product subagent for synthesis, then worker subagents in isolated git worktrees.

- Drop wave-local data (CSVs, recordings, raw exports, `credentials.txt`, etc.) into `data/`. Everything in `data/` is gitignored except its own `README.md` — see `data/README.md` for the secrets policy.

- Workers create branches `worker/<wave-id>-<task-id>-<slug>` cut from the wave integration branch in their own git worktree, push their commits, but do **not** open PRs. The PM squash-merges each worker branch into `wave/<wave-id>` and deletes the worker branch on origin. Each worker writes a `prep/<topic-slug>/results/<task-id>/00-report.md` so QA can verify.

- The PM keeps `board.txt` updated (icons ✅ ➡️ ⚠️ ⏳ at the LEFT margin) and refreshes the `Updated:` ISO timestamp in the INVARIANTS block on every edit. Optional heartbeats live in `prep/_shared/status/<worker>.md`.

- When all worker branches are squash-merged into the wave branch and the secrets scan is clean, the PM opens the **single** wave PR (`wave/<wave-id>` → `main`). Add a `CHANGELOG.md` entry on the wave branch first. The PM stops there — the human reviews and merges.

- Immediately after the wave PR merges to `main`, mark the folder done by inserting the literal `[done]` segment between `NN` and `<author>` (e.g. `worklog/2026-05-12_02_alex_dark-mode-toggle/` → `worklog/2026-05-12_02_[done]_alex_dark-mode-toggle/`). Use `git mv` on a fresh branch off `main` and ship it as a tiny standalone PR titled `chore: mark wave <wave-id> done`. The `wave/<wave-id>` branch name is NOT renamed — the `[done]` marker is folder-only.

## What the human writes vs. what the PM agent writes

- **Human writes (only):** `goal.txt`, each `prep/<topic-slug>/questions.txt`, and any inputs dropped into `data/`. That's it.
- **PM agent writes:** `board.txt`, `prep/_shared/00-vision.md`, `prep/_shared/01-decision-log.md`, `prep/_shared/02-task-decomposition.md`, `prep/_shared/03-open-questions-for-human.md`, `prep/_shared/secrets-review.md`, optional `prep/_shared/status/*.md` heartbeats, and orchestrates research / worker / QA subagents to populate `prep/<topic-slug>/00-summary.md`, `01-*.md`, …, and `results/`.
- Agents NEVER edit `questions.txt` or `goal.txt` — those are immutable human-authored inputs for the duration of the wave.

## Folder layout (what you get after copying)

```
worklog/_template/
├── README.md            # this file
├── goal.txt             # wave intent (human writes)
├── board.txt            # live task board (PM writes; INVARIANTS block stays)
├── prep/
│   ├── _template/
│   │   ├── README.md       # how to use the per-topic prep template
│   │   ├── questions.txt   # seed for new prep topics
│   │   └── results/        # worker reports land here under <task-id>/
│   └── _shared/
│       └── README.md       # cross-topic artifacts go here (vision, decision log, …)
└── data/
    └── README.md           # gitignore + env-var-NAMES policy
```

## See also

- [`../../.agents/skills/wave-orchestration/SKILL.md`](../../.agents/skills/wave-orchestration/SKILL.md) — full PM playbook.
- [`../../AGENTS.md`](../../AGENTS.md) — agent contract.
- [`../../docs/QUICKSTART.md`](../../docs/QUICKSTART.md) — 10-minute walkthrough.
