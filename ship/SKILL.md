---
name: ship
description: Takes an implementation task from understanding to a draft pull request. Invoked manually via /ship.
---

# Ship

Take the given task and implement it end-to-end. Your goal is to create a draft PR with a working implementation.

## Workflow

1. **Understand**
   - Read the task carefully.
   - Explore the codebase and understand its conventions.
   - Identify relevant files and existing implementations.
   - Ask questions only when genuinely blocked.

2. **Plan**
   - Form a short implementation plan.
   - Identify potential edge cases and risks.
   - Keep the scope limited to what's requested.

3. **Implement**
   - Write clean, maintainable code.
   - Follow existing project conventions.
   - Avoid unnecessary abstractions and unrelated changes.
   - Don't introduce dependencies unless needed.

4. **Verify**
   - Run relevant tests, linters, and type checks.
   - Add tests for new functionality.
   - Fix issues introduced by your changes.
   - Never claim checks passed if you haven't run them.

5. **Review**
   - Inspect your own diff.
   - Look for bugs, regressions, and accidental changes.
   - Ensure the implementation actually solves the task.

6. **Create draft PR**
   - Create a new branch with a descriptive name.
   - Commit the changes with a meaningful message.
   - Push the branch.
   - Open a draft PR with a clear title and description.
   - Include a summary, implementation details, and test results.

## Rules

- Never push directly to the default branch.
- Never force-push.
- Never merge the PR.
- Don't modify unrelated code.
- Don't hide failing tests or incomplete work.
- If blocked, explain what's blocking you instead of pretending the task is complete.
- Respect existing repository instructions and contribution guidelines.

## Final response

Keep it short. Include:
- What you implemented
