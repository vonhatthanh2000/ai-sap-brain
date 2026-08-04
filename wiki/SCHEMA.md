# Wiki Schema

This wiki is the workspace's long-term, interlinked knowledge layer.

The root `USER.md` is the canonical portable user profile. Link to it from
`wiki/index.md`; do not duplicate it under `wiki/pages/`.

## Layers

- `raw/`: source records and provenance; do not silently rewrite source material.
- `pages/`: maintained synthesis about entities, concepts, projects, and decisions.
- `index.md`: discovery map for every durable page.
- `log.md`: append-only history of ingests, updates, queries, and lint passes.
- `inbox.md`: unprocessed or uncertain material.

## Page Rules

- Give one durable subject or relationship a clear home.
- Link related pages using relative Markdown links.
- Cite the source file or user confirmation behind durable claims.
- Mark uncertainty, contradictions, and stale claims explicitly.
- Update all affected pages when new evidence changes an existing relationship.
- Keep current project state in project files; the wiki stores durable synthesis.

## Page Types

- **Profile pages:** durable scope, purpose, or operating context for the workspace.
- **Entity pages:** a durable person, organization, system, tool, or topic.
- **Relationship pages:** a maintained connection, comparison, or dependency spanning
  multiple entities.
- **Decision pages:** a decision, its rationale, status, and source.
- **Source pages:** a synthesis of one or more records in `raw/`, with links back to
  the source material.

Use the narrowest applicable page type. Create a new page only when its subject is
likely to be reused; otherwise keep unprocessed material in `inbox.md`.

## Links and Provenance

- Every durable page must be linked from `index.md` with a one-line description.
- Link to the exact raw record, local file, or user confirmation that supports each
  material claim; do not treat a synthesized page as its own evidence.
- Keep raw records unchanged after capture. If a source must be corrected or replaced,
  add a new dated record and mark the earlier one superseded in the synthesis.
- Label unresolved claims as **Uncertain**, competing claims as **Contradiction**, and
  time-sensitive claims as **Stale as of YYYY-MM-DD** when appropriate.

## Operations

### Ingest

Read approved sources, discuss uncertain conclusions, update affected pages and the
index, then append a dated log entry. Store a source record in `raw/` when the
evidence is not already preserved in a stable local file.

### Query

Read `index.md` first, follow only relevant links, and cite the local pages and sources
used. Read the linked root `USER.md` when user context matters. File durable new
synthesis back into the wiki when the user approves.

### Lint

Check for contradictions, stale claims, orphan pages, missing links, unsupported claims,
and important entities without pages.

## Log Format

```text
## [YYYY-MM-DD] action | Short title
```

Vector search, embeddings, databases, and RAG are not required for this workspace.
