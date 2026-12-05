# Storage

RustRAG separates records, vectors, and the graph. You can start with a file workspace and later
move data to PostgreSQL, Qdrant, and Neo4j without changing retrieval code.

---

## Choosing a store

| Need | Recommendation |
|---|---|
| Local development, tests, single process | File workspace |
| Multiple processes or users | PostgreSQL |
| Large vector collection | PostgreSQL + Qdrant |
| Graph queries and tooling | PostgreSQL + Qdrant + Neo4j |
| Graph without Neo4j | PostgreSQL (records) + PostgreSQL graph |
| Offline / air-gapped environment | Files, local pipeline |

The file workspace is **single-writer**. PostgreSQL is the shared option. A read-only server
(`--vector-ann`) notices a save made by another process within about two seconds and reloads the
workspace; it rejects its own writes with 409.

---

## File workspace

```text
ws/
  meta.json              format, version, generation, counters, store bindings
  gen-<nanos>-<pid>/
    documents.jsonl
    chunks.jsonl
    entities.jsonl
    relations.jsonl
    vectors.bin
    doc_status.jsonl
    llm_cache.jsonl
    assets.jsonl
```

- `save` writes a complete generation, flushes every file and directory to disk, then atomically
  replaces `meta.json` — that is the commit point.
- A crash before the replacement leaves the previous generation.
- A generation that is missing the records file does not open as an empty workspace: it is an
  error.
- A reader whose generation was replaced during a read re-reads the new one.
- Old generations are not deleted automatically; clean them up manually after verification.

`meta.json` also stores the `vector_store` and `graph_store` markers. A workspace tagged
Qdrant/Neo4j without the corresponding configuration **fails with an error** rather than silently
working against an empty branch.

### Backup

Stop the writer and copy the directory as a whole (`meta.json` + active generation). For a running
server, `workspace copy` to PostgreSQL or a file copy after stopping is safer.

---

## PostgreSQL (records)

```bash
rustrag index --store-url 'postgres://user:pass@host:5432/rustrag' --workspace legal ./docs/*.md
rustrag query --store-url 'postgres://user:pass@host:5432/rustrag' --workspace legal "вопрос"
rustrag serve --store-url 'postgres://user:pass@host:5432/rustrag' --workspace legal
```

`--store-url` switches `index`, `query`, `workspace`, and `serve` to PostgreSQL. The workspace
name is validated and resolved inside the schema. You can specify the schema/name via
`postgres://.../db#workspace`, but the CLI usually uses `--workspace <name>`.

### Tables

| Table | Contents |
|---|---|
| `rustrag_workspace` | format, version, pipeline, counters |
| `rustrag_documents` | documents and insertion order |
| `rustrag_chunks` | chunks, BM25 terms, windows |
| `rustrag_entities` | entities and order |
| `rustrag_relations` | relations and order |
| `rustrag_vectors` | type, id, and f32 in `bytea` |
| `rustrag_doc_status` | document statuses |
| `rustrag_llm_cache` | bounded response cache |
| `rustrag_assets`, `rustrag_asset_blobs` | image metadata and bytes |

`save` reconciles natural keys and `content_hash` in a single transaction: it deletes vanished
rows, inserts new ones, and updates changed ones. Unchanged payloads are not rewritten. Vectors
are binary `bytea`, not JSON.

### Permissions

The user needs at least `CONNECT`, `USAGE` on the schema, and `SELECT/INSERT/UPDATE/DELETE` on
the `rustrag_*` tables. RustRAG creates the tables itself on first access.

### Backup

```bash
pg_dump -Fc -d rustrag -f rustrag.dump
pg_restore -d rustrag_new rustrag.dump
```

For a consistent copy, stop writes or use a database snapshot.

---

## Qdrant (vectors)

```bash
rustrag index --workspace ./data/ws/demo \
  --vector-url http://127.0.0.1:6333 --vector-prefix rustrag ./docs/*.md
```

- One collection per workspace: `<prefix>_<workspace>` (`rustrag_demo`) or an explicit
  `--vector-collection`.
- The collection name and the `vector_store` marker are stored in the workspace metadata.
- `save` scrolls the payload without vectors, compares the hash, upserts new/changed points, and
  deletes vanished ones.
- The date view passes an id filter into the payload in batches and sorts by `ord` to preserve the
  output order.
- Exact ranking is preserved; approximate search is only the explicit `--vector-ann`.

`RUSTRAG_QDRANT_API_KEY` sets the key. A collection without vectors while chunks are alive is not
created: a save that would leave the collection empty is rejected.

### ANN mode

`--vector-ann --vector-ann-limit 256` asks Qdrant for a bounded candidate set. This is a
**read-only mode**: indexing and edits respond with 409. Run a separate indexing service
(`rustrag-reindex`), and use this one only for queries.

### Date windows in the payload

A collection written before date windows appeared in the payload is backfilled once:

```bash
rustrag workspace sync-windows --workspace ./data/ws/demo \
  --vector-url http://127.0.0.1:6333 --vector-prefix rustrag \
  --graph-url postgres://postgres:pass@host:5432/rustrag
```

The command reads and writes only the payload; it does not read vectors. Without it, an ANN query
for a past date filters only locally.

---

## Neo4j (graph)

```bash
rustrag index --workspace ./data/ws/demo \
  --graph-url http://127.0.0.1:7474 --graph-database neo4j ./docs/*.md
```

- Credentials are only `RUSTRAG_NEO4J_USER` and `RUSTRAG_NEO4J_PASSWORD`.
- A password in the URL is rejected.
- Canonical nodes hold the topology; per-chunk occurrence nodes keep windows and sources;
  relations are edges between canonical nodes with insertion order.
- The graph is reconciled in a single transactional HTTP request.
- A graph with the old key format is rewritten once on the next save.
- A workspace with the `graph_store` marker opened without graph configuration fails before
  reading data.

---

## PostgreSQL graph

Instead of Neo4j, you can store the graph in PostgreSQL — URL scheme `postgres://`:

```bash
rustrag index --workspace ./data/ws/demo \
  --graph-url 'postgres://postgres:pass@host:5432/rustrag' ./docs/*.md
```

Tables:

| Table | Contents |
|---|---|
| `rustrag_graph_entity` | canonical entities |
| `rustrag_graph_occurrence` | entity occurrences by chunk and window |
| `rustrag_graph_relation` | relations |
| `rustrag_graph_degree` | node degree for graph overview |

Indexes: `(workspace, key)`, `(workspace, name)`, `(workspace, src|tgt)`, `(workspace, ord)`;
for label search, a `pg_trgm` trigram index. Saves go in batches of 2000 rows in a single
transaction, without giant queries. For large graphs (tens of millions of occurrence rows) this is
PostgreSQL's normal volume.

If `pg_trgm` cannot be installed, label search performs a scan of workspace names — slower, but
correct.

---

## `workspace` commands

### `info`

```bash
rustrag workspace info --workspace ./data/ws/demo
```

```json
{
  "workspace": "data/ws/demo",
  "storage": "files",
  "vector_store": null,
  "graph_store": null,
  "documents": 3,
  "chunks": 3,
  "entities": 9,
  "relations": 1,
  "vectors": 13,
  "earliest": "2020-01-01",
  "latest": null
}
```

### `list`

```bash
rustrag workspace list --root ./data/ws
rustrag workspace list --store-url 'postgres://...'
```

### `create`

```bash
rustrag workspace create --root ./data/ws --name contracts
rustrag workspace create --store-url 'postgres://...' --name contracts
```

Name: letters, digits, `_`, `-`.

### `copy` — files → PostgreSQL

```bash
rustrag workspace copy --source ./data/ws/demo \
  --store-url 'postgres://user:pass@host/db' --name demo
```

`--force` replaces a non-empty target workspace. Vectors and the graph can be sent straight to
Qdrant/Neo4j via `--vector-url`/`--graph-url`.

### `adopt` — move vectors and/or graph

```bash
rustrag workspace adopt --workspace ./data/ws/demo \
  --vector-url http://127.0.0.1:6333 \
  --graph-url http://127.0.0.1:7474
```

The `vector_store`/`graph_store` markers are written to `meta.json`. After `adopt`, open the
workspace with the same parameters, otherwise it refuses to work.

### `delete` — delete the workspace and its stores

```bash
rustrag workspace delete --workspace ./data/ws/demo \
  --vector-url http://127.0.0.1:6333 \
  --graph-url http://127.0.0.1:7474 --yes
```

Deletes the directory/rows, the Qdrant collection, and the Neo4j/PostgreSQL graph. Without
`--yes` the command refuses.

### `sync-windows`

See the Qdrant section.

---

## Backup and restore

| Store | Copy | Restore |
|---|---|---|
| Files | Entire workspace directory with the writer stopped | Copy back |
| PostgreSQL | `pg_dump -Fc` | `pg_restore` into a new DB |
| Qdrant | Collection snapshot (`POST /collections/{name}/snapshots`) | Upload the snapshot |
| Neo4j | `neo4j-admin database dump` | `neo4j-admin database load` |
| Settings/users | `<data dir>/.rustrag/` | Copy back |

Restore order: records first (files/PostgreSQL), then Qdrant and the graph, then settings. After
restoring, check `workspace info`, `query`, and `/health`.

Vectors and the graph can be recreated from records: `workspace adopt` moves them anew. This is
more reliable than restoring an inconsistent snapshot.

---

## Store diagnostics

| Symptom | Check |
|---|---|
| `workspace has vector_store qdrant but no vector configuration` | Pass `--vector-url` (and prefix/collection). |
| `404` when scrolling Qdrant | The collection was deleted or is unavailable; don't ignore it — it is an error. |
| Save rejected: collection is empty | Check that chunks/entities are alive and Qdrant responds. |
| PostgreSQL: relation does not exist | The user lacks schema permissions or the DB is wrong. |
| Graph empty in WebUI | The graph is in another store/workspace, or `--graph-url` is missing. |
| Slow graph | Check the `rustrag_graph_*` indexes, `pg_trgm`, and `max_nodes` size. |
| File workspace "busy" | Single writer: stop the second process. |
