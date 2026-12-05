# Administration

> The "Server" page and stored settings appeared in `main` after the `v0.66.0` tag.
> The `v0.66.0` release package does not expose every field described here; for the full
> set, build `main` or use `rustrag:source`.

Operations page: daily checks, settings, backups, upgrades, scaling, and security.

---

## Daily check

```bash
curl -s http://127.0.0.1:8080/health | jq .
curl -s http://127.0.0.1:8080/workspaces -H "Authorization: Bearer $TOKEN" | jq .
curl -s http://127.0.0.1:8080/documents/status_counts -H "Authorization: Bearer $TOKEN" | jq .
```

What to look at:

- `status: healthy`;
- `auth_mode: enabled` in production;
- `configuration.llm_model`, `embedding_model`, `graph_storage`, `vector_storage`;
- growth of `failed` in document statuses;
- free space for workspaces and Qdrant.

---

## The `/admin` page

### "Requests"

Retrieval defaults: mode, `top_k`, `chunk_top_k`, `threshold`, token budgets, `hybrid_search`.
Applied immediately. Validation will not let you save a budget in which entities and relations
crowd out chunks (minimum 2000 tokens for chunks).

### "Server"

87 settings in 12 sections. For each field:

- current value and source (page / argument / variable / default);
- flag and variable;
- tooltip;
- reset to the value from compose/environment;
- for secrets — only a "set" indicator.

Saving:

- the value is written to `<data dir>/.rustrag/server.json`;
- it applies on the next start and **overrides** the argument and variable;
- the running server does not change; the page shows values pending a restart.

**Test connection** in a section tries the real service with the form values: LLM (and llama.cpp
slots), embedding with dimension, reranker, Qdrant, PostgreSQL, directory. Nothing is saved.

**Restart server** works when `RUSTRAG_RESTART_SUPERVISED=1` and a supervisor is present (Docker
`restart: unless-stopped`, systemd `Restart=always`).

If saved values prevent startup:

```bash
RUSTRAG_IGNORE_STORED_SETTINGS=1 rustrag serve ...
# or delete <data dir>/.rustrag/server.json
```

### "Users"

Creating, disabling, password change, deletion, roles, and workspace permissions. See
[Access and users](Auth-and-Users).

---

## Logs and signals

The server writes to stderr. In Docker:

```bash
docker compose -f deploy/compose.yml logs -f --tail 200 rustrag
```

In systemd:

```bash
journalctl -u rustrag -f
```

Stopping:

- `SIGTERM` / `Ctrl+C` — the server stops accepting connections, waits for current requests and
  documents up to `RUSTRAG_SHUTDOWN_TIMEOUT_SECS` (30), then exits with code 0;
- documents left in the queue are marked `failed` with a pointer to
  `/documents/reprocess_failed`;
- new documents are rejected during shutdown.

A crash stop (kill -9) leaves an unfinished document; on the next start it will be marked failed
and can be retried.

---

## Backup

| What | How |
|---|---|
| File workspaces | Stop the writer, copy the workspace directory (`meta.json` + active generation). |
| PostgreSQL | `pg_dump -Fc -d rustrag -f rustrag.dump`. |
| Qdrant | Collection snapshot: `POST /collections/{name}/snapshots`, then download. |
| Neo4j | `neo4j-admin database dump neo4j`. |
| Settings/users | `<data dir>/.rustrag/` (`settings.json`, `users.json`, `server.json`). |
| Secrets | Token file, provider keys — in a vault/secret store, not in git. |

Recommended restore order: records → vectors → graph → settings. After restoring, check
`workspace info`, `/health`, a few queries, and the graph in the WebUI.

Vectors and the graph don't have to be restored — they can be recreated from records:
`workspace adopt`.

---

## Upgrade

1. Read `CHANGELOG.md`.
2. Stop the server.
3. Make a backup.
4. Install the new binary/package/image.
5. Start it; check the version and `/health`.
6. Check a few queries and the WebUI.
7. If the embedding model changed — reindex into a new workspace.

The file format is versioned: an incompatible generation will not open as an empty workspace but
will return an error. This is protection against silent data loss.

---

## Scaling and performance

### Indexing

- The bottleneck is the LLM and embeddings, not Rust.
- `llm.concurrency` must not exceed the number of model slots.
- For llama.cpp: `-np` slots × slot size; the window must fit
  `max_total_tokens + question + answer`.
- `--llm-gleaning` roughly doubles the time.
- Send large documents in batches with `save: false` and `/save` after the batch.
- Shard very large corpora by workspace: RustRAG keeps chunks and the graph in memory.

### Queries

- `--vector-ann` lowers vector search cost; the server becomes read-only.
- For a PostgreSQL graph, ANN reads nodes by key rather than the whole graph.
- Reduce `top_k`, `chunk_top_k`, `max_total_tokens` if responses are slow.
- The reranker adds a network call; check `rerank.timeout`.
- The response cache (`llm_cache`) is bounded and helps with repeated questions.

### Memory

- The file workspace loads chunks and the graph into memory at startup.
- PostgreSQL date views filter in SQL; file ones filter in memory.
- ANN mode does not load all vectors.
- For tens of millions of records, use PostgreSQL + Qdrant + a PostgreSQL/Neo4j graph.

### Disk

- Old generations of a file workspace are not deleted automatically. After verification, keep the
  active generation and delete the rest.
- Qdrant needs space for vectors and snapshots.
- `llm_cache.jsonl` is bounded, but check its size with large corpora.

---

## Queue and background jobs

| Parameter | Default | What it does |
|---|---|---|
| `RUSTRAG_QUEUE_JOBS` | 256 | Maximum pending documents; beyond that, 429. |
| `RUSTRAG_QUEUE_MB` | 512 | Maximum megabytes in the queue. |
| `RUSTRAG_BODY_LIMIT_MB` | 64 | Maximum request body. |
| `llm.concurrency` | 4 | Concurrent requests per document. |
| `llm.max_inflight` | 32 | Overall cap on provider calls. |

State:

```bash
curl -s http://127.0.0.1:8080/documents/pipeline_status \
  -H "Authorization: Bearer $TOKEN"
```

Cancellation: `POST /documents/cancel_pipeline` — the current document finishes, the queue stops.

---

## Security

Checklist:

- [ ] Token ≥ 16 characters, stored as a file, permissions 600.
- [ ] TLS on the reverse proxy; `X-Forwarded-Host` configured.
- [ ] `RUSTRAG_CORS_ORIGINS` — only trusted origins.
- [ ] Administrators — only those who need it; the token — only for automation.
- [ ] Passwords/keys not in git and not in `server.json` in plaintext.
- [ ] `/admin` and `/settings` are inaccessible without a token (403 is expected).
- [ ] LDAP: admin and reader groups verified; group rules — in a file.
- [ ] Backups of `.rustrag/` and workspaces are encrypted/protected.
- [ ] Logs contain no secrets (provider URLs are masked).

In case of an incident:

1. Change `RUSTRAG_API_TOKEN` and restart — all sessions will terminate.
2. Disable suspicious users (`disabled: true`) or delete them.
3. Check the reverse proxy logs and `/health`.
4. Check whether extra documents/rules were added.
5. If necessary, restore the DB from a copy.

---

## Monitoring

Minimal set:

| Metric | Source |
|---|---|
| Availability | `GET /health` (200) |
| Version | `GET /health` → `core_version` |
| Queue | `GET /documents/status_counts` |
| Providers | `/health` → `configuration` |
| Disk | OS/DF |
| Application errors | stderr/journald |
| Qdrant | `GET /collections` |
| PostgreSQL | `pg_isready`, DB size |

For external monitoring, an HTTP check of `/health` every 30–60 seconds is enough.

---

## Useful commands

```bash
# Workspace information
rustrag workspace info --workspace /data/ws/demo

# List workspaces
rustrag workspace list --root /data/ws

# Move to PostgreSQL
rustrag workspace copy --source /data/ws/demo \
  --store-url 'postgres://user:pass@host/db' --name demo

# Move vectors and graph
rustrag workspace adopt --workspace /data/ws/demo \
  --vector-url http://127.0.0.1:6333 --graph-url http://127.0.0.1:7474

# Deletion
rustrag workspace delete --workspace /data/ws/demo \
  --vector-url http://127.0.0.1:6333 --graph-url http://127.0.0.1:7474 --yes

# Dictionary check
rustrag dict info --dict /usr/share/rustrag/ru.lrdict.gz

# Benchmark
rustrag bench --bytes 4194304 --iters 3
```

---

## Resources

| Load | Guideline |
|---|---|
| Small corpus (< 100 MB), local pipeline | 1–2 vCPU, 1–2 GB RAM |
| Medium corpus, PostgreSQL + Qdrant | 4 vCPU, 8–16 GB RAM |
| Large graph (tens of millions of records) | PostgreSQL with RAM headroom for pages; Qdrant with disk for vectors |
| LLM on CPU | Separate server/container; RustRAG waits for the provider |

RustRAG does not require a GPU. A GPU is needed only by the models (llama.cpp, embeddings).
