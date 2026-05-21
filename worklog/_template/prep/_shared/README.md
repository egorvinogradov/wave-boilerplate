# `prep/_shared/` — cross-topic, PM-owned artifacts

This folder collects the artifacts that span every prep topic in the wave and are produced/maintained by the PM (orchestrator) — not by per-topic research subagents.

Typical contents (created on demand as the wave progresses):

- `00-vision.md` — Product subagent output: north-star, conflict resolutions, ranked task list, open questions for human.
- `01-decision-log.md` — PM-curated decisions (`D-1 · decision`, chosen / rejected / why / cite).
- `02-task-decomposition.md` — breakdown that feeds `board.txt`.
- `03-open-questions-for-human.md` — anything the wave can't resolve without a human call.
- `04-files-touched-matrix.md` — disjoint file-ownership matrix (mandatory before workers fan out).
- `secrets-review.md` — dated record of every gitleaks / trufflehog run + per-finding disposition.
- `status/<worker>.md` — optional heartbeats from worker subagents.
- `results/` — cross-topic artifacts that don't belong to one `<topic-slug>/`; commonly `results/qa/` for QA verdicts.

The `_shared/` folder always exists at wave start (even if empty) because the PM will populate it as soon as research wraps. Workers and research subagents do NOT write directly to `_shared/` — they write under `<topic-slug>/` or, for cross-topic deliverables, under `_shared/results/`.

See [`../../../../.agents/skills/wave-orchestration/bootstrap.md`](../../../../.agents/skills/wave-orchestration/bootstrap.md) for the full file-by-file contract.
