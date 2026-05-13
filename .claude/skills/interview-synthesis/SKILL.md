---
name: interview-synthesis
description: "Use this skill when the user shares interview notes, call transcripts, or raw notes from a customer discovery conversation and wants them processed into structured insights. Triggers include: 'synthesize this interview', 'process my call notes', 'what did I learn from this interview', 'extract insights from this call', 'run interview synthesis'. Do NOT use for general summarization of articles or research — this is specifically for human interview/conversation data."
---

# Interview Synthesis Skill

## What this does
Transforms raw interview notes or transcripts into structured signal: pain points, jobs-to-be-done, verbatim quotes, assumptions confirmed/challenged, and what to probe next.

## Inputs needed
- Raw notes or transcript (paste or attach)
- Who was interviewed: [role / persona]
- Which project: [Medical AI Ops / Pain Intelligence Platform / other]
- Interview number: [e.g., Interview #3 of target 8]

## Workflow

Step 1 — Extract raw pain points
Pull every complaint, frustration, workaround, or "wish I had" mentioned. List verbatim where possible. Don't interpret yet.

Step 2 — Cluster by theme
Group pain points into 3-5 themes. Name each theme in 3-5 words. Count how many distinct statements map to each theme.

Step 3 — Score signal strength per theme
For each theme, rate: HIGH / MEDIUM / LOW based on:
- How emotionally charged was the language?
- Did they volunteer it or were they asked directly?
- Do they have a workaround today (= real pain) or is it hypothetical?

Step 4 — Pull verbatim quotes
Extract 2-3 best quotes — the ones you'd want to show an investor or use in a landing page. Exact words, no paraphrase.

Step 5 — Assumptions check
List which pre-existing hypotheses from 00-context were:
- CONFIRMED (evidence in this interview)
- CHALLENGED (contradicted or complicated)
- NOT ADDRESSED (didn't come up)

Step 6 — What to probe next
2-3 follow-up questions this interview raised that should go into the next call script.

## Output format

---
INTERVIEW #[N] — [Role] — [Date]
Project: [Medical AI Ops / Pain Intelligence Platform]

PAIN THEMES (ranked by signal strength)
1. [Theme name] — [HIGH/MED/LOW] — [N statements]
   [2-sentence summary of what they said]

2. [Theme name] — [HIGH/MED/LOW] — [N statements]
   [2-sentence summary]

[continue for all themes]

BEST QUOTES
"[verbatim quote]" — [who said it, their role]
"[verbatim quote]"

ASSUMPTIONS CHECK
Confirmed: [list]
Challenged: [list — be specific about what was contradicted]
Not addressed: [list]

RUNNING PATTERN (after interview #2+)
Do any themes match what came up in previous interviews? If yes, note it.
[First interview: leave blank]

PROBE NEXT TIME
1. [Question]
2. [Question]
3. [Question]

KILL GATE STATUS
For Medical AI Ops — target: 6+ people mentioning same 3 themes by interview #8
Current: [N] interviews done | Themes appearing 2+ times: [list or "none yet"]
---

## Quality bar
- Verbatim quotes are required. Paraphrased quotes are worthless for landing pages and investor convos.
- The kill gate status section must be updated every time. It's the whole point.
- "Not addressed" in assumptions is data — don't skip it.
- If the notes are too sparse to synthesize properly, say so and list what's missing.
