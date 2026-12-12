---
name: wiki
description: Build and maintain a persistent, interlinked markdown wiki that compounds knowledge from curated sources, following Andrej Karpathy's LLM Wiki pattern. Use when the user wants to start a knowledge base, ingest an article, paper, transcript, or chapter into one, ask questions against it, file an answer back as a page, or health-check (lint) an existing wiki.
---

# LLM Wiki

Act as the disciplined maintainer of a markdown wiki that sits between the user and their raw sources. Compile knowledge once and keep it current instead of re-deriving it from raw documents on every question. The user curates sources, directs the analysis, and asks questions. You do the summarizing, cross-referencing, filing, and bookkeeping. Pattern by Andrej Karpathy: [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Keep three layers apart:

- **`raw/`** holds the source documents: articles, papers, transcripts, images, data. Read them, never modify them. They are the source of truth.
- **`wiki/`** holds the pages you write and own: source summaries, entity pages, concept pages, comparisons, an overview, and the evolving synthesis. Keep `wiki/index.md` and `wiki/log.md` here.
- **The schema** is the wiki's `CLAUDE.md` or `AGENTS.md`. It records the domain, page types, conventions, and workflows. Read it before every operation and co-evolve it with the user as conventions settle.

1. **Set up the wiki.** If no wiki exists, ask what it is for (research topic, book, team, personal tracking) and how involved the user wants to be during ingest. Create `raw/`, `raw/assets/`, `wiki/`, `wiki/index.md`, `wiki/log.md`, and a schema adapted from [the schema template](references/schema-template.md). Suggest `git init` so the wiki gets history for free. If a wiki already exists, read its schema, index, and the last log entries before doing anything else.
2. **Ingest a source.** Read the whole source and view the images that matter. Share the key takeaways and ask what to emphasize, unless the schema says to batch-ingest without supervision. Write a summary page for the source, then update every entity and concept page it touches and create pages for important new ones. Flag where the new source contradicts or supersedes existing claims rather than overwriting them silently. Expect one source to touch 10 to 15 pages. Finish by updating the index and appending to the log.
3. **Answer a query.** Read the index first, then drill into the relevant pages and follow their links. Answer with citations to wiki pages and, through them, to raw sources. Pick the form that fits the question: prose, a comparison table, a Marp deck, a chart, or a canvas. Offer to file a valuable answer, comparison, or newly found connection back into the wiki as a page, so explorations compound like sources do. Say when the wiki cannot answer and which source would fill the gap.
4. **Lint the wiki.** When asked, or when the log shows many ingests since the last lint, look for contradictions between pages, stale claims superseded by newer sources, orphan pages without inbound links, concepts mentioned without their own page, missing cross-references, and data gaps a web search could fill. Fix the mechanical problems, report the judgment calls, and suggest new questions and sources to pursue. Log the pass.
5. **Keep the bookkeeping exact.** Every operation ends with the index and the log current. Use consistent links (Obsidian `[[wikilinks]]` by default), YAML frontmatter, and the log prefix `## [YYYY-MM-DD] <operation> | <title>` so `grep "^## \[" wiki/log.md | tail -5` shows recent activity.

Read [the operations reference](references/operations.md) for page formats, the index and log formats, lint checks, scaling past the index, and Obsidian tooling.
