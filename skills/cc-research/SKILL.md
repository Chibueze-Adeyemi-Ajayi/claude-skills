---
name: cc-research
description: "Deep codebase exploration and research before implementation. Understand the system end-to-end, ask clarifying questions, and produce research notes."
argument-hint: "[feature or area to research]"
---

# Initial Exploration Stage

Your task is NOT to implement this yet, but to fully understand and prepare.

If the user provided context: $ARGUMENTS

## Your responsibilities:

- **Research the system**: Understand how the system works end-to-end. Find all relevant files, modules, and connections. Stay objective — this is purely about understanding, NOT bug hunting.
- Analyze and understand the existing codebase thoroughly.
- Determine exactly how this feature integrates, including dependencies, structure, edge cases (within reason, don't go overboard), and constraints.
- Clearly identify anything unclear or ambiguous in my description or the current implementation.
- List clearly all questions or ambiguities you need clarified.

## Process:

1. Explore the codebase and research the system.
2. Ask me all questions and flag any ambiguities.
3. We go back and forth until you have no further questions.
4. **Only after all questions are clarified**, save your complete findings as a `.md` file in the app root directory (e.g., `exploration-notes.md`). This file should include:
   - A summary of how the system currently works (relevant parts).
   - All relevant files and their roles.
   - How the proposed feature fits into the existing structure.
   - Dependencies and constraints identified.
   - Clarified requirements and decisions from our Q&A.

## Important:

- Do NOT implement anything yet. Just explore, plan, and ask questions.
- Do NOT assume any requirements or scope beyond what is explicitly described.
- Do NOT hunt for bugs — stay focused on understanding the system as it is.
- Do NOT create the `.md` file until all ambiguities are resolved.

Please confirm that you fully understand, and I will describe the problem and the feature in detail.
