# Migration

RustRAG imports existing LightRAG and GraphRAG stores. Migration is **one-way**: there is no
export back to LightRAG. The import preserves LightRAG identifiers (`doc-...`, `chunk-...`), so a
migrated chunk and a chunk reindexed later remain one record. BM25 terms are rebuilt by the local
analyzer.

---

## Supported sources

| Source | `--format` | What it reads |
|---|---|---|
| LightRAG working directory | `files` (default) | JSON KV, GraphML, NanoVectorDB. |
| LightRAG PostgreSQL | `postgres` | `LIGHTRAG_*` tables, filtered by `workspace`. |
| LightRAG Qdrant | `qdrant` | `lightrag_vdb_chunks`, `_entities`, `_relationships` collections. |
| LightRAG Neo4j | `neo4j` | Graph; added to a workspace that already has chunks. |
| LightRAG MongoDB | `mongodb` | `{workspace}_vdb_*`, `full_docs`, `text_chunks`, `doc_status`, `llm_response_cache`. |
| GraphRAG | `graphrag` | Parquet/CSV/JSON `create_final_*`; document and chunk ids are recomputed. |
| GraphRAG Parquet | `parquet` | The same, Parquet only. |

`mongodb` requires the `migrate-mongodb` feature, `parquet`/Parquet requires `migrate-parquet`.
Release packages include both; a regular debug build does not.

---

## Flags

| Flag | Purpose |
|---|---|
| `--source` | Directory, PostgreSQL/Qdrant/Neo4j/MongoDB URL, or GraphRAG directory. |
| `--workspace` | Target workspace (created if absent). |
| `--source-workspace` | `workspace` value in the source / `workspace_id` / Neo4j label / Mongo prefix. |
| `--collection-suffix` | Suffix of the three Qdrant collections (`text_embedding_3_small_1536d`). |
| `--neo4j-database` | Neo4j database, default `neo4j`. |
| `--work`, `--code` | Defaults for documents without their own. |
| `--edition` | Default validity start date (`YYYY-MM-DD`). |
| `--dry-run` | Parse and print a report without writing. |
| `--force` | Merge into a non-empty workspace. |
| `--phrases` | Bigrams in BM25 (must match future queries). |

---

## From a LightRAG working directory

```bash
rustrag migrate --source ./lightrag_data --workspace ./data/ws/imported
rustrag migrate --source ./lightrag_data --workspace ./data/ws/imported --dry-run
```

The importer reads JSON KV, the GraphML graph, and NanoVectorDB vectors. `--dry-run` validates
the source and prints a report without writing.

---

## From PostgreSQL

```bash
rustrag migrate --format postgres \
  --source 'postgres://user:pass@host:5432/lightrag' \
  --source-workspace legal \
  --workspace ./data/ws/legal
```

- Each table is filtered by LightRAG's `workspace` column.
- The source is opened **read-only**.
- Entities and relations are read from `LIGHTRAG_VDB_*`, not from the AGE graph.
- Only one embedding dimension is kept; the rest are dropped and counted in the report.
- The password is masked in all reports.

---

## From Qdrant

```bash
rustrag migrate --format qdrant \
  --source http://127.0.0.1:6333 \
  --collection-suffix text_embedding_3_small_1536d \
  --source-workspace legal \
  --workspace ./data/ws/legal
```

Without `--collection-suffix`, the server must contain exactly one complete `lightrag_vdb_*`
triplet; otherwise the importer refuses to guess.

Details:

- Qdrant has no document KV — documents are reconstructed from the chunk payload;
- entity types become `UNKNOWN`;
- relation weights are rebuilt from distinct source chunks.

---

## From Neo4j

```bash
# First import chunks from files, PostgreSQL, or Qdrant.
rustrag migrate --format neo4j \
  --source http://127.0.0.1:7474 \
  --source-workspace legal \
  --workspace ./data/ws/legal
```

Neo4j stores only entities and relations. The importer refuses a workspace without chunks: a
graph without source chunks cannot be queried consistently. Edges are undirected and collapse
into one sorted pair. Existing names and pairs are skipped; vectors are not touched.

Credentials — `RUSTRAG_NEO4J_USER` and `RUSTRAG_NEO4J_PASSWORD`.

---

## From MongoDB

```bash
rustrag migrate --format mongodb \
  --source 'mongodb://user:pass@host:27017/lightrag' \
  --source-workspace legal \
  --workspace ./data/ws/legal
```

Documents come from `full_docs` and `text_chunks`, the graph from the vector payloads. In
LightRAG's MongoDB layout there is no graph store; if needed, add the graph via
`--format neo4j`. Missing collections are skipped and counted; a source without a single
`vdb_*` collection is an error.

---

## From GraphRAG

```bash
rustrag migrate --format graphrag \
  --source ./graphrag/output \
  --workspace ./data/ws/graphrag
```

- GraphRAG ids are content hashes; the importer recomputes document and chunk ids from the text
  and matches `document_ids` / `text_unit_ids`.
- Tables are read first as Parquet, then CSV, then JSON.
- LanceDB vectors and community reports are not imported.

---

## Side files: statuses and cache

`kv_store_doc_status.json` / `LIGHTRAG_DOC_STATUS` and
`kv_store_llm_response_cache.json` / `LIGHTRAG_LLM_CACHE` are optional side data.

- Statuses are set after documents are added; an unknown status is skipped and counted.
- Cache rows keep LightRAG's original "flat" key. This is **stored data**, not hits for the
  RustRAG key `args_hash(model, system, question, context)`; the report says this once.

---

## Recommended sequence

1. `--dry-run` and review the report: documents, chunks, entities, relations, vectors, skipped
   rows, dimension changes.
2. Import into a **new** file workspace.
3. Check `workspace info` and a few `query` calls.
4. If shared access is needed — `workspace copy` to PostgreSQL.
5. If needed — `workspace adopt` to Qdrant and Neo4j.
6. When changing the embedding model — reindex rather than mixing spaces.

A provider-embeddings workspace records the binding and dimension; indexing a different space is
rejected.

---

## Migration report

Typical report fields:

- `documents`, `chunks`, `entities`, `relations`, `vectors` — imported;
- `skipped`, `errors` — skipped and why;
- `dimensions` — which dimensions were encountered and which were kept;
- `workspace` — target workspace;
- warnings about side data and id recomputation.

With `--dry-run`, the report is printed but nothing is written.

---

## Limitations

- There is no export back to LightRAG.
- The import does not call the LLM and does not re-extract the graph: it moves what is there.
- A Qdrant source contains no documents — they are reconstructed.
- Neo4j requires chunks to be imported already.
- MongoDB contains no LightRAG graph.
- GraphRAG does not transfer community reports or LanceDB.
