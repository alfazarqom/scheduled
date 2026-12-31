# Scheduled Usage

**Version:** 1.2

## Start Scheduled

Provide this single URL to ChatGPT:

`https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md`

Then describe the task you want performed.

## Example requests

- "Use Scheduled to research current technology events in Malaysia."
- "Use Scheduled to create an Instagram poster for Apple Store Malaysia."
- "Use Scheduled to audit the repository alfazarqom/example."
- "Use Scheduled to implement the approved requirement in alfazarqom/example."

The main URL remains the same. ChatGPT selects the relevant task and reads its dependencies automatically.

## What happens after the URL is provided

1. ChatGPT reads the README entry point.
2. It identifies the task requested.
3. It loads the task definition and only the necessary dependencies.
4. It checks whether required inputs and tools are available.
5. It executes the task subject to approval rules.
6. It reports results and verification.

## Errors and limitations

- **Raw URL unavailable:** provide the failing URL/path; do not pretend the file was loaded.
- **Dependency unavailable:** report the missing dependency and stop the affected task if essential.
- **Tool unavailable:** explain which step cannot be performed.
- **Insufficient input:** ask one concise question.
- **External change not approved:** do not perform the write.
- **Background scheduling:** a Raw URL does not run tasks on a timer.
- **@Scheduled:** a Raw URL does not install or create a ChatGPT app mention.

## Updating Scheduled

The repository is the source of truth. Changes to task definitions, templates, or categories should be committed to the repository. Subsequent executions should load the current files from the same main Raw URL.
