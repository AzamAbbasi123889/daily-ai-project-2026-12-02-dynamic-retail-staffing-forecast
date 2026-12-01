# Implementation Checklist

Build the application yourself using `PROJECT_BRIEF.md`.

## Initial setup

- [ ] Read the project specification.
- [ ] Review the architecture and data model.
- [ ] Create a Python virtual environment.
- [ ] Install and pin the required dependencies.
- [ ] Configure credentials through environment variables.
- [ ] Review the data privacy and security requirements.

## Project acceptance criteria

- [ ] Data tables contain >10,000 rows per entity
- [ ] Temporal patterns (weekly peaks, holiday spikes) are visible
- [ ] GET /forecast/{store_id}?start=...&end=... returns JSON with 95% CI and staff suggestion
- [ ] Response time <200 ms for cached date range
- [ ] Recommendations respect max/min staff per zone
- [ ] Explainability field lists top three drivers (e.g., weather, event)
- [ ] Dashboard loads <2 s locally
- [ ] Interactive chart allows hour‑by‑hour view
- [ ] Set up repo with Docker‑Compose, define PostgreSQL schema
- [ ] Implement synthetic data generator
- [ ] Build FastAPI forecast endpoint with placeholder model
- [ ] Create React dashboard displaying static sample data
- [ ] Write unit tests for ingestion and forecast logic
- [ ] Configure GitHub Actions for lint, test, Docker build
- [ ] Unit tests for each ingestion endpoint (schema validation, duplicate handling)
- [ ] Integration test: end‑to‑end flow from data upload to forecast API response
- [ ] Model tests: verify Prophet seasonality components and LightGBM feature importance on synthetic data
- [ ] Performance test: ensure Redis cache reduces second‑call latency below 100 ms
- [ ] Security test: confirm no raw CSV data is logged
- [ ] Accessibility test for dashboard (WCAG 2.1 AA)
- [ ] Dockerize each component; orchestrate with Docker‑Compose for local dev
- [ ] Push images to GitHub Container Registry via Actions
- [ ] Deploy to a managed VPS (e.g., Railway or Render) using Docker‑Compose or simple Kubernetes manifest
- [ ] Configure HTTPS via Let's Encrypt (Traefik)
- [ ] Enable health‑check endpoints and Prometheus scraping

## Before completion

- [ ] Implement the planned MVP features.
- [ ] Add unit and integration tests.
- [ ] Run the test suite.
- [ ] Measure the evaluation metrics in the brief.
- [ ] Record actual results and known limitations.
- [ ] Document setup and deployment.
- [ ] Update the README to reflect the implemented features.
- [ ] Add only verified outcomes to your resume.
