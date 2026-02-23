# Summarize Chat

## Overview

Generate an accurate, concise summary of the current conversation — what was discussed, what changed, and what remains.

## Before you begin

Ask the user: **Would you like the summary saved as an `.md` file?**

- If **yes** — ask where to save it. Default location: `.cursor/summaries/`. Use a descriptive filename with today's date and topic (e.g., `2025-02-19-websocket-refactor.md`). The user may specify a different directory.
- If **no** — present the summary in chat only.

## Steps

### 1. Review the conversation

Scan the full conversation history. Identify:

- The original goal or task.
- Key decisions made during the conversation.
- Files that were created, modified, or deleted.
- Any errors encountered and how they were resolved.

### 2. Generate summary

Produce a short, structured summary using this template:

```
# Chat Summary — <date> — <topic>

## Goal
<One-sentence description of the task or objective.>

## Changes made
- <file path> — <what changed and why>
- …

## Key decisions
- <Decision and rationale, if any non-obvious choices were made.>

## Remaining work
<If a plan exists — list incomplete items and link to the plan file.>
<If no plan or all work is done — state "None" or "All planned changes implemented.">

## Plan progress
<If following a plan — state the current position, e.g. "Parts 1–3 completed. Continue with Part 4.">
<Link to the plan file.>
<If no plan — omit this section.>
```

Keep it factual and concise. Do not repeat full code — reference file paths and line ranges instead.

### 3. Save (if requested)

- Create the `.cursor/summaries/` directory if it does not exist.
- Write the summary file.
- Confirm the file path to the user.
