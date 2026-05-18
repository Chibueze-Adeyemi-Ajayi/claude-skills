---
name: cc-progress
description: "Write a detailed progress snapshot documenting approach, completed steps, and current status to progress.md."
---

# Progress Snapshot

Write a detailed progress snapshot to `progress.md` in the app root directory.

## The file must include:

### Approach
- Clearly describe the overall approach we're taking to solve the problem.
- Reference the implementation plan and any key decisions that shaped the direction.

### Completed Steps
- List everything we've done so far, in order.
- For each step, briefly note:
  - What was done.
  - Which files were changed.
  - The outcome (what it achieved).

### Current Status
- What step are we currently on.
- If there is a failure or blocker we're working through:
  - Describe the issue clearly.
  - What we've tried so far to fix it.
  - What the next attempt or direction is.
- If no failure, describe what's next.

## Important:

- Keep it factual and concise — this is a reference document, not a story.
- If `progress.md` already exists, **overwrite it** with the latest state — this should always reflect the current snapshot, not append history.
- Do NOT add speculation or assumptions. Only document what actually happened.
