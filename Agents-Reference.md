# Agents Reference

Draft v0 includes **8 specialized agents** for autonomous multi-step tasks. Agents investigate, plan, and execute — they are not just code generators.

See [AI Overview](AI-Overview) for how agents compare to skills and prompts.

## When to Use an Agent

Use an agent when a task requires:

- **Multiple files** — checking, comparing, or modifying across the codebase
- **Investigation** — finding root causes, tracing dependencies, analyzing errors
- **Autonomous decision-making** — the agent should decide what to fix, not just execute instructions
- **Verification** — the task needs checks before and after completion

For single-step code generation, a skill is sufficient.

## Available Agents

### auto-error-resolver

**Use when:** TypeScript compilation errors, build failures, `tsc --noEmit` errors.

**What it does:**

1. Runs `tsc --noEmit` to gather all errors
2. Categorizes: root cause errors vs cascading errors (caused by the root)
3. Fixes root causes first — cascading errors often disappear automatically
4. Re-runs `tsc --noEmit` to verify zero errors
5. Reports what was fixed and why

**How to invoke:** "Fix the TypeScript errors" / "The build is broken" / "auto-error-resolver: fix compilation errors"

---

### code-architecture-reviewer

**Use when:** After significant code changes, before a PR, when you want a quality check.

**What it does:**

- Reviews code for architectural consistency with the layered pattern
- Checks TypeScript strict mode compliance
- Validates React 19 patterns (named exports, no `forwardRef`, no `React.FC`)
- Checks TanStack Query usage (not `useState` + `useEffect`)
- Flags deviations from project conventions

**How to invoke:** "Review the code I just wrote" / "Run a code architecture review on these files"

---

### code-refactor-master

**Use when:** A file is too large (>300 LOC), code is poorly organized, or imports are broken.

**What it does:**

- Tracks all file dependencies before moving or splitting files
- Enforces max 300 lines per component and max 5 nesting levels
- Replaces improper loading patterns with `LoadingOverlay`/`SuspenseLoader`
- Guarantees zero broken imports after refactoring

**How to invoke:** "Refactor this component, it's too large" / "Split this file" / "Clean up the code structure"

---

### documentation-architect

**Use when:** Creating documentation, updating README files, writing API docs, or generating guides.

**What it does:**

- Gathers context from memory files, `docs/`, and source files systematically
- Produces developer guides, API documentation, and data flow diagrams
- Follows documentation hierarchy and cross-referencing best practices

**How to invoke:** "Create documentation for this feature" / "Update the README" / "Write a guide for the authentication system"

---

### plan-reviewer

**Use when:** Before starting implementation of a complex feature, to catch issues early.

**What it does:**

- Deep analysis of the proposed system architecture
- Database impact assessment (schema changes, migrations, data integrity)
- Gap analysis: error handling, rollback strategies, monitoring
- Risk assessment with mitigation strategies
- Catches problems before they become implementation roadblocks

**How to invoke:** "Review this plan before I implement it" / "Check for issues with my approach to [feature]"

---

### principal-engineer

**Use when:** Complex technical decisions, architectural trade-offs, performance analysis.

**What it does:**

- First-principles analysis (John Carmack-style thinking)
- Questions assumptions and challenges conventional approaches
- Demands benchmarks and data — no intuition-based claims
- Analyzes time/space complexity and performance implications
- "Simple over clever" — eliminates unnecessary complexity

**How to invoke:** "What's the best architectural approach for [problem]?" / "Analyze the trade-offs of [option A] vs [option B]"

---

### refactor-planner

**Use when:** Before a large refactoring effort, to assess risk and create a migration plan.

**What it does:**

- Identifies code smells and technical debt
- Documents all dependencies and breaking changes
- Creates step-by-step migration plans with effort estimates
- Risk assessment for each refactoring step

**How to invoke:** "Plan a refactoring of the auth system" / "Analyze technical debt in the dashboard module"

---

### web-research-specialist

**Use when:** Debugging unusual errors, comparing approaches, finding best practices, looking up documentation.

**What it does:**

- Generates multiple search query variations to maximize coverage
- Searches GitHub issues, Reddit, Stack Overflow, blogs, and official docs
- Compiles findings with source links and reliability assessments
- Provides a synthesized recommendation, not just a list of links

**How to invoke:** "Research solutions for [error]" / "Find best practices for [topic]" / "Look up how others have solved [problem]"

---

## Agent File Location

Agent definitions live in `.github/agents/`:

```text
.github/agents/
├── auto-error-resolver.agent.md
├── code-architecture-reviewer.agent.md
├── code-refactor-master.agent.md
├── documentation-architect.agent.md
├── plan-reviewer.agent.md
├── principal-engineer.agent.md
├── refactor-planner.agent.md
└── web-research-specialist.agent.md
```

→ [AI Overview](AI-Overview) · [Skills Reference](Skills-Reference) · [Prompts Reference](Prompts-Reference)
