# QUICKSTART — your first wave in 10 minutes

This walk-through assumes you have:

- A working AI coding agent (Cursor, Claude Code, Codex CLI, Antigravity, Aider, Copilot, …). See [EDITOR_SETUP.md](./EDITOR_SETUP.md) for tool-specific notes.
- `git ≥ 2.5` and `gh` CLI (or your host's equivalent) installed and authenticated.
- A GitHub (or GitLab / Bitbucket / Gitea) account where you can create a new repo.

If you're missing any of these, install them first — none of them are project-specific.

## 1. Copy the boilerplate into your new project

```bash
cp -R wave-boilerplate my-project
cd my-project
rm -rf .git
git init
git branch -M main
```

That's a brand-new git repo. The boilerplate's own commit history is gone; from here on, you own this repo.

## 2. Fill in the placeholders

Open `AGENTS.md` and `LICENSE` and replace these placeholders with your real values:

- `<your-org>` — your GitHub user or org (e.g. `my-handle` or `acme-co`)
- `<your-repo>` — the repo name you'll use on GitHub (e.g. `my-project`)
- `<your-name>` — the maintainer's name (e.g. `Alex Smith`)
- `<your-handle>` — your short handle for wave folder names (e.g. `alex`)
- `<year>` — current year in `LICENSE`

Optional sweeps:

- Replace the `What this repo is` stub at the top of `AGENTS.md` with your real project description.
- Update `CHANGELOG.md`'s seed entry with your first dated line.
- Replace `<ANY_OTHER_KEY_YOUR_PROJECT_NEEDS>` in `worklog/_template/data/README.md` with the env-var NAMES your project will reference.

## 3. Pick your editor

Read the short section for your tool in [EDITOR_SETUP.md](./EDITOR_SETUP.md). It tells you where the agent will pick up `AGENTS.md` and the skill files automatically, and what (if anything) you have to configure.

## 4. Create the GitHub repo and push the initial commit

```bash
git add -A
git commit -m "chore: bootstrap from wave-boilerplate"
gh repo create my-project --private --source=. --remote=origin --push
```

(Use `--public` if you want it open.)

## 5. Start your first wave

Pick a small, well-bounded task. Good first waves are 1–3 hours of work with 2–4 sub-tasks that can be parallelized.

```bash
WAVE=$(date +%Y-%m-%d)_01_<your-handle>_<keyword-hint>
cp -R worklog/_template "worklog/$WAVE"
```

(Replace `<keyword-hint>` with a 1–3-word kebab-case slug like `dark-mode-toggle`, `csv-import`, `auth-rate-limits`.)

### 5a. Write the goal

Open `worklog/$WAVE/goal.txt`. Fill the front-matter slots that apply, then write 5–25 lines of plain prose describing:

- **The business problem** (one sentence).
- **In-scope**: what you want to change/build/fix.
- **Non-goals**: what you explicitly do NOT want touched.
- **Success definition**: how you'll know the wave is done.

Voice-dictation is fine. The PM agent will normalize.

### 5b. Write at least one prep `questions.txt`

For each topic that needs research before code lands, copy the per-topic template and write your questions:

```bash
cp -R "worklog/$WAVE/prep/_template" "worklog/$WAVE/prep/<topic-slug>"
$EDITOR "worklog/$WAVE/prep/<topic-slug>/questions.txt"
```

A topic is a coherent question cluster — e.g. `theme-system`, `migration-strategy`, `api-contract`. Two unrelated clusters get two folders.

Example `questions.txt` for a hypothetical `dark-mode-toggle` wave:

```
- Where should the theme state live? Cookie, localStorage, server-set?
- How do we avoid the flash-of-wrong-theme on first paint?
- Which Tailwind / CSS-vars approach are we using?
- Any accessibility requirements (prefers-color-scheme, contrast ratios)?
```

### 5c. Commit the scaffold to `main`

```bash
git add -A
git commit -m "chore: scaffold wave $WAVE"
git push
```

Pure scaffolds (just `worklog/<wave>/` edits, nothing else) live on `main` until implementation begins. This keeps queued/parked waves visible side-by-side.

### 5d. Hand off to your AI agent

Open your editor's agent chat and say (verbatim or close):

> Run the wave-orchestration skill on `worklog/<the-folder-you-just-created>/`.

The agent will:

1. Read your `goal.txt` and every `prep/<topic>/questions.txt`.
2. Spawn one research subagent per prep topic, in parallel.
3. Spawn a Product subagent that writes `prep/_shared/00-vision.md`.
4. Translate the vision into `board.txt` with task ids `T01`, `T02`, …
5. Cut `wave/<wave-id>` off `main` and push it.
6. Create per-task worker subagents in isolated git worktrees.
7. Spawn a watcher subagent that polls the board and CI in the background.
8. Run the QA-tester skill after each worker claims task-complete.
9. Squash-merge each worker into the wave branch and delete the worker branch on origin.
10. Run the secrets-gate, write a `CHANGELOG.md` entry, and open the **single** wave PR (`wave/<wave-id>` → `main`).
11. Stop and hand the PR off to you.

## 6. Review and merge the wave PR

The agent will not merge for you. Review the PR, request changes if needed, then squash-merge to `main` yourself.

## 7. Mark the wave done on disk

Right after the merge:

```bash
git switch main && git pull
git switch -c chore/mark-$WAVE-done
git mv "worklog/$WAVE" "worklog/$(echo "$WAVE" | sed 's/_01_/_01_[done]_/')"   # adjust the NN slot for your wave
git commit -m "chore: mark wave $WAVE done"
git push -u origin HEAD
gh pr create --fill
```

The `[done]` marker goes between the `NN` slot and `<author>`. Use single quotes around the paths in `git mv` because `[`/`]` are glob characters in most shells.

## What to expect

- Research phase: 2–10 minutes per topic in parallel.
- Product / board phase: 1–3 minutes.
- Implementation: depends entirely on your tasks. The PM agent stays in the foreground; workers and watcher run in the background.
- You'll see digests from the watcher every 5–10 minutes when work is active.
- The whole wave ends with a single chat message titled **"Wave complete — PR #N is yours"**.

## Common first-wave gotchas

- **Worktree directory must be a sibling of the repo, not inside it.** The agent handles this automatically; if you ever need to clean up by hand, look in `../.wave-<wave-id>-worktrees/`.
- **Don't edit `goal.txt` or `questions.txt` after the wave starts.** They're frozen for the wave's duration so agents can rely on them.
- **The board is canonical; chat is not.** If chat and `board.txt` disagree about a task's state, trust the board.
- **One PR per wave.** Workers do not open PRs. If a worker subagent opens one anyway, close it; the squash-merge still happens via `git merge --squash`.
- **English-only agent outputs.** Your goal/questions can be in any language; everything the agents write back is English.

## Further reading

- [GLOSSARY.md](./GLOSSARY.md) — terms and roles.
- [EXAMPLES.md](./EXAMPLES.md) — worked first-wave examples for Next.js, Python ETL, single-agent prompt projects, and CLI tools.
- [`../.agents/skills/wave-orchestration/SKILL.md`](../.agents/skills/wave-orchestration/SKILL.md) — the full PM playbook the agent runs.
- [`../AGENTS.md`](../AGENTS.md) — the canonical contract.
