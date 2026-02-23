# Feature Implementation

## Overview

End-to-end workflow for classifying, planning, and implementing a new feature — from initial analysis through approved implementation.

## Before you begin

Ask the user: **Would you like the implementation plan to be saved as an `.md` file?**

- If **yes** — ask where to save it. Default location: `.cursor/plans/`. Use a descriptive filename based on the feature name (e.g., `feature-<short-name>.md`). The user may specify a different directory.
- If **no** — proceed without saving; present the plan in chat only.
- **Stop here. Do not proceed further.**

## Preconditions

Before starting, verify you have sufficient context:

- If the feature request is vague or ambiguous, **STOP and ask the user** to clarify requirements, acceptance criteria, and expected behavior before proceeding.
- If you are unsure which modules, services, or files are affected, **STOP and ask the user** for pointers to the relevant area of the codebase.
- If the feature depends on external systems, APIs, or third-party services you have no context on, **STOP and ask the user** for documentation or examples.

## Steps

### 1. Analyze and classify (safe — no code changes)

- Analyze the codebase to understand the relevant architecture, existing patterns, and modules that will be affected.
- Classify the feature as **core** or **supporting** based on business criticality and dependency centrality.
- Classify proposed solutions based on feasibility and impact.
- Propose 2–3 alternative implementation approaches. For each approach describe:
  - What changes are needed
  - Which files/modules are affected
  - What trade-offs it introduces
- Present a comparison table with columns: **Approach | Complexity | Risk | Impact | Estimated Scope**.

### 2. STOP — Human review required

**Do NOT proceed to implementation without explicit user approval.**

Present the analysis and proposed approaches to the user. Ask:

- Which approach to proceed with, or whether to adjust/combine approaches.
- Clarify any open questions about requirements, edge cases, or constraints.

Wait for the user's response before continuing.

### 3. Implement the chosen solution (restricted — code changes)

- Implement the feature following the approved approach.
- Follow existing project conventions and patterns identified in step 1.
- After implementation, summarize what was changed and why.
