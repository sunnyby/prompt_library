# Code Review & PR Analysis [x]

## Overview

Comprehensive code review workflow covering quality, correctness, security, and alignment with project architecture. Includes review of agent-generated code decisions.

## Steps

### 1. Code quality review

- What are the potential issues or limitations with this approach?
- What are the readability and maintainability concerns in this code?
- What potential complexities, edge cases, or scenarios might this code not handle correctly?

### 2. Functional review

- What functional tests to validate this code change are missing?
- How does this code align with the project architecture?
- What specific technical questions does this code raise that require human judgment or domain expertise?
- Identify duplicated business logic across modules. Provide file references.
- Identify locations where race conditions may occur. Explain why.
- If a failing test was deleted, analyze the reasoning behind that decision.

### 3. Security review

- What possible vulnerabilities or security issues could this code introduce?
- Identify potential N+1 query patterns in data access layers.
- Analyze whether each dependency listed in package.json is actively maintained.

### 4. Agent execution review

- What similar features or established design patterns did the agent identify and model code after?
- Are the agent's architectural decisions consistent with existing project conventions?

### 5. Classify issues

For every issue identified in steps 1–4, assign one of the following severity labels:

- **Critical** — breaks functionality, introduces a security vulnerability, or causes data loss. Must be fixed before merge.
- **Major** — significant logic flaw, architectural violation, or missing error handling that will likely cause bugs in production. Should be fixed before merge.
- **Minor** — suboptimal code, edge case not covered, or misleading naming that won't cause immediate failures but degrades quality over time.
- **Nitpick** — style, formatting, or preference-level observations. Optional to fix.

Present all issues grouped by severity in descending order: Critical → Major → Minor → Nitpick.

### 6. Save results

After completing the review, ask the user: **Would you like the code review results to be saved as an `.md` file?**

- If **yes** — ask where to save it. Default location: `.cursor/code-review-results/`. Use a descriptive filename based on the review target (e.g., `review-<short-name>-<date>.md`). The user may specify a different directory.
- If **no** — no file is created; results remain in chat only.
