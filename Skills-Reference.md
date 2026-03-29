# Skills Reference

Draft v0 ships with **17 skills** that give your AI assistant deep domain knowledge for every part of the stack. Skills are loaded automatically when you ask about a relevant topic — you do not have to invoke them by name.

See [AI Overview](AI-Overview) for how skills fit into the overall system.

## How Skills Work

When you make a request, the AI matches it to the appropriate skill(s) and loads their domain knowledge before generating code. Skills provide:

- **Patterns to follow** — exact conventions for this project
- **Anti-patterns to avoid** — explicit list of wrong approaches
- **Project-specific context** — path aliases, response formats, naming conventions

## Frontend Skills

| Skill                     | Triggers On                                         | What It Provides                                                                                     |
| ------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **react**                 | Components, hooks, Suspense, loading states         | React 19 patterns: no `forwardRef`, no `React.FC`, named exports, lazy + Suspense for code splitting |
| **react-best-practices**  | Performance optimization, bundle size, rendering    | Vercel engineering guidelines — avoid unnecessary re-renders, colocate data fetching, split bundles  |
| **web-design-guidelines** | "Review my UI", "check accessibility", design audit | Web Interface Guidelines compliance — accessibility, semantic HTML, WCAG standards                   |

### react

Anti-patterns the skill explicitly prevents:

- `React.forwardRef` — use `ref` as a regular prop
- `React.FC` — write plain function components
- Early-return loading spinners — use `LoadingOverlay` or `SuspenseLoader`
- `default export` from component files — named exports only
- `useState` + `useEffect` for server data — use `useQuery()`

## Backend Skills

| Skill            | Triggers On                                    | What It Provides                                                                |
| ---------------- | ---------------------------------------------- | ------------------------------------------------------------------------------- |
| **nodejs**       | Express routes, middleware, async patterns     | Async/await with try/catch, layered architecture, configuration management      |
| **prisma**       | Database queries, schema design, migrations    | Prisma Client API, P2002/P2025 error handling, repository pattern, transactions |
| **route-tester** | API testing, integration tests, authentication | HTTP route testing patterns with JWT cookie auth, test structure, assertions    |

### prisma

Key conventions enforced:

- Import Prisma types with `import type { User } from "@prisma/client"`
- Never use raw SQL — Prisma Client API only
- Handle `P2002` (unique constraint) → 409 Conflict
- Handle `P2025` (record not found) → 404 Not Found
- Use `prisma.$transaction([...])` for multi-step operations

## Workflow Skills

| Skill                     | Triggers On                                         | What It Provides                                                                                |
| ------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **create-tasks**          | "create tasks", "break this down", feature planning | Example Mapping methodology, INVEST validation, task template filling                           |
| **task-check**            | `/check <id> <path>`, verifying completion          | Reads acceptance criteria, checks each Given-When-Then, returns PASS/FAIL/NEED_INFO             |
| **writing-tests**         | "add tests", test naming, assertions, edge cases    | BugMagnet-based edge case checklists, naming conventions, assertion best practices              |
| **playwright-skill**      | "test this page", "automate browser", e2e testing   | Auto-detects dev servers, TypeScript `@playwright/test`, writes to `e2e/`, uses `pnpm test:e2e` |
| **automatic-code-review** | After code changes                                  | Semantic review using project-specific rules, flags deviations from conventions                 |

### playwright-skill — Project Conventions

When writing Playwright tests for this project:

- Language: TypeScript with `@playwright/test`
- File location: `e2e/*.spec.ts`
- Run command: `pnpm test:e2e` / `pnpm test:e2e:ui`
- Base URL: `http://localhost:5173`
- Dev server: started via `pnpm dev`

## Design Skills

| Skill                      | Triggers On                                 | What It Provides                                                                 |
| -------------------------- | ------------------------------------------- | -------------------------------------------------------------------------------- |
| **figma**                  | Figma URLs, "get design context", MCP setup | Fetches layout, tokens, component properties, screenshots via Figma MCP server   |
| **figma-implement-design** | "implement this design", Figma node to code | Translates Figma nodes to React components, maps tokens to Bootstrap classes     |
| **miro-mcp**               | Miro boards, diagrams, collaboration docs   | Creates diagrams, tables, documents on Miro boards; reads existing board content |

## Meta Skills

| Skill             | Triggers On                                             | What It Provides                                                                         |
| ----------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **skill-creator** | "create a skill", "improve this skill", skill authoring | Full authoring workflow: draft, test, evaluate, iterate, and optimize skill descriptions |

## Skill File Location

Skills are stored in two locations (mirrored for GitHub Copilot and Claude):

```text
.github/skills/<skill-name>/SKILL.md    # GitHub Copilot
.claude/skills/<skill-name>/SKILL.md    # Claude
```

To add a new skill, use the **skill-creator** skill: "Help me create a skill for [topic]".

→ [AI Overview](AI-Overview) · [Agents Reference](Agents-Reference) · [Prompts Reference](Prompts-Reference)
