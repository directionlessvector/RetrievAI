# Groundline

**Answers that stay on the evidence.** Groundline is a reference implementation of a multi-tenant, agentic RAG backend. It is built around what usually goes missing in RAG demos: tenant isolation, recoverable ingestion, citation-grounded answers, evals, tracing, and rate limiting.

> Not a chat UI and not a LangChain/LangGraph wrapper. The orchestration is plain Python so the control flow and failure behavior are easy to read.

## Highlights

| Area | What you get |
| --- | --- |
| Tenancy | Tenant ID comes from JWT claims only, and is enforced in routes, retrieval and admin replay |
| Ingestion | Async pipeline on Redis Streams with a dead-letter queue and replay |
| Retrieval | Hybrid BM25 + vector search on OpenSearch with score fusion |
| Agents | Explicit planner → retriever → critic → finalizer stages |
| Grounding | Every answer carries citations; weak evidence produces a refusal |
| Evals | JSONL datasets, scored reports (containment, citation precision/recall, refusal accuracy, latency) |
| Observability | OpenTelemetry spans across API, ingestion, retrieval and agent steps |
| Protection | Redis Lua sliding-window rate limits, per tenant and endpoint |
| Ops docs | Written failure cases with detection, reproduction and mitigation |

## How it works

### Ingestion

```mermaid
flowchart LR
  Client --> API["FastAPI"] --> Auth["JWT auth"] --> Upload["Document upload"]
  Upload --> Stream["Redis stream"] --> Worker["Ingestion worker"]
  Worker --> Chunker --> Index["OpenSearch (BM25 + vector)"]
  Worker --> Meta["Postgres metadata"]
  Worker -. on failure .-> DLQ["Dead-letter queue"]
```

1. The API stores document metadata and enqueues a job.
2. The worker chunks and indexes the content, then marks the document indexed.
3. Failures land in the DLQ with stage, retry count, tenant ID and document ID, and can be replayed.

### Ask

```mermaid
flowchart LR
  Client --> API["FastAPI"] --> Auth["JWT auth"] --> Tenant["Tenant filter"]
  Tenant --> Limit["Rate limiter"] --> Agent["Agent runtime"]
  Agent --> Planner --> Retriever --> Critic --> Finalizer
  Retriever --> Index["OpenSearch"]
  Agent --> Traces["OpenTelemetry"]
```

1. **Planner** chooses to retrieve, refuse, or ask a clarifying question.
2. **Retriever** runs tenant-filtered hybrid retrieval.
3. **Critic** checks citation coverage and evidence support.
4. **Finalizer** returns a cited answer or a refusal.

## Quickstart

Requires Python 3.11+, Docker with Compose, Make and Git.

```bash
git clone https://github.com/directionlessvector/AskPDF.git groundline
cd groundline
python -m venv .venv && source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
make setup        # install dependencies
make docker-up    # Postgres, Redis, OpenSearch
make seed         # load demo documents
make dev          # start the API on :8000
```

Then, in another shell:

```bash
curl http://localhost:8000/health

curl -X POST http://localhost:8000/auth/demo-token \
  -H "Content-Type: application/json" \
  -d '{"tenant_id":"demo","subject":"demo-user"}'
```

Use the returned token as `Authorization: Bearer <token>` on the other endpoints.

### Make targets

| Command | Purpose |
| --- | --- |
| `make setup` | Install dependencies |
| `make dev` | Run the API with reload |
| `make test` | Run the test suite |
| `make lint` / `make format` | Lint / format |
| `make seed` | Seed demo data |
| `make eval` | Run the eval harness |
| `make benchmark` | Run the benchmark |
| `make docker-up` / `make docker-down` | Start / stop local services |

## API

| Method | Path | Description |
| --- | --- | --- |
| GET | `/health` | Liveness check |
| POST | `/auth/demo-token` | Issue a demo JWT |
| GET | `/auth/whoami` | Show the caller's claims |
| POST | `/documents` | Upload a document for ingestion |
| GET | `/documents` | List the tenant's documents |
| POST | `/ask` | Ask a question |
| GET | `/admin/dlq` | List dead-lettered jobs |
| POST | `/admin/dlq/replay` | Replay a dead-lettered job |
| POST | `/evals/run` | Run evals |

Example `/ask` response:

```json
{
  "answer": "Based on the retrieved tenant documents: ...",
  "citations": [
    {
      "document_id": "doc_marketplace_policy",
      "chunk_id": "chunk_marketplace_policy",
      "title": "Marketplace Policy",
      "quote": "The marketplace policy requires sellers..."
    }
  ],
  "refused": false,
  "trace_id": "66875e46c211c9d53cde72b9675135ba",
  "retrieval": { "top_k": 5, "bm25_hits": 1, "vector_hits": 1 }
}
```

## Evals and tracing

`make eval` writes `evals/expected/latest_report.{json,md}`. Metrics: answer containment, citation precision and recall, refusal accuracy, unsupported-claim rate, and p50/p95 latency. See [docs/eval-methodology.md](docs/eval-methodology.md).

Tracing is console-exported by default:

```bash
TRACING_ENABLED=true TRACING_CONSOLE_EXPORTER=true make dev
```

Every `/ask` response includes a `trace_id`.

## Tenant isolation

Tests cover these cases:

- tenant A cannot list tenant B's documents
- tenant A cannot retrieve tenant B's chunks
- tenant A cannot replay tenant B's DLQ jobs
- a tenant ID in the request body never overrides the JWT

## Rate limiting

`/ask`, `/documents` and `/evals/run` are limited per tenant and endpoint. If Redis is unavailable:

- `/ask` fails open and sets `X-RateLimit-Degraded: true`
- `/documents` and `/evals/run` fail closed with `503`

## Benchmarks

`make benchmark` writes `benchmark_reports/latest.{json,md}` with throughput, p50/p95 latency, failure rate, refusal count and rate-limit block rate.

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment](docs/deployment.md)
- [Eval methodology](docs/eval-methodology.md)
- [Failure modes](docs/failure-modes.md)
- [Production notes](docs/production-notes.md)
- [`failure_cases/`](failure_cases/): bad retrieval, unsupported answer, missing citation, tenant isolation breach, ingestion failure, model timeout, rate limit exceeded

## Project layout

```text
app/
  agents/       planner, retriever, critic, finalizer runtime
  api/          FastAPI routes
  auth/         JWT helpers and tenant claims
  db/           models and sessions
  evals/        scoring and report generation
  ingestion/    chunking and ingestion pipeline
  rate_limit/   Redis Lua sliding-window limiter
  retrieval/    OpenSearch retrieval and score fusion
  telemetry/    OpenTelemetry setup
  tenants/      tenant isolation helpers
  workers/      ingestion worker and DLQ
evals/          JSONL datasets and reports
failure_cases/  operational failure playbooks
scripts/        seed, eval, benchmark, demo token
tests/          unit and integration tests
```

## Non-goals and roadmap

Out of scope: a polished UI, a managed production deployment, real tenant onboarding, and hardened secrets management.

Next steps for production:

- managed Postgres, Redis and OpenSearch
- Alembic migrations
- a real OpenAI-compatible model provider with timeouts and fallback
- eval gates in CI and retrieval drift monitoring
- worker autoscaling and poison-message thresholds
- OTLP/Jaeger trace export
- secrets management, tenant onboarding and audit logs
