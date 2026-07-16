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
2. **Do not jump ahead** (read the status table first). Default: work only on the current gate. Do **not** invent substantial content in a later doc while its prerequisites are still `Not started` or early `Draft`.

   | To work in… | Prerequisite in the status table |
   |---|---|
   | Concept (`02`) | Requirements at least `In review` (prefer `Baseline`) |
   | Evaluation (`03`) | Requirements `In review` or `Baseline`; concept at least `Draft` if design questions depend on it |
   | Decisions (`05`) — approving a `D-###` | Enough evaluation for *that* topic (section exists with a recommendation), or user explicitly decides |
   | Specification (`04`) | Requirements `Baseline`, and decisions needed for the scoped baseline are `Approved` (or user waives a named decision) |
   | Meaningful code in `04_dev/` | Specification `Baseline` (or user explicitly asks for a spike — keep spikes out of the baseline docs) |
   | References (`06`), work-notes (`07`) | Always allowed |

   **Allowed without unlocking the next gate:** clarifying questions, outlining empty headings the user asked for, or a clearly labeled speculative scratch in work-notes.  
   **Not allowed:** filling specification/decisions/code “to be helpful” when the table says prerequisites are unmet. Stop and say which status must change first (or ask the user to waive a named gate).

3. **Thin decisions.** Long comparison and scoring stay in [03_evaluation.md](03_evaluation.md). [05_decisions.md](05_decisions.md) records only: problem, choice, why, alternatives in brief, conditions/follow-up.
4. **Specification is the code handoff.** Versions, schemas, topology, and measurable rules live in [04_specification.md](04_specification.md). Do not grow a second architecture story in `04_dev/README.md` or chat; link back here.
5. **Ruthless work-notes.** [07_work-notes.md](07_work-notes.md) is ephemeral. At each milestone (or weekly): promote lasting findings, delete the rest. Personal / irrelevant experiments go in `05_playground/`, not here.
6. **Skip unused files.** Mark unused lifecycle docs `Skipped` in the status table; do not invent filler content.
7. **Code follows baseline.** Prefer meaningful implementation only against a `Baseline` specification. If code disagrees with the spec, update the spec (and decisions if needed) in the same effort.
