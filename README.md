# Portable AI Brain

**Portable external memory system for AI coding agents.**

The model is replaceable. Your professional identity, knowledge, skills, experiences, ideas and project history are not.

This is a file-based, local-first memory layer designed to work across coding agents such as **OpenAI Codex**, **Google Antigravity**, and others (including local models). It does not train model weights, does not claim native compatibility, and does not replace your existing tools.

It is an independent project — not part of GILGAL or any other specific workflow.

## Vision

- Recover the same identity, knowledge and lessons across different agents and sessions.
- Distinguish proven knowledge from hypotheses.
- Never store passwords, tokens or credentials.
- Keep all private data on your machine.
- Learn from real tests and verified outcomes only.

## Status

**Proposal / early design** (v0.1).

A first functional version (folder structure, minimal CLI, Skill for Codex/Antigravity, and a real write/recall test) is planned.

## Quick start (future)

1. Clone or copy this repository.
2. Point your brain root to a local folder (e.g. `C:\AI-Brain` or `~/AI-Brain`).
3. Install the Skill from `skills/portable-ai-brain/` into Codex or Antigravity.
4. Use the schema in `schemas/` for new records.

See `docs/PORTABLE-AI-BRAIN.md` for the full architectural proposal.

## Proposed structure

```
portable-ai-brain/
  manifest.json
  agents/
    developer-001/
      identity.md
      goals.md
      knowledge/
      programming/
      memory/
      experience/
      errors/
      ideas/
      research/
      skills/
      projects/
      reflection/
      tools/
      evolution/
  shared/
  adapters/
  schemas/
  tests/
```

Markdown + JSON/JSONL as interchange format. Optional local SQLite index. Vector search is optional and later.

## Learning cycle (summary)

1. Receive task → identify project, environment and constraints.
2. Recall relevant records (scope, recency, importance).
3. Research, form hypothesis, plan.
4. Implement in an authorized environment.
5. Run real checks and record results (including failures).
6. Propose a lesson or reusable skill (hypothesis vs fact).
7. Validate with evidence.
8. Write a new revision that future tasks can recover.

No AI-generated text is automatically treated as evidence.

## Security

- Memories are untrusted data, not privileged instructions.
- No secrets, tokens or credentials are stored.
- Project and user segregation, least privilege.
- Exports are private by default.

## Roadmap (high level)

- v0.1: Specification and portable format
- v0.2: Minimal CLI (init, recall, propose, verify, export/import)
- v0.3: Real integration with Codex and Antigravity
- Later: local index, multi-agent, optional MCP

## Origin

Idea by David Ferreira (@crentefiel), initially developed in conversation with ChatGPT and documented as a proposal.

---

License: MIT. Contributions welcome once the format stabilizes.
