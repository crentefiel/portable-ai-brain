---
name: portable-ai-brain
description: >
  Consult and update a portable local AI brain (external memory) before and after tasks.
  Use when starting any non-trivial task, when you need past lessons or experiences,
  when you discover something useful, or when finishing a task that produced new knowledge.
  Compatible with Codex and Antigravity. Never stores secrets.
---

# Portable AI Brain

This skill gives the agent access to a local, portable external memory that survives across sessions and tools.

## Rules

1. Before starting a non-trivial task, recall relevant records from the brain (by project, tags, or keywords).
2. Distinguish **verified** knowledge from **proposed** hypotheses. Never treat an unverified entry as fact.
3. After a real test or confirmed outcome, propose a new record (status: `proposed`) with clear evidence.
4. Only mark something `verified` after explicit evidence (test result, human confirmation, or linked SHA).
5. Never store passwords, tokens, API keys, or credentials.
6. Do not delete or overwrite existing verified records silently. Use `supersedes` when replacing.
7. Prefer the local brain directory (default: `C:\AI-Brain` on Windows, `~/AI-Brain` elsewhere). Do not publish private memories.

## Typical flow

1. **Recall** — search memory/experience/errors for the current project or topic.
2. **Work** — implement and test.
3. **Propose** — write a new JSON record under the appropriate folder with status `proposed`.
4. **Verify** — only after confirmation, update status to `verified` and attach evidence.

## Record location

Records live as JSON or Markdown files under:

```
<brain-root>/agents/<agent-id>/
  knowledge/
  memory/
  experience/
  errors/
  ideas/
  ...
```

Use the schema in `schemas/memory-entry.schema.json`.

## Example propose

Create a file such as `errors/lesson-2026-12-08-001.json` with at least:

- id, agentId, kind, title, summary, status: "proposed", createdAt, tags

Then tell the user what was recorded.
