# Daily Memory

Each day gets a file: `YYYY-MM-DD.md`

## Format

```markdown
# 2025-01-15

## Tasks Completed
- TASK-001: Implemented user auth — PR #5 merged
- TASK-002: Fixed login redirect bug

## Decisions Made
- Chose JWT over sessions for API auth (stateless, easier to scale)

## Blockers / Issues
- CI runner is slow (~5min per build) — investigate caching

## Notes
- Human prefers detailed PR descriptions
- Tests must cover error paths, not just happy path
```

Keep it factual. This is a log, not a journal.
