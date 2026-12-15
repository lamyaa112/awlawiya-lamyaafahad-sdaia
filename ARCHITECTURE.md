# System Architecture — Awlawiya Service

## 1. Source Repository vs. Generated Runtime Artifact
- **Source Repository (`main`):** Contains the source notebook (`notebooks/Awlawiya.ipynb`), the GitHub Actions workflow (`.github/workflows/workshop.yml`), and documentation (`README.md`, `ARCHITECTURE.md`).
- **Generated Runtime Artifact (`awlawiya-stage-3`):** Produced automatically by GitHub Actions from marked notebook cells (`app/`, `model/priority.json`, `tests/`, `Dockerfile`, `compose.yaml`, and `tools/smoke.py`). Generated files are kept out of the source layout so `notebooks/Awlawiya.ipynb` remains the single source of truth.

## 2. Application Components and Separation of Concerns
- **`app/main.py`:** FastAPI HTTP layer exposing `GET /health`, `GET /ready`, `POST /v1/predict`, and `GET /openapi.json`, enforcing input validation (`HTTP 422`), and returning `HTTP 503` when the model is not ready.
- **`app/domain.py`:** Isolates the priority threshold rule (`score >= 0.5 -> "high"`, `score < 0.5 -> "normal"`) from HTTP routing so boundary conditions around `0.5` can be unit-tested directly.
- **`app/model_adapter.py`:** Loads and validates `synthetic-lr-v1` from the model file, computes prediction scores, and surfaces errors if the model is missing or corrupt.
- **`app/settings.py`:** Reads runtime configuration from environment variables (`MODEL_PATH`, defaulting to `model/priority.json`) to support testing and containerized deployments without code edits.

## 3. Request Path & Ports (Day 2)
- **External host port:** `127.0.0.1:8081` (mapped via `compose.yaml`)
- **Internal container port:** `8000` (FastAPI / uvicorn inside `api` service)

```text
[Client / Smoke Test]
         |
         |  127.0.0.1:8081 (Host Port)
         v
[Docker Compose: api]
         |
         |  8000 (Container Port)
         v
[FastAPI / uvicorn]
         |
         +--(Invalid Input)--------------------► HTTP 422
         |
         +--(Valid Input + Model Unready)-----► HTTP 503
         |
         v
[Model: priority.json] ──► Domain Rule (score >= 0.5) ──► HTTP 200 JSON
Readiness vs. Liveness (HTTP 503)
Keeping GET /health (200) separate from model readiness (GET /ready and POST /v1/predict returning 503 when the model is missing or invalid) ensures the running service remains reachable for diagnostics while preventing invalid or synthetic fallback predictions until a valid model is loaded.

4. Build, Verification, and Release Flow (Day 3)

Colab (notebooks/Awlawiya.ipynb)
  └─► GitHub Commit (workshop branch)
        └─► GitHub Actions CI (Compile -> Ruff / mypy / pytest -> Docker Compose Smoke -> awlawiya-stage-3)
              └─► Reviewed PR #1 -> Merge to main
                    └─► Release Tag (v1.0.1) -> Publish to GHCR -> Temporary Staging HTTP Smoke (PASS)
