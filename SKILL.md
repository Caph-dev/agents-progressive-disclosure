---
name: agents-progressive-disclosure
description: Refactor bloated AGENTS.md/CLAUDE.md-style instruction files into a compact router plus focused on-demand docs. Use when users ask to apply progressive disclosure, split agent rules into docs, reduce instruction bloat, or turn one large rule file into an entrypoint.
---

# Agents Progressive Disclosure

Use this skill to assess a long agent instruction file and choose the smallest useful change: leave it unchanged, reorganize it in place, or split it into a high-signal entrypoint and focused docs. Preserve rules while avoiding unnecessary always-loaded context.

## Core Model

Treat the root instruction file as a router, not a rule warehouse.

- The entry file keeps always-on rules and short, frequently used facts or commands that prevent common mistakes.
- Lengthy task-specific guidance can move into `docs/` files when it has an independent trigger and is needed only for some tasks.
- The entry file includes a clear “read this doc when...” index.
- The agent should load only the docs relevant to the current task.

## Workflow

1. Identify the target instruction file.
   - Prefer the current directory's `AGENTS.md` unless the user names another file.
   - Also support `CLAUDE.md`, `GEMINI.md`, or project-specific equivalents.
   - If multiple candidates exist and the user did not specify one, report the candidates and choose the file most broadly used by the current agent setup; ask only when that choice is unclear or risky.

2. Inspect existing structure.
   - Read the target file fully.
   - List existing `docs/` files, if any.
   - Check for backups before editing.

3. Detect contradictions before classification.
   - Scan for conflicting style rules, package-manager choices, test commands, safety boundaries, precedence statements, or duplicated rules with different wording.
   - Resolve contradictions from explicit user instructions, nearest instruction-file priority, or clear local evidence when possible.
   - Ask the user only when a contradiction affects the refactor and cannot be resolved from available evidence.

4. Choose the smallest useful change.
   - Unless the user explicitly requires a split, assess whether splitting solves a concrete problem. If the file is already compact, its rules are usually needed together, or the benefit of splitting is unclear, keep it unchanged or reorganize it in place.
   - If no change is justified, explain why and stop without creating backups or new docs. For local reorganization, skip the docs-map step and limit edits and validation to what changed.

5. Classify rules by their actual content and use.
   - Keep always-on and safety-critical rules in the entrypoint. Short, frequently used facts and commands that prevent common mistakes can stay there too, such as the package manager and the normal test command.
   - Move lengthy explanations, procedures, or examples into docs when they have an independent trigger and are needed only for some tasks.
   - Consider frequency of use and the consequences of missing a rule. Do not move content solely because its topic is testing, Git, environment setup, or another category.

6. Design the docs map.
   - Prefer the project's existing agent-doc convention; otherwise default to `docs/` for cross-agent portability.
   - Existing conventions may include `.claude/`, `.claude/rules/`, `.cursor/rules/`, or another agent-doc directory.
   - Use existing document names when they already fit; otherwise derive focused names from the source rule clusters.
   - Preserve platform-specific file formats, required frontmatter, imports, path globs, and file extensions.
   - Create `docs/README.md` only when it helps navigate multiple docs.
   - Each route must name an observable action or object, when to read, and the target path. The agent must be able to recognize the trigger without first reading the target doc, and read it before the action governed by its rules.
   - Derive triggers from the source rules; do not add new project requirements.

7. Edit conservatively.
   - Create a same-directory backup with a non-overwriting name before replacing the target file.
   - For a split, rewrite the entrypoint as a compact router with:
     - scope statement;
     - core principles;
     - on-demand docs index;
     - always-on safety/tool rules;
     - precedence rules.
   - Preserve rule intent in both local reorganization and splitting.
   - Keep long-form guidance in one authoritative location. The entrypoint may retain a necessary short constraint or risk reminder and link to the detailed guidance; keep both consistent.

8. Validate preservation.
   - Create a short preservation checklist that maps each original rule category to its new location, one verification keyword or heading, and a pass/fail result.
   - Treat the checklist as temporary validation work; do not write it into the repo unless the user asks or the project already has a migration-note convention.
   - For each moved or rewritten rule, compare its force (must, must not, or should), applicability, required timing, and exceptions against the original. Limit this check to rules that changed.
   - Compare line counts before and after.
   - Search for checklist keywords from the original file across the new entrypoint and routed docs or rules files. Keyword matches only help detect omissions; they do not prove semantic preservation.
   - Verify the entrypoint tells future agents when to read each doc.
   - Check that no doc contradicts the entrypoint.

## Suggested Entrypoint Shape

Use this shape when splitting is useful. The trigger examples below illustrate wording only; adapt them to the source rules and actual document paths.

```md
# Agent Instructions

> Scope: This file is the entrypoint. It keeps only always-on rules; task details live in docs/.

## Core Principles

- [language/default behavior]
- [safety boundary]
- [primary tool or evidence policy]
- [this file is a router, not a warehouse]

## Read-On-Demand Index

| Task or object | Read first | Trigger and timing |
| --- | --- | --- |
| Behavior changes | `[validation-doc]` | Before changing behavior or running verification |
| Public interfaces, shared types, or persisted fields | `[compatibility-doc]` | Before modifying any of these objects |

## Always-On Rules

- [short critical rules]

## Priority

1. User's current explicit instruction.
2. Nearest project instruction file.
3. This file.
4. Routed docs details.
```

## Validation Commands

Use commands compatible with the current environment, replacing placeholders with the actual target file, routed docs/rules files, and preservation-checklist keywords. The examples below use POSIX-style shell commands; adapt them for Windows or other shells when needed.

```zsh
find <docs-dir> -maxdepth 1 -type f -print | sort
wc -l <target-file> <routed-docs...>
rg -n '<checklist-keyword>|<another-checklist-keyword>' <target-file> <routed-docs...>
sed -n '1,180p' <target-file>
```

Choose checklist keywords from the source file, not from this template.

## Guardrails

- Do not delete rules merely because they are verbose; move them to the right doc.
- Do not bury safety-critical rules only in a routed doc.
- Do not create many tiny docs with overlapping responsibilities.
- Do not add project-specific opinions that were not in the source file unless the user asks.
- Do not claim installation into Codex unless you actually copy or install the skill into the active skills directory and verify it.
