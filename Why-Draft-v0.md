# Why Draft v0

Draft v0 is for teams where designers and engineers work in the same tools. If your team uses Figma and you want to close the gap between design and production code — without a slow review cycle — Draft v0 is built for you.

## The Problem It Solves

| Old Workflow                              | Draft v0 Workflow                                                   |
| ----------------------------------------- | ------------------------------------------------------------------- |
| Designer exports specs from Figma         | Designer shares a Figma link                                        |
| Developer interprets the specs by hand    | AI reads design tokens and component properties from Figma directly |
| Code diverges from design over time       | Code Connect keeps components linked to their Figma counterparts    |
| Inconsistent implementation per developer | Project skills enforce the same patterns every time                 |
| Manual inspection in Figma Dev Mode       | Dev Mode shows your actual React code for each component            |

## You Do Not Need to Know the Code

The AI system handles enforcing conventions. You write the requirements, share a Figma link, and the result is production-ready code:

```text
Designer shares Figma frame URL
    ↓
AI fetches layout, tokens, component properties from Figma
    ↓
AI generates a React component using Bootstrap 5.3 + DSAi design tokens
    ↓
Result: A component that matches the design, follows project conventions, and passes quality checks
```

No manual translation. No "close enough". The Figma layout becomes real code.

## Figma → Code Pipeline

Draft v0 includes two Figma skills and a prompt template that work together:

### figma skill

Connects to Figma via an MCP server and reads:

- Frame layouts and Auto Layout properties
- Design tokens: colors, spacing, typography, radii
- Component properties and variants
- Screenshots for visual reference

### figma-implement-design skill

Translates what it receives into:

- React 19 components with named exports
- Bootstrap 5.3 utility classes from your theme
- Custom components using `--dsai-*` CSS variables where applicable
- Project conventions (path aliases, loading patterns)

### figma-to-code prompt

One command that chains both skills automatically. Paste a Figma URL and get production code.

## Design Tokens Stay in Sync

Your Figma design tokens sync to structured JSON collections in `src/collections/`, which are built into CSS custom properties (`--dsai-*`) and Bootstrap theme variables. When tokens change in Figma, run `pnpm figma:sync` and `pnpm tokens:build` — every component updates automatically.

| Token Source                         | CSS Variable              | Bootstrap Integration                                    |
| ------------------------------------ | ------------------------- | -------------------------------------------------------- |
| `color/semantic.json` → primary      | `--dsai-color-primary`    | `$primary` → `btn-primary`, `bg-primary`, `text-primary` |
| `color/semantic.json` → danger       | `--dsai-color-danger`     | `$danger` → `btn-danger`, `bg-danger`                    |
| `typography/base.json` → font-family | `--dsai-font-family-base` | `$font-family-base`                                      |
| `border/radius.json` → md            | `--dsai-border-radius-md` | `$border-radius` → `rounded`                             |
| `spacing/` → scale                   | `--dsai-spacing-*`        | `$spacer` → `p-*`, `m-*`, `gap-*`                        |

See [Figma Tokens](Figma-Tokens) for the full mapping.

## Figma Dev Mode Shows Your Code

With Figma Code Connect set up, clicking a component in Figma Dev Mode shows the exact React code your team uses — not a generated approximation. See [Figma Code Connect](Figma-Code-Connect) for how to configure it.

## Component Library

Components are built with Bootstrap 5.3 classes and follow the DSAi design token system. Common UI patterns map to Bootstrap components:

| Figma Pattern        | Implementation                  | Bootstrap Classes                            |
| -------------------- | ------------------------------- | -------------------------------------------- |
| Button               | `Button` component (FSM-based)  | `btn`, `btn-primary`, `btn-sm`, etc.         |
| Input field          | Native `<input>` with Bootstrap | `form-control`, `form-label`                 |
| Card / Surface       | Bootstrap Card                  | `card`, `card-body`, `card-header`           |
| Modal / Overlay      | Bootstrap Modal                 | `modal`, `modal-dialog`, `modal-content`     |
| Dropdown menu        | Bootstrap Dropdown              | `dropdown`, `dropdown-menu`, `dropdown-item` |
| Navigation tabs      | Bootstrap Nav                   | `nav`, `nav-tabs`, `nav-link`                |
| Data table           | Bootstrap Table                 | `table`, `table-striped`, `table-hover`      |
| Toast / Notification | Bootstrap Toast                 | `toast`, `toast-header`, `toast-body`        |
| Accordion            | Bootstrap Accordion             | `accordion`, `accordion-item`                |

Components live in `src/client/components/ui/` and follow your DSAi theme automatically.

## What Designers Can Do Directly

You do not need a developer to:

- Request new UI components — ask the AI: `"Add a date picker"`
- Implement a Figma frame — share the URL, ask: `"Implement this design"`
- Review generated code — ask the AI: `"Does this match the Figma design?"`
- Check accessibility — invoke the `web-design-guidelines` skill: `"Review my UI for accessibility"`
- Plan a new feature — use the `create-tasks` skill: `"Create tasks for a user onboarding flow"`

## Tips for Better Results

1. **Use Auto Layout** in Figma — it maps cleanly to Flexbox/Grid
2. **Name your layers** — Meaningful names produce readable component code
3. **Define components** — Figma components with variants map to React component props
4. **Use design tokens** — If your Figma file uses shared styles, they sync to `src/collections/` and carry over to code
5. **Annotate interactions** — Add notes for hover states, focus, or animation so the AI includes them

## Getting Started for Designers

1. Read [Figma Integration](Figma-Integration) to set up your API key and MCP connection
2. Paste a Figma frame URL in Copilot chat and use the `figma-to-code` prompt
3. Review the result and iterate by describing changes in natural language

→ [Figma Integration Setup](Figma-Integration) · [Figma Tokens Reference](Figma-Tokens) · [Figma Code Connect](Figma-Code-Connect)
