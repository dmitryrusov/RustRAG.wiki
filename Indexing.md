# Indexing

Indexing turns documents into chunks, BM25 terms, entities, relations and vectors.
There are two paths: the CLI for batch processing and the HTTP API for applications and the WebUI.

---

## What happens during indexing

```text
file/text
  → parse (txt, md, json, csv, docx; pdf through a sidecar)
  → normalize
  → chunking (r or f)
  → analysis: lemmas, BM25, keywords, bigrams
  → entity and relation extraction (rules or LLM)
  → embeddings (local or provider)
  → write a generation and commit
```

Each document gets `doc-<md5>`, each chunk — `chunk-<md5>`. Identifiers
are content-based: the same text yields the same id. Re-inserting the same document
merges the validity window; identical chunks are not duplicated.

---

## CLI: `rustrag index`

```bash
rustrag index --workspace ./data/ws/demo [OPTIONS] <FILES>...
```

| Flag | Default | Purpose |
|---|---|---|
| `--workspace` | required | Workspace directory or name when `--store-url` is used. |
| `--store-url` | — | PostgreSQL instead of a directory (`postgres://...`). |
| `--vector-url` | — | Qdrant for vectors. |
| `--vector-prefix` | `rustrag` | Collection `<prefix>_<workspace>`. |
| `--vector-collection` | — | Explicit collection name. |
| `--graph-url` | — | `postgres://` — PostgreSQL graph, `http://` — Neo4j. |
| `--graph-database` | `neo4j` | Neo4j database. |
| `--code` | — | Default code for links without their own code. |
| `--strategy`, `-s` | `r` | `r` — recursive, `f` — fixed windows. |
| `--size`, `-z` | `1200` | Target chunk size in tokens. |
| `--overlap`, `-o` | `100` | Overlap, less than the size. |
| `--profile`, `-p` | `ru` | `spec`, `en`, `ru`, `chars`. |
| `--cascade`, `-c` | `ru` | `ru`, `rustrag`, `langchain`, `none`. |
| `--phrases` | off | Bigrams of adjacent lemmas in BM25. |
| `--pipeline` | off | Local rules + embeddings. |
| `--embed-dim` | `256` | Dimensionality of local hash vectors. |
| `--llm` | off | LLM graph extraction. |
| `--llm-base-url`, `--llm-model` | env | Provider. |
| `--llm-timeout` | `120` | Request timeout. |
| `--llm-max-tokens` | `2048` | Response limit. |
| `--llm-concurrency` | `4` | Parallel requests per document. |
| `--llm-gleaning` | off | Second extraction pass. |
| `--embedding-url`, `--embedding-model` | env | Embedding provider. |
| `--embedding-kind` | `openai` | `openai` or `ollama`. |
| `--embedding-timeout` | `120` | Timeout. |
| `--embedding-batch` | `64` | Texts per request. |
| `--embedding-dim` | — | Expected dimensionality. |

### Three modes

1. **Chunks and BM25 only** (without `--pipeline` and `--llm`): fast, cheap, no graph.
   Suitable for lexical search.
2. **Local pipeline** (`--pipeline`): extraction rules + hash embeddings.
   Fully offline, deterministic, basic graph quality.
3. **LLM** (`--llm`): the model extracts entities and relations. Slower and better quality.
   `--pipeline` together with `--llm` adds embeddings.

```powershell
# PowerShell does not expand wildcards for external programs: pass a list of files
$files = Get-ChildItem .\docs -Filter *.md | ForEach-Object { $_.FullName }

# 1. BM25 only
.\rustrag.exe index --workspace .\data\ws\bm25 $files

# 2. Local pipeline
.\rustrag.exe index --workspace .\data\ws\local --pipeline --embed-dim 256 $files

# 3. LLM + embedding provider
$env:RUSTRAG_LLM_BASE_URL="http://127.0.0.1:11434/v1"
$env:RUSTRAG_LLM_MODEL="qwen2.5"
$env:RUSTRAG_EMBEDDING_URL="http://127.0.0.1:11434/v1"
$env:RUSTRAG_EMBEDDING_MODEL="bge-m3"
$env:RUSTRAG_EMBEDDING_DIM="1024"
.\rustrag.exe index --workspace .\data\ws\llm --llm --pipeline --llm-concurrency 4 $files
```

Provider embeddings require `--pipeline` or `--llm`: otherwise it is unclear what
to index besides chunks. Local and provider vectors in one workspace
are not mixed — the server will refuse.

---

## Front matter and editions

A document can declare metadata at the beginning of the file:

```text
---
work: gk_rf_395
edition: 2020-01-01
code: gk_rf
valid_from: 2020-01-01
valid_to: 2021-01-01
---
Текст редакции…
```

| Field | Meaning |
|---|---|
| `work` | Work identifier; editions of one work close each other. |
| `edition` | Synonym of `valid_from`. |
| `valid_from`, `valid_to` | Validity window (`YYYY-MM-DD` or `DD.MM.YYYY`). |
| `code` | Code for legal references (`gk_rf`, `gost`). |

Without metadata a document is always valid. If editions of one work arrive out of
order, the windows are recalculated: a later one closes the previous one. Shared (identical)
chunks keep the merged window so that the current copy does not disappear together with the old one.

---

## Supported formats

| Format | Handling |
|---|---|
| `.txt`, `.text` | UTF-8 text. |
| `.md`, `.markdown` | Headings, tables, images, front matter. |
| `.json` | Text as is (structure is preserved in the text). |
| `.csv` | Text as is. |
| `.docx` | Native parsing, including tables and images. |
| `.pdf` | Only when `RUSTRAG_PARSER_URL` is configured (Docling or MinerU); otherwise 415. |

The `index` CLI reads any UTF-8 file as text (including `.html`), but HTTP upload
accepts only the listed extensions. For HTML/GOST, use pre-segmented chunks
via `/workspaces/{name}/chunks` (see below).

---

## HTTP API: synchronous indexing

### `POST /workspaces/{name}/index`

Indexes one text and by default saves the generation immediately.

```json
{
  "source": "manual/lease.md",
  "text": "Договор аренды...",
  "metadata": {
    "work": "contract-2024",
    "code": "ctr",
    "valid_from": "2024-01-01"
  },
  "strategy": "r",
  "size": 1200,
  "overlap": 100,
  "profile": "ru",
  "cascade": "ru",
  "pipeline": true,
  "embed_dim": 256,
  "llm": false,
  "save": true
}
```

Response:

```json
{
  "chunks": 1,
  "documents": 2,
  "total_chunks": 3,
  "entities": 7,
  "relations": 1,
  "vectors": 10
}
```

`chunks` — how many were added by this request; the remaining fields are workspace totals.
`pipeline` enables local rules and embeddings; `llm` — the server model.
If an embedding provider is configured on the server, it is used instead of the local one,
and `pipeline`/`llm` are still needed for extraction.

### `POST /workspaces/{name}/chunks` — pre-segmented chunks

For tables, HTML and external chunkers: the text is **not** re-assembled, each row
becomes a separate chunk with exact boundaries. A configured embedding provider
is required.

```json
{
  "source": "gost/5949-75.html",
  "metadata": { "work": "gost-5949", "valid_from": "2020-01-01" },
  "chunks": [
    { "id": "chunk-row-1", "text": "Сталь | горячекатаная | ...", "section": "Сортамент" },
    { "id": "chunk-row-2", "text": "Сталь | кованая | ...", "section": "Сортамент" }
  ],
  "llm": true,
  "save": false
}
```

- `llm: true` — extract entities/relations along these boundaries.
- `save: false` — do not commit the generation; call `POST /workspaces/{name}/save`
  after the batch.
- `replace: true` — replace the previous import of the same document (source + dates).

### `POST /workspaces/{name}/save`

Commits the accumulated changes (file workspace generation or PostgreSQL transaction).

```json
{"name":"demo","documents":2,"chunks":3,"entities":7,"relations":1,"vectors":10,"earliest":"2020-01-01","latest":null}
```

### `POST /workspaces/{name}/records`

Adds ready-made entities, relations and vectors (importers, external pipelines).

```json
{
  "entities": [],
  "relations": [],
  "vectors": []
}
```

### `POST /workspaces/{name}/close`

Releases the in-memory workspace cache. Useful after a large batch upload.

---

## HTTP API: asynchronous upload (WebUI-compatible)

These routes queue a document and immediately return a `track_id`.

| Route | Body | Purpose |
|---|---|---|
| `POST /documents/text` | `{"text":"...","file_source":"..."}` | Single text. |
| `POST /documents/texts` | `{"texts":["..."],"file_sources":["..."]}` | Multiple texts. |
| `POST /documents/upload` | `multipart/form-data`, field `file` | File. |
| `POST /documents/scan` | — | Scan the data directory. |
| `POST /documents/reprocess_failed` | — | Retry failed documents. |
| `POST /documents/cancel_pipeline` | — | Cancel the queue. |
| `GET /documents/track_status/{id}` | — | Status by `track_id` or `doc_id`. |
| `GET /documents/status_counts` | — | Counters by status. |
| `POST /documents/paginated` | `{"page":1,"page_size":50}` | Document list. |
| `DELETE /documents/delete_document` | `{"doc_ids":["doc-..."]}` | Delete documents. |
| `DELETE /documents` | — | Clear the workspace. |

Statuses: `pending` → `parsing` → `processing` → `analyzing` → `processed` or `failed`.
`parsing` is used for files with a sidecar, `analyzing` — for LLM extraction.

Example:

```bash
curl -s -X POST http://127.0.0.1:8080/documents/text \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"Новый документ...","file_source":"manual/new.txt"}'
```

```json
{"status":"success","message":"Text accepted for background processing","track_id":"track-..."}
```

### Queue and limits

- `RUSTRAG_QUEUE_JOBS` (256) — how many documents can wait; beyond that — **429**.
- `RUSTRAG_QUEUE_MB` (512) — how many megabytes of input can wait.
- `RUSTRAG_BODY_LIMIT_MB` (64) — maximum request body; larger — **413**.
- `POST /documents/cancel_pipeline` cancels the queue; the current document runs to completion.

### Batch upload

For large documents and pre-segmented tables:

1. Send batches of 1000–2000 chunks with `"save": false`.
2. After each batch call `POST /workspaces/{name}/save`.
3. On error, retry only the last batch.
4. At the end — `POST /workspaces/{name}/close`.

This way a failure costs one batch instead of a multi-hour document, and the PostgreSQL transaction
stays small.

---

## Updating and deleting documents

| Scenario | Action |
|---|---|
| Same text again | The identifiers match; the window is merged, no duplicates. |
| Corrected text | This is a new `doc-` id. Delete the old document and index the new one. |
| New edition of a work | Specify `work` and the date: the previous edition closes automatically. |
| Delete one document | `DELETE /documents/delete_document` with `doc_ids`. |
| Clear everything | `DELETE /documents`. |
| Re-index the corpus | A new workspace with the same embedding model; keep the old one until you verify. |

When a document is deleted, only those chunks, entities and relations that were
supported **only** by it are deleted. Shared records remain.

---

## LLM extraction: practice

- `--llm-concurrency` must not exceed the number of model slots: excess requests wait.
- `--llm-gleaning` gives a second pass and increases graph completeness, but roughly doubles
  the time.
- `--llm-max-tokens` must fit the JSON with entities and relations; a limit that is too small
  truncates the response, and the chunk falls back.
- Errors on chunks do not fail the whole document: the report contains `errors` and
  `fallback_chunks`. A chunk with an error is processed by the rules.
- For large tables, use pre-segmented chunks: the LLM sees exact row boundaries.

Typical CLI report:

```json
{
  "source": "docs/lease.md",
  "chunks": 1,
  "entities": 3,
  "relations": 0,
  "vectors": 4,
  "llm_chunks": 1,
  "fallback_chunks": 0,
  "errors": []
}
```

---

## Embeddings

| Mode | Dimensionality | When to use |
|---|---|---|
| Local feature hashing | 256 (default) | Offline, quick start, small corpora. |
| OpenAI-compatible provider | model-dependent | Semantic search, multilingual support, quality. |
| Ollama | model-dependent | Local model server. |
| Azure | deployment-dependent | Corporate infrastructure. |

Dimensionality is checked before writing. If the provider returned a different dimensionality
or the workspace was already built with another model, the write is rejected with a clear error.

---

## Practical recipes

### Indexing a directory on Windows

```powershell
Get-ChildItem .\docs -Recurse -File -Include *.md,*.txt |
  ForEach-Object { $_.FullName } |
  Set-Content .\filelist.txt -Encoding utf8

.\rustrag.exe index --workspace .\data\ws\docs --pipeline (Get-Content .\filelist.txt)
```

### Large corpus in parts

```powershell
$part1 = Get-ChildItem .\docs\part1 -Filter *.md | ForEach-Object { $_.FullName }
$part2 = Get-ChildItem .\docs\part2 -Filter *.md | ForEach-Object { $_.FullName }
.\rustrag.exe index --workspace .\data\ws\part1 --llm $part1
.\rustrag.exe index --workspace .\data\ws\part2 --llm $part2
```

RustRAG keeps chunks and the graph in memory, so very large corpora should reasonably be sharded
by workspace (see the deployment notes in `deploy/README.en.md`).

### Re-indexing after changing the model

```powershell
$files = Get-ChildItem .\docs -Filter *.md | ForEach-Object { $_.FullName }
.\rustrag.exe index --workspace .\data\ws\v2 --llm --pipeline $files
# verify .\data\ws\v2, then delete the old workspace
```
