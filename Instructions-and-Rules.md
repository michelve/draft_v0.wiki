# Instructions & Rules

Draft v0 uses two mechanisms to shape AI behavior on every response: **instructions** (loaded at session start) and **rules** (always-active convention enforcement).

See [AI Overview](AI-Overview) for how these fit into the overall system.

## Instructions

Instructions are Markdown files with `applyTo` frontmatter that tell the AI which files or contexts they apply to. They are loaded automatically by GitHub Copilot.

**Location:** `.github/instructions/`

### Global Instructions

These apply to all files (`applyTo: "**"`):

| File                           | Purpose                                                                    |
| ------------------------------ | -------------------------------------------------------------------------- |
| `copilot-instructions.md`      | Engineering philosophy, code standards, naming conventions, React 19 rules |
| `orchestrator.instructions.md` | Master routing framework — which skill/agent to use for which task         |
| `adr.instructions.md`          | When and how to write Architecture Decision Records                        |
| `codacy.instructions.md`       | Automated Codacy CLI analysis after every file edit                        |

### Scoped Instructions

| File                              | Applies To | Purpose                                                              |
| --------------------------------- | ---------- | -------------------------------------------------------------------- |
| `types-and-utils.instructions.md` | `src/**`   | TypeScript type conventions, utility function patterns, path aliases |

### What Instructions Contain

**`copilot-instructions.md`** defines the core engineering philosophy:

- **First Principles** — Question assumptions, understand WHY
- **Simple Over Clever** — Solve the actual problem, not the general case
- **#NoMessLeftBehind** — Never leave broken builds; every error must be resolved

And concrete code standards:

- TypeScript strict mode, no `any`
- 4-space indentation, double quotes, semicolons, trailing commas
- `camelCase` for variables/functions, `PascalCase` for types/components, `UPPER_SNAKE_CASE` for constants
- Max 300 lines per component, max 5 nesting levels

**`orchestrator.instructions.md`** is the master decision framework. It contains:

- Architecture map (backend layers, frontend patterns)
- Skill routing table (what task → which skill)
- Agent routing table (what task → which agent)
- Step-by-step workflows (add API resource, add page, full-stack feature)
- Anti-patterns (hard rules: things we never do)
- API response format templates

## Rules

Rules in `.claude/rules/` are always active and enforce project conventions at the code-generation level. Unlike instructions (which provide context), rules act as guardrails that prevent incorrect patterns from appearing in generated code.

**Location:** `.claude/rules/`

### Rule Files

| Rule                 | What It Enforces                                                                      |
| -------------------- | ------------------------------------------------------------------------------------- |
| `react.md`           | React 19 patterns, TanStack Router/Query, named exports, no `forwardRef`              |
| `express-api.md`     | API response format, HTTP status codes, error handling, never expose internals        |
| `prisma.md`          | Prisma Client API only (no raw SQL), P2002/P2025 error handling, singleton client     |
| `state-and-forms.md` | TanStack Query for server state, Zustand for client-only state, React Hook Form + Zod |
| `codacy.md`          | Run Codacy CLI analysis after every file edit, run Trivy after dependency changes     |

### The Codacy Rule

The `codacy.md` rule requires the AI to run Codacy CLI analysis after every file edit and after every dependency change:

- **After file edits**: Run `codacy_cli_analyze` with the edited file path
- **After `pnpm install`**: Run `codacy_cli_analyze` with `tool: "trivy"` for vulnerability scanning
- If issues are found: propose and apply fixes before continuing

If the Codacy CLI is not installed, the AI will ask: "Codacy CLI is not installed. Would you like me to install it now?"

## The Anti-Patterns List

The orchestrator instruction defines hard rules — things the AI must never do:

| Never                                                 | Instead                                              |
| ----------------------------------------------------- | ---------------------------------------------------- |
| `useState` + `useEffect` for server data              | `useQuery()` / `useMutation()` from TanStack Query   |
| Edit `routeTree.gen.ts`                               | Add/modify route files — tree auto-regenerates       |
| Use `tsc -b` in build scripts                         | Use `tsc --noEmit` — Vite handles bundling           |
| Expose Prisma/internal errors to API clients          | Log server-side, return generic error to client      |
| Use raw SQL queries                                   | Prisma Client API                                    |
| Use `React.FC`, `forwardRef`, `propTypes`             | Regular function components, `ref` as prop           |
| Use `default export`                                  | Named exports only                                   |
| Use inline `style={}` when a Bootstrap utility exists | Bootstrap utility classes                            |
| Create `.js` files in `src/`                          | TypeScript only (`.ts` / `.tsx`)                     |
| Use `any` type                                        | Proper types — `any` only with justification comment |
| Early-return loading spinners                         | `LoadingOverlay` / `SuspenseLoader` components       |

## Customizing Instructions and Rules

To add a new global instruction:

1. Create `.github/instructions/<name>.instructions.md`
2. Add `applyTo: "**"` frontmatter (or scope it with a glob)
3. Write the instruction content

To add a new rule:

1. Create `.claude/rules/<name>.md`
2. Write the convention rules in plain Markdown — be explicit about patterns AND anti-patterns

→ [AI Overview](AI-Overview) · [Skills Reference](Skills-Reference) · [Contributing](Contributing)
