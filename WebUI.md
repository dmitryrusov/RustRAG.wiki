# Web UI

The React WebUI is compiled into the binary as a compressed bundle and served from memory.
A separate frontend server is not needed.

---

## Addresses

| Address | Purpose |
|---|---|
| `http://<host>:8080/` | Main interface. |
| `http://<host>:8080/webui/` | The same interface at the historical path. |
| `http://<host>:8080/login` | Login page. |
| `http://<host>:8080/admin` | Administration. |
| `http://<host>:8080/workspace` | Alternative entry point. |
| `http://<host>:8080/health` | Server status. |

---

## Login

If no token is set, the server is open: no login page is required. If
`RUSTRAG_API_TOKEN` or `RUSTRAG_API_TOKEN_FILE` is set:

1. Open `/` — the app redirects to `/login?next=...`.
2. Enter your name and password.
   - To log in with a token, leave the **name empty**, the password is the token.
   - For a local account — the name and password created at `/admin`.
   - For LDAP/AD — the domain name and password; the account appears in the list marked `ldap`.
3. After a successful login, an HttpOnly cookie `rustrag_token` is set (8 hours) and
   you are returned to the original page.

The login page shows the reason for refusal: wrong password, no access, directory
unavailable. If the number of attempts is exceeded — a lockout message.

First administrator: log in **with the token** (empty name), create users at
`/admin` → "Users". The token remains the master key.

---

## Workspace switcher

The server injects a small workspace selector into the page:

- the list comes from `GET /workspaces` (only those readable);
- the selection is stored in `localStorage["rustrag.workspace"]`;
- all same-origin requests receive the `RUSTRAG-WORKSPACE: <name>` header;
- switching reloads the page.

The scoped API `/workspaces/{name}/...` works independently of the selector: the name is set in the path.

---

## Documents

The documents page shows one record per source/edition:

- `content_summary` — the first ~160 characters;
- `content_length`, `chunks_count`;
- `status` (`pending`, `parsing`, `processing`, `analyzing`, `processed`, `failed`);
- `error_msg` for errors;
- `file_path`, `metadata` (work, code, dates);
- `track_id` — the asynchronous upload identifier.

Actions:

| Action | What happens |
|---|---|
| Upload file | `POST /documents/upload`; text/Markdown/DOCX, PDF — with a sidecar. |
| Paste text | `POST /documents/text` (a form in the interface). |
| Scan directory | `POST /documents/scan`; the server looks for supported files in the data directory. |
| Retry failed | `POST /documents/reprocess_failed`; the source file must be available. |
| Cancel queue | `POST /documents/cancel_pipeline`; the current document runs to completion. |
| Delete | `DELETE /documents/delete_document`; only the document's unique records are deleted. |
| Clear everything | `DELETE /documents`. |

Statuses are updated by polling `POST /documents/paginated`; status filtering and sorting
are available in the interface. The pipeline can process one document at a time; the queue is limited by
`RUSTRAG_QUEUE_JOBS` and `RUSTRAG_QUEUE_MB`.

---

## Graph

The graph page:

- starts the overview from the most connected entity;
- shows neighbors at a given depth (`max_depth`, 1–10);
- limits the number of nodes (`max_nodes`, 1–5000);
- supports label search, popular labels and an entity existence check;
- allows editing, creating, merging and deleting entities and relations.

On a server with a PostgreSQL graph and `--vector-ann`, the graph is read by keys: overview,
label list and search go to the database instead of loading the whole graph into memory. For label search
the `pg_trgm` trigram index is used if the extension can be installed; otherwise —
a scan of workspace names.

The `/graphs` response contains `nodes`, `edges`, `is_truncated`. If `is_truncated: true`,
increase `max_nodes` or choose a specific label.

---

## Search

The interface offers:

- modes `local`, `global`, `hybrid`, `mix`, `naive`;
- a streaming response (`/query/stream`);
- context with `[n]` references;
- citations and (optionally) fact checking;
- the token budget and the number of candidates — from the query settings.

If no LLM is configured, the retrieved context is shown instead of an answer, with an explicit note
that it was not generated.

---

## Administration

`/admin` contains three tabs. The server-rendered admin page currently uses Russian tab
labels: **Запросы** (Queries), **Сервер** (Server) and **Пользователи** (Users).

### "Queries"

Defaults of `POST /query`: mode, `top_k`, `chunk_top_k`, `threshold`, token budgets,
`hybrid_search`. They apply immediately, without a restart. Values are validated: the sum
of entities and relations must leave at least 2000 tokens for chunks.

### "Server"

All 87 settings that the server takes from arguments and the environment:

- LLM, citation judge, embeddings, reranker, VLM, PDF parser;
- Qdrant, graph (PostgreSQL/Neo4j);
- indexing, queue, body limit, dictionary;
- address, CORS, authorization, LDAP.

For each field you can see the source of the value (page, argument, variable, default),
the flag, the variable, a hint and a reset button. There is **"Check connection"** and
**"Restart server"** (with `RUSTRAG_RESTART_SUPERVISED=1`). Saved values
apply on the next start and override arguments/variables. Secrets are write-only.

### "Users"

- creating local users (name 3–32 characters: `a-z`, `0-9`, `.`, `_`, `-`;
  password ≥ 8 characters);
- roles `admin` and `viewer`;
- enable/disable, change password, delete;
- workspace permissions (create/read/update/delete) with `*` and `prefix*` patterns;
- a list of LDAP accounts marked `ldap`.

The role does not change on update: to change the role, delete and recreate the user
(or use LDAP groups).

---

## Branding and customization

`GET /ui/customization` returns the fixed RustRAG brand. The WebUI is built
in advance and lives in `data/webui.bundle.gz`; changing the interface requires frontend
tooling and rebuilding the bundle (`harness/gen_webui_bundle.py`).

Server-side appearance settings (title, description) are served in `/auth-status` as
`webui_title` and `webui_description`.

---

## If the interface does not open

| Symptom | Cause and solution |
|---|---|
| Redirects to `/login` in a loop | Missing/expired cookie; log in again, check the system clock. |
| 401 on all requests | No token in the request; log in or pass `Authorization`. |
| 403 on save | No admin role, foreign `Origin`, or a workspace rule denies it. |
| Empty document list | A different workspace is selected; check the selector and `RUSTRAG-WORKSPACE`. |
| Graph is empty | No entities/relations (indexing without `--pipeline`/`--llm`) or the wrong workspace is selected. |
| Answer without text | No LLM configured or it returned an error; see `llm_error` and `/health`. |
| Old settings in the browser | Clear `localStorage`/cookies for the host; `lightrag*` keys are migrated once automatically. |
