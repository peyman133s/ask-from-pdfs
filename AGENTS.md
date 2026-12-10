# Working on Ask from Files

These instructions apply throughout the repository. Start with the [README](README.md#run-ask-from-files) for installation and the [PRD](docs/PRD.md) for user-visible behavior.

## Find the entry point

| Area | Start here | Data it owns |
|---|---|---|
| Browser | [React shell](web/src/main.tsx) → [typed API client](web/src/api.ts) → [FastAPI routes](src/web.py) → [workspace](src/workspace.py) | `WORKSPACE_DIR` (default `data/workspace/`) contains SQLite metadata, uploaded originals, and per-file indexes. Run one backend process per workspace. |
| PDF CLI | [Local helper](scripts/local) → [CLI commands](src/cli.py) | The CLI reads `PDF_DIR` (default `data/pdfs/`) and builds a single index in `INDEX_DIR` (default `data/index/`). |

Both entry points use the chunker, embedder, vector store, and answer generator. Check both callers when changing a shared module. The [architecture guide](docs/scaffolding-and-architecture.md) describes the data flow and HTTP contract.

## Verify a change

After browser setup, run these commands from the repository root. The first installs the test dependencies in the web environment.

```sh
.venv/web/bin/python -m pip install pytest httpx
.venv/web/bin/python -m pytest tests/
npm --prefix web run build
```

Use a temporary workspace and synthetic documents for manual checks. Pick the relevant [acceptance scenario](docs/acceptance-criteria.md) and report the checks you ran, including whether answer generation used a live provider.

For implementation and review, follow the [task workflow](docs/task-workflow.md) and the [contributor guidelines](docs/guidelines.md).
