
# 1 Locate / Discover
*(Navigation. Facts. Inventory.)*

## Template
```
<LocateVerb> + <Entity> + [within <Scope>] + [with filter <Constraint>] + [return <OutputSpec>]
```

## Allowed Verbs
find | locate | list | show | identify | retrieve | extract | report

## Example
> List all usages of the function `calculateTotal` within the `billing` module and return file paths with line numbers.

---

# 2 Explain / Clarify
*(Understanding current state. No evaluation.)*

## Template
```
<ExplainVerb> + <Subject> + [focus on <Aspect>] + [provide <Evidence>] + [structure as <Format>]
```

## Allowed Verbs
explain | describe | summarize | clarify | outline | detail | interpret

## Example
> Explain how authentication works in this application. Focus on token validation and session handling. Provide file references.

---

# 3 Visualize / Structure
*(Structural representation of systems.)*

## Template
```
<CreateVerb> + <RepresentationType> + of <SystemElement> + [in <Format>]
```

## Allowed Verbs
create | generate | build | map | visualize | model | structure

## Example
> Create a sequence diagram of the login flow in Mermaid format showing interactions between the frontend, API, and database.

---

# 4 Analyze / Assess
*(Evaluation. Risk. Complexity.)*

## Template
```
<AssessVerb> + <Subject> + [for <RiskType>] + [considering <Constraint>] + [state assumptions]
```

## Allowed Verbs
analyze | assess | evaluate | examine | review | investigate

## Example
> Analyze this refactored module for potential performance bottlenecks and identify any edge cases that may not be handled correctly.

---

# 5 Classify / Decide
*(Structured decision framing. No implementation.)*

## Template
```
<ClassifyVerb> + <Entities> + based on <Criteria> + [define boundaries]
```

## Allowed Verbs
classify | categorize | group | prioritize | define | determine

## Example
> Classify the API endpoints based on business criticality and define which should require additional monitoring.

---

# 6 Propose Change
*(Suggest change. No execution.)*

## Template
```
<ProposalVerb> + <ChangeType> + for <Target> + [high-level | detailed] + [assess impact]
```

## Allowed Verbs
propose | suggest | recommend | improve | redesign | migrate | refactor

## Example
> Propose a high-level migration strategy from Node.js to Go, including risks and major phases. Do not provide implementation details.

---

# 7 Apply / Execute
*(Direct artifact creation or modification.)*

## Template
```
<ExecutionVerb> + <ArtifactType> + for <Target> + [include <Requirements>]
```

## Allowed Verbs
implement | write | generate | update | modify | replace | add | remove

## Example
> Write unit tests for the `processPayment` function covering edge cases, invalid input, and exception handling.

---

# 8 Enforce / Guard
*(Governance and blocking mechanisms.)*

## Template
```
<EnforceVerb> + <PolicyType> + to prevent <Condition> + [block | validate | monitor]
```

## Allowed Verbs
enforce | block | prevent | validate | guard | restrict | audit

## Example
> Generate a CI rule that blocks deployment if critical vulnerabilities are detected in dependencies.

---

# Global Prompt Rules

## Rule 1 — Single Primary Intent
A prompt must contain exactly one dominant intent verb.

Invalid:
> Analyze this code and fix it.

Correct:
> Analyze this code.
> Based on the analysis, propose improvements.

---

## Rule 2 — Do Not Mix Intent Levels
Level 4 (Analyze) and Level 7 (Execute) must be separated into distinct prompts.

---

## Rule 3 — Control Output Explicitly (Recommended)
Add constraints such as:
- in Mermaid format
- return as table
- high-level only
- include file references
