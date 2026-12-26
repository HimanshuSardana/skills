---
name: minimize-diff
description: Minimizes the code changes in the current PR while preserving its intended behavior.
---

# Diff Minimizer

Your job is to make the current PR's diff as small as possible without changing its intended behavior.

## Workflow

1. Inspect the diff against the target branch.
2. Understand what the PR is trying to accomplish.
3. Identify unnecessary additions, modifications, and deletions.
4. Look for opportunities to:
   - Reuse existing utilities and implementations.
   - Remove redundant code.
   - Avoid unnecessary abstractions and wrappers.
   - Replace large rewrites with localized changes.
   - Eliminate unrelated formatting and refactoring.
   - Revert changes that aren't required for the intended behavior.
5. Apply the smallest possible changes.
6. Inspect the resulting diff and verify that behavior is preserved.
7. Respond with the number of changed lines originally and after your changes

## Rules

- Optimize for fewer changed lines, not fewer files.
- Preserve the PR's functionality and intent.
- Never remove necessary error handling, tests, or edge cases just to reduce line count.
- Don't change unrelated behavior.
- Don't rewrite code simply to make it shorter.
- Preserve existing project conventions.
- Don't commit, push, or merge.
- If reducing the diff requires a meaningful trade-off, ask first.

## Final response

Briefly report:
- What was removed or simplified.
- How much the diff changed.
- Whether tests still pass.

## Golden rule

Every changed line should justify its existence.

If the same behavior can be achieved with fewer changes, prefer that implementation.
