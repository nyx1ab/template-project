# 🤖 AI-Assisted Project Template

A battle-tested project structure for working with AI coding agents (Claude Code, Codex, OpenCode, etc.).

Born from real-world experience shipping features across multiple projects. Every file, every rule exists because we learned the hard way what happens without it.

## Quick Start

1. Fork/clone this repo
2. Edit `USER.md` — tell the agent who you are
3. Edit `SOUL.md` — define the agent's personality (or keep the default)
4. Write your first PRD in `docs/prd/`
5. Create tasks in `.tracker/tasks/`
6. Point your agent at `AGENTS.md` and start working

## File Structure

```
├── AGENTS.md              # Agent instructions (READ THIS FIRST)
├── SOUL.md                # Agent personality and behavior
├── USER.md                # About you (the human)
├── MEMORY.md              # Long-term memory (curated)
├── TOOLS.md               # Available tools and setup notes
├── memory/                # Daily session logs
│   └── YYYY-MM-DD.md
├── docs/
│   └── prd/               # Product Requirements Documents
│       └── PRD-001-example.md
└── .tracker/
    ├── prd.json            # Master tracker (stories + progress)
    ├── progress.md         # Human-readable progress log
    └── tasks/
        └── TASK-001.md     # Individual task files
```

## Philosophy

- **Text > Brain** — Agents wake up fresh. Everything must be written down.
- **One task at a time** — Finish, report, get approval, then move on.
- **Small tasks, clear criteria** — Vague tasks produce vague results.
- **Analyze first, act later** — Plans before code. Always.
- **Trust but verify** — Review agent output. Always.

## Lessons Learned (The Hard Way)

See `AGENTS.md` for the full list. Here are the highlights:

- 🔥 **"Question ≠ Order"** — When you ask "is X happening?", the agent might start fixing X. Train it to answer first.
- 🔥 **"Stop chaining workarounds"** — Agents love trying 10 different hacks. Teach them to stop at 2-3 failures and ask.
- 🔥 **"One task, one PR"** — Multi-task PRs are review nightmares.
- 🔥 **"Never skip the report"** — Even with "work autonomously", the agent must report after each task.

## License

MIT — use however you want.
