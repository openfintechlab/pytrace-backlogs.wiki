# PayTrace – C4 Context Diagram (Level 1)

> Current implementation note: this page includes the broader target container
> model. The local workspace reviewed on 2026-07-10 currently has runnable
> projects for CSV ingest, payment processing, orchestration, ISO 20022 adapter,
> SCA service template, e2e tests, deployment, and infrastructure snippets.
> `paytrace-tracker` is still represented as a target architecture component,
> and completed response CSV generation currently lives in
> `paytrace-orchestrator`; `paytrace-response-writer` is a worker scaffold with a
> minimal RabbitMQ handler.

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
core[Core Banking System]

%% =========================
%% PayTrace Boundary
%% =========================
subgraph paytrace[PayTrace Platform]

  ingest[PAYTRC-CORE-001
  paytrace-file-ingest
  File Watcher / Ingestion Service]

  orch[PAYTRC-CORE-002
  paytrace-orchestrator
  Saga Coordinator]

  proc[PAYTRC-CORE-003
  paytrace-payment-processor
  Payment Processor]

  iso[PAYTRC-CORE-006
  paytrace-adapter-iso20022
  ISO 20022 XML Adapter]

  track[PAYTRC-CORE-004
  paytrace-tracker
  Status & Audit API]

  writer[PAYTRC-CORE-005
  paytrace-response-writer
  Response File Generator]

  mq[(PAYTRC-EVENTHUB-001
  RabbitMQ)]

  db[(PAYTRC-DB-001
  PostgreSQL)]

end

%% =========================
%% CSV ingestion flow
%% =========================
fs -->|Drop CSV Payment File| ingest
ingest -->|Archive input file| fs
ingest -->|Publish transaction events| mq

%% =========================
%% ISO20022 ingestion (optional)
%% =========================
client -->|Submit pain.001 XML| iso
iso -->|Validate XML & persist request| db
iso -->|Publish normalized payment event| mq

%% =========================
%% Saga orchestration
%% =========================
mq -->|Consume events| orch
orch -->|Publish processing commands| mq

%% =========================
%% Business processing
%% =========================
mq -->|Consume commands| proc
proc -->|Persist transaction data| db

%% =========================
%% Processor -> ISO adapter
%% =========================
proc -->|Send canonical payment instruction| iso

%% =========================
%% ISO20022 processing
%% =========================
iso -->|Transform to pain.001| iso
iso -->|Persist XML message| db
iso -->|Send instruction| core
core -->|Return status| iso
iso -->|Generate pain.002| iso

%% =========================
%% Response messaging
%% =========================
iso -->|Publish final status event| mq
mq -->|Consume final results| writer

%% =========================
%% File response
%% =========================
writer -->|Write response file| fs

%% =========================
%% Tracking
%% =========================
track -->|Read/write audit data| db
client -->|Query status| track
```

## List of Containers

### List of Core Application Containers

<div style="font-size: 6px;">

<!-- markdownlint-disable MD013 -->
|Container ID|Container Name|Type|Core Responsibility|Key Functionalities|Persistence|Messaging Role|Context Root|Service Port|Node Port|
|---|---|---|---|---|---|---|---|---|---|
|**PAYTRC-CORE-001**|**paytrace-file-ingest**|Application Container|File intake and structural validation|• Watches mounted input folder<br>• Detects CSV payment files<br>• Validates file structure & schema<br>• Splits file into transaction-level messages<br>• Publishes transaction events<br>• Archives input file with timestamp|No (Stateless)|Publisher (Transaction Events)|N/A|NA|NA|
|**PAYTRC-CORE-002**|**paytrace-orchestrator**|Application Container|Saga coordination & workflow control|• Consumes transaction events<br>• Manages Saga lifecycle<br>• Publishes processing commands<br>• Tracks workflow state transitions<br>• Supports compensating logic (future-ready)|Yes (Saga State)|Consumer + Publisher|N/A|NA|NA|
|**PAYTRC-CORE-003**|**paytrace-payment-processor**|Application Container|Business validation and payment execution|• Consumes processing commands<br>• Validates business rules<br>• Applies payment logic<br>• Produces canonical payment instruction<br>• Publishes processing results|Yes (Transaction Records)|Consumer + Publisher|N/A|NA|NA|
|**PAYTRC-CORE-004**|**paytrace-tracker**|Application Container (REST API)|Status tracking and audit exposure|• Provides REST API for status lookup<br>• Exposes audit trail<br>• Reads lifecycle state<br>• Supports operational monitoring|Yes (Status & Audit Logs)|Primarily DB-driven|N/A|NA|NA|
|**PAYTRC-CORE-005**|**paytrace-response-writer**|Application Container|Response file generation|• Consumes final transaction results<br>• Aggregates file-level outcomes<br>• Generates response CSV<br>• Writes output file to response directory|No (Stateless)|Consumer|N/A|NA|NA|
|**PAYTRC-CORE-006**|**paytrace-adapter-iso20022**|Application Container|ISO20022 message transformation and external integration|• Accepts pain.001 XML request<br>• Validates XML against XSD<br>• Validates transaction identifiers<br>• Transforms canonical payment model to ISO20022<br>• Generates pain.002 response<br>• Persists original XML message<br>• Publishes payment status events<br>• Integrates with Core Banking (future)|Yes (XML Messages)|Consumer + Publisher|/adapter/iso20022|8081|8081|
|**PAYTRC-EVENTHUB-001**|**RabbitMQ**|Infrastructure Container|Asynchronous messaging backbone|• Queues transaction events<br>• Routes Saga commands<br>• Enables loose coupling<br>• Supports retry and DLQ patterns<br>• Ensures reliable delivery|No|Central Message Broker|N/A|NA|NA|
|**PAYTRC-DB-001**|**PostgreSQL**|Infrastructure Container|System of record|• Stores Saga state<br>• Stores transaction records<br>• Stores ISO20022 XML messages<br>• Stores audit logs<br>• Supports status queries|Yes|Not Applicable|N/A|NA|NA|
<!-- markdownlint-enable MD013 -->

</div>

### List of Utility Projects / Containers

|Container ID|Container Name|Type|Core Responsibility|Key Functionalities|Persistence|Messaging Role|Context Root|Service Port|Node Port|
|---|---|---|---|---|---|---|---|---|---|
|**PAYTRC-UTIL-001**|**paytrace-e2e-tests**|Utility Project|Utility project for doing end to end testing|N/A|NA|NA|
