# llm-wiki

A Claude Code plugin for maintaining a personal knowledge base using the LLM Wiki workflow — inspired by [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Raw sources stay immutable. Claude maintains a structured `wiki/` layer on top.

## Install

```bash
/plugin install <your-github-username>/llm-wiki
```

## Quickstart

```bash
# 1. Initialize wiki structure in your project
/wiki-init

# 2. Drop a file in sources/ and ingest it
cp ~/Downloads/interesting-paper.pdf sources/
/ingest sources/interesting-paper.pdf

# 3. Ask questions naturally — wiki-query triggers automatically
# "What do I know about transformer attention?"
# "Summarize what I've learned about RAG"

# 4. Periodically health-check your wiki
/lint
```

## How It Works

```
sources/          ← Raw files you drop here (never modified)
wiki/
  concepts/       ← Idea and framework pages
  entities/       ← People, tools, papers, projects
  insights/       ← Cross-document synthesis
index.md          ← Content catalog
log.md            ← Append-only ingest history
CLAUDE.md         ← Wiki schema (auto-generated)
```

**`/wiki-init`** — One-time setup. Creates the directory structure and `CLAUDE.md` schema in your current project.

**`/ingest <file>`** — Ingests a source file. An autonomous agent reads the file, extracts concepts/entities/insights, creates or updates wiki pages, and logs the operation.

**Query (automatic)** — Ask questions like "what do I know about X?" in any project with a wiki. Claude reads `index.md` and relevant pages before answering.

**`/lint`** — Health check. Reports orphan pages, stale index entries, missing source citations, and possible contradictions. Never auto-fixes.

## Design Principles

- **Zero dependencies** — no vector databases, no external APIs
- **Sources are immutable** — wiki/ is the derived layer
- **Every page cites its source** — prevents hallucination drift
- **Lint reports only** — you decide what to fix

## License

MIT
