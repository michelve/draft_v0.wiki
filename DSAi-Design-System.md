# DSAi Design System

Draft v0 uses the **DSAi design system** — a token-driven approach built on **Bootstrap 5.3** and powered by `@dsai-io/tools`. Design tokens are defined as structured JSON collections, built into multiple output formats (CSS, SCSS, JS, TS, JSON), and integrated with Bootstrap via SCSS variable mapping.

## How It Works

```text
Design tokens (JSON in src/collections/)
    ↓
pnpm tokens:build — DSAi pipeline (validate → transform → multi-theme → sass-theme → postprocess)
    ↓
Generated outputs (src/generated/) — CSS variables, SCSS vars, JS/TS constants, JSON
    ↓
Bootstrap 5.3 theme (src/scss/dsai-theme-bs.scss) — maps DSAi tokens to Bootstrap variables
    ↓
Components use Bootstrap utility classes + --dsai-* CSS custom properties
```

## Token Collections

Design tokens live in `src/collections/` as structured JSON files:

| Collection     | Directory                     | What It Defines                                                                                                                            |
| -------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Color**      | `src/collections/color/`      | Primitive palettes (50–950 scales), semantic colors (primary, success, danger), neutral, component, opacity — with light and dark variants |
| **Typography** | `src/collections/typography/` | Font sizes, weights, line heights, letter spacing, font families                                                                           |
| **Spacing**    | `src/collections/spacing/`    | Spacing scale values                                                                                                                       |
| **Layout**     | `src/collections/layout/`     | Breakpoints (xs–xxl), containers, grid                                                                                                     |
| **Shadow**     | `src/collections/shadow/`     | Box shadow definitions                                                                                                                     |
| **Border**     | `src/collections/border/`     | Border radius and width values                                                                                                             |

### Color Token Structure

```text
src/collections/color/
├── primitive.json       # Raw color palettes (blue-50 through blue-950, etc.)
├── primitive-dark.json  # Dark mode overrides
├── semantic.json        # Theme intent colors (primary, secondary, success, etc.)
├── semantic-dark.json   # Dark mode semantic overrides
├── neutral.json         # Neutral/gray scale
├── neutral-dark.json
├── component.json       # Component-specific colors
├── component-dark.json
├── opacity.json         # Opacity values
├── opacity-dark.json
├── background.json      # Background colors
└── background-dark.json
```

Each token includes metadata: Bootstrap mapping, WCAG contrast ratios, and usage descriptions.

## Build Pipeline

The DSAi pipeline is configured in `dsai.config.mjs` and runs these steps in order:

1. **validate** — Check token JSON files for structure and naming
2. **transform** — Convert tokens to platform-specific formats via Style Dictionary
3. **multi-theme** — Generate separate light and dark theme outputs
4. **sync** — Synchronize token definitions
5. **sass-theme** — Compile `src/scss/dsai-theme-bs.scss` to CSS (expanded)
6. **sass-theme-minified** — Compile minified version
7. **postprocess** — Replace `data-bs-theme` with `data-dsai-theme` in generated CSS

### Commands

| Command                 | Purpose                                    |
| ----------------------- | ------------------------------------------ |
| `pnpm tokens:build`     | Run the full build pipeline                |
| `pnpm tokens:validate`  | Validate token JSON files only             |
| `pnpm tokens:transform` | Transform tokens without SCSS compilation  |
| `pnpm tokens:watch`     | Watch mode — rebuild on token file changes |
| `pnpm figma:sync`       | Sync tokens from Figma exports             |

## Generated Outputs

All outputs go to `src/generated/`:

```text
src/generated/
├── css/
│   ├── tokens.css              # Light theme CSS custom properties (--dsai-*)
│   ├── tokens-dark.css         # Dark theme CSS custom properties
│   ├── dsai-theme-bs.css       # Compiled Bootstrap theme
│   ├── dsai-theme-bs.min.css   # Minified Bootstrap theme
│   └── *.map                   # Source maps
├── scss/
│   └── _variables.scss         # SCSS variables (Bootstrap compatibility layer)
├── js/
│   └── tokens.js               # CommonJS module for programmatic access
├── ts/
│   └── tokens.d.ts             # TypeScript type definitions
└── json/
    └── tokens.json             # Raw token data
```

### CSS Variable Naming

All CSS custom properties use the `--dsai-` prefix:

```css
:root {
  --dsai-color-primary: #0d6efd;
  --dsai-color-secondary: #6c757d;
  --dsai-font-family-base: Inter, system-ui, -apple-system, sans-serif;
  --dsai-font-size-base: 1rem;
  --dsai-spacing-4: 1rem;
  --dsai-border-radius-md: 0.375rem;
}
```

## Bootstrap 5.3 Integration

The file `src/scss/dsai-theme-bs.scss` maps DSAi tokens to Bootstrap 5.3 variables, providing:

- Full color palette mapping (50–950 scales for blue, indigo, purple, pink, red, orange, yellow, green, teal, cyan)
- Semantic color variables (primary, secondary, success, danger, warning, info, light, dark)
- Typography, spacing, and border radius overrides
- Dark mode support via `[data-dsai-theme="dark"]`

### CSS Import Order

In `src/client/index.css`, imports follow this order:

```text
1. Bootstrap CSS (base framework)
2. DSAi theme (overrides Bootstrap variables — dsai-theme-bs.css)
3. DSAi tokens (CSS custom properties — tokens.css)
4. DSAi dark mode tokens (tokens-dark.css)
5. App-level overrides (index.css itself)
```

## Dark Mode

Dark mode uses the `data-dsai-theme` attribute instead of Bootstrap's `data-bs-theme`:

```html
<!-- Light mode (default) -->
<html>
  <!-- Dark mode -->
  <html data-dsai-theme="dark"></html>
</html>
```

Dark mode is also supported via the `prefers-color-scheme` media query for automatic system-level switching.

To toggle dark mode programmatically:

```ts
document.documentElement.setAttribute(
  "data-dsai-theme",
  isDark ? "dark" : "light",
);
```

Dark tokens are generated from the `-dark.json` files in each collection (e.g., `semantic-dark.json`, `neutral-dark.json`).

## Component Approach

Components in `src/client/components/ui/` are **custom implementations** using Bootstrap 5.3 classes — not vendor components from a third-party library.

### Example: Button Component

The Button component (`src/client/components/ui/button/Button.tsx`) demonstrates the approach:

- Uses **Bootstrap 5.3 classes** (`btn`, `btn-primary`, `btn-sm`, etc.)
- Implements a **Finite State Machine** for visual state management (idle → hovered → focused → pressed → disabled/loading/error)
- Full **WCAG 2.2 AA** compliance built-in
- No external CSS utility libraries (no Tailwind, no cva, no clsx)

```tsx
// Example usage
import { Button } from "@/components/ui/button/Button";

function MyPage() {
  return (
    <div className="container py-4">
      <Button variant="primary" size="lg">
        Get Started
      </Button>
      <Button variant="outline-secondary">Learn More</Button>
    </div>
  );
}
```

## Styling Conventions

- Use **Bootstrap utility classes** for layout, spacing, typography, and responsive design
- Use **`--dsai-*` CSS custom properties** for design token values in custom CSS
- Use **`src/client/custom.css`** for app-specific overrides (`@font-face`, `@keyframes`, complex selectors)
- Do **not** use inline `style={}` when a Bootstrap utility exists
- Dark mode via `[data-dsai-theme="dark"]` — not class-based

## Configuration

The DSAi pipeline is configured in `dsai.config.mjs`:

```js
import { defineConfig } from "@dsai-io/tools";

export default defineConfig({
  global: { framework: "react" },
  tokens: {
    source: "theme",
    collectionsDir: "./src",
    outputDir: "./src/generated",
    prefix: "--dsai-",
    formats: ["css", "scss", "js", "ts", "json"],
    scss: {
      framework: "bootstrap",
      themeEntry: "src/scss/dsai-theme-bs.scss",
    },
    themes: {
      default: "light",
      definitions: {
        light: { selector: ":root" },
        dark: { selector: '[data-dsai-theme="dark"]' },
      },
    },
  },
  aliases: {
    ui: "src/client/components/ui",
    hooks: "src/client/hooks",
    utils: "src/client/lib/utils",
    components: "src/client/components",
    lib: "src/client/lib",
  },
});
```

## Custom CSS Overrides

Project-level style overrides go in `src/client/custom.css`:

- `@font-face` declarations
- `@keyframes` animations
- Custom CSS classes that Bootstrap utilities cannot express
- Figma-exported CSS for complex gradients or effects

Do **not** put overrides in `index.css` — that file is reserved for the DSAi/Bootstrap import chain.

---

→ [Figma Tokens](Figma-Tokens) — Token sync from Figma · [Project Structure](Project-Structure) · [Getting Started](Getting-Started)
