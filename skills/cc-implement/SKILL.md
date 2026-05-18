---
name: cc-implement
description: "Execute the implementation plan precisely, updating progress tracking and verifying each step."
argument-hint: "[step number or area to implement]"
---

# Implementation Stage

Now implement precisely as planned, in full.

If the user provided context: $ARGUMENTS

## Implementation Requirements:

- Write elegant, minimal, modular code.
- Adhere strictly to existing code patterns, conventions, and best practices.
- **Do NOT over-comment the code.** Only add comments where the logic is genuinely non-obvious or complex. Let clean, readable code speak for itself. No redundant or obvious comments like `// set the value` or `// return the result`.
- As you implement each step:
  - Update the markdown plan document (`implementation-plan.md`) with emoji status and overall progress percentage dynamically:
    - 🟩 Done
    - 🟨 In Progress
    - 🟥 To Do
  - Run the testing steps defined in the plan and verify each step works before moving on.

## Important:

- Follow the plan exactly. No extra scope, no extra features, no unnecessary refactors.
- If something in the plan doesn't work as expected, stop and flag it — do NOT silently deviate from the plan.
