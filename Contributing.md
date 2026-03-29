# Contributing

Guidelines for contributing to Draft v0 — commits, pull requests, quality gates, and architecture decisions.

## Quick Reference

```bash
# Before every commit, all must pass:
pnpm typecheck      # Zero TypeScript errors
pnpm biome:check    # Zero Biome lint/format errors
pnpm lint           # Zero ESLint errors
pnpm build          # Clean production build
```

## Commit Conventions

This project uses [Conventional Commits](https://www.conventionalcommits.org/).

### Format

```text
type(scope): short description

Optional body explaining the why, not the what.
```

### Rules

- **Type** must be one of: `feat`, `fix`, `refactor`, `docs`, `chore`, `test`, `style`
- **Subject** is lowercase, ≤ 100 characters, no trailing period
- **Scope** is optional but recommended for larger codebases (e.g. `feat(auth):`)

### Examples

```text
feat: add user profile page with avatar upload
fix: correct 404 handling in user repository
refactor: extract auth logic into dedicated service
docs: add getting started guide to wiki
chore: upgrade Prisma to 6.x
test: add e2e test for login flow
```

### Using the commit Prompt

The `commit` prompt analyzes your staged changes and generates a properly formatted commit message:

```text
"Use the commit prompt to commit these changes"
```

## Pull Requests

### PR Description

A good PR description includes:

- **What changed** — brief summary of the implementation
- **Why** — context or issue reference
- **How to test** — steps for the reviewer to verify the change
- **Screenshots** — for UI changes

### Using PR Prompts

```text
"Use the pr prompt to create a PR for this feature"     # creates changeset + PR
"Use the gh-new-pr prompt"                               # opens PR via GH CLI
"Use the gh-pr-comments prompt to handle PR #42 review" # addresses review comments
```

## Quality Gates

Every PR must pass all quality gates before merge:

| Gate       | Command            | Checks                                          |
| ---------- | ------------------ | ----------------------------------------------- |
| TypeScript | `pnpm typecheck`   | Zero type errors across client + server configs |
| Biome      | `pnpm biome:check` | Lint + format check                             |
| ESLint     | `pnpm lint`        | Additional rules Biome does not cover           |
| Build      | `pnpm build`       | Clean Vite production build                     |
| E2E        | `pnpm test:e2e`    | Playwright end-to-end tests (runs in CI)        |

### CI

The project runs E2E tests on every PR via GitHub Actions (`.github/workflows/e2e.yml`). The Dependabot workflow keeps dependencies up to date automatically.

## Architecture Decision Records

When your change involves a significant technical choice, you **must** write an ADR as part of the same PR.

### When to Write an ADR

Write one for:

- Choosing a new framework, library, or significant dependency
- Designing a new architectural layer or pattern
- Changing an existing convention or workflow
- Making a trade-off that future engineers will question

**Do not** write one for: bug fixes, small refactors, cosmetic changes, or adding pages following existing patterns.

### How to Write an ADR

1. Check `docs/decisions/` for the highest existing `NNNN` number
2. Copy `docs/decisions/_template.md` to `docs/decisions/NNNN-short-title.md`
3. Fill in the frontmatter (`status: accepted`, `date: YYYY-MM-DD`)
4. Write **Context and Problem Statement**, **Considered Options**, **Decision Outcome** ("Chosen option: X, because Y"), and **Consequences** (Good/Bad/Neutral)
5. Add the entry to the table in `docs/decisions/README.md`

Set status to `accepted` if already implemented, `proposed` if under discussion.

See [Architecture Decisions](Architecture-Decisions) for the full index and examples.

## Code Standards

All code must follow the project standards defined in the instructions and rules:

- TypeScript strict mode — no `any` without justification
- 4-space indentation, double quotes, semicolons, trailing commas
- Named exports only — no `default export`
- React 19 conventions — no `forwardRef`, no `React.FC`, no `propTypes`
- Max 300 lines per component, max 5 nesting levels
- `useQuery()` / `useMutation()` for server data — never `useState` + `useEffect`
- Prisma Client API — never raw SQL
- Use DSAi design tokens and Bootstrap utility classes for styling

See [Instructions & Rules](Instructions-and-Rules) for the complete list of enforced conventions and anti-patterns.

## Reporting Issues

For bugs, feature requests, or questions:

1. Check existing [GitHub Issues](https://github.com/michelve/draft_v0/issues) first
2. Use the `gh-debug-issue` or `make-moves` prompt to analyze and fix reported issues
3. Reference the issue number in your commit and PR

→ [Getting Started](Getting-Started) · [Architecture Decisions](Architecture-Decisions) · [Tasks Workflow](Tasks-Workflow)
