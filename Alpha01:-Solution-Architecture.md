# PayTrace – C4 Context Diagram (Level 1)

```mermaid
flowchart LR
    %% People
    corpClient["Corporate Client
    (Initiates H2H Payments)"]

    %% External Systems
    bankH2H["External Bank System
    (Host-to-Host)"]

    keycloak["Keycloak
    (OAuth2 / OIDC AuthN)"]

    postgres["PostgreSQL
    (Primary Datastore)"]

    rabbitmq["RabbitMQ
    (Event Broker - AMQP)"]

    github["GitHub
    (Source Control + CI)"]

    docker["Docker
    (Container Runtime)"]

    %% PayTrace System Boundary
    subgraph PayTrace["PayTrace System"]
        paytrace["PayTrace
        Open-source Host-to-Host
        Payment Processing Platform"]
    end

    %% Relationships
    corpClient -->|HTTPS / File Upload| paytrace
    paytrace -->|H2H File Exchange| bankH2H

    paytrace -->|OAuth2 / JWT Validation| keycloak
    paytrace -->|SQL Read/Write| postgres
    paytrace -->|Publish/Consume Events| rabbitmq

    github -->|CI Pipeline Builds| docker
    docker -->|Runs Containers| paytrace
```

---

# PayTrace – C4 Container Diagram (Level 2) – alpha-0.1 

> Purpose: Show the **minimum viable runtime containers** for PayTrace alpha-0.1 and how they interact.
> This diagram is GitHub-renderable Mermaid.

```mermaid
flowchart LR
  %% =========================
  %% People / External Systems
  %% =========================
  corpClient["Corporate Client\n(Ops User / Client System)"]
  bankCBS["Core Banking API\n(Simulator in alpha)"]
  rabbitmq["RabbitMQ\n(AMQP Broker)"]
  keycloak["Keycloak\n(OAuth2/OIDC)"]
  postgres["PostgreSQL\n(Tracker DB)"]
  inFolder["Input Folder\n(Mounted Volume)"]
  archiveFolder["Archive Folder\n(Mounted Volume)"]
  outFolder["Output Folder\n(Mounted Volume)"]

  %% =========================
  %% PayTrace System Boundary
  %% =========================
  subgraph PayTrace["PayTrace (C4 - Level 2 Containers)"]
    ingest["paytrace-file-ingest\nFile Watcher / Ingestion Service\n- Watches input folder\n- Detects CSV payment file\n- Splits into txn messages\n- Publishes to RabbitMQ\n- Archives input file\n- Emits file received/parsed events"]

    orchestrator["paytrace-orchestrator\nSaga Coordinator\n- Coordinates per file/txn\n- Tracks pending/processed/failed\n- Emits file completed event\n- Triggers response generation"]

    processor["paytrace-payment-processor\nWithin-bank Transfer Processor\n- Consumes payments.within_bank\n- De-dup checks (txnId + rules)\n- Calls Core Banking API\n- Publishes result + status updates"]

    tracker["paytrace-tracker\nStatus & Audit API\n- REST status (file + txn)\n- Persists status timeline\n- Stores correlation/file/txn IDs\n- End-to-end visibility backbone"]

    responseWriter["paytrace-response-writer\nResponse File Generator\n- Waits for file completed\n- Pulls final status from DB\n- Writes response CSV to output\n- Optionally archives responses"]
  end

  %% =========================
  %% External interactions
  %% =========================

  %% Client -> Tracker (query status)
  corpClient -->|"Query status\n(REST/HTTPS)"| tracker

  %% Auth (optional depiction)
  corpClient -->|"Authenticate / get token\n(OIDC)"| keycloak
  tracker -->|"Validate JWT\n(OIDC/JWKS)"| keycloak

  %% Ingestion: folder -> ingest -> queue
  inFolder -->|"Detect new CSV\n(read file)"| ingest
  ingest -->|"Archive input file\n(with timestamp)"| archiveFolder
  ingest -->|"Publish txn messages\n(route by type)"| rabbitmq
  ingest -->|"Publish file events\nfile.received / file.parsed"| rabbitmq

  %% Orchestration: consumes events and coordinates
  rabbitmq -->|"Consume file/txn events"| orchestrator
  orchestrator -->|"Publish coordination events\n(txn.start / file.completed)"| rabbitmq

  %% Processing: consume payment queue, call CBS, publish results
  rabbitmq -->|"Consume payments.within_bank"| processor
  processor -->|"Sync call"| bankCBS
  processor -->|"Publish processing results\n(txn.succeeded/failed + details)"| rabbitmq

  %% Tracker: consume status events and persist timeline
  rabbitmq -->|"Consume status events\n(file/txn state updates)"| tracker
  tracker -->|"Persist status/audit timeline"| postgres

  %% Response Writer: generate output files
  rabbitmq -->|"Consume file.completed"| responseWriter
  responseWriter -->|"Read final status\n(by fileId)"| postgres
  responseWriter -->|"Write response CSV"| outFolder
  responseWriter -->|"Optionally archive response"| archiveFolder