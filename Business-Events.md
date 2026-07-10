# Business Events

PayTrace business events are published to a RabbitMQ topic exchange. The shared
default exchange is:

```text
paytrace.events
```

## Event Catalog

|Event Code|Routing Key / Event Type|Producer|Primary Consumer|Purpose|
|---|---|---|---|---|
|`EV001`|`files.csv.loaded`|`paytrace-file-ingest-csv`|`paytrace-orchestrator`|A CSV file finished ingest processing and was archived.|
|`EV002`|`files.csv.row.failed`|`paytrace-file-ingest-csv`|`paytrace-orchestrator`|A source CSV row failed validation or source-row processing before downstream payment processing.|
|`EV003`|`payment.row.processed`|`paytrace-payment-processor`|`paytrace-orchestrator`|A payment row reached a downstream processing outcome after ISO 20022 adapter processing. Published for both success and failure outcomes.|

## Routing Configuration

|Component|Variable|Default|
|---|---|---|
|`paytrace-file-ingest-csv`|`OFTL_RABITMQ_PUBEVENT_EXCHANGE`|`paytrace.events`|
|`paytrace-file-ingest-csv`|`OFTL_RABITMQ_PUBEVENT_EV001`|`files.csv.loaded`|
|`paytrace-file-ingest-csv`|`OFTL_RABITMQ_PUBEVENT_EV002`|`files.csv.row.failed`|
|`paytrace-payment-processor`|`OFTL_RABITMQ_SAGA_EXCHANGE`|`paytrace.events`|
|`paytrace-payment-processor`|`OFTL_RABITMQ_PUBEVENT_EV003`|`payment.row.processed`|
|`paytrace-orchestrator`|`OFTL_RABITMQ_SAGA_EXCHANGE`|`paytrace.events`|
|`paytrace-orchestrator`|`OFTL_RABITMQ_SAGA_REQUEST_QUEUE`|`OFTL.SAGA.REQ`|
|`paytrace-orchestrator`|`OFTL_RABITMQ_SAGA_SUSCRIBED_TO`|`files.csv.loaded,files.csv.row.failed,payment.row.processed` in Compose; JSON arrays are also supported by code.|

Keep producer exchange settings aligned with orchestrator exchange settings. For
file ingest, `OFTL_RABITMQ_PUBEVENT_EXCHANGE` should match orchestrator
`OFTL_RABITMQ_SAGA_EXCHANGE`.

## Event Envelope

All PayTrace business events should use this envelope shape:

```json
{
  "event_id": "uuid-or-source-event-id",
  "event_code": "EV001",
  "event_type": "files.csv.loaded",
  "event_version": "1.0",
  "timestamp": "2026-07-10T00:00:00+00:00",
  "source": "paytrace-file-ingest-csv",
  "correlation_id": "workflow-correlation-id",
  "causation_id": "source-message-or-transfer-id",
  "payload": {}
}
```

Envelope rules:

- `event_type` mirrors the RabbitMQ routing key.
- `timestamp` is UTC ISO-8601.
- `correlation_id` carries workflow traceability across queues and events.
- `causation_id` identifies the source request, event, file, row, or transfer
  that caused the event when known.
- Payload fields should be additive and backward compatible where possible.
- Do not place secrets, authorization headers, raw payment XML, raw CSV rows, or
  personal/banking identifiers in event payloads or logs.

## Event Semantics

### EV001 `files.csv.loaded`

Published by `paytrace-file-ingest-csv` after a CSV file has been processed and
archived.

Expected use:

- Notify the orchestrator that all source rows for the file have been visited.
- Trigger completion checks against `oftl_fwcsv_row_dispatch`.
- Allow response generation when all rows for the file are terminal.

### EV002 `files.csv.row.failed`

Published by `paytrace-file-ingest-csv` when a source CSV row fails before it can
be dispatched for downstream payment processing.

Expected use:

- Preserve file-level completion semantics when one or more source rows fail.
- Allow response generation to include source-row failures.

Important: file ingest does not publish per-row success events. Valid rows are
sent as payment request messages to the domestic or cross-border request queues.

### EV003 `payment.row.processed`

Published by `paytrace-payment-processor` after downstream ISO 20022 adapter
processing succeeds or fails.

Expected use:

- Tell the orchestrator that a row has reached terminal downstream processing
  state.
- Support response file generation once all rows for a file are terminal.

Accepted downstream statuses currently treated as accepted by the payment
processor are:

```text
ACTC, ACCP, ACFC, ACSP, ACSC, ACWC, RCVD
```

## Related Request Queues

Payment request messages are not business events; they are point-to-point work
messages consumed by `paytrace-payment-processor`.

|Queue|Default|Producer|Consumer|
|---|---|---|---|
|Domestic payment request|`CSV.PAYMENTS.DOMESTIC.REQ`|`paytrace-file-ingest-csv`|`paytrace-payment-processor`|
|Cross-border payment request|`CSV.PAYMENTS.CROSS_BORDER.REQ`|`paytrace-file-ingest-csv`|`paytrace-payment-processor`|

The domestic queue variable intentionally uses the current project spelling:

```text
OFTL_RABITMQ_DOEMSTIC_REQUEST_QUEUE
```

Do not silently rename this variable without a migration across producer,
consumer, README examples, `.env.example`, Compose configuration, and tests.
