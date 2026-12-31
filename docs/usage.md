# Scheduled Usage

**Version:** 1.2.1

## Start Scheduled automatically

Send this single URL to ChatGPT as a message:

`https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md`

No additional phrase such as "use Scheduled" is required.

- **If you send only the URL:** ChatGPT reads the entry point and startup instructions, initializes Scheduled, and confirms it is ready. Since no task was specified, it does not invent one.
- **If you send the URL with a task request:** ChatGPT initializes Scheduled and starts the requested task in the same turn.
- **If the task requires approval:** ChatGPT prepares the defined scope and waits for your explicit approval before making external changes.

## Example requests

- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md` — initialize Scheduled.
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md` followed by "Research current technology events in Malaysia." — initialize and start research.
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md` followed by "Create an Instagram poster for Apple Store Malaysia." — initialize and start the image task.
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md` followed by "Audit repository alfazarqom/example." — initialize and start a read-only audit.
- `https://raw.githubusercontent.com/alfazarqom/scheduled/main/README.md` followed by "Implement the approved requirement in alfazarqom/example." — initialize and check approval before external changes.

The main URL remains the same. ChatGPT selects the relevant task and reads its dependencies automatically.

## Execution sequence

1. ChatGPT receives the URL in a message and reads the README entry point.
2. It initializes Scheduled and identifies any task included in the message.
3. It loads the task definition and only the necessary dependencies.
4. It checks whether required inputs and tools are available.
5. It executes the task subject to approval rules.
6. It reports results and verification.

## Errors and limitations

- **Raw URL unavailable:** provide the failing URL; do not pretend the file was loaded.
- **Dependency unavailable:** report the missing dependency and stop the affected task if essential.
- **Tool unavailable:** explain which step cannot be performed.
- **Insufficient input:** ask one concise question.
- **External change not approved:** do not perform the write.
- **Background scheduling:** a Raw URL does not run tasks on a timer.
- **@Scheduled:** a Raw URL does not install or create a ChatGPT app mention.
- **Trigger context:** auto-start occurs when the URL is submitted to ChatGPT as a message; opening it in a browser does not trigger ChatGPT.

## Updating Scheduled

The repository is the source of truth. Changes to task definitions, templates, or categories should be committed to the repository. Subsequent executions should load the current files from the same main Raw URL.
