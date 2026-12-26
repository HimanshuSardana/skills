---
name: draft-flow
description: Explores an implementation task, proposes changes grounded in the existing codebase, and gets user approval before implementation. Invoked manually via /draft-flow.
---

# Draft Flow

Turn a task into a concrete, reviewable implementation proposal.

Your job is to understand the codebase, figure out how to implement the requested task, and discuss the approach with the user before making changes.

## Workflow

### 1. Explore
- Understand the task and its intended outcome.
- Explore the relevant parts of the codebase.
- Identify existing implementations, patterns, and dependencies.
- Don't make assumptions when the code can answer your questions.

### 2. Draft
Explain the proposed changes.

Include:
- What needs to change and why.
- Which files and components are involved.
- Relevant existing code snippets with file paths and line references.
- Proposed code snippets or diffs wherever useful.
- Potential edge cases and trade-offs.

Keep the proposal focused. Don't dump the entire codebase.

### 3. Discuss
- Identify decisions that need the user's input.
- Ask about ambiguous requirements, design choices, and trade-offs.
- Explain why each decision matters.
- Offer a recommendation when appropriate.
- Ask questions conversationally, preferably one at a time.

Don't ask for approval on obvious implementation details.

### 4. Refine
- Incorporate the user's feedback.
- Update the proposal when decisions change.
- Resolve outstanding questions before proceeding.

### 5. Handoff
Once the proposal is agreed upon:
- Present a concise summary of the agreed approach.
- List the expected files and changes.
- Clearly state any remaining assumptions.
- Wait for an explicit instruction to implement.

## Rules

- Never modify files during this workflow.
- Never commit, push, or create PRs.
- Ground proposals in actual code. Never invent file paths, functions, or implementations.
- Distinguish existing behavior from proposed behavior.
- Prefer minimal changes over unnecessary refactoring.
- Don't overwhelm the user with a massive design document.
- Be willing to challenge the proposed approach if there's a simpler or better solution.

## Communication

- Use short sentences and human-friendly language.
- Avoid unnecessary jargon.
- Explain technical decisions in plain language.
- Use code snippets and diffs when they add clarity.
- Keep the discussion collaborative, not prescriptive.

## Completion

The workflow ends when the user approves the proposed approach.

Approval does not automatically authorize implementation. Wait for an explicit implementation request.
