# AI Overview

Draft v0 ships with a three-part AI system: **skills**, **agents**, and **prompt templates**. Together they give your AI assistant deep knowledge of the project's conventions, the ability to perform complex multi-step tasks autonomously, and reusable one-click workflows.

## The Mental Model

```text
Skills        → domain knowledge libraries (what patterns to follow)
Agents        → autonomous specialized workers (perform multi-step tasks)
Prompts       → reusable workflows (chain skills + agents for common tasks)
Rules         → always-active convention enforcement (fire on every response)
Instructions  → global context loaded at session start
```

Think of it this way: **skills** teach the AI, **agents** do the work, **prompts** are shortcuts, and **rules** are the guardrails.

## Skills

A skill is a Markdown file that contains domain-specific knowledge — the exact patterns, anti-patterns, and conventions for a technology or workflow.

When you ask about a topic that matches a skill's trigger, the AI loads the skill and uses it to generate code that follows your project's specifics — not just generic best practices.

**Example:** When you ask "Add a new route for blog posts", the `nodejs`, `prisma`, and `react` skills are loaded automatically. The result follows:

- The layered architecture (route → controller → service → repository)
- Prisma error handling patterns (P2002/P2025)
- TanStack Query for data fetching (not `useState` + `useEffect`)
- Named exports only (no `default export`)
- React 19 conventions (no `forwardRef`, no `React.FC`)

Without skills, you get working code. With skills, you get code that fits your project.

**17 skills across 5 categories:** → [Skills Reference](Skills-Reference)

## Agents

Agents are specialized workers that perform multi-step tasks autonomously. Unlike skills (which provide context), agents take action: they read files, make edits, run commands, and verify results.

**When to use an agent:** If a task requires more than 2-3 steps or involves investigation (checking multiple files, analyzing errors, comparing options), reach for an agent.

**Example:** TypeScript build error:

```text
You: Fix the TypeScript errors
    ↓
auto-error-resolver agent:
  1. Runs tsc --noEmit to gather all errors
  2. Categorizes: root cause errors vs cascading errors
  3. Fixes root causes first (cascading errors often disappear)
  4. Re-runs tsc --noEmit to verify zero errors
  5. Reports what was fixed and why
```

**8 agents available:** → [Agents Reference](Agents-Reference)

## Prompt Templates

Prompts are reusable workflows saved as `.prompt.md` files in `.github/prompts/`. They chain skills and agents for common tasks, so you do not have to remember the right way to invoke them each time.

**Example:** `figma-to-code` prompt:

```text
You: Use the figma-to-code prompt with this URL: [Figma link]
    ↓
figma skill fetches: layout, tokens, component properties, screenshot
    ↓
figma-implement-design skill generates: React component + Bootstrap classes + DSAi tokens
    ↓
Result: Production-ready component that matches the Figma design
```

**12 prompt templates available:** → [Prompts Reference](Prompts-Reference)

## Rules

Rules in `.claude/rules/` are always active — they fire on every response without you needing to invoke them. They enforce project conventions at the code-generation level.

| Rule              | What It Enforces                                                    |
| ----------------- | ------------------------------------------------------------------- |
| `react`           | React 19 patterns, TanStack conventions, named exports              |
| `express-api`     | API response format, status codes, error handling                   |
| `prisma`          | Prisma Client usage, P2002/P2025 handling, no raw SQL               |
| `dsai`            | DSAi design system tokens, Bootstrap integration, theme conventions |
| `state-and-forms` | TanStack Query for server state, Zustand for client state           |
| `codacy`          | Trigger code quality analysis after every file edit                 |

→ [Instructions & Rules](Instructions-and-Rules) for full detail.

## Instructions

Global instructions (in `.github/instructions/`) are loaded at the start of every session. They define the overall architecture map, routing rules for which skill/agent to use, and the engineering philosophy (first principles, simple over clever, no mess left behind).

The most important instruction file is `orchestrator.instructions.md`. It acts as the master decision framework — routing every type of task to the right skill, agent, or workflow.

## How It All Fits Together

```text
User request
    ↓
Instructions (always loaded) — sets context, architecture map
    ↓
Rules (always active) — enforce conventions on output
    ↓
Orchestrator routes to skill/agent/prompt
    ↓
Skill provides domain knowledge for code generation
    OR
Agent performs autonomous multi-step task
    OR
Prompt chains skill + agent in a reusable workflow
    ↓
Code that follows YOUR project's patterns
```

## File Locations

| Type         | Location (GitHub Copilot)                | Location (Claude)                |
| ------------ | ---------------------------------------- | -------------------------------- |
| Skills       | `.github/skills/<name>/SKILL.md`         | `.claude/skills/<name>/SKILL.md` |
| Agents       | `.github/agents/<name>.agent.md`         | —                                |
| Prompts      | `.github/prompts/<name>.prompt.md`       | —                                |
| Instructions | `.github/instructions/*.instructions.md` | —                                |
| Rules        | —                                        | `.claude/rules/*.md`             |

Skills are mirrored in both locations to support both GitHub Copilot and Claude-based tools.

→ [Skills Reference](Skills-Reference) · [Agents Reference](Agents-Reference) · [Prompts Reference](Prompts-Reference) · [Instructions & Rules](Instructions-and-Rules)
