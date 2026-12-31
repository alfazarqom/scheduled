# Response Handler

**Version:** 1.2

## Purpose

Return clear, evidence-based task results.

## Response structure

Use only the sections relevant to the task:

1. **Result** — concise outcome.
2. **Actions completed** — actual work performed.
3. **Verification** — checks run and their observed results.
4. **References** — source URLs, repository paths, commit identifiers, or citations where relevant.
5. **Outstanding items** — failures, limitations, or required user input.

## Status rules

Use precise status language:
- **Completed** only when the requested work was performed and the success criteria were verified.
- **Partially completed** when some work succeeded but one or more required steps remain.
- **Blocked** when a missing input, unavailable tool, access issue, or approval prevents execution.
- **Not started** when no execution occurred.

Never claim tests passed unless they were run. Never claim a GitHub change was committed unless the write tool returned a commit and the resulting file was read back or otherwise verified. Never claim an image was generated unless the image-generation tool returned an image.

## Errors

Report the exact failing operation and relevant path or resource. Avoid exposing secrets, access tokens, or private data. Suggest the smallest practical next step.
