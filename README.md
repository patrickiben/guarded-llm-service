# guarded-llm-service

**Send a draft and its source figures to `POST /evaluate`.** The example response identifies two invented numbers, a prohibited phrase and a required percentage the writer left out. Each finding gives a reviewer a specific value or phrase to investigate.

This FastAPI service makes the [`numguard`](https://github.com/patrickiben/numguard) checks available over HTTP. Run it locally or in Docker, inspect a request and follow evaluation failures and latency through Prometheus metrics.

[![Continuous integration](https://github.com/patrickiben/guarded-llm-service/actions/workflows/ci.yml/badge.svg)](https://github.com/patrickiben/guarded-llm-service/actions/workflows/ci.yml)
&nbsp;·&nbsp; FastAPI · Docker · Python ≥ 3.9 · MIT

[Start the service](#quickstart) · [Endpoints](#endpoints) · [Example request](#example) · [Tests](#tests--ci) · [Deployment](#deploy)

The [API tests](tests/test_api.py) illustrate an important distinction. An invalid request returns HTTP 422. A valid request can return HTTP 200 with a draft that fails review. The checker in `app/guard.py` and the metrics in `app/metrics.py` use only the Python standard library.

**Scope:** this checks numeric value membership, not units, sentence meaning, upstream truth or completeness. Spelled-out numbers and letter-led identifiers are outside its numeric grammar. A passing response requires human review. See the shared [numeric contract](NUMERIC_CONTRACT.md).

Invalid requests (duplicate/empty fact names, unknown/nonnumeric required facts, non-finite values, or negative/non-finite tolerances) return **422**. Malformed numeric tokens in a draft return **200** with `passed=false` and a `numeric_format` finding. The dependency-free Python core raises `ValueError` for invalid configuration.

---

## Quickstart

**Local:**
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Docker:**
```bash
docker build -t guarded-llm-service .
docker run -p 8000:8000 guarded-llm-service
```

**No dependencies at all** (core logic only):
```bash
python selftest.py
```

---

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET`  | `/health` | Liveness probe (used by the Docker `HEALTHCHECK`). |
| `POST` | `/evaluate` | Evaluate a draft against its facts → `{passed, n_errors, findings}`. |
| `GET`  | `/metrics` | Prometheus exposition (requests, evaluations, gate failures, latency quantiles). |
| `GET`  | `/metrics.json` | The same metrics as JSON. |

Every response carries an `X-Response-Time-ms` header from the timing middleware.

---

## Example

```bash
curl -X POST localhost:8000/evaluate -H 'content-type: application/json' --data @examples/request.json
```

Request (`examples/request.json`) contains two fabricated numbers and a banned claim. Real response:

```json
{
  "passed": false,
  "n_errors": 4,
  "findings": [
    {"check": "numbers_grounded",   "severity": "ERROR", "message": "Untraceable number '18' is not supported by any fact."},
    {"check": "numbers_grounded",   "severity": "ERROR", "message": "Untraceable number '75.0' is not supported by any fact."},
    {"check": "unsupported_claims", "severity": "ERROR", "message": "Unsupported qualitative claim: 'well tolerated'."},
    {"check": "required_facts",     "severity": "ERROR", "message": "Required fact 'pct_any_ae' (79.2 %) is missing from the text."}
  ]
}
```

`GET /metrics` (real output):

```
# HELP guard_requests_total Total HTTP requests served.
# TYPE guard_requests_total counter
guard_requests_total 3
# HELP guard_evaluations_total Total guardrail evaluations.
# TYPE guard_evaluations_total counter
guard_evaluations_total 2
# HELP guard_gate_failures_total Drafts that failed the guardrail.
# TYPE guard_gate_failures_total counter
guard_gate_failures_total 1
# TYPE guard_request_latency_ms summary
guard_request_latency_ms{quantile="0.5"} 0.9
guard_request_latency_ms{quantile="0.95"} 0.92
```

---

## How it's built (and why)

```
app/
├── guard.py     # the guardrail core      — pure stdlib, mirrors numguard
├── metrics.py   # counters + p50/p95      — pure stdlib, thread-safe, Prometheus exposition
├── schemas.py   # pydantic request/response models
└── main.py      # FastAPI: routes + timing middleware  (the only part needing fastapi)
```

The design deliberately keeps the **business logic dependency-free** so it has a runnable proof (`python selftest.py`) that needs nothing installed, while the HTTP concerns live in a thin, swappable layer. The Dockerfile runs as a **non-root user** with a built-in `HEALTHCHECK`; the metrics are real (latency is sampled in a bounded window) but intentionally in-memory — a production deployment would swap in `prometheus_client` / OpenTelemetry behind the same call sites.

---

## Tests & CI

Install the development dependencies from the repository root. They include pytest and HTTPX, which the API tests require.

```bash
python -m pip install '.[dev]'
python -m pytest -q  # core, API, numeric-contract and configuration regressions
```

GitHub Actions checks Python 3.9, 3.12 and 3.14, including an isolated wheel/core import. It also runs the zero-dependency core self-test, the full pytest suite (with deps), and a **Docker build + live container smoke test** (`docker run` → `curl /health` and `/evaluate`). So "it builds and serves" is proven by CI, not just claimed.

## Deploy

The image runs on any container host — Fly.io, Render, Google Cloud Run, AWS App Runner, a Kubernetes pod. It listens on `:8000`, exposes `/health` for probes, and `/metrics` for scraping.

## Roadmap

- [ ] Pluggable **model backend** (route a real local/cloud LLM to *generate*, then guard its output)
- [x] Byte-identical vendored numeric core with contract/digest checks; see [synchronization](NUMERIC_CONTRACT.md#synchronizing-copies)
- [ ] Structured request logging + trace IDs
- [ ] Rate limiting and API-key auth for a public deployment

## Status & honesty note

This proof of concept includes a container, health checks, continuous integration and metrics. The metrics live in memory. The service lacks authentication and rate limiting. Keep those limits in mind when choosing where to run it.

## License

MIT — see [LICENSE](LICENSE). Built by Patrick Iben (`p.iben@saeny.net`). Companion projects: [`numguard`](https://github.com/patrickiben/numguard), [`grounded-rag`](https://github.com/patrickiben/grounded-rag).
