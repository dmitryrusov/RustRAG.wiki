# REST API

`rustrag serve` publishes three surfaces over one workspace:

1. **Scoped API** — `/workspaces/{name}/...` for multi-user deployments.
2. **LightRAG-compatible API** — `/documents/*`, `/query*`, `/graphs`, `/graph/*`
   for the WebUI and existing clients.
3. **Ollama-compatible API** — `/api/chat`, `/api/generate`, `/api/tags`, `/api/ps`,
   `/api/version`.

All of them work with the same pipeline: the compatible layer is a request translator,
not a second implementation.

---

## Base and format

```text
http://<host>:8080
Content-Type: application/json
```

Responses are JSON. Errors are `{"error":"..."}`. Streaming responses are NDJSON
(`application/x-ndjson`). File upload is `multipart/form-data`.

Choosing a workspace:

- scoped API — the name in the path;
- compatible layer — the `RUSTRAG-WORKSPACE: <name>` header; without it the
  default workspace is used (`--compat-workspace` or the first/only one).

The workspace name is validated and sanitized; a path from the header is not accepted.

---

## Authentication

Authentication is enabled by the `RUSTRAG_API_TOKEN` variable (≥ 16 characters) or
`RUSTRAG_API_TOKEN_FILE`. A protected request presents one of:

```http
Authorization: Bearer <token>
X-API-Key: <token>
Cookie: rustrag_token=<JWT>
```

Public without a token: `/health`, `/auth-status`, `/login`, pages and static files.
Other routes respond with **401** without credentials.

`POST /login` accepts JSON or an OAuth2 form:

```json
{"username": "", "password": "<token>"}
```

For a local user:

```json
{"username": "alice", "password": "<пароль>"}
```

Response:

```json
{
  "access_token": "<JWT>",
  "token_type": "bearer",
  "expires_in": 28800,
  "auth_mode": "enabled",
  "username": "api",
  "role": "admin"
}
```

The JWT is valid for 8 hours, and an HttpOnly cookie `rustrag_token` is set at the same time
(`SameSite=Strict`, `Path=/`). Failed logins are limited: `RUSTRAG_LOGIN_ATTEMPTS`
(10) and `RUSTRAG_LOGIN_REFILL_SECS` (6), then **429** with `Retry-After`.

`GET /auth-status`:

```json
{
  "auth_configured": true,
  "api_key_configured": true,
  "auth_mode": "enabled",
  "core_version": "0.66.0",
  "api_version": "0.66.0"
}
```

`GET /auth/verify` returns the current user, role and workspace rules.

Details about roles and permissions — in [Access and users](Auth-and-Users).

---

## Scoped API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/workspaces` | Workspace list (only those readable). |
| `GET` | `/workspaces/{name}` | Counters and date range. |
| `POST` | `/workspaces/{name}` | Create a workspace. |
| `POST` | `/workspaces/{name}/index` | Index text synchronously. |
| `POST` | `/workspaces/{name}/chunks` | Add pre-segmented chunks. |
| `POST` | `/workspaces/{name}/save` | Commit the generation. |
| `POST` | `/workspaces/{name}/close` | Release the in-memory cache. |
| `POST` | `/workspaces/{name}/records` | Add entities/relations/vectors. |
| `POST` | `/workspaces/{name}/query` | Retrieval without generation. |
| `GET` | `/workspaces/{name}/chunks/{id}` | Read a chunk. |
| `GET` | `/workspaces/{name}/assets?as_of=` | Image list. |
| `GET` | `/workspaces/{name}/assets/{id}` | Image bytes. |

### List

```bash
curl -s http://127.0.0.1:8080/workspaces \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN"
```

```json
[
  {
    "name": "demo",
    "info": {
      "documents": 2,
      "chunks": 3,
      "entities": 9,
      "relations": 1,
      "vectors": 13,
      "earliest": "2020-01-01",
      "latest": null
    }
  }
]
```

### Indexing

```bash
curl -s -X POST http://127.0.0.1:8080/workspaces/demo/index \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source":"manual/lease.md",
    "text":"Договор аренды...",
    "metadata":{"work":"contract-2024","valid_from":"2024-01-01"},
    "pipeline":true,
    "embed_dim":256,
    "save":true
  }'
```

Fields: `source`, `text`, `metadata` (`work`, `code`, `valid_from`, `valid_to`,
`edition`), `strategy`, `size`, `overlap`, `profile`, `cascade`, `pipeline`, `embed_dim`,
`llm`, `save`.

### Search

```bash
curl -s -X POST http://127.0.0.1:8080/workspaces/demo/query \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"сталь","mode":"mix","top_k":3,"include_context":true}'
```

Fields: `query`, `as_of`, `all_dates`, `top_k`, `mode`, `chunk_top_k`,
`related_chunk_number`, `pick` (`weight` or `vector`), `low_keywords`, `high_keywords`,
`low_vector`, `high_vector`, `query_vector`, `use_local_embedder`, `threshold`,
`include_context`, `max_total_tokens`, `reserved_tokens`, `profile`.

Response: `as_of`, `bm25`, `retrieval`, `context`. `retrieval` contains `entities`
(`name`, `rank`), `relations` (`src`, `tgt`, `rank`, `weight`) and `chunks`
(`chunk_id`, `source`, `content`). `context` — `text`, `entities`, `relations`,
`chunks`, `references`.

### Pre-segmented chunks

```bash
curl -s -X POST http://127.0.0.1:8080/workspaces/demo/chunks \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source":"gost/5949-75.html",
    "metadata":{"work":"gost-5949","valid_from":"2020-01-01"},
    "chunks":[
      {"id":"row-1","text":"Сталь | горячекатаная | ...","section":"Сортамент"},
      {"id":"row-2","text":"Сталь | кованая | ...","section":"Сортамент"}
    ],
    "llm":true,
    "save":false
  }'
```

Then:

```bash
curl -s -X POST http://127.0.0.1:8080/workspaces/demo/save \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN"
```

`replace: true` replaces the previous import of the same document (source + dates).

### Chunk and images

```bash
curl -s http://127.0.0.1:8080/workspaces/demo/chunks/chunk-... \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN"
```

The response is a chunk record: `id`, `document_id`, `content`, `file_path`, `window`, `shared`,
`document_ids`, `terms`, `keywords`, etc.

```bash
curl -s "http://127.0.0.1:8080/workspaces/demo/assets?as_of=2024-01-01" \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN"
```

---

## LightRAG-compatible API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | State and configuration. |
| `GET` | `/auth-status`, `/auth/verify` | Login status. |
| `POST` | `/login` | Login by token/password. |
| `GET` | `/ui/customization` | WebUI branding. |
| `POST` | `/documents/text` | Add text (queue). |
| `POST` | `/documents/texts` | Add several texts. |
| `POST` | `/documents/upload` | Upload a file. |
| `GET` | `/documents/supported_file_types` | Supported extensions. |
| `GET` | `/documents/pipeline_status` | Pipeline state. |
| `GET` | `/documents/status_counts` | Status counters. |
| `GET` | `/documents/track_status/{id}` | Status by track/doc id. |
| `POST` | `/documents/paginated` | Paginated list. |
| `POST` | `/documents/scan` | Scan the data directory. |
| `GET` | `/documents/scan/status/{id}` | Scan status. |
| `POST` | `/documents/reprocess_failed` | Retry failed. |
| `POST` | `/documents/cancel_pipeline` | Cancel the queue. |
| `POST` | `/documents/recovery/force_reset` | Reset stuck statuses. |
| `GET` | `/documents/source_conflicts` | Source conflicts. |
| `POST` | `/documents/source_conflicts/repair` | Repair a conflict. |
| `DELETE` | `/documents` | Clear the workspace. |
| `DELETE` | `/documents/delete_document` | Delete documents. |
| `POST` | `/query` | Answer or context. |
| `POST` | `/query/data` | Structured retrieval. |
| `POST` | `/query/stream` | NDJSON stream. |
| `GET` | `/graphs` | Graph slice. |
| `GET` | `/graph/label/list` | All labels. |
| `GET` | `/graph/label/popular` | Popular labels. |
| `GET` | `/graph/label/search` | Label search. |
| `GET` | `/graph/entity/exists` | Whether an entity exists. |
| `POST` | `/graph/entity/edit` | Edit an entity. |
| `POST` | `/graph/relation/edit` | Edit a relation. |
| `POST` | `/graph/entity/create` | Create an entity. |
| `POST` | `/graph/relation/create` | Create a relation. |
| `POST` | `/graph/entities/merge` | Merge entities. |
| `DELETE` | `/graph/entity/delete` | Delete an entity. |
| `DELETE` | `/graph/relation/delete` | Delete a relation. |

### `POST /documents/text`

```bash
curl -s -X POST http://127.0.0.1:8080/documents/text \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"Новый документ...","file_source":"manual/new.txt"}'
```

```json
{"status":"success","message":"Text accepted for background processing","track_id":"track-..."}
```

### `POST /documents/upload`

```bash
curl -s -X POST http://127.0.0.1:8080/documents/upload \
  -H "Authorization: Bearer $RUSTRAG_API_TOKEN" \
  -F "file=@./docs/report.docx"
```

Supported: `.txt`, `.text`, `.md`, `.markdown`, `.json`, `.csv`, `.docx`; PDF — when a
sidecar is configured. Otherwise **415**.

### `POST /documents/paginated`

```json
{
  "status_filter": "processed",
  "page": 1,
  "page_size": 50,
  "sort_field": "updated_at",
  "sort_direction": "desc"
}
```

Fields: `status_filter` or `status_filters[]`, `page`, `page_size` (1–200),
`sort_field` (`updated_at`, `created_at`, `file_path`, otherwise `id`), `sort_direction`
(`asc`/`desc`). Response: `documents`, `pagination`, `status_counts`.

### `GET /documents/track_status/{id}`

Returns `track_id`, `documents`, `total_count`, `status_summary`, `status_counts`.
`id` can be a `track_id` or a `doc_id`.

### Graph

`GET /graphs?label=*&max_depth=3&max_nodes=1000`

```json
{
  "nodes": [
    {
      "id": "ГОСТ",
      "labels": ["ГОСТ"],
      "properties": {
        "entity_id": "ГОСТ",
        "entity_type": "concept",
        "description": "...",
        "source_id": "chunk-...",
        "file_path": "docs/gost.md"
      }
    }
  ],
  "edges": [
    {
      "id": "ГОСТ-ГОСТ 5949-75",
      "type": "DIRECTED",
      "source": "ГОСТ",
      "target": "ГОСТ 5949-75",
      "properties": {"description": "...", "keywords": "", "weight": 1.0}
    }
  ],
  "is_truncated": false
}
```

`max_depth` is limited to 1–10, `max_nodes` to 1–5000. For a PostgreSQL graph the slice
is built by keys without loading the whole graph.

Editing an entity:

```json
{
  "entity_name": "ГОСТ",
  "updated_data": {"description": "Новое описание", "entity_type": "standard"},
  "allow_rename": false,
  "allow_merge": false
}
```

Creating:

```json
{
  "entity_name": "Новый ГОСТ",
  "entity_data": {"description": "...", "entity_type": "standard", "source_id": "chunk-..."}
}
```

---

## Ollama-compatible API

| Route | Response |
|---|---|
| `GET /api/version` | `{"version":"0.9.3"}` (compatible version). |
| `GET /api/tags` | Model list (`models[]`). |
| `GET /api/ps` | Running models. |
| `POST /api/chat` | Chat via RAG; `stream` — NDJSON. |
| `POST /api/generate` | Generation from `prompt`. |

```bash
curl -s http://127.0.0.1:8080/api/chat -H "Content-Type: application/json" -d '{
  "model":"rustrag",
  "messages":[{"role":"user","content":"Что сказано про сталь?"}],
  "stream":false
}'
```

Limitations: the last `user` message is used; history and `system` do not affect
RAG; tools/vision/embeddings are not supported. `options.temperature` and
`options.num_predict` apply only to direct generation.

---

## Administration

| Method | Route | Access |
|---|---|---|
| `GET` | `/admin` | HTML page; data — according to role. |
| `GET` | `/settings` | Any authenticated user; users — admin only. |
| `PUT` | `/settings` | Admin. |
| `GET` | `/settings/server` | Admin. |
| `PUT` | `/settings/server` | Admin. |
| `POST` | `/settings/server/check` | Admin; validates form values. |
| `POST` | `/settings/server/probe` | Admin; checks the connection. |
| `POST` | `/admin/restart` | Admin; a supervisor is required. |
| `GET` | `/admin/users` | Admin. |
| `POST` | `/admin/users` | Admin. |
| `PATCH` | `/admin/users/{name}` | Admin. |
| `DELETE` | `/admin/users/{name}` | Admin. |

Creating a user:

```json
{
  "username": "alice",
  "password": "<пароль>",
  "role": "viewer",
  "access": [
    {"workspace": "gost*", "read": true},
    {"workspace": "notes", "create": true, "read": true, "update": true, "delete": true}
  ]
}
```

Updating:

```json
{"password":"<новый>","disabled":false,"access":[{"workspace":"*","read":true}]}
```

---

## `/health`

Without a token, directories and provider addresses are hidden; with an admin token they are shown.

```json
{
  "status": "healthy",
  "working_directory": "/data/workspaces",
  "input_directory": "/data/workspaces",
  "configuration": {
    "llm_binding": "openai-compatible",
    "llm_model": "gemma-4-e4b",
    "extraction_binding": "llm",
    "embedding_binding": "openai-compatible",
    "embedding_model": "user-bge-m3",
    "parser_binding": "none",
    "graph_storage": "JSON",
    "vector_storage": "SDRV",
    "workspace": "gost"
  },
  "core_version": "0.66.0",
  "api_version": "0.66.0",
  "webui_available": true,
  "auth_mode": "enabled"
}
```

The `graph_storage`/`vector_storage` values in the compatible response are historical labels
(`JSON`, `SDRV`); the actual store is visible in `configuration` and `meta.json`.

---

## Error codes

| Code | When |
|---|---|
| `400` | Invalid JSON, unknown mode, incompatible dimensionality, empty query. |
| `401` | Missing or wrong credentials, expired JWT, disabled user. |
| `403` | Missing role/rule, administration attempt without a token, foreign `Origin`. |
| `404` | No workspace, chunk, or user. |
| `409` | Write to a server with `--vector-ann` (read-only). |
| `413` | Body larger than `RUSTRAG_BODY_LIMIT_MB`. |
| `415` | Unsupported file; PDF without a sidecar. |
| `429` | Queue overflow or too many failed logins. |
| `500` | I/O error, corrupted generation, store failure. |
| `503` | LDAP directory unavailable at login. |

The error body is always `{"error":"..."}`. For `429` a `Retry-After` is sent.

---

## CORS and Origin

By default CORS headers are not sent: only the server's own pages can work.
`RUSTRAG_CORS_ORIGINS` lists other origins separated by commas; `*` allows
any.

A request that changes data (any method except `GET`, `HEAD`, `OPTIONS`) is rejected with
**403** if its `Origin` does not match the server (`Host` or `X-Forwarded-Host` behind
a proxy). This is CSRF protection; API clients without `Origin` are not affected.

---

## PowerShell example

```powershell
$token = "change-me-please-16+"
$headers = @{ Authorization = "Bearer $token" }

$body = @{
  query = "Какие условия расторжения договора аренды?"
  mode  = "mix"
  top_k = 5
} | ConvertTo-Json -Compress

[IO.File]::WriteAllText("$PWD\query.json", $body, (New-Object Text.UTF8Encoding($false)))

curl.exe -s -X POST http://127.0.0.1:8080/query `
  -H "Authorization: Bearer $token" `
  -H "Content-Type: application/json" `
  --data-binary "@$PWD\query.json"
```

`Invoke-RestMethod` works too, but for Cyrillic it is more reliable to send UTF-8 bytes without
a BOM, as above.
