# PayTrace Knowledge Base

PayTrace is a multi-repository Python 3.11+ workspace for file-based payment
processing, ISO 20022 adaptation, saga/event coordination, and local runtime
deployment.

## Current Pages

- [Workspace Knowledge Base](Workspace-Knowledge-Base)
- [Solution Architecture](Alpha01:-Solution-Architecture)
- [Business Events](Business-Events)
- [Environment Variables](Environment-Variables)
- [API Message Model](Paytrace-API-Message-Model-(HTTP‐Header–First-Design))
- [Developer Guidelines](Developer)
- [Version Management Policy](Version-Management-Policy)

## Project Inventory

|Project|Type|Current Responsibility|
|---|---|---|
|`paytrace-file-ingest-csv`|Worker|Watches CSV inbox files, validates rows, records file/row state, publishes payment request messages, and emits EV001/EV002 lifecycle events.|
|`paytrace-payment-processor`|Worker|Consumes domestic and cross-border payment request queues, maps payment rows to ISO 20022 XML, calls the ISO adapter, updates row dispatch state, and emits EV003.|
|`paytrace-orchestrator`|Worker|Consumes PayTrace topic events, evaluates file completion, and writes completed response CSV files.|
|`paytrace-response-writer`|Worker scaffold|Contains a RabbitMQ listener and minimal message handler; response-file generation currently lives in `paytrace-orchestrator`.|
|`paytrace-adapter-iso2022`|FastAPI service|Accepts `pain.001` XML, validates message shape, persists simulator metadata, and returns ISO-style status XML.|
|`paytrace-sca-service-template`|FastAPI template|Reusable starter for PayTrace HTTP services with standard routing, health endpoints, config loading, logging, and DB checks.|
|`paytrace-e2e-tests`|Test project|Runs pytest-based end-to-end checks for CSV ingest, row processing, DB status, and response CSV output.|
|`paytrace-deployment`|Deployment project|Provides Docker Compose runtime for PostgreSQL, RabbitMQ, file ingest, ISO adapter, payment processor, and orchestrator.|
|`paytrace-oss-components`|Infrastructure snippets|Contains standalone PostgreSQL and RabbitMQ compose assets.|
|`fwcsv`|Local data workspace|Shared local file exchange tree with `inbox`, `processing`, `archive`, `error`, and `response` directories.|
|`pytrace-backlogs`|Backlog/docs repo|Stores source documentation assets and scripts.|
|`pytrace-backlogs.wiki`|Knowledge base|Stores this wiki.|

## Runtime Baseline

- Run commands from the affected project root.
- Use `uv sync` and `uv run ...` for Python projects.
- Keep `.env` local and commit only safe `.env.example` files.
- Worker services do not expose HTTP health endpoints unless explicitly stated.
- HTTP services expose public `/_healthz` and `/_probe` endpoints.
- The shared business event exchange is `paytrace.events`.
