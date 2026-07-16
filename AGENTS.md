# Agent instructions

Shared rules for all AI assistants in this workspace. Tool-specific files only add deltas and point here.

## Scope

Work only on this project’s evaluation, documentation, and implementation. Prefer the existing folder layout; do not invent parallel trees.

## Working rules

- Never read or echo secrets and credentials (`.env`, key files, `secrets/`), even when debugging; `.env.example` is fine.
- Treat files outside this workspace as confidential unless explicitly provided in chat. Reading local sample data, logs, or installed dependency source for debugging is allowed.
- Avoid large binaries (PDF, data dumps) in context unless the user asks.
- Write project documents in Markdown, English only.
- Do not invent facts. Verify via workspace files, commands, or web research. Label assumptions.
- Plan and review non-trivial or multi-file work; ask when scope is unclear.
- Prefer small, focused changes that match existing style.
- Do not commit secrets. Do not run destructive commands unless the user asks.
- Ignore `05_playground/` (do not read, edit, search, or cite) unless the user explicitly asks. Project scratch that may promote belongs in `02_docs/07_work-notes.md`.

## Single source of truth (actively enforce)

Do not wait for the user to spot duplication — and do **not** scan the whole repo to check. Use a small, local check:

1. Know the usual homes (see “Where to look”). For the file you are editing, open at most: that file, its folder `README.md`, and any doc you are about to quote or summarize.
2. Ask: *Would this belong in that README / SoT instead?* If yes, put or leave it there; in the child file, link or omit — do not repeat.
3. Self-check only what you touched: no nav chrome, status/version replay, copied architecture blurbs, or restated agent rules.
4. Broader redundancy cleanup only when the user asks or when you already have the overlapping files in context for the task.

## Documentation discipline

When creating or editing anything under `02_docs/` (or starting implementation in `04_dev/`), read the status table and **Do not jump ahead** rules in [02_docs/README.md](02_docs/README.md). Especially:

- Update the status table when a doc’s maturity changes; do not add per-file status/version headers.
- Do not fill later lifecycle docs or write meaningful `04_dev/` code while prerequisites are unmet — stop and name the missing status (or ask for an explicit waive).
- Keep decisions thin; keep debate in evaluation.
- Treat the specification as the only implementation baseline; do not duplicate architecture in `04_dev/`.
- Promote or delete work-notes; do not let them become a second source of truth.
- Help the user keep gates honest: if implementation or evaluation changes a need, update requirements (and decisions) instead of only patching the spec.

## Session start

At the beginning of a new session (or when the user asks where things stand), read [01_planning/STATE.md](01_planning/STATE.md) first, then only the files it points to. Keep that file short: session focus, blockers, open tasks — not a second copy of requirements, decisions, or architecture. Update it at session end when the handoff changed.

## Where to look

- Session handoff: [01_planning/STATE.md](01_planning/STATE.md).
- Folder purposes: root [README.md](README.md) and each folder’s `README.md`.
- Product/design truth and doc workflow: [02_docs/README.md](02_docs/README.md).
- Implementation: [04_dev/README.md](04_dev/README.md).
- Personal experiments (ignore by default): [05_playground/README.md](05_playground/README.md).
- Load only the files needed for the current task.
