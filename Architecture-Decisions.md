# Architecture Decisions

Draft v0 records significant architectural decisions as **Architecture Decision Records (ADRs)** in `docs/decisions/`. Every major technical choice has a written rationale — so future engineers understand not just what was decided but why.

## Format

Each ADR follows the [MADR 4.0.0](https://adr.github.io/madr/) template with:

- **Status** — `proposed`, `accepted`, `deprecated`, or `superseded`
- **Context and Problem Statement** — What problem drove the decision?
- **Considered Options** — What alternatives were evaluated?
- **Decision Outcome** — What was chosen and why?
- **Consequences** — Good, bad, and neutral trade-offs

## Decision Index

| # | Decision | Status | Date |
| --- | --- | --- | --- |
| 0001 | [Use ADRs to record decisions](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0001-use-adrs.md) | accepted | 2026-03-07 |
| 0002 | [Layered backend architecture](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0002-layered-backend-architecture.md) | accepted | 2026-03-07 |
| 0003 | [Tailwind CSS v4 with CSS-first config](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0003-tailwind-v4-css-first.md) | accepted | 2026-03-07 |
| 0004 | [shadcn/ui components are immutable](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0004-shadcn-ui-immutable.md) | accepted | 2026-03-07 |
| 0005 | [TanStack Router + Query over Next.js](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0005-tanstack-over-nextjs.md) | accepted | 2026-03-07 |
| 0006 | [Biome ignores shadcn/ui directory](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0006-biome-ignores-shadcn.md) | accepted | 2026-03-07 |
| 0007 | [Build uses tsc --noEmit instead of tsc -b](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0007-build-tsc-noEmit.md) | accepted | 2026-03-07 |
| 0008 | [Changesets for release management](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0008-changesets.md) | accepted | 2026-03-08 |
| 0009 | [Knip for dead code detection](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0009-knip.md) | accepted | 2026-03-08 |
| 0010 | [Node --env-file instead of dotenv](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0010-node-env-file-flag.md) | accepted | 2026-03-08 |
| 0011 | [Single custom.css for style overrides](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0011-single-custom-css.md) | accepted | 2026-03-08 |
| 0012 | [Helmet for HTTP security headers](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0012-helmet.md) | accepted | 2026-03-08 |
| 0013 | [express-rate-limit for API rate limiting](https://github.com/michelve/draft_v0/blob/main/docs/decisions/0013-express-rate-limit.md) | accepted | 2026-03-08 |

## Key Decisions Summary

### Architecture & Framework Choices

**0002 — Layered backend architecture**
Route → Controller → Service → Repository → Prisma. Each layer has one responsibility and never skips a layer. Enables clear testing boundaries and prevents business logic from leaking into data access code.

**0005 — TanStack Router + Query over Next.js**
A pure SPÁ with TanStack Router was chosen over Next.js to avoid server-side rendering complexity. TanStack Router provides full type safety for routes, params, and search params. Vite handles the build.

### Styling & Components

**0003 — Tailwind CSS v4 with CSS-first config**
No `tailwind.config.js`. The theme is defined in `src/client/index.css` using `@theme inline` and oklch colors. CSS variables map directly to design tokens.

**0004 — shadcn/ui components are immutable**
Components installed to `src/client/components/ui/` must never be edited directly. This ensures `npx shadcn@latest` updates remain clean. Customization goes in wrapper components outside the `ui/` directory.

### Build & Quality

**0007 — Build uses tsc --noEmit instead of tsc -b**
Vite handles bundling. TypeScript compilation checking (`tsc --noEmit`) runs separately for type verification without creating build artifacts. `tsc -b` would duplicate Vite's work.

**0009 — Knip for dead code detection**
Knip removes unused exports, types, and dependencies that TypeScript and ESLint miss.

### Security

**0012 — Helmet for HTTP security headers**
Helmet is applied as middleware to set `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, and other security headers automatically. No manual header configuration required.

**0013 — express-rate-limit for API rate limiting**
Applied at the Express router level to protect all API endpoints from abuse and brute-force attacks with configurable windows and limits.

### Developer Experience

**0008 — Changesets for release management**
Changesets manages version bumps and changelog generation. The `changeset` prompt template creates formatted changeset entries. The `pr` prompt template chains with changesets.

**0010 — Node --env-file instead of dotenv**
Node.js 20+ has native `--env-file` flag support. No `dotenv` package needed, reducing dependencies and startup overhead.

## When to Write an ADR

Write an ADR when:

- Choosing a new framework, library, or significant dependency
- Designing a new architectural layer or pattern
- Changing an existing convention or workflow
- Making a trade-off that future engineers will question

Do NOT write an ADR for bug fixes, small refactors, adding pages following existing patterns, or installing shadcn/ui components.

See [Contributing](Contributing) for the ADR writing process.
