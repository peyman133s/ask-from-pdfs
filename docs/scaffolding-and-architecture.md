# Architecture

## Repository map

| Location | Responsibility |
|---|---|
| [web/src/](../web/src/) | React library, upload dialog, question view, and typed HTTP client |
| [src/web.py](../src/web.py) and [src/workspace.py](../src/workspace.py) | FastAPI routes, ingestion worker, SQLite library, file storage, and scoped retrieval |
| [src/extract.py](../src/extract.py) | Browser document extraction and OCR, with page and sheet locations |
| [scripts/local](../scripts/local) and [src/cli.py](../src/cli.py) | CLI setup and commands for a folder of text PDFs |
| [src/](../src/) | Shared chunking, local embeddings, FAISS storage, and AvalAI generation modules |
| [models/](../models/), [tests/](../tests/), and [.env.example](../.env.example) | Bundled embedding model, behavior checks, and configuration defaults |

## Browser workspace

The React and TypeScript UI in `web/` uses a same-origin FastAPI API in `src/web.py`. Vite builds the browser assets into `web/dist/`, which FastAPI serves at startup. The local development proxy forwards `/api` to port 8000.

The web workspace uses one server process and one ingestion worker per `WORKSPACE_DIR` (default `data/workspace/`). SQLite stores file records, categories, and status in `library.sqlite3`. Uploaded originals live in `originals/` under generated IDs, and each ready file has a FAISS index and chunk metadata under `indexes/<file_id>/`.

## Ingestion and retrieval

```mermaid
flowchart TD
    subgraph Local["Local workspace"]
        Upload["Upload PDF"] --> Store["Original on disk + SQLite row"]
        Store -->|Ingest selected| Extract["Extract page text or run OCR"]
        Extract --> Embed["Chunk each page and embed locally"]
        Embed --> Index["Publish per-file FAISS index and chunk metadata"]
        Index --> Ready["Mark file ready in SQLite"]
        Ask["Question + category"] --> Search["Embed question and search ready files in scope"]
        Ready --> Search
        Search --> Sources["Rank excerpts and number the sources"]
        View["Answer with numbered citations and source excerpts"]
        Sources --> View
    end
    Sources -->|"Question, excerpts, filenames, locations"| AvalAI["AvalAI answer generation"]
    AvalAI -->|"Answer text"| View
```

1. Uploading stores the original and creates an **Uploaded** record. Explicit ingestion claims eligible files and marks them **Ingesting**.
2. The worker extracts text and source locations, then splits the text into overlapping character windows and generates local sentence-transformer embeddings.
3. The worker builds the file index in a staging directory, publishes it, and marks the file **Ready**. Failures store a message and mark the file **Failed**. Retry claims the file again. On startup, the API marks interrupted jobs as failed and clears stale index staging directories.
4. A question selects ready files in the requested scope and embeds the query once. The backend merges per-file FAISS results by squared L2 distance and takes the closest `TOP_K` chunks. Category assignment changes the search scope immediately because the API reads categories from SQLite at query time.
5. AvalAI receives the question and numbered excerpts, including filenames and available locations. The API returns the generated answer and those excerpts. Extraction, OCR, embeddings, and retrieval run locally.

## Deletion and recovery

Both deletion routes use the same workspace operation. It checks the entire selection under the index lock and a SQLite write transaction. A missing file returns HTTP 404. Any ingesting file returns HTTP 409 and the selection stays intact.

For eligible files, the workspace moves each original and any index into `.deleting/<file_id>/`, deletes the database rows, commits, then purges the staged files. A staging failure rolls back the rows and restores files already moved. At startup, SQLite determines how to recover each interrupted deletion. If the row exists, restore its staged files. If the row is gone, finish purging them. Subsequent queries select only ready rows still in the database.

## HTTP API

| Method and path | Request and result |
|---|---|
| `GET /api/categories` | List categories, including **Uncategorized**. |
| `POST /api/categories` | Accept a JSON `name` and return its category ID and name. |
| `GET /api/files` | List uploaded file records with category, ingestion status, and error details. |
| `POST /api/files` | Accept multipart `files` and optional repeated `category_ids` in matching order. Return the uploaded records. |
| `PATCH /api/files/{file_id}` | Accept a JSON `category_id` and return the updated file record. |
| `DELETE /api/files/{file_id}` | Delete one file and return HTTP 200 with `{"id": "…"}`. |
| `POST /api/files/delete` | Accept `{"file_ids": ["…"]}` with 1–20 IDs. Delete the selection together and return HTTP 200 with the distinct deleted IDs in `file_ids`. The UI uses this route for both row and selection actions. |
| `POST /api/ingest` | Accept JSON `file_ids` and return the IDs queued for ingestion with HTTP 202. |
| `POST /api/ask` | Accept JSON `question` and optional `category_id`. Return `answer` and numbered `sources`, each with a file ID, filename, location when available, and excerpt. An omitted or null category searches all ready files. |

The running server exposes interactive API documentation at [`/docs`](http://127.0.0.1:8000/docs).

## PDF CLI

The CLI reads text PDFs from `PDF_DIR` (default `data/pdfs/`) and writes its FAISS index and chunk metadata to `INDEX_DIR` (default `data/index/`). The CLI and browser use separate corpora and share the chunking, embedding, FAISS, and AvalAI generation code. See the [README](../README.md#pdf-command-line-workflow) for setup and commands.
