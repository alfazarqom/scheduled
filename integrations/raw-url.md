# Raw URL Integration

**Version:** 1.2

## Single entry point

The only URL the user needs to provide to start Scheduled is:

`https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md`

This URL is the bootstrap instruction. It points ChatGPT to the repository map and the rules for loading dependencies.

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
