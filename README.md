# codex-skills

A small collection of Codex skills that reduce unnecessary work and token usage without sacrificing correctness.

## Skills

- **concise-coding** — Searches narrowly (one search for simple lookups), reads only relevant context, plans only complex tasks, validates proportionally, and reports briefly.
- **surgical-edits** — Produces the smallest correct diff while preserving unrelated code and your in-progress changes.
- **repo-map** — Finds JS/TS symbols and traces file dependencies with an incremental local index.

## Principle

Search precisely. Change only what is necessary. Validate according to risk. Report briefly.

## Measured token use

In 72 paired sessions on a TypeScript snapshot (same tasks, same model), the behavioral rules in these skills made no quality difference and cut model calls by 15%. Most input tokens are cache hits, so total-token savings overstate the real gain: non-cached input fell 3%. repo-map pays off for change-impact questions, not for simple lookups or direct importer lists — use a targeted search there.

## Workflow

Use a strong model for planning and for risky or ambiguous decisions. Use a cheaper or faster model for well-defined operative tasks with concrete steps and verifiable checks. These skills keep brief instructions and focused context so a lower-tier model can execute without re-deriving the plan.

## Install

Install all skills:

```bash
npx skills add otonielcarlos/codex-skills
```

Install one skill:

```bash
npx skills add otonielcarlos/codex-skills --skill concise-coding
npx skills add otonielcarlos/codex-skills --skill surgical-edits
npx skills add otonielcarlos/codex-skills --skill repo-map
```

## Repo Map

Find the code. Trace its dependencies. Read only what matters.

From this collection's root, with [uv](https://docs.astral.sh/uv/) and Git installed:

```bash
uv run --locked --project repo-map python repo-map/scripts/repo_map.py find createUser --root /path/to/project
uv run --locked --project repo-map python repo-map/scripts/repo_map.py impact src/users/service.ts --root /path/to/project
```

```text
repo-map / impact / 2 results
18 files | 0 updated | 0 deleted

  src/users/routes.ts:3  depth 1 via src/users/service.ts
  src/app.ts:5  depth 2 via src/users/routes.ts
```

Illustrative output. Every query refreshes the local SQLite index. Add `--json` for bounded machine-readable results. Supports JS/TS symbols, imports and reexports; unresolved and dynamic relationships are reported. Impact results are review candidates, not a safety guarantee. On first use in an unfamiliar project, build the index once and reuse it; queries refresh it incrementally. Do not snapshot or copy the project to preserve it.

See [commands, aliases and limits](repo-map/references/commands.md) and the [token measurement protocol](repo-map/references/benchmark.md). Token savings must be measured; see Measured token use above.
