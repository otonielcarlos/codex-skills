---
name: concise-coding
description: Use for coding tasks to minimize context, narration, and response tokens without reducing implementation quality.
---

# Concise Coding

## Workflow

- Start with a known location or a targeted search. Read only relevant ranges.
- Simple lookup (one name, file, or value): one targeted search by exact name, then read only the matching range. Skip planning, index building, and broader exploration.
- Plan before searching only on complex tasks (multi-file analysis, or change plus tests). For a simple lookup or one-off fix, act directly; planning costs more than it saves.
- Reuse findings. Do not repeat a search or query that already answered the question; re-check only with real doubt: contradictory results, an index error, or an expected file missing from the results.
- Test the reported case first. Broaden validation when failures, shared code, risk or project rules warrant it.

## Communication

- Skip routine narration and recaps. Report decisions, risks and blockers that affect the task.
- For code changes, summarize the result, what you tested and anything pending.
