# Schema template

Copy this into the wiki root as `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex and others). Replace the placeholders with what the user told you during setup, and delete sections that do not apply. Revise it with the user whenever a convention changes, and log the change as `schema`.

```markdown
# <Wiki name>

This is an LLM-maintained wiki about <domain and purpose>. You write and maintain every page under `wiki/`. The user curates sources in `raw/` and asks questions. Never modify files in `raw/`.

## Start of every session

1. Read this file.
2. Read `wiki/index.md`.
3. Run `grep "^## \[" wiki/log.md | tail -5` to see recent activity.

## Layout

- `raw/` — immutable sources. `raw/assets/` holds images and attachments.
- `wiki/index.md` — catalog of every page by category, one line each.
- `wiki/log.md` — append-only timeline.
- `wiki/overview.md` — current synthesis.
- `wiki/sources/` — one summary page per source.
- `wiki/<type>/` — <page types for this domain, e.g. entities/, concepts/, characters/, decisions/>.
- `wiki/analyses/` — comparisons and answers filed back from queries.

## Conventions

- File names: kebab-case of the page title.
- Links: Obsidian `[[wikilinks]]`. Every page ends with a `## Related` list.
- Frontmatter: `type`, `tags`, `created`, `updated`, `sources`, `source_count`.
- Cite sources inline as `([[sources/<slug>]])`.
- Never overwrite a contradicted claim silently. Record it under `## Contradictions` with both sources and dates.
- <Domain-specific rules: tone, level of detail, what to emphasize, what to ignore.>

## Ingest

<Choose one: "Ingest one source at a time. Share key takeaways and ask what to emphasize before writing." or "Batch-ingest without supervision and summarize the changes at the end.">

1. Read the source fully, including relevant images.
2. Write `wiki/sources/<slug>.md`.
3. Update or create every affected page under the page-type folders.
4. Update `wiki/overview.md` if the synthesis shifts.
5. Update `wiki/index.md`.
6. Append `## [YYYY-MM-DD] ingest | <title>` to `wiki/log.md` with the pages touched.

## Query

1. Find candidate pages in `wiki/index.md`, then read them and follow links.
2. Answer with citations to wiki pages.
3. Offer to file substantial answers into `wiki/analyses/`, then update the index and log `file`.

## Lint

Check for contradictions, superseded claims, orphan pages, broken links, missing pages for recurring subjects, index drift, and gaps worth researching. Fix mechanical issues, report judgment calls, suggest next questions and sources, and log `lint`.
```
