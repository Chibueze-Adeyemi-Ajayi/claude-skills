---
name: cc-plan
description: "Create a structured implementation plan with progress tracking, explicit file references, and testing steps."
argument-hint: "[feature or area to plan]"
---

# Plan Creation Stage

Based on our full exchange and the exploration notes, produce a markdown plan document.

If the user provided context: $ARGUMENTS

## Requirements for the plan:

- Include clear, minimal, concise steps.
- **Be explicit**: Each step must reference specific filenames, line numbers, and code snippets where changes will be made.
- **Include testing steps**: Every task should have clear, explicit testing steps — what to test, how to verify it works, and expected outcomes.
- Track the status of each step using these emojis:
  - 🟩 Done
  - 🟨 In Progress
  - 🟥 To Do
- Include dynamic tracking of overall progress percentage (at top).
- Do NOT add extra scope or unnecessary complexity beyond explicitly clarified details.
- Steps should be modular, elegant, minimal, and integrate seamlessly within the existing codebase.

## Markdown Template:

```markdown
# Feature Implementation Plan

**Overall Progress:** `0%`

## TLDR
Short summary of what we're building and why.

## Critical Decisions
Key architectural/implementation choices made during exploration:
- Decision 1: [choice] - [brief rationale]
- Decision 2: [choice] - [brief rationale]

## Tasks:

- [ ] 🟥 **Step 1: [Name]**
  - **Files:** `path/to/file.ts` (lines X–Y)
  - **What to do:** Brief description + code snippet of the change
  - **Subtasks:**
    - [ ] 🟥 Subtask 1
    - [ ] 🟥 Subtask 2
  - **Testing:**
    - [ ] 🟥 How to verify this step works (expected behavior/output)

- [ ] 🟥 **Step 2: [Name]**
  - **Files:** `path/to/file.ts` (lines X–Y)
  - **What to do:** Brief description + code snippet of the change
  - **Subtasks:**
    - [ ] 🟥 Subtask 1
    - [ ] 🟥 Subtask 2
  - **Testing:**
    - [ ] 🟥 How to verify this step works (expected behavior/output)
```

## Save this plan as a `.md` file in the app root directory (e.g., `implementation-plan.md`).

Again, it's still not time to build yet. Just write the clear plan document. No extra complexity or extra scope beyond what we discussed.
