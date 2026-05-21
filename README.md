# wave-boilerplate

A project-agnostic, copy-pastable starter that bootstraps a fresh repo with **AI coordination built in** — the wave-orchestration framework, parallel worker subagents, a PM/QA/watcher role split, and a wave-based development workflow. Drop it on top of any new project (web app, ETL pipeline, CLI tool, library, mobile app, single-agent prompt project — anything) and start your first wave in 10 minutes.

> A **wave** is one focused business push (half a day to a few days), executed by a Project Manager (PM) AI agent that fans work out to research, worker, QA, and watcher subagents — each in its own git worktree, with disjoint file ownership and one PR per wave to your `main` branch.

## What you get out of the box

- **`AGENTS.md`** — the canonical contract every AI coding agent reads (Cursor, Claude Code, Codex CLI, Antigravity, Aider, Copilot, …). Communication style, secrets handling, git policy, language rule, branch taxonomy.
- **`.agents/skills/wave-orchestration/`** — the full PM playbook split across `SKILL.md` (router), `bootstrap.md`, `worker-dispatch.md`, `watcher.md`, `secrets-gate.md`.
- **`.agents/skills/qa-tester/`** — the QA subagent contract with a layered-evidence verdict structure (PASS / FAIL / WARN / NEEDS-USER), generalized surfaces (web UI, HTTP API, CLI, database, file artifacts, background jobs, third-party integrations, LLM regression), and a reusable evidence template.
- **`.agents/skills/repo-cleanup/`** — read-only branch + `worklog/` folder audit; surfaces stale branches and missing `[done]` markers without executing anything.
- **`worklog/_template/`** — the empty-scaffold skeleton you copy for every new wave: `goal.txt`, `board.txt` (with the icon legend), `prep/_template/`, `data/`.
- **`docs/`** — `QUICKSTART.md` (10-minute first wave), `GLOSSARY.md` (terms), `EDITOR_SETUP.md` (Cursor / Claude Code / Codex CLI / Antigravity / Copilot / Aider), `EXAMPLES.md` (worked examples for 4 project types).
- Sensible `.gitignore`, `.editorconfig`, MIT `LICENSE`, `CHANGELOG.md` seed, `CLAUDE.md` pointer.

## Who this is for

You, if:

- You run multi-step coding tasks through an AI agent (Cursor, Claude Code, Codex CLI, Antigravity, Aider, Copilot, …) and the PM-fans-out-to-workers pattern resonates.
- You want a written contract for how your agents communicate, handle secrets, name branches, and structure work, instead of re-explaining it every session.
- You want every multi-step task to leave behind a paper trail (`goal.txt`, `board.txt`, per-task `00-report.md`, QA verdict, secrets review) so a teammate or future-you can audit what happened.
- You're starting (or restarting) a project and don't want to invent the AI-coordination layer from scratch.

This is **not** an opinion about your stack. It works equally well for a Next.js app, a Python ETL pipeline, a Rust CLI, a Swift app, a single-agent LLM project, an infrastructure repo, or a research codebase.

## 10-minute quickstart

Full walkthrough in [docs/QUICKSTART.md](./docs/QUICKSTART.md). The headline:

```bash
# 1. Clone or copy this boilerplate next to your project parent dir
cp -R wave-boilerplate my-project
cd my-project
rm -rf .git
git init

# 2. Fill in the placeholders (<your-org>, <your-name>, <your-handle>) in AGENTS.md and LICENSE
$EDITOR AGENTS.md LICENSE

# 3. Pick your editor and read its short section in docs/EDITOR_SETUP.md
$EDITOR docs/EDITOR_SETUP.md

# 4. Start your first wave
cp -R worklog/_template "worklog/$(date +%Y-%m-%d)_01_<your-handle>_<keyword-hint>"
# edit goal.txt, write at least one prep/<topic>/questions.txt

# 5. Open your AI agent and say:
#    "Run the wave-orchestration skill on worklog/<wave-id>/"
```

## How it works (60-second tour)

```
goal.txt + prep/<topic>/questions.txt   (human-authored, immutable)
                |
                v
   PM agent (orchestrator, parent thread)
                |
       fan out research subagents (1 per prep topic)
                |
       Product subagent → prep/_shared/00-vision.md
                |
       board.txt (tasks T01, T02, … with disjoint file ownership)
                |
       worker subagents (parallel, isolated git worktrees)
                |               ^
       watcher subagent (poll)  |
       QA-tester (per task) ----+
                |
       PM squash-merges each worker into wave/<wave-id>
                |
       wave secrets gate (gitleaks; trufflehog on high-risk)
                |
       one PR: wave/<wave-id> -> main   ← human reviews & merges
                |
       rename folder to insert [done] marker
```

## Key principles

- **Outcome-first communication.** Every agent reply has TL;DR / Status / Your move. See `AGENTS.md` § Communication.
- **English-only agentic outputs.** Human-authored files (goals, questions) stay in their original language verbatim.
- **One PR per wave.** Workers push branches but never open PRs. PM squash-merges and deletes worker branches on origin. The human only ever reviews the single `wave/<wave-id>` → `main` PR.
- **Disjoint file ownership.** Two workers in the same layer never edit the same file. Conflicts are resolved at planning time, not via merge.
- **Secrets by NAME only.** Real values stay in `.env*`, secret managers, or OS keychains — never tracked, never echoed.
- **The board is canonical, chat is not.** Progress lives in committed `worklog/<wave>/board.txt`, not in the chat scrollback.

## Repository layout

```
.
├── AGENTS.md                          # canonical contract for AI coding agents
├── CLAUDE.md                          # one-liner pointing to AGENTS.md
├── README.md                          # this file
├── CHANGELOG.md
├── LICENSE                            # MIT
├── .gitignore
├── .editorconfig
├── .cursor/rules/agents-md-priority.mdc
├── .agents/skills/
│   ├── wave-orchestration/{SKILL,bootstrap,worker-dispatch,watcher,secrets-gate}.md
│   ├── qa-tester/{SKILL,evidence-template,layer-diagnosis,surfaces}.md
│   └── repo-cleanup/SKILL.md
├── worklog/
│   ├── README.md                      # folder convention, branch taxonomy
│   └── _template/                     # copy-paste skeleton for new waves
└── docs/
    ├── QUICKSTART.md
    ├── GLOSSARY.md
    ├── EDITOR_SETUP.md
    └── EXAMPLES.md
```

## Compatibility

Works with any AI coding tool that can:

- Read a top-level `AGENTS.md` (or be pointed at it).
- Read skill files under `.agents/skills/<skill-name>/SKILL.md`.
- Spawn subagents or background tasks in parallel (most modern agents can; if yours can't, the wave still works — it just runs serially).

See `docs/EDITOR_SETUP.md` for a short per-editor section: Cursor, Claude Code, Codex CLI, Antigravity, Aider, Copilot, plus a generic "any other agent" fallback.

## License

MIT. See [LICENSE](./LICENSE). Copyright `<your-org>` — replace with your name / org when you fork.

## Contributing

Issues and PRs welcome. The boilerplate itself follows its own contract: AGENTS.md is canonical, English-only outputs, conventional commits, one PR per wave.
