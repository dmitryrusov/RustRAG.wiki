# Quick Start

In 10 minutes: build or grab a ready-made binary, index documents, run a query and open the
WebUI. External services, keys and models are not needed at this stage.

---

## 1. Get the binary

### Ready-made package

Download `rustrag_<version>_windows_x64.zip`, `.deb` or `.rpm` from the repository releases.
The Windows archive unpacks into any directory; `rustrag.exe` sits next to `data/`.

```powershell
.\rustrag.exe --version
# rustrag 0.66.0
```

### From source

Rust 1.85 or newer is required.

```bash
git clone <repository-url> RustRAG
cd RustRAG
cargo build --release --locked
./target/release/rustrag --version
```

For details, see [Installation](Installation).

---

## 2. Prepare documents

Create a `docs` directory and two text files. An optional front matter sets the work
identifier, code and validity date:

```text
---
work: contract-2024
code: ctr
valid_from: 2024-01-01
---
Lease agreement. The tenant pays by the 10th of each month.
Termination requires 30 days' written notice.
Renewal is automatic unless either party objects.
```

```text
---
work: gost-5949
code: gost
valid_from: 2020-01-01
---
GOST 5949-75 applies to steel. The range includes hot-rolled
and forged steel. Heat treatment is performed at the customer's request.
```

Save the files in UTF-8: `docs/lease.md` and `docs/gost.md`.

---

## 3. Index

```powershell
.\rustrag.exe index --workspace .\data\ws\demo --pipeline --embed-dim 128 .\docs\lease.md .\docs\gost.md
```

```bash
./rustrag index --workspace ./data/ws/demo --pipeline --embed-dim 128 ./docs/lease.md ./docs/gost.md
```

`--pipeline` enables local entity/relation extraction and hash embeddings. The command is
deterministic and works offline.

The response is JSON with counters:

```json
{
  "workspace": "data\\ws\\demo",
  "documents": 2,
  "chunks": 2,
  "entities": 7,
  "relations": 1,
  "vectors": 10,
  "vector_store": null,
  "graph_store": null
}
```

Inspect the workspace:

```powershell
.\rustrag.exe workspace info --workspace .\data\ws\demo
```

---

## 4. Run a query

```powershell
.\rustrag.exe query --workspace .\data\ws\demo --mode mix --top 3 "What are the termination terms of the lease?"
```

```bash
./rustrag query --workspace ./data/ws/demo --mode mix --top 3 "What are the termination terms of the lease?"
```

The response contains `hits` (BM25 chunks with a score) and `retrieval` (entities, relations
and chunks selected by the graph and vectors):

```json
{
  "workspace": "data\\ws\\demo",
  "query": "What are the termination terms of the lease?",
  "as_of": "2026-12-06",
  "hits": [
    {
      "chunk_id": "chunk-...",
      "document_id": "doc-...",
      "file_path": "docs\\lease.md",
      "score": 2.339,
      "valid_from": "2024-01-01",
      "valid_to": null
    }
  ],
  "retrieval": {
    "mode": "mix",
    "entities": ["Termination"],
    "relations": ["GOST -> GOST 5949-75"],
    "chunks": ["chunk-...", "chunk-..."]
  }
}
```

Lexical retrieval only, without vectors and the graph:

```powershell
.\rustrag.exe query --workspace .\data\ws\demo --bm25-only "steel"
```

Date filter:

```powershell
.\rustrag.exe query --workspace .\data\ws\demo --as-of 2024-06-01 "lease edition"
.\rustrag.exe query --workspace .\data\ws\demo --all-dates "lease edition"
```

---

## 5. Start the server and WebUI

```powershell
.\rustrag.exe serve --workspace .\data\ws\demo --addr 127.0.0.1:8080
```

Open:

- `http://127.0.0.1:8080/` — the WebUI;
- `http://127.0.0.1:8080/webui/` — the same interface at the historical path;
- `http://127.0.0.1:8080/health` — status and configuration.

Checking from another console:

```powershell
curl.exe http://127.0.0.1:8080/health
```

By default the server is open: without a token all data is accessible, but administration
(`PUT /settings`, `/admin/users`) responds with 403. For a real deployment, enable a token:

```powershell
$env:RUSTRAG_API_TOKEN = "change-me-please-16+"
.\rustrag.exe serve --workspace .\data\ws\demo --addr 127.0.0.1:8080
```

See [Access and Users](Auth-and-Users).

---

## 6. Connect an LLM and embeddings (optional)

Without a provider the graph is built by rules, and the answer is the retrieved context
marked `llm_generated: false`. To get coherent answers and a high-quality graph:

```powershell
$env:RUSTRAG_LLM_BASE_URL = "http://127.0.0.1:11434/v1"
$env:RUSTRAG_LLM_MODEL = "qwen2.5"
$env:RUSTRAG_LLM_API_KEY = "..."          # if needed
$env:RUSTRAG_EMBEDDING_URL = "http://127.0.0.1:11434/v1"
$env:RUSTRAG_EMBEDDING_MODEL = "bge-m3"
$env:RUSTRAG_EMBEDDING_DIM = "1024"

$files = Get-ChildItem .\docs -Filter *.md | ForEach-Object { $_.FullName }
.\rustrag.exe index --workspace .\data\ws\llm --llm --pipeline $files
.\rustrag.exe serve --workspace .\data\ws\llm --addr 127.0.0.1:8080
```

`--llm` enables model-based graph extraction; `--pipeline` adds embeddings (the provider
from `--embedding-*` or environment variables). For details, see [Configuration](Configuration)
and [Indexing](Indexing).

---

## 7. Multiple workspaces

```powershell
.\rustrag.exe workspace create --root .\data\ws --name contracts
.\rustrag.exe workspace list --root .\data\ws
.\rustrag.exe serve --root .\data\ws --compat-workspace contracts --addr 127.0.0.1:8080
```

Clients select a workspace with the `RUSTRAG-WORKSPACE` header; the WebUI shows a switcher.
The scoped API `/workspaces/{name}/...` works for any workspace.

---

## 8. Stopping and cleanup

The server stops with `Ctrl+C`. On Windows, in another window:

```powershell
Get-Process rustrag | Stop-Process
```

Delete the demo workspace:

```powershell
.\rustrag.exe workspace delete --workspace .\data\ws\demo --yes
```

---

## What next

- [Indexing](Indexing) — formats, batch upload, statuses, LLM.
- [Querying](Querying) — modes, parameters, citations, streaming.
- [REST API](REST-API) — examples for external applications.
- [Docker Compose](Docker-Compose) — the full stack with models and stores.
