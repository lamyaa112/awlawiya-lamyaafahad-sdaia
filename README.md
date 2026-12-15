# Awlawiya — Ticket Priority Suggestion Service (`awlawiya-lamyaafahad-sdaia`)

## Purpose and Scope (Day 1)
Awlawiya is a FastAPI service that suggests a priority (`"normal"` or `"high"`) for a synthetic support ticket using a ready-made versioned model (`synthetic-lr-v1` stored in `model/priority.json`, trained on 400 synthetic cases with seed 204). It does not connect to a real ticketing system, modify or close tickets, contact users, train a new model, or use personal data.

---

## API Contract and Endpoints
- **Request fields (`TicketRequest`):**
  - `hours_open`: number in `[0, 720]` (no `NaN` or infinite values).
  - `followups`: integer in `[0, 30]` (decimals such as `0.5` or strings such as `"2"` are rejected).
  - `service_interrupted`: JSON boolean (`true` or `false`).
  - Extra fields are forbidden, and invalid inputs return `HTTP 422`.
- **Decision rule:** `score >= 0.5` returns `"high"`, otherwise `"normal"` (`score < 0.5`). The score is between `0` and `1` and is not a calibrated real-world accuracy guarantee.
- **Endpoints:**
  - `GET /health`: returns `200` when the application responds (even if the model is unavailable).
  - `GET /ready`: returns `200` when the model is loaded and valid, and `503` when unavailable.
  - `POST /v1/predict`: validates inputs (`422`), checks model readiness (`503`), and returns `200` with `priority`, `score`, and `model_version`.
  - `GET /openapi.json`: exposes the machine-readable OpenAPI contract matching the application and README.

### Observed Result (Day 1)
- **Valid request (`POST /v1/predict`):**
  ```json
  {"hours_open": 2, "followups": 0, "service_interrupted": false}
Response (200 OK):

{"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}
Invalid request (POST /v1/predict): followups: 0.5 -> 422 Unprocessable Entity (follow-up count must be an integer).

Containerization and Readiness (Day 2)
Port mapping (compose.yaml): Maps host port 127.0.0.1:8081 to container port 8000 for the api service (while internal test services connect via http://api:8000).

Security & Metadata (Dockerfile): Runs under a non-root user and defines org.opencontainers.image.title.

Readiness gate (smoke.py): Uses --ready-only against GET /ready to verify model availability (200 when ready, 503 when unavailable) alongside POST /v1/predict (normal, high) and 422 validation checks.

Tests & Stage: Passed pytest behavior checks (including missing/corrupt model handling) and updated the workflow stage to STAGE = 2.

Architecture diagram: Documented the request flow, build/release pipeline, and port mapping (8081 -> 8000) in ARCHITECTURE.md.

CI/CD, Review, and Release (Day 3)
Workflow Gate & Controlled Regression (STAGE = 3): Added the Compile Python source step prior to Install and test in .github/workflows/workshop.yml. Tested the 0.5 boundary condition (>= 0.5 vs > 0.5), captured the red run where pytest caught the regression, restored the boundary condition, and verified the green fix run.

Code Quality & Human Review: Verified Ruff (linting/formatting), mypy (static typing), and pytest checks. Completed peer/instructor review in Pull Request #1, recorded the feedback and response in REVIEW.md, and merged into main.

Release & Staging Verification: Published release tag v1.0.1 on main, published the container image to GitHub Container Registry (GHCR), and verified the exact image digest (@sha256) in a temporary Actions staging run.

Delivery Flow

Colab (notebooks/Awlawiya.ipynb)
  └─► GitHub Commit (workshop branch)
        └─► Actions Checks (Compile -> Ruff / mypy / pytest -> Docker Compose Smoke)
              └─► Reviewed PR #1 -> Merge to main
                    └─► Release Tag (v1.0.1) -> GHCR Image Digest -> Temporary Staging Smoke (PASS)
How to Rerun Tests and Verify Locally
Using the exported runtime files from the awlawiya-stage-3 Actions artifact:

Run static checks and unit/integration tests:


python -m compileall app tests
ruff check app tests
mypy app
pytest -v
Run the containerized service and HTTP smoke check:


docker compose up -d --build
python tools/smoke.py --base-url [http://127.0.0.1:8081](http://127.0.0.1:8081)
docker compose down
Verification and Evidence Links
Repository: https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia

Source Notebook: notebooks/Awlawiya.ipynb

Architecture Document: ARCHITECTURE.md

Reviewed Pull Request: https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/pull/1

Controlled Regression (Red Run): https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/actions/runs/49499878990/job/152387335544

Secondary Boundary Verification Run: https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/actions/runs/49501986218/job/152394483410

Merged Actions Runs: https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/actions

Final Release Tag (v1.0.1): https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/releases/tag/v1.0.1

Release & Staging Verification Run (v1.0.1): https://github.com/lamyaa112/awlawiya-lamyaafahad-sdaia/actions/runs/49513767330


Acknowledgements This project was developed as part of the Software Engineering Practices for AI Systems training program delivered by SDAIA Academy.

SDAIA Academy on GitHub:https://github.com/SDAIAAcademy
