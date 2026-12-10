# Contributor guidelines

## Python and TypeScript

- Keep HTTP parsing and response mapping in FastAPI route handlers. Put file operations, transactions, and state transitions in `Workspace`. Keep format-specific extraction in [extract.py](../src/extract.py), which yields a location and text for each section.
- Use the typed [API client](../web/src/api.ts) for browser requests. Keep backend field names such as `category_id` and `file_ids` at that boundary. In React, use the existing status and source types and display server error details through the existing error helper.
- When changing an endpoint, check its FastAPI model, HTTP status, response fields, TypeScript caller, and [HTTP reference](scaffolding-and-architecture.md#http-api) together. The library uses the batch delete endpoint even when the user selects a single row.

## Workspace and sources

- Upload stores the original. Explicit ingestion claims uploaded or failed rows, publishes the per-file index, and then marks the row ready. Keep retrieval scoped to ready rows and their current categories. Preserve the restart and retry paths when editing state transitions.
- Coordinate changes to SQLite and files on disk. Follow the [deletion recovery protocol](scaffolding-and-architecture.md#deletion-and-recovery) for changes involving originals or indexes.
- Preserve the filename, file ID, and available page or sheet with each browser result. Number the returned sources in the same order used for the provider prompt so a citation focuses the matching excerpt. The CLI prints deduplicated filenames.

## Configuration and fixtures

- Document configuration defaults in [.env.example](../.env.example) alongside the code that reads them. Keep provider credentials in the server environment or local `.env`. Use the same embedding model when building and querying an index. See the [implementation notes](implementation-notes.md) when changing models.
- Follow the [web test fixtures](../tests/test_web.py) for isolated API tests. Use `tmp_path` for storage, generate small documents with distinctive content, and substitute predictable embeddings or provider responses when testing the surrounding behavior. Use real extraction and FAISS when those are the behaviors under test.
- For an end-to-end check, use a fresh workspace, the configured local model, and the [evaluator demo](acceptance-criteria.md#verify-one-answer). Identify any simulated provider response in the handoff so the reviewer can reproduce the same check.
