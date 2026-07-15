# Marginalia — AI Document Search (RAG Chatbot)

Chat with your PDFs. Upload documents, ask questions, get answers grounded in
the actual text — with the source passages shown alongside every answer.

**Stack:** React (Vite) · FastAPI · LangChain · OpenAI · FAISS

```
rag-chatbot/
├── backend/
│   ├── main.py            FastAPI app: /upload, /chat, /documents
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── App.jsx
    │   ├── App.css
    │   └── components/
    │       ├── FileUpload.jsx
    │       └── ChatWindow.jsx
    ├── index.html
    ├── package.json
    └── vite.config.js
```

## How it works

1. **Upload** — PDFs are parsed page by page (`PyPDFLoader`), split into
   ~1000-character chunks with 150-character overlap, embedded with
   OpenAI's `text-embedding-3-small`, and stored in a local FAISS index.
2. **Ask** — your question is embedded and matched against the top-k most
   similar chunks (default 4). Those chunks + your question go to
   `gpt-4o-mini` via a `RetrievalQA` chain, which answers using only that
   context.
3. **Cite** — every answer returns the source chunks it was built from
   (filename, page number, snippet), shown as highlighted excerpt cards
   in the UI.

The FAISS index is a single in-memory store shared across all uploaded
documents in this MVP — good for a demo or single-user tool. For multiple
users/sessions you'd key the index by session/user id and persist it
per-user instead of in one global `_state` dict.

## Running it locally

### 1. Backend

```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # then paste in your OPENAI_API_KEY
uvicorn main:app --reload --port 8000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 — the Vite dev server proxies `/api/*` to the
backend on port 8000 (see `vite.config.js`), so no CORS headaches locally.

## Next steps / ideas to extend this

- **Auth + per-user sessions** — key the FAISS index and uploads by user id
  instead of one shared global store.
- **Persistent index** — swap FAISS for Pinecone/Weaviate/Chroma if you need
  the index to survive restarts or scale past one machine.
- **Streaming answers** — switch `ChatOpenAI` to streaming and use
  server-sent events so answers appear token-by-token.
- **File types beyond PDF** — add loaders for `.docx`, `.txt`, `.md`, or
  URLs.
- **Chat history in the prompt** — currently each question is independent;
  add conversation memory (e.g. `ConversationalRetrievalChain`) for
  follow-up questions like "what about the second point?"
- **Better chunking** — try semantic or heading-aware chunking instead of
  fixed-size splits for long, structured documents.
