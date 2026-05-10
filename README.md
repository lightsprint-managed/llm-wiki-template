# Brain

A personal knowledge base maintained by an LLM agent, following the LLM Wiki pattern.

You curate sources. The LLM reads, integrates, cross-references, and keeps the wiki consistent over time. You read the result in any markdown viewer or editor.

## Structure

- **`raw/`** — your immutable sources (articles, papers, transcripts, images). The LLM reads these but never modifies them.
- **`wiki/`** — the LLM-maintained knowledge base. Summaries, entity pages, concept pages, notes. Cross-linked with `[[wikilinks]]` (double-bracket internal references, folder-prefixed).
  - `index.md` — content catalog
  - `log.md` — chronological event log
  - `overview.md` — top-level synthesis
  - `sources/`, `entities/`, `concepts/`, `notes/`
- **`AGENTS.md`** — the schema. Tells the LLM how the brain is organized and what to do for ingest/query/lint. Co-evolves with use.

## Getting started

1. Drop a source into `raw/` (paste in a markdown file, save a PDF, capture an article — whatever).
2. Open your LLM agent (Claude Code, Codex, etc.) in this directory.
3. Tell it: "Ingest the new source in raw/." It will read, summarize, update the wiki, and log the event.
4. Ask questions. File interesting answers back into `wiki/notes/`.
5. Periodically: "Run a lint pass." Surfaces orphans, contradictions, missing pages, stale claims.

The LLM reads `AGENTS.md` on every session — that's where the conventions live. Edit `AGENTS.md` (with the LLM's help) as you figure out what works for your domain.

## Why

RAG retrieves raw chunks at query time — the LLM rediscovers your knowledge from scratch on every question. This pattern is different: the LLM compiles knowledge once into a persistent, structured wiki, and maintains it as you add sources. Cross-references are already there. Contradictions are already flagged. Synthesis already reflects everything you've read. The wiki compounds; it doesn't get re-derived.

Humans abandon wikis because the bookkeeping outweighs the value. LLMs don't get bored, don't forget cross-references, and can touch fifteen files in a single pass. The maintenance cost goes to ~zero — so the wiki actually stays maintained.

## Conventions

See [`AGENTS.md`](./AGENTS.md). The short version:

- One file per source, entity, concept, or filed note. Slug-style filenames. YAML frontmatter.
- Cross-reference with `[[folder/page]]` wikilinks (the LLM maintains the graph; backlinks via `grep`).
- Cite sources on every claim.
- Update `wiki/index.md` and append to `wiki/log.md` on every ingest.
- Surface contradictions instead of silently overwriting.

## License

Personal use. Do what you want.
