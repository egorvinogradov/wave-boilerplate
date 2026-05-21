# `worklog/` — wave folders live here

This is where multi-step, AI-coordinated work happens. Each subfolder is one **wave** — a single business push (typically half a day to a few days) with one integration branch and one PR to `main`.

## Folder naming convention

```
worklog/YYYY-MM-DD_NN_<author>_<task-keyword-hint>/
```

- `YYYY-MM-DD` — the date the wave started (UTC).
- `NN` — 2-digit per-day iteration counter (`01`, `02`, …). Bump if you've already started a wave today.
- `<author>` — your handle from the tracked roster (e.g. a `AUTHORS.md` file, your git `user.name`, or whatever your team uses). **Not** from a gitignored personal file.
- `<task-keyword-hint>` — kebab-case slug of 1–3 keywords (max 4) summarizing the wave's task(s). Pick something a teammate could grep for a week from now.

Example: `worklog/2026-05-12_02_alex_dark-mode-toggle/`.

The full folder name is the canonical `<wave-id>`. The integration branch is `wave/<wave-id>`.

## `[done]` marker

Immediately after the wave PR merges to `main`, rename the folder by inserting the literal `[done]` segment between `NN` and `<author>`:

```
worklog/2026-05-12_02_alex_dark-mode-toggle/         (active)
                ↓
worklog/2026-05-12_02_[done]_alex_dark-mode-toggle/  (done)
```

The square brackets are part of the folder name. Use:

```bash
git mv 'worklog/2026-05-12_02_alex_dark-mode-toggle' 'worklog/2026-05-12_02_[done]_alex_dark-mode-toggle'
```

Single-quote both paths because `[`/`]` are glob characters in most shells. Ship as a tiny standalone PR titled `chore: mark wave <wave-id> done`.

The `wave/<wave-id>` branch name does **not** change — the `[done]` marker is folder-only so PR history and any future cross-references keep resolving.

## Branch taxonomy

- `wave/<wave-id>` — wave integration branch. One per wave. Becomes stale once its PR merges to `main` AND its folder is renamed with `[done]`.
- `worker/<wave-id>-<task-id>-<slug>` — owned by one worker subagent in its own git worktree. Deleted on origin by the PM right after squash-merge into the parent `wave/*`. Never opens a PR.
- Anything else (`chore/*`, `fix/*`, `feat/*`, direct commits to `main`) — human-owned hotfixes / one-off work; no `worklog/` folder required.

## What lives in a wave folder

```
worklog/<wave>/
├── goal.txt              # human-authored wave intent (immutable for the wave)
├── board.txt             # PM-owned task board
├── prep/
│   ├── _shared/          # cross-cutting artifacts (vision, decision log, secrets review, …)
│   └── <topic-slug>/
│       ├── questions.txt # human-authored, immutable
│       ├── 00-summary.md # research synthesis
│       └── results/<task-id>/00-report.md
└── data/                 # human-supplied inputs; gitignored except README.md
```

## See also

- [`_template/`](./_template/) — copy-paste skeleton for a new wave.
- [`../.agents/skills/wave-orchestration/SKILL.md`](../.agents/skills/wave-orchestration/SKILL.md) — full PM playbook.
- [`../AGENTS.md`](../AGENTS.md) — agent contract.
- [`../docs/QUICKSTART.md`](../docs/QUICKSTART.md) — 10-minute first-wave walkthrough.
