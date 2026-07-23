# Architecture-Diagram
How to design a high traffic and performant system
```mermaid
graph LR
    %% Modern Enterprise Theme
    classDef ingestion fill:#e1f5fe,stroke:#0277bd,stroke-width:2px,rx:10,ry:10;
    classDef storage fill:#fff3e0,stroke:#f57c00,stroke-width:2px,rx:10,ry:10;
    classDef worker fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px,rx:15,ry:15,font-weight:bold;
    classDef external fill:#eee,stroke:#bbb,stroke-dasharray: 5 5,rx:5,ry:5,color:#666;
    classDef telemetryGroup fill:#fff,stroke:#ff6f00,stroke-width:1px,stroke-dasharray:3 3;
    classDef resiliency fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,rx:10,ry:10;

    %% -----------------------------------------------------
    %% Ingestion Lane
    %% -----------------------------------------------------
    subgraph L1 ["Ingestion"]
        APIGW("API Gateway"):::ingestion
        Producers("Message Producers"):::ingestion
        Kafka("Kafka / Event Streaming"):::ingestion
        
        APIGW -->|Route| Producers
        Producers -->|Publish| Kafka
    end

    %% -----------------------------------------------------
    %% Processing & Resiliency Lane
    %% -----------------------------------------------------
    subgraph L2 ["Processing & State"]
        Consumers("Message Consumers"):::ingestion
        Workers(".NET Worker Platform (.NET 8)"):::worker
        Cache("Distributed Cache"):::resiliency
        DB("SQL Server State Store"):::storage

        Kafka -->|Consume| Consumers
        Consumers -->|Process| Workers
        Workers -->|Use| Cache
        Workers -->|Read / Write| DB
    end

    %% -----------------------------------------------------
    %% In-Flight Fault Tolerance Subsystem
    %% -----------------------------------------------------
    subgraph L2B ["In-Flight Fault Tolerance"]
        CircuitBreaker("Circuit Breaker Shield/Valve"):::resiliency
        DLQ("Retry / Dead Letter Queue"):::resiliency
    end
    
    Workers -->|Invoke| CircuitBreaker
    Workers -->|Re-queue / Drop| DLQ

    %% -----------------------------------------------------
    %% Observability & External Output Lane
    %% -----------------------------------------------------
    subgraph L3 ["Observability Pipeline"]
        Telemetry("Telemetry Core"):::storage
        Metrics("Metrics Aggregation"):::storage
        Logs("Logging Pipeline"):::storage
        
        Telemetry -->|Aggregate| Metrics
        Telemetry -->|Forward| Logs
    end

    External("External APIs / Systems"):::external

    %% Observability Emissions
    APIGW -.-|Monitor| Telemetry
    Producers -.-|Emit| Telemetry
    Kafka -.-|Emit| Telemetry
    Consumers -.-|Emit| Telemetry
    Workers -.-|Emit| Telemetry
    DB -.-|Report| Telemetry

    Metrics -->|Report| External
    Logs -->|Archive| External
```
