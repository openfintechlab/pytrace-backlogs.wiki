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
Environment variables are grouped into two main categories:
1. Common Variables
2. Service-Specific Variables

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


