*1 Locate / Discover*

(Navigation, inventory, retrieval. No reasoning. No judgment.)

**Core verbs**

- locate
- find
- identify
- list
- show
- retrieve
- display
- enumerate
- detect
- extract
- report
- indicate

**Typical phrases**

- Where is …
- Which files …
- List all …
- Show all occurrences of …
- Identify modules where …
- What is the current status of …
- Who is involved in …
- What dependencies are …
- What version is …

**Structural signals**

- file paths
- line numbers
- status
- participants
- dependencies
- references
- occurrences
- locations

**Never contains:**

- “why”
- “how can we improve”
- “assess”
- “propose”

*2 Explain / Clarify*

(Understanding, summarization, behavior description)

**Core verbs**

- explain
- describe
- summarize
- clarify
- outline
- detail
- walk through
- break down
- interpret
- provide overview
- expand on
- illustrate

**Typical phrases**

- What does this do?
- Explain how …
- Provide an overview of …
- Summarize …
- Describe the purpose of …
- How does … work?
- What are the main changes?
- What are the next steps?

**Structural signals**

- overview
- purpose
- responsibilities
- behavior
- interaction
- flow (descriptive, not diagrammatic)
- main changes
- summary

**Does NOT include:**

- evaluation
- risk
- gaps
- improvement suggestions

*3 Visualize / Structure*

(Modeling and representation)

**Core verbs**

- visualize
- map
- diagram
- model
- structure
- represent
- generate diagram
- create sequence
- create flow
- build dependency graph
- organize into table

**Typical phrases**

- Create a sequence diagram
- Show the data flow
- Build a dependency map
- Generate a Mermaid diagram
- Map components to …
- Represent interactions between …

**Output indicators**

- Mermaid
- diagram
- flowchart
- table
- schema
- graph
- structured mapping

**This is not explanation — it’s structural modeling.**

*4 Analyze / Assess*

(Judgment, risk, quality, complexity evaluation)

**Core verbs**

- analyze
- assess
- evaluate
- examine
- inspect
- review
- investigate
- identify risks
- detect issues
- determine impact
- surface assumptions

**Risk language**

- vulnerabilities
- edge cases
- limitations
- failure
- impact
- complexity
- maintainability
- resilience
- robustness
- trade-offs
- technical debt

**Typical phrases**

- Why did this fail?
- What are the potential risks?
- What assumptions are being made?
- What edge cases are not handled?
- How resilient is …
- What are the implications of …

**This level contains judgment.**

*5 Classify / Decide*

(Structured decision framing, not implementation)

**Core verbs**

- classify
- categorize
- group
- prioritize
- propose categories
- define boundaries
- determine which …
- identify ambiguous decisions

**Typical phrases**

- What are the proposed solutions?
- Classify endpoints by criticality
- Identify core vs supporting features
- Define responsibility boundaries

**No code generation**
**No execution**
**No direct modification**

*6 Propose Change*

(Suggest improvements or redesign — not execution)

**Core verbs**

- propose
- suggest
- recommend
- improve
- refactor (conceptually)
- redesign
- restructure
- migrate
- optimize
- enhance
- simplify

**Typical phrases**

- How can this be improved?
- Suggest alternatives
- Propose refactoring
- Provide high-level migration plan
- What could be changed to …

**Signals of Level 6**

- “high-level”
- “suggest”
- “alternatives”
- “proposal”
- “recommendation”

**Does not produce final code unless explicitly asked.**

*7 Apply / Execute*

(Direct artifact creation or modification)

**Core verbs**

- implement
- develop
- create
- generate
- write
- update
- modify
- replace
- refactor (directly)
- add
- remove
- fix

**Execution indicators**

- write the code
- generate script
- prepare migration
- implement changes
- update API
- add validation
- add tests
- replace deprecated call

**Highest risk level**
**Produces executable artifacts**

*8 Enforce / Guard*

(Governance & blocking mechanisms)

**Core verbs**

- enforce
- block
- restrict
- prevent
- validate
- guard
- audit
- monitor
- detect secrets
- apply policy

**Typical phrases**

- Generate a CI rule that blocks …
- Create a linter rule for …
- Enforce commit message format
- Prevent unsafe operations
- Validate configuration before deploy

**Policy-controlled**
**High governance sensitivity**