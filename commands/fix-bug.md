# Bug Analysis & Fix [x]

## Overview

End-to-end workflow for analyzing a reported bug or error, understanding root cause, proposing a fix, and implementing it after human approval.

## Before you begin

Ask the user: **Would you like the bug-fix plan to be saved as an `.md` file?**
**Do NOT proceed without user input.**

- If **yes** — ask where to save it. Default location: `.cursor/plans/`. Use a descriptive filename based on the bug (e.g., `bugfix-<short-name>.md`). The user may specify a different directory.
- If **no** — proceed without saving; present the plan in chat only.

## Preconditions

Before starting, verify you have sufficient context:

- If the bug report lacks reproduction steps or expected vs. actual behavior, **STOP and ask the user** to provide them.
- If the error logs, stack traces, or screenshots are not provided and are needed to diagnose the issue, **STOP and ask the user** to supply them.
- If the bug involves runtime behavior, environment-specific configuration, or external services you cannot inspect, **STOP and ask the user** for additional context.

## Steps

### 1. Analyze the issue (safe — no code changes)

- Identify the main points of contention in the issue or error.
- Determine potential impacts (user-facing, data integrity, performance, security).
- Trace the root cause: inspect relevant code paths, error handling, and state transitions.
- If the issue originated from a workflow failure, explain why the workflow failed.

### 2. Propose a fix — STOP — Human review required

**Do NOT proceed to implementation without explicit user approval.**

- Propose a high-level solution to address the issue.
- Describe which files and modules will be modified and what the changes entail.
- Highlight any risks, side effects, or areas that need additional testing.

Present the proposal to the user and wait for approval before continuing.

### 3. Implement the fix (restricted — code changes)

- Implement the approved fix.
- Follow existing project conventions and patterns.
- After implementation, summarize what was changed, why, and what should be verified.
