# Development

RustRAG is a Rust project with a library and a single binary. Code is verified against the
Python LightRAG reference with golden files; external services are not needed in regular tests.

---

## Requirements

- Rust 1.85+ (stable channel; `rust-toolchain.toml` adds rustfmt, clippy,
  llvm-tools);
- Python 3.10+ — only for regenerating golden files and the parity harness;
- Docker — for live PostgreSQL/Qdrant/Neo4j tests (optional).

---

## Structure

```text
src/
  main.rs            CLI and subcommands
  search/            index/query/workspace/migrate/serve
  text.rs            Doc: character-based indexing
  normalize.rs       Unicode, display/search forms
  tokenizer.rs       profiles and token counting
  tiktoken.rs        cl100k_base BPE
  chunk.rs           fixed windows
  recursive.rs       recursive splitting
  splitter.rs        split/join/merge primitives
  bm25.rs            BM25 over lemmas
  legal.rs           legal identifiers
  edition.rs         edition windows, thesaurus
  surname.rs         surname heuristics
  entity.rs          entity name normalization
  extract.rs         JSON → entities/relations
  jsonfix.rs         JSON repair
  retrieval/         candidate selection, modes
  context.rs         context rendering and budget
  store/             files, PostgreSQL, Qdrant, Neo4j, PG graph
  parse/             text, Markdown, DOCX, PDF sidecar, assets
  pipeline/          rules, LLM, embeddings
  llm.rs             provider clients
  embed.rs           embeddings
  rerank.rs          reranker
  vlm.rs             image descriptions
  citations.rs       citation validation
  factcheck.rs       LLM judge
  migrate/           importers
  api/               routes, auth, LDAP, users, settings, WebUI
  bench.rs           microbenchmark
tests/
  golden/            reference data from the Python implementation
  *.rs               unit/property/live tests
harness/             parity scripts and WebUI bundle generator
deploy/              Docker, compose, LDAP, smoke
packaging/           deb/rpm/zip, signing
scripts/             coverage, PGO
data/                dictionary, BPE, WebUI bundle
```

---

## Build

```bash
cargo build                    # dev, line-tables-only
cargo build --profile fast     # release without LTO
cargo build --release --locked # release: fat LTO, 1 CGU, panic=abort
cargo build --release --features migrate-mongodb,migrate-parquet
```

`target/release/rustrag` is a single artifact. A release build after a one-line change takes
about six minutes; use `fast` for iterations.

---

## Code rules

1. **No `unsafe`.** The crate uses `#![forbid(unsafe_code)]`.
2. **Document public items.** The crate forbids missing docs.
3. **Determinism.** Stable sorts, explicit tie-breakers, no random orders in output.
4. **Behavior tests.** For a behavior change — a golden/property test.
5. **Do not commit secrets.** Neither keys, nor workspaces, nor models.
6. **Style.** `cargo fmt`, `clippy -D warnings`.

Pre-commit check:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --offline
cargo test --doc
```

`make lint test` does the same.

---

## Tests

```bash
cargo test --all-targets
cargo test --doc
cargo test --offline
```

Coverage:

- unit/property: text, tokenizer, chunking, normalization, ids;
- golden parity: chunks, extraction, JSON repair, names, helpers;
- tokenizer: `cl100k_base` vectors;
- retrieval and context against the reference;
- workspace persistence, atomic commits, deletion, dates;
- PostgreSQL, Qdrant, Neo4j — live tests via variables;
- API and WebUI compatibility;
- provider clients against local mock servers;
- importers (Parquet, CSV, JSON).

### Live tests

Skipped without variables:

| Variable | Service |
|---|---|
| `RUSTRAG_TEST_PG_URL` | PostgreSQL |
| `RUSTRAG_TEST_QDRANT_URL` | Qdrant |
| `RUSTRAG_TEST_NEO4J_URL` | Neo4j HTTP |
| `RUSTRAG_TEST_MONGO_URL` | MongoDB |
| `RUSTRAG_TEST_LLM_URL`, `_MODEL`, `_CONCURRENCY` | LLM |
| `RUSTRAG_TEST_EMBED_URL` | embeddings |
| `RUSTRAG_TEST_JUDGE_URL`, `_MODEL` | judge |

Example:

```powershell
$env:RUSTRAG_TEST_PG_URL="postgres://postgres:pass@127.0.0.1:5432/rustrag_test"
cargo test --test postgres_live
```

---

## Golden files and parity

`tests/golden/` are generated from the **real** Python implementation, not rewritten by hand.
Regeneration:

```bash
python harness/pyref.py golden --out tests/golden --count 120
```

A checkout of the reference is needed in `../main` (or `RUSTRAG_PY_ROOT`). Golden files are not
edited by hand: a behavior change must be explained and confirmed by the reference.

The `harness/` directory also builds the WebUI bundle:

```bash
python harness/gen_webui_bundle.py
```

---

## Coverage and PGO

```bash
bash scripts/coverage.sh    # target/coverage, separate directory
bash scripts/pgo.sh         # profile-guided optimization
```

The scripts use a separate target so as not to clobber `target/debug`/`target/release`.
PGO requires `llvm-profdata`/`llvm-cov` from `llvm-tools`.

---

## CI

`.github/workflows/ci.yml`:

- Linux and Windows;
- `cargo fmt --check`;
- `clippy -D warnings`;
- `cargo test --all-targets`;
- build and tests with `migrate-mongodb,migrate-parquet`;
- doc tests;
- release build (on Windows — with version/manifest resources);
- on `v*` tags — `deb`, `rpm`, `windows` packages and `SHA256SUMS`.

The Windows build checks `RUSTRAG_REQUIRE_RESOURCES=1`: the exe must carry the version and
manifest (`build.rs`).

---

## Release

1. Update the version in `Cargo.toml` and `CHANGELOG.md`.
2. Run `make lint test`.
3. Build the packages:
   ```bash
   bash packaging/build-deb.sh
   bash packaging/build-rpm.sh
   bash packaging/build-windows.sh
   ```
4. Sign and compute checksums:
   ```bash
   bash packaging/sign.sh
   ```
5. Windows: `packaging/build-windows.ps1` signs the exe if a certificate is provided
   (`RUSTRAG_SIGN_*`).
6. Check the packages:
   ```powershell
   powershell -File packaging/check-release.ps1
   ```
7. Create the tag `v<version>` and attach the artifacts to the release.

`RUSTRAG_REQUIRE_SIGNING=1` makes a missing signature/GPG key a release error.

---

## Adding a server setting

The "Server" page is built from a single table in `src/api/serversettings.rs`:

1. Add a `Spec` to `SPECS` (key `section.name`, label, help, type, flag, env,
   default).
2. If needed, add secrecy (`secret`) or a warning (`danger`).
3. Make sure the server actually reads the flag/variable.
4. Add a test for normalization/range.
5. Check that the field appeared on the page and the connection test works.

Secrets on the page are write-only; a password in the URL is masked.

---

## Adding an API route

1. Define the handler in `src/api.rs` or `src/api/compat/`.
2. Describe bodies via `serde` (`Deserialize`) and responses (`Serialize`/`json!`).
3. Check authorization: `require_admin`, `authorize`, workspace rules.
4. For mutating requests, account for read-only mode (`--vector-ann`).
5. Add the route to `router()`.
6. Add a test for the response shape and error codes.
7. Describe the route in [REST API](REST-API).

Return errors through `ApiError` so the body is `{"error":"..."}` and the status matches the
cause.

---

## WebUI

The interface is a prebuilt React bundle in `data/webui.bundle.gz`, compiled in via
`include_bytes!`. The server injects the runtime configuration and a workspace switcher.

Rebuild:

```bash
python harness/gen_webui_bundle.py
cargo build --release
```

The bundle does not require Node at runtime; Node is needed only to build the frontend.

---

## Benchmarks

```bash
cargo build --release --locked
./target/release/rustrag bench --bytes 4194304 --iters 5
./target/release/rustrag bench --bytes 8388608 --iters 3 --corpus-out corpus.txt
```

On Windows x64, release, 256 KiB corpus, chunk 1200/100:

| Implementation | Fixed + recursive | RSS |
|---|---:|---:|
| Python 3.12 + tiktoken | 811 ms | — |
| RustRAG + built-in BPE | **308 ms** | 15 MB |

With the `spec` profile — 31/66 MiB/s versus 0.20/0.82 MiB/s for Python. This is the upper bound
of the gap; real indexing is dominated by the provider.

---

## Documentation

- Public items are documented with `///`; `cargo test --doc` checks examples.
- Behavior that affects users is reflected in this wiki.
- When changing CLI/API/settings, update the corresponding page and `_Footer.md`
  (version/date).
