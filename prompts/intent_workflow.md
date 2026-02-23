# Enterprise Prompt Library
## Prompt Intents Standard (Google-Grade)

This document defines a single, authoritative Prompt Library for enterprise engineering teams.

The library is explicitly based on the Google Prompt Engineering Guide:
https://cloud.google.com/discover/what-is-prompt-engineering

All prompts and structures in this document follow the principles described in the guide,
including clarity of intent, explicit constraints, structured outputs, and controlled scope.

---

All prompts are organized by **Prompt Intent** — a controlled type of AI action that defines:
- allowed behavior,
- responsibility boundaries,
- risk level.

The library is designed for large-scale, governed software development environments
and aligns with BigTech engineering and design review practices.

---

## End-to-End Engineering Reasoning Model (At a Glance)

This library is built around a **strict, ordered model of engineering reasoning**.
Every interaction with AI must follow this sequence.

The full reasoning flow is:

1. **Locate** — find facts  
2. **Explain** — understand behavior  
3. **Visualize** — build structure  
4. **Analyze** — assess properties and risks  
5. **Decide** — make architectural choices  
6. **Propose** — suggest concrete changes  
7. **Execute** — apply changes (restricted)

This sequence represents how senior engineers, architects,
and design review boards operate in large engineering organizations.

Skipping steps or starting from the middle leads to incorrect conclusions
and unsafe technical decisions.

---

## Correct Hierarchy of Engineering Reasoning

The reasoning levels below are **mandatory and ordered**.
Each level builds on the results of the previous one.
