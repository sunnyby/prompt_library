# Check Problem [x]

## Overview

Verify whether a user-described concern is an actual problem in the codebase. If confirmed, propose fixes and apply only after approval.

## Steps

### 1. Verify the problem (safe — no code changes)

The user will provide a description of a suspected problem. Investigate the relevant code and determine whether it is an actual issue.

- Trace the described behavior through the codebase.
- Check whether the concern is valid given the current implementation, dependencies, and runtime context.

### 2. Report findings

**If it is NOT a problem:**

- Give a concise explanation of why the described concern is not an issue in the current code (e.g., already handled, not reachable, guarded by existing logic).
- **Stop here. Do not proceed further.**

**If it IS a problem:**

- Explain why it is a problem: what breaks, what is affected, and under which conditions.
- Propose 2–3 fix options. For each option describe:
  - What changes are needed
  - Which files/modules are affected
  - Trade-offs (complexity, risk, side effects)

### 3. STOP — Human review required

**Do NOT apply any fix without explicit user approval.**

Ask the user:

- Whether they want to apply a fix at all.
- If yes — which option to proceed with, or whether to adjust/combine options.

Wait for the user's response. If the user declines — stop here.

### 4. Apply the fix (restricted — code changes)

- Implement the approved fix.
- Follow existing project conventions and patterns.
- After implementation, summarize what was changed and why.
