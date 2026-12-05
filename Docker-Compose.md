# Docker Compose

`deploy/compose.yml` brings up the application, two models, Qdrant, PostgreSQL and an
OpenAI-compatible gateway. One file — the whole stack.

---

## Components

| Component | Container | Address |
|---|---|---|
| RustRAG (REST + WebUI) | `rustrag` | `http://127.0.0.1:18080` |
| Gemma 4 E4B (llama.cpp) | `rustrag-llm` | `http://127.0.0.1:18081/v1` |
| USER-bge-m3 (deepvk) | `rustrag-embed` | `http://127.0.0.1:18082/v1` |
| Qdrant | `rustrag-qdrant` | `http://127.0.0.1:6333` |
| PostgreSQL (graph and records) | `rustrag-postgres` | `127.0.0.1:55432` |
| OpenAI gateway | `rustrag-openai` | `http://127.0.0.1:18083/v1` |
| Reindex (the `reindex` profile) | `rustrag-reindex` | `http://127.0.0.1:18084` |
| Graph (the `graph` profile) | `rustrag-graph` | `http://127.0.0.1:18086` |
| LDAP test bench (the `ldap` profile) | `rustrag-ldap`, `rustrag-openldap` | `http://127.0.0.1:18088` |

Inside the network RustRAG reaches Qdrant at `http://qdrant:6333`, the graph at
`postgres://postgres:rustrag-pg@postgres:5432/rustrag`, and the models at
`http://llm:8080/v1` and `http://embed:8000/v1`.

---

## Requirements

- Docker Desktop / Docker Engine with Compose v2;
- for the models — an NVIDIA GPU and `gpus: all` support (otherwise remove `gpus` and use the
  CPU variants of the images);
- free ports `18080–18088`, `6333`, `6334`, `55432`;
- ~10 GB of disk for models and images;
- the external docker volumes `rustrag-gemma` and `rustrag-user` with the model files.

---

## First run

```powershell
cd RustRAG
docker compose -f deploy/compose.yml up -d --build
docker compose -f deploy/compose.yml ps
```

First run:

- builds `rustrag:0.66.0` from the release `.deb` (downloads it from GitHub Releases and verifies
  the SHA-256 pinned in `deploy/Dockerfile`);
- builds `sdrag-frida-embed:latest`;
- pulls Qdrant, PostgreSQL and Python;
- creates the default workspace (`RUSTRAG_WORKSPACE`, `gost` by default).

The `rustrag` image is a **release** one: tag `v0.66.0`, with no changes after the tag.
`docker compose up --build` does not rebuild it from source.

### Build from the current code

```powershell
docker compose -f deploy/compose.yml -f deploy/compose.source.yml up -d --build rustrag
```

`compose.source.yml` builds the service from `deploy/Dockerfile.reindex` into the image
`rustrag:source`:

- `RUSTRAG_PROFILE=release` (default) — ≈6 minutes;
- `RUSTRAG_PROFILE=fast` — no LTO, ≈2 minutes.

After the release both builds report `rustrag 0.66.0`; after the first change the only difference
is in the content (`rustrag:source` is built from `src`).

---

## Variables

Compose reads `.env` or environment variables. The main ones:

| Variable | Default | Purpose |
|---|---|---|
| `RUSTRAG_WORKSPACE` | `gost` | Default workspace (entrypoint and gateway). |
| `RUSTRAG_QDRANT_URL` | `http://qdrant:6333` | Qdrant inside the network. |
| `RUSTRAG_GRAPH_URL` | `postgres://postgres:rustrag-pg@postgres:5432/rustrag` | Graph. |
| `RUSTRAG_LLM_BASE_URL` | `http://llm:8080/v1` | LLM. |
| `RUSTRAG_LLM_MODEL` | `gemma-4-e4b` | Model. |
| `RUSTRAG_EMBEDDING_URL` | `http://embed:8000/v1` | Embeddings. |
| `RUSTRAG_EMBEDDING_MODEL` | `user-bge-m3` | Embedding model. |
| `RUSTRAG_EMBEDDING_DIM` | `1024` | Dimensions. |
| `PG_PASSWORD` | `rustrag-pg` | PostgreSQL password. |
| `BRIDGE_API_KEY` | — | OpenAI gateway key (required for the gateway). |
| `RUSTRAG_API_TOKEN` | — | API token (≥ 16 characters). |
| `RUSTRAG_API_TOKEN_FILE` | — | File with the token. |
| `RUSTRAG_CORS_ORIGINS` | — | Allowed origins. |
| `RUSTRAG_LDAP_*` | — | Directory login. |

`BRIDGE_API_KEY` is required: without it the gateway does not start. It accepts
`Authorization: Bearer <key>` or `api-key`.

---

## Volumes

| Volume | Purpose |
|---|---|
| `rustrag_rustrag-workspaces` | File workspaces; **external**, `down -v` does not remove it. |
| `rustrag_qdrant-data` | Qdrant. |
| `rustrag_pg-data` | PostgreSQL. |
| `rustrag-gemma`, `rustrag-user` | Models; external. |
| `rustrag_ldap-data`, `rustrag_ldap-config`, `rustrag_rustrag-ldap-data` | Test LDAP. |

`down -v` removes `qdrant-data` and `pg-data` but not the external workspace volume. To wipe the
workspaces as well:

```powershell
docker run --rm -v rustrag_rustrag-workspaces:/w alpine sh -c "rm -rf /w/*"
```

---

## Profiles

### `reindex` — indexing

```powershell
docker compose -f deploy/compose.yml --profile reindex up -d --build
```

`rustrag-reindex` (port 18084) is a separate service for bulk writes. During indexing the main
`rustrag` and `rustrag-reindex` must not write to the same workspace: keep only reindex.

### `graph` — graph only

```powershell
docker compose -f deploy/compose.yml --profile graph up -d
```

`rustrag-graph` (port 18086) opens the WebUI on the PostgreSQL graph. It starts with
`--vector-ann`, so it reads the graph by keys without loading all vectors.

### `ldap` — test directory

```powershell
powershell -File deploy\ldap\init.ps1
docker compose -f deploy\compose.yml --profile ldap up -d --build openldap rustrag-ldap
```

Login page: `http://127.0.0.1:18088/`, the directory `ldap://127.0.0.1:18389`
(`ldaps://127.0.0.1:18636`), the base `dc=rustrag,dc=test`. Accounts and passwords are
in `deploy/ldap/.generated/` (not committed to git). For details, see [Access and Users](Auth-and-Users).

---

## Authorization

By default `rustrag` is open. `deploy/compose.auth.yml` enables the token for RustRAG,
the OpenAI gateway and the graph page:

```powershell
powershell -File deploy\auth-init.ps1        # creates deploy\secrets\api-token
docker compose -f deploy/compose.yml -f deploy/compose.source.yml -f deploy/compose.auth.yml up -d --no-deps --force-recreate rustrag
```

The token is mounted read-only; it is not in the container environment.

Every subsequent `up` of these services must list the same three files, otherwise the service
comes up open again.

Without a token, `/health`, `/auth-status`, `/login`, pages and files are public; everything else
returns 401. In the browser, open `http://127.0.0.1:18080/`, leave the name empty and enter the
token in the password field. Scripts send `Authorization: Bearer <token>` or `X-API-Key: <token>`.

To change the token: `auth-init.ps1 -Force` and recreate the services. All sessions end.
`rustrag-reindex` stays open: the indexing driver has no token.

---

## Settings page and restart

`/admin` → "Server" edits everything the server takes from arguments and the environment. The
compose services run with `RUSTRAG_RESTART_SUPERVISED=1` and `restart: unless-stopped`, so the
"Restart server" button stops the process and Docker brings it back up with the saved values.

The saved values live in `/data/workspaces/.rustrag/server.json` on the `rustrag-workspaces`
volume. To start without them, add `RUSTRAG_IGNORE_STORED_SETTINGS=1` to the service.

Arguments from `command:` are shown with the "launch argument" source; a saved value overrides
them — after an edit on the page the compose file no longer describes the actual configuration.

---

## OpenAI-compatible gateway

RustRAG does not serve `/v1/chat/completions` itself; `rustrag-openai` is provided for that.

| Field | Value |
|---|---|
| Base URL | `http://<host>:18083/v1` |
| API key | `BRIDGE_API_KEY` (`Authorization: Bearer <key>` or `api-key`) |
| Model | `rustrag` (the `gost` workspace), `rustrag:<workspace>` or the workspace name |

```powershell
$body = @{
  model    = "rustrag:gost"
  messages = @(@{ role = "user"; content = "Что распространяется на сталь по ГОСТ 5949-75?" })
} | ConvertTo-Json -Compress
[IO.File]::WriteAllText("$PWD\openai.json", $body, (New-Object Text.UTF8Encoding($false)))

curl.exe -s -X POST http://127.0.0.1:18083/v1/chat/completions `
  -H "Authorization: Bearer $env:BRIDGE_API_KEY" `
  -H "Content-Type: application/json" --data-binary "@$PWD\openai.json"
```

The gateway supports stream and non-stream, `/v1/models`, `/v1/models/{id}` and the legacy
`/v1/completions`. Limitations:

- only the last `user` message is used;
- history and `system` do not affect retrieval;
- tools, vision and embeddings are not supported.

If the application speaks the Ollama protocol, the gateway is not needed: `http://<host>:18080`,
model `gemma-4-e4b`, endpoint `/api/chat`.

---

## Verification

```powershell
powershell -ExecutionPolicy Bypass -File deploy\smoke.ps1
```

The smoke test checks Qdrant, PostgreSQL, LLM, USER-bge-m3, RustRAG and the OpenAI gateway.
No documents need to be in the index. `BRIDGE_API_KEY` must be set in the environment.

Before resuming indexing:

```powershell
powershell -ExecutionPolicy Bypass -File deploy\smoke-reindex.ps1
```

The `reindex` profile is required: the script indexes three chunks into the `gost_smoke` test
workspace through the LLM and looks in the `rustrag-llm` logs for signs of slot context overflow.

---

## Maintenance

```powershell
docker compose -f deploy/compose.yml logs -f rustrag
docker compose -f deploy/compose.yml logs -f rustrag-postgres
docker compose -f deploy/compose.yml down          # workspaces are preserved
docker compose -f deploy/compose.yml down -v       # removes the qdrant/pg volumes
```

Upgrade:

1. Stop the services.
2. Back up the volumes/database.
3. Update the `RUSTRAG_VERSION` tag and the SHA-256 in `deploy/Dockerfile`, or rebuild
   `rustrag:source`.
4. Start and check `/health`.

Updating a Qdrant collection that was written before windows appeared in the payload:

```powershell
docker run --rm --network rustrag_default -v rustrag_rustrag-workspaces:/data/workspaces `
  --entrypoint rustrag rustrag:source workspace sync-windows --workspace /data/workspaces/gost `
  --vector-url http://qdrant:6333 --vector-prefix rustrag `
  --graph-url postgres://postgres:rustrag-pg@postgres:5432/rustrag
```

This reads and writes only the payload; vectors are not read.

---

## Common problems

| Symptom | Solution |
|---|---|
| `rustrag` does not start: LLM/embed unhealthy | Check `docker compose ps`, the model logs, GPU availability and the volumes. |
| Port already in use | Change the port mapping in compose or free the port. |
| The gateway does not start | `BRIDGE_API_KEY` is not set. |
| 401 after enabling auth | Pass the token; check that all three compose files were recreated. |
| Indexing runs forever | Check the LLM slots, `--llm-concurrency`, the context and the logs. |
| Qdrant is empty after a restart | Check the `qdrant-data` volume and `docker compose down -v` in the history. |
| The model cannot be read from Windows | Keep the GGUF in a native volume, not in a bind mount (9p is slow). |

For a full production stack, see the deployment notes in `deploy/README.en.md`.
