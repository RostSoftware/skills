# Operating an LLM wiki

## Layout

```
<wiki-root>/
├── CLAUDE.md or AGENTS.md   # schema: conventions and workflows
├── raw/                     # immutable sources
│   └── assets/              # downloaded images and attachments
└── wiki/
    ├── index.md             # content catalog, read first on every query
    ├── log.md               # append-only timeline
    ├── overview.md          # current synthesis or thesis
    ├── sources/             # one summary page per raw source
    ├── entities/            # people, organizations, places, products, characters
    ├── concepts/            # ideas, themes, methods, terms
    └── analyses/            # comparisons and query answers filed back
```

- Treat these folders as a default. Adapt the page types to the domain: a book wiki wants characters, places, and plot threads; a team wiki wants projects, decisions, and customers. Record the chosen types in the schema.
- Name files in kebab-case after the page title so wikilinks stay predictable. Keep one subject per page.

## Page format

- Start each page with YAML frontmatter. Useful fields are `type`, `tags`, `created`, `updated`, `sources` (the raw files or source pages it draws on), and `source_count`. Dataview can query these fields later.
- Open with a one or two sentence summary, then the body, then a `## Related` list of links. Attribute claims to sources inline, for example `([[sources/smith-2024]])`, so a reader can trace any statement back to raw material.
- Record disagreement in place. Use a `## Contradictions` or `## Open questions` section, or a callout such as `> [!warning] Superseded`, naming both sources and dates. Keep the older claim visible until the user decides how to resolve it.
- Give source summary pages the bibliographic details (title, author, date, URL, raw path), the key points, notable quotes, and links to every entity and concept page the ingest touched.

## index.md

- Catalog every page under category headings (Sources, Entities, Concepts, Analyses). Give each entry a link, a one-line summary, and optional metadata such as date or source count.
- Update it on every ingest and every filed answer. Remove or redirect entries when pages are merged or renamed.
- The index is enough to navigate a wiki of about 100 sources and a few hundred pages without embedding search.

## log.md

- Append only. Start each entry with `## [YYYY-MM-DD] <operation> | <title>`, where the operation is `ingest`, `query`, `file`, `lint`, or `schema`.
- Under the heading, list the pages created and updated, contradictions flagged, and follow-ups. Keep entries short.
- Read the last few entries at the start of a session to see what happened recently. `grep "^## \[" wiki/log.md | tail -5` lists them.

## Ingest details

- Ingest one source at a time and stay in conversation with the user by default. Batch ingest only when the user asks for it or the schema allows it, and summarize what changed across the batch at the end.
- When a source is markdown with inline images, read the text first, then view the referenced images in `raw/assets/` that add context.
- Before creating a page, search the index and the existing files for the subject under other names. Prefer extending an existing page to creating a near-duplicate.
- Update `overview.md` when a source shifts the overall synthesis or thesis, not on every ingest.

## Queries and filing answers

- Cite wiki pages in answers. When a claim matters, check the underlying raw source as well.
- File an answer back when it took real synthesis: a comparison, an analysis, a timeline, a discovered connection. Put it in `analyses/`, link it from the pages it draws on, add it to the index, and log it as `file`.
- For other output forms, write a Marp markdown deck, generate a chart with a script and save the image beside the page, or produce an Obsidian canvas.

## Lint checks

- Contradictions between pages, and claims that newer sources have superseded.
- Orphan pages with no inbound links. Broken wikilinks that point at missing pages.
- Subjects mentioned on several pages without a page of their own.
- Pages whose `sources` frontmatter no longer matches their citations, or whose `updated` date is far behind the sources they draw on.
- Index entries that do not match the files on disk.
- Gaps that a web search or a new source could fill. Turn these into suggested questions and reading.
- A small script can find orphans and broken links mechanically. Write one when the wiki is large enough that checking by reading becomes slow.

## Scaling and tooling

- When the index stops being enough, add search. [qmd](https://github.com/tobi/qmd) is a local markdown search engine with hybrid BM25 and vector search plus LLM re-ranking, available as a CLI and an MCP server. A simple grep-based script also works at moderate size.
- Obsidian works well as the reading interface next to the agent. The graph view shows hubs and orphans. Dataview turns frontmatter into tables. The Marp plugin renders decks.
- Obsidian Web Clipper turns web articles into markdown sources. Set Settings → Files and links → Attachment folder path to `raw/assets/` and bind "Download attachments for current file" to a hotkey, so clipped images are stored locally instead of as fragile URLs.
- Keep the whole wiki in git. Commit after each operation with the log heading as the message when the user wants that cadence.
