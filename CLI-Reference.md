# CLI Reference

One binary, 17 commands. The global flag `--dict <PATH>` (or `RUSTRAG_DICT`) sets the
lemmatizer dictionary for all commands that need it.

```text
rustrag [--dict <PATH>] <COMMAND>
```

| Command | Purpose |
|---|---|
| `chunk` | Split a document into chunks. |
| `jobs` | Batch JSONL processing. |
| `tokenize` | Count tokens and windows. |
| `segment` | Split into sentences. |
| `normalize` | Normalize text. |
| `lemma` | Lemmatize words. |
| `dict` | Build/view a dictionary. |
| `id` | Content id (MD5). |
| `search` | BM25 over files. |
| `refs` | Legal references and keywords. |
| `retrieve` | Retrieval over a JSON fixture. |
| `index` | Index documents. |
| `query` | Query a workspace. |
| `workspace` | Workspace management. |
| `migrate` | Import LightRAG/GraphRAG. |
| `serve` | REST API and WebUI. |
| `bench` | Microbenchmark. |

---

## `chunk`

```text
rustrag chunk [OPTIONS] [INPUT]
```

`INPUT` is a file or `-` (stdin). Output is a JSON array of chunks.

| Flag | Default | Purpose |
|---|---|---|
| `-o`, `--out` | stdout | Where to write. |
| `-s`, `--strategy` | `r` | `f` — fixed windows, `r` — recursive. |
| `-z`, `--size` | `1200` | Chunk size in tokens. |
| `-o`, `--overlap` | `100` | Overlap (see the note). |
| `-p`, `--profile` | `ru` | `spec`, `en`, `ru`, `chars`, `tiktoken`. |
| `--vocab` | `data/cl100k_base.tiktoken` | Dictionary for `tiktoken`. |
| `-c`, `--cascade` | `ru` | `ru`, `rustrag`, `langchain`, `none`. |
| `--source-span` | off | Add `_source_span`. |
| `--split-by-character` | — | First split by separator (fixed). |
| `--split-by-character-only` | off | Do not split an overlong segment. |

> **Caution.** In `chunk`, the short flag `-o` is assigned to both `--out` and `--overlap`. To
> avoid ambiguity, use the long forms:
> `--size 1200 --overlap 100 --out chunks.json`.

```bash
rustrag chunk --strategy r --size 1200 --overlap 100 --profile ru --cascade ru document.md
```

```json
[
  {"tokens":312,"content":"...","chunk_order_index":0,"_source_span":{"start":0,"end":1234}}
]
```

---

## `jobs`

```text
rustrag jobs [--in <FILE>] [--out <FILE>]
```

One JSONL line is one `Job`:

```json
{"strategy":"r","text":"...","size":1200,"overlap":100,"profile":"ru","emit_source_span":true}
```

Fields: `strategy`, `text`, `size`, `overlap`, `profile`, `separators`, `emit_source_span`,
`split_by_character`, `split_by_character_only`, `vocab`, `allow_word_cuts`.

The response is JSONL: either `{"chunks":[...]}` or `{"error":"..."}`.

```bash
rustrag jobs --in jobs.jsonl --out results.jsonl
```

---

## `tokenize`

```text
rustrag tokenize [OPTIONS] [INPUT]
```

| Flag | Default |
|---|---|
| `-p`, `--profile` | `ru` |
| `--vocab` | `data/cl100k_base.tiktoken` |
| `--windows` | — |

```bash
rustrag tokenize --profile spec --windows 1200 document.md
```

```json
{"profile":"spec","chars":12345,"bytes":23456,"tokens":3456,
 "windows":[{"start":0,"end":4200,"tokens":1200}]}
```

```bash
rustrag tokenize --profile tiktoken --vocab data/cl100k_base.tiktoken document.md
```

---

## `segment`

```text
rustrag segment [--out <FILE>] [INPUT]
```

```json
{"sentences":[{"start":0,"end":42,"text":"Первое предложение."}]}
```

---

## `normalize`

```text
rustrag normalize [--key] [--entity] [--keep-yo] [INPUT]
```

| Flag | What it does |
|---|---|
| `--key` | Search form (lowercase, `ё → е`, no punctuation). |
| `--entity` | Entity name contract (`normalize_entity_name`). |
| `--keep-yo` | Keep `ё`. |

```bash
rustrag normalize --key 'Acme, «Corp»!'
# acme corp

rustrag normalize --entity 'Acme<br>Corp "Apple"'
# AcmeCorp Apple
```

---

## `lemma`

```text
rustrag lemma [--no-guess] [--max <N>] [--out <FILE>] [INPUT]
```

`INPUT` is a word, phrase, file, or `-` (one word per line).

```bash
rustrag lemma --max 3 "стали"
```

```json
{"word":"стали","lemmas":[
  {"text":"стать","pos":"infinitive","source":"dictionary","weight":100},
  {"text":"сталь","pos":"noun","source":"dictionary","weight":100}
]}
```

---

## `dict`

### `dict info`

```bash
rustrag dict info --dict ./data/ru.lrdict.gz
# ./data/ru.lrdict.gz: 123456 entries, 45678 lemmas
```

### `dict build`

```text
rustrag dict build [--tsv <FILE>] [--opencorpora <FILE>...] [--conllu <PATH>...] [--freq <FILE>] --out <FILE>
```

| Source | Format |
|---|---|
| `--tsv` | `form<TAB>lemma<TAB>POS` |
| `--opencorpora` | `dict.opcorpora.xml` (plain or `.gz`), repeatable |
| `--conllu` | CoNLL-U file or directory, repeatable |
| `--freq` | `form<TAB>lemma<TAB>count` for homonym ordering |

```bash
rustrag dict build --opencorpora ./opencorpora/dict.opcorpora.xml.gz \
  --freq ./frequencies.tsv --out ./data/ru.lrdict
```

The format is front-coded and mapped into memory on load. Without a dictionary, the heuristic
guesser works.

---

## `id`

```text
rustrag id [--prefix <PREFIX>] <VALUE>...
```

- one argument — content id `md5(value)`;
- two or more — length-prefixed cache key `args_hash`;
- `-` — all of stdin as a single value.

```bash
rustrag id --prefix chunk- 'chunk text'
# chunk-4e313f789535acf3987d32ddea08f4c9

rustrag id --prefix rel- 'Moscow' 'Russia'
# rel-273aee4926983571c19bcabb55b01195
```

---

## `search`

```text
rustrag search [OPTIONS] <QUERY> <FILES>...
```

| Flag | Default | Purpose |
|---|---|---|
| `--top` | `5` | How many hits. |
| `--code` | — | Default reference code. |
| `--as-of` | today | Validity date. |
| `--all-dates` | off | All editions. |
| `--phrases` | off | Bigrams. |
| `--synonyms` | — | Thesaurus `canonical<TAB>variant`. |
| `--min-len` | `32` | Minimum BM25 length. |
| `--keyword-boost` | `2` | Keyword field weight. |
| `--no-dedup` | off | Index duplicate editions. |

```bash
rustrag search --top 5 "termination notice" ./docs/*.txt
rustrag search --code gk_rf --min-len 32 --synonyms ./thesaurus.tsv "article 395" ./docs/*.txt
rustrag search --as-of 2024-01-01 "renewal" ./docs/*.txt
```

```json
[{"doc":"docs/gost.md","score":0.953}]
```

---

## `refs`

```text
rustrag refs [--code <CODE>] [--out <FILE>] [INPUT]
```

Extracts articles, GOST standards, and key terms.

```bash
rustrag refs --code gk_rf "статья 395 ГК РФ и ГОСТ 5949-75"
```

```json
{
  "refs": [
    {"kind":"article","number":"395","code":"gk_rf","start":0,"end":10,
     "raw":"статья 395","terms":["art_395","gk_rf_395"]},
    {"kind":"standard","number":"5949-75","code":null,"start":19,"end":31,
     "raw":"ГОСТ 5949-75","terms":["std_5949_75","gost_5949_75"]}
  ],
  "keywords": ["art_395","gk_rf","gk_rf_395","gost_5949_75","std_5949_75"]
}
```

---

## `retrieve`

```text
rustrag retrieve [OPTIONS] [INPUT]
```

Runs the full selection pipeline against a JSON fixture (no DB).

| Flag | Default |
|---|---|
| `--context <TEXT>` | — |
| `--max-total-tokens` | `30000` |
| `--reserved-tokens` | `200` |
| `--profile` | `spec` |
| `--out` | stdout |

Fixture:

```json
{
  "mode": "mix",
  "top_k": 40,
  "chunk_top_k": 20,
  "related_chunk_number": 5,
  "pick": "weight",
  "low_keywords": "сталь",
  "high_keywords": "сталь",
  "low_vector": null,
  "high_vector": null,
  "query_vector": null,
  "threshold": 0.0,
  "entities": [
    {"name":"ГОСТ","entity_type":"standard","description":"...",
     "source_ids":["chunk-1"],"file_path":"gost.md","vector":[0.1,0.2]}
  ],
  "relations": [
    {"src":"ГОСТ","tgt":"сталь","description":"...","keywords":"",
     "weight":1.0,"source_ids":["chunk-1"],"file_path":"gost.md","vector":[]}
  ],
  "chunks": [
    {"id":"chunk-1","content":"...","file_path":"gost.md",
     "vector":[0.1,0.2],"content_headings":"Сортамент"}
  ]
}
```

```bash
rustrag retrieve --context "что сказано про сталь" --max-total-tokens 800 fixture.json
```

---

## `index`

```text
rustrag index --workspace <WS> [OPTIONS] <FILES>...
```

The full list of flags is in [Indexing](Indexing). Briefly:

```bash
rustrag index --workspace ./data/ws/demo --pipeline --embed-dim 256 ./docs/*.md
rustrag index --workspace ./data/ws/demo --llm \
  --llm-base-url http://127.0.0.1:11434/v1 --llm-model qwen2.5 \
  --llm-concurrency 4 ./docs/*.md
rustrag index --store-url 'postgres://...' --workspace demo ./docs/*.md
rustrag index --workspace ./data/ws/demo --vector-url http://127.0.0.1:6333 \
  --graph-url postgres://... ./docs/*.md
```

The response is JSON: `workspace`, `documents`, `chunks`, `entities`, `relations`, `vectors`,
`vector_store`, `graph_store`, `indexed[]`.

---

## `query`

```text
rustrag query --workspace <WS> [OPTIONS] <QUERY>
```

Flags are in [Querying](Querying). Examples:

```bash
rustrag query --workspace ./data/ws/demo --mode mix "What are the renewal terms?"
rustrag query --workspace ./data/ws/demo --bm25-only "termination notice"
rustrag query --workspace ./data/ws/demo --as-of 2020-01-01 "сталь"
```

Output: `workspace`, `query`, `as_of`, `hits[]`, `retrieval` (or `null`).

---

## `workspace`

| Subcommand | Purpose |
|---|---|
| `info` | Counters and date range. |
| `list` | List workspaces. |
| `create` | Create a workspace. |
| `copy` | Files → PostgreSQL. |
| `adopt` | Vectors/graph → Qdrant/Neo4j/PG. |
| `delete` | Delete the workspace and its stores. |
| `sync-windows` | Write date windows into the Qdrant payload. |

```bash
rustrag workspace info --workspace ./data/ws/demo
rustrag workspace list --root ./data/ws
rustrag workspace create --root ./data/ws --name contracts
rustrag workspace copy --source ./data/ws/demo --store-url 'postgres://...' --name demo
rustrag workspace adopt --workspace ./data/ws/demo --vector-url http://127.0.0.1:6333
rustrag workspace delete --workspace ./data/ws/demo --yes
```

Details are in [Storage](Storage).

---

## `migrate`

```text
rustrag migrate --source <SOURCE> --workspace <WS> [--format <F>] [OPTIONS]
```

| Flag | Default |
|---|---|
| `--format` | `files` |
| `--source-workspace` | — |
| `--collection-suffix` | — |
| `--neo4j-database` | `neo4j` |
| `--work`, `--code`, `--edition` | — |
| `--dry-run` | off |
| `--force` | off |
| `--phrases` | off |

Formats: `files`, `postgres`, `qdrant`, `neo4j`, `graphrag`, `mongodb`, `parquet`.
Examples are in [Migration](Migration).

---

## `serve`

```text
rustrag serve [OPTIONS]
```

| Flag | Default | Purpose |
|---|---|---|
| `--workspace` | — | Single workspace (directory or name with `--store-url`). |
| `--root` | — | Registry root (files). |
| `--store-url` | — | PostgreSQL. |
| `--vector-url`, `--vector-prefix`, `--vector-collection` | —, `rustrag`, — | Qdrant. |
| `--vector-ann`, `--vector-ann-limit` | off, 64 | ANN; read-only mode. |
| `--graph-url`, `--graph-database` | —, `neo4j` | PostgreSQL/Neo4j graph. |
| `--compat-workspace` | — | Default WebUI workspace. |
| `--addr` | `127.0.0.1:8080` | Address. |
| `--phrases` | off | Bigrams. |
| `--llm-base-url`, `--llm-model`, `--llm-kind` | env | LLM. |
| `--llm-timeout`, `--llm-max-tokens`, `--llm-concurrency`, `--llm-gleaning` | 120, 2048, 4, off | LLM parameters. |
| `--judge-*` | env | Citation judge. |
| `--embedding-*` | env | Embeddings. |
| `--parser-*` | env | Docling/MinerU. |
| `--allow-external-images` | off | Download external images. |
| `--rerank-*` | env | Reranker. |
| `--vlm-*` | env | VLM. |

```bash
rustrag serve --root ./data/ws --compat-workspace demo --addr 0.0.0.0:8080
rustrag serve --store-url 'postgres://...' --workspace demo --addr 0.0.0.0:8080
```

Variables that are not flags (`RUSTRAG_API_TOKEN`, `RUSTRAG_DATA_DIR`,
`RUSTRAG_RESTART_SUPERVISED`, etc.) are in [Configuration](Configuration).

---

## `bench`

```text
rustrag bench [OPTIONS]
```

| Flag | Default |
|---|---|
| `--bytes` | `4194304` |
| `--iters` | `3` |
| `--size` | `1200` |
| `--overlap` | `100` |
| `--corpus-out` | — |

```bash
rustrag bench --bytes 4194304 --iters 5
rustrag bench --bytes 8388608 --iters 3 --corpus-out corpus.txt
```

A deterministic matrix benchmark: no network, DB, or model needed. `--corpus-out` lets you run
the same corpus through the Python reference.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. |
| `1` | Error; text on stderr prefixed with `rustrag:`. |

Most commands write JSON to stdout, which is convenient for scripts and comparison with golden
files. Input `-` reads stdin.
