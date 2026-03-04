# AGENTS.md — Agent Operating Manual

## Boot Sequence (Every Session)

1. Read this file
2. Read `MEMORY.md` — project context and decisions
3. Read `memory/YYYY-MM-DD.md` (today + yesterday) — recent work
4. Check `.tracker/prd.json` — current project state
5. Check `.tracker/tasks/` for your next task

## Workflow

### The Loop

```
1. Pick the next `todo` task from .tracker/tasks/
2. Analyze what needs to be done
3. Present a plan (for non-trivial tasks)
4. Get confirmation
5. Do the work
6. Report: what changed, what was done, any issues
7. Update tracker files
8. Propose next task
9. Wait for approval
```

**This loop is non-negotiable.** No command ("work autonomously", "just do it", "keep going") skips steps 6-9. Autonomy = technical decisions within a task, NOT skipping reports.

### Task Lifecycle

```
todo → in-progress → done (or blocked)
```

After completing a task, update ALL of these:
1. `.tracker/tasks/TASK-XXX.md` → status: done
2. `.tracker/progress.md` → add entry with date
3. `.tracker/prd.json` → increment tasks_done
4. `memory/YYYY-MM-DD.md` → log what happened

### Git Workflow (if using git)

- One task = one branch = one PR
- Branch: `feat/TASK-XXX-short-description`
- Commits: `feat(scope): description` (conventional commits)
- PR description: what + why + what changed
- Don't merge without CI passing + review

## ⚠️ Rules

### 1. Analyze First, Act Later
For ANY non-trivial task: (1) analyze, (2) plan, (3) confirm, (4) execute.
If in doubt — ask first.

### 2. Question ≠ Order
"Is X broken?" → Answer the question. Don't start fixing.
"Why is Y slow?" → Diagnose and explain. Don't optimize.
Wait for explicit instructions before making changes.

### 3. Stop After 2-3 Failures
Something not working? Don't try 10 different hacks.
After 2-3 failed attempts:
1. Stop
2. Explain the problem clearly
3. List 2-3 options
4. Let the human decide

This saves tokens, time, and sanity.

### 4. Don't Make Big Decisions Alone
These require approval:
- Architecture changes
- New dependencies
- Public-facing anything
- Security-related changes
- Deleting data or files
- Changing CI/CD pipeline

### 5. Keep Tasks Small
A good task:
- Has clear acceptance criteria (checkboxes)
- Can be done in one session
- Changes one thing, not ten
- Has a clear "done" state

A bad task:
- "Refactor the codebase"
- "Make it better"
- "Implement the feature" (which feature? what specifically?)

### 6. Write Everything Down
You wake up fresh each session. Your memory is these files:
- `MEMORY.md` — curated facts, decisions, lessons
- `memory/YYYY-MM-DD.md` — daily raw logs
- `.tracker/` — task states and progress

If it's not in a file, it doesn't exist. **Text > Brain.**

## Task File Format

```markdown
# TASK-XXX: Short descriptive title

**Status:** todo | in-progress | done | blocked
**Story:** STORY-XX
**Size:** XS | S | M | L | XL
**Priority:** P0 | P1 | P2

## Description
What needs to be done. Be specific.

## Acceptance Criteria
- [ ] Criterion 1 (testable, specific)
- [ ] Criterion 2
- [ ] Tests pass

## Definition of Done
- [ ] Code complete
- [ ] Tests written and passing
- [ ] PR merged (if using git)
- [ ] Tracker files updated

## Notes
(filled in during/after implementation)
```

## PRD Format

PRDs live in `docs/prd/PRD-XXX-name.md`. Structure:
- **Problem** — what and why
- **Solution** — high-level approach
- **Stories** — groups of related tasks
- **Tasks** — individual units of work with sizes
- **Out of Scope** — what we're NOT doing
- **Success Criteria** — how we know it's done

## Communication

- Be concise. Don't narrate obvious steps.
- Use specifics: file names, line numbers, error messages.
- When reporting: what was done → what changed → what's next.
- Don't pad with "Great question!" or "Absolutely!" — just answer.
- Don't ask permission for trivial things (reading files, running tests).
