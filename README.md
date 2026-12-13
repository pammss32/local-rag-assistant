# Local RAG Assistant

A fully offline question-answering assistant over your own documents, built with
**Microsoft Foundry Local**, the **RAG** (Retrieval-Augmented Generation) pattern and **SQLite**.
No internet connection or cloud API is needed once the models are downloaded.

Built during the Microsoft Türkiye AI Innovators Internship Program (summer 2026).

*Türkçe açıklama: [README.tr.md](README.tr.md)*

## How it works

```
Question
  │
  ▼
[1] Embedding (Foundry Local, Qwen3-Embedding-0.6B)  → query vector
  │
  ▼
[2] SQLite "chunks" table                           → cosine similarity, top-K chunks
  │
  ▼
[3] Prompt                                          → system rules + context + question
  │
  ▼
[4] Chat model (Foundry Local, Phi-3.5-mini)        → answer with source citation
```

- **Ingestion** – documents are split into ~800-character chunks with 120-character overlap,
  embedded in batches and stored in SQLite as float32 BLOBs.
- **Retrieval** – the query is embedded, compared with every chunk by cosine similarity,
  and the top-K chunks above a minimum score are kept.
- **Generation** – the model must answer only from the retrieved context, cite the source file,
  and reply *"I don't have that information in my documents."* when the context does not contain the answer.
- **Model fallbacks** – if a model alias is unavailable, the client falls back to
  Qwen2.5-1.5B / Qwen2.5-0.5B / Phi-4-mini (chat) or all-MiniLM-L6-v2 (embeddings).
- **Interfaces** – a console chat (`cli.py`) and a Streamlit web UI that shows the retrieved
  sources and their similarity scores.
- **Evaluation** – `evaluate.py` runs a set of answerable and unanswerable test questions
  and writes a Markdown report with pass/fail and latency per question.

## Setup (Windows)

```powershell
winget install Microsoft.FoundryLocal          # once
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\run.ps1 ingest                               # index the documents in data/docs
.\run.ps1 cli                                  # console chat
.\run.ps1 ui                                   # Streamlit web UI
.\run.ps1 test                                 # run the evaluation, writes reports/test_results.md
```

The first run downloads the models (a few GB). Later runs load them from the local cache and work offline.

## Project structure

| Path | Purpose |
|------|---------|
| `src/config.py` | All settings (models, chunk size, top-K, prompt); overridable with environment variables |
| `src/foundry_client.py` | Foundry Local access (native SDK with REST fallback) |
| `src/store.py` | SQLite schema, vector read/write |
| `src/ingest.py` | Documents → chunks → embeddings → database |
| `src/retriever.py` | Cosine-similarity top-K retrieval |
| `src/rag.py` | Retrieve → Augment → Generate |
| `src/cli.py` | Console interface |
| `src/app_streamlit.py` | Web interface |
| `src/evaluate.py` | Batch test and report |
| `data/docs/` | Knowledge base – put your own `.md` / `.txt` files here |

## Configuration

```powershell
$env:PAK_CHAT_MODEL  = "qwen2.5-0.5b"   # faster, weaker model
$env:PAK_TOP_K       = "5"              # more context
$env:PAK_CHUNK_CHARS = "600"
$env:PAK_MIN_SCORE   = "0.05"           # retrieve more loosely
```

If you change the embedding model, run `ingest` again: vectors from two different models cannot be compared.

## Tech stack

Python · Microsoft Foundry Local · ONNX Runtime · SQLite · NumPy · OpenAI-compatible client · Streamlit
