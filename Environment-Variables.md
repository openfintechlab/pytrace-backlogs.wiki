# Environment Variables Documentation

<!-- markdownlint-disable MD013 -->

## 1. Overview

This document defines the naming conventions, structure, and classification of
environment variables used across the application.

All environment variables must follow the standardized naming convention to
ensure:

- Consistency across microservices
- Secure secret management
- CI/CD compatibility
- Cloud-native portability
- Ease of configuration management

---

## 2. Naming Convention

All environment variables **must** follow the regex pattern:

```regex
^OFTL_[A-Z0-9]+_[A-Z0-9_]+(?:_SECRET)?$
```

### 2.1 Regex Breakdown

|Regex Part|Meaning|
|---|---|
|`^`|Start of string|
|`OFTL_`|Mandatory prefix for OpenFintechLab variables|
|`[A-Z0-9]+`|Service or domain identifier (uppercase, no spaces)|
|`_`|Separator|
|`[A-Z0-9_]+`|Configuration key (uppercase, may include underscores)|
|`(?:_SECRET)?`|Optional _SECRET suffix for sensitive values|
|`$`|End of string|

### 2.2 Naming Structure

```text
OFTL_<SCOPE>_<CONFIG_KEY>[_SECRET]
```

Components:

- OFTL → OpenFintechLab global prefix
- SCOPE → Either COMMON or specific service name
- CONFIG_KEY → Functional configuration identifier
- _SECRET → Optional suffix for sensitive values

### 2.3 Valid Examples

```text
OFTL_COMMON_LOG_LEVEL
OFTL_COMMON_ENVIRONMENT
OFTL_SCA_DATABASE_URL
OFTL_SCA_DATABASE_PASSWORD_SECRET
OFTL_GATEWAY_JWT_PRIVATE_KEY_SECRET
OFTL_RABBITMQ_HOST
```

### 2.4 Invalid Examples

```text
oftl_common_log_level          # lowercase not allowed
OFTL-DB-URL                    # hyphen not allowed
OPENFINTECH_DB_URL             # incorrect prefix
OFTL_COMMON_SECRET_KEY         # should end with _SECRET
```

---

## 3. Environment Variables Classification

Environment variables are grouped into common variables and service-specific
variables. This wiki is intentionally generic, so section 3 records the known
configuration families used across PayTrace projects and can be referenced when
adding or reviewing service configuration.

Different projects use different subsets of these variables. For example:

- `paytrace-payment-processor` currently uses logging, selected service
  metadata, PostgreSQL, and RabbitMQ variables.
- `paytrace-file-ingest-csv` uses logging, service metadata, PostgreSQL, CSV
  file watcher, and RabbitMQ variables.
- `paytrace-orchestrator` uses logging, PostgreSQL, RabbitMQ saga subscription,
  and response CSV generation variables.
- `paytrace-adapter-iso2022` uses logging, service metadata (including request
  timeout), and PostgreSQL variables.
- `paytrace-e2e-tests` uses PostgreSQL and `OFTL_E2E_*` variables.

The service-specific variables fall into these functional groups:

1. Logging and shared runtime variables
2. Service metadata variables
3. PostgreSQL connection variables
4. CSV file watcher variables
5. RabbitMQ integration variables

### 3.1 Logging And Shared Runtime Variables

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_LOG_LEVEL`|Application logging level|No|`INFO`|
|`OFTL_LOG_FORMAT`|Log message format string|No|`[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s`|

### 3.2 Service Metadata Variables

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_SCA_CONTEXT_ROOT`|Service context root used by SCA-aligned HTTP services|No|`/sca`|
|`OFTL_SCA_VERSION`|Service/application version identifier|No|`1`|
|`OFTL_SCA_HOST`|Host binding for HTTP service runtime where applicable|No|`0.0.0.0`|
|`OFTL_SCA_PORT`|Port binding for HTTP service runtime where applicable|No|`8081`|
|`OFTL_SCA_SERVER_TIMEOUT`|Request timeout in seconds; exceeding it returns HTTP 500|No|`disabled` (no timeout)|

Notes:

- In `paytrace-payment-processor`, `OFTL_SCA_VERSION` is currently read for
  startup banner logging.
- `OFTL_SCA_CONTEXT_ROOT`, `OFTL_SCA_HOST`, `OFTL_SCA_PORT`, and `OFTL_SCA_SERVER_TIMEOUT`
  are actively used by `paytrace-adapter-iso2022` for API routing and request lifecycle management.
- `OFTL_SCA_CONTEXT_ROOT`, `OFTL_SCA_HOST`, and `OFTL_SCA_PORT` are documented
  in the processor README but are not currently read by the processor source
  code.

### 3.3 PostgreSQL Connection Variables

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_POSTGRESDB_USERNAME`|PostgreSQL username|Yes|`admin`|
|`OFTL_POSTGRESDB_PASSWORD`|PostgreSQL password|Yes|`[CHANGE ME]`|
|`OFTL_POSTGRESDB_HOST`|PostgreSQL host name or IP address|Yes|`localhost`|
|`OFTL_POSTGRESDB_PORT`|PostgreSQL port|Yes|`5432`|
|`OFTL_POSTGRESDB_NAME`|Database name|Yes for services that initialize DB connectivity at startup|`paytrace`|
|`OFTL_POSTGRESDB_SCHEMA`|Schema/search path used by the service or worker|No|`default`|
|`OFTL_POSTGRESDB_POOLSIZE`|Connection pool size|No|`10`|

Notes:

- In `paytrace-payment-processor`, `OFTL_POSTGRESDB_USERNAME`,
  `OFTL_POSTGRESDB_PASSWORD`, `OFTL_POSTGRESDB_HOST`,
  `OFTL_POSTGRESDB_PORT`, and `OFTL_POSTGRESDB_NAME` are required for startup.
- In `paytrace-payment-processor`, `OFTL_POSTGRESDB_PORT` must be numeric.
- In `paytrace-payment-processor`, `OFTL_POSTGRESDB_SCHEMA` falls back to
  `default` when unset or blank.

### 3.4 CSV File Watcher Variables

These variables are used by `paytrace-file-ingest-csv` to control directory
watching, file stability checks, worker concurrency, queue sizing, and CSV
read behavior.

### 3.5 RabbitMQ Integration Variables

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_RABITMQ_HOST`|RabbitMQ host name or IP address|No|`localhost`|
|`OFTL_RABITMQ_PORT`|RabbitMQ port|No|`5672`|
|`OFTL_RABITMQ_USERNAME`|RabbitMQ username|No|`guest`|
|`OFTL_RABITMQ_PASSWORD_SECRET`|RabbitMQ password or secret reference|No|`guest`|
|`OFTL_RABITMQ_VHOST`|RabbitMQ virtual host|No|`/`|
|`OFTL_RABITMQ_HEARTBEAT`|AMQP heartbeat interval in seconds|No|`60`|
|`OFTL_RABITMQ_BLOCKED_CONNECTION_TIMEOUT`|Timeout for blocked connections|No|`30`|
|`OFTL_RABITMQ_CONNECTION_ATTEMPTS`|Library-level connection attempts per connect cycle|No|`3`|
|`OFTL_RABITMQ_CONN_RETRYCOUNT`|Application-level retry cycles before the service gives up|No|`3`|
|`OFTL_RABITMQ_RETRY_DELAY`|Delay between reconnection attempts in seconds|No|`2`|
|`OFTL_RABITMQ_SOCKET_TIMEOUT`|Socket timeout in seconds|No|`5`|
|`OFTL_RABITMQ_QUEUE_DURABLE`|Whether declared queues should be durable|No|`true`|
|`OFTL_RABITMQ_PREFETCH_COUNT`|Consumer prefetch count / QoS setting|No|`1`|
|`OFTL_RABITMQ_AUTOACK`|Whether consumed messages are automatically acknowledged|No|`true`|
|`OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE`|Domestic payment request queue consumed by `paytrace-payment-processor`|No|`CSV.PAYMENTS.DOMESTIC.REQ`|
|`OFTL_RABITMQ_CROSS_BORDER_REQUEST_QUEUE`|Cross-border payment request queue consumed by `paytrace-payment-processor`|No|`CSV.PAYMENTS.CROSS_BORDER.REQ`|
|`OFTL_RABITMQ_EXCHANGE_DURABLE`|Whether declared exchanges should be durable|No|`true`|
|`OFTL_RABITMQ_EXCHANGE_TYPE`|Exchange type used for publishing|No|`direct`|
|`OFTL_RABITMQ_MESSAGE_PERSISTENT`|Whether published messages should be persistent|No|`true`|
|`OFTL_RABITMQ_PUBLISH_MANDATORY`|Whether publishing should use the AMQP mandatory flag|No|`false`|
|`OFTL_RABITMQ_REQUEST_QUEUE`|Target request queue for CSV payment messages|No|`ISO.PAYMENTS.CSV.REQ`|
|`OFTL_RABITMQ_PUBEVENT_EXCHANGE`|Topic exchange used by file ingest for EV001/EV002|No|`paytrace.events`|
|`OFTL_RABITMQ_PUBEVENT_EV001`|Routing key for file-loaded events|No|`files.csv.loaded`|
|`OFTL_RABITMQ_PUBEVENT_EV002`|Routing key for source-row failure events|No|`files.csv.row.failed`|
|`OFTL_RABITMQ_PUBEVENT_EV003`|Routing key for payment-row processed events|No|`payment.row.processed`|
|`OFTL_RABITMQ_SAGA_EXCHANGE`|Topic exchange used by orchestrator and EV003 publisher|No|`paytrace.events`|
|`OFTL_RABITMQ_SAGA_REQUEST_QUEUE`|Queue bound by the orchestrator to business event topics|No|`OFTL.SAGA.REQ`|
|`OFTL_RABITMQ_SAGA_SUSCRIBED_TO`|Routing keys subscribed by orchestrator; JSON array or comma-separated list|No|`files.csv.loaded,files.csv.row.failed,payment.row.processed`|

Notes:

- `paytrace-payment-processor` currently uses the `OFTL_RABITMQ_*` variables
  listed above for consumer connectivity.
- The current processor code expects the RabbitMQ scope to be spelled
  `RABITMQ`, not `RABBITMQ`.
- The current processor code also expects
  `OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE` with the existing `DOEMSTIC`
  spelling.
- `paytrace-payment-processor` consumes from domestic and cross-border queues
  and uses `OFTL_RABITMQ_CONN_RETRYCOUNT` to decide when to exit after repeated
  connection failures.
- `paytrace-file-ingest-csv` publishes EV001 and EV002 through
  `OFTL_RABITMQ_PUBEVENT_EXCHANGE`.
- `paytrace-payment-processor` publishes EV003 through
  `OFTL_RABITMQ_SAGA_EXCHANGE`.
- `paytrace-orchestrator` binds `OFTL_RABITMQ_SAGA_REQUEST_QUEUE` to
  `OFTL_RABITMQ_SAGA_EXCHANGE` using `OFTL_RABITMQ_SAGA_SUSCRIBED_TO`.
- Exchange-related settings and `OFTL_RABITMQ_REQUEST_QUEUE` are generic
  RabbitMQ variables that may apply to other services, but they are not
  currently read by `paytrace-payment-processor`.

---

## 4. Common Environment Variables

|Variable|Description|Required|Example|
|---|---|---|---|
|`OFTL_LOG_LEVEL`|Application logging level|Yes|`INFO`, `DEBUG`, `ERROR`|
|`OFTL_SERVICE_NAME`|Logical service name|No|`paytrace-sca-service`|
|`OFTL_LOG_FORMAT`|Log format|No|Default: `[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s`|

---

## 5. Service Component Specific Environment Variables

### 5.1 CSV File Watcher Variables (paytrace-file-ingest-csv)

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_FWCSV_ROOTDIR`|Root directory containing `inbox`, `processing`, `archive`, and `error` folders|No|`./fwcsv`|
|`OFTL_FWCSV_SCAN_INTERVAL_SECONDS`|Polling interval for periodic filesystem scans|No|`10`|
|`OFTL_FWCSV_STABILITY_WINDOW_SECONDS`|Time a file must remain unchanged before claiming|No|`5`|
|`OFTL_FWCSV_STABILITY_PROBE_SECONDS`|Probe interval while checking whether a file is stable|No|`1`|
|`OFTL_FWCSV_CLAIM_RETRY_SECONDS`|Delay between claim attempts for candidate files|No|`2`|
|`OFTL_FWCSV_CLAIM_MAX_WAIT_SECONDS`|Maximum wait time before abandoning a claim attempt|No|`60`|
|`OFTL_FWCSV_WORKER_COUNT`|Number of concurrent file-processing workers|No|`2`|
|`OFTL_FWCSV_QUEUE_MAXSIZE`|Maximum in-memory queue size for discovered files|No|`1000`|
|`OFTL_FWCSV_CHECKPOINT_EVERY_ROWS`|Checkpoint frequency while processing CSV rows|No|`1000`|
|`OFTL_FWCSV_FILE_ENCODING`|Character encoding used when reading CSV files|No|`utf-8`|

### 5.2 Payment Processor Variables (paytrace-payment-processor)

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_HTTPURL_ISO20022ADAP`|Base URL for ISO 2022 adapter service|No|`http://localhost:8082/adapter/iso20022/v1`|
|`OFTL_HTTPURL_ISO20022TIMEOUT`|HTTP timeout in seconds for ISO 20022 adapter calls|No|`5`|

### 5.3 Orchestrator Variables (paytrace-orchestrator)

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_FWCSV_RESPONSE_DIR`|Directory where completed response CSV files are written|No|`fwcsv/response`|
|`OFTL_ORCHESTRATOR_COMPLETION_WAIT_SECONDS`|Maximum wait while checking whether a file has reached terminal row status|No|`5`|
|`OFTL_ORCHESTRATOR_COMPLETION_POLL_SECONDS`|Polling interval during file completion checks|No|`0.5`|
|`OFTL_RABITMQ_SAGA_EXCHANGE`|RabbitMQ topic exchange for PayTrace business events|No|`paytrace.events`|
|`OFTL_RABITMQ_SAGA_REQUEST_QUEUE`|Orchestrator queue bound to subscribed business event routing keys|No|`OFTL.SAGA.REQ`|
|`OFTL_RABITMQ_SAGA_SUSCRIBED_TO`|Routing keys to bind; accepts JSON arrays or comma-separated values|No|`["files.csv.loaded","files.csv.row.failed","payment.row.processed"]`|

### 5.4 E2E Test Variables (paytrace-e2e-tests)

|Variable|Description|Required|Default / Example|
|---|---|---|---|
|`OFTL_E2E_FWCSV_ROOTDIR`|Shared CSV workspace root used by e2e tests|No|`../fwcsv`|
|`OFTL_E2E_POLL_INTERVAL_SECONDS`|Polling interval while waiting for pipeline outcomes|No|`1`|
|`OFTL_E2E_PROCESSING_TIMEOUT_SECONDS`|Maximum wait for end-to-end processing completion|No|`180`|

### 5.5 HTTP Variables (paytrace-payment-processor)

These variables define default outbound HTTP header values used when the payment/v1
processor invokes downstream services. Sensitive credentials must use the
`_SECRET` suffix.

|Variable|Maps To Header|Description|Required|Default / Example|
|---|---|---|---|---|
|`OFTL_HTTP_AUTHORIZATION_SECRET`|`Authorization`|Bearer token or secret reference used for downstream authorization headers|No|`Bearer 123123123`|
|`OFTL_HTTP_X_TRANSACTION_ID`|`x-transaction-id`|Transaction identifier propagated to downstream services for business traceability|No|`123123123`|
|`OFTL_HTTP_X_CORRELATION_ID`|`x-correlation-id`|Correlation identifier used for cross-service tracing|No|`123123`|
|`OFTL_HTTP_IDEMPOTENCY_KEY`|`idempotency-key`|Idempotency key sent with outbound requests to prevent duplicate processing|No|`123123`|
|`OFTL_HTTP_ACCEPT_LANGUAGE`|`Accept-Language`|Preferred language for downstream response localization|No|`en-US`|
|`OFTL_HTTP_CONTENT_TYPE`|`Content-Type`|Payload media type sent to downstream services|No|`application/xml`|

Notes:

- Use these variables as defaults only when the header values are not generated
  dynamically per request.
- `OFTL_HTTP_AUTHORIZATION_SECRET` should be sourced from a local `.env` file
  or managed secret store and must never be committed with real credentials.

## 6. Example Full `.env` Template

```bash
OFTL_SCA_CONTEXT_ROOT="/adapter/iso20022"
OFTL_SCA_VERSION="1"
OFTL_SCA_HOST="0.0.0.0"
OFTL_SCA_PORT="8081"
OFTL_SCA_SERVER_TIMEOUT="30"

OFTL_LOG_LEVEL="INFO"
OFTL_LOG_FORMAT="[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s"

OFTL_POSTGRESDB_USERNAME="admin"
OFTL_POSTGRESDB_PASSWORD="[CHANGE ME]"
OFTL_POSTGRESDB_HOST="localhost"
OFTL_POSTGRESDB_PORT="5432"
OFTL_POSTGRESDB_NAME="paytrace"
OFTL_HTTP_AUTHORIZATION_SECRET="Bearer 123123123"
OFTL_HTTP_X_TRANSACTION_ID="123123123"
OFTL_HTTP_X_CORRELATION_ID="123123"
OFTL_HTTP_IDEMPOTENCY_KEY="123123"
OFTL_HTTP_ACCEPT_LANGUAGE="en-US"
OFTL_HTTP_CONTENT_TYPE="application/xml"
```

<!-- markdownlint-enable MD013 -->
