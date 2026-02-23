# Refactoring & Tech Debt

## Overview

End-to-end workflow for assessing technical debt, proposing refactoring improvements, and applying approved changes — covering code clarity, consistency, testability, and module decoupling.

## Before you begin

Ask the user: **Would you like the refactoring plan to be saved as an `.md` file?**

- If **yes** — ask where to save it. Default location: `.cursor/plans/`. Use a descriptive filename based on the scope (e.g., `refactor-<short-name>.md`). The user may specify a different directory.
- If **no** — proceed without saving; present the plan in chat only.

## Preconditions

Before starting, verify you have sufficient context:

- If the scope of refactoring is unclear (whole module vs. specific function), **STOP and ask the user** to define the target scope.
- If you need to understand why certain patterns or technologies were chosen before proposing replacements, **STOP and ask the user** for historical context or decision rationale.
- If the refactoring involves migration between technologies (e.g., framework A → B), **STOP and ask the user** for migration constraints, timelines, and compatibility requirements.

## Steps

### 1. Assess and analyze (safe — no code changes)

- Assess current technical debt and identify improvement opportunities.
- Evaluate code clarity: suggest alternative structures or naming to enhance readability.
- Identify opportunities to decompose code into smaller, testable units.
- Identify inconsistencies in logging, formatting, or conventions across the codebase.
- If applicable, propose how to reduce coupling between modules.
- Propose changes to improve testability. If tests were deleted, propose alternatives that fix them rather than removing them.

### 2. Propose changes — STOP — Human review required

**Do NOT proceed to code changes without explicit user approval.**

Present a structured proposal covering:

- What will be changed and why.
- Impact on existing functionality.
- Risk assessment for each proposed change.
- Recommended order of changes (prioritized by impact and risk).

Wait for the user's response before continuing.

### 3. Apply approved changes (restricted — code changes)

- Extract reusable logic into helper functions with proper error handling.
- Replace deprecated API calls with current versions.
- Standardize logging and formatting to match established project patterns.
- Follow existing project conventions throughout all changes.
- After implementation, summarize what was changed and why.
