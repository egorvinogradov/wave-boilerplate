# `data/` — wave-local data drop

Per-wave scratch space for inputs that the wave needs but that must NOT be committed: CSVs, recordings, raw exports, dictated audio, `credentials.txt`, local fixtures, etc.

## Tracking policy

- **Everything under `data/` is gitignored** by the repo-root `.gitignore` (`worklog/**/data/*` with an exception for `data/README.md`).
- **This `README.md` is the only file in `data/` that should be committed.**
- If you need to share a sanitized sample with the PR, put it under `prep/<topic>/results/` with all values redacted, NOT under `data/`.

## Secrets policy

- NEVER paste real or realistic-looking secret values into this README, into any file under `prep/`, or into commit messages / chat.
- Reference credentials by their **environment-variable NAME only**. The actual values live outside the repo (see below).

## Where secret values actually live

Resolved at runtime from one of these locations (NOT in this folder):

- `<repo_root>/.env` / `.env.local` — your project's local secret files (gitignored).
- A cloud secret manager (AWS Secrets Manager, GCP Secret Manager, Doppler, 1Password Connect, Vault, etc.).
- Your OS keychain (Keychain on macOS, libsecret on Linux, Credential Manager on Windows).
- Project-specific config files outside this repo entirely.

Pick whichever store fits your project. The contract is: the value never appears in a tracked file.

## Env-var NAMES this wave may reference (NAMES ONLY — no values, ever)

Replace this list with the subset your wave actually touches. Add nothing that is not strictly needed. If your project has an `.env.example` at the root, cross-reference it for the full catalogue.

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `DATABASE_URL`
- `GH_TOKEN`
- `<ANY_OTHER_KEY_YOUR_PROJECT_NEEDS>`

If your wave needs a NEW environment variable, add the NAME (not the value) to your project's `.env.example` (or equivalent) in the same PR.
