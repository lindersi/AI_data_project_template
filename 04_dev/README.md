# Development

Implementation root for small web apps and data-engineering work. Add only the parts the project uses.

## Layout

| Path | Use for |
|------|---------|
| `backend-api/` | HTTP API or service code (`app/` for source) |
| `frontend/` | Web UI |
| `database/` | Schema, migrations, init scripts; `verify/` for smoke checks |
| `pipelines/` | ETL/ELT, jobs, dbt, schedulers |
| `data/` | Local sample or working data (keep gitignored when sensitive or large) |

Optional at this level when the project needs them: `compose.yaml` / `docker-compose.yaml`, `.env.example` (no real secrets), lockfiles, and service Dockerfiles.

## Rules

- Local secrets in `.env` (ignored); never commit credentials.
- Architecture and contracts: [../02_docs/04_specification.md](../02_docs/04_specification.md). This README is layout and run tips only — do not duplicate the design here.
