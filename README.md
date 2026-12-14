# awlawiya-lamyaafahad-sdaia

## Purpose and Scope (Day 1)
Awlawiya is a FastAPI service that suggests a priority (`"normal"` or `"high"`) for a synthetic support ticket using a ready-made versioned model (`synthetic-lr-v1`). It does not connect to a real ticketing system, modify or close tickets, contact users, train a new model, or use personal data.

## API Contract and Endpoints
- **Request fields (`TicketRequest`):**
  - `hours_open`: number in `[0, 720]` (no `NaN` or infinite values).
  - `followups`: integer in `[0, 30]` (decimals such as `0.5` or strings such as `"2"` are rejected).
  - `service_interrupted`: JSON boolean (`true` or `false`).
  - Extra fields are forbidden, and invalid inputs return `422`.
- **Decision rule:** `score >= 0.5` returns `"high"`, otherwise `"normal"` (`score` is not a calibrated real-world accuracy guarantee).
- **Endpoints:** `GET /health`, `GET /ready` (`200` when ready, `503` when the model is unavailable), `POST /v1/predict`, and `GET /openapi.json`.

## Observed Result (D1)
- **Valid request (`POST /v1/predict`):**
  ```json
  {"hours_open": 2, "followups": 0, "service_interrupted": false}
  ```
- **Response (`200`):**
  ```json
  {"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}
  ```
- **Invalid request (`POST /v1/predict`):** `followups: 0.5` -> `422` (follow-up count must be an integer).

## Containerization and Readiness (Day 2)
- **Port mapping (`compose.yaml`):** Maps host port `127.0.0.1:8081` to container port `8000` for the `api` service.
- **Readiness gate (`smoke.py`):** Uses `--ready-only` against `GET /ready` to verify model availability (`200` when ready, `503` when unavailable) alongside `POST /v1/predict` and `422` validation checks.
- **Tests & Stage:** Passed `pytest` checks (including missing/corrupt model behavior) and updated the workflow stage to `STAGE = 2`.
- **Architecture diagram:** Documented the request path and port mapping (`8081` -> `8000`) in `ARCHITECTURE.md`.


  
