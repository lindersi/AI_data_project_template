# Documentation

Single place for product and platform truth. Fill only the skeletons this project needs. **Document status lives only in the table below** — do not add status/version headers or "Document History" tables inside individual files; git history covers change tracking.

## Document status

| File | Role | Status | Updated |
|------|------|--------|---------|
| [01_requirements.md](01_requirements.md) | Problem, scope, use cases, functional/NFR, acceptance | Not started | — |
| [02_concept.md](02_concept.md) | Technology-agnostic design baseline | Not started | — |
| [03_evaluation.md](03_evaluation.md) | Options, gates, scores, findings | Not started | — |
| [04_specification.md](04_specification.md) | Approved implementation baseline | Not started | — |
| [05_decisions.md](05_decisions.md) | Decision log (D-###) | Not started | — |
| [06_references.md](06_references.md) | Sources inventory | Not started | — |
| [07_work-notes.md](07_work-notes.md) | Short-lived scratch; promote or delete | Active | — |

Status values: `Not started` · `Draft` · `In review` · `Baseline` · `Active` (work-notes/references) · `Skipped` (not needed for this project).

When you materially edit a doc, update its row here in the same change.

## Conventions

- Markdown, English only.
- Separate confirmed facts from assumptions.
- One topic has one home; link instead of copying (see AGENTS.md — single source of truth).
- No per-file replay of this README (status table, lifecycle, discipline).
- Large external inputs: `../03_input/` (inventory in `06_references.md`).
- Diagrams: `img/`.

## Working discipline (follow this)

1. **Gates, not waterfall.** Typical order: requirements → concept → evaluation → decisions → specification. You may revise an earlier doc after later work — update that doc and, if a choice changed, add or amend a `D-###` in [05_decisions.md](05_decisions.md). Do not silently override requirements inside the specification.
2. **Thin decisions.** Long comparison and scoring stay in [03_evaluation.md](03_evaluation.md). [05_decisions.md](05_decisions.md) records only: problem, choice, why, alternatives in brief, conditions/follow-up.
3. **Specification is the code handoff.** Versions, schemas, topology, and measurable rules live in [04_specification.md](04_specification.md). Do not grow a second architecture story in `04_dev/README.md` or chat; link back here.
4. **Ruthless work-notes.** [07_work-notes.md](07_work-notes.md) is ephemeral. At each milestone (or weekly): promote lasting findings, delete the rest. Personal / irrelevant experiments go in `05_playground/`, not here.
5. **Skip unused files.** Mark unused lifecycle docs `Skipped` in the status table; do not invent filler content.
6. **Code follows baseline.** Prefer meaningful implementation only against a `Baseline` (or explicitly agreed draft) specification. If code disagrees with the spec, update the spec (and decisions if needed) in the same effort.
