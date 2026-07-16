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

## Single source of truth (actively enforce)

Do not wait for the user to spot duplication — and do **not** scan the whole repo to check. Use a small, local check:

1. Know the usual homes (see “Where to look”). For the file you are editing, open at most: that file, its folder `README.md`, and any doc you are about to quote or summarize.
2. Ask: *Would this belong in that README / SoT instead?* If yes, put or leave it there; in the child file, link or omit — do not repeat.
3. Self-check only what you touched: no nav chrome, status/version replay, copied architecture blurbs, or restated agent rules.
4. Broader redundancy cleanup only when the user asks or when you already have the overlapping files in context for the task.

## Documentation discipline

When creating or editing anything under `02_docs/`, follow [02_docs/README.md](02_docs/README.md) (status table + working discipline). Especially:

- Update the status table in that README when a doc’s maturity changes; do not add per-file status/version headers.
- Keep decisions thin; keep debate in evaluation.
- Treat the specification as the only implementation baseline; do not duplicate architecture in `04_dev/`.
- Promote or delete work-notes; do not let them become a second source of truth.
- Help the user keep gates honest: if implementation or evaluation changes a need, update requirements (and decisions) instead of only patching the spec.

## Where to look

- Folder purposes: root [README.md](README.md) and each folder’s `README.md`.
- Product/design truth and doc workflow: [02_docs/README.md](02_docs/README.md).
- Implementation: [04_dev/README.md](04_dev/README.md).
- Load only the files needed for the current task.
