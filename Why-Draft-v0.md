# Why Draft v0

Draft v0 is for teams where designers and engineers work in the same tools. If your team uses Figma and you want to close the gap between design and production code — without a slow review cycle — Draft v0 is built for you.

## The Problem It Solves

| Old Workflow | Draft v0 Workflow |
| --- | --- |
| Designer exports specs from Figma | Designer shares a Figma link |
| Developer interprets the specs by hand | AI reads design tokens and component properties from Figma directly |
| Code diverges from design over time | Code Connect keeps components linked to their Figma counterparts |
| Inconsistent implementation per developer | Project skills enforce the same patterns every time |
| Manual inspection in Figma Dev Mode | Dev Mode shows your actual React code for each component |

## You Do Not Need to Know the Code

The AI system handles enforcing conventions. You write the requirements, share a Figma link, and the result is production-ready code:

```text
Designer shares Figma frame URL
    ↓
AI fetches layout, tokens, component properties from Figma
    ↓
AI generates a React component using Tailwind CSS + shadcn/ui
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
- Tailwind CSS utility classes from your theme
- shadcn/ui components where applicable
- Project conventions (`cn()` for class merging, path aliases, loading patterns)

### figma-to-code prompt

One command that chains both skills automatically. Past a Figma URL and get production code.

## Design Tokens Stay in Sync

Your Figma color palette maps to CSS variables in `src/client/index.css`. When the theme changes in Figma, update the CSS variables and every component updates automatically.

| Figma Token | CSS Variable | Tailwind Class |
| --- | --- | --- |
| Background | `--background` | `bg-background` |
| Foreground / Text | `--foreground` | `text-foreground` |
| Primary | `--primary` | `bg-primary` |
| Muted | `--muted` | `bg-muted` |
| Border | `--border` | `border-border` |
| Radius | `--radius` | `rounded-md` |

See [Figma Tokens](Figma-Tokens) for the full mapping.

## Figma Dev Mode Shows Your Code

With Figma Code Connect set up, clicking a component in Figma Dev Mode shows the exact React code your team uses — not a generated approximation. See [Figma Code Connect](Figma-Code-Connect) for how to configure it.

## Component Library Built In

shadcn/ui provides a production-quality component library that Figma designs map to naturally:

| Figma Pattern | Component |
| --- | --- |
| Button | `Button` (variant: default, outline, secondary, destructive, ghost) |
| Input field | `Input` |
| Card / Surface | `Card` |
| Modal / Overlay | `Dialog` |
| Dropdown menu | `DropdownMenu` |
| Navigation tabs | `Tabs` |
| Data table | `Table` |
| Toast / Notification | `Sonner` |

Components are installed via CLI and live in `src/client/components/ui/`. They follow your theme automatically.

## What Designers Can Do Directly

You do not need a developer to:

- Request new shadcn/ui components — ask the AI: `"Add a date picker"`
- Implement a Figma frame — share the URL, ask: `"Implement this design"`
- Review generated code — ask the AI: `"Does this match the Figma design?"`
- Check accessibility — invoke the `web-design-guidelines` skill: `"Review my UI for accessibility"`
- Plan a new feature — use the `create-tasks` skill: `"Create tasks for a user onboarding flow"`

## Tips for Better Results

1. **Use Auto Layout** in Figma — it maps cleanly to Flexbox/Grid
2. **Name your layers** — Meaningful names produce readable component code
3. **Define components** — Figma components with variants map to React component props
4. **Use design tokens** — If your Figma file uses shared styles, they carry over to code
5. **Annotate interactions** — Add notes for hover states, focus, or animation so the AI includes them

## Getting Started for Designers

1. Read [Figma Integration](Figma-Integration) to set up your API key and MCP connection
2. Paste a Figma frame URL in Copilot chat and use the `figma-to-code` prompt
3. Review the result and iterate by describing changes in natural language

→ [Figma Integration Setup](Figma-Integration) · [Figma Tokens Reference](Figma-Tokens) · [Figma Code Connect](Figma-Code-Connect)
