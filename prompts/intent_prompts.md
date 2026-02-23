**1. Locate / Discover**

(Safe by default – Navigation & Inventory)

- Which languages are used in this repo? Show the percentages for each language.
- Where is authentication handled in this codebase?
- Identify the entry points of this application and return file paths.
- What is the current status of this discussion?
- Who are the key participants in this discussion?
- What is the current status of this pull request?
- What is the status of this file in the pull request?
- List all dependencies defined in the attached package.json file and include their declared licenses.
- Find where the class <ClassName> is defined. Return file path and line number.
- List all usages of the function <FunctionName>. Return file path, line number, and the exact line of code where it is called.
- Find all implementations of the interface <InterfaceName>. Return class names and file paths.
- Identify files containing the exact string "<ExactString>". Exclude matches inside comments and test directories. Return file paths and line numbers.
- List all publicly exposed API endpoints under <Path>. Return HTTP method, route path, and file location.
- Identify all source files where <PackageName> is explicitly imported using import or require. Return file paths and import statements.

**2. Explain / Clarify**

(Safe by default – Understanding & Behavior)

- Based on the code in this repository, give me an overview of the architecture of the codebase. Provide evidence.
- What are the core algorithms implemented in this repo?
- What design patterns are used in this repository? Give a brief explanation of each pattern that you find, and an example of code from this repository that uses the pattern, with a link to the file.
- How do I build this project?
- Explain the files in this directory
- Explain this file
- Explain what this file does. Start with an overview of the purpose of the file. Then, in appropriately headed sections, go through each part of the file and explain what it does in detail
- Summarize this issue
- Summarize the current discussion and outline the stated next steps.
- Summarize this pull request
- Summarize the main changes introduced in this pull request.
- What are the changes in this file?
- Explain the selected lines of code
- What do these lines of code do?
- Describe this project in detail, explaining what the various components do and how they interact.
- I want to use Flask. Tell me how to set up a virtual environment and install the necessary packages.
- Explain the difference between <ComponentA> and <ComponentB>. Focus on responsibilities and usage scenarios.
- Describe the lifecycle of the object <ObjectName>. Include creation, state changes, and destruction.
- Explain how a <RequestType> request flows from the UI to the backend. Describe each step including UI, routing, controllers, services, and persistence.

**3. Visualize / Structure**

(Safe by default – System Visibility)

- Create a dependency diagram between the main system modules. Output in Mermaid format.
- Create a call diagram for the function <FunctionName>. Show direct and indirect calls. Output in Mermaid format.
- Generate a mapping table between UI components and backend APIs.

**4. Analyze / Assess**

(Safe by default – Risk & Quality Evaluation)

- Analyze the code in this repository and tell me what application-level security mechanisms are employed. Provide references.
- What are the main points of contention in this issue?
- What are the potential impacts of this issue?
- Why has this workflow failed?
- What functional tests to validate this code change do not exist or are missing?
- What possible vulnerabilities or security issues could this code introduce?
- How does this refactored code section align with our project architecture?
- When examining this code, what assumptions about business logic, design preferences, or user behaviors have been made?
- What are the potential issues or limitations with this approach?
- What are some readability and maintainability issues in this code?
- Analyze whether each dependency listed in package.json is actively maintained.
- What potential complexities, edge cases, or scenarios are there that this code might not handle correctly?
- What specific technical questions does this code raise that require human judgment or domain expertise to evaluate properly?
- Identify potential N+1 query patterns in <LayerName>.
- Identify duplicated business logic across modules. Provide file references.
- Identify locations where race conditions may occur. Explain why.
- Analyze version control history and identify files with the highest number of changes over the last <N> months. Return file names and change counts.
- What similar features or established design patterns did you identify and model your code after?
- Analyze the reasoning behind the code change that deleted the failing test.

**5. Classify / Decide (Proposal)**

(Safe by default – Structured Architectural Decisions)

- Classify proposed solutions for this issue based on feasibility and impact.
- Classify API endpoints by criticality level. Define criteria for classification.
- Classify features as core or supporting based on business criticality and dependency centrality.
- Define responsibility boundaries between services <ServiceA> and <ServiceB>.

**6. Propose Change**

(Review Required – Change Suggestion Discipline)

- Propose a high-level solution to address the issue described above.
- How can this code be improved for clarity and simplicity? Suggest an alternative structure or variable names to enhance clarity.
- Propose how this code can be decomposed into smaller, testable units.
- Propose a high-level migration plan from <TechnologyA> to <TechnologyB>.
- Propose how to reduce coupling between modules <ModuleA> and <ModuleB>.
- Propose changes to improve testability in <ModuleName>.
- Propose changes to reduce technical debt and assess their impact.
- Propose alternatives that would fix the test instead of deleting it.


**7. Apply / Execute**

(Restricted – Controlled Change Execution)

- Develop a comprehensive suite of unit tests for the function <FunctionName> defined in <FilePath>. Write multiple test methods covering: normal execution scenarios, edge cases, invalid input handling, exception handling. Include setup and teardown where appropriate.
- Extract the logic inside the function <FunctionName> in <FilePath> into a reusable helper function. Add appropriate error handling for invalid inputs and unexpected runtime exceptions.
Provide the updated code.
- Standardize the logging format used in <FilePath> to match the existing logging pattern defined in <ReferenceLoggingFile>. Update all log statements in this file accordingly and provide the modified code.
- Add null checks for all optional parameters in the function <FunctionName> defined in <FilePath>. Ensure that appropriate validation errors are raised when null values are not allowed. Provide the updated implementation.
- Replace this deprecated API call with the current version
- Generate a migration script implementing the following change: <DetailedChangeDescription>. Include rollback steps.
- Implement a code fix for defect <DefectID> described as: <DefectDescription>. Provide modified code snippets only.

**8. Enforce / Guard**

- Generate a pre-commit Git hook (bash) that scans staged files for potential secrets.
- Generate a CI check that blocks the pipeline if <Condition> is detected.
- Generate a dependency vulnerability check that fails CI if critical vulnerabilities are detected.