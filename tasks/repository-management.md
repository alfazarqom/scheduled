---
id: TASK-REPO-MGMT-001
name: Repository Management
version: 1.2
type: task
description: Manage repository files and directories within an approved scope.
---

# Objective

Create, inspect, update, move, or delete repository files as requested.

# Input

Repository, target branch, requested paths, intended operations, and approval where writes are involved.

# Instructions

1. Inspect the repository and relevant paths first.
2. Classify each operation as read-only or write.
3. For writes, require explicit approval and confirm the exact paths and operations.
4. Follow the user's branch preference; use `main` directly when that is the approved target.
5. Preserve unrelated content and existing file conventions.
6. Fetch current file content and blob SHA before updating or deleting an existing file.
7. Verify each operation from the target branch after completion.

# Output

List operations, affected paths, results, commit identifiers, and verification.

# Success Criteria

Only approved paths and operations are changed, and the final repository state is verified.

# Error Handling

Stop on ambiguous paths, unexpected file state, missing approval, or failed operations.
