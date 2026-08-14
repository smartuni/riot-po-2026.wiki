
### Time synchronisation
´´´mermaid
flowchart TB
    SG[SenseGate]
    SM[SenseMate]

    subgraph SERVER["Server / Infrastructure"]
        MQTT[MQTT Broker]

        subgraph APP["Backend Application"]
            BACKEND[Spring Boot Backend]
            HLC[HlcClock]
            SERVICES[GateService<br/>GateActivityService<br/>HealthStatusService]
        end

        DB[(PostgreSQL Database)]
    end

    subgraph CLIENT["Client"]
        FRONTEND[React / Vite Frontend]
        BROWSER[Web Browser]
    end

    SG -->|MQTT uplink| MQTT
    SM -->|MQTT uplink| MQTT

    MQTT -->|MQTT messages| BACKEND

    BACKEND --> HLC
    BACKEND --> SERVICES
    SERVICES --> DB

    BACKEND -->|WebSocket / STOMP| FRONTEND
    FRONTEND --> BROWSER

´´´