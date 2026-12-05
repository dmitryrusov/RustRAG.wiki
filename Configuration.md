# Configuration

> The "Server" page and stored settings appeared in `main` after the `v0.66.0` tag.
> The `v0.66.0` release packages do not include them: build `main` or use the
> `rustrag:source` image (see [Docker Compose](Docker-Compose)).

RustRAG reads settings from four sources. Understanding the priority matters: a value saved
on the `/admin` page overrides the flag and the environment variable on the next start.

---

## Source priority

```text
value on the "Server" page (.rustrag/server.json)   ← wins
        ↓
command-line argument (--llm-model ...)
        ↓
environment variable (RUSTRAG_LLM_MODEL)
        ↓
default value
```

| Source | When it applies | Where it is stored |
|---|---|---|
| `/admin` → "Server" page | On the next server start | `<data dir>/.rustrag/server.json` |
| CLI flag | When the command starts | — |
| Environment variable | When the command starts | — |
| Default value | Always | — |

There are also **query** settings (mode, `top_k`, token budgets). They live in
`<data dir>/.rustrag/settings.json`, are changed on the "Queries" tab and apply
**immediately**, without a restart. A value from a specific request always takes precedence
over the default.

`<data dir>` is `RUSTRAG_DATA_DIR` for `serve`; if the variable is not set, it is the
workspace registry root (`--root`, or the parent directory of a single `--workspace`).
The files `settings.json`, `users.json`, `server.json` live in the `.rustrag/` subdirectory
(on the first start, old files from the data root are moved there).

---

## How to set values

### Environment variables

```powershell
$env:RUSTRAG_LLM_BASE_URL = "http://127.0.0.1:11434/v1"
$env:RUSTRAG_LLM_MODEL = "qwen2.5"
$env:RUSTRAG_EMBEDDING_URL = "http://127.0.0.1:11434/v1"
$env:RUSTRAG_EMBEDDING_MODEL = "bge-m3"
$env:RUSTRAG_EMBEDDING_DIM = "1024"
.\rustrag.exe serve --workspace .\data\ws\demo --addr 127.0.0.1:8080
```

```bash
export RUSTRAG_LLM_BASE_URL=http://127.0.0.1:11434/v1
export RUSTRAG_LLM_MODEL=qwen2.5
rustrag serve --workspace ./data/ws/demo --addr 127.0.0.1:8080
```

### CLI flags

```bash
rustrag serve --workspace ./data/ws/demo \
  --llm-base-url http://127.0.0.1:11434/v1 --llm-model qwen2.5 \
  --embedding-url http://127.0.0.1:11434/v1 --embedding-model bge-m3 --embedding-dim 1024
```

### Secrets

- API keys are **not accepted as CLI flags**: set them with an environment variable or on the
  "Server" page (a write-only field stored in `server.json`).
- It is better to set the API token with a file: `RUSTRAG_API_TOKEN_FILE=/run/secrets/api-token`.
- The Neo4j password is only `RUSTRAG_NEO4J_PASSWORD`; a password in the graph URL is rejected.
- On the settings page, secrets are write-only: after input the value is no longer displayed,
  and a password inside an address is masked as `***`.

---

## LLM settings

The LLM is used for graph extraction during indexing and for answer generation. Without a
URL and model the LLM is disabled: the graph is built by rules, and `/query` returns the
retrieved context with `llm_generated: false`.

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `llm.base_url` | `--llm-base-url` | `RUSTRAG_LLM_BASE_URL` | — | Base URL of the OpenAI-compatible API, for example `http://llm:8080/v1`. Required together with the model. |
| `llm.model` | `--llm-model` | `RUSTRAG_LLM_MODEL` | — | Model name at the provider. |
| `llm.kind` | `--llm-kind` | `RUSTRAG_LLM_KIND` | `openai` | `openai`, `ollama`, `anthropic`, `gemini`, `azure`, `bedrock`. |
| `llm.api_key` | — | `RUSTRAG_LLM_API_KEY` | — | Provider key. |
| `llm.timeout` | `--llm-timeout` | — | `120` | Timeout of a single request, seconds. |
| `llm.max_tokens` | `--llm-max-tokens` | — | `2048` | Upper bound for response tokens. |
| `llm.concurrency` | `--llm-concurrency` | — | `4` | Parallel requests per document during indexing (1–32). |
| `llm.gleaning` | `--llm-gleaning` | — | `false` | Second extraction pass; higher quality, roughly twice the time. |
| `llm.max_inflight` | — | `RUSTRAG_LLM_MAX_INFLIGHT` | `32` | Global limit of concurrent provider calls in the process. |

Provider specifics:

- **OpenAI-compatible** — `POST {base}/chat/completions`.
- **Ollama** — base URL without `/v1`; NDJSON protocol `/api/chat`.
- **Anthropic** — `/v1/messages`, the `x-api-key` and `anthropic-version` headers.
- **Gemini** — `models/{model}:generateContent`, `x-goog-api-key`.
- **Azure** — deployment URL and the `api-key` header, body as in OpenAI.
- **Bedrock** — Converse API and SigV4; AWS credentials from the standard variables
  `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION`.

---

## LLM citation judge

A separate model to check whether a chunk supports the quoted sentence. If no URL is set,
the main LLM judges; if the judge fails, the system falls back to it.

| Key | Flag | Variable | Default |
|---|---|---|---|
| `judge.base_url` | `--judge-base-url` | `RUSTRAG_JUDGE_BASE_URL` | — |
| `judge.model` | `--judge-model` | `RUSTRAG_JUDGE_MODEL` | — |
| `judge.kind` | `--judge-kind` | `RUSTRAG_JUDGE_KIND` | `openai` |
| `judge.api_key` | — | `RUSTRAG_JUDGE_API_KEY` | — |
| `judge.timeout` | `--judge-timeout` | — | `120` |
| `judge.max_tokens` | `--judge-max-tokens` | — | `512` |

---

## Embeddings

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `embedding.url` | `--embedding-url` | `RUSTRAG_EMBEDDING_URL` | — | OpenAI `/embeddings` or Ollama `/api/embed`. Required together with the model. Empty — local hash vectors. |
| `embedding.model` | `--embedding-model` | `RUSTRAG_EMBEDDING_MODEL` | — | Model name. |
| `embedding.kind` | `--embedding-kind` | `RUSTRAG_EMBEDDING_KIND` | `openai` | `openai`, `ollama`, `azure`. |
| `embedding.api_key` | — | `RUSTRAG_EMBEDDING_API_KEY` | — | Provider key. |
| `embedding.timeout` | `--embedding-timeout` | `RUSTRAG_EMBEDDING_TIMEOUT` | `120` | Request timeout, seconds. |
| `embedding.batch` | `--embedding-batch` | `RUSTRAG_EMBEDDING_BATCH` | `64` | Texts per request. |
| `embedding.dim` | `--embedding-dim` | `RUSTRAG_EMBEDDING_DIM` | — | Expected dimensionality; checked against the provider response. |

> **Important.** The dimensionality must match the workspaces already indexed. Changing the
> model or dimensionality while vectors exist breaks writing and retrieval: re-index the
> corpus into a new workspace.

---

## Reranker

| Key | Flag | Variable | Default |
|---|---|---|---|
| `rerank.url` | `--rerank-url` | `RUSTRAG_RERANK_URL` | — |
| `rerank.model` | `--rerank-model` | `RUSTRAG_RERANK_MODEL` | — |
| `rerank.kind` | `--rerank-kind` | `RUSTRAG_RERANK_KIND` | `cohere` |
| `rerank.api_key` | — | `RUSTRAG_RERANK_API_KEY` | — |
| `rerank.timeout` | `--rerank-timeout` | `RUSTRAG_RERANK_TIMEOUT` | `30` |
| `rerank.min_score` | `--rerank-min-score` | `RUSTRAG_RERANK_MIN_SCORE` | `0` |

The protocols `cohere` (`/v2/rerank`), `jina`, `ali` and `generic` (vLLM/TEI) are supported.
The reranker is fail-open: on an error the order stays unchanged.

---

## Image descriptions (VLM)

| Key | Flag | Variable | Default |
|---|---|---|---|
| `vlm.url` | `--vlm-url` | `RUSTRAG_VLM_URL` | — |
| `vlm.model` | `--vlm-model` | `RUSTRAG_VLM_MODEL` | — |
| `vlm.kind` | `--vlm-kind` | `RUSTRAG_VLM_KIND` | `openai` |
| `vlm.api_key` | — | `RUSTRAG_VLM_API_KEY` | — |
| `vlm.timeout` | `--vlm-timeout` | `RUSTRAG_VLM_TIMEOUT` | `120` |
| `vlm.max_tokens` | `--vlm-max-tokens` | `RUSTRAG_VLM_MAX_TOKENS` | `320` |

The VLM describes images extracted from documents. Without it, images remain without a
description but are still stored as assets.

---

## PDF and image parsing

| Key | Flag | Variable | Default |
|---|---|---|---|
| `parser.url` | `--parser-url` | `RUSTRAG_PARSER_URL` | — |
| `parser.kind` | `--parser-kind` | `RUSTRAG_PARSER_KIND` | `docling` |
| `parser.api_key` | — | `RUSTRAG_PARSER_API_KEY` | — |
| `parser.timeout` | `--parser-timeout` | `RUSTRAG_PARSER_TIMEOUT` | — |
| `parser.external_images` | `--allow-external-images` | `RUSTRAG_EXTERNAL_IMAGES` | `false` |

Docling accepts `/v1/convert/file`, MinerU accepts `/file_parse`. Without `parser.url`, PDF
upload responds with **415**. Downloading external images is protected against SSRF: only
`http/https`, no private or loopback addresses, re-validation of redirects, an 8 MiB limit.

---

## Qdrant vector store

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `vector.url` | `--vector-url` | — | — | Qdrant address. Empty — vectors in the workspace records. |
| `vector.prefix` | `--vector-prefix` | — | `rustrag` | Collection `<prefix>_<workspace>`. |
| `vector.collection` | `--vector-collection` | — | — | Explicit name of a single collection instead of the prefix. |
| `vector.api_key` | — | `RUSTRAG_QDRANT_API_KEY` | — | Qdrant key. |
| `vector.ann` | `--vector-ann` | `RUSTRAG_QDRANT_ANN` | `false` | Approximate search over a limited candidate set; read-only. |
| `vector.ann_limit` | `--vector-ann-limit` | — | `64` | Candidates per query vector during ANN. |

> `--vector-ann` is a "queries only" mode. A write in this mode responds with **409**: index
> with a separate service (`rustrag-reindex`).

---

## Graph

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `graph.url` | `--graph-url` | — | — | `postgres://...` — the graph in PostgreSQL; `http://...` — Neo4j; empty — in the workspace records. |
| `graph.database` | `--graph-database` | — | `neo4j` | Neo4j database name. |
| `graph.user` | — | `RUSTRAG_NEO4J_USER` | — | Neo4j user. |
| `graph.password` | — | `RUSTRAG_NEO4J_PASSWORD` | — | Neo4j password (variable only). |
| `graph.timeout` | — | `RUSTRAG_NEO4J_TIMEOUT` | `600` | Neo4j timeout, seconds. |

The PostgreSQL graph uses the tables `rustrag_graph_entity`, `rustrag_graph_occurrence`,
`rustrag_graph_relation`, `rustrag_graph_degree` and does not require Neo4j.

---

## Indexing and queue

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `indexing.strategy` | — | `RUSTRAG_INDEX_STRATEGY` | `r` | `r` — recursive, `f` — fixed windows. |
| `indexing.size` | — | `RUSTRAG_INDEX_SIZE` | `1200` | Target chunk size in tokens. |
| `indexing.overlap` | — | `RUSTRAG_INDEX_OVERLAP` | `100` | Overlap, less than the chunk size. |
| `indexing.profile` | — | `RUSTRAG_INDEX_PROFILE` | `ru` | `spec`, `en`, `ru`, `chars`, `tiktoken`. |
| `indexing.cascade` | — | `RUSTRAG_INDEX_CASCADE` | `ru` | `ru`, `rustrag`, `langchain`, `none`. |
| `indexing.phrases` | `--phrases` | — | `false` | Bigrams of adjacent lemmas in BM25; requires re-indexing. |
| `indexing.queue_jobs` | — | `RUSTRAG_QUEUE_JOBS` | `256` | How many documents can wait; beyond that, 429. |
| `indexing.queue_mb` | — | `RUSTRAG_QUEUE_MB` | `512` | How many MB of input can wait. |
| `indexing.body_limit_mb` | — | `RUSTRAG_BODY_LIMIT_MB` | `64` | Maximum body of a single request. |
| `indexing.dict` | `--dict` | `RUSTRAG_DICT` | — | Path to `.lrdict(.gz)`. |

Strategy settings apply to documents uploaded **after** a restart; chunks already indexed
are not rebuilt.

---

## Server

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `server.addr` | `--addr` | — | `127.0.0.1:8080` | Address and port. In Docker — `0.0.0.0:8080`. |
| `server.compat_workspace` | `--compat-workspace` | — | — | Workspace for the WebUI when the `RUSTRAG-WORKSPACE` header is not set. |
| `server.shutdown_timeout` | — | `RUSTRAG_SHUTDOWN_TIMEOUT_SECS` | `30` | Wait for in-flight requests during shutdown. |
| `server.cors_origins` | — | `RUSTRAG_CORS_ORIGINS` | — | Allowed origins, comma-separated; `*` — any. |

---

## Authorization

| Key | Flag | Variable | Default | Purpose |
|---|---|---|---|---|
| `auth.token` | — | `RUSTRAG_API_TOKEN` | — | Shared secret ≥ 16 characters. Empty — the server is open, administration is closed. |
| `auth.token_file` | — | `RUSTRAG_API_TOKEN_FILE` | — | File; the first non-empty line is the token. |
| `auth.login_attempts` | — | `RUSTRAG_LOGIN_ATTEMPTS` | `10` | Failed logins in a row before 429. |
| `auth.login_refill_secs` | — | `RUSTRAG_LOGIN_REFILL_SECS` | `6` | How many seconds until an attempt is returned. |

With the token enabled, `/health`, `/auth-status`, `/login`, the pages and their files are
public; everything else requires `Authorization: Bearer`, `X-API-Key` or the `rustrag_token`
cookie.

---

## LDAP / Active Directory

| Key | Variable | Default | Purpose |
|---|---|---|---|
| `ldap.url` | `RUSTRAG_LDAP_URL` | — | `ldap://host:389` or `ldaps://host:636`. Empty — disabled. |
| `ldap.starttls` | `RUSTRAG_LDAP_STARTTLS` | `false` | StartTLS for `ldap://`. |
| `ldap.tls_insecure` | `RUSTRAG_LDAP_TLS_INSECURE` | `false` | Do not verify the certificate (tests only). |
| `ldap.bind_dn` | `RUSTRAG_LDAP_BIND_DN` | — | Service account for user lookup. |
| `ldap.bind_password` | `RUSTRAG_LDAP_BIND_PASSWORD` | — | Service account password. |
| `ldap.bind_password_file` | `RUSTRAG_LDAP_BIND_PASSWORD_FILE` | — | File with the password. |
| `ldap.user_dn_template` | `RUSTRAG_LDAP_USER_DN_TEMPLATE` | — | Direct bind, `{username}` is substituted. |
| `ldap.user_base` | `RUSTRAG_LDAP_USER_BASE` | — | User search base (required). |
| `ldap.user_filter` | `RUSTRAG_LDAP_USER_FILTER` | `(&(objectClass=inetOrgPerson)(uid={username}))` | User filter. |
| `ldap.username_attr` | `RUSTRAG_LDAP_USERNAME_ATTR` | `uid` | Account name attribute. |
| `ldap.member_attr` | `RUSTRAG_LDAP_MEMBER_ATTR` | `memberOf` | Group attribute; `none` disables it. |
| `ldap.group_base` | `RUSTRAG_LDAP_GROUP_BASE` | — | Group search base. |
| `ldap.group_filter` | `RUSTRAG_LDAP_GROUP_FILTER` | `(&(objectClass=groupOfNames)(member={dn}))` | Group filter. |
| `ldap.admin_groups` | `RUSTRAG_LDAP_ADMIN_GROUPS` | — | DNs of administrator groups separated by `;`. |
| `ldap.viewer_groups` | `RUSTRAG_LDAP_VIEWER_GROUPS` | — | DNs of viewer groups separated by `;`. |
| `ldap.default_role` | `RUSTRAG_LDAP_DEFAULT_ROLE` | — | `viewer` or `none` for a person outside groups. |
| `ldap.group_rules` | `RUSTRAG_LDAP_GROUP_RULES` | — | JSON of workspace permissions by group. |
| `ldap.group_rules_file` | `RUSTRAG_LDAP_GROUP_RULES_FILE` | — | The same JSON in a file. |
| `ldap.timeout_secs` | `RUSTRAG_LDAP_TIMEOUT_SECS` | `10` | Timeout of a single login. |

Full examples and rules are in [Access and Users](Auth-and-Users).

---

## Variables outside the settings page

These variables are not part of the `/admin` table but affect startup:

| Variable | Where it is read | Purpose |
|---|---|---|
| `RUSTRAG_DATA_DIR` | `serve` | Data directory; this is where `.rustrag/` lives and, by default, the workspace root. |
| `RUSTRAG_DEFAULT_WORKSPACE` | container entrypoint | Name of the workspace that is created and opened by default. |
| `RUSTRAG_WORKSPACE` | `docker compose` | Value for `RUSTRAG_DEFAULT_WORKSPACE` and the OpenAI gateway; the binary itself does not read it. |
| `RUSTRAG_RESTART_SUPERVISED` | `serve` | `1` enables the "Restart" button (Docker `restart: unless-stopped`, systemd `Restart=always`). |
| `RUSTRAG_IGNORE_STORED_SETTINGS` | `serve` | `1` — do not apply `.rustrag/server.json` (emergency start). |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION` | Bedrock provider | AWS credentials. |
| `SSL_CERT_FILE` | LDAP TLS | Alternative trusted certificate bundle for a private CA. |
| `RUSTRAG_TEST_PG_URL` | tests | Live PostgreSQL tests; not needed in production. |
| `RUSTRAG_PROFILE` | `docker compose` | `release` (default) or `fast` for building the image from source. |
| `BRIDGE_API_KEY`, `RUSTRAG_URL` | OpenAI gateway | Key and RustRAG address for `deploy/openai_bridge.py`. |

---

## The "Server" page and stored values

`/admin` → "Server" shows for each field:

- the current value and its source: page, argument, variable, default value;
- the flag and variable that set this value;
- a hint;
- a reset button to the value from compose/environment.

A stored value:

- is written to `<data dir>/.rustrag/server.json` (accessible only by the owner);
- **wins over the argument and the variable** on the next start;
- does not change the running server: the page lists stored values that differ from the
  current ones and suggests a restart.

**Restart.** The button works only if the server knows about a supervisor:
`RUSTRAG_RESTART_SUPERVISED=1`. In Docker this is `restart: unless-stopped`, in systemd —
`Restart=always`. Without a supervisor the button is disabled and the page asks for a manual
restart.

**Validating values.** Before saving, the system checks the type, range, address scheme,
paired fields (address + model), ANN without Qdrant, overlap not larger than the chunk, a
token at least 16 characters long, file existence, LDAP and group rules. An error stops the
save; a warning does not. The **"Test connection"** button in a section tries the real
service with the form values without saving them: one LLM token (and llama.cpp slots), an
embedding with its dimensionality, the reranker, Qdrant, PostgreSQL, the directory.

**If stored values prevent startup**, start with `RUSTRAG_IGNORE_STORED_SETTINGS=1` or delete
`server.json`: they will not be applied and the page will open.

---

## Query settings

The "Queries" tab changes the defaults of `POST /query` when the request does not set the
field itself. They apply immediately.

| Field | Default | Allowed | Purpose |
|---|---|---|---|
| `mode` | `mix` | `local`, `global`, `hybrid`, `mix`, `naive` | Retrieval mode. |
| `top_k` | `40` | 1–500 | Entity/relation candidates. |
| `chunk_top_k` | `20` | 0–500 | Chunk candidates. |
| `threshold` | `0.0` | 0.0–1.0 | Minimum similarity. |
| `max_total_tokens` | `12000` | 1024–200000 | Context budget. |
| `max_entity_tokens` | `1500` | 64–100000 | Part of the budget for entities. |
| `max_relation_tokens` | `2500` | 64–100000 | Part of the budget for relations. |
| `hybrid_search` | `true` | bool | Merge BM25 chunks with vector chunks. |

Validation: `max_entity_tokens + max_relation_tokens + 2000 ≤ max_total_tokens`. Otherwise
the settings cannot be saved — no room would remain for chunks (evidence).

Example `settings.json`:

```json
{
  "query": {
    "mode": "mix",
    "top_k": 40,
    "chunk_top_k": 20,
    "threshold": 0.0,
    "max_total_tokens": 12000,
    "max_entity_tokens": 1500,
    "max_relation_tokens": 2500,
    "hybrid_search": true
  }
}
```

API: `GET /settings` (any authenticated user), `PUT /settings` (admin only).

---

## systemd example

```ini
[Unit]
Description=RustRAG
After=network-online.target

[Service]
User=rustrag
WorkingDirectory=/srv/rustrag
Environment=RUSTRAG_DATA_DIR=/srv/rustrag/workspaces
Environment=RUSTRAG_API_TOKEN_FILE=/etc/rustrag/api-token
Environment=RUSTRAG_RESTART_SUPERVISED=1
ExecStart=/usr/bin/rustrag serve --root /srv/rustrag/workspaces --addr 0.0.0.0:8080
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`Restart=always` together with `RUSTRAG_RESTART_SUPERVISED=1` enables the restart button on
the settings page.
