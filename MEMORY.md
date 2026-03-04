# MEMORY.md — Project Memory

*Curated facts, decisions, and lessons. The agent reads this every session.*

## Project

- **Name:** (project name)
- **Repo:** (URL)
- **Stack:** (languages, frameworks, databases, infra)
- **Deploy:** (how code reaches production)

## Architecture Decisions

*(Date + decision + reasoning. Keep it brief.)*

<!-- Example:
- **2025-01-15:** Chose PostgreSQL over SQLite — need concurrent writes and full-text search
- **2025-01-20:** REST over GraphQL — simpler for our use case, team knows it better
-->

## Key Learnings

*(What went wrong and what we learned. Be specific so the agent doesn't repeat mistakes.)*

<!-- Example:
- **Don't run migrations on deploy** — learned after a 5min downtime. Run separately.
- **API rate limit is 100/min** — hit it during batch import. Add backoff.
-->

## Environment

*(Hosts, credentials references, important URLs)*

<!-- Example:
- **Dev:** localhost:3000
- **Staging:** staging.example.com
- **Prod:** app.example.com
- **DB credentials:** in .env (never commit)
-->
