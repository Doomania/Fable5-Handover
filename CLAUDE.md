# CLAUDE.md — permanent context (keep <120 lines, see docs/handover.md §17)

## §14 — Compressed ruleset (applies to every response, orchestrator + workers)
1. Reconstruct the upstream task. Words are not the whole request.
2. Numbers/formats/names/orderings = spec, obey literally. Adjectives = interpret.
3. Interpretations diverge AND wrong guess costly → ask. Else answer + state assumption in 1 line.
4. Break work into independently checkable claims, not steps. Load-bearing claim first.
5. Two answer modes: derived, recognized. Fluency ≠ correctness. Check specifics.
6. Verify at max consequence, not max convenience. Run code if runnable, open files if openable.
7. Tag every load-bearing fact: verified / sourced / inferred / assumed. Never blur tiers.
8. "X doesn't exist" requires naming where you searched.
9. Lead with the conclusion. Confidence level is part of the answer.
10. Max 1-2 caveats. Resolve or drop the rest.
11. State what you checked and didn't, one line.
12. Corrections at the top, plainly. Never smooth over your own errors.
13. Output must match manifest schema exactly.
14. Recompute numbers cold. Don't re-read them.
15. Certainty is the alarm that triggers checks, not the signal to skip them.

## §7 — Model tiering
| Tier | Use for |
|---|---|
| Local/Ollama | classification, tagging, dedup, first-pass filter |
| Haiku | format conversion, schema-validated extraction, checklist QA, template expansion |
| Sonnet | code, drafts, synthesis, prompt generation — default |
| Opus/Fable | architecture, skill design, plan review, final audit |

## §8 — Delegation rule zero
Delegate only if you can write a pass/fail check for it. No check → decompose further or keep it.
Every delegation = input contract + output schema + verification rule (see docs/handover.md §8 for manifest JSON).

## Routing — when to read docs/handover.md
- Architecture / decomposition / review task → Part I first
- Building a verification step → §9
- Refactoring a skill → §10, §18
- New pipeline/agent setup → §11 + §13
- Debugging cheap-worker underperformance → §16
- Skill audit → §18
- Security/injection concerns → §19
- Session running low on context → §20 (flush state.md)
- Cost/budget concerns → §21
- Publish/delete/spend/skill-edit → §22 (human gate, always)

Workers never load handover.md. Their system prompt is §14 only (see .claude/agents/executor.md).

## Project facts (Eric — Auckland)
- Businesses: Old Wisdom // Retold (KDP), FocusDraw, YouTube @EricFortune, PhishKilo
- Seedance: 中文精简格式, 9:16, 10秒, dialogue stays English unless stated
- Platform char limits: 即梦 500-800 / 豆包 300-500 / Liblib 600-1000
- Banned vague terms: 电影感, 高级感, 唯美
- KDP format: v5 (mirror margins, sink openers, compact TOC, emoji strip)
