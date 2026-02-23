# Test Generation

## Overview

Generate a comprehensive test suite for a specified function or module, with human review before writing test files.

## Before you begin

Ask the user: **Would you like the test plan to be saved as an `.md` file?**

- If **yes** — ask where to save it. Default location: `.cursor/plans/`. Use a descriptive filename based on the target (e.g., `tests-<short-name>.md`). The user may specify a different directory.
- If **no** — proceed without saving; present the plan in chat only.

## Preconditions

Before starting, verify you have sufficient context:

- If the target function or module is not specified, **STOP and ask the user** which code to test.
- If the expected behavior or business rules behind the code are unclear, **STOP and ask the user** for acceptance criteria or specification.
- If the project's testing framework, conventions, or test directory structure are unclear, **STOP and ask the user** for guidance.

## Steps

### 1. Analyze test targets (safe — no code changes)

- Inspect the target function/module and its dependencies.
- Identify test scenarios: normal execution, edge cases, invalid inputs, exception handling.
- Review existing tests (if any) to avoid duplication and ensure consistency.

### 2. Propose test plan — STOP — Human review required

**Do NOT generate test code without explicit user approval.**

Present the proposed test plan:

- List of test cases with brief descriptions.
- Coverage strategy (what is covered, what is intentionally excluded and why).
- Setup/teardown requirements.

Wait for the user's response before continuing.

### 3. Generate tests (restricted — code changes)

- Write the test suite following the approved plan.
- Cover: normal execution, edge cases, invalid input handling, exception handling.
- Include setup and teardown where appropriate.
- Follow existing project test conventions and patterns.
