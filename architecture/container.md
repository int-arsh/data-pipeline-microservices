```mermaid
graph TB
    subgraph Docker["Docker Compose Environment"]
        subgraph Services["Microservices"]
            I[Ingestion<br/>:8001]
            P[Processing]
            S[Storage]
            A[API<br/>:8004]
        end
        
        subgraph Infra["Infrastructure"]
            MQ[RabbitMQ<br/>:5672/:15672]
            DB[(PostgreSQL<br/>:5432)]
            PM[Prometheus<br/>:9090]
        end
    end
    
    User((User)) -->|HTTP| I
    User -->|HTTP| A
    
    I --> MQ
    MQ --> P
    P --> MQ
    MQ --> S
    S --> DB
    A --> DB
    
    PM -.-> I
    PM -.-> P
    PM -.-> S
    PM -.-> A

    style I fill:#42a5f5
    style P fill:#66bb6a
    style S fill:#ffa726
    style A fill:#ab47bc
    style MQ fill:#ffee58
    style DB fill:#ef5350
    style PM fill:#26c6da
```