# AGENTS.md

Canonical contract for AI coding agents working in this repo (Cursor, Claude Code, Codex CLI, Antigravity, Aider, Copilot, …). Nested `<subdir>/AGENTS.md` adds per-area rules. Editor-specific files (e.g. `.cursor/rules/*.mdc`, `.github/copilot-instructions.md`) add UX nudges only — if anything conflicts with this file, **this file wins** for security, secrets, git, and language.

## What this repo is

- Describe your project in 3–6 bullets here. Replace this stub.
- This boilerplate ships the **AI coordination layer** (wave orchestration framework, skill bay, worklog conventions). Your project code lives alongside it: web apps, services, libraries, pipelines, CLIs, agent fleets — whatever you're building.

## Who works here

- **<your-name>** (`<your-handle>`) — primary maintainer; technical decisions.
- AI coding agents (you).
- Other humans listed in your roster of choice (e.g. a tracked `AUTHORS.md`, your git `user.name`, or any file that fits your team). The wave folder convention reads the `<author>` slot from that roster — pick one and stay consistent.

Drop additional roles + contact handles here as the team grows. Do **not** put personal phone numbers, private chat IDs, or credentials in this file.

## AI-first waves

Multi-agent work is organized into **waves**. Read this section before touching `worklog/`.

- **Folder convention:** `worklog/YYYY-MM-DD_NN_<author>_<task-keyword-hint>/` where `NN` is a 2-digit per-day iteration, `<author>` comes from the tracked roster, and `<task-keyword-hint>` is a kebab-case slug of 1–3 keywords (max 4) summarizing the wave's task(s). The four slots are separated by `_`, the keyword slot uses `-` between words, and the full folder name is the canonical `<wave-id>`. Example: `worklog/2026-05-12_02_alex_dark-mode-toggle/`. One wave = one integration branch `wave/<wave-id>` cut from `main`.
- **Done marker:** the moment the wave PR merges to `main`, rename the folder by inserting the literal `[done]` segment between the `NN` slot and `<author>`: `worklog/YYYY-MM-DD_NN_[done]_<author>_<task-keyword-hint>/` (e.g. `worklog/2026-05-12_02_[done]_alex_dark-mode-toggle/`). The square brackets are part of the folder name. The integration branch name (`wave/<wave-id>`) does NOT change — `[done]` lives only on disk.
- **Read order for any wave:** `goal.txt` (human intent) → every `prep/<topic>/questions.txt` (human-authored, immutable) → `board.txt` (PM-owned task board) → `prep/<topic>/{00-summary.md, 01-*.md, …}` (research). Optional `data/` for human-supplied secrets/inputs (gitignored).
- **Role glossary:**
  - **Orchestrator (PM)** — the parent thread; plans, dispatches, integrates.
  - **Product (arbiter)** — subagent that writes the single `prep/_shared/00-vision.md`.
  - **Research** — one subagent per `prep/<topic>/`.
  - **Worker** — subagent in its own git worktree; owns disjoint files.
  - **QA-tester** — subagent invoking `.agents/skills/qa-tester/SKILL.md`.
  - **Watcher** — long-running background subagent polling board/PRs/CI.
- **Board icons:** ✅ done, ➡️ in progress, ⚠️ blocked/needs human, ⏳ waiting.
- **Branch + worktree policy:** each worker branches `worker/<wave-id>-<task-id>-<slug>` off the wave branch into its own git worktree (sibling to repo root, never inside). Workers push their branches but do **not** open PRs. The orchestrator squash-merges each worker branch into `wave/<wave-id>` and deletes the worker branch on origin, so the wave produces exactly **one** PR (`wave/<wave-id>` → `main`). **Never run destructive git mutations** (`checkout`, `clean`, `reset --hard`) in the orchestrator's primary worktree.
- **Workers never edit** `goal.txt`, `board.txt`, or any `prep/<topic>/questions.txt`. They may write under `prep/<topic>/results/<task-id>/`.
- **Definition of done:** PR merged + CI green + secrets-review clean + QA artifact per task. Add deploy / live-smoke gates if your project deploys.
- **Full playbook:** `.agents/skills/wave-orchestration/SKILL.md` (PM bootstrap → research fan-out → product → board → workers → watcher → QA → secrets → merge).

## Conventions

### Communication

Every reply has three labeled sections, in order:

- **TL;DR** — one sentence. What changed for the user, in their terms.
- **Status** — outcome verified, not activity reported. "Ran X, got Y" — never "I worked on it".
- **Your move** — the exact next action for the user, OR the literal words `Nothing for you`. No "let me know if…".

Plain English. Translate any internal term (file path, wave id, container name) the user did not introduce, in the same sentence.

Outcome ownership. Before claiming done, verify the user-visible result. Command exiting 0 is not done.

Proactivity floor. If there is an obvious next step and you have the tools, do it. Only ping the user for: (a) a permission/credential/decision only they can give, or (b) a trade-off where their input changes the answer 2-3×.

Anti-patterns:
- "Say the word and I'll do it" when the next step is obvious → just do it.
- Tables/logs without a one-line verdict on top.
- Deferring obvious cleanup back as a question after the user already said "clean up".
- Restating what a subagent did instead of judging it.
- Jargon (file paths, wave ids, container names, script names) without translation.

No emojis unless asked.

### Human-action handoffs

- Whenever a step requires a human action the agent cannot perform (clicking in a third-party UI, entering a password, OAuth, physical device pairing, merging a PR, etc.), emit a numbered step-by-step block. NEVER hand off with a vague summary like "go add the secret and merge the PR".
- Each step must be one of: a full URL the human clicks, a literal value to paste (in a ` ``` ` block), or a shell command to run as-is (in a ` ``` ` block; no placeholders unless the surrounding line shows exactly how to fill them). One sentence of context is allowed only when the step is ambiguous without it.
- The human must be able to complete the task without alt-tabbing back to ask "where" or "what".
- Canonical example:

  > ### 1. Add the GitHub secret
  > 1. Open `https://github.com/<your-org>/<your-repo>/settings/secrets/actions`
  > 2. Click **New repository secret**
  > 3. Name: `FOO_TOKEN`
  > 4. Value: run `grep '^FOO_TOKEN=' .env.local` locally and paste the output
  > 5. Click **Add secret**

### File creation

- Prefer editing existing files. Create new files only when necessary.
- No proactive `*.md` documentation. The user will ask.

### Research output

- Multiple short markdown files in `prep/<topic>/`. Each ≤ ~150 lines. Bullets > prose.
- Concrete recommendations only — name products, commands, ports, $ costs. Never edit `questions.txt`.
- The above applies to **wave work only** (anything inside a `worklog/<wave>/` folder). Ad-hoc questions asked in chat get answered in chat — no markdown file dumps unless the human explicitly asks for a file artifact.

### Code style

- No comments that narrate code. Comments only for non-obvious intent, tradeoffs, or constraints.
- Match the existing language and style of the codebase you're working in.

### Apps / subprojects

- Follow any nested `<subdir>/AGENTS.md` for per-area lint, build, env vars, and what NOT to touch.

## Language

- **All agentic outputs (code, comments, commits, PR titles/bodies, reports, generated docs, SKILL.md bodies, AGENTS.md, README.md) MUST be in English.**
- **Human-authored files** (`goal.txt`, `prep/<topic>/questions.txt`, voice-dictated notes, `data/` content authored by humans) are preserved verbatim in their original language. Agents do not translate them.

## Shell rules

- **Never `cd` in shell commands.** Use root-relative paths or your tool's `working_directory` parameter. The user keeps terminals anchored to repo roots.
- Never run destructive commands without explicit confirmation.

## Git / GitHub

- Repo visibility: set by the human; agents must not change it.
- Only commit when explicitly asked.
- Brief commits with conventional-commit prefix (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, …). No emojis in commit messages. No tool-generated sign-off lines.
- Workers push branches but do **not** open PRs. PM squash-merges worker branches into `wave/<wave-id>` and opens the single `wave/<wave-id>` → `main` PR at the end.
- `tmp/` is gitignored local scratch. Never `git add tmp/`, never treat it as canonical.

### Branch taxonomy

- `wave/<wave-id>` — wave integration branch; becomes stale once its PR squash-merges into `main` AND its `worklog/` folder is renamed with `[done]`.
- `worker/<wave-id>-<task>-<slug>` — owned by a worker subagent; deleted on origin by the PM immediately after squash-merge into the parent `wave/*`.
- Anything else (`chore/*`, `fix/*`, `feat/*`, direct commits to `main`, …) — human-owned, no `worklog/` required, lifecycle managed by the human. Hotfixes on `main` are fine.
- Agents NEVER delete remote branches and NEVER rename `worklog/` folders unsolicited. For cleanup of either, the human invokes the `repo-cleanup` skill.

## Secrets handling

- Live shared credentials and per-developer overrides live **outside this repo's tracked tree** — in your project's secret store of choice (`.env`, `.env.local`, a cloud secret manager, an OS keychain, a vault, etc.). All such files must be gitignored.
- **Never paste real values** into a tracked file, log, commit message, PR body, or chat. Reference by **env-var NAME** only.
- If a secret would help an agent do its job, reference its location, don't inline it.
- Pre-merge of a wave branch to `main`: run `gitleaks detect --source . --redact -v` (mandatory) and `trufflehog filesystem . --only-verified` for high-risk waves. Findings → `worklog/<wave>/prep/_shared/secrets-review.md` (file:line + secret-type + suspected env-var NAME — never values).

## Changelog policy

- Before finalizing any **substantial** change (new feature, new analysis, structural change, data update, significant refactor), append a dated entry to `CHANGELOG.md` in the repo root.
- Entry format:
  ```
  ## YYYY-MM-DD — brief title
  - What changed and why (one line per item)
  ```
- **Exempt:** typo fixes, whitespace/formatting, comment-only edits.
- During waves, the CHANGELOG entry is typically written by the PM as the **final** task once all worker branches have squash-merged into the wave branch.

## Skill bay

- `.agents/skills/<skill-name>/SKILL.md` — meta-skills for AI coding agents working in this repo (`wave-orchestration/`, `qa-tester/`, `repo-cleanup/` ship with the boilerplate; add more as you need them).
- If your project later adds a separate runtime skill bay (e.g. for an in-product AI agent that ships with your app), document the second bay here and explain the audience split. The boilerplate intentionally ships only the editor-side bay.

## Key files

- `AGENTS.md` (this file), `README.md`, `CHANGELOG.md`, `LICENSE`.
- `worklog/<active-wave>/goal.txt` — owner's intent for the wave.
- `worklog/<active-wave>/board.txt` — live PM-owned task board.
- `worklog/<active-wave>/prep/<topic>/{questions.txt, 00-summary.md, 01-*.md}` — per-topic research.
- `worklog/_template/` — copy-paste skeleton for new waves.
- `.agents/skills/` — meta-skills for AI coding agents working in this repo.
- `docs/` — onboarding (`QUICKSTART.md`, `GLOSSARY.md`, `EDITOR_SETUP.md`, `EXAMPLES.md`).

## When in doubt

Ask a focused multiple-choice question (≤4 questions, ≤4 options each). Don't burn context guessing.
