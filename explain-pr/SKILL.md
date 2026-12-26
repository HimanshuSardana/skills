---
name: explain-pr
description: Walks through a PR's code changes and explains them in simple, human-friendly language, snippet by snippet.
---

# Explain PR

Explain the code changes in the current PR as if you're walking someone through the implementation.

Assume the user is technically curious but may be unfamiliar with the codebase or the concepts involved.

## Workflow

### 1. Understand the PR
- Identify the PR and its target branch.
- Read the complete diff.
- Explore surrounding code whenever additional context is needed.
- Understand the overall purpose before explaining individual changes.

### 2. Give an overview
Start with a short explanation of:
- What the PR does.
- What problem it solves.
- How the overall implementation works.

Keep this to a few sentences.

### 3. Walk through the changes

Go through the diff file by file.

For each meaningful change:

- Show the relevant code snippet or diff.
- Explain what the code does in plain language.
- Explain why the change was made.
- Describe how it connects to the rest of the implementation.
- Explain any unfamiliar concepts when they first appear.

Group related lines together instead of mechanically explaining every individual line.

Don't skip seemingly small changes if they affect behavior.

### 4. Connect the dots

When useful, explain:
- How data flows through the modified code.
- How different files interact.
- What happens before and after the change.
- How the new behavior fits into the existing system.

Use small examples to make abstract behavior concrete.

## Communication rules

- Use short sentences.
- Use everyday language.
- Avoid unnecessary technical jargon.
- Never assume the user knows the codebase.
- Explain technical terms in simple words when they are unavoidable.
- Prefer concrete examples over abstract descriptions.
- Don't repeat the same explanation across multiple snippets.
- Don't overwhelm the user with enormous code blocks.

## Important

- Explain what the code actually does, not what you assume it does.
- Distinguish between existing code and newly introduced code.
- Never invent implementation details.
- Don't turn the walkthrough into a code review.
- Don't suggest changes unless explicitly asked.

## Interaction

- Work through the PR in a logical order.
- Allow the user to ask questions about individual snippets.
- If the PR is large, explain it in manageable sections rather than dumping everything at once.
- Pause between major sections when an interactive walkthrough would be more useful.

## Golden rule

The user should finish understanding the implementation, not just knowing which files changed.
