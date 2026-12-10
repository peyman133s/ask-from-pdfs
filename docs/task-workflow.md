# Task workflow

Use a user-visible outcome to define the task. For example, “After I delete two selected files, neither file appears in the library or in sources for a new question.” The existing deletion flow shows how to trace this outcome through the project.

| Step | File-library example |
|---|---|
| Define success | Name what happens on confirm, cancel, and failure. For deletion, cancellation keeps both rows. A selection containing an ingesting file must return a conflict and keep the whole selection. |
| Trace the interaction | Start at the row and selection actions in [Library.tsx](../web/src/Library.tsx). Both prompt for confirmation and call the same [API client](../web/src/api.ts) with a list of IDs. Check how the UI refreshes its rows and displays errors. |
| Follow the write | Read the [routes](../src/web.py) for the batch request and the single-file API. Both delegate to the [workspace](../src/workspace.py). Trace validation, staged moves, the SQLite commit, and startup recovery before changing the removal behavior. |
| Verify the outcome | Use the [web tests](../tests/test_web.py) for original and index cleanup, an ingestion conflict, and rollback if staging fails. In a disposable library, cancel once, confirm once, then ask a fresh question with another ready file still in scope. Inspect its sources. |
| Hand off | Record what changed, the commands you ran, and any unverified behavior. Update the [HTTP reference](scaffolding-and-architecture.md#http-api) for contract changes and the [acceptance walkthrough](acceptance-criteria.md) for visible behavior. |

For other changes, follow the same route from the user's action to its stored or displayed result. For a CLI task, start at the CLI command and use the [CLI smoke test](acceptance-criteria.md#pdf-cli-smoke-test). The [agent instructions](../AGENTS.md#verify-a-change) give the full-suite and frontend build commands.
