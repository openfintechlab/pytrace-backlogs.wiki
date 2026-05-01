# Event Records

|Event Code|Type  | Source | Topic Address
|--|--|--|--|
|EV001  |files.csv.loaded  |paytrace-file-ingest-csv |`files.csv.loaded`
|EV002  |files.csv.error  |paytrace-file-ingest-csv |`files.csv.error`
|EV003  |payment.row.processed  |paytrace-payment-processor |`payment.row.processed`

# Event Format
```json
event = {
    # --- Envelope (infrastructure metadata) ---
    "event_id":      str(uuid.uuid4()),           # Unique event ID for deduplication
    "event_code": "EV001",
    "event_type":    "orders.order.created",       # Mirrors the routing key
    "event_version": "1.0",                        # Schema version of the payload
    "timestamp":     datetime.now(timezone.utc).isoformat(),
    "source":        "order-service",              # Publishing component name
    "correlation_id": str(uuid.uuid4()),           # Trace ID across services
    "causation_id":  "req-abc-123",               # ID of the event/request that caused this

    # --- Domain Payload ---
    "payload": {
     
    }
}
```