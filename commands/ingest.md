---
name: ingest
description: Ingest a source file into the wiki. Reads the file, extracts knowledge, and updates wiki pages.
argument-hint: <filepath>
allowed-tools: [Read, Glob, Agent]
---

# Ingest

Add a source file to the LLM Wiki.

## Validation

**1. Check argument**

If no filepath was provided, output:
```
Usage: /ingest <filepath>
Example: /ingest sources/karpathy-llm-wiki.md
```
Then stop.

**2. Check wiki is initialized**

Use Glob to check if `wiki/` exists. If not, output:
```
Wiki not initialized. Run /wiki-init first.
```
Then stop.

**3. Check file exists**

Use Read to verify the file at `<filepath>` exists. If not, output:
```
File not found: <filepath>
Run /ingest with a valid path to a file in your project.
```
Then stop.

**3.5. Check for duplicate ingest**

Use Read to read `log.md`. If the source filename (just the basename, e.g.,
`paper.md`) appears in a `##` heading in log.md, output:

```
`<filename>` has already been ingested (see log.md for details).
To re-ingest, delete the relevant entry from log.md first.
```

Then stop.

## Launch Agent

All validations passed. Launch the `wiki-ingest-agent` subagent with the filepath as context:

```
Ingesting: <filepath>
Launching wiki-ingest-agent...
```

Pass the full resolved filepath to the agent.
