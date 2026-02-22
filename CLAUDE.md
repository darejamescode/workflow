# CLAUDE.md — AI Assistant Guide for `workflow`

This file provides context and conventions for AI assistants (e.g., Claude Code) working in this repository. Keep this file up to date as the project evolves.

---

## Project Overview

**Repository:** `darejamescode/workflow`
**Status:** Early-stage / skeleton project — no application code exists yet.
**Purpose:** To be determined as the project grows. Currently contains only an initial commit with a placeholder `README.md`.

---

## Repository Structure

```
workflow/
├── README.md       # Project title placeholder
└── CLAUDE.md       # This file — guidance for AI assistants
```

As the project grows, update this section to reflect the actual directory layout.

---

## Git Conventions

### Branching

- All AI-assisted work must happen on branches prefixed with `claude/` (e.g., `claude/<task-id>`).
- Never push directly to `master` without explicit permission.
- Branch names are typically auto-generated and follow the pattern: `claude/<slug>-<session-id>`.

### Commits

- Write clear, imperative commit messages: `Add user authentication`, `Fix null pointer in parser`, `Refactor DB layer`.
- Keep commits atomic — one logical change per commit.
- Do not commit generated files, secrets, or build artifacts.

### Push

- Always use: `git push -u origin <branch-name>`
- On network failure, retry up to 4 times with exponential backoff: 2s, 4s, 8s, 16s.

---

## Development Workflow

> **Note:** No build system, test framework, or dependency manager has been configured yet. Update this section as the stack is decided.

### Recommended first steps when the stack is chosen

1. Initialize a package manager (`npm init`, `poetry init`, `go mod init`, etc.).
2. Add a linter and formatter appropriate for the language.
3. Set up a test framework and add a `test` script/command.
4. Add a `Makefile` or equivalent task runner with standard targets: `build`, `test`, `lint`, `clean`.
5. Configure CI/CD (e.g., GitHub Actions) to run tests and linting on every PR.

### Commands to document here (fill in once configured)

| Task | Command |
|------|---------|
| Install dependencies | _TBD_ |
| Run development server | _TBD_ |
| Run tests | _TBD_ |
| Lint / format code | _TBD_ |
| Build for production | _TBD_ |

---

## Code Style & Conventions

No language or framework has been selected yet. Once chosen, document the following here:

- **Language version** (e.g., Python 3.12, Node 22, Go 1.23)
- **Formatter** (e.g., Prettier, Black, gofmt)
- **Linter** (e.g., ESLint, Ruff, golangci-lint)
- **Style guide** followed (e.g., Airbnb, PEP 8, Google)
- **Naming conventions** for files, functions, classes, constants

---

## Testing

No testing framework is configured yet. When one is added:

- Document the framework and version.
- Describe where tests live (e.g., `tests/`, `__tests__/`, `*_test.go`).
- Describe how to run a single test vs. the full suite.
- State coverage requirements if any.

---

## Environment & Configuration

No environment variables or secrets are required at this stage. When they are:

- Use a `.env` file locally (never commit it — add to `.gitignore`).
- Document every required variable in a `.env.example` file.
- Describe where to obtain secrets (e.g., "request from project owner", "generate via `openssl rand -hex 32`").

---

## AI Assistant Guidelines

### Guiding principles

1. **Read before modifying.** Always read a file before editing it.
2. **Minimal changes.** Only change what is explicitly requested or clearly necessary. Avoid refactoring, adding comments, or cleaning up unrelated code.
3. **No secrets.** Never commit API keys, tokens, passwords, or credentials.
4. **Keep CLAUDE.md current.** After any significant structural change (new language, framework, directory, workflow), update this file.
5. **Prefer editing over creating.** Edit existing files rather than creating new ones unless a new file is genuinely required.

### What to do when the stack is undecided

- Ask the user which language/framework they want before scaffolding.
- Do not introduce dependencies or opinionated structure without confirmation.

### Security

- Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- Validate all user input at system boundaries.
- Do not add backwards-compatibility shims or feature flags unless explicitly requested.

---

## CI/CD

No CI/CD pipelines are configured. When added, document:

- The CI platform (GitHub Actions, GitLab CI, CircleCI, etc.)
- Which checks run on PR (lint, test, build, security scan)
- Deployment targets and how to trigger a deploy

---

## Updating This File

Whenever significant project changes occur, update the relevant sections:

- New dependency added → update **Development Workflow**
- Framework chosen → update **Code Style**, **Testing**, **Commands**
- New environment variable → update **Environment & Configuration**
- New CI pipeline → update **CI/CD**
- Directory restructure → update **Repository Structure**
