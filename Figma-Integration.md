# Figma Integration

Draft v0 includes a complete Figma-to-code pipeline powered by MCP servers and specialized skills. Designers share a Figma URL — production React components come out the other end.

## How It Works

```text
Designer shares Figma frame URL
    ↓
figma skill fetches: layout, design tokens, component properties, screenshots
    ↓
figma-implement-design skill generates: React component + Bootstrap classes + DSAi tokens
    ↓
Result: Production-ready component matching the design, following project conventions
```

## Setup

### Step 1 — Get a Figma Personal Access Token

1. Open [Figma](https://www.figma.com) and go to **Settings** → **Account** → **Personal access tokens**
2. Create a token with **File content** read access
3. Copy the token — you will not see it again

### Step 2 — Configure Environment Variables

Add to your `.env` file:

```bash
FIGMA_API_KEY="your-personal-access-token"
FIGMA_FILE_ID=""        # Optional: default Figma file ID
FIGMA_PROJECT_ID=""     # Optional: default Figma project ID
```

### Step 3 — MCP Servers (Pre-configured)

Two Figma MCP servers are already configured in `.vscode/mcp.json`:

| Server          | Package               | Purpose                                   |
| --------------- | --------------------- | ----------------------------------------- |
| `figma`         | `figma-developer-mcp` | Fetch design data, screenshots, variables |
| `figma-console` | `figma-console-mcp`   | Access Figma console for debugging        |

Both servers use the `FIGMA_API_KEY` from your environment automatically. On first use, VS Code may prompt for the key if it is not in `.env`.

### Step 4 — Verify Connection

Ask Copilot: "Check if Figma MCP is connected"

The `figma` skill will verify the connection and list available tools.

## Design to Code — Workflows

### Fastest: figma-to-code Prompt

1. Right-click a frame in Figma → **Copy link to selection**
2. In Copilot chat: "Use the figma-to-code prompt with this URL: [paste URL]"
3. The prompt chains `figma` + `figma-implement-design` automatically

### Step-by-Step Control

If you want to inspect the design data before generating code:

```text
Step 1: "Get the design context for this Figma node: [URL]"
         → Returns layout, tokens, component tree, screenshot

Step 2: "Now implement this as a React component"
         → Generates the component using the fetched context

Step 3: "Adjust the padding to match the Figma specs more closely"
         → Iterates based on the visual reference
```

## What the figma Skill Fetches

- Node structure and hierarchy
- Auto Layout properties (direction, gap, padding, alignment)
- Design tokens: fill colors, stroke, border radius, typography
- Component properties and variant names
- Screenshots for visual reference during code generation
- Asset URLs for images and icons

## What figma-implement-design Generates

- React 19 functional component with named export
- Bootstrap 5.3 utility classes (mapped from Figma tokens via DSAi)
- `--dsai-*` CSS custom properties for design token values
- Custom components for patterns matching existing `src/client/components/ui/` implementations
- Path alias imports (`@/components/ui/button/Button`)
- Responsive variants if the design includes multiple breakpoints

## Component Mapping

Common Figma patterns map to Bootstrap-based implementations:

| Figma Pattern        | Implementation                          | Key Bootstrap Classes                 |
| -------------------- | --------------------------------------- | ------------------------------------- |
| Button               | Custom `Button` component (FSM-based)   | `btn`, `btn-primary`, `btn-outline-*` |
| Input field          | Native `<input>` with Bootstrap styling | `form-control`, `form-label`          |
| Card / surface       | Bootstrap Card                          | `card`, `card-body`, `card-header`    |
| Modal / overlay      | Bootstrap Modal                         | `modal`, `modal-dialog`               |
| Dropdown menu        | Bootstrap Dropdown                      | `dropdown`, `dropdown-menu`           |
| Select               | Native `<select>` with Bootstrap        | `form-select`                         |
| Data table           | Bootstrap Table                         | `table`, `table-striped`              |
| Tabs                 | Bootstrap Nav                           | `nav`, `nav-tabs`, `tab-content`      |
| Toast / notification | Bootstrap Toast                         | `toast`, `toast-header`               |
| Accordion            | Bootstrap Accordion                     | `accordion`, `accordion-item`         |

If a Figma pattern does not map to an existing component, a custom component is created in `src/client/components/`.

## Token Sync from Figma

Design tokens can be synced directly from Figma into the DSAi token collections:

```bash
# Pull latest tokens from Figma
pnpm figma:sync

# Rebuild all outputs (CSS, SCSS, JS, TS, JSON)
pnpm tokens:build
```

This updates `src/collections/` JSON files, which are then built into `src/generated/` outputs. See [Figma Tokens](Figma-Tokens) for the full token pipeline.

## Tips for Best Results

1. **Use Auto Layout** — Translates cleanly to Flexbox/Grid
2. **Name layers meaningfully** — Layer names become variable and prop names
3. **Define Figma components** — Components with variants map to React component props
4. **Use shared styles** — Color and text styles from your Figma library sync to `src/collections/` token files
5. **Keep frames self-contained** — One frame = one component works best
6. **Annotate interactions** — Add notes on hover, focus, or animation so AI includes them

## Related Pages

- [Figma Tokens](Figma-Tokens) — How design tokens map to CSS variables and Bootstrap classes
- [Figma Code Connect](Figma-Code-Connect) — Link React components to Figma in Dev Mode
- [DSAi Design System](DSAi-Design-System) — Full design system guide
- [Why Draft v0](Why-Draft-v0) — The full picture for designers
