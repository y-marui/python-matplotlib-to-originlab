---
description: matplotlib-to-originlab モノレポの Phase 1〜5 の計画と進捗（パッケージ構成、core 改善、remote、server、PyPI 配布）と、アーキテクチャ参照図・origin_available() の判定・mode 引数・依存関係図
---

# Matplotlib to Originlab — Roadmap

This document tracks planned work across the monorepo.

---

## Package status

| Package                           | Status       | PyPI |
|-----------------------------------|--------------|------|
| matplotlib-to-originlab-core      | Functional   | No (local path only) |
| matplotlib-to-originlab           | Functional   | Planned |
| matplotlib-to-originlab-remote    | Functional   | Planned |
| matplotlib-to-originlab-server    | Functional   | Planned |

---

## Phase 1 — Package structure (current)

- [x] Move `py2origin` → `core/matplotlib_to_originlab_core`
- [x] Create `client/matplotlib_to_originlab` facade with `origin_available()` routing
- [x] Create stub `remote/matplotlib_to_originlab_remote`
- [x] Create stub `server/matplotlib_to_originlab_server`
- [x] Per-package `pyproject.toml` files
- [x] `ROADMAP.md` (this file)

---

## Phase 2 — Core improvements

These are known gaps in the existing `matplotlib-to-originlab-core` implementation:

- [x] Font size of x / y axis labels (`layer.x.label.pt`, `xb.fsize`)
- [x] Font size of legend
- [x] Support `matplotlib.pyplot.errorbar` with `xerr` (currently only `yerr`)
- [x] Fix `warningszw` typo → `warnings` (done in Phase 1)
- [ ] Support subplots / multiple layers
- [ ] Support double y-axis or double x-axis
- [x] Astropy units: full round-trip (currently partial)
- [x] Test suite beyond version check

---

## Phase 3 — Remote transport (`matplotlib-to-originlab-remote`)

Implement the HTTP client in `remote/matplotlib_to_originlab_remote/__init__.py`:

- [x] Extract figure info from matplotlib Figure and serialise to `figure_data` JSON (see `AI_CONTEXT.md` §5 for schema)
- [x] `POST /job` — submit job, receive `job_id`
- [x] `GET /job/{job_id}` — poll for status (`queued | running | success | failed | timeout | cancelled`)
- [x] `GET /result/{job_id}` — download .opju or .pptx result
- [x] `POST /job/{job_id}/cancel` — cancel queued or running job
- [x] Polling helper: 3s interval, 360s timeout (see `AI_CONTEXT.md` §7)
- [x] HTTPS with self-signed cert (`verify=False` or cert path)
- [x] Bearer token authentication via env var
- [x] `configure()` picks up `MATPLOTLIB_TO_ORIGINLAB_SERVER_URL` env var (stub exists)
- [x] Unit tests with `pytest-asyncio` + `respx` (mock server)

---

## Phase 4 — Server (`matplotlib-to-originlab-server`)

Implement the FastAPI server in `server/matplotlib_to_originlab_server/app.py`.
Full spec: see `AI_CONTEXT.md`.

- [x] SQLite job DB (`jobs` table — see `AI_CONTEXT.md` §8)
- [x] Job directory structure: `/jobs/{job_id}/input/`, `output/`, `log.txt`
- [x] `POST /job` — accept `figure_data`, return `job_id`, enqueue
- [x] `GET /job/{job_id}` — return job status
- [x] `GET /result/{job_id}` — return .opju or .pptx as binary
- [x] `POST /job/{job_id}/cancel` — cancel queued job or kill running Origin
- [x] `GET /queue` — return current queue state (ops use)
- [x] Single-threaded FIFO worker (see `AI_CONTEXT.md` §9)
- [x] Origin control via win32com with `threading.Lock()` (see `AI_CONTEXT.md` §10–11)
- [x] State reset: `op.new(asksave=False)` between jobs; full restart on failure/timeout (Origin COM objects require STA thread affinity — all calls run in the worker thread)
- [x] Startup recovery: `running → queued` on server restart
- [x] Structured per-job logging to `log.txt` + DB summary
- [x] `MAX_RUNTIME = 300` s timeout with watchdog
- [x] Bearer token middleware (env var)
- [x] HTTPS (self-signed cert) + optional IP allowlist
- [x] `--host` / `--port` CLI arguments (via `argparse` or `typer`)
- [x] Windows service / auto-start setup instructions (server/README.md)
- [x] Integration tests — HTTP layer (Origin-free, runs on Linux CI)
- [x] Integration tests — end-to-end with real Origin (Windows self-hosted runner)

---

## Phase 5 — Distribution

- [ ] Publish `matplotlib-to-originlab` to PyPI
- [ ] Publish `matplotlib-to-originlab-remote` to PyPI (bundled with client)
- [ ] Publish `matplotlib-to-originlab-server` to PyPI
- [ ] `matplotlib-to-originlab-core` stays local (not on PyPI)
- [x] GitHub Actions CI:
  - [x] Lint / type check — ruff + mypy (remote, server)
  - [x] Tests on Linux — remote (respx) + server HTTP layer (FastAPI TestClient)
  - [ ] Tests on Windows with OriginLab (core + server, self-hosted runner)
- [ ] Versioning strategy (single version across monorepo vs. independent)

---

## Architecture reference

```
[User Code]
    ↓
matplotlib-to-originlab  (client)
    ↓
┌────────────────────────────────────┐
│  origin_available() == True        │
│    → matplotlib-to-originlab-core  │
│                                    │
│  origin_available() == False       │
│    → matplotlib-to-originlab-remote│
└────────────────────────────────────┘
    ↓ (remote path, HTTPS + Bearer token)
matplotlib-to-originlab-server (FastAPI)
    ↓
Job DB (SQLite)  ←→  Job Queue
    ↓
Worker (Single Thread)
    ↓
Origin (COM / win32com)
    ↓
Result Storage (.opju / .pptx)
    ↓
client (polling GET /job/{id} → GET /result/{id})
```

See `AI_CONTEXT.md` for full technical specification.

### origin_available() logic

```python
@lru_cache(maxsize=1)
def origin_available() -> bool:
    try:
        import win32com.client

        win32com.client.Dispatch("Origin.Application")
        return True
    except Exception:
        return False
```

Result is cached for the process lifetime to avoid repeatedly launching Origin.

### mode parameter

| mode     | Behaviour                                                        |
|----------|------------------------------------------------------------------|
| "auto"   | `origin_available()` decides (default)                           |
| "local"  | Always use core (fails if Origin is not available)               |
| "remote" | Always use remote transport → server                             |

---

## Dependency graph

```
matplotlib-to-originlab (client)
├── matplotlib-to-originlab-core   [Windows only, path reference]
└── matplotlib-to-originlab-remote

matplotlib-to-originlab-remote
└── httpx

matplotlib-to-originlab-server
└── matplotlib-to-originlab-core   [Windows only, path reference]
   (+ fastapi, uvicorn — optional)
```
