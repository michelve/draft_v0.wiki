# shadcn/ui

Draft v0 uses [shadcn/ui](https://ui.shadcn.com/) — components are added as source code directly into your project via the CLI. They live in `src/client/components/ui/` and are yours to own.

## Project Configuration

| Field             | Value                                        |
| ----------------- | -------------------------------------------- |
| `style`           | `new-york`                                   |
| `rsc`             | `false` — Vite SPA, never add `"use client"` |
| `tailwindVersion` | `v4` — CSS-first via `@theme inline`          |
| `tailwindCssFile` | `src/client/index.css`                        |
| `base`            | `radix` — flat `radix-ui` package             |
| `iconLibrary`     | `lucide` — import from `lucide-react`         |
| `ui alias`        | `@/components/ui`                             |
| `packageManager`  | `pnpm`                                        |

---

## Installing Components

```bash
# Add a component
pnpm dlx shadcn@latest add button
pnpm dlx shadcn@latest add dialog card table

# Preview before installing
pnpm dlx shadcn@latest add button --dry-run
pnpm dlx shadcn@latest add button --diff
```

Import components using the `@/` alias:

```tsx
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
```

---

## The Golden Rule

**Never modify files in `src/client/components/ui/`.**

They are managed by shadcn and can be updated by the CLI. If you need project-specific behaviour or defaults, create a wrapper in `src/client/components/`:

```tsx
// src/client/components/app-button.tsx
import { Button, type ButtonProps } from "@/components/ui/button";

export function AppButton({ loading, disabled, children, ...props }: ButtonProps & { loading?: boolean }) {
    return (
        <Button {...props} disabled={loading || disabled}>
            {loading ? <Spinner /> : children}
        </Button>
    );
}
```

---

## shadcn MCP Server

The shadcn MCP server is **pre-configured** in this project. It gives your AI assistant live access to:

- Your project's config and installed components
- Component documentation and usage examples
- CLI commands tailored to your setup

### How to Use It in Copilot Chat

Just describe what you need — the `shadcn` skill handles the rest:

| What you say | What happens |
| --- | --- |
| `"add a data table with sorting"` | Skill checks installed components, finds the right one, generates install command + usage code |
| `"show me how to use Combobox"` | Fetches live docs + examples from the shadcn registry |
| `"add a login form"` | Searches registry, proposes components, installs, generates form with React Hook Form + Zod wired in |
| `"update my button component"` | Runs `--dry-run` + `--diff`, shows what changed upstream, merges safely |

### Checking What's Installed

```bash
pnpm dlx shadcn@latest info
```

Or ask Copilot: _"what shadcn components are installed?"_ — the MCP provides the answer directly from your project.

### Discovery Without Installing

```bash
# Search for components by keyword
pnpm dlx shadcn@latest search table

# Get documentation URLs
pnpm dlx shadcn@latest docs button dialog

# Browse a component's source without installing
pnpm dlx shadcn@latest view sidebar
```

---

## Styling Rules

- Use `cn()` from `@/lib/utils` for conditional class merging — never template literals
- Use semantic color tokens: `bg-primary`, `text-muted-foreground`, `border-destructive`
- Use `size-*` when width and height are equal: `size-10` not `w-10 h-10`
- Use `gap-*` for spacing — not `space-x-*` or `space-y-*`
- No manual `z-index` on Dialog, Sheet, Popover — they manage their own stacking
- No `"use client"` — this is a Vite SPA (`rsc: false`)

---

## Currently Installed

| Component | Import |
| --------- | ------ |
| `button`  | `@/components/ui/button` |

---

→ [Skills Reference](Skills-Reference) · [Project Structure](Project-Structure) · [Getting Started](Getting-Started)
