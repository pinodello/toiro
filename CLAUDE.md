# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Project:** toiro
**Status:** Repository initialized — no source code committed yet.

> Update this section once the project has been bootstrapped. Describe what the project does, its primary use-case, and who the intended users are.

---

## Repository Structure

```
toiro/
├── CLAUDE.md        # This file — AI assistant guidance
└── (project files to be added)
```

> Replace the tree above with the actual layout once the project is set up. Common patterns:
>
> ```
> src/          # Application source code
> tests/        # Test suites
> docs/         # Documentation
> scripts/      # Build / utility scripts
> .github/      # CI/CD workflows and issue templates
> ```

---

## Development Environment

### Prerequisites

> List required runtimes, package managers, and tooling with minimum versions, e.g.:
> - Node.js >= 20
> - Python >= 3.11 with `uv` or `pip`
> - Rust >= 1.77 with Cargo

### Initial Setup

```bash
# Clone the repository
git clone <repo-url>
cd toiro

# Install dependencies (update command to match the actual toolchain)
# npm install        # Node.js
# pip install -e .   # Python
# cargo build        # Rust
```

---

## Common Commands

> Fill in the actual commands once the project is bootstrapped.

| Task | Command |
|------|---------|
| Install dependencies | `<command>` |
| Run development server | `<command>` |
| Run tests | `<command>` |
| Run linter | `<command>` |
| Format code | `<command>` |
| Build for production | `<command>` |
| Type-check | `<command>` |

### Testing

> Describe the test framework, how to run individual tests, and how to run tests for a specific module:
>
> ```bash
> # Run all tests
> <command>
>
> # Run a single test file
> <command> path/to/test_file
>
> # Run tests matching a pattern
> <command> -k "pattern"
> ```

---

## Code Conventions

### General Style

> Document language-specific style rules and which formatter/linter enforces them, e.g.:
> - **Python:** Black for formatting, Ruff for linting (`ruff check .`)
> - **TypeScript/JS:** ESLint + Prettier
> - **Rust:** `cargo fmt` and `cargo clippy`
> - **Go:** `gofmt` / `golangci-lint`

### Naming Conventions

> Add project-specific naming rules, e.g.:
> - Files: `snake_case.py` / `kebab-case.ts` / `PascalCase.tsx`
> - Functions: `camelCase` / `snake_case`
> - Constants: `UPPER_SNAKE_CASE`
> - Types/Classes: `PascalCase`

### Import Order

> Describe expected import ordering, e.g.:
> 1. Standard library
> 2. Third-party packages
> 3. Internal modules (absolute)
> 4. Internal modules (relative)

### Comments and Documentation

- Explain **why**, not what.
- Prefer self-documenting code over inline comments.
- Public API surfaces should have doc-comments.
- Do not leave TODO/FIXME comments in committed code without a linked issue.

---

## Architecture and Key Concepts

> Once the project has a defined architecture, document it here. Describe:
> - The high-level architectural pattern (MVC, hexagonal, event-driven, etc.)
> - Core domain concepts and how they relate
> - Data flow through the system
> - External integrations (databases, APIs, services)
> - Any important design decisions and the reasoning behind them

---

## Git Workflow

### Branches

- `main` — stable, production-ready code. Direct pushes are not allowed.
- `claude/<session-id>` — branches used by AI assistants for automated work.
- Feature branches should follow the pattern `<type>/<short-description>`, e.g. `feat/user-auth`.

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<optional scope>): <short summary>

[optional body]

[optional footer(s)]
```

Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`, `build`.

Examples:
```
feat(auth): add JWT refresh token support
fix(api): handle null response from upstream service
docs: update README with setup instructions
test(parser): add edge-case coverage for empty input
```

### Pull Requests

- Keep PRs focused — one logical change per PR.
- Write a clear description of *what* changed and *why*.
- Ensure all CI checks pass before requesting review.
- Squash or rebase before merging to keep history linear.

---

## CI / CD

> Document the CI pipeline once it is configured:
> - Where workflows are defined (`.github/workflows/`, etc.)
> - What checks run on every PR (lint, test, type-check, build)
> - How deployments are triggered and to which environments

---

## Security Considerations

- Never commit secrets, credentials, API keys, or tokens. Use environment variables or a secrets manager.
- Do not store sensitive data in logs.
- Validate and sanitize all external input.
- Keep dependencies up-to-date and audit regularly (e.g. `npm audit`, `pip-audit`, `cargo audit`).

---

## AI Assistant Guidelines

These instructions apply specifically to AI assistants (Claude, Copilot, etc.) working in this codebase.

### Before Making Changes

1. **Read before editing.** Always read a file before modifying it.
2. **Understand context.** Explore the surrounding code and any relevant tests.
3. **Check existing conventions.** Match the style and patterns already present.

### What to Do

- Follow the commit message and branch conventions described above.
- Run linters and tests after changes and fix any failures before committing.
- Keep changes minimal and focused — do not refactor unrelated code.
- Add or update tests for every behavioural change.
- Update documentation if the public interface or behaviour changes.

### What Not to Do

- Do not introduce new dependencies without an explicit request.
- Do not add speculative features or "nice-to-have" improvements.
- Do not leave placeholder comments like `// TODO: implement this`.
- Do not commit debugging code, `console.log`, or `print` statements.
- Do not bypass lint or test steps with `--no-verify` or equivalent flags.
- Do not push directly to `main`.

### Handling Uncertainty

- If requirements are ambiguous, ask for clarification before implementing.
- If a change would have a wide blast radius, describe the plan and confirm before proceeding.
- If tests are failing for reasons unrelated to the current task, document the issue rather than suppressing it.

---

## Troubleshooting

> Add known gotchas, common errors, and their solutions as they are discovered:

| Symptom | Likely Cause | Resolution |
|---------|-------------|------------|
| (add entries here) | | |

---

## Useful References

> Add links to relevant documentation, design documents, and external resources:
> - [Project wiki / Confluence](#)
> - [API documentation](#)
> - [Architecture decision records (ADRs)](#)
> - Dependency documentation

---

*This file was generated for an empty repository. Update all placeholder sections as the project evolves.*
