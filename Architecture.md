# Architecture

RustRAG is a library plus a single binary. The library exposes the pipeline as a set of
modules; the binary wires them into CLI commands and an HTTP server on `axum`. Storage is a
workspace abstraction: the same retrieval code runs over files, PostgreSQL, Qdrant and Neo4j
without branches in the query logic.

---

## Pipeline

```text
files / upload
      |
      v
 parse -> normalize -> chunk -> analyze -> extract -> embed
      |                                      |          |
      |                                      |          +--> vectors
      |                                      +-------------> entities and relations
      +----------------------------------------------------> documents and chunks
                                     |
                                     v
                              workspace (generation)
                    documents, chunks, entities, relations,
                          vectors, statuses, llm cache, assets
                                     |
                       +-------------+-------------+
                       |                           |
                 record store                vector / graph
                 files or PostgreSQL          Qdrant / Neo4j / PostgreSQL
                       |
                       v
                 retrieval + context
             local / global / hybrid / mix / naive
                 date filter, token budget
                       |
                       v
              CLI, REST API, WebUI, LLM
```

### Stages

| Stage | What happens |
|---|---|
| `parse` | Text, Markdown, JSON, CSV, DOCX; PDF — via the Docling/MinerU sidecar. Images are stored as assets. |
| `normalize` | Unicode NFC, removal of invisible characters, `ё → е` for search, display form and search key. |
| `chunk` | Recursive splitting by separators or fixed windows; overlap; `_source_span`. |
| `analyze` | Lemmatization, BM25 terms, keywords, bigrams, legal identifiers. |
| `extract` | Entities and relations: rules by default, LLM when configured. |
| `embed` | Local hash vectors (default) or an embedding provider. |
| `store` | Writing the workspace generation: files, PostgreSQL, Qdrant, Neo4j/PG graph. |

---

## Workspace data model

A workspace contains:

| Record | Contents |
|---|---|
| `document` | Source, metadata (work, code, dates), identifier, insertion order. |
| `chunk` | Text, BM25 terms, keywords, validity window, link to the document. |
| `entity` | Name, type, description, source chunks, validity window. |
| `relation` | Pair of entities, description, keywords, weight, source chunks. |
| `vector` | Type (`chunk`, `entity`, `relation`), identifier, f32 vector. |
| `doc_status` | State of asynchronous processing: `pending`, `parsing`, `analyzing`, `processing`, `processed`, `failed`. |
| `llm_cache` | Bounded cache of answers keyed by `args_hash(model, system, question, context)`. |
| `asset` | Content-addressed images and their descriptions. |

Every record carries an insertion order and a validity window. The window is inherited from
the document; a query can open a "date view" and filter records before BM25 statistics, graph
traversal or the vector snapshot are built.

### File workspace

```text
ws/
  meta.json              format, version, generation, counters, store bindings
  gen-<nanos>-<pid>/
    documents.jsonl
    chunks.jsonl
    entities.jsonl
    relations.jsonl
    vectors.bin          type, id and little-endian f32
    doc_status.jsonl
    llm_cache.jsonl
    assets.jsonl
```

`save` writes a complete generation, flushes the files to disk and then atomically replaces
`meta.json` — this is the commit point. A crash before the replacement leaves the previous
generation in force. A reader whose generation was replaced during a read re-reads the new
one. The directory is designed for a **single writer**; use PostgreSQL for shared access.

---

## Retrieval modes

| Mode | Low-level keys | High-level keys | Chunk source |
|---|---|---|---|
| `local` | yes | — | entity chunks |
| `global` | — | yes | relation chunks |
| `hybrid` | yes | yes | entities + relations |
| `mix` | yes | yes | entities + relations + vector chunks |
| `naive` | — | — | vector chunks only |

Keywords are computed by the analyzer: low-level ones are legal identifiers, surnames and
exact designations; high-level ones are lemmas from the query body. A mode never "falls
through" to a store it does not own.

`mix` is the default mode: it combines the graph and vector retrieval, so it finds both an
exact designation (GOST, article, number) and a semantic paraphrase. `naive` is useful for
"flat" vector retrieval, `local`/`global` — when it matters to go only through entities or
only through relations.

In addition:

- BM25 is always available and can work without vectors and the graph (`--bm25-only`).
- The vector branch is enabled automatically if the workspace contains vectors.
- The date filter (`--as-of`, `as_of`) is applied before scoring.
- Context is rendered with `[n]` citations and fitted to `max_total_tokens`.

---

## Extraction and embeddings

| Component | Default | When configured |
|---|---|---|
| Entities and relations | Deterministic rules | LLM: OpenAI-compatible API, Ollama, Anthropic, Gemini, Azure, Bedrock |
| Embeddings | Local feature hashing, 256 dimensions | OpenAI `/embeddings`, Ollama `/api/embed`, Azure |
| Reranker | Disabled | Cohere, Jina, vLLM, TEI, generic endpoint |
| Image descriptions | Disabled | VLM: OpenAI-compatible or Ollama |
| PDF | Disabled (415) | Docling or MinerU sidecar |

A workspace built by an embedding provider records `embedding_binding` and the
dimensionality. Indexing with a different space into the same workspace is rejected: vectors
from different models must not be mixed. Local and provider vectors are not mixed either.

---

## Stores

| Need | Store |
|---|---|
| Local development, tests, one process | File workspace |
| Shared access for several processes | PostgreSQL |
| Large vector collections | PostgreSQL + Qdrant |
| Graph queries and tools | PostgreSQL + Qdrant + Neo4j or the PostgreSQL graph |
| Offline / air-gapped environment | File workspace, local pipeline |

- **PostgreSQL** stores documents, chunks, entities, relations, vectors (`bytea`), statuses,
  the cache and assets. A write is a single transaction with incremental reconciliation by
  `content_hash`.
- **Qdrant** stores only vectors; the collection is named `<prefix>_<workspace>` or set
  explicitly. The date filter is passed in the payload during ANN search.
- **Neo4j** stores the graph; canonical nodes and occurrence nodes keep windows and sources.
- **The PostgreSQL graph** is enabled by the `postgres://` URL scheme and stored in the tables
  `rustrag_graph_entity`, `rustrag_graph_occurrence`, `rustrag_graph_relation`,
  `rustrag_graph_degree`.

For details, see [Storage](Storage).

---

## Identifiers and determinism

- `doc-<md5>` — content id of a document.
- `chunk-<md5>` — content id of a chunk.
- `ent-` / `rel-` — prefixes for entities and relations.
- `args_hash` — MD5 with a long prefix for the answer cache key.

Identical input produces identical ids, graph order and context text on different machines.
This allows comparing outputs, building regression tests and moving workspaces between
stores.

---

## Limitations

- The file workspace has a single writer.
- Local extraction is rule-based: a high-quality graph needs an LLM or a migrated graph.
- Qdrant and Neo4j update by their own rules and do not provide a cross-store transaction.
- Date views load visible records into memory; this is not a streaming engine.
- The set of stores is narrower than in LightRAG.
- There is no export back to LightRAG.
- The WebUI is a built-in bundle; rebuilding it requires frontend tooling.
