# Hybrid RAG Assistant – Invest Telangana Global Summit 2026

Ask questions about the **Invest Telangana Global Summit 2026 Report** and get answers that come
only from the document. Retrieval mixes keyword search (BM25) with meaning-based search (FAISS)
using LangChain's `EnsembleRetriever`, and Gemini writes the final answer.

| Part | Implementation |
|---|---|
| Ingestion | File → **fixed-size chunks** (`CharacterTextSplitter`, `separator=""`) → Gemini embeddings → FAISS; chunks also saved as JSON for BM25 |
| Retrieval | **Hybrid**: `BM25Retriever` + FAISS retriever fused by `EnsembleRetriever` (reciprocal-rank fusion) |
| Generation | Gemini (`gemini-3.5-flash-lite`) through an LCEL chain (`prompt \| llm \| parser`) |
| Frontend | Streamlit chat app with a sidebar for ingestion and retrieval settings |
| Quality | Input validation, typed errors, no hard-coded secrets, integrity-checked index, offline tests |

> **Why hybrid?** BM25 is good at exact names and numbers such as "AdaniConneX" or "₹9.7 lakh crore".
> Vector search is good when the question uses different words from the report. Using both finds
> more of the right passages than either one alone.

## Architecture

```
 INGESTION                                          QUERY
 file (PDF / DOCX / TXT / MD)                       question
   │ validate type, size, content                     │ validate (length, control characters)
   ▼                                                  ▼
 load → fixed-size chunks                           optional keyword rewriting (Gemini)
   │   (size + overlap, by characters)                │
   ├─► Gemini embeddings ─► FAISS index               ▼
   ├─► chunks.json (plain JSON)                     EnsembleRetriever
   └─► manifest.json (SHA-256 of each file)           ├─ BM25Retriever   (keywords)
                                                      └─ FAISS retriever (meaning)
                                                              │ top-K chunks
                                                              ▼
                                                    prompt with <context> ─► Gemini ─► answer
```

## Quick start (Windows PowerShell)

```powershell
git clone https://github.com/BhandariLakshmi1013/Hybrid-RAG-Assistant-for-Invest-Telangana-Global-Summit-2026.git
cd Hybrid-RAG-Assistant-for-Invest-Telangana-Global-Summit-2026
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env       # open .env and set GOOGLE_API_KEY
streamlit run app.py
```

1. Get a free key at https://aistudio.google.com/apikey and put it in `.env`.
2. In the app's sidebar click **📄 Index summit report (sample)**. The PDF is already in `data/`.
3. Ask a question in the chat box. More ideas are in `examples/sample_questions.md`.

Command-line alternative (build the index, then ask):

```powershell
python ingest.py
python query.py "What is the total investment announced at the summit?"
```

## Using the app

- **Ingest documents:** upload PDF, DOCX, TXT or MD files, choose the chunk size and overlap, press **Ingest**.
- **Indexed documents:** shows counts, lets you delete a document or reload the index from disk.
- **Hybrid retrieval:** Top-K, BM25 `k1`/`b`, optional Gemini keyword rewriting, and the BM25-vs-vector weight.
- **Sources:** answers are plain by default. Ask "cite your sources" or "which page says this?", or tick
  **Always show sources**, to see the chunks that were used.
- Empty questions, or ones over 500 characters, get a clear message instead of an error.
- If the report does not contain the answer, the assistant says it could not find it.

## How fixed chunking works

1. Pages or paragraphs are loaded with the matching LangChain loader.
2. `CharacterTextSplitter(separator="", chunk_size, chunk_overlap)` cuts the text into windows of at
   most `chunk_size` characters. Each window repeats the last `chunk_overlap` characters of the previous
   one, so a sentence at a boundary is not lost.
3. Each chunk keeps its source name and page, and gets a sequential `chunk_id`.

Changing the chunk settings only affects documents ingested afterwards; re-ingest to apply them to existing ones.

## What is stored in `index_store/`

| File | Purpose |
|---|---|
| `index.faiss` | the vector index |
| `index.pkl` | FAISS's document store (pickle), loaded only after its checksum matches |
| `chunks.json` | chunk text and metadata, used to rebuild BM25 at start-up (plain JSON) |
| `manifest.json` | SHA-256 of the three files above |

To start fresh, delete `index_store/` and ingest again.

## Project layout

```
app.py  ingest.py  query.py
src/hybrid_rag/   config · data_loader · ingestion · index_store · retrieval · models · exceptions
data/             the summit report PDF
docs/             ARCHITECTURE.md
examples/         sample_questions.md
tests/            offline tests (no API key needed)
```

## Configuration (`.env`)

| Variable | Default | Notes |
|---|---|---|
| `GOOGLE_API_KEY` | – | required |
| `CHAT_MODEL` | `gemini-3.5-flash-lite` | overrides the code default if set |
| `EMBEDDING_MODEL` | `gemini-embedding-001` | changing it needs a re-ingest |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | 500 / 50 | overlap must be smaller than size |
| `TOP_K` | 5 | chunks per retriever |
| `BM25_WEIGHT` | 0.5 | vector weight = 1 − BM25 weight |

**Tuning tips:** raise the BM25 weight when exact names and numbers matter most, and lower it when
questions are worded differently from the report. Smaller chunks give more precise matches; larger
chunks give more context per match.

## Security and error handling

- The API key is read only from the environment or Streamlit secrets; `.env` is git-ignored.
- Downloads are limited to GitHub over https, with a size cap and a PDF header check.
- Uploads: file-type allow-list, 20 MB limit, content checks, sanitised names, temporary files deleted.
- FAISS metadata is a pickle, so every index file is checked against a SHA-256 manifest before loading.
- Prompts treat the context and the question as untrusted data; questions are length-limited and cleaned.
- Typed exceptions give short UI messages; technical details go to the logs only.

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
| `404 … model … no longer available` | Set `CHAT_MODEL=gemini-3.5-flash-lite` or remove any old `CHAT_MODEL` line in `.env`; restart Streamlit |
| "Index not found" / "incompatible" | Delete `index_store/` and ingest again |
| `429` / quota | Free-tier limit; wait a minute and retry |
| "language model request failed" | Read the Streamlit terminal for the full error |
| `faiss … AVX2` message | Harmless; FAISS falls back to the standard build |

## Possible extensions

- Add a reranking step (cross-encoder or LLM) after the `EnsembleRetriever`.
- Swap `CharacterTextSplitter` for a recursive splitter to cut on paragraph and sentence boundaries.
- Replace FAISS with another vector store such as Chroma.