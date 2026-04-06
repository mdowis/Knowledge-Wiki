# Knowledge Wiki — Schema

This is a personal knowledge base maintained by an LLM (Claude). The human curates sources and directs exploration. The LLM handles all writing, cross-referencing, and maintenance.

## Directory Structure

```
Knowledge-Wiki/
  CLAUDE.md          # This file — schema and conventions
  raw/               # Source documents (immutable — never modify)
    assets/          # Images and other media
  wiki/              # LLM-generated markdown pages
    index.md         # Content catalog — updated on every change
    log.md           # Chronological activity log (append-only)
    overview.md      # High-level overview of the wiki's domain
    sources/         # Source summary pages
    entities/        # Entity pages (people, places, organizations)
    concepts/        # Concept and topic pages
    analyses/        # Comparisons, syntheses, and query results worth keeping
```

## Page Conventions

- All wiki pages use standard markdown with `[[wikilink]]` syntax for cross-references.
- Every page starts with YAML frontmatter:
  ```yaml
  ---
  title: Page Title
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  tags: [tag1, tag2]
  sources: [source-filename-1, source-filename-2]
  ---
  ```
- Use `## Headings` for major sections within a page.
- Keep pages focused — one entity, one concept, one source per page. Split if a page grows beyond a clear single topic.
- Use relative links: `[[concepts/some-concept]]` or `[[entities/some-entity]]`.

## Workflows

### Ingest (adding a new source)

1. Human drops a file into `raw/`.
2. Read the source document fully.
3. Discuss key takeaways with the human.
4. Create a source summary page in `wiki/sources/`.
5. Create or update relevant entity pages in `wiki/entities/`.
6. Create or update relevant concept pages in `wiki/concepts/`.
7. Update `wiki/index.md` with new and changed pages.
8. Append an entry to `wiki/log.md`.

### Query (answering a question)

1. Read `wiki/index.md` to identify relevant pages.
2. Read the relevant wiki pages.
3. Synthesize an answer with citations to wiki pages and original sources.
4. If the answer is substantial and reusable, file it as a new page in `wiki/analyses/` and update the index.

### Lint (health check)

1. Scan all wiki pages for:
   - Contradictions between pages
   - Stale claims superseded by newer sources
   - Orphan pages with no inbound links
   - Important concepts mentioned but lacking their own page
   - Missing cross-references
   - Data gaps worth investigating
2. Report findings and suggest fixes.
3. Apply fixes with human approval.
4. Log the lint pass in `wiki/log.md`.

## Log Format

Each log entry uses this format for parseability:

```
## [YYYY-MM-DD] action | Subject
Description of what was done.
```

Actions: `ingest`, `query`, `lint`, `update`, `create`.

## Index Format

The index groups pages by category with a one-line description each:

```
## Sources
- [[sources/article-name]] — One-line summary (YYYY-MM-DD)

## Entities
- [[entities/entity-name]] — One-line description

## Concepts
- [[concepts/concept-name]] — One-line description

## Analyses
- [[analyses/analysis-name]] — One-line description (YYYY-MM-DD)
```
