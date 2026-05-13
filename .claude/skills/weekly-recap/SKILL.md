---
name: weekly-recap
description: "Use this skill when the user asks to run a weekly review, generate a weekly recap, summarize the week, or do a weekly check-in. Triggers include: 'run my weekly recap', 'weekly review', 'summarize this week', 'end of week review', 'Friday review'. Do NOT use for mid-session summaries or single-decision summaries — those are just 5-bullet summaries, not this skill."
---

# Weekly Recap Skill

## What this does
Generates a structured weekly review covering what happened, what was decided, what's blocked, and what happens next. Pulls from session summaries, DECISIONS log, and context files.

## Inputs needed
Before running, ask the user for:
1. What's in DECISIONS this week? (paste or say "check it")
2. Any major wins this week?
3. Any experiments that returned data?
4. Anything you've been avoiding?

If the user says "just run it" — generate with what's in context and flag gaps.

## Output format

Produce exactly this structure, no more, no less:

---
WEEK OF: [date]

DECISIONS MADE
[3-5 bullets: what was decided, one line each]

EXPERIMENTS IN FLIGHT
[List active experiments with status: NOT STARTED / RUNNING / SIGNAL RECEIVED / KILLED]
- Medical interviews: [status + count if known]
- IH $99 experiment: [status]
- [others]

WHAT WE LEARNED
[2-3 sentences on the highest-signal thing learned this week. If nothing new learned, say so explicitly — don't fabricate insight.]

WHAT'S BLOCKED
[Bullet list. Be specific. "Waiting for Reddit API" not "some things are blocked."]

TOP 3 FOR NEXT WEEK
[Numbered. Ordered by priority. No more than 3.]

GUT CHECK (1-10)
- Confidence the right idea is being pursued: [score]/10
- Validation speed (am I moving fast enough?): [score]/10
- Focus (did I work on the right things?): [score]/10

If any score is 5 or below, add one sentence: what would move it up 2 points?

ONE NOTE TO FUTURE-ME
[One sentence. Write it to yourself 4 weeks from now.]
---

## Quality bar
- No padding. If a section is empty, say "nothing this week" — don't fill it with fluff.
- The gut check scores must be honest. If everything is 9/10 every week, the skill is being gamed.
- Total output should fit on one printed page. If it doesn't, it's too long.
