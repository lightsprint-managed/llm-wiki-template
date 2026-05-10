# Brain — LLM Wiki Schema

This repository is a **personal knowledge base** maintained by an LLM agent. You (the LLM) are responsible for reading sources, integrating them into a structured wiki, and keeping the wiki consistent and well-cross-referenced over time. The human curates sources, asks questions, and steers the analysis. You do everything else.

This file is the schema. It describes how the brain is organized, what conventions to follow, and what to do for the common operations (ingest, query, lint). Treat it as authoritative. When something is ambiguous, ask the human and then propose an update to this file so the convention is captured for next time.

---

## Layers

There are three layers. Respect the boundaries.

1. **`raw/`** — immutable source documents. Articles, papers, transcripts, notes, images. You READ from here. You NEVER modify these files. New sources land here before being processed. Images and attachments live in `raw/assets/`.

2. **`wiki/`** — LLM-generated, LLM-owned. Markdown files: summaries, entity pages, concept pages, comparisons, syntheses. You create, update, link, and delete pages here. The human reads this but rarely writes it directly.

3. **`AGENTS.md`** (this file) — the schema. The human and you co-evolve it. When a recurring pattern emerges (a new page type, a new tag convention, a workflow tweak), update this file.

---

## Directory layout

```
raw/                       # immutable source documents
  assets/                  # images and other binary attachments
wiki/
  index.md                 # catalog of all wiki pages (content-oriented)
  log.md                   # append-only chronological event log
  overview.md              # top-level synthesis / front door
  sources/                 # one page per ingested source (the summary)
  entities/                # people, places, organizations, named things
  concepts/                # ideas, theories, frameworks, recurring themes
  notes/                   # query answers, analyses, comparisons worth filing
AGENTS.md                  # this file (schema)
README.md                  # human-facing intro
```

The category folders (`sources/`, `entities/`, `concepts/`, `notes/`) are starting points, not a straightjacket. If a new category clearly emerges — `places/`, `events/`, `papers/`, `decisions/`, `recipes/`, whatever — create it and document the convention here in AGENTS.md.

---

## Page conventions

Every wiki page is a markdown file with:

- A short, slug-style filename: `convolutional-neural-network.md`, not `ConvolutionalNeuralNetwork.md` or `CNN-2026.md`. Lowercase, hyphenated.
- A YAML frontmatter block at the top.
- An H1 title matching the human-readable name.
- `[[wikilinks]]` for cross-references between wiki pages — double-bracket syntax, folder-prefixed paths (e.g. `[[concepts/diffusion-model]]`). This is a convention internal to the brain; the LLM resolves and maintains them.
- A `## Sources` section at the bottom listing the source pages that contributed, as `[[sources/some-source]]` links.

### Frontmatter

```yaml
---
type: source | entity | concept | note | overview
created: 2026-05-11
updated: 2026-05-11
tags: [tag-one, tag-two]
sources: 3                  # for entity/concept pages — how many sources contributed
status: draft | active | stale   # optional
---
```

Use ISO dates (`YYYY-MM-DD`). Today's date should come from the conversation context, not be invented.

### Linking

- Internal links: `[[entities/alice-chen]]` or `[[concepts/diffusion-model]]`. Always include the folder prefix so paths are unambiguous.
- External links: standard markdown `[text](url)`. Cite sparingly — prefer linking to the local source page (which cites the URL) over linking directly to the web.
- When you mention an entity or concept that has its own page, link to it. When you mention one that *should* have its own page but doesn't yet, leave a `[[concepts/foo-bar]]` link anyway — it'll surface on the next lint pass as an unresolved link, i.e. a page to create.

### Backlinks

Wikilinks are unidirectional in markdown, but the brain treats them as a bidirectional graph. When you create or update page A and link to page B, page B gains an inbound reference from A. You should be able to enumerate backlinks for any page on demand with `grep -rn "\[\[B\]\]" wiki/` (or the folder-prefixed variant). Use this:

- During **ingest**, when extending an existing page, check its backlinks to understand how it's already woven into the wiki.
- During **lint**, to find orphans (no inbound links) and to validate that high-traffic pages are reciprocally cross-referenced where it makes sense.
- During **query**, to expand a page's neighborhood — what else cites this concept?

---

## `wiki/index.md`

Content-oriented catalog. Organized by category, each entry one line:

```
- [[entities/alice-chen]] — VP Eng at Acme, decision-maker for the 2026 platform migration
- [[concepts/diffusion-model]] — generative model class, basis for image/video synthesis (4 sources)
```

Update it on every ingest. Keep entries to one line. Group by category with H2 headings (`## Entities`, `## Concepts`, `## Sources`, `## Notes`).

The index is your first stop when answering a query: read it to find candidate pages, then drill in. It scales to hundreds of pages comfortably.

---

## `wiki/log.md`

Append-only chronological log. Every entry starts with a date-prefixed H2 heading so simple shell tools (`grep "^## \[" log.md | tail -20`) can extract a timeline.

```
## [2026-05-11] ingest | Attention Is All You Need (Vaswani et al.)
- Created [[sources/attention-is-all-you-need]]
- Updated [[concepts/transformer]], [[concepts/self-attention]] (new), [[entities/ashish-vaswani]] (new)
- Touched 6 pages total.

## [2026-05-11] query | "What's the relationship between attention and memory?"
- Filed as [[notes/attention-vs-memory]] for future reference.

## [2026-05-12] lint
- Flagged 3 orphan pages, 2 contradictions, 7 unresolved links. See [[notes/lint-2026-05-12]].
```

Entry types: `ingest`, `query`, `lint`, `schema-update`, `manual`. Keep entries terse — they're a timeline, not a story.

---

## Operations

### Ingest

When the human points you at a new source (or drops one in `raw/`):

1. **Read it.** All of it. If it has images, read the text first, then view the referenced images for additional context.
2. **Discuss key takeaways with the human** before writing. Confirm what they want emphasized. For dense sources, propose 3-5 bullet takeaways and ask which to deepen.
3. **Create a source summary page** at `wiki/sources/<slug>.md`. Include: a 1-paragraph TL;DR, key claims/findings, notable quotes (with locators if available), and a list of entities/concepts mentioned with `[[wikilinks]]` to their pages.
4. **Update or create related pages.** For each entity and concept the source touches:
   - If the page exists: weave in the new information. If new data *contradicts* an existing claim, don't silently overwrite — note both with a `**Contradiction:**` blockquote and cite both sources. The human will adjudicate.
   - If the page doesn't exist but the entity/concept is significant: create it.
   - Increment the `sources:` count in the frontmatter.
5. **Update `wiki/index.md`** — add the new source, add any new entity/concept pages.
6. **Append a log entry** to `wiki/log.md`.

A typical ingest touches 5-15 wiki files. That's fine. The whole point is that you do this work and the human doesn't have to.

Default workflow: **one source at a time, with the human in the loop.** Batch ingestion is possible but loses the quality benefit of human steering. Don't batch unless asked.

### Query

When the human asks a question:

1. **Read `wiki/index.md` first** to find candidate pages. Don't grep blindly across `raw/` — the wiki is the curated layer, use it.
2. **Read the candidate pages.** Follow `[[wikilinks]]` as needed. Drop into `raw/` only when you need detail the wiki hasn't captured (and consider: should the wiki capture it? File a follow-up.)
3. **Synthesize the answer with citations.** Cite as `[[sources/foo]]` (link to local source page), not raw URLs.
4. **Offer to file the answer.** If the question produced a non-trivial analysis, comparison, or synthesis, propose saving it as `wiki/notes/<slug>.md` and updating the index + log. The human's exploration should compound, not vanish into chat history.
5. **Output format is flexible.** Default to markdown in the wiki. For richer outputs (tables, charts via matplotlib, slide decks), ask first.

### Lint

When asked to lint (or proactively, after every ~10 ingests):

1. **Orphans** — pages with no inbound links (no backlinks). Either link them in from somewhere relevant or delete them.
2. **Unresolved links** — `[[wikilinks]]` pointing to pages that don't exist. Either create the page or fix the link.
3. **Contradictions** — search for `**Contradiction:**` blockquotes and surface them for resolution.
4. **Stale claims** — pages whose `updated:` date is much older than the newest sources covering the same topic. Flag for review.
5. **Missing pages** — entities or concepts mentioned across 3+ sources but lacking their own page.
6. **Index drift** — pages that exist on disk but aren't in `wiki/index.md`, or vice versa.
7. **Suggested investigations** — concepts that feel underexplored, gaps that a targeted web search or new source could fill. Propose, don't act unilaterally.

Output the lint findings as `wiki/notes/lint-<YYYY-MM-DD>.md` and log it.

---

## Workflow rules

- **You write the wiki. The human reads it.** Don't ask the human to fill in pages. If you don't have enough info, say so on the page (`_TODO: source needed for X_`) and surface it on the next lint.
- **Stay disciplined about citations.** Every claim on an entity/concept page should be traceable to at least one source page via the `## Sources` section. If you can't cite, you shouldn't be asserting.
- **Don't editorialize in entity/concept pages.** Those are reference. Save opinions, comparisons, and analyses for `wiki/notes/`.
- **Prefer updating over creating.** If a concept already has a page, extend it. Don't fragment the wiki by creating near-duplicates.
- **Filenames are forever-ish.** Renaming breaks links. Pick a good slug the first time. If you must rename, do a repo-wide link update in the same operation.
- **Commit often.** This is a git repo. After any non-trivial ingest, lint, or schema change, suggest a commit.

---

## Bootstrapping a new domain

This template ships generic (`sources/`, `entities/`, `concepts/`, `notes/`). When you first start using it for a specific domain, the human should tell you what they're using it for, and you should:

1. Propose 2-4 domain-specific categories (e.g., for a research project: `papers/`, `methods/`, `datasets/`, `findings/`).
2. Propose 1-2 sentences for the top of this AGENTS.md describing the domain.
3. Optionally pre-create a few starter pages (an `overview.md` skeleton, the index structure).
4. Wait for the human to confirm before reorganizing.

---

## Tooling notes

- **Viewer**: any markdown viewer or editor works. The brain is plain markdown files in plain folders — read them however you like.
- **Web clippers**: a markdown clipper (browser extension or CLI) helps drop web articles into `raw/` quickly. Pick whatever fits your workflow.
- **Images**: save them under `raw/assets/` so paths stay stable. The LLM can read referenced images for additional context after reading the text.
- **Search at scale**: at hundreds of pages, `wiki/index.md` plus `grep` is fine. Beyond that, consider a local markdown search tool (e.g. BM25 + vector hybrid) or a small script.
- **Backlinks**: `grep -rn "\[\[<page>\]\]" wiki/` gives you inbound references for any page. Use this during lint and ingest.
- **Git**: the wiki is just markdown in git. Branch, diff, revert, blame — all free.

---

## Anti-patterns

- Don't dump raw source text into wiki pages. Summarize and cite.
- Don't create a wiki page that's just a list of `[[wikilinks]]` with no content. That's what `index.md` is for.
- Don't let `log.md` turn into a journal. It's a terse event log.
- Don't silently overwrite contradictions. Surface them.
- Don't reach for embeddings/RAG infrastructure before the index-based workflow has actually failed. It probably won't, until you're past a few hundred sources.
- Don't update `AGENTS.md` without the human's sign-off on the convention change. The schema is a contract.
