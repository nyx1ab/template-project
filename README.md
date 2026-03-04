# 🤖 AI-Assisted Project Template

A project structure for working with AI coding agents (Claude Code, Codex, etc.). File-based task tracking, no external tools needed.

Born from shipping real features across multiple projects with AI agents. Every rule exists because we hit the problem without it.

## Quick Start

1. Clone/fork this repo
2. Edit `MEMORY.md` — describe your project
3. Write your first PRD in `docs/prd/`
4. Create tasks in `.tracker/tasks/`
5. Update `.tracker/prd.json` with your stories
6. Point your agent at `AGENTS.md` and start working

## Structure

```
├── AGENTS.md              # Agent instructions — THE important file
├── MEMORY.md              # Project context, decisions, lessons
├── TOOLS.md               # Dev setup, commands, CI notes
├── memory/                # Daily work logs (YYYY-MM-DD.md)
├── docs/prd/              # Product Requirements Documents
└── .tracker/
    ├── prd.json           # Master tracker (stories + counts)
    ├── progress.md        # Chronological completion log
    └── tasks/             # Individual task files (TASK-XXX.md)
```

## Key Principles

- **Text > Brain** — Agents restart fresh. If it's not in a file, it doesn't exist.
- **One task at a time** — Finish → report → approve → next. Always.
- **Small tasks, clear criteria** — Vague tasks produce vague results.
- **Analyze first, act later** — Plans before code.
- **Stop at 2-3 failures** — Don't burn tokens on 10 hacks. Stop and ask.

## Common Mistakes to Avoid

| Mistake | What Happens | Prevention |
|---|---|---|
| "Work autonomously" | Agent does 5 tasks without reporting, breaks something | Workflow loop in AGENTS.md is non-negotiable |
| Vague tasks | Agent interprets differently than you intended | Write acceptance criteria as checkboxes |
| No memory files | Agent repeats mistakes, forgets decisions | Update MEMORY.md + daily logs after each session |
| Multi-task PRs | Impossible to review, hard to revert | One task = one PR |
| "Is X broken?" | Agent starts fixing instead of answering | Rule: Question ≠ Order |

## License

MIT
