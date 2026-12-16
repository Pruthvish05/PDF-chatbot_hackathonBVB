# SigmaDoxs

Upload a PDF, then ask questions about it.

SigmaDoxs reads the PDF, breaks it into small pieces, stores those pieces so they can be searched, and sends the most relevant ones to an AI model (Gemini 2.0 Flash, via OpenRouter) to answer your question. The model is told to answer only from the PDF — if the answer isn't in there, it's supposed to say so instead of making something up. The API response also includes the pieces it used, so you can check.

I built this during a hackathon, and it shows in places. There are several older versions in this repo (explained below). The version that actually works end-to-end is `chat-bot-3/`.

## How it works

1. You upload a PDF.
2. The backend extracts the text with PyMuPDF and cuts it into chunks of about 800 characters, overlapping a bit so nothing gets lost at the cuts.
3. Each chunk is turned into a vector with ChromaDB's default embedding model (`all-MiniLM-L6-v2`) and stored locally in `data/index/`.
4. When you ask a question, the backend finds the 5 chunks most similar to your question and sends those, plus the question, to Gemini.
5. Gemini answers using only those chunks. You get the answer back, along with the chunks it came from.

That's basically a small RAG chatbot over a single PDF.

## Running it

You need Python 3.10+ and a free [OpenRouter](https://openrouter.ai) API key. You'll also need internet on the first run so ChromaDB can download its embedding model once.

### Backend

```bash
cd chat-bot-3
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install fastapi uvicorn python-multipart pymupdf chromadb httpx python-dotenv
```

Create a `.env` file in `chat-bot-3/`:

```dotenv
OPENROUTER_API_KEY=sk-or-v1-your-key-here
```

No spaces around the `=`. I lost time to exactly that once — it's in `whole_new/FIXES_APPLIED.md` if you want the war story.

```bash
python run.py
```

That starts the API on `http://127.0.0.1:8000`. Swagger docs are at `/docs` if you want to poke it by hand.

### Frontend

Serve the `chat-bot-3/` folder with VS Code Live Server, or:

```bash
python -m http.server 5500
```

Then open `http://127.0.0.1:5500`. Sign up (it's a demo login stored in your browser — more on that below), upload a PDF, wait for indexing to finish, and start asking questions on the dashboard.

### Or just use curl

```bash
curl http://127.0.0.1:8000/health

# returns a collection_name — you'll need it for the next step
curl -X POST http://127.0.0.1:8000/upload -F "file=@notes.pdf"

curl -X POST http://127.0.0.1:8000/query \
  -H "Content-Type: application/json" \
  -d '{"collection_name":"notes","question":"What are the main points?"}'
```

## API

This is the `chat-bot-3` backend — the current one.

| Method | Route | What it does |
|---|---|---|
| GET | `/` | Basic status response |
| GET | `/health` | Health check |
| POST | `/upload` | Takes a PDF file, extracts and indexes it. Returns `collection_name` and how many chunks were created. |
| POST | `/query` | Takes `{collection_name, question}`, returns `{answer, sources}` where `sources` are the chunks used. |

Optional env vars: `LLM_MODEL` (defaults to `google/gemini-2.0-flash-001`), `OPENROUTER_BASE_URL`, `CHROMA_PERSIST_DIR`, `UPLOAD_DIR`.

## Why are there four backends in here?

Because I kept rewriting it during the hackathon. Short version:

- **`chat-bot-1/`** — the first try. FAISS for vectors, Llama 3.1 8B (free tier) via OpenRouter, endpoint is `/ask`.
- **`chat-bot-2/`** — switched to ChromaDB and Gemini. Endpoint is `/chat`. This is the one the frontend at the repo root was built against.
- **`chat-bot-3/`** — the most complete version. Async LLM calls, returns source chunks, proper error handling. **Use this one.**
- **`whole_new/`** — a simpler rewrite, closer to a minimal example. Synchronous, top-3 chunks, `/query` takes a filename instead of a collection name.

The root folder (`index.html`, `dashboard.html`, `summary.html`, pricing/about pages, etc.) is the prettiest frontend. It talks to `chat-bot-2`'s `/chat` endpoint, so it won't work with `chat-bot-3` as-is — the endpoints changed between versions. `SigmaDox/` is another copy of that same frontend. `frontend/` is an even earlier one-page prototype. `myenv/` is a virtualenv I accidentally committed; ignore it.

If you just want to run the thing, use `chat-bot-3/` for both backend and frontend and skip the rest.

## The frontend

Plain HTML, CSS, and JavaScript — no framework. GSAP for the animations, PDF.js for reading PDFs in the browser (that's how the summary page works: it pulls the text client-side and grabs the first few sentences plus the most frequent words), and `localStorage` for everything stateful: the demo login, a token balance (+100 on signup, −5 per upload, −1 per question), document history, and chat history.

The pricing page is just a page. There's no payment anything behind it.

## Things that don't work / not done yet

Being upfront about these:

- **Scanned PDFs won't work.** Only PDFs with real text. There's no OCR, so a photo of a page extracts nothing and gets rejected.
- **Login is fake.** It's a username saved in `localStorage`. No password checking, no server session. Fine for a demo, not fine for real users.
- **One PDF at a time per collection.** Uploading a file with the same name overwrites the previous chunks. There's no cross-document search.
- **Chunking is naive.** It's just character counts, so a chunk can start mid-sentence. The overlap helps, but a smarter splitter would be better.
- **CORS allows everything** (`*`). Fine for localhost, needs tightening before anything public.
- **The numbers on the landing page** (50K documents, 98% accuracy, etc.) are mockup copy, not measurements.
- **Old API keys are sitting in the repo.** `chat-bot-1` and `whole_new` have a hard-coded OpenRouter key from during the event. I left it out of this README, but if you clone this you should rotate that key and scrub it from the history before pushing anywhere public. The current code reads the key from `.env`, which is not committed.

Things I'd do next if I came back to this: merge everything into the v3 version, add OCR, stream answers instead of waiting for the full reply, put in real auth, and add a tests + Docker setup so it runs the same everywhere.

## Stuff I actually learned making this

- ChromaDB sometimes returned empty results right after an upload because the write hadn't flushed yet. The fix in v3 is calling `client.heartbeat()` after the upsert and only then replying — upload doesn't report success until the index is really there.
- Using `127.0.0.1` instead of `localhost` everywhere avoided weird DNS delays on Windows.
- Telling the model "say you don't know" works surprisingly well, especially combined with a low temperature (0.2).

## License

MIT — see [LICENSE](LICENSE). © 2026 Pruthvish05.
