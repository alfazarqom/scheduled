# Raw URL Integration

**Version:** 1.2.1

## Single entry point

The only URL the user needs to provide to start Scheduled is:

`https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md`

This URL is the bootstrap instruction. When it is submitted to ChatGPT in a message, it is an auto-start trigger: ChatGPT should fetch and read the README without requiring an additional activation phrase.

## Auto-start input handling

| Message content | Required behavior |
|---|---|
| Main Raw URL only | Read the README and core startup instructions, initialize Scheduled, and confirm readiness. Do not invent a task. |
| Main Raw URL plus task request | Initialize Scheduled, route the task, load required dependencies, and begin execution in the same turn. |
| Main Raw URL plus task requiring approval | Initialize and prepare the task, then wait for explicit approval before external changes. |
| URL fetch fails or content is invalid | Report the exact failing URL and stop initialization. |

The trigger applies only when the URL is sent as a message to ChatGPT and the message is processed. A browser visit or a paste into another application does not invoke ChatGPT.

## Dependency URL pattern

For a repository path `{path}`, use:

`https://raw.githubusercontent.com/alfazarqom/scheduled/main/{path}`

Examples:

- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/core/execution.md`
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/tasks/image-generation.md`
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/templates/image-prompt.md`
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/categories.json`

## Loading rules

1. Read the main README first.
2. Resolve dependencies from the repository map and selected task's Dependencies section.
3. Fetch dependencies at execution time; do not rely on copied category lists or stale task definitions.
4. Load only files relevant to the current task.
5. Confirm that the fetched response contains the expected file content, not an error page or empty response.
6. If a dependency is unavailable, report its exact path and stop the affected task when the missing content is essential.

## Scope and limitations

Raw URLs provide access to static repository content. They do not execute code, host a runtime, install a ChatGPT app, create an `@Scheduled` mention, or schedule recurring work. ChatGPT performs task interpretation and execution using its own available capabilities and connected tools.

No MCP server, backend, database, custom API, or application hosting is part of this integration.
