# TOOLS.md — Available Tools & Setup

*Document what the agent has access to and how to use it.*

## Development

- **Language:** (e.g., Go 1.22, Python 3.12, Node 22)
- **Package manager:** (e.g., npm, pip, cargo)
- **Build command:** (e.g., `go build ./...`, `npm run build`)
- **Test command:** (e.g., `go test ./...`, `npm test`)
- **Lint command:** (e.g., `golangci-lint run`, `eslint .`)

## Git

- **Default branch:** main
- **Branch naming:** `feat/TASK-XXX-short-description`
- **Commit format:** `feat(scope): description` (conventional commits)
- **PR process:** (describe your flow)

## CI/CD

- **CI:** (GitHub Actions, GitLab CI, etc.)
- **Deploy:** (how does code get to production?)

## External Services

*(List APIs, databases, hosting, etc. with access notes)*

## Sub-Agents (if using agent orchestration)

*(List available models and when to use which)*

- **Coding:** (primary model for code changes)
- **Fast/cheap:** (for simple tasks)
- **Long context:** (for large file analysis)

### Sub-Agent Rules
- Break tasks into small focused pieces
- Always verify sub-agent output
- If a sub-agent fails 2-3 times, escalate to human
