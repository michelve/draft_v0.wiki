# Prompts Reference

Draft v0 includes **12 prompt templates** — reusable workflows that chain skills and agents for common development tasks. Use them from VS Code Copilot chat by referencing the prompt name.

See [AI Overview](AI-Overview) for how prompts relate to skills and agents.

## Using Prompts

In GitHub Copilot chat, prompts can be invoked with:

```text
Use the [prompt-name] prompt
Use the figma-to-code prompt for this Figma URL: [URL]
Follow the commit prompt to commit these changes
```

Prompt files live in `.github/prompts/` and can be referenced directly in Copilot using `#file:.github/prompts/commit.prompt.md`.

## Development Prompts

### build-page

**Purpose:** Design and build a new page with React 19, TanStack Router, and Bootstrap components.

**What it does:**

- Invokes `react` and `dsai` skills
- Creates the route file in `src/client/routes/`
- Adds data fetching hooks if needed
- Follows all naming conventions and loading state patterns

**Usage:** "Use the build-page prompt to create a user dashboard page"

---

### figma-to-code

**Purpose:** Translate a Figma design into production-ready React components.

**What it does:**

1. Uses `figma` skill to fetch design context, tokens, and screenshots via MCP
2. Uses `figma-implement-design` skill to generate the React component
3. Maps Figma tokens to DSAi design tokens and Bootstrap utility classes
4. Applies project conventions (named exports, path aliases)

**Usage:** "Use the figma-to-code prompt with this URL: [Figma node URL]"

See [Figma Integration](Figma-Integration) for MCP setup.

---

### ralph-plan

**Purpose:** Interactive planning assistant for structured task planning.

**What it does:**

- Asks clarifying questions to understand the full scope
- Breaks down a feature or PRD into structured plan
- Identifies dependencies, risks, and open questions
- Produces a ready-to-implement plan before writing any code

**Usage:** "Use the ralph-plan prompt for [feature/PRD description]"

## Git & GitHub Prompts

### commit

**Purpose:** Create a conventional commit message with proper format.

**What it does:**

- Analyzes staged changes to determine the appropriate commit type
- Formats: `type(scope): description` (lowercase, ≤ 100 chars, no trailing dot)
- Types: `feat`, `fix`, `refactor`, `docs`, `chore`, `test`, `style`
- Splits logically separate changes into multiple commits if needed

**Usage:** "Use the commit prompt to commit these changes"

---

### pr

**Purpose:** Create a changeset and open a pull request.

**What it does:**

- Creates a changeset entry (via `changeset` prompt)
- Writes a PR description with context, changes, and testing notes
- Includes links to related issues

**Usage:** "Use the pr prompt to create a PR for this feature"

---

### gh-new-pr

**Purpose:** Open a new GitHub PR using the GH CLI.

**Usage:** "Use the gh-new-pr prompt" (requires `gh` CLI installed and authenticated)

---

### gh-debug-issue

**Purpose:** Debug a GitHub issue: analyze → reproduce → fix.

**What it does:**

- Reads the issue description and linked code
- Creates a reproduction path
- Proposes and implements a fix

**Usage:** "Use gh-debug-issue for issue #42"

---

### gh-fix-ci

**Purpose:** Diagnose and fix CI failures on a pull request.

**What it does:**

- Fetches CI failure logs
- Identifies the root cause
- Proposes a targeted fix

**Usage:** "Use gh-fix-ci for the failing CI on PR #17"

---

### gh-pr-comments

**Purpose:** Handle and respond to PR review comments.

**What it does:**

- Reads all open review comments
- Groups them by file and concern
- Addresses each comment with code changes or written responses

**Usage:** "Use gh-pr-comments to handle the review on PR #23"

---

### make-moves

**Purpose:** Work on a specific GitHub issue with full analysis.

**What it does:**

- Reads the issue
- Analyzes affected code
- Reproduces the problem
- Implements and verifies the fix

**Usage:** "Use make-moves for issue #55"

---

## Release Prompts

### changeset

**Purpose:** Create a version-bump changeset for releases.

**What it does:**

- Determines the appropriate semver bump (patch/minor/major)
- Creates a changeset entry in `.changeset/`
- Writes a clear changelog entry

**Usage:** "Use the changeset prompt for this feature"

## Meta Prompts

### create-skill

**Purpose:** Build, improve, evaluate, and optimize skills — full authoring workflow.

**What it does:**

- Interviews you about the domain to capture patterns and anti-patterns
- Drafts the `SKILL.md` file
- Runs evaluation to test skill quality
- Iterates based on results
- Optimizes the skill description for accurate trigger matching

**Usage:** "Use the create-skill prompt to create a skill for [topic]"

---

## Prompt File Location

```text
.github/prompts/
├── build-page.prompt.md
├── figma-to-code.prompt.md
├── commit.prompt.md
├── pr.prompt.md
├── gh-new-pr.prompt.md
├── gh-debug-issue.prompt.md
├── gh-fix-ci.prompt.md
├── gh-pr-comments.prompt.md
├── make-moves.prompt.md
├── changeset.prompt.md
├── ralph-plan.prompt.md
└── create-skill.prompt.md
```

→ [AI Overview](AI-Overview) · [Skills Reference](Skills-Reference) · [Agents Reference](Agents-Reference)
