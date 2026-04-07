---
name: wiki-init
description: Initialize a new LLM Wiki in the current project directory. Creates sources/, wiki/, index.md, log.md, and CLAUDE.md with wiki schema.
allowed-tools: [Read, Write, Glob]
---

# Wiki Init

Set up the LLM Wiki structure in the current project directory.

## Steps

**1. Guard: check if wiki already exists**

Use Glob to check for `CLAUDE.md` or `index.md` in the current directory. If either exists, output:

```
Wiki already initialized (found existing wiki/ or CLAUDE.md).
Aborting to prevent overwriting your data.
```

Then stop. Do not create any files.

**2. Create directory structure**

Create the following directories (use Write with placeholder `.gitkeep` files so git tracks them):
- `sources/.gitkeep`
- `wiki/concepts/.gitkeep`
- `wiki/entities/.gitkeep`
- `wiki/insights/.gitkeep`

**3. Write `index.md`**

Write this exact content to `index.md`:

# Wiki Index

<!-- Add entries here as you ingest sources. Format:
## Category Name
- [Page Title](wiki/concepts/page-name.md) — one-line description
-->

## Uncategorized

<!-- Move entries to named categories as your wiki grows -->

**4. Write `log.md`**

Write this exact content to `log.md`:

# Ingest Log

<!-- Append-only. Do not edit existing entries. Format:
## [ISO-8601 timestamp] source-filename
- Concepts added/updated: ...
- Entities added/updated: ...
- Pages modified: ...
-->

**5. Write `CLAUDE.md`**

Write the following wiki schema as the project's `CLAUDE.md`. If a `CLAUDE.md` already exists, append the content under a `## LLM Wiki` heading instead of overwriting.

# LLM Wiki

This project uses the LLM Wiki workflow. Claude maintains a structured
knowledge base in `wiki/` derived from raw sources in `sources/`.

## Directory Layout

- `sources/` — raw, immutable source files. Never modify files here.
- `wiki/concepts/` — concept pages (ideas, frameworks, methods, terminology)
- `wiki/entities/` — entity pages (people, tools, projects, papers, organizations)
- `wiki/insights/` — cross-document synthesis and conclusions
- `index.md` — content catalog organized by user-defined categories
- `log.md` — append-only ingest history

## Page Format

Every wiki page must follow this structure:

```
# Page Title

[Body — explanation, context, relationships to other concepts]

## Sources

- [source-filename](../../sources/source-filename.ext)
```

Cross-references use relative links: `[Concept Name](../concepts/concept-name.md)`

## Naming Convention

- Files: `wiki/<type>/<kebab-case-name>.md`
- Examples: `wiki/concepts/retrieval-augmented-generation.md`, `wiki/entities/andrej-karpathy.md`

## Index Format

`index.md` uses `## Category` headings. Each entry:
```
- [Page Title](wiki/type/page-name.md) — one-line description
```

## Log Format

`log.md` entries use `## [ISO-8601 timestamp] <source-filename>` headers.
Entries are append-only — never edit or delete existing log entries.

## Rules

1. Never write to `sources/` — it is immutable
2. Every wiki page must have a `## Sources` section
3. `/lint` checks consistency — run it periodically
4. When answering questions, cite wiki pages with `[→ wiki/type/page.md]`

**6. Print confirmation**

Output this exact tree:

```
Wiki initialized successfully!

  sources/
  wiki/
    concepts/
    entities/
    insights/
  index.md
  log.md
  CLAUDE.md

Next step: drop files into sources/ and run /ingest <filepath>
```
