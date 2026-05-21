# `prep/_template/` — per-topic prep skeleton

Copy this folder when you want to create a new prep topic for the current wave:

```bash
cp -R worklog/<wave-id>/prep/_template worklog/<wave-id>/prep/<topic-slug>
```

Then edit `questions.txt` with your focused, voice-dictation-friendly questions. The PM will dispatch a research subagent for the topic, which writes back:

- `00-summary.md` — synthesis (≤150 lines).
- `01-<slug>.md`, `02-<slug>.md`, … — short focused notes (≤150 lines each).
- `0N-recommendation.md` — ranked recommendations.

Worker reports land under `results/<task-id>/00-report.md` when implementation tasks touch this topic.

## Hard rules

- **`questions.txt` is human-authored and immutable** for the duration of the wave. Agents never edit it.
- **Topic naming**: kebab-case, descriptive — `auth-rate-limits`, `csv-importer`, `theme-system`. Avoid generic names like `general` or `misc`.
- **One topic per concern**. If your `questions.txt` is splitting into two unrelated themes, create a second topic folder instead.

See [`../../../../.agents/skills/wave-orchestration/bootstrap.md`](../../../../.agents/skills/wave-orchestration/bootstrap.md) § 3 for the research subagent contract.
