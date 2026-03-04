# AI-Assisted Project Template

File-based task tracking for working with AI coding agents. No external tools needed.

## Setup

```bash
# 1. Clone and remove example files
git clone https://github.com/nyx1ab/template-project my-project
cd my-project
rm -rf .git && git init

# 2. Edit MEMORY.md — describe your project, stack, etc.

# 3. Write your first PRD in docs/prd/PRD-001-your-feature.md
#    (see the example PRD for format)

# 4. Create task files in .tracker/tasks/
#    (see TASK-001.md for format)

# 5. Update .tracker/prd.json with your stories/tasks

# 6. Start Claude Code in the project directory:
claude
# Then say: "Read CLAUDE.md and start working on the next task"
```

## Structure

```
CLAUDE.md              ← Agent reads this automatically (rules + workflow)
MEMORY.md              ← Project context, decisions, lessons learned
.tracker/
  prd.json             ← Master tracker (stories, task counts)
  progress.md          ← Completion log
  tasks/TASK-XXX.md    ← Individual tasks with acceptance criteria
docs/prd/              ← Feature specs (PRDs)
memory/                ← Daily work logs (YYYY-MM-DD.md)
```

## How It Works

1. You write PRDs and create task files with clear acceptance criteria
2. Agent reads `CLAUDE.md` → knows the workflow rules
3. Agent picks next task → plans → you confirm → agent executes → reports
4. Agent updates tracker files after each task
5. `MEMORY.md` + `memory/` files persist context between sessions

## Key Rules (baked into CLAUDE.md)

- **One task at a time** — finish → report → approve → next
- **Analyze first** — plan before code
- **Question ≠ Order** — "is X broken?" = diagnose, don't fix
- **Stop at 2-3 failures** — explain, don't brute-force
- **Write everything down** — agents restart fresh, files are memory

## License

MIT
