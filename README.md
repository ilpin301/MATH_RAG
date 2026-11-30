# MATH_RAG

A local GraphRAG knowledge base over German mathematics material, built on
**LightRAG** + **RAG-Anything** + **MinerU**. First source: `Mathematik_Buch.pdf`.

## Stack

| Layer | What runs | Where |
|---|---|---|
| Server / Web UI / REST API | LightRAG | Docker, `http://127.0.0.1:9625` |
| Document parsing | RAG-Anything + MinerU | host Python venv (`$env:RAGKIT_HOME\.venv`) |
| LLM (server: queries, API uploads) | GLM-5.4 via the Z.ai coding plan | cloud |
| LLM + VLM (host ingest) | GLM-5.4 / GLM-4.5V via the Z.ai coding plan | cloud |
| Embeddings | Ollama `bge-m3`, 1024-dim | local |
| KV + graph storage | JSON KV + NetworkX graph | `lightrag/data/rag_storage` |
| Vector storage | Qdrant | docker volume, `127.0.0.1:6337` |

Host ingest reads `LLM_MODEL` and `VLM_LLM_MODEL` from each base's `lightrag\.env` (fallback `glm-5.3` /
`glm-4.5v`).
Decision 2026-11-29: MATH_RAG extracts with `glm-5.4` on host and server, default reasoning effort (not sent);
VLM stays `glm-4.5v` (revisit: not on the Coding Plan supported list). Other bases stay `glm-5.3`, so one
graph is not extracted by two models. The change was made in ragkit and is uncommitted.

The LightRAG server and the host ingest script write the **same** KV/graph files, so the
`lightrag` service is stopped while ingesting. Qdrant is a server and stays up.

## Contents

```
lightrag/docker-compose.yml     the two services: lightrag + qdrant
lightrag/.env.example           configuration template (no secrets)
lightrag/INGESTED_SOURCES.txt   ledger of ingested SOURCE files, not slice names
lightrag/keepawake.ps1          blocks system sleep for the duration of a long run
rag_sync.ps1                    DB snapshot push/pull via Google Drive
drive_upload_status.py          Drive cloud-upload check
live-monitor.ps1                follows the ingest log
IN/                             curated ingest queue (not in git)
FOUND/                          source PDFs (not in git)
CLAUDE.md                       ingest rules and this base's specifics
```

The ingest tooling itself is **not** in this folder. `rag_ingest.py`, `ingest.ps1`,
`check_vectors.py` and `ingest_triage.py` live in the shared ragkit at `$env:RAGKIT_HOME`.

## Quick start

```powershell
# only if lightrag\.env does not exist yet; then fill in LLM_BINDING_API_KEY,
# VLM_LLM_BINDING_API_KEY, LIGHTRAG_API_KEY
if (-not (Test-Path lightrag\.env)) { Copy-Item lightrag\.env.example lightrag\.env }
docker compose --project-directory lightrag up -d
```

Then open `http://127.0.0.1:9625` and authenticate with `LIGHTRAG_API_KEY`.
Ollama must be running locally (`http://127.0.0.1:11434`) before any ingest. Start it headless with a
hidden `ollama serve`, not the desktop app (`ollama app.exe`).

## Ingesting a document

One source per run (its slices go together):

```powershell
$List = 'lightrag\ingest_list.txt'
Set-Content -LiteralPath $List -Encoding UTF8 -Value (Get-ChildItem 'IN\Mathematik_Buch.pdf\*.pdf').FullName
& $env:RAGKIT_HOME\ingest.ps1 -Root $PWD -ListFile $List
```

Always use `-ListFile`: filenames with umlauts are mangled by the ANSI codepage when passed as
arguments. See [CLAUDE.md](CLAUDE.md) for the full rules (keepawake, verification, backup).

## Backup

```powershell
.\rag_sync.ps1 push -WaitUpload   # local DB -> J:\My Drive\RAG\MATH_RAG\rag_storage.tgz
.\rag_sync.ps1 pull               # Drive -> local, full overwrite (old store kept as rag_storage.bak)
```

Run it from native PowerShell, not Git Bash. `push` also snapshots each Qdrant collection over the
API and tars it alongside `rag_storage` - a backup taken any other way contains no vectors.

## What is not in git

The knowledge-graph store (`lightrag/data/`), run logs, the live `.env` with the API keys, and
`IN/` and `FOUND/` (copyrighted textbook).
