```mermaid
graph LR
    User[👤 User] -->|Send Orders| Ingestion[Ingestion Service]
    Ingestion -->|Queue| RabbitMQ[RabbitMQ]
    RabbitMQ -->|Consume| Processing[Processing Service]
    Processing -->|Queue| RabbitMQ
    RabbitMQ -->|Consume| Storage[Storage Service]
    Storage -->|Save| DB[(PostgreSQL)]
    API[API Service] -->|Read| DB
    User -->|Fetch Data| API
    
    Prometheus[📊 Prometheus] -.->|Monitor| Ingestion
    Prometheus -.->|Monitor| Processing
    Prometheus -.->|Monitor| Storage
    Prometheus -.->|Monitor| API

    style User fill:#e1f5ff
    style DB fill:#f3e5f5
    style RabbitMQ fill:#fff3e0
    style Prometheus fill:#c8e6c9
```