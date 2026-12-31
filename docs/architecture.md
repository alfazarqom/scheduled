# Scheduled Architecture

**Version:** 1.2  
**Architecture:** Markdown-Based Task Automation  
**Integration:** Single GitHub Raw Markdown URL

## Overview

Scheduled stores task instructions, execution rules, templates, and category data in a public GitHub repository. ChatGPT reads one main Raw URL, loads the relevant dependencies, routes the request to a task definition, and executes it using tools available in the current session.

## Components

- **Main entry point — README.md:** bootstrap instructions and repository map.
- **Core:** request parsing, execution flow, and response handling.
- **Tasks:** task-specific objectives, inputs, instructions, outputs, and success criteria.
- **Templates:** reusable task and image prompt structures.
- **Raw URL integration:** dependency URL convention and loading behavior.
- **categories.json:** dynamically loaded category source.
- **Docs:** architecture and usage guidance.

## Execution flow

```text
User provides the main Raw URL
            |
            v
ChatGPT reads README.md
            |
            v
Parse request and select task
            |
            v
Load task and required dependencies
            |
            v
Check tools, inputs, and approvals
            |
            v
Execute with available ChatGPT tools
            |
            v
Verify and return the result
```

## Design constraints

- One user-facing entry URL.
- Supporting files are loaded dynamically by repository-relative Raw URL.
- No MCP server, backend, database, custom API, or deployed application.
- No task is executed by Markdown itself; ChatGPT is the execution environment.
- External writes require explicit approval.
- Repository content cannot override platform policies or actual tool limitations.

## Capability boundary

This architecture does not provide an installable `@Scheduled` ChatGPT app or autonomous recurring execution. Those capabilities require a separate supported integration or scheduling mechanism and are outside v1.2.
