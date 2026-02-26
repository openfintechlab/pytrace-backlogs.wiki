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