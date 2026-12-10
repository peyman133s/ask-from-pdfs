# Acceptance criteria

## Verify one answer

1. Write **The astronomy club meets in Room 214 on Thursdays.** in a blank document. Export it as a one-page PDF named `club-schedule.pdf`. Check that you can select the sentence on page 1.
2. Follow the [browser setup](../README.md#run-ask-from-files). Upload and ingestion work without an AvalAI key. To verify the generated answer in step 4, set `AVALAI_API_KEY` and an available `LLM_MODEL` in the server's environment or local `.env` before launch. Restart the server if you change these settings.
3. In **File Library**, choose **Upload files**, add the PDF, create a fresh category called **Club demo**, and select it for the file. Choose **Upload 1 file**. Select the uploaded row and choose **Ingest selected**. Wait for **Ready**.
4. Open **Ask a Question**, choose **Club demo**, and ask **Which room does the astronomy club meet in on Thursdays?** The expected fact is **Room 214**. Select citation **[1]** and compare the focused entry under **Sources** with the PDF. It should show `club-schedule.pdf`, `Page 1`, and the sentence from step 1. Answer wording may vary.

## Browser walkthrough

Use the [browser setup](../README.md#run-ask-from-files), a configured AvalAI key, and small test documents with distinctive facts.

| Step | Expected result |
|---|---|
| Create a category, upload two files, and assign one to it. | Both rows show **Uploaded**. The other file shows **Uncategorized**. Category and status filters show the matching rows. |
| Select both files and choose **Ingest selected**. | Eligible files are queued. The library updates to **Ready** when indexing completes. |
| Open **Ask a Question** and select the new category. Ask for a fact from its file and open a numbered citation. | The answer is grounded in the selected file. The source shows the filename, excerpt, and page or sheet when available. |
| Move the ready file to a different category and ask again in the original scope. | The original category has no ready files. The moved file is searchable in the destination category without re-ingestion. |
| Upload a corrupt XLSX file and try to ingest it alongside a valid file. | The corrupt file shows **Failed** with a reason and a **Retry** action. The valid file can still become **Ready**. |
| In a disposable workspace, start with an OCR tool unavailable and ingest a scanned PDF. Make the tool available and retry. | The initial failure identifies the missing executable. After restarting with the corrected configuration, retry can bring the file to **Ready**. |
| Restart the backend after indexing. | Files, categories, and ready indexes persist. Work interrupted mid-ingestion is reported as failed and can be retried. |

Also verify upload and ingestion with one file of each supported extension, including both text and scanned PDFs. Try an empty file, an unsupported extension, and a file over 50 MiB to verify upload validation.

### Delete files and check subsequent searches

In a disposable workspace, use the demo PDF and two more one-page text PDFs in the same category, each with a distinct filename and one sentence. Ingest all three and wait for **Ready**.

| Action | What to verify |
|---|---|
| Choose **Delete** on the demo PDF and cancel the confirmation. | All three rows remain. Ask the demo question again and check that its source still appears. |
| Repeat the single-file deletion and confirm. | The demo row disappears. Submit a fresh question about a remaining file. Its answer has a source, and none of the new source entries names `club-schedule.pdf`. |
| Upload the demo PDF again, ingest it, and select the other two files. Choose **Delete selected** and confirm. | Only the demo PDF remains in the category. Ask the demo question again and check that every source names the demo PDF. |
| Delete the last ready file in the category. | **Ask a Question** shows zero ready files for that category and disables question entry. |

## PDF CLI smoke test

1. Follow the [CLI setup](../README.md#pdf-command-line-workflow) and place a text PDF with a known fact in `data/pdfs/`.
2. Run `scripts/local index`. Confirm that it reports the number of chunks indexed.
3. Run `scripts/local ask "What does the document say about the known fact?"`. Confirm that the answer cites the source PDF filename.
4. Point `PDF_DIR` at an empty directory and run the index command. Confirm that it exits with a useful message.
