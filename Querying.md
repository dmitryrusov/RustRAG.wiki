# Querying

A query passes through BM25, the knowledge graph and vectors, then the context is rendered with
`[n]` references and fitted to the token budget. If an LLM is configured, it generates the
answer; otherwise the context itself is returned with an honest `llm_generated: false` flag.

---

## CLI: `rustrag query`

```bash
rustrag query --workspace ./data/ws/demo [OPTIONS] <QUERY>
```

| Flag | Default | Purpose |
|---|---|---|
| `--workspace` | required | Directory or name when `--store-url` is used. |
| `--store-url` | — | PostgreSQL. |
| `--vector-url`, `--vector-prefix`, `--vector-collection` | — | Qdrant. |
| `--vector-ann`, `--vector-ann-limit` | off, 64 | Approximate search. |
| `--graph-url`, `--graph-database` | — | PostgreSQL or Neo4j graph. |
| `--as-of` | today | Validity date (`YYYY-MM-DD` or `DD.MM.YYYY`). |
| `--all-dates` | off | Ignore validity windows. |
| `--top` | `5` | How many BM25 hits to print. |
| `--phrases` | off | Bigrams; must match indexing. |
| `--mode` | `mix` | `local`, `global`, `hybrid`, `mix`, `naive`. |
| `--bm25-only` | off | Lexical search only. |
| `--embedding-*` | env | Provider for the query in a provider workspace. |

Example:

```powershell
.\rustrag.exe query --workspace .\data\ws\demo --mode mix --top 3 `
  "Какие условия расторжения договора аренды?"
```

CLI response:

```json
{
  "workspace": "data\\ws\\demo",
  "query": "Какие условия расторжения договора аренды?",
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
    "entities": ["Расторжение"],
    "relations": ["ГОСТ -> ГОСТ 5949-75"],
    "chunks": ["chunk-...", "chunk-..."]
  }
}
```

`hits` — the BM25 result; `retrieval` — what the graph and vectors additionally selected.
The CLI does not call an LLM: it is a retrieval inspection tool.

---

## Modes

| Mode | What it uses | When to choose |
|---|---|---|
| `local` | Low-level keys → entities → their chunks | A question about a specific object, person, or term. |
| `global` | High-level keys → relations → their chunks | A question about relationships, causes, links between concepts. |
| `hybrid` | Entities + relations | You need both objects and relations, but without vectors. |
| `mix` | Entities + relations + vector chunks | The universal default mode. |
| `naive` | Vector chunks only | "Flat" semantic search, without the graph. |

The analyzer computes the keywords:

- **low-level** — legal identifiers, article numbers, GOSTs, surnames,
  exact designations;
- **high-level** — lemmas of the query body.

You can pass your own lists to `/query/data`: `hl_keywords`, `ll_keywords`.

---

## HTTP API: `POST /query`

```json
{
  "query": "Какие условия расторжения договора аренды?",
  "mode": "mix",
  "top_k": 40,
  "chunk_top_k": 20,
  "max_total_tokens": 12000,
  "max_entity_tokens": 1500,
  "max_relation_tokens": 2500,
  "only_need_context": false,
  "fact_check": false
}
```

| Field | Default | Purpose |
|---|---|---|
| `query` | required | The question text. |
| `mode` | from settings (`mix`) | Search mode; `bypass` for `/query/data`. |
| `top_k` | 40 | Entity/relation candidates. |
| `chunk_top_k` | 20 | Chunk candidates. |
| `max_total_tokens` | 12000 | Context budget. |
| `max_entity_tokens` | 1500 | Part of the budget for entities. |
| `max_relation_tokens` | 2500 | Part of the budget for relations. |
| `only_need_context` | false | Return the context without calling the LLM. |
| `fact_check` | false | Verify citations with a judge. |
| `hl_keywords`, `ll_keywords` | — | Your own keywords. |

Response:

```json
{
  "response": "Ответ модели или отрендеренный контекст...",
  "response_time": 0.0818,
  "llm_generated": true,
  "llm_error": null,
  "citations": {
    "reference_count": 2,
    "cited": [1],
    "invalid": [],
    "uncited": [2],
    "supported": [1],
    "unsupported": [],
    "content_checked": true,
    "verified": true
  },
  "fact_check": null
}
```

### When `llm_generated: false`

- No LLM is configured — the context is returned with the heading
  `**Retrieved context (no LLM is configured):**`.
- A query with `only_need_context: true`.
- The context is empty — `"No relevant context found in this workspace."`.
- The provider returned an error — the context is returned with
  `**Retrieved context (LLM request failed):**` and a populated `llm_error`.

RustRAG never passes off retrieved context as a generated answer.

### `POST /query/data`

Returns a structured result without generation: `status`, `message`, `data`
(`entities`, `relationships`, `chunks`, `references`) and `metadata` (mode, keywords,
processing counters).

```json
{
  "status": "success",
  "message": "Query processed successfully",
  "data": {
    "entities": [
      {
        "entity_name": "Арендатор",
        "entity_type": "concept",
        "description": "Арендатор вносит плату...",
        "source_id": "chunk-...",
        "file_path": "docs/lease.md",
        "created_at": ""
      }
    ],
    "relationships": [],
    "chunks": [
      {
        "content": "...",
        "file_path": "docs/lease.md",
        "chunk_id": "chunk-...",
        "reference_id": "1"
      }
    ],
    "references": [
      {"reference_id": "1", "file_path": "docs/lease.md"}
    ]
  },
  "metadata": {
    "query_mode": "mix",
    "keywords": {"high_level": ["аренда"], "low_level": ["аренда"]},
    "processing_info": {
      "total_entities_found": 4,
      "total_relations_found": 1,
      "entities_after_truncation": 4,
      "relations_after_truncation": 1,
      "merged_chunks_count": 2,
      "final_chunks_count": 2
    }
  }
}
```

`mode: "bypass"` returns empty arrays and echoes the passed keywords.

### `POST /query/stream`

An NDJSON stream. Each line is a separate JSON object:

```text
{"llm_generated":true}
{"response":"По "}
{"response":"договору..."}
{"citations":{...}}
{"response_time":1.42}
```

Order: the `llm_generated` announcement, `response` deltas, if present `citations`,
then `response_time`. On a provider error, `{"error":"..."}` arrives followed by the context
marked `llm_generated:false`. `fact_check` is not supported in streaming mode (400).
A client disconnect cancels generation.

### Scoped query

`POST /workspaces/{name}/query` returns retrieval only: `as_of`, `bm25`, `retrieval`,
optionally `context`. The LLM is not called, which is convenient for debugging and external pipelines.

```json
{
  "query": "сталь",
  "mode": "mix",
  "top_k": 3,
  "include_context": false
}
```

```json
{
  "as_of": "2026-12-06",
  "bm25": [
    {"chunk_id":"chunk-...","document_id":"doc-...","file_path":"docs/gost.md","score":0.953,"valid_from":"2020-01-01","valid_to":null}
  ],
  "retrieval": {
    "entities": [{"name":"ГОСТ","rank":1}],
    "relations": [{"src":"ГОСТ","tgt":"ГОСТ 5949-75","rank":1,"weight":1.0}],
    "chunks": [{"chunk_id":"chunk-...","source":"docs/gost.md","content":"..."}]
  }
}
```

---

## Dates and editions

- By default, a query sees only records valid **today**.
- `as_of`/`--as-of` opens the view as of a date.
- `all_dates`/`--all-dates` disables the filter.
- The window is inherited by the document; a later edition closes the previous one.
- In PostgreSQL, date views are filtered in SQL; in a file workspace — in memory.

```bash
rustrag query --workspace ./data/ws/law --as-of 2024-01-01 "статья 395"
rustrag query --workspace ./data/ws/law --all-dates "статья 395"
```

---

## Citations and fact checking

The model receives the context with `reference_id` and must cite sources as `[1]`,
`[2]`. After the answer, RustRAG checks:

- reference numbers are in range;
- which references were used and which were not;
- lexical support of statements by the chunk.

`citations` fields: `reference_count`, `cited`, `invalid`, `uncited`, `supported`,
`unsupported`, `content_checked`, `verified`.

`fact_check: true` additionally asks an LLM judge to verify each
"sentence — chunk" pair. The judge can be a separate model (`RUSTRAG_JUDGE_*`); if it
fails, the main LLM is used. Report: `checks` (reference, sentence, verdict, reason),
`errors`, `skipped`.

---

## Context budget

The context is assembled in this order:

1. entities — up to `max_entity_tokens`;
2. relations — up to `max_relation_tokens`;
3. chunks — everything left of `max_total_tokens`.

Practice:

- the model window must fit `max_total_tokens + question + answer`;
- for a model with a 16k window, `max_total_tokens ≈ 6000–12000` is convenient;
- if answers are cut off or the model complains about the context, reduce the budget and
  `llm.max_tokens`;
- if the answer has no evidence, increase the chunk share (reduce entity/relation);
- `top_k` and `chunk_top_k` affect completeness but not the budget directly.

---

## Reranker

If `RUSTRAG_RERANK_URL` is configured, the selected chunks are rescored by an external model.
`rerank.min_score` discards weak ones. On error or timeout the order stays the same
(fail-open), the query does not fail.

---

## Ollama-compatible access

```bash
curl -s http://127.0.0.1:8080/api/chat -H "Content-Type: application/json" -d '{
  "model": "rustrag",
  "messages": [{"role":"user","content":"Что сказано про сталь?"}],
  "stream": false
}'
```

Response:

```json
{
  "model": "gemma-4-e4b",
  "created_at": "2026-12-06T...",
  "message": {"role": "assistant", "content": "..."},
  "done": true
}
```

`/api/generate` accepts `prompt`; `/api/tags` and `/api/ps` advertise the model,
`/api/version` returns a compatible Ollama version. Message history and `system`
do not affect RAG: the last `user` message is used. Tools, vision and embeddings
are not supported.

---

## Tuning quality

| Symptom | What to change |
|---|---|
| Finds exact numbers but not meaning | Enable/verify embeddings, `mix` mode. |
| Finds meaning but loses GOST/article | Keep `mix` or `hybrid`, enable `--phrases`, check `keywords`. |
| Too much irrelevant content | Reduce `top_k`/`chunk_top_k`, raise `threshold`, enable the reranker. |
| Answer without citations | Increase the chunk share, reduce entity/relation, check the model prompt. |
| Answer truncated | Reduce `max_total_tokens`, increase `llm.max_tokens`, check the model window. |
| Slow | Reduce `top_k`, enable ANN, reduce `max_total_tokens`, cache answers. |
| No results for a date | Check `valid_from`/`valid_to`, try `--all-dates`. |
