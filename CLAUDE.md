# Project Instructions

## How to Work

1. Read `MEMORY.md` for project context
2. Check `.tracker/prd.json` for current state
3. Find next `todo` task in `.tracker/tasks/`
4. **Plan → Confirm → Execute → Report → Update tracker**

## Rules

- **One task at a time.** Finish, report, update tracker, then propose next.
- **Analyze first.** For non-trivial tasks: present a plan, wait for OK.
- **Question ≠ Order.** "Is X broken?" means answer, not fix.
- **Stop after 2-3 failures.** Explain the problem, list options, let me decide.
- **No big decisions alone.** Architecture, dependencies, security — ask first.
- **Write it down.** Update `MEMORY.md` with decisions/lessons. Update `memory/YYYY-MM-DD.md` with daily work.

## After Each Task

1. Update `.tracker/tasks/TASK-XXX.md` → status: done
2. Update `.tracker/progress.md` → add entry
3. Update `.tracker/prd.json` → increment tasks_done
4. Update `memory/YYYY-MM-DD.md` → log what happened

## Git (if using)

- One task = one branch = one PR
- Branch: `feat/TASK-XXX-short-description`
- Commit: `feat(scope): description`
