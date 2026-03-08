# Tasks Workflow

Draft v0 uses a **file-based task management system** in `.tasks/`. Tasks are Markdown files that move through lifecycle directories and integrate with AI skills for creation and verification. No external tools needed — everything lives in Git.

## Why File-Based Tasks?

- **Version controlled** — Task history lives alongside your code in Git
- **AI-readable** — Skills create tasks from PRDs and verify completion automatically
- **No external dependency** — No Jira, Linear, or Trello account required
- **Convention-driven** — Structured templates ensure every task has acceptance criteria

## Directory Structure

```text
.tasks/
├── _template.md         # Template for new tasks
├── README.md            # System documentation
├── backlog/             # Tasks not yet started
├── in-progress/         # Tasks currently being worked on
├── done/                # Completed and verified tasks
└── cancelled/           # Abandoned tasks (with explanation)
```

## Task Lifecycle

```text
Created → backlog/
    ↓
Started → in-progress/     (move the file when work begins)
    ↓
Verified → done/           (must pass task-check first)

    or

Abandoned → cancelled/     (add a note explaining why)
```

Lifecycle transitions are file moves — rename the file from one directory to another.

## Creating Tasks

### Using the create-tasks Skill

Ask the AI to break down any feature, PRD, or requirement:

```text
"Create tasks for adding a blog system"
"Break this PRD down into tasks"
"Define work items for the user settings page"
```

The skill uses **Example Mapping** to discover requirements:

```text
Story → What is the user trying to do?
Rules → What constraints apply?
Examples → What are the Given-When-Then scenarios?
Questions → What is unclear or needs a decision?
```

Each task is saved to `.tasks/backlog/NNNN-short-title.md`.

### INVEST Validation

Every task must pass the INVEST checklist before it is considered ready:

| Letter | Meaning | Check |
| --- | --- | --- |
| **I** | Independent | Delivers value alone, no external dependency to start |
| **N** | Negotiable | Scope can be discussed and adjusted |
| **V** | Valuable | User or stakeholder sees clear benefit |
| **E** | Estimable | Can be sized with confidence |
| **S** | Small | Fits in one day of work or less |
| **T** | Testable | Has concrete, verifiable acceptance criteria |

If a task fails any of these, split it or rewrite the acceptance criteria.

## Task Template

Every task uses the same structure:

```markdown
---
status: proposed
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Task: Short Title

## Deliverable
One sentence: what the user sees when this task is done.

## Context and Motivation
Why this matters. PRD reference. Background.

## Key Decisions
Constraints and decisions the engineer must follow.

## Acceptance Criteria
- [ ] Given [context], when [action], then [outcome]
- [ ] Given [context], when [action], then [outcome]

## Out of Scope
What this task does NOT cover.

## Dependencies
What must exist before this can be started.

## Related Code
Files and patterns to reference.

## Verification
Commands that prove the task is done.
```

## File Naming

`NNNN-short-title.md` — zero-padded number, lowercase, hyphenated.

Check across **all** subdirectories for the highest existing number, then increment by 1:

```bash
# Examples
0001-add-user-registration.md
0002-create-blog-post-api.md
0003-implement-search-filter.md
```

## Working on a Task

1. **Pick** a task from `backlog/`
2. **Move the file** to `in-progress/`
3. **Implement** following the acceptance criteria
4. **Run verification** commands from the task file
5. **Request verification** with `task-check`

## Verifying Tasks

Before marking a task complete, it must pass the **task-check** skill:

```text
/check <task-id> .tasks/in-progress/NNNN-short-title.md
```

The skill:

1. Reads the task file and all acceptance criteria
2. Inspects the codebase to check each Given-When-Then criterion
3. Returns one of:
   - **PASS** — All criteria met, move file to `done/`
   - **FAIL** — Lists which criteria failed and why — fix and retry
   - **NEED\_INFO** — Cannot verify, asks a clarifying question

A task gets **up to 3 attempts**. If it fails all 3, reassess the task scope — the criteria may be too broad or the implementation needs a different approach.

## Completing a Task

Once `task-check` returns PASS:

1. Move the task file from `in-progress/` to `done/`
2. Update the task's YAML frontmatter: `status: done`, `updated: YYYY-MM-DD`
3. Commit the move alongside the implementation code

## Splitting Tasks

If a task is too large (fails INVEST), split it using the SPIDR method:

- **S**pike — Extract the research portion as a separate task
- **P**ath — Split by user journey steps
- **I**nterface — Split by UI and API separately
- **D**ata — Split by data concerns
- **R**ule — Split by business rules

→ [AI Overview](AI-Overview) · [Skills Reference](Skills-Reference) (create-tasks, task-check) · [Contributing](Contributing)
