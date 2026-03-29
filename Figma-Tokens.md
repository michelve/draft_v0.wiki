# Figma Tokens

Draft v0 maps Figma design tokens to CSS custom properties and Bootstrap theme variables through the DSAi token pipeline. Update a token in Figma (or in the JSON collections), run the build, and every component using that token updates automatically.

## How Tokens Flow

```text
Figma shared styles / design tokens
    ↓
pnpm figma:sync — exports to src/figma-exports/ or src/collections/
    ↓
pnpm tokens:build — DSAi pipeline (validate → transform → multi-theme → sass-theme → postprocess)
    ↓
Generated CSS custom properties (--dsai-*) in src/generated/css/
    ↓
Bootstrap theme (src/scss/dsai-theme-bs.scss) maps tokens to Bootstrap variables
    ↓
Components use Bootstrap utility classes + --dsai-* CSS variables
```

## Token Collections

All tokens are structured JSON files in `src/collections/`:

### Color Tokens

| Collection | File                    | Content                                                                                                                         |
| ---------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Primitive  | `color/primitive.json`  | Raw color palettes — 11 families (blue, indigo, purple, pink, red, orange, yellow, green, teal, cyan, gray) × 11 tones (50–950) |
| Semantic   | `color/semantic.json`   | Theme intent — `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `light`, `dark`                                  |
| Neutral    | `color/neutral.json`    | Gray scale for text, borders, backgrounds                                                                                       |
| Component  | `color/component.json`  | Component-specific colors                                                                                                       |
| Opacity    | `color/opacity.json`    | Opacity values                                                                                                                  |
| Background | `color/background.json` | Background colors                                                                                                               |

Each collection has a `-dark.json` counterpart (e.g., `semantic-dark.json`) for dark mode values.

Each token includes metadata:

```json
{
  "color-primary": {
    "value": "#0d6efd",
    "type": "color",
    "description": "Primary action color — buttons, links, active states",
    "bootstrapMapping": "$primary",
    "wcagContrast": "4.5:1 on white"
  }
}
```

### Typography Tokens

Defined in `src/collections/typography/`:

| Token          | Values                                                 | Example                       |
| -------------- | ------------------------------------------------------ | ----------------------------- |
| Font sizes     | sm (14px), base (16px), lead (20px), h1–h6 (40px–16px) | `--dsai-font-size-base`       |
| Font weights   | thin (100) through black (900) + italic variants       | `--dsai-font-weight-bold`     |
| Line heights   | xs (1) through xxlg (2.75), display sizes              | `--dsai-line-height-base`     |
| Letter spacing | tightest (-0.0625rem) through widest (0.0625rem)       | `--dsai-letter-spacing-tight` |
| Font families  | Inter (with full fallback stack), monospace            | `--dsai-font-family-base`     |

### Layout Tokens

Defined in `src/collections/layout/`:

| Token       | Values                                                                |
| ----------- | --------------------------------------------------------------------- |
| Breakpoints | xs (0), sm (576px), md (768px), lg (992px), xl (1200px), xxl (1400px) |
| Containers  | Container max-widths per breakpoint                                   |
| Grid        | Column count, gutter width                                            |

### Other Token Collections

| Collection    | Directory                            | Content                                  |
| ------------- | ------------------------------------ | ---------------------------------------- |
| Spacing       | `src/collections/spacing/`           | Spacing scale (4pt/8pt based)            |
| Shadow        | `src/collections/shadow/`            | Box shadow definitions (sm, md, lg)      |
| Border radius | `src/collections/border/radius.json` | Radius values (sm, md, lg, pill, circle) |
| Border width  | `src/collections/border/width.json`  | Border width values                      |

## Generated CSS Variables

After `pnpm tokens:build`, the generated `src/generated/css/tokens.css` contains all tokens as CSS custom properties:

```css
:root {
  /* Color */
  --dsai-color-primary: #0d6efd;
  --dsai-color-secondary: #6c757d;
  --dsai-color-success: #198754;
  --dsai-color-danger: #dc3545;
  --dsai-color-warning: #ffc107;
  --dsai-color-info: #0dcaf0;

  /* Typography */
  --dsai-font-family-base: Inter, system-ui, -apple-system, sans-serif;
  --dsai-font-size-base: 1rem;
  --dsai-font-weight-normal: 400;
  --dsai-line-height-base: 1.5;

  /* Spacing */
  --dsai-spacing-1: 0.25rem;
  --dsai-spacing-2: 0.5rem;
  --dsai-spacing-3: 0.75rem;
  --dsai-spacing-4: 1rem;

  /* Border */
  --dsai-border-radius-sm: 0.25rem;
  --dsai-border-radius-md: 0.375rem;
  --dsai-border-radius-lg: 0.5rem;
}
```

## Dark Mode Tokens

Dark mode values are in `src/generated/css/tokens-dark.css` and apply when the `data-dsai-theme="dark"` attribute is set:

```css
[data-dsai-theme="dark"] {
  --dsai-color-primary: #6ea8fe;
  --dsai-color-body-bg: #212529;
  --dsai-color-body-color: #dee2e6;
  /* ... all dark overrides */
}
```

Dark mode is also triggered automatically by `prefers-color-scheme: dark`.

## Bootstrap Variable Mapping

The DSAi theme (`src/scss/dsai-theme-bs.scss`) maps DSAi tokens to Bootstrap SCSS variables:

| DSAi Token                | Bootstrap Variable  | Bootstrap Class                             |
| ------------------------- | ------------------- | ------------------------------------------- |
| `--dsai-color-primary`    | `$primary`          | `btn-primary`, `bg-primary`, `text-primary` |
| `--dsai-color-secondary`  | `$secondary`        | `btn-secondary`, `bg-secondary`             |
| `--dsai-color-success`    | `$success`          | `btn-success`, `bg-success`, `text-success` |
| `--dsai-color-danger`     | `$danger`           | `btn-danger`, `bg-danger`, `text-danger`    |
| `--dsai-color-warning`    | `$warning`          | `btn-warning`, `bg-warning`                 |
| `--dsai-color-info`       | `$info`             | `btn-info`, `bg-info`                       |
| `--dsai-font-family-base` | `$font-family-base` | `font-family: ...` in body                  |
| `--dsai-font-size-base`   | `$font-size-base`   | Base font size                              |
| `--dsai-border-radius-md` | `$border-radius`    | `rounded`, `rounded-*`                      |
| `--dsai-spacing-*`        | `$spacer` multiples | `p-*`, `m-*`, `gap-*`                       |

## Figma ↔ Bootstrap Class Reference

Quick lookup for common Figma property → Bootstrap utility mapping:

| Figma Property     | Bootstrap Equivalent                    |
| ------------------ | --------------------------------------- |
| Fill (solid color) | `bg-*` / `text-*`                       |
| Stroke             | `border border-*`                       |
| Corner radius      | `rounded`, `rounded-*`                  |
| Padding            | `p-*` / `px-*` / `py-*`                 |
| Gap (Auto Layout)  | `gap-*`                                 |
| Width / Height     | `w-*` / `h-*`                           |
| Font size          | `fs-*`                                  |
| Font weight        | `fw-*`                                  |
| Opacity            | `opacity-*`                             |
| Shadow             | `shadow`, `shadow-sm`, `shadow-lg`      |
| Display            | `d-flex`, `d-grid`, `d-block`, `d-none` |
| Alignment          | `align-items-*`, `justify-content-*`    |

## Updating Tokens from Figma

When design tokens change in Figma:

### Option 1 — Automatic Sync

```bash
pnpm figma:sync     # Pulls latest tokens from Figma
pnpm tokens:build   # Rebuilds all outputs
```

### Option 2 — Manual Update

1. Identify the changed token in Figma (shared styles panel)
2. Update the corresponding JSON file in `src/collections/`
3. Run `pnpm tokens:build`
4. All components using that token update automatically — no component edits needed

### Option 3 — Bulk Update via AI

Use the `figma` skill to fetch all design variables from a Figma file and regenerate the token collections automatically.

## Custom CSS for Non-Token Styles

Project-level style overrides that go beyond design tokens belong in `src/client/custom.css`:

- `@font-face` declarations
- `@keyframes` animations
- Custom CSS classes that Bootstrap utilities cannot express
- Figma-exported CSS for complex gradients or effects

Do **not** put overrides in `index.css` — that file is reserved for the DSAi/Bootstrap import chain.

---

→ [DSAi Design System](DSAi-Design-System) — Full design system guide · [Figma Integration](Figma-Integration) — MCP setup and workflow · [Figma Code Connect](Figma-Code-Connect) — Link components to Dev Mode
