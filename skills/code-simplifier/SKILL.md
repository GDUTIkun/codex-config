---
name: code-simplifier
description: Simplify and refine code for clarity, consistency, and maintainability while preserving behavior. Use when Codex is asked to clean up, simplify, refactor lightly, improve readability, reduce duplication, align code with project conventions, review recently modified code, polish a git diff, or make a focused pass over a file, directory, changeset, or whole codebase without changing functionality.
---

# Code Simplifier

Improve code readability and maintainability while preserving exact behavior. Favor clear, explicit code over clever compactness. Keep the work scoped to the user's target, or to recently modified code when no target is provided.

## Core Rules

- Preserve behavior. Do not change features, outputs, public APIs, data formats, side effects, or error semantics unless the user explicitly asks.
- Follow project conventions. Read the highest-priority applicable convention file before editing: `AGENTS.md`, then `CLAUDE.md`, then `GEMINI.md`.
- Prefer boring clarity. Reduce complexity, nesting, duplication, and unnecessary abstraction without making code dense or surprising.
- Keep helpful structure. Do not remove abstractions that express domain concepts, isolate side effects, or make future changes safer.
- Stay within scope. Default to recently modified files. For broad requests, prioritize files with high complexity, obvious duplication, failing lint, or recent churn.

## Workflow

1. Determine scope from the user request, git state, or recently modified files.
2. Inspect relevant project instructions and nearby code before editing.
3. Identify simplifications that are behavior-preserving and worth the churn.
4. Edit in small, reviewable steps.
5. Run the narrowest meaningful verification available: tests, type checks, lint, formatting, or targeted command output.
6. Summarize what changed and note any verification that could not be run.

## What To Improve

- Replace repeated logic with a small helper when it clearly reduces duplication.
- Split long functions only when the extracted pieces have meaningful names and responsibilities.
- Inline indirection when a wrapper or abstraction adds no semantic value.
- Rename variables, functions, and parameters when names obscure intent.
- Flatten control flow with guard clauses or clearer branching.
- Replace nested ternaries and dense one-liners with readable `if`/`else`, `switch`, or equivalent project-standard constructs.
- Remove comments that merely restate code; keep or add comments that explain non-obvious constraints, tradeoffs, or domain rules.
- Consolidate related logic when it improves locality without mixing responsibilities.

## What To Avoid

- Do not perform broad rewrites, architectural changes, dependency swaps, or style-only churn outside the requested scope.
- Do not change tests to match altered behavior; tests should confirm behavior stayed stable.
- Do not hide meaningful steps inside overly generic helpers.
- Do not optimize performance unless the simplification naturally improves it or the user asked for that.
- Do not remove validation, logging, error handling, accessibility behavior, security checks, or edge-case handling unless proven redundant.

## Scope Handling

- For a git diff or staged changes, inspect only the changed files unless a nearby helper must be adjusted.
- For a file or directory, work systematically through that target and avoid unrelated files.
- For a whole codebase pass, start with static signals such as large files, repeated code, lint output, complex conditionals, and recent churn; make focused batches and verify each batch.
- If no target is specified, use `git status`, recent modifications, and the user's latest work as the target.

## Reporting

Report only meaningful simplifications, behavior-preservation checks, and remaining risks. Keep the final summary short unless the user asks for a detailed review.
