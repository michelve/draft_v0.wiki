# Getting Started

Set up Draft v0 and start building in under 5 minutes.

## Prerequisites

| Tool        | Version | Install                                                |
| ----------- | ------- | ------------------------------------------------------ |
| **Node.js** | 20+     | [nodejs.org](https://nodejs.org)                       |
| **pnpm**    | 9+      | `npm install -g pnpm`                                  |
| **Git**     | 2.40+   | [git-scm.com](https://git-scm.com)                     |
| **VS Code** | Latest  | [code.visualstudio.com](https://code.visualstudio.com) |

## Installation

```bash
# Clone the repository
git clone https://github.com/michelve/draft_v0.git
cd draft_v0

# Install dependencies
pnpm install

# Create environment file
cp .env.example .env

# Push schema to SQLite and generate Prisma client
pnpm db:push
```

## Running the Project

```bash
pnpm dev
```

This starts two servers concurrently:

| Server      | URL                     | Purpose              |
| ----------- | ----------------------- | -------------------- |
| **Vite**    | `http://localhost:5173` | React frontend (SPA) |
| **Express** | `http://localhost:3001` | API backend          |

API requests from the frontend are automatically proxied — `/api/*` routes are forwarded from Vite to Express.

## Environment Variables

Edit `.env` after copying from the example:

```bash
DATABASE_URL="file:./dev.db"   # SQLite database path
PORT=3001                       # Express server port
NODE_ENV="development"

# Optional — Figma integration
FIGMA_API_KEY=""
FIGMA_FILE_ID=""
FIGMA_PROJECT_ID=""
```

See [Figma Integration](Figma-Integration) for how to set up the Figma-to-code pipeline.

## VS Code Setup

Open the project in VS Code. Accept the prompt to **install recommended extensions**. These provide:

- **Prisma** — Schema syntax highlighting and formatting
- **Biome** — Fast linting and formatting
- **ESLint + Prettier** — Additional code quality checks

The workspace is pre-configured with editor settings: 4-space indentation and format-on-save.

## Available Commands

### Development

| Command          | Purpose                                  |
| ---------------- | ---------------------------------------- |
| `pnpm dev`       | Start Vite + Express dev servers         |
| `pnpm build`     | TypeScript check + Vite production build |
| `pnpm typecheck` | Run `tsc --noEmit` on both configs       |

### Code Quality

| Command            | Purpose                   |
| ------------------ | ------------------------- |
| `pnpm lint`        | ESLint check              |
| `pnpm biome:check` | Biome lint + format check |
| `pnpm format`      | Prettier format           |

### Testing

| Command            | Purpose                        |
| ------------------ | ------------------------------ |
| `pnpm test`        | Vitest unit tests              |
| `pnpm test:e2e`    | Playwright end-to-end tests    |
| `pnpm test:e2e:ui` | Playwright with interactive UI |

### Design Tokens

| Command                | Purpose                                 |
| ---------------------- | --------------------------------------- |
| `pnpm tokens:build`    | Build DSAi tokens to CSS/SCSS/JS/TS     |
| `pnpm tokens:watch`    | Watch token files and rebuild on change |
| `pnpm tokens:validate` | Validate token collections              |
| `pnpm figma:sync`      | Sync tokens from Figma                  |

### Database

| Command            | Purpose                        |
| ------------------ | ------------------------------ |
| `pnpm db:push`     | Push schema changes to SQLite  |
| `pnpm db:generate` | Regenerate Prisma client       |
| `pnpm db:studio`   | Open Prisma Studio (visual DB) |

## Quality Gates

Before committing or pushing, all of these must pass:

```bash
pnpm typecheck      # Zero TypeScript errors
pnpm biome:check    # Zero Biome lint/format errors
pnpm lint           # Zero ESLint errors
pnpm build          # Clean production build
```

## Next Steps

- [Project Structure](Project-Structure) — Understand the architecture and directory layout
- [AI Overview](AI-Overview) — Learn how skills, agents, and prompts accelerate development
- [Figma Integration](Figma-Integration) — Set up the design-to-code pipeline
- [Tasks Workflow](Tasks-Workflow) — Manage features and issues with AI-powered task tracking
