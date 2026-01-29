```mermaid
sequenceDiagram
    participant U as User
    participant I as Ingestion Service
    participant MQ as RabbitMQ
    participant P as Processing Service
    participant S as Storage Service
    participant DB as PostgreSQL
    participant A as API Service

    U->>I: POST /api/ingest (Order Data)
    I->>I: Validate Data
    I->>MQ: Publish to orders_queue
    I->>U: 200 OK (Order Received)
    
    MQ->>P: Consume from orders_queue
    P->>P: Transform Data<br/>(Calculate Total, Add GST)
    P->>MQ: Publish to processed_orders_queue
    
    MQ->>S: Consume from processed_orders_queue
    S->>DB: INSERT order data
    
    Note over U,A: Later... User fetches data
    
    U->>A: GET /orders
    A->>DB: SELECT * FROM orders
    DB->>A: Return order data
    A->>U: 200 OK (Order List)
```