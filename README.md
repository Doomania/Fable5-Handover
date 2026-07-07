# Fable5-Handover

Model-agnostic operating system for AI agent work: thinking discipline, delegation architecture, cost tiering, security, and skill maintenance. Works with any model (Sonnet, Opus, Haiku, local/Ollama) — not tied to one model line.

## What's in here

- **`docs/handover.md`** — full reference doc (Parts I–IV). Load into orchestrator-tier sessions or on-demand per CLAUDE.md routing.
- **`CLAUDE.md`** — permanent base context for Claude Code. §14 ruleset + tiering table + routing pointers + project facts. Auto-loads every session.
- **`.claude/agents/executor.md`** — cheap-tier worker (Haiku). Runs manifests only, §14 rules, no design authority.
- **`.claude/agents/judge.md`** — verifier (Sonnet). Scores executor output against 3-layer rubric. Never generates or repairs.
- **`.claude/hooks/validate_output.py`** — zero-token Layer-1 schema/char-limit/banned-term check, runs as PostToolUse hook.
- **`docs/manifest_example.json`** — real task manifest: input contract, output schema, verification rule, budget cap, network allowlist.

## Core idea

Smart model designs the template + rubric once. Cheap model executes N times against the template. Smart model audits a sample. Delegation only happens when a subtask has a checkable pass/fail rule — otherwise it stays at orchestrator level.

## Quick start (Claude Code)

```bash
git clone https://github.com/Doomania/Fable5-Handover.git
cd Fable5-Handover
```

CLAUDE.md loads automatically. Orchestrator reads `docs/handover.md` on trigger (see routing table in CLAUDE.md). Subagents in `.claude/agents/` are picked up by name.

## Local-only (not pushed, gitignored)

`runs/` (execution logs), `proposals/` (draft skill edits), `approved/` (human-approved edits), `.env` (secrets).

## Structure

```
.
├── CLAUDE.md
├── docs/
│   ├── handover.md
│   └── manifest_example.json
└── .claude/
    ├── agents/
    │   ├── executor.md
    │   └── judge.md
    └── hooks/
        └── validate_output.py
```
