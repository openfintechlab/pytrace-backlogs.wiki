# Environment Variables Documentation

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

<div style="background-color:#f5f5f5; padding:15px; border-radius:8px;">


<!--StartFragment--><html><head></head><body>
Regex Part | Meaning
-- | --
^ | Start of string
OFTL_ | Mandatory prefix for OpenFintechLab variables
[A-Z0-9]+ | Service or domain identifier (uppercase, no spaces)
_ | Separator
[A-Z0-9_]+ | Configuration key (uppercase, may include underscores)
(?:_SECRET)? | Optional _SECRET suffix for sensitive values
$ | End of string

</body></html><!--EndFragment-->

</div>

### 2.2 Naming Structure
```
OFTL_<SCOPE>_<CONFIG_KEY>[_SECRET]

```

Components:
- OFTL → OpenFintechLab global prefix
- SCOPE → Either COMMON or specific service name
- CONFIG_KEY → Functional configuration identifier
- _SECRET → Optional suffix for sensitive values

### 2.3 Valid Examples
```
OFTL_COMMON_LOG_LEVEL
OFTL_COMMON_ENVIRONMENT
OFTL_SCA_DATABASE_URL
OFTL_SCA_DATABASE_PASSWORD_SECRET
OFTL_GATEWAY_JWT_PRIVATE_KEY_SECRET
OFTL_RABBITMQ_HOST

```
### 2.4 Invalid Examples
```
oftl_common_log_level          # lowercase not allowed
OFTL-DB-URL                    # hyphen not allowed
OPENFINTECH_DB_URL             # incorrect prefix
OFTL_COMMON_SECRET_KEY         # should end with _SECRET

```
---
## 3. Environment Variables Classification

Environment variables are grouped into common variables and service-specific
variables. For the `paytrace-file-ingest-csv` project, the service-specific
variables fall into four functional groups:

1. Logging and shared runtime variables
2. Service metadata variables
3. PostgreSQL connection variables
4. CSV file watcher variables
5. RabbitMQ integration variables

### 3.1 Logging And Shared Runtime Variables

| Variable | Description | Required | Default / Example |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_LOG_LEVEL` | Application logging level | No | `INFO` |
| `OFTL_LOG_FORMAT` | Log message format string | No | `[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s` |

### 3.2 Service Metadata Variables

| Variable | Description | Required | Default / Example |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_SCA_CONTEXT_ROOT` | Service context root used by SCA-aligned deployments | No | `/sca` |
| `OFTL_SCA_VERSION` | Service/application version identifier | No | `1` |
| `OFTL_SCA_HOST` | Host binding for the service runtime | No | `0.0.0.0` |
| `OFTL_SCA_PORT` | Port binding for the service runtime | No | `8081` |

### 3.3 PostgreSQL Connection Variables

| Variable | Description | Required | Default / Example |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_POSTGRESDB_USERNAME` | PostgreSQL username | Yes | `admin` |
| `OFTL_POSTGRESDB_PASSWORD` | PostgreSQL password | Yes | `[CHANGE ME]` |
| `OFTL_POSTGRESDB_HOST` | PostgreSQL host name or IP address | Yes | `localhost` |
| `OFTL_POSTGRESDB_PORT` | PostgreSQL port | Yes | `5432` |
| `OFTL_POSTGRESDB_NAME` | Database name | No | `public` |
| `OFTL_POSTGRESDB_SCHEMA` | Schema/search path used by the worker | No | `public` |
| `OFTL_POSTGRESDB_POOLSIZE` | Connection pool size | No | `10` |

### 3.4 CSV File Watcher Variables

| Variable | Description | Required | Default / Example |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_FWCSV_ROOTDIR` | Root directory containing `inbox`, `processing`, `archive`, and `error` folders | No | `./fwcsv` |
| `OFTL_FWCSV_SCAN_INTERVAL_SECONDS` | Polling interval for periodic filesystem scans | No | `10` |
| `OFTL_FWCSV_STABILITY_WINDOW_SECONDS` | Time a file must remain unchanged before claiming | No | `5` |
| `OFTL_FWCSV_STABILITY_PROBE_SECONDS` | Probe interval while checking whether a file is stable | No | `1` |
| `OFTL_FWCSV_CLAIM_RETRY_SECONDS` | Delay between claim attempts for candidate files | No | `2` |
| `OFTL_FWCSV_CLAIM_MAX_WAIT_SECONDS` | Maximum wait time before abandoning a claim attempt | No | `60` |
| `OFTL_FWCSV_WORKER_COUNT` | Number of concurrent file-processing workers | No | `2` |
| `OFTL_FWCSV_QUEUE_MAXSIZE` | Maximum in-memory queue size for discovered files | No | `1000` |
| `OFTL_FWCSV_CHECKPOINT_EVERY_ROWS` | Checkpoint frequency while processing CSV rows | No | `1000` |
| `OFTL_FWCSV_FILE_ENCODING` | Character encoding used when reading CSV files | No | `utf-8` |

### 3.5 RabbitMQ Integration Variables

| Variable | Description | Required | Default / Example |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_RABITMQ_HOST` | RabbitMQ host name or IP address | No | `localhost` |
| `OFTL_RABITMQ_PORT` | RabbitMQ port | No | `5672` |
| `OFTL_RABITMQ_USERNAME` | RabbitMQ username | No | `guest` |
| `OFTL_RABITMQ_PASSWORD_SECRET` | RabbitMQ password or secret reference | No | `[CHANGE ME]` |
| `OFTL_RABITMQ_VHOST` | RabbitMQ virtual host | No | `/` |
| `OFTL_RABITMQ_HEARTBEAT` | AMQP heartbeat interval in seconds | No | `60` |
| `OFTL_RABITMQ_BLOCKED_CONNECTION_TIMEOUT` | Timeout for blocked connections | No | `30` |
| `OFTL_RABITMQ_CONNECTION_ATTEMPTS` | Number of connection retry attempts | No | `3` |
| `OFTL_RABITMQ_RETRY_DELAY` | Delay between reconnection attempts in seconds | No | `2` |
| `OFTL_RABITMQ_SOCKET_TIMEOUT` | Socket timeout in seconds | No | `5` |
| `OFTL_RABITMQ_QUEUE_DURABLE` | Whether declared queues should be durable | No | `true` |
| `OFTL_RABITMQ_EXCHANGE_DURABLE` | Whether declared exchanges should be durable | No | `true` |
| `OFTL_RABITMQ_EXCHANGE_TYPE` | Exchange type used for publishing | No | `direct` |
| `OFTL_RABITMQ_MESSAGE_PERSISTENT` | Whether published messages should be persistent | No | `true` |
| `OFTL_RABITMQ_PUBLISH_MANDATORY` | Whether publishing should use the AMQP mandatory flag | No | `false` |
| `OFTL_RABITMQ_REQUEST_QUEUE` | Target request queue for CSV payment messages | No | `ISO.PAYMENTS.CSV.REQ` |


---
## 4. Commmon Environment Variables

| Variable                     | Description                    | Required | Example                  |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_LOG_LEVEL`      | Application logging level      | Yes      | `INFO`, `DEBUG`, `ERROR` |
| `OFTL_SERVICE_NAME`   | Logical service name           | No      | `paytrace-sca-service`   |
| `OFTL_LOG_FORMAT`     | Log format                     | No       | defaults to `[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s` |

---
## 5. Service Component Specific Environment Variable

### CSV File Watcher Specific Environment variables

| Variable                     | Description                    | Required | Example                  |
| ---------------------------- | ------------------------------ | -------- | ------------------------ |
| `OFTL_FWCSV_ROOTDIR`      | CSV File watcher root folder      | Yes      | \paytrace |

---

# 6. Example Full `.env` Template
```bash
OFTL_SCA_CONTEXT_ROOT="/sca"
OFTL_SCA_VERSION="1"
OFTL_SCA_HOST="0.0.0.0"
OFTL_SCA_PORT="8081"

OFTL_LOG_LEVEL="INFO"
OFTL_LOG_FORMAT="[%(asctime)s] %(levelname)s [%(name)s.%(funcName)s:%(lineno)d] %(message)s"

OFTL_POSTGRESDB_USERNAME= "admin"
OFTL_POSTGRESDB_PASSWORD = "[CHANGE ME]"
OFTL_POSTGRESDB_HOST    = "localhost"
OFTL_POSTGRESDB_PORT    = 5432
OFTL_POSTGRESDB_NAME    = "paytrace"

```

