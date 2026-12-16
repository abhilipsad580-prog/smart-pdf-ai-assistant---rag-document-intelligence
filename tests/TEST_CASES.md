# Manual Test Cases — Smart PDF AI Assistant

This document records the known manual checks for the Smart PDF AI Assistant. Results below reflect the tests reported during project development. Items marked **Pending** still need to be run and recorded before calling the test plan complete.

## Test environment

- Application: Smart PDF AI Assistant — RAG Document Intelligence
- Frontend: React / TypeScript / Vite
- Backend: Node.js / Express / TypeScript
- AI provider: Google Gemini API
- Test style: Manual functional testing

## Test cases

| ID | Test scenario | Steps / test data | Expected result | Recorded result | Status |
|---|---|---|---|---|---|
| TC-01 | Production build | Run `npm.cmd run build` from the project root on Windows. | Build completes and produces the frontend assets. | Build completed successfully; Vite transformed 1668 modules and generated `dist/` assets. A non-fatal Vite config warning about `__dirname` was displayed. | Passed |
| TC-02 | Load sample PDF | Use the application's sample-document action. | Sample PDF is processed and appears in the document list. | Sample document loaded during testing; an observed run reported 3 pages and 6 chunks. | Passed |
| TC-03 | Extract PDF text and pages | Process the sample PDF and inspect extracted document information. | Text is extracted and associated with the correct 1-based page numbers. | Sample document processing completed and page-based retrieval was available. | Passed |
| TC-04 | Ask a question with a known answer | Ask: “What is the battery usable capacity?” using `Smart_PDF_AI_Demo_Whitepaper.pdf`. | Answer is grounded in the PDF and includes a page citation. | Assistant returned 24 kWh with a page citation. | Passed |
| TC-05 | Show retrieved sources | Ask a question that matches document content. | Relevant source passages/pages are shown with the answer. | Sources were displayed; one observed answer showed 5 sources. | Passed |
| TC-06 | Generate document summary | Request a summary of the sample PDF. | Summary is generated from document content. | Summary completed successfully after a temporary Gemini 503 response. | Passed |
| TC-07 | Decline unsupported questions | Ask for installation cost, actual measured savings, or number of homes powered when these facts are absent from the demo PDF. | Assistant clearly states that the document does not provide the requested information rather than inventing an answer. | Assistant declined and identified the missing information. | Passed |                                                         | TC-08 | Upload a user-provided PDF | Upload `JD - APS.pdf` and ask a question about its contents. | PDF is accepted, processed, listed, and searchable, with a correct answer and page citation. | Uploaded successfully; 2 pages processed into 5 chunks. Correct answer returned for the EWAC Alloys Application Specialist role, with citation `[JD - APS.pdf, page 1]` and 5 retrieved sources. | Passed |
| TC-09 | Multiple PDF documents | Upload two PDFs and ask questions that distinguish their contents. | Retrieval uses the intended document(s) and does not mix unrelated content. | Both `Smart_PDF_AI_Demo_Whitepaper.pdf` and `JD - APS.pdf` were available. Questions about the documents returned relevant answers with document-specific page citations. | Passed |
| TC-10 | Chat history | Ask multiple questions in the same active session and inspect the conversation history. | Previous messages and answers remain accessible in the active session. | Both previous questions and their answers remained visible in the chat, including document-specific answers and page citations for `JD - APS.pdf` and `Smart_PDF_AI_Demo_Whitepaper.pdf`. | Passed |
| TC-11 | Delete document and reset session | Delete a document, then test session reset. | Deleted/reset data is no longer available in the session. | `JD - APS.pdf` was successfully deleted. Reset then cleared the remaining uploaded document, vectorized chunks, and conversation history. The document list and chat history were empty afterward. | Passed |
| TC-12 | Error handling and secret protection | Test an invalid upload and review server responses/logging for exposed credentials or stack traces. | Errors are handled safely; secrets and sensitive details are not exposed. | Security-related error sanitization changes were made, but a complete end-to-end verification is still required. | Pending |
| TC-13 | Retry after temporary AI provider failure | Trigger or observe a temporary provider failure and retry the request. | The user receives a clear failure message and can retry; successful retry completes normally. | A temporary Gemini 503 occurred during summary generation; the summary later completed. Dedicated retry behavior was not fully verified. | Partially verified |
| TC-14 | Session separation | Use two different session IDs and verify documents/history do not leak between sessions. | Each session sees only its own documents and chat history. | Separate browser windows were tested. Incognito remained empty while the original Chrome session contained the sample PDF and chat activity. Actual session IDs were not independently verified. | Partially verified

## Test summary

- **Passed:** TC-01 through TC-11
- **Partially verified:** TC-12, TC-13 and TC-14
- **Pending:** None

These counts describe the recorded checks in this document, not an automated test-suite result.
## Before release

1. Run every pending test and update the result/status column with the actual outcome.
2. Verify that `.env` is excluded from Git and that no API key appears in committed files.
3. Test with more than one PDF and more than one session.
4. Check behavior with large, scanned, password-protected, and invalid PDFs.
5. Review error responses and server logs for accidental exposure of sensitive information.
6. Re-run the production build after the final code changes.

## Notes

- Test document used for factual Q&A: `Smart_PDF_AI_Demo_Whitepaper.pdf`.
- Known verified factual answer: Sunvale's battery usable capacity is 24 kWh.
- The assistant correctly declined to provide installation cost, measured savings, or homes powered because those facts were not stated in the demo document.
- Do not mark a pending test as passed until it has actually been run.
