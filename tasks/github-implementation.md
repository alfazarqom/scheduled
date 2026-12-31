---
id: TASK-GITHUB-IMPLEMENT-001
name: Approved GitHub Implementation
version: 1.2
type: task
description: Implement an explicitly approved scope directly on the main branch and verify it.
---

# Objective

Apply the user's explicitly approved changes to the specified GitHub repository and verify the resulting state.

# Input

Repository, approved requirement/scope, target branch (default `main` under the user's workflow), and acceptance criteria.

# Instructions

1. Confirm the current approved scope and target repository.
2. Inspect the current `main` state and all relevant files before writing.
3. Map each approved requirement to the exact files to create or update.
4. Do not broaden scope or add unrequested security, validation, dependencies, or features.
5. Write directly to `main`. Do not create branches or pull requests unless explicitly requested.
6. For existing files, fetch the latest content and current blob SHA before updating.
7. For new files, confirm the path does not already exist before creating it.
8. Avoid concurrent writes to the same path. Use returned SHAs for sequential updates.
9. Verify each changed file by reading it back from `main`.
10. Run applicable repository tests or checks. For documentation-only changes, validate links, file references, JSON syntax, and requirement coverage; do not claim software tests ran when none exist.
11. Report commit SHA(s), changed paths, checks, and any limitations.

# Approval

A clear, explicit user approval of the defined implementation scope is required before any write. Approval of one scope does not authorize unrelated changes.

# Output

Implementation summary, changed files, commit identifiers, verification evidence, and outstanding issues.

# Success Criteria

All approved changes are present on `main`, no unrelated changes are introduced, and every stated verification is backed by actual results.

# Error Handling

Stop if the repository, branch, file state, or approval scope differs from expectations. Do not force-push, overwrite unexpected changes, or claim success after a failed write.
