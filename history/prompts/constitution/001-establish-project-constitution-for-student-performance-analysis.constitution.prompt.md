---
id: 001
title: Establish Project Constitution for Student Performance Analysis
stage: constitution
date: 2025-11-25
surface: agent
model: gemini
feature: none
branch: master
user: user
command: /sp.constitution check the @StudentPerformance.csv. we have to do an expert level analysis, data visualization with given data. The project will be in Python in backend and typescript with nextjs in frontend.
labels: [constitution, project-setup]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
 - .specify/templates/plan-template.md
 - .specify/templates/tasks-template.md
tests:
[]
---

## Prompt

/sp.constitution check the @StudentPerformance.csv. we have to do an expert level analysis, data visualization with given data. The project will be in Python in backend and typescript with nextjs in frontend.

## Response snapshot

I have established the project constitution and aligned the project templates with it.

New constitution version: `1.0.0`

Key principles established:
-   **Data-Centric Backend (Python)**
-   **Interactive Frontend (Next.js)**
-   **Expert-Level Analysis**
-   **Effective Data Visualization**
-   **Test-Driven Development (TDD)**
-   **API-First Design**

The following templates have been updated:
-   `.specify/memory/constitution.md`
-   `.specify/templates/plan-template.md`
-   `.specify/templates/tasks-template.md`

I am now ready to proceed with the project. What would you like to do next?

## Outcome

- ✅ Impact: Established the foundational principles and structure for the project.
- 🧪 Tests: No tests were run.
- 📁 Files: 3 files were modified.
- 🔁 Next prompts: Planning the data analysis.
- 🧠 Reflection: The process of updating the constitution and templates helps in setting a clear direction for the project.

## Evaluation notes (flywheel)

- Failure modes observed: n/a
- Graders run and results (PASS/FAIL): n/a
- Prompt variant (if applicable): n/a
- Next experiment (smallest change to try): n/a
