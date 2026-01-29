
```mermaid
graph TB
    subgraph External["External Actors"]
        User["👤 User/Client<br/>(Sends Orders)"]
        Admin["👨‍💼 Admin<br/>(Monitors System)"]
    end

    subgraph System["Data Pipeline Microservices System"]
        Ingestion["📥 Ingestion Service<br/>(Port 8001)<br/>Validates & Receives Data"]
        Processing["⚙️ Processing Service<br/>Transforms & Enriches Data"]
        Storage["💾 Storage Service<br/>Persists to Database"]
        API["🔌 API Service<br/>(Port 8004)<br/>Exposes Data"]
        
        subgraph Infrastructure["Infrastructure Components"]
            RabbitMQ["🐰 RabbitMQ<br/>(Message Broker)<br/>Port 5672, 15672"]
            Postgres["🗄️ PostgreSQL<br/>(Database)<br/>Port 5432"]
            Prometheus["📊 Prometheus<br/>(Monitoring)<br/>Port 9090"]
        end
    end

    %% User Interactions
    User -->|POST /api/ingest<br/>Order Data| Ingestion
    User -->|GET /orders<br/>Fetch Orders| API
    Admin -->|Monitor Health<br/>Check Metrics| Prometheus

    %% Service Communication
    Ingestion -->|Publish to<br/>orders_queue| RabbitMQ
    RabbitMQ -->|Consume from<br/>orders_queue| Processing
    Processing -->|Publish to<br/>processed_orders_queue| RabbitMQ
    RabbitMQ -->|Consume from<br/>processed_orders_queue| Storage
    Storage -->|Write Orders| Postgres
    API -->|Read Orders| Postgres

    %% Health Checks
    Ingestion -.->|/health| Prometheus
    Processing -.->|/health| Prometheus
    Storage -.->|/health| Prometheus
    API -.->|/health| Prometheus

    %% Styling
    classDef userClass fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    classDef serviceClass fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef infraClass fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    
    class User,Admin userClass
    class Ingestion,Processing,Storage,API serviceClass
    class RabbitMQ,Postgres,Prometheus infraClass
```