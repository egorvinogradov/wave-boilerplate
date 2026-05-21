# Editor setup

How to make the wave-orchestration framework work in your AI coding tool of choice. The boilerplate is editor-agnostic — every modern AI coding agent can read `AGENTS.md` and the `.agents/skills/<name>/SKILL.md` files, with the steps below.

A note on terminology: every editor in this list has its own name for "spawn a parallel subagent in a separate worktree". Where this doc says "subagent", read it as your tool's native concept (Cursor's Tasks, Claude Code's sub-agents, Codex CLI's parallel runs, Antigravity's flows, Copilot's chat sessions, Aider's parallel chats, etc.).

## Cursor

Cursor reads `AGENTS.md` natively in Agent chat. The boilerplate also ships `.cursor/rules/agents-md-priority.mdc` which reinforces that `AGENTS.md` is the canonical contract.

- **Skills**: drop the `.agents/skills/<name>/SKILL.md` paths into a chat prompt or let Cursor's skills index pick them up. The wave-orchestration skill's `description:` frontmatter contains the trigger phrases ("start a wave", "implement this wave", …) Cursor will match against.
- **Subagents**: Cursor's Task tool spawns parallel subagents. Workers run as `generalPurpose` (writable); the watcher uses `generalPurpose` + `run_in_background: true`; QA-tester uses `generalPurpose`.
- **Worktrees**: handled by the wave-orchestration skill itself (`git worktree add`). Cursor's `working_directory` parameter on shell calls keeps the agent anchored.
- **Trigger**: in a new Cursor chat, paste: `Run the wave-orchestration skill on worklog/<wave-id>/`.

## Claude Code

- **Skills**: Claude Code reads `AGENTS.md` (and `CLAUDE.md` as a pointer) natively. Drop SKILL.md paths into the prompt to invoke them, or rely on Claude Code's skill discovery if your version supports it.
- **Subagents**: use Claude Code's `Task` tool with the `subagent_type` parameter (or your version's equivalent) for the orchestrator → research → product → worker → watcher → QA fan-out.
- **Worktrees**: `git worktree add` works as documented in the skill.
- **Trigger**: `Run the wave-orchestration skill on worklog/<wave-id>/`.

## Codex CLI

- **Skills**: the `.agents/skills/` folder is reachable from your project root. Pass the SKILL.md path explicitly when invoking Codex on a wave: `codex --instructions .agents/skills/wave-orchestration/SKILL.md "Orchestrate worklog/<wave-id>/"`.
- **Subagents**: if your Codex version supports parallel runs, dispatch one per worker task. Otherwise the wave runs serially — still works, just slower.
- **Worktrees**: `git worktree add` from your terminal; Codex inherits the cwd.
- **Trigger**: same prompt as the others, with the SKILL.md path piped in.

## Antigravity

- **Skills**: Antigravity reads `AGENTS.md` and the `.agents/skills/<name>/SKILL.md` frontmatter.
- **Subagents**: Antigravity flows can spawn parallel sub-flows; map orchestrator → research subagents → product → workers → watcher → QA onto your flow graph.
- **Worktrees**: same `git worktree add` pattern.
- **Trigger**: `Run the wave-orchestration skill on worklog/<wave-id>/`.

## GitHub Copilot

- **Skills**: Copilot Chat respects repo-root instruction files. Add `.github/copilot-instructions.md` with a one-liner pointing at `AGENTS.md` if you want Copilot to be more aggressive about loading it:
  ```
  See AGENTS.md for the canonical contract for AI coding agents working in this repo.
  ```
- **Subagents**: Copilot's session model is a single chat at a time; the wave runs serially. The skill files still apply — workers become sequential tasks the same agent picks up.
- **Worktrees**: optional; the skill works in-place if you don't want parallel workers.
- **Trigger**: paste the wave-orchestration SKILL.md content into chat, then: `Orchestrate worklog/<wave-id>/ per this skill.`

## Aider

- **Skills**: Aider doesn't have a "skill" concept per se. Pass the SKILL.md as a read-only file to the chat:
  ```bash
  aider --read .agents/skills/wave-orchestration/SKILL.md \
        --read AGENTS.md \
        worklog/<wave-id>/goal.txt worklog/<wave-id>/board.txt
  ```
- **Subagents**: Aider is single-session. Workers become serial; the rest of the framework still applies.
- **Worktrees**: optional.
- **Trigger**: inside Aider chat: `Act as the PM for this wave per the skill.`

## Any other agent (fallback)

If your agent isn't listed above, follow this generic pattern:

1. Make sure the agent reads `AGENTS.md` at the start of every session. If it doesn't do this automatically, paste the relevant excerpts into your first message.
2. When you want to start a wave, paste:
   ```
   Read .agents/skills/wave-orchestration/SKILL.md and its four companion files
   (bootstrap.md, worker-dispatch.md, watcher.md, secrets-gate.md). Then
   orchestrate the wave at worklog/<wave-id>/ per that playbook.
   ```
3. If the agent can't spawn parallel subagents, it'll run the wave serially. That works; it just takes longer.
4. If the agent can't run background tasks, drop the watcher phase. The board and worker branches give you enough state to track progress manually.

## Sanity check (any editor)

After setup, run this five-second test:

1. Open your agent chat.
2. Ask: `What's the wave-orchestration trigger phrase?`
3. The agent should answer with one of: "start a wave", "implement this wave", "kick off wave", "orchestrate prep folder" — straight from the skill's `description:` frontmatter.

If it can't, your agent isn't reading the skill file. Fix the path / instruction-file plumbing before trying a real wave.
