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

```mermaid
flowchart LR

%% =========================
%% External Actors / Systems
%% =========================
client[Corporate Client / Ops User]
fs[(Bank File System\nInput/Output Folders)]

%% =========================
%% PayTrace Boundary
%% =========================
subgraph paytrace[PayTrace Platform]
  ingest[paytrace-file-ingest
  File Watcher / Ingestion Service]
  orch[paytrace-orchestrator
  Saga Coordinator]
  proc[paytrace-payment-processor
  Within-bank Transfer Processor]
  track[paytrace-tracker
  Status & Audit API]
  writer[paytrace-response-writer
  Response File Generator]

  mq[(RabbitMQ)]
  db[(PostgreSQL)]
end

%% =========================
%% File-driven flow
%% =========================
fs -->|Drop CSV Payment File| ingest
ingest -->|Archive input file| fs

%% =========================
%% Messaging / Saga flow
%% =========================
ingest -->|Publish Transaction Events| mq
mq -->|Consume Events| orch
orch -->|Publish Processing Commands| mq
mq -->|Consume Commands| proc
proc -->|Publish Processing Results| mq
mq -->|Consume Final Results| writer

%% =========================
%% Persistence
%% =========================
orch -->|Persist Saga State| db
proc -->|Persist Transaction Records| db
track -->|Read/Write Status & Audit| db

%% =========================
%% Response + Tracking
%% =========================
writer -->|Write Response File| fs
client -->|Query Status / Audit| track
```

## List of Containers


Container ID | Container Name | Type | Core Responsibility | Key Functionalities | Persistence | Messaging Role
-- | -- | -- | -- | -- | -- | --
PAYTRC-CORE-001 | paytrace-file-ingest | Application Container | File intake and structural validation | • Watches mounted input folder• Detects CSV payment files• Validates file structure & schema• Splits file into transaction-level messages• Publishes transaction events to RabbitMQ• Archives input file with timestamp | No (stateless) | Publisher (Transaction Events)
PAYTRC-CORE-002 | paytrace-orchestrator | Application Container | Saga coordination & workflow control | • Consumes transaction events• Initiates and manages Saga lifecycle• Publishes processing commands• Tracks workflow state transitions• Supports compensating actions (future-ready) | Yes (Saga State) | Consumer + Publisher
PAYTRC-CORE-003 | paytrace-payment-processor | Application Container | Business validation and within-bank execution | • Consumes processing commands• Validates business rules• Executes debit/credit logic (within-bank)• Publishes processing result events | Yes (Transaction Records) | Consumer + Publisher
PAYTRC-CORE-004 | paytrace-tracker | Application Container (REST API) | Status tracking and audit exposure | • Exposes REST API for transaction status• Provides audit trail access• Reads transaction lifecycle state• Supports operational queries | Yes (Read/Write Status & Audit Logs) | Primarily DB-driven (Event subscription optional future enhancement)
PAYTRC-CORE-005 | paytrace-response-writer | Application Container | Response file generation | • Consumes final transaction results• Aggregates file-level outcomes• Generates response CSV file• Writes output file to response directory | No (stateless; event-driven) | Consumer
PAYTRC-EVENTHUB-006 | RabbitMQ | Infrastructure Container | Asynchronous messaging backbone | • Queues transaction events• Routes Saga commands• Enables loose coupling• Ensures delivery guarantees | No | Central Message Broker
PAYTRC-DB-007 | PostgreSQL | Infrastructure Container | System of record | • Stores Saga state• Stores transaction records• Stores audit logs• Supports status queries | Yes | Not Applicable


