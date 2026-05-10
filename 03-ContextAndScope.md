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