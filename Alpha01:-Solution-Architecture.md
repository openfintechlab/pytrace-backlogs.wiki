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