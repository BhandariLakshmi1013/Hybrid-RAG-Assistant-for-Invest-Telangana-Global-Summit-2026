# Hybrid RAG Assistant (BM25 + FAISS) with Gemini and Streamlit

Question answering over the **Invest Telangana Global Summit 2026 Report**. Answers come only from
the document, using keyword search and meaning-based search together.

| Piece | Implementation |
|---|---|
| **Ingestion** | File → **fixed-size chunks** (`CharacterTextSplitter`, `separator=""`) → Gemini embeddings → FAISS; chunks also saved as JSON for BM25 |
| **Retrieval** | **Hybrid**: `BM25Retriever` (keywords) + FAISS retriever (meaning), fused by LangChain `EnsembleRetriever` |
| **Generation** | Gemini (`gemini-3.5-flash-lite`) through an LCEL chain (`prompt \| llm \| parser`), answering only from the retrieved context |
| **Frontend** | Streamlit chat app: ingest documents, tune retrieval, ask questions |
| **Quality** | Input validation, typed exceptions, no hard-coded secrets, integrity-checked index, offline tests |

> **Why hybrid?** BM25 is strong on exact names and numbers such as "AdaniConneX" or "₹9.7 lakh crore".
> Vector search understands meaning when the question is worded differently from the report.
> Using both finds more of the right passages than either one alone.

## Architecture

```
 INGESTION                                    QUERY
 file (PDF / DOCX / TXT / MD)                 question
        │                                        │
        ▼                                        ▼
 validate type, size, content            validate length, clean text
        │                                        │
        ▼                                        ▼
 fixed-size chunks                       optional keyword rewriting
        │                                        │
        ├─► Gemini embeddings ─► FAISS           ▼
        ├─► chunks.json                    EnsembleRetriever
        └─► manifest.json (SHA-256)          ├─ BM25Retriever
                                             └─ FAISS retriever
                                                      │ top-K chunks
                                                      ▼
                                       prompt with <context> ─► Gemini
                                                      ▼
                                                   answer
```

## Project layout

```
Hybrid-RAG-Assistant-for-Invest-Telangana-Global-Summit-2026/
├── app.py                  # Streamlit frontend
├── ingest.py               # CLI: index the sample report
├── query.py                # CLI: ask one question
├── requirements.txt
├── .env.example            # copy to .env and add your key
├── src/hybrid_rag/
│   ├── config.py           # validated settings, API key from environment
│   ├── data_loader.py      # download, upload validation, document loaders
│   ├── ingestion.py        # fixed-size chunking and ingest helpers
│   ├── index_store.py      # FAISS + chunks index with integrity check
│   ├── retrieval.py        # hybrid retriever, rewriting, answer chain
│   ├── models.py           # Gemini chat and embedding factories
│   └── exceptions.py       # typed exceptions
├── data/                   # the summit report PDF
├── index_store/            # created on first ingest (git-ignored)
├── tests/                  # offline tests (no API key needed)
├── docs/ARCHITECTURE.md
└── examples/sample_questions.md
```

## Setup

**Requirements:** Python 3.10+ and a free Gemini API key.

1. **Get an API key** at https://aistudio.google.com/apikey

2. **Clone and install**

   ```powershell
   git clone https://github.com/BhandariLakshmi1013/Hybrid-RAG-Assistant-for-Invest-Telangana-Global-Summit-2026.git
   cd Hybrid-RAG-Assistant-for-Invest-Telangana-Global-Summit-2026
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. **Configure**

   ```powershell
   Copy-Item .env.example .env
   # open .env and set GOOGLE_API_KEY=your-key
   ```

4. **Build the index** (once; the PDF is already in `data/`)

   ```powershell
   python ingest.py
   ```

5. **Run**

   ```powershell
   streamlit run app.py
   ```

   Open http://localhost:8501 and ask a question. The sidebar button **Index summit report (sample)**
   does step 4 from the app.

## Using it

### Streamlit app

- Type a question in the chat box. The answer is generated only from the indexed documents.
- Answers are plain by default. Ask "cite your sources" or "which page says this?", or tick
  **Always show sources**, to see the page and text of every chunk used.
- **Ingest documents:** upload PDF, DOCX, TXT or MD files, set the chunk size and overlap, press **Ingest**.
- **Indexed documents:** counts, delete a document, reload the index from disk.
- **Hybrid retrieval:** Top-K, BM25 `k1`/`b`, optional Gemini keyword rewriting, BM25-vs-vector weight.
- Empty or over-long questions (over 500 characters) show a clear message instead of an error.
- If the report does not contain the answer, the assistant says it could not find it.

### Command line

```powershell
python ingest.py
python query.py "What is the total investment announced at the summit?"
python query.py "Which sector led?" --sources --top-k 3
```

More questions to try are in `examples/sample_questions.md`.

## How fixed chunking works

1. Pages or paragraphs are loaded with the matching LangChain loader.
2. `CharacterTextSplitter(separator="", chunk_size, chunk_overlap)` cuts the text into windows of at most
   `chunk_size` characters. Each window repeats the last `chunk_overlap` characters of the previous one,
   so a sentence at a boundary is not lost.
3. Every chunk keeps its source name and page, and gets a sequential `chunk_id`.

## Persistence

Everything is stored in `index_store/`:

| File | Role |
|---|---|
| `index.faiss` | FAISS vector index |
| `index.pkl` | FAISS document store (pickle), loaded only after its checksum matches |
| `chunks.json` | Chunk text and metadata, used to rebuild BM25 at start-up (plain JSON) |
| `manifest.json` | SHA-256 of the three files above |

To start fresh, delete `index_store/` and ingest again.

## Configuration

Values come from `.env` (defaults shown):

| Variable | Default | Notes |
|---|---|---|
| `GOOGLE_API_KEY` | – | required |
| `CHAT_MODEL` | `gemini-3.5-flash-lite` | overrides the code default if set |
| `EMBEDDING_MODEL` | `gemini-embedding-001` | changing it needs a re-ingest |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `500` / `50` | overlap must be smaller than size |
| `TOP_K` | `5` | chunks per retriever |
| `BM25_WEIGHT` | `0.5` | vector weight = 1 − BM25 weight |

**Tuning tips:** raise the BM25 weight when exact names and numbers matter most, and lower it when
questions are worded differently from the report. Smaller chunks match more precisely; larger chunks
carry more context. Changing chunk settings applies to documents ingested afterwards.

## Security and error handling

- The API key is read only from the environment or Streamlit secrets. `.env` is git-ignored and
  `.env.example` holds a placeholder.
- Downloads are limited to GitHub over https, with a size cap and a PDF header check.
- Uploads: file-type allow-list, 20 MB limit, content checks, sanitised names, temporary files deleted.
- FAISS metadata is a pickle, so every index file is checked against a SHA-256 manifest before loading.
- Prompts treat the retrieved text and the question as data, and tell the model to ignore instructions in them.
- Questions are length-limited and cleaned of control characters.
- Typed exceptions (`IngestionError`, `RetrievalError`, `InvalidQueryError`, and others) give short messages
  in the UI; technical details go to the logs only.

## Tests

```powershell
pytest
```

The tests use fake models, so no API key is needed. They cover chunking, hybrid retrieval, adding,
replacing, removing and tampering with the index, input validation, upload checks and an app smoke test.

## Troubleshooting

| Problem | Fix |
|---|---|
| `GOOGLE_API_KEY is not set` | Create `.env` from `.env.example`; no spaces around `=` |
| `404 … model … no longer available` | Set `CHAT_MODEL=gemini-3.5-flash-lite` or remove any old `CHAT_MODEL` line in `.env`, then restart Streamlit |
| "Index not found" / "incompatible" | Delete `index_store/` and ingest again |
| `429` / quota | Free-tier limit; wait a minute and retry |
| "language model request failed" | Read the Streamlit terminal for the full error |
| `faiss … AVX2` message | Harmless; FAISS falls back to the standard build |

## Extending

- **Reranking:** add a cross-encoder or LLM rerank step after the `EnsembleRetriever`.
- **Other chunking:** swap `CharacterTextSplitter` for a recursive splitter to cut at paragraph and sentence boundaries.
- **Other vector stores:** replace FAISS with Chroma in `index_store.py` and `retrieval.py`.
