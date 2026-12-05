# Installation

RustRAG ships as a single executable. Choose a method: a ready-made package, a build from
source or a container. The local pipeline needs no Python, database or network.

---

## Requirements

| Component | Requirement |
|---|---|
| Rust | 1.85 or newer (`rust-toolchain.toml` pins the channel) |
| OS | Linux x86_64/aarch64, Windows x64; macOS is built from source |
| Memory | From ~15 MB RSS for a release build on a small corpus |
| Disk | Binary ~18 MB; dictionary data ~12 MB; workspaces — according to the corpus size |
| Network | Not needed for the local pipeline; needed for LLM/embedding providers and external stores |

Building requires the standard platform tools: `cc`/`link.exe`; `pkg-config` is not
required — the Rust dependencies use `rustls`.

---

## Building from source

```bash
git clone <repository-url> RustRAG
cd RustRAG
cargo build --release --locked
./target/release/rustrag --version
```

The release profile uses fat LTO, a single codegen unit and `panic = "abort"`, so a full
build takes several minutes. For iteration there is a `fast` profile (no LTO, parallel code
generation):

```bash
cargo build --profile fast
./target/fast/rustrag --version
```

### Optional importers

Two features are disabled by default because they pull in heavy dependencies:

- `migrate-mongodb` — import from MongoDB;
- `migrate-parquet` — import of GraphRAG tables in Parquet.

Release packages and CI include both:

```bash
cargo build --release --locked --features migrate-mongodb,migrate-parquet
```

Without them, the `migrate` command suggests how to rebuild; GraphRAG CSV/JSON can be
imported without Parquet.

### Build quality checks

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --offline
cargo test --doc
```

---

## Packages

The scripts live in `packaging/`:

```bash
bash packaging/build-deb.sh       # dist/rustrag_<version>_<arch>.deb
bash packaging/build-rpm.sh       # dist/rustrag-<version>-1.<dist>.rpm
bash packaging/build-windows.sh   # dist/rustrag_<version>_windows_x64.zip
```

On Windows, the portable archive is built and verified by `packaging/build-windows.ps1`.

### What is inside

| Platform | Binary | Data |
|---|---|---|
| Debian/Ubuntu | `/usr/bin/rustrag` | `/usr/share/rustrag/ru*.gz` |
| RPM | `/usr/bin/rustrag` | `/usr/share/rustrag/ru*.gz` |
| Windows zip | `rustrag.exe` | `data/ru*.gz` next to it |

The `deb`/`rpm` package is deliberately minimal: there is no daemon and no configuration
files, because the tool is CLI-first. Dictionary and context model data are installed into
`/usr/share/rustrag`.

### Installing the package

```bash
sudo dpkg -i rustrag_0.66.0_amd64.deb
# or
sudo rpm -i rustrag-0.66.0-1.x86_64.rpm
```

```powershell
Expand-Archive rustrag_0.66.0_windows_x64.zip -DestinationPath C:\Tools\RustRAG
C:\Tools\RustRAG\rustrag.exe --version
```

### Checksums and signing

`packaging/sign.sh` (or `sign.ps1`) writes `dist/SHA256SUMS` and signs it with a GPG key if
a key is configured. `packaging/check-release.ps1` prints the SHA-256 and the Kaspersky
OpenTIP/VirusTotal links; with `VIRUSTOTAL_API_KEY` it checks the report and fails on a
detection.

The Windows build signs `rustrag.exe` with Authenticode if a certificate is set:

- `RUSTRAG_SIGN_PFX` + `RUSTRAG_SIGN_PFX_PASSWORD`;
- `RUSTRAG_SIGN_PFX_BASE64` (CI secret);
- `RUSTRAG_SIGN_THUMBPRINT` (Windows store);
- `RUSTRAG_SIGN_TIMESTAMP` — timestamp server.

Without a certificate the exe stays unsigned; `RUSTRAG_REQUIRE_SIGNING=1` turns this into a
release error.

---

## Docker

The `deploy/Dockerfile` image does **not compile** Rust: it downloads the published `.deb`
from GitHub Releases, verifies the SHA-256 and installs it.

```bash
docker build -f deploy/Dockerfile -t rustrag:0.66.0 .
docker run --rm -p 8080:8080 -v rustrag-data:/data/workspaces rustrag:0.66.0
```

Inside:

- `RUSTRAG_DATA_DIR=/data/workspaces`;
- `RUSTRAG_DEFAULT_WORKSPACE=docs`;
- the entrypoint creates the `docs` workspace if it does not exist and runs `serve --workspace /data/workspaces/docs`;
- the server runs as the `rustrag` user (uid 10001);
- healthcheck — `GET /health`.

To build from the current code, use `deploy/Dockerfile.reindex` and
`deploy/compose.source.yml` (see [Docker Compose](Docker-Compose)).

---

## Offline installation

RustRAG does not require a network for the local pipeline. For an air-gapped environment:

1. Build the binary and the package on a machine with internet access.
2. Transfer the package and `data/ru.lrdict.gz`, `data/ru_context*.gz`, `data/webui.bundle.gz`
   (the last one is already compiled into the binary).
3. Install the package; the dictionary will be found in `/usr/share/rustrag` or next to the exe.
4. Do not set `RUSTRAG_LLM_*`, `RUSTRAG_EMBEDDING_*`, `RUSTRAG_PARSER_*` — the network
   surfaces stay disabled.
5. PDF requires a local Docling/MinerU sidecar; without it, PDF upload responds with 415.

Verification:

```bash
rustrag index --workspace /data/ws/offline --pipeline ./docs/*.txt
rustrag query --workspace /data/ws/offline "question"
```

---

## Dictionary lookup

The lookup order for the lemmatizer dictionary:

1. `--dict <path>` or `RUSTRAG_DICT`;
2. `<exe directory>/data/ru.lrdict.gz`;
3. `<exe directory>/../share/rustrag/ru.lrdict.gz`;
4. `./data/ru.lrdict.gz` relative to the current directory.

The context model (`ru_context.tsv.gz`, `ru_context_perceptron.tsv.gz`) is looked up next to
the selected dictionary; with an explicit `--dict`, a foreign model from a checkout is not
picked up. Without a dictionary only the heuristic guesser works — lemmatization quality is
lower.

Check:

```bash
rustrag dict info --dict /usr/share/rustrag/ru.lrdict.gz
rustrag lemma --dict /usr/share/rustrag/ru.lrdict.gz "стали"
```

---

## Upgrade

1. Stop the server.
2. Back up the data (file workspaces, PostgreSQL, Qdrant, Neo4j).
3. Install the new package or replace the binary.
4. Start the server and check `/health` and `rustrag --version`.
5. If the embedding model or dimensionality changed, re-index the corpus rather than mixing
   vector spaces.

The file workspace format is versioned; an incompatible generation does not open as an
empty workspace but returns an error.

---

## Uninstallation

```bash
sudo dpkg -r rustrag
# or
sudo rpm -e rustrag
```

The package does not delete workspace data. Remove it manually or with the
`rustrag workspace delete ... --yes` command.
