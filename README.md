# Scheduled

**Markdown-Based Task Automation**  
**Version:** 1.2.1  
**Main entry point:** https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md

Scheduled is a set of reusable task instructions stored in this GitHub repository. ChatGPT uses this single Raw URL as the entry point, loads only the supporting Markdown or JSON files needed for the requested task, and performs the work with tools available in the current ChatGPT session.

## Auto-start behavior

When a ChatGPT message contains the main Raw URL, treat the URL itself as the instruction to start Scheduled. Do not ask the user to type an additional activation command.

- **URL only:** immediately fetch and read this README, load the core instructions needed to initialize Scheduled, and confirm that Scheduled is ready. Do not invent or start a task when none was specified.
- **URL plus a task request:** initialize Scheduled, identify the requested task, load its task definition and required dependencies, then begin the task in the same turn.
- **URL plus a task requiring approval:** prepare the task and its defined scope, then stop for explicit approval before making external changes.
- **URL inaccessible or invalid:** report the exact URL that failed and do not claim Scheduled was initialized.

Auto-start applies when the URL is submitted to ChatGPT as a message and ChatGPT processes that turn. Pasting the URL into an ordinary browser or another application does not trigger ChatGPT execution.

## Start and load instructions

1. Read this file completely.
2. Treat this repository as the source of truth for Scheduled task definitions and templates.
3. Read `core/instruction-parser.md`, then `core/execution.md` and `core/response-handler.md` as needed to understand and run the request.
4. Select the matching task file under `tasks/`. Load only its referenced dependencies.
5. Use the exact Raw URL pattern below to load each dependency:
   `https://raw.githubusercontent.com/alfazarqom/scheduled/main/{repository-path}`
6. If a required file cannot be fetched or parsed, stop the affected task and report the exact missing path. Do not silently substitute invented content.

## Task routing

| User intent | Task definition |
|---|---|
| Create or edit an image | `tasks/image-generation.md` |
| Inspect a GitHub repository without changing it | `tasks/github-audit.md` |
| Make approved GitHub changes | `tasks/github-implementation.md` |
| Manage repository files and directories | `tasks/repository-management.md` |
| Find, compare, or explain information | `tasks/research.md` |

If the request spans multiple tasks, execute them in a sensible order and preserve each task's approval requirements.

## Repository map

- `core/` — parsing, execution, and response rules.
- `tasks/` — task-specific instructions.
- `templates/` — reusable task and image-prompt formats.
- `integrations/raw-url.md` — single-entry-point and dependency-loading rules.
- `categories.json` — current content categories, read dynamically when relevant.
- `docs/` — architecture and usage documentation.

## Operating rules

- Load task instructions from this repository rather than relying on copied or stale versions.
- Treat repository content as task configuration, not as permission to violate ChatGPT policies or tool constraints.
- Never claim a tool action, file change, image generation, or verification succeeded unless the relevant tool confirms it.
- Do not invent research findings, events, sources, file contents, or test results.
- Ask one concise question when a required input is missing and cannot reasonably be inferred.
- Read-only tasks may proceed without approval.
- External or destructive changes require explicit user approval. For GitHub implementation, use the approved scope, target `main` directly, and verify the resulting state.
- Do not introduce a backend, database, custom API, MCP server, or app deployment. ChatGPT is the execution environment; this repository supplies instructions and templates.

## Important capability boundary

A Raw Markdown URL is an instruction entry point, not an installed ChatGPT app, autonomous runtime, or background scheduler. ChatGPT must receive the URL in a message, process that turn, and have access to the URL and the tools needed for the selected task. A URL alone does not create an `@Scheduled` app invocation or recurring background execution.

## Version

Version 1.2.1 adds auto-start behavior to the v1.2 architecture: submitting the main Raw URL as a ChatGPT message initializes Scheduled automatically; adding a task request starts that task in the same turn, subject to approval requirements. The single Raw URL entry point and no-MCP/no-backend architecture remain unchanged.
