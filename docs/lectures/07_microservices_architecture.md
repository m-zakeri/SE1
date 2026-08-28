# Lecture 7 — Microservices Architecture

[:material-file-pdf-box: Download slides (PDF)](../assets/slides/Lecture7_Microservices_Architecture.pdf){ .md-button .md-button--primary }

## Learning objectives

- Explain the microservices style and how it differs from a layered monolith.
- Identify service boundaries using domain concepts rather than technical layers.
- Recognize the distributed-systems costs a microservice architecture introduces.

## From monolith to services

A monolith deploys as one unit and shares one process, database, and codebase. Splitting a system into independently deployable services can improve team autonomy, independent scaling, and fault isolation — but it trades local, in-process calls for network calls, and trades a single database transaction for cross-service consistency.

```mermaid
flowchart LR
    C[Client] --> GW[API Gateway]
    GW --> S1[Order Service]
    GW --> S2[Catalog Service]
    GW --> S3[Payment Service]
    S1 --> DB1[(Order DB)]
    S2 --> DB2[(Catalog DB)]
    S3 --> DB3[(Payment DB)]
    S1 -.event.-> MQ[(Message Broker)]
    S3 -.event.-> MQ
```

## Service boundaries

Boundaries should follow business capabilities and data ownership (a bounded context), not shared tables or convenient code reuse. Each service should own its data and expose it only through its API or published events.

## New concerns introduced

- **Network reliability:** calls can fail, time out, or arrive out of order.
- **Data consistency:** cross-service transactions typically require eventual consistency (e.g., the Saga pattern) rather than a single ACID transaction.
- **Service discovery and API gateways.**
- **Observability:** distributed tracing, correlated logs, and per-service metrics become essential to debug a request that spans several services.
- **Operational cost:** more deployable units means more pipelines, more monitoring, and more failure modes to design for.

!!! warning
    Microservices are a trade-off, not a default. A small team with a small system usually pays more in operational complexity than it gains in independence. Start with a well-modularized monolith and extract services when a concrete scaling, ownership, or deployment need justifies it.

!!! question "Class discussion"
    For the semester project, would splitting the system into services help or hurt the team's ability to deliver a working increment each milestone? Justify with the number of team members and the system's actual scaling needs.
