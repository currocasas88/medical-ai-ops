# Project Setup Complete

This project is set up with Claude Code infrastructure.

## Quick start

```bash
# Open Claude Code
claude .

# Try a skill
"Run my weekly recap"
"Synthesize this interview"
```

## File structure

```
.
├── .claude/
│   ├── CLAUDE.md              # Claude Code configuration
│   └── skills/
│       ├── weekly-recap/      # Skill for weekly reviews
│       └── interview-synthesis/ # Skill for interview processing
├── src/                       # Source code
├── tests/                     # Tests
└── README.md                  # This file
```

## Key docs (in Google Drive)

- Context: AI Ventures - Curro > [Project Name] > 00-context.md
- Decisions: AI Ventures - Curro > 00 — System > DECISIONS
- Profile: AI Ventures - Curro > 00 — System > CLAUDE-PROFILE

## How to use Claude Code

```bash
cd ~/projects/[project-name]
claude .
```

Skills load automatically. Just ask:
- "Run my weekly recap"
- "Synthesize this interview"
- "Analyze this"
- etc.

Skills will trigger based on keywords in their description.
