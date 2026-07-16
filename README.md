# Data Platform Project Template

Clone this workspace to start a data-platform or data-engineering project (pipelines, storage, ingestion, plus any supporting app/API). The doc skeletons are shaped for this domain on purpose. Keep the numbered folders; put project knowledge in the right place once.

## Start a new project

Replace this section with the real project identity (name, purpose, tracking links). Do not leave template wording in a live project.

1. Set the project name and one-sentence purpose here.
2. Fill `00_admin/` and `01_planning/` as needed; keep [01_planning/STATE.md](01_planning/STATE.md) current as the session handoff.
3. Define document skeletons under `02_docs/` (see that folder’s README).
4. Add code and infrastructure under `04_dev/` only when the project needs them.
5. Keep secrets out of git (use local `.env` or your secret store).

**Minimal mode (small projects):** fill only `02_docs/01_requirements.md`, `05_decisions.md`, and `07_work-notes.md`; mark the rest `Skipped` in the status table. Do not write filler content into unused skeletons.

## Folder map

| Folder | Purpose | Details |
|--------|---------|---------|
| `00_admin/` | Project management, Q&A, coordination notes | [00_admin/README.md](00_admin/README.md) |
| `01_planning/` | Plan, timeline, session status | [01_planning/README.md](01_planning/README.md) |
| `02_docs/` | Requirements, design, decisions, references | [02_docs/README.md](02_docs/README.md) |
| `03_input/` | External inputs you did not author (specs, exports) | [03_input/README.md](03_input/README.md) |
| `04_dev/` | Application code, data stack, pipelines | [04_dev/README.md](04_dev/README.md) |
| `05_playground/` | Personal experiments; not project truth (agents ignore by default) | [05_playground/README.md](05_playground/README.md) |

Agent workflow and safety rules: [AGENTS.md](AGENTS.md).
