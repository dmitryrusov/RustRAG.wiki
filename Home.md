# RustRAG

**RustRAG** is an implementation of the LightRAG document ingestion and retrieval core in
safe Rust. It turns documents into chunks, a knowledge graph and vector records, and then
answers queries in the `local`, `global`, `hybrid`, `mix` and `naive` modes from a single
native binary. No Python, virtual environment or set of microservices is required.

RustRAG is an independent implementation, not a line-by-line port of the Python server. The
data model, API format, chunk boundaries, identifiers and context rendering are verified by
golden tests against the reference LightRAG implementation.

- **One binary.** Chunking, indexing, retrieval, migration, REST API and WebUI — in a single
  executable per platform.
- **Safety by construction.** The crate uses `#![forbid(unsafe_code)]`; all text handling goes
  through the character-indexed `Doc` type.
- **Works offline.** The local pipeline (extraction rules and hash embeddings) needs neither a
  network, nor keys, nor models. All external providers are enabled explicitly only.
- **Flexible stores.** The file workspace works without services; PostgreSQL, Qdrant and Neo4j
  are connected when shared access or large volumes are needed.
- **Migration included.** Import of an existing LightRAG deployment from files, PostgreSQL,
  Qdrant, Neo4j, MongoDB and GraphRAG tables.

The current version in the repository is **0.66.0** (`main` branch, 7 commits after the
`v0.66.0` tag). The `v0.66.0` release packages do not contain the changes made after the tag —
in particular, the `/admin` → "Server" settings page and LDAP group permissions. If you need
exactly that functionality, build the binary from `main` or use the `rustrag:source` image
(see [Docker Compose](Docker-Compose)).

---

## Getting started

| Task | Page |
|---|---|
| Understand how RustRAG is built | [Architecture](Architecture) |
| Get started in 10 minutes | [Quick Start](Quick-Start) |
| Install a package or build from source | [Installation](Installation) |
| Configure LLM, embeddings, Qdrant, LDAP | [Configuration](Configuration) |
| Upload and index documents | [Indexing](Indexing) |
| Configure retrieval and answers | [Querying](Querying) |
| Connect an external application | [REST API](REST-API) |
| Restrict access | [Access and Users](Auth-and-Users) |
| Deploy the full stack | [Docker Compose](Docker-Compose) |
| Maintain and upgrade | [Administration](Administration) |
| Troubleshoot a problem | [Troubleshooting](Troubleshooting) |

---

## What it can do

### Document ingestion

- Fixed (`f`) and recursive (`r`) chunks with source spans.
- Unicode normalization, display and search forms, entity name normalization.
- Built-in `cl100k_base` BPE encoder compatible with `tiktoken`.
- Sentence splitting, Markdown heading chains, structural markers.
- Native DOCX parsing, Markdown table rewriting, image extraction.
- Optional Docling or MinerU sidecar for PDF.
- Deterministic rule-based extraction of entities and relations plus local hash embeddings;
  optionally an LLM via an OpenAI-compatible endpoint, Ollama, Anthropic, Gemini, Azure or
  Bedrock.

### Retrieval

- `local`, `global`, `hybrid`, `mix`, `naive` modes with keyword-based routing.
- Weighted selection and vector similarity of chunks, round-robin merging.
- BM25 over lemmas and the keyword field, negations, optional bigrams.
- Validity window filter for documents, chunks, entities, relations and assets.
- Context rendering with `[n]` citations and fitting to the token budget.
- Optional reranker (Cohere, Jina, vLLM, generic endpoint) with fail-open.
- Citation checking and an optional LLM fact judge.

### Service

- Multi-user REST API and an API with workspace selection in the path.
- LightRAG-compatible routes `/documents/*`, `/query`, `/query/stream`, `/graphs`,
  `/graph/*`.
- Ollama-compatible routes `/api/chat`, `/api/generate`, `/api/tags`, `/api/ps`,
  `/api/version`.
- Streaming output via SSE and NDJSON with cancellation when the client disconnects.
- Built-in React WebUI: documents, graph, retrieval, management.
- Optional bearer-token authorization, JWT login and an HttpOnly cookie.
- LDAP / Active Directory with roles and per-group workspace permissions.

### Operations

- Atomic commit of the file workspace via generations (`generation`).
- PostgreSQL with incremental reconciliation by hashes.
- Qdrant for vectors and Neo4j or PostgreSQL for the graph.
- One-way migration from LightRAG and GraphRAG.
- Deterministic microbenchmarks, coverage, PGO, CI for Linux and Windows.

---

## Verifying the installation

```bash
rustrag --version
# rustrag 0.66.0

rustrag bench --bytes 1048576 --iters 1
```

If the command responds with a version, the local pipeline is ready to use: no services or
keys are needed.

---

## License

RustRAG is distributed under the **MIT** license. See `LICENSE` in the repository.
LightRAG (HKUDS) is also distributed under MIT and is credited as the source of the data
model and the behavioral reference. Data in `data/` retains the licenses of its original
sources.
