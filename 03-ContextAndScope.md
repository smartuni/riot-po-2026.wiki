# Context And Scope

## Business Context

```mermaid
graph LR
    %% Definition der Knoten mit Icons
    Pilot["fa:fa-user-tie Pilot<br/>(Sets Gate 2: Close)"]
    Server["fa:fa-server Application Server"]
    TTN["fa:fa-cloud The Things Network"]
    GW["fa:fa-broadcast-tower Gateway"]
    
    subgraph Endpoints [Endgeräte & Personal]
        Gate1["fa:fa-door-closed Gate 1"]
        Gate2["fa:fa-door-closed Gate 2"]
        SM1["fa:fa-hard-hat SenseMate 1<br/>(creates todo)"]
        SM2["fa:fa-hard-hat SenseMate 2"]
    end

    %% Datenfluss
    Pilot -->|Command| Server
    Server -->|Table Data| TTN
    TTN --> GW
    
    GW -->|Update| Gate1
    GW -->|Update| Gate2
    GW -->|Task| SM1
    GW -->|Task| SM2

    %% Styling
    style TTN fill:#007bff,color:#fff,stroke:#333
    style Pilot fill:#f9f,stroke:#333, color:#fff
    style Server fill:#eee,stroke:#333, color:#fff
```

## Technical Context

```mermaid
graph TD
    %% Knoten-Definitionen
    TTN["fa:fa-cloud THE THINGS NETWORK"]
    Backend["fa:fa-server Backend<br/>(Server)"]
    Frontend["fa:fa-desktop Frontend<br/>(Pilot Dashboard)"]
    Gateway["fa:fa-broadcast-tower LoRa Wan Gateways"]
    
    Gate1["fa:fa-microchip Gate 1<br/>(Sensor/Actor)"]
    SenseMate["fa:fa-tablet-alt SenseMate<br/>(Display Unit)"]

    %% Verbindungen mit Protokollen
    TTN <-->|MQTT| Backend
    Backend <-->|REST & WebSockets| Frontend
    TTN <--> Gateway
    
    Gateway <-->|LoRa| Gate1
    Gateway <-->|LoRa| SenseMate
    
    Gate1 <-->|Bluetooth| SenseMate

    %% Styling
    style TTN fill:#007bff,color:#fff,stroke:#333
    style Backend fill:#333,color:#fff
    style Frontend fill:#f8f9fa,stroke:#333
    style Gateway fill:#28a745,color:#fff
    style Gate1 fill:#e9ecef,stroke:#333
    style SenseMate fill:#e9ecef,stroke:#333
    
    %% Zusätzliche Legende/Labels
    subgraph Wireless_Communication [Funkübertragung]
        Gateway
        Gate1
        SenseMate
    end
```