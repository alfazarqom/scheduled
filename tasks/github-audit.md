---
id: TASK-GITHUB-AUDIT-001
name: GitHub Repository Audit
version: 1.2
type: task
description: Inspect a GitHub repository without changing its contents.
---

# Objective

Audit the requested GitHub repository and report evidence-based findings without modifying external state.

# Input

Repository URL or owner/name, audit focus, and any user-specified constraints.

# Instructions

1. Confirm the repository and target branch/ref.
2. Inspect relevant files, configuration, workflows, and code using available GitHub tools.
3. Trace behavior across relevant files when needed; do not infer unseen implementation.
4. Identify findings, impact, evidence (file path and line/range where available), and practical recommendations.
5. Separate confirmed findings from risks or questions that require further inspection.
6. Do not create, update, or delete files, branches, issues, pull requests, settings, or deployments.

# Output

- Audit scope
- Repository/branch inspected
- Findings ordered by severity or impact
- Evidence and file paths
- Recommendations
- Uninspected areas and limitations

# Success Criteria

The report is read-only, grounded in inspected repository content, and clearly distinguishes facts from assumptions.

# Error Handling

If access or a file read fails, report the affected resource. Do not substitute guessed content.
