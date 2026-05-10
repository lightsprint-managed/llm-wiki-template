# Log

Append-only chronological record of what happened in the brain.

Format: `## [YYYY-MM-DD] <type> | <one-line summary>`, then a short bulleted body.
Types: `ingest`, `query`, `lint`, `schema-update`, `manual`.

Quick recent-events view: `grep "^## \[" wiki/log.md | tail -20`

---

## [2026-05-11] manual | Brain bootstrapped
- Created skeleton: `raw/`, `wiki/`, `AGENTS.md`, `README.md`, `wiki/index.md`, `wiki/log.md`, `wiki/overview.md`.
- Default categories: `sources/`, `entities/`, `concepts/`, `notes/`.
- Ready for first ingest.
