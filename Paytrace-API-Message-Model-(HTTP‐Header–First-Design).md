# Introduction

This document defines the **PayTrace API message model** using an **HTTP-header–first approach**.

All fields that are transport-related (traceability, correlation, localization, idempotency, session, authentication) are implemented **only in HTTP headers**.

The JSON body is reserved strictly for:
- Business payload
- Business result
- Business error information

This design ensures:
- Clean separation of transport vs business data
- Gateway / APM compatibility
- Reduced payload duplication
- Cleaner canonical audit records

---

# 1. Design Principles

## Transport-Level (HTTP Headers Only)

The following fields MUST exist only in HTTP headers:

- Correlation ID
- Request ID
- Transaction ID
- Session ID
- Idempotency Key
- Language
- Authentication
- Trace context
- Client / channel identification

These are not duplicated inside the JSON body.

---

## Application-Level (JSON Body Only)

The JSON body contains only:

- `payload`
- `result`
- `errors`

No transport metadata is embedded in the JSON.

---

# 2. Standard HTTP Header Set (PayTrace)

## Required Headers

| Header | Purpose |
|---------|----------|
| `Authorization` | OAuth2 Bearer token |
| `X-Transaction-Id` | Stable business transaction ID (UUID/ULID) |
| `X-Correlation-Id` | End-to-end flow correlation ID |
| `X-Request-Id` | Unique per HTTP request attempt |
| `Idempotency-Key` | Required for POST/PUT/PATCH state-changing operations |
| `Accept-Language` | Localization (e.g., en-US, ar-AE) |
| `Content-Type` | application/json |
| `Accept` | application/json |

---

## Optional Headers

| Header | Purpose |
|---------|----------|
| `X-Session-Id` | Server-side session identifier (if applicable) |
| `X-Client-Id` | Calling system identifier |
| `X-Channel` | H2H / WEB / MOBILE / BATCH |
| `traceparent` | W3C distributed tracing |

---

# 3. Request Message Model (JSON Body)

### Request Body Structure

```json
{
  "payload": {
    "...": "Business-specific data only"
  }
}
```
---
# 4. Response Message Model (JSON Body)
## Success Message
```json
{
  "result": {
    "code": "PT-0000",
    "description": "Validation successful"
  },
  "payload": {
    "...": "Business response data"
  }
}
```
## Error Message
```json
{
  "result": {
    "code": "PT-1402",
    "description": "Validation failed"
  },
  "errors": [
    {
      "code": "PT-VAL-0007",
      "description": "Invalid message structure: missing required element 'PmtInf'",
      "field": "payload.document.PmtInf",
      "severity": "ERROR"
    }
  ]
}
```

> `result.code` is a PayTrace business code (`PT-XXXX`) and does not replace HTTP status.

# 5. HTTP Status Code
| HTTP | Meaning               |
|------|-----------------------|
| 200  | Successful            |
| 201  | Created               |
| 202  | Accepted (async)      |
| 400  | Validation error      |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 409  | Idempotency conflict  |
| 500  | Internal error        |

--
# cURL Examples
## Example 1 - Validation request
```bash
curl -X POST "https://api.paytrace.example.com/sca/v1/validate" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "X-Transaction-Id: a2f0f2b7-4a5b-4c3b-bc16-2f9e1ab5c9a1" \
  -H "X-Correlation-Id: 7c2d5b1e-3b2a-4c1b-8c34-6f1a8b2d9e10" \
  -H "X-Request-Id: b6d02b87-48f8-4b2e-90b5-4bdf3d83be9f" \
  -H "Idempotency-Key: idem-20260222-000001" \
  -H "Accept-Language: en-US" \
  -H "X-Client-Id: SIB-DWH" \
  -H "X-Channel: H2H" \
  --data '{
    "payload": {
      "fileName": "PAYMENTS_20260221.xml",
      "format": "ISO20022_PAIN.001",
      "checksum": "SHA256:9c2e...b71f",
      "recordsCount": 1250
    }
  }'
```
## Example 2 - Payment Initiation
```bash
curl -X POST "https://api.paytrace.example.com/sca/v1/validate" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "X-Transaction-Id: a2f0f2b7-4a5b-4c3b-bc16-2f9e1ab5c9a1" \
  -H "X-Correlation-Id: 7c2d5b1e-3b2a-4c1b-8c34-6f1a8b2d9e10" \
  -H "X-Request-Id: b6d02b87-48f8-4b2e-90b5-4bdf3d83be9f" \
  -H "Idempotency-Key: idem-20260222-000001" \
  -H "Accept-Language: en-US" \
  -H "X-Client-Id: SIB-DWH" \
  -H "X-Channel: H2H" \
  --data '{
    "payload": {
      "fileName": "PAYMENTS_20260221.xml",
      "format": "ISO20022_PAIN.001",
      "checksum": "SHA256:9c2e...b71f",
      "recordsCount": 1250
    }
  }'
```

# APPENDIX
## Governance Rules for PayTrace
1. Gateway must auto-generate:
- X-Correlation-Id if missing
- X-Request-Id if missing
2. All downstream services must propagate:
- X-Transaction-Id
- X-Correlation-Id
- X-Request-Id
3. Idempotency-Key must be persisted with:
- Request hash
- Transaction ID
- Expiry timestamp
4. No business logic should depend on JSON meta fields — all control must come from headers.