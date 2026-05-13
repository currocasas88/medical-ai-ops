---
name: Medical AI Ops — Claude Code Config
---

# Medical AI Ops — Claude Code Context

## Mission
Validate whether medical/dental practices have acute pain around admin overhead that AI can solve. Pre-build validation only.

## Stack
- Node.js (scripts, agents)
- Claude API (interviews synthesis, competitor analysis)
- Local file-based data (no databases yet — validation only)

## Key files
- `00-context.md` — in Drive (AI Ventures > 01 — Medical AI Ops)
- Interview notes → `src/interviews/` (raw transcripts here)
- Synthesis outputs → `src/interviews/` (structured signal here)

## Hard rules
🚨 HIPAA flag: If product concept touches patient data, immediately note BAA + AWS HIPAA services requirement
Do not build product. Validation only. Kill or pivot if interviews don't show 6+ people with same 3 pain points.
Every interview gets synthesized with the interview-synthesis skill before moving to next.

## When stuck
- Check 00-context.md in Drive for ICP and assumptions
- Review previous interview syntheses in src/interviews/
- Ask: "What would invalidate this ICP?" not "How do I build this?"

## Model defaults
- Sonnet 4.6 for interview synthesis, competitor analysis
- Haiku for classification tasks
- Opus only if genuinely stuck on strategic question

## Subagents to use
- Explore: for codebase/file research
- (Future) validator: for rubric-based interview quality checks
