# PayTrace Docker Installation Guide

This guide starts the local PayTrace runtime from the `paytrace-deployment` project using Docker Compose.

The Compose stack includes:

- `paytrace-postgres`
- `paytrace-postgres-init`
- `paytrace-rabbitmq`
- `paytrace-file-ingest`
- `paytrace-adapter-iso2022`
- `paytrace-payment-processor`
- `paytrace-orchestrator`

## Prerequisites

- Docker Engine or Docker Desktop with Docker Compose v2.
- A local PayTrace workspace checkout.
- A writable CSV workspace at `fwcsv/`.
- Access to pull these images:
  - `dhi.io/postgres:18-alpine3.22-dev`
  - `dhi.io/rabbitmq:4.2`
  - `openfintechlab/paytrace-file-ingest:latest`
  - `openfintechlab/paytrace-adapter-iso2022:latest`
  - `openfintechlab/paytrace-payment-processor:latest`
  - `openfintechlab/paytrace-orchestrator:latest`

Run all commands from the deployment project:

```bash
cd paytrace-deployment
```

On Windows PowerShell:

```powershell
Set-Location .\paytrace-deployment
```

## Environment File

Create or update `paytrace-deployment/config/.env`.

Use sample values for local development only. Do not commit real passwords, bearer tokens, idempotency keys, or customer data.

```dotenv
PAYTRACE_ENV_FILE=../config/.env
PAYTRACE_FWCSV_HOST_DIR=../../fwcsv
PAYTRACE_DOCKER_PLATFORM=linux/amd64

OFTL_LOG_LEVEL=INFO
OFTL_LOG_FORMAT=[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s

OFTL_SCA_CONTEXT_ROOT=/adapter/iso20022/
OFTL_SCA_VERSION=1
OFTL_SCA_HOST=0.0.0.0
OFTL_SCA_PORT=8081

OFTL_POSTGRESDB_USERNAME=admin
OFTL_POSTGRESDB_PASSWORD=[SET LOCALLY]
OFTL_POSTGRESDB_HOST=paytrace-postgres
OFTL_POSTGRESDB_PORT=5432
OFTL_POSTGRESDB_NAME=paytrace
OFTL_POSTGRESDB_SCHEMA=paytrace_ingest
OFTL_POSTGRESDB_POOLSIZE=10

OFTL_FWCSV_ROOTDIR=/app/fwcsv
OFTL_FWCSV_RESPONSE_DIR=/app/fwcsv/response
OFTL_FWCSV_SCAN_INTERVAL_SECONDS=10
OFTL_FWCSV_STABILITY_WINDOW_SECONDS=5
OFTL_FWCSV_STABILITY_PROBE_SECONDS=1
OFTL_FWCSV_CLAIM_RETRY_SECONDS=2
OFTL_FWCSV_CLAIM_MAX_WAIT_SECONDS=60
OFTL_FWCSV_WORKER_COUNT=2
OFTL_FWCSV_QUEUE_MAXSIZE=1000
OFTL_FWCSV_CHECKPOINT_EVERY_ROWS=1000
OFTL_FWCSV_FILE_ENCODING=utf-8

OFTL_ORCHESTRATOR_COMPLETION_WAIT_SECONDS=5
OFTL_ORCHESTRATOR_COMPLETION_POLL_SECONDS=0.5

OFTL_RABITMQ_HOST=paytrace-rabbitmq
OFTL_RABITMQ_PORT=5672
OFTL_RABITMQ_USERNAME=admin
OFTL_RABITMQ_PASSWORD_SECRET=[SET LOCALLY]
OFTL_RABITMQ_VHOST=/
OFTL_RABITMQ_HEARTBEAT=60
OFTL_RABITMQ_BLOCKED_CONNECTION_TIMEOUT=30
OFTL_RABITMQ_CONNECTION_ATTEMPTS=3
OFTL_RABITMQ_CONN_RETRYCOUNT=3
OFTL_RABITMQ_RETRY_DELAY=2
OFTL_RABITMQ_SOCKET_TIMEOUT=5
OFTL_RABITMQ_STACK_TIMEOUT=10
OFTL_RABITMQ_QUEUE_DURABLE=true
OFTL_RABITMQ_EXCHANGE_DURABLE=true
OFTL_RABITMQ_EXCHANGE_TYPE=topic
OFTL_RABITMQ_MESSAGE_PERSISTENT=true
OFTL_RABITMQ_PUBLISH_MANDATORY=false
OFTL_RABITMQ_PREFETCH_COUNT=1
OFTL_RABITMQ_AUTOACK=false
OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE=CSV.PAYMENTS.DOMESTIC.REQ
OFTL_RABITMQ_CROSS_BORDER_REQUEST_QUEUE=CSV.PAYMENTS.CROSS_BORDER.REQ
OFTL_RABITMQ_PUBEVENT_EXCHANGE=paytrace.events
OFTL_RABITMQ_PUBEVENT_EV001=files.csv.loaded
OFTL_RABITMQ_PUBEVENT_EV002=files.csv.row.failed
OFTL_RABITMQ_PUBEVENT_EV003=payment.row.processed
OFTL_RABITMQ_SAGA_EXCHANGE=paytrace.events
OFTL_RABITMQ_SAGA_REQUEST_QUEUE=OFTL.SAGA.REQ
OFTL_RABITMQ_SAGA_SUSCRIBED_TO=files.csv.loaded,files.csv.row.failed,payment.row.processed

OFTL_HTTPURL_ISO20022ADAP=http://paytrace-adapter-iso2022:8081/adapter/iso20022/v1/
OFTL_HTTPURL_ISO20022TIMEOUT=5
OFTL_HTTP_AUTHORIZATION_SECRET=[SET LOCALLY]
OFTL_HTTP_X_TRANSACTION_ID=txn-local-example
OFTL_HTTP_X_CORRELATION_ID=corr-local-example
OFTL_HTTP_IDEMPOTENCY_KEY=idem-local-example
OFTL_HTTP_ACCEPT_LANGUAGE=en-US
OFTL_HTTP_CONTENT_TYPE=application/xml
```

`PAYTRACE_ENV_FILE` is consumed by Compose as the service `env_file`. In this Compose file, relative `env_file` paths are resolved from `compose/docker-compose.yml`, so `../config/.env` points to `paytrace-deployment/config/.env`.

`PAYTRACE_FWCSV_HOST_DIR` is the host folder mounted into the application containers as `/app/fwcsv`.

`PAYTRACE_DOCKER_PLATFORM=linux/amd64` is useful on Apple Silicon or other ARM hosts when an image tag is currently amd64-only. Remove it or set it to the native platform after all image tags are published as multi-architecture manifests.

## Windows PowerShell

Create the CSV workspace folders:

```powershell
New-Item -ItemType Directory -Force ..\fwcsv\inbox, ..\fwcsv\archive, ..\fwcsv\error, ..\fwcsv\response
```

Set environment variables for the current terminal session:

```powershell
$env:PAYTRACE_ENV_FILE="../config/.env"
$env:PAYTRACE_FWCSV_HOST_DIR="../../fwcsv"
$env:PAYTRACE_DOCKER_PLATFORM="linux/amd64"
```

Validate the Compose configuration:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml config --quiet
```

Pull images:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml pull
```

Start the stack:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml up -d
```

Check status:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml ps
```

Follow logs:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml logs -f
```

Stop the stack:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml down
```

Reset local containers and the PostgreSQL volume only when you intentionally want to remove local runtime data:

```powershell
docker compose --env-file .\config\.env -f .\compose\docker-compose.yml down -v
```

## Linux Bash

Create the CSV workspace folders:

```bash
mkdir -p ../fwcsv/inbox ../fwcsv/archive ../fwcsv/error ../fwcsv/response
```

Set environment variables for the current terminal session:

```bash
export PAYTRACE_ENV_FILE="../config/.env"
export PAYTRACE_FWCSV_HOST_DIR="../../fwcsv"
export PAYTRACE_DOCKER_PLATFORM="linux/amd64"
```

Validate the Compose configuration:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml config --quiet
```

Pull images:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml pull
```

Start the stack:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml up -d
```

Check status:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml ps
```

Follow logs:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml logs -f
```

Stop the stack:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml down
```

Reset local containers and the PostgreSQL volume only when you intentionally want to remove local runtime data:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml down -v
```

## Service Endpoints

- RabbitMQ AMQP: `localhost:5672`
- RabbitMQ management UI: `http://localhost:15672`
- PostgreSQL: `localhost:5432`
- ISO 20022 adapter health: `http://localhost:8081/_healthz`
- ISO 20022 adapter probe: `http://localhost:8081/_probe`

Use the local usernames from `config/.env`. Use passwords only from your local secret store or private local `.env`; do not document real values in the wiki.

## Common Operations

Start one service after editing its configuration:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml up -d paytrace-payment-processor
```

View logs for one service:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml logs -f paytrace-payment-processor
```

Restart one service:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml restart paytrace-payment-processor
```

Run PostgreSQL manually:

```bash
docker compose --env-file ./config/.env -f ./compose/docker-compose.yml exec paytrace-postgres psql -U admin -d paytrace
```

## Notes

- Keep `OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE` spelled exactly as shown. The current services use that spelling.
- Keep `OFTL_RABITMQ_SAGA_SUSCRIBED_TO` spelled exactly as shown. The current orchestrator uses that spelling.
- Use service names such as `paytrace-postgres`, `paytrace-rabbitmq`, and `paytrace-adapter-iso2022` inside containers.
- Use `localhost` only from the host machine.
- Use `host.docker.internal` only when a container must call a service running directly on the host.
