# Figma Tokens

Draft v0 maps Figma design tokens to Tailwind CSS theme variables using a CSS-first approach. Update the CSS variables in `src/client/index.css` and every component using those tokens updates automatically.

## How Tokens Flow

```text
Figma shared styles / design tokens
    ↓
CSS variables in src/client/index.css (@theme inline)
    ↓
Tailwind utility classes (bg-background, text-foreground, etc.)
    ↓
shadcn/ui components (use the same CSS variables)
```

## Token Reference

All theme tokens are defined inside the `@theme inline` block in `src/client/index.css`. The naming convention follows the shadcn/ui system.

### Color Tokens

| Token Name | CSS Variable | Tailwind Class | Usage |
| --- | --- | --- | --- |
| Background | `--background` | `bg-background` | Page/app background |
| Foreground | `--foreground` | `text-foreground` | Primary text color |
| Card | `--card` | `bg-card` | Card surface color |
| Card foreground | `--card-foreground` | `text-card-foreground` | Text on cards |
| Popover | `--popover` | `bg-popover` | Popover/dropdown background |
| Popover foreground | `--popover-foreground` | `text-popover-foreground` | Text in popovers |
| Primary | `--primary` | `bg-primary` | Primary action color (buttons) |
| Primary foreground | `--primary-foreground` | `text-primary-foreground` | Text on primary elements |
| Secondary | `--secondary` | `bg-secondary` | Secondary action/surface color |
| Secondary foreground | `--secondary-foreground` | `text-secondary-foreground` | Text on secondary elements |
| Muted | `--muted` | `bg-muted` | Subtle backgrounds |
| Muted foreground | `--muted-foreground` | `text-muted-foreground` | Placeholder/secondary text |
| Accent | `--accent` | `bg-accent` | Hover states, highlights |
| Accent foreground | `--accent-foreground` | `text-accent-foreground` | Text on accented elements |
| Destructive | `--destructive` | `bg-destructive` | Error/delete actions |
| Border | `--border` | `border-border` | Component borders |
| Input | `--input` | `border-input` | Input field borders |
| Ring | `--ring` | `ring-ring` | Focus ring color |

### Radius Tokens

| Token | CSS Variable | Tailwind Class |
| --- | --- | --- |
| Base radius | `--radius` | `rounded-md` |
| Large | calculated from `--radius` | `rounded-lg` |
| Small | calculated from `--radius` | `rounded-sm` |

### Chart Tokens

| Token | CSS Variable | Usage |
| --- | --- | --- |
| Chart 1–5 | `--chart-1` through `--chart-5` | Data visualization colors |

## Dark Mode

Tokens automatically switch values when the `dark` class is applied to the document root. Each token has a light and dark value defined in the `@theme inline` block:

```css
@theme inline {
  --color-background: oklch(100% 0 0);         /* light: white */
  --color-foreground: oklch(9% 0 0);            /* light: near black */
}

.dark {
  --background: oklch(9% 0 0);                  /* dark: near black */
  --foreground: oklch(98% 0 0);                 /* dark: near white */
}
```

To toggle dark mode, add or remove the `dark` class on `<html>` or `<body>`. Use Zustand to manage the dark mode state:

```tsx
document.documentElement.classList.toggle("dark", isDark);
```

## Custom CSS for Non-Token Styles

Project-level style overrides and custom rules (not covered by Tailwind tokens) go in `src/client/custom.css`. This includes:

- `@font-face` declarations
- `@keyframes` animations
- Custom CSS classes that cannot be expressed with Tailwind utilities
- Figma-exported CSS for complex gradients or effects

**Do not** put these overrides in `index.css` — that file is reserved for Tailwind configuration and theme tokens.

## Updating Tokens from Figma

When design tokens change in Figma:

1. Identify the changed color/radius/token in Figma (shared styles panel)
2. Convert the Figma color to [oklch](https://oklch.com) (paste hex → convert)
3. Update the corresponding `--variable` in the `@theme inline` block in `src/client/index.css`
4. All components using that token update automatically — no component edits needed

For bulk token updates from a Figma file, use the `figma` skill to fetch all design variables at once and generate the CSS variable block automatically.

## Figma ↔ Tailwind Class Reference

Quick lookup for the most common Figma property → Tailwind mapping:

| Figma Property | Tailwind Equivalent |
| --- | --- |
| Fill (solid color) | `bg-[token]` / `text-[token]` |
| Stroke | `border border-[token]` |
| Corner radius | `rounded-[size]` |
| Padding | `p-[n]` / `px-[n]` / `py-[n]` |
| Gap (Auto Layout) | `gap-[n]` |
| Width / Height | `w-[n]` / `h-[n]` |
| Font size | `text-[size]` |
| Font weight | `font-[weight]` |
| Opacity | `opacity-[n]` |
| Shadow | `shadow-[size]` |
| Blur | `blur-[size]` |

→ [Figma Integration](Figma-Integration) — MCP setup and workflow · [Figma Code Connect](Figma-Code-Connect) — link components to Dev Mode
