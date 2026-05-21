---
name: repo-cleanup
description: Audit stale remote branches AND audit `worklog/` folders for missing `[done]` markers. Produces two read-only reports (table + copy-pasteable shell blocks). Never executes deletions or renames. Invoke when the human says "clean up branches", "stale branches", "what branches can I delete", "mark waves done", "wave hygiene", "which waves are done", "[done] marker", "tidy the repo", or "repo cleanup".
---

# repo-cleanup

Two read-only audits for repository hygiene:

1. **Branches** — classify every `origin/*` branch, recommend deletes for
   merged/absorbed ones.
2. **Wave folders** — find any `worklog/<wave>/` folder whose
   corresponding `wave/<wave-id>` PR has merged into `main` but the
   folder has not yet been renamed with `[done]`.

**Hard rule: never run destructive ops.** No `git push --delete`, no
`git branch -D`, no `git mv`, no `git update-ref -d`. Output is a report
the human acts on after eyeballing the linked PRs.

## When to use

Trigger phrases (verbatim or paraphrased):

- "clean up branches" / "branch cleanup" / "stale branches" / "what branches can I delete"
- "mark waves done" / "wave folder hygiene" / "which waves are done" / "`[done]` marker"
- "audit branches" / "audit waves" / "tidy the repo" / "repo cleanup"

## Procedure

1. `git fetch --all --prune`.
2. Resolve `<org>/<repo>` from `git remote get-url origin` for PR links.
   (If your host isn't GitHub, substitute the equivalent CLI — `glab`
   for GitLab, `tea` for Gitea, etc. — and adjust the URL pattern.)

### Part A — Branch audit

For every remote branch except `origin/main` (or your default branch)
and `origin/HEAD`, classify into exactly one of:

- **merged-wave** — `wave/*` whose squash commit is on `main`. Detect via
  `git log origin/main --grep='<wave-id>'` or the wave's PR number
  (`gh pr list --state merged --search '<wave-id>' --json number,url,title`).
- **merged-worker** — `worker/*` whose commits are absorbed. Detect via
  `git cherry origin/<wave-parent> <branch>` all-`-`, or the parent
  wave's squash commit on `main` covers it.
- **active-wave** — `wave/*` with unique non-`worklog/` commits not in
  `main` AND a non-`[done]` `worklog/<wave-id>/` folder on the branch
  (real in-flight work).
- **scaffold-only** — `wave/*` whose only diff vs `main` is its own
  `worklog/<wave-id>/` skeleton. Two sub-states:
  - **absorbed** → the same `worklog/<wave-id>/` content is already on
    `main` (per `wave-orchestration/SKILL.md` § "Scaffold on `main`,
    branch on implementation"). Verify via
    `git diff origin/main origin/<branch> -- worklog/<wave-id>/`
    being empty. Recommend delete.
  - **orphan** → the scaffold lives only on the branch, not on `main`.
    Note: "scaffold should live on `main`; either move it or keep the
    branch if implementation is starting now". Do not recommend delete.
- **legacy-unmerged** — `wave/*` with non-`worklog/` diffs vs `main` AND
  no merge commit on `main` — likely abandoned. Surface its open PR URL
  if any (`gh pr list --head <branch>`).
- **free-form** — anything not matching `wave/*` or `worker/*`
  (`chore/*`, `fix/*`, `feat/*`, `experiment/*`, …). Always
  human-owned; report but never recommend (even if obviously merged).

### Part B — Wave folder audit

For every `worklog/*/` directory (excluding `worklog/_template/`):

- If the folder name contains `_[done]_` → `done`. No action.
- Else, check whether the corresponding `wave/<wave-id>` PR has merged
  into `main` (`gh pr list --state merged --head wave/<wave-id> --json number,url,title`):
  - Merged → `needs-done-marker`. Recommend `git mv` to insert `[done]`
    between the `NN` slot and `<author>` per AGENTS.md folder
    convention. Single-quote both paths because `[`/`]` are glob chars.
  - Not merged → `in-flight` (folder may have unique work) or `scaffold`
    (only the skeleton on `main`). Note in column; no action.

## Output (always this shape)

### Section 1 — Branch report

1. Markdown table, all branches:

   | Branch | Class | Merged via | Last commit | Notes |
   |---|---|---|---|---|

   - **Merged via** is the PR number as a Markdown link
     `[#NN](https://github.com/<org>/<repo>/pull/NN)` for `merged-*`
     classes; `—` for everything else.
   - **Last commit** is `YYYY-MM-DD` from `git log -1 --format=%ad --date=short`.
   - **Notes** is one short clause.

2. Fenced `bash` block, header
   `# Safe to delete — verify each PR link first`, listing
   `git push origin --delete <branch>` lines, sorted alphabetically,
   ONLY for `merged-wave`, `merged-worker`, and `scaffold-only` →
   `absorbed`.

3. Bullet list of branches deliberately excluded from the delete block,
   each with a one-line reason.

### Section 2 — Wave folder report

1. Markdown table, every `worklog/*/` directory in `done`,
   `needs-done-marker`, `in-flight`, or `scaffold` state. Skip
   `worklog/_template/`.

   | Folder | State | Wave PR | Notes |
   |---|---|---|---|

2. Fenced `bash` block, header
   `# Mark merged waves [done] — review each rename before running`,
   listing `git mv 'worklog/<old>' 'worklog/<new>'` lines for every
   `needs-done-marker` row. Always single-quote both paths.

3. Bullet list of folders deliberately excluded from the rename block
   (`done`, `in-flight`, `scaffold`), one short reason each.

### Section 3 — Stop

Wait for the human to run any commands.

## Hard rules

- Never execute deletions or renames. Output text only.
- Never recommend deleting `main` (or your default branch), the current
  `HEAD`, any `free-form` branch, or any branch with an open PR
  (`gh pr list --head <branch> --state open`).
- Never recommend renaming `worklog/_template/` or any `_[done]_`
  folder.
- If a branch's class is ambiguous, default to the more conservative
  class (`active-wave` over `scaffold-only`, `legacy-unmerged` over
  `merged-wave`) and explain in the Notes column.
- Always include the PR link for `merged-*` rows (Section 1) and for
  `done` / `needs-done-marker` rows (Section 2) so the human can
  click-verify on GitHub (or your host) before running any shell block.
