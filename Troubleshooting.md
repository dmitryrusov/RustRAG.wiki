# Troubleshooting

First identify the layer: HTTP, indexing, retrieval, provider, store, or access.
Below are typical symptoms and what to check.

---

## Quick check

```bash
rustrag --version
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/workspaces -H "Authorization: Bearer $TOKEN"
curl -s http://127.0.0.1:8080/documents/status_counts -H "Authorization: Bearer $TOKEN"
rustrag workspace info --workspace /data/ws/demo
```

If `/health` responds but there is no data — check the workspace and the `RUSTRAG-WORKSPACE`
header.

---

## HTTP errors

| Code | Common cause | What to do |
|---|---|---|
| `400` | Malformed JSON, unknown `mode`, empty `query`, dimension mismatch. | Check the body against [REST API](REST-API); check `embedding_dim`. |
| `401` | No token, expired JWT, wrong password, disabled user. | Log in again; check `RUSTRAG_API_TOKEN`; look at `auth-status`. |
| `403` | No admin role, workspace rule, foreign `Origin`, administration without a token. | Check the user's `access`, `RUSTRAG_CORS_ORIGINS`, `Origin`. |
| `404` | No workspace, chunk, or user. | `GET /workspaces`; check the name. |
| `409` | Server started with `--vector-ann` (read-only). | Index with a separate `rustrag-reindex` service. |
| `413` | Body exceeds `RUSTRAG_BODY_LIMIT_MB`. | Increase the limit or upload in batches. |
| `415` | Extension is not supported; PDF without a sidecar. | Configure `RUSTRAG_PARSER_URL` or convert the file. |
| `429` | Queue is full or too many failed logins. | Increase `QUEUE_JOBS`/`QUEUE_MB`; wait for `Retry-After`. |
| `500` | I/O error, corrupted generation, DB failure. | Check stderr; check disk and permissions. |
| `503` | LDAP unavailable at login. | Check the URL, network, certificate, bind account. |

The error body is `{"error":"..."}`. The text usually points to a specific field or service.

---

## Indexing

### Document processed but no chunks

- Empty file or only whitespace — the upload is rejected.
- Encoding is not UTF-8 — convert it.
- File exceeds the scan limit (64 MB) — `POST /documents/scan` will skip it.
- Wrong workspace: the document went to another one (`RUSTRAG-WORKSPACE`).
- No parser configured for PDF — you will get 415, not an empty result.

### `embedding dimension` mismatch

The provider returned a different dimension than what is already recorded in the workspace:

- specify the correct `--embedding-dim`/`RUSTRAG_EMBEDDING_DIM`;
- or create a new workspace and reindex;
- do not mix local (256) and provider vectors in one workspace.

### `workspace uses provider embeddings` / `local or migrated vectors`

The workspace is already built with a different space. Options:

1. Configure the same provider and model.
2. Create a new workspace.

### `LLM is not configured on this server`

A request with `llm: true`, but the server was started without `RUSTRAG_LLM_BASE_URL`/`MODEL`.
Configure a provider or remove `llm`.

### Chunk fell back

The report lists `errors` and `fallback_chunks`. Causes:

- the model returned invalid JSON — repair or rules kicked in;
- the response was truncated by `llm.max_tokens`;
- timeout (`llm.timeout`);
- model context overflow.

Increase `llm.max_tokens`, reduce the chunk size, check the model window.

### `exceeds the available context size` in LLM logs

Prompt + response do not fit into the slot. For llama.cpp:

- `-c` — total context, `-np` — number of slots; each slot gets `c/np`;
- reduce `max_total_tokens` and `llm.max_tokens`;
- reduce `llm.concurrency` to the number of slots.

### Queue 429

- Increase `RUSTRAG_QUEUE_JOBS`/`RUSTRAG_QUEUE_MB`.
- Wait for processing: `GET /documents/status_counts`.
- Cancel the excess: `POST /documents/cancel_pipeline`.
- Retry the failed ones: `POST /documents/reprocess_failed`.

### Document "hangs" in `processing`

- Check the provider logs: the request may hang until the timeout.
- `POST /documents/recovery/force_reset` resets stuck statuses.
- After a crash stop, the document is marked failed on the next start.

---

## Retrieval

### Empty results

1. Are there documents: `workspace info`, `GET /documents/status_counts`.
2. Is it the right workspace: the `RUSTRAG-WORKSPACE` header, the WebUI selector.
3. Date: by default only what is in force today is visible; try `--all-dates`.
4. Mode: `naive` without vectors will return nothing; try `mix` or `--bm25-only`.
5. Language/lemmatization: without a dictionary, BM25 quality is lower; check `--dict`.

### `llm_generated: false`

This is not an error in itself:

- the LLM is not configured — context was returned;
- `only_need_context: true`;
- the context is empty;
- the provider returned an error — see `llm_error`.

Check `GET /health` → `configuration.llm_model` and `extraction_binding`.

### Response contains no citations

- The model ignored the instruction; try a different model/prompt.
- The context is too small: increase the chunk share.
- `citations.invalid` is non-empty — the model referenced a non-existent number.

### Response is truncated

- Increase `llm.max_tokens`.
- Reduce `max_total_tokens` to leave room for the response.
- Check the model window and llama.cpp slots.

### Slow

- Reduce `top_k`, `chunk_top_k`, `max_total_tokens`.
- Enable `--vector-ann`.
- Disable the reranker or check its timeout.
- For a PostgreSQL graph, check indexes and `pg_trgm`.

---

## Stores

### Qdrant

| Symptom | Solution |
|---|---|
| 404 when scrolling | The collection was deleted/unavailable; don't ignore it. |
| Save rejected: collection is empty | Check that Qdrant responds and chunks are alive. |
| ANN query for a past date filters poorly | Run `workspace sync-windows`. |
| `vector_store qdrant but no vector configuration` | Pass `--vector-url` and the prefix/collection. |
| Write 409 | The server is in `--vector-ann`; use the reindex service. |

### PostgreSQL

| Symptom | Solution |
|---|---|
| `relation does not exist` | Missing permissions/schema; check the DB and user. |
| Slow save | Check indexes and transaction size; load in batches. |
| `password authentication failed` | Check the URL and `pg_hba.conf`. |
| Graph not visible in WebUI | The graph is in another store; check `graph_store` in `meta.json`. |

### Neo4j

| Symptom | Solution |
|---|---|
| 401 | `RUSTRAG_NEO4J_USER`/`PASSWORD`; a password in the URL is forbidden. |
| Timeout on a large document | Use the PostgreSQL graph or batches. |
| Old-format graph | Will be rewritten once on the next save. |

### File workspace

| Symptom | Solution |
|---|---|
| "Busy" / write conflict | Single writer; stop the second process. |
| Corrupted generation | Restore from a copy; do not delete `meta.json`. |
| Reader does not see changes | Restart/reread; the file cache is updated on save. |

---

## Access

### 401 after enabling the token

- Pass `Authorization: Bearer <token>` or `X-API-Key`.
- In the browser, log in at `/login` (empty name + token).
- Check that the token is ≥ 16 characters and has no leading/trailing spaces.
- `RUSTRAG_API_TOKEN_FILE`: the first non-empty line is the token.

### 403 when saving settings

- The `admin` role is required.
- Without a token, administration is closed — this is expected.
- Check `Origin`: a request from a foreign origin is rejected.

### Login loop in the browser

- The system clock is far off — JWT/Fetch fail.
- Cookies are blocked (private mode, third-party domain).
- Clear cookies and `localStorage` for the host.
- Check that the reverse proxy does not lose `Set-Cookie`/`Authorization`.

### LDAP

| Symptom | Solution |
|---|---|
| 401 | Wrong password or no allowed group; check `DEFAULT_ROLE`. |
| 503 | The directory is unavailable; check the URL, network, firewall. |
| TLS error | `SSL_CERT_FILE`, `STARTTLS`, `ldaps://`; for testing, `TLS_INSECURE=1`. |
| User not found | `USER_BASE`, `USER_FILTER`, `USERNAME_ATTR`. |
| Groups not visible | `MEMBER_ATTR`, `GROUP_BASE`, `GROUP_FILTER`; for AD — the nested filter. |
| Rules not applied | `GROUP_RULES_FILE`/`GROUP_RULES`, exact DNs, `*`. |

---

## Performance and memory

- The file workspace loads chunks and the graph into memory: shard large corpora.
- ANN mode does not load all vectors but forbids writes.
- PostgreSQL date views filter in SQL; file ones in memory.
- `llm.concurrency` above the number of slots does not speed things up, it just accumulates
  waiting.
- `--llm-gleaning` doubles extraction time.
- The reranker adds a network call to every request.
- The response cache helps with repeated questions, but not retrieval.

---

## Windows

- Use `curl.exe`, not the `curl` alias from PowerShell.
- For JSON with Cyrillic, save UTF-8 **without BOM**:
  `[IO.File]::WriteAllText($path,$body,(New-Object Text.UTF8Encoding($false)))`.
- In PowerShell 5.1, `Invoke-RestMethod` may send non-UTF-8; `curl.exe` is more reliable.
- `-o` in `rustrag chunk` conflicts (`--out` and `--overlap`); use the long flags.
- Antivirus may block the `getrandom` build — use release packages or exclude the `target`
  directory from scanning.
- Docker Desktop: models in native volumes, not in a bind mount with Windows.

---

## Collecting diagnostics

For a support request, collect:

```bash
rustrag --version
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/auth-status
curl -s http://127.0.0.1:8080/documents/status_counts -H "Authorization: Bearer $TOKEN"
rustrag workspace info --workspace /data/ws/demo
docker compose -f deploy/compose.yml logs --tail 300 rustrag
docker compose -f deploy/compose.yml ps
```

Do not attach tokens, passwords, `.env`, `server.json`, `users.json`, or document contents.
Provider addresses in `/health` already have no credentials or query string.

---

## Known limitations

- The file workspace is single-writer.
- The local extractor is rule-based; quality requires an LLM.
- Qdrant/Neo4j do not provide a cross-store transaction.
- Date views are not streaming.
- The set of stores is narrower than in LightRAG.
- There is no export back to LightRAG.
- The WebUI requires rebuilding the bundle to change the interface.
