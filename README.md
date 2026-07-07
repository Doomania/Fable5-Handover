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

## Usage

### Claude Code (primary)
```bash
git clone https://github.com/Doomania/Fable5-Handover.git
cd Fable5-Handover
claude
```
- `CLAUDE.md` loads automatically every session — no action needed.
- Orchestrator (you, main session) reads `docs/handover.md` sections on trigger — see routing table in `CLAUDE.md`.
- Subagents auto-load from `.claude/agents/` by filename. Invoke with `@executor` / `@judge` or let Claude Code route by task match.
- Hook: copy `.claude/hooks/validate_output.py` reference into `.claude/settings.json` under `PostToolUse` to run schema checks with zero LLM cost.

### Claude.ai (Projects)
- Create a Project.
- Paste §14 (in `CLAUDE.md`) into Project Instructions.
- Upload `docs/handover.md` as Project Knowledge — retrieved on demand, not always loaded.

### API / other frameworks (incl. local/Ollama)
- Orchestrator process: `system` = full `docs/handover.md`.
- Worker calls: `system` = §14 only (top of `CLAUDE.md`).
- Judge calls: `system` = `.claude/agents/judge.md`.
- Cache all three — set once per session, not per request.

### New pipeline bootstrap
1. Do the task manually 3× (no template yet).
2. Extract template from the 3 outputs.
3. Write rubric + 3 anchors (see `docs/handover.md` §9).
4. Cheap tier runs 5× against template + rubric via `executor.md` + `judge.md`.
5. ≥90% pass → copy `docs/manifest_example.json`, adjust fields, promote to production.

Full detail: `docs/handover.md` §11 (deployment), §13 (placement), §23 (bootstrap).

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
