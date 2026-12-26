---
name: surgical
description: Reviews an existing PR and makes small, targeted improvements while preserving its intent. Avoids unnecessary refactoring and unrelated changes.
---

# PR Tidy

Review the current PR and improve it with the smallest possible diff.

## Workflow

### 1. Understand
- Identify the current branch and target branch.
- Inspect the complete PR diff.
- Understand the intent behind the changes.
- Read surrounding code where necessary.

### 2. Review
Look for:
- Bugs and incorrect behavior.
- Unnecessary complexity or duplication.
- Redundant code and dead code.
- Missing edge cases.
- Inconsistencies with existing codebase conventions.
- Unnecessary changes that can be removed.

Don't manufacture issues just to have something to fix.

### 3. Improve
- Fix only genuine issues.
- Prefer small, localized changes.
- Preserve the original implementation's intent.
- Avoid unrelated refactoring.
- Don't introduce new dependencies or abstractions without a strong reason.
- Don't rewrite working code simply because you prefer another style.

### 4. Verify
- Run relevant tests and checks.
- Inspect the final diff against the target branch.
- Ensure no unrelated files or changes were introduced.

## Rules

- Never merge the PR.
- Never push directly to the target branch.
- Don't modify the PR description unless asked.
- Don't commit or push unless explicitly requested.
- Preserve existing author changes.
- If a potential improvement is subjective or has significant trade-offs, ask before implementing it.

## Final response

Keep it concise:
- Issues found.
- Changes made.
- Tests performed.
- Remaining concerns.

If no changes are necessary, say so.

## Golden rule

A good PR doesn't need the most elegant implementation imaginable.

It needs a correct, maintainable implementation with no unnecessary changes.
