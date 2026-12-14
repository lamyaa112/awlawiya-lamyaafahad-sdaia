# Architecture (Day 2)

## Request Path & Ports
- External host port: `127.0.0.1:8081` (mapped via `compose.yaml`)
- Internal container port: `8000` (FastAPI / uvicorn inside `api` service)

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
         v
[Model: priority.json]
