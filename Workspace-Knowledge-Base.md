# Workspace Knowledge Base

Last reviewed against the local workspace on 2026-07-10.

## Repository Model

The PayTrace workspace is not one Git repository at the root. The major
subfolders are standalone repositories and should be changed, tested, committed,
and pushed independently.

Run Python commands from the affected project root when that project has its own
`pyproject.toml`, `uv.lock`, or `.venv`.

## End-to-End Flow

1. `paytrace-file-ingest-csv` watches `${OFTL_FWCSV_ROOTDIR}/inbox`.
2. Stable CSV files are moved to `processing/`, streamed row by row, validated
   against `payment_instruction.schema.json`, and persisted for idempotency.
3. Valid rows are published to either `CSV.PAYMENTS.DOMESTIC.REQ` or
   `CSV.PAYMENTS.CROSS_BORDER.REQ` based on `transfer_type`.
4. File ingest publishes EV002 for source-row failures and EV001 after a file is
   fully processed and archived.
5. `paytrace-payment-processor` consumes the request queues, maps each row to
   ISO 20022 `pain.001.001.03`, posts XML to the ISO adapter, records
   `oftl_fwcsv_row_dispatch` status, and publishes EV003 for both successful and
   failed downstream outcomes.
6. `paytrace-adapter-iso2022` accepts raw `pain.001` XML over HTTP and returns
   ISO-style status XML.
7. `paytrace-orchestrator` consumes EV001, EV002, and EV003 from
   `paytrace.events`, checks terminal file state, and writes response CSV files
   under `${OFTL_FWCSV_RESPONSE_DIR}`.
8. `paytrace-e2e-tests` verifies progressive CSV processing, DB row status, and
   response CSV generation.

## Project Details

### `paytrace-file-ingest-csv`

- Type: long-running worker.
- Entrypoint: `uv run python src/main.py`.
- Key dependencies: `watchfiles`, `pika`, `sqlalchemy`, `psycopg2-binary`,
  `jsonschema`.
- State: PostgreSQL tables including `oftl_fwcsv_registry`,
  `oftl_fwcsv_checkpoint`, and `oftl_fwcsv_row_dispatch`.
- Messaging: publishes payment request messages to domestic/cross-border queues
  and publishes EV001/EV002 to a topic exchange.
- Important defaults:
  - `OFTL_FWCSV_ROOTDIR=./fwcsv`
  - `OFTL_RABITMQ_PUBEVENT_EXCHANGE=paytrace.events`
  - `OFTL_RABITMQ_PUBEVENT_EV001=files.csv.loaded`
  - `OFTL_RABITMQ_PUBEVENT_EV002=files.csv.row.failed`
  - `OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE=CSV.PAYMENTS.DOMESTIC.REQ`
  - `OFTL_RABITMQ_CROSS_BORDER_REQUEST_QUEUE=CSV.PAYMENTS.CROSS_BORDER.REQ`
- Exit behavior: exits with code `99` when RabbitMQ retry budget is exhausted.

### `paytrace-payment-processor`

- Type: long-running worker.
- Entrypoint: `uv run python src/main.py`.
- Key dependencies: `pika`, `sqlalchemy`, `psycopg2-binary`, `jsonschema`.
- State: updates `oftl_fwcsv_row_dispatch` to `PROCESSED` or `FAILED`.
- Messaging: consumes domestic/cross-border request queues and publishes EV003.
- ISO adapter integration:
  - `OFTL_HTTPURL_ISO20022ADAP`
  - `OFTL_HTTPURL_ISO20022TIMEOUT`
- Accepted downstream statuses: `ACTC`, `ACCP`, `ACFC`, `ACSP`, `ACSC`,
  `ACWC`, and `RCVD`.
- Exit behavior: exits with code `99` for RabbitMQ retry exhaustion and `91`
  for other startup/runtime failures.

### `paytrace-orchestrator`

- Type: long-running worker.
- Entrypoint: `uv run python src/main.py`.
- Key dependencies: `pika`, `sqlalchemy`, `psycopg2-binary`.
- Messaging: declares/binds `OFTL_RABITMQ_SAGA_REQUEST_QUEUE` to
  `OFTL_RABITMQ_SAGA_EXCHANGE` with `OFTL_RABITMQ_SAGA_SUSCRIBED_TO`.
- Subscription config accepts either a JSON array or comma-separated routing key
  list.
- Default event exchange: `paytrace.events`.
- Current workflow role: consumes file/row events, checks file completion state,
  and writes response CSVs.
- Response output config:
  - `OFTL_FWCSV_RESPONSE_DIR`
  - `OFTL_ORCHESTRATOR_COMPLETION_WAIT_SECONDS`
  - `OFTL_ORCHESTRATOR_COMPLETION_POLL_SECONDS`

### `paytrace-response-writer`

- Type: worker scaffold.
- Entrypoint: `uv run python src/main.py`.
- Current behavior: starts a RabbitMQ listener using the shared helper and logs
  received messages through `ResponseWriterHandler`.
- Note: completed response CSV generation is currently implemented in
  `paytrace-orchestrator`, not this project.

### `paytrace-adapter-iso2022`

- Type: FastAPI HTTP service.
- Entrypoint: `uv run python src/main.py`.
- Key dependencies: `fastapi`, `uvicorn`, `pydantic`, `sqlalchemy`,
  `psycopg2-binary`, `httpx`.
- Public endpoints:
  - `GET /_healthz`
  - `GET /_probe`
- Versioned API:
  - `POST ${OFTL_SCA_CONTEXT_ROOT}/v${OFTL_SCA_VERSION}/`
- Current function: accepts raw `pain.001` XML, validates message shape,
  persists metadata without storing full raw payment XML, and returns
  ISO-style status XML.
- Optional timeout: `OFTL_SCA_SERVER_TIMEOUT`.

### `paytrace-sca-service-template`

- Type: FastAPI service template.
- Entrypoint: `uv run python src/main.py`.
- Public endpoints:
  - `GET /_healthz`
  - `GET /_probe`
- Versioned API:
  - `GET ${OFTL_SCA_CONTEXT_ROOT}/v${OFTL_SCA_VERSION}/`
- Purpose: starting point for new PayTrace HTTP services with standard config,
  logging, DB startup validation, and route layout.

### `paytrace-e2e-tests`

- Type: pytest utility project.
- Command: `uv run pytest tests -v`.
- Current focus:
  - Progressive CSV ingestion checks for `5`, `50`, `100`, and `1000` rows by
    default.
  - Unique `transfer_id` generation per file.
  - DB verification that rows reach `PROCESSED`.
  - Response CSV verification under `${OFTL_E2E_FWCSV_ROOTDIR}/response`.
- Custom record counts:
  - `uv run pytest tests/test_fwcsv_progressive_processing.py -v --progressive-record-counts=5,10,15`

### `paytrace-deployment`

- Type: local Docker Compose deployment project.
- Compose file: `compose/docker-compose.yml`.
- Services:
  - `paytrace-postgres`
  - `paytrace-postgres-init`
  - `paytrace-rabbitmq`
  - `paytrace-file-ingest`
  - `paytrace-adapter-iso2022`
  - `paytrace-payment-processor`
  - `paytrace-orchestrator`
- Runtime file variables:
  - `PAYTRACE_ENV_FILE` points to the app environment file used by containers.
  - `PAYTRACE_FWCSV_HOST_DIR` overrides the host-side CSV workspace.
- Compose overrides internal container hostnames for PostgreSQL and RabbitMQ.

### `paytrace-oss-components`

- Type: infrastructure snippets.
- Current assets:
  - `postgres/compose.yml`
  - `rabitmq/compose.yml`
  - `rabitmq/enabled_plugins`
- Note: the folder name and RabbitMQ variable spellings currently use existing
  project spelling conventions and should not be silently renamed.

## Shared Data And Messaging Contracts

### File Directories

The CSV workspace convention is:

```text
fwcsv/
  inbox/
  processing/
  archive/
  error/
  response/
```

### Database

Shared runtime state uses PostgreSQL. Components should respect
`OFTL_POSTGRESDB_SCHEMA` through their existing DB helper/search-path behavior.

Important ingest tables:

- `oftl_fwcsv_registry`
- `oftl_fwcsv_checkpoint`
- `oftl_fwcsv_row_dispatch`

### Queues And Exchange

|Name|Default|Purpose|
|---|---|---|
|Domestic request queue|`CSV.PAYMENTS.DOMESTIC.REQ`|Domestic payment row work queue.|
|Cross-border request queue|`CSV.PAYMENTS.CROSS_BORDER.REQ`|Cross-border payment row work queue.|
|Business event exchange|`paytrace.events`|Topic exchange for EV001, EV002, and EV003.|
|Saga request queue|`OFTL.SAGA.REQ`|Orchestrator queue bound to business event topics.|

Keep `paytrace-file-ingest-csv` `OFTL_RABITMQ_PUBEVENT_EXCHANGE` aligned with
`paytrace-orchestrator` and `paytrace-payment-processor`
`OFTL_RABITMQ_SAGA_EXCHANGE`.

## Testing Commands

Run from each affected project root:

```bash
uv sync
uv run pytest tests -v
```

Documentation-only changes do not require tests, but docs should still be
checked against source, `.env.example`, README files, and Compose definitions.
