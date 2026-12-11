# Smart PDF AI Assistant — RAG Document Intelligence

A full-stack PDF question-answering application that uses Retrieval-Augmented Generation (RAG) to answer questions from uploaded PDF documents. It retrieves relevant document content before generating an answer and displays page-number citations so users can verify the source.

## Key features

- Upload PDF documents and extract their text page by page.
- Split extracted text into smaller chunks for retrieval.
- Generate embeddings and retrieve relevant chunks using semantic similarity.
- Ask questions about the uploaded document and receive grounded answers.
- Display source references with 1-based PDF page numbers.
- Generate document summaries.
- Decline to answer when the uploaded document does not contain enough evidence.
- Keep document and chat operations scoped to a session.
- Provide API endpoints for document upload, listing, deletion, chat, history, and session reset.

## Technology stack

- **Frontend:** React, TypeScript, Vite
- **Backend:** Node.js, Express, TypeScript
- **AI services:** Google Gemini API for embeddings and answer generation
- **Retrieval:** Vector embeddings and cosine-similarity ranking
- **PDF processing:** Server-side PDF text extraction

> Exact package versions are defined in `package.json` and the lockfile.

## How the RAG workflow works

1. The user uploads a PDF.
2. The server extracts text while preserving page numbers.
3. The text is divided into overlapping chunks.
4. The application creates embeddings for the chunks.
5. A user asks a question.
6. The question is embedded and compared with document chunks.
7. The most relevant chunks are supplied to the answer-generation model.
8. The response includes page citations, or the assistant declines when the document does not support an answer.

## Project structure

```text
.
├── server.ts
├── server/
│   ├── pdfExtractor.ts
│   ├── ragEngine.ts
│   ├── security.ts
│   ├── sessionStore.ts
│   └── types.ts
├── src/
├── tests/
│   └── TEST_CASES.md
├── README.md
└── DEMO_SCRIPT.md
```

Some files or folders may differ slightly as the project evolves.

## Requirements

- Node.js and npm
- A Google Gemini API key
- Git (optional, for cloning and version control)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/abhilipsad580-prog/smart-pdf-ai-assistant---rag-document-intelligence.git
   ```

2. Open the project folder:

   ```bash
   cd smart-pdf-ai-assistant---rag-document-intelligence
   ```

3. Install dependencies. On Windows PowerShell, use:

   ```powershell
   npm.cmd install --legacy-peer-deps
   ```

   On other terminals, use:

   ```bash
   npm install
   ```

4. Create a `.env` file in the project root and add your Gemini API key:

   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

   Keep the real key private. Do not commit `.env` or paste the key into source code, screenshots, or public documentation.

## Run locally

Start the development server:

```powershell
npm.cmd run dev
```

Or, in a standard terminal:

```bash
npm run dev
```

Open the local URL printed in the terminal (the project has previously been run at `http://localhost:3000`).

## Production build

```powershell
npm.cmd run build
```

Or:

```bash
npm run build
```

A successful build creates the production frontend assets in `dist/`. Do not commit generated build output unless the repository specifically requires it.

## API overview

The backend includes these routes:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/documents/upload` | Upload and process a PDF |
| POST | `/api/documents/sample` | Load the built-in sample document |
| GET | `/api/documents/list` | List session documents |
| DELETE | `/api/documents/:id` | Delete a document |
| POST | `/api/chat/ask` | Ask a question using retrieved document content |
| GET | `/api/chat/history` | Retrieve session chat history |
| POST | `/api/session/reset` | Reset session data |

The application uses the `x-session-id` request header to identify a session; the backend has a default session fallback.

## Grounding and limitations

- Answers depend on the content successfully extracted from the uploaded PDF.
- Page citations identify the source page used for the answer; users should open that page to verify important information.
- Scanned PDFs or documents with unusual layouts may not extract perfectly.
- The model may be temporarily unavailable or rate-limited. Retry after a short wait if an AI request fails.
- The assistant should not invent missing facts such as costs, savings, or other figures that are not present in the document.

## Security notes

- Store API credentials in environment variables.
- Never commit `.env` files or expose API keys.
- Keep dependencies updated and review error handling before production deployment.
- This project is a prototype and should receive security, privacy, load, and deployment reviews before handling sensitive documents or production workloads.

## Testing

See [`tests/TEST_CASES.md`](tests/TEST_CASES.md) for the manual test checklist, observed results, and remaining tests.

## Demo

A demo walkthrough outline is maintained in [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md), if that file is included in the repository.

## Repository

[GitHub repository](https://github.com/abhilipsad580-prog/smart-pdf-ai-assistant---rag-document-intelligence)

## Screenshots

The following screenshots demonstrate the main application workflows.

### 1. PDF Upload and Processing

![PDF Upload and Processing](screenshots/screenshots/pdf-upload-processing.png)

### 2. Document Summary

![Document Summary](screenshots/screenshots/document-summary.png)

### 3. Question Answering with Page Citations

![Question Answering with Page Citations](screenshots/screenshots/qa-page-citation.png)

### 4. Retrieved Source Passages

![Retrieved Sources](screenshots/screenshots/retrieved-sources.png)

