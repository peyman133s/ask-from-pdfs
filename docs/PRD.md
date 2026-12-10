# Ask from Files product requirements

## User goal

A student or researcher with a collection of documents wants to find a fact and check it against the original passage. Ask from Files gives one user a local library, control over which files are searchable, and a source excerpt for each retrieved passage.

## Browser workflow

1. Upload documents, spreadsheets, or images. The [functional requirements](requirements.md) list supported extensions, file and batch limits, and extraction limits.
2. Assign one category per file. Files without a selection start in **Uncategorized**. Categories can be created during upload or from the library.
3. Select files and choose **Ingest selected**. Track progress in the library and retry failures after fixing the cause.
4. Ask a question across all ready files or within one category. Use numbered citations to inspect excerpts, including a PDF page or spreadsheet sheet when available.
5. To remove material from the library, delete a file or a selection and confirm. Cancellation keeps the files available. Files undergoing ingestion become eligible for deletion when the job finishes.

## PDF CLI workflow

A terminal user places text PDFs in a folder, runs `scripts/local index`, then uses `scripts/local ask` with a question. The answer lists the contributing PDF filenames. Rebuild the folder index when the input collection changes. Browser uploads belong to the separate browser workspace.

## Success criteria

- Users can tell which files are uploaded, ingesting, ready, or failed, and can act on an ingestion error.
- Category changes affect the next question without re-ingestion. Uploaded, ingesting, and failed files stay outside retrieval.
- The workspace retains files, categories, and ready indexes across server restarts.
- For the [one-page PDF demo](acceptance-criteria.md#verify-one-answer), the evaluator can verify the returned fact against the filename, page number, and sentence in the original.
- After confirmed deletion, the removed files disappear from the library and from sources for subsequent questions. Other ready files remain searchable.
- The CLI indexes text PDFs from a folder and prints an answer with source filenames.

Extraction, OCR, indexing, and retrieval run locally. AvalAI generates answers from the question and retrieved excerpts. See the [requirements](requirements.md), [acceptance walkthrough](acceptance-criteria.md), and [scope boundaries](out-of-scope.md).
