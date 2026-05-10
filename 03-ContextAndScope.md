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
### Connections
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

### Backend
```mermaid
graph LR
    subgraph Nodes [Deployed Nodes]
        direction TB
        N1[fa:fa-warehouse Node 1]
        N2[fa:fa-hard-hat Worker]
        N3[fa:fa-warehouse Node 2]
    end

    subgraph GW [Gateways]
        direction TB
        BLE_GW[fa:fa-broadcast-tower BLE Gateway]
        LoRa_GW[fa:fa-broadcast-tower LoRaWAN Gateway]
    end

    subgraph Backend [Self-hosted Backend]
        direction LR
        
        subgraph Inbound [Ingress Layers]
            direction TB
            LoRa_Link[LoRaWAN Link]
            BLE_Link[Bluetooth Low Energy Link]
        end

        subgraph Processing [Core Services]
            direction TB
            NS[LoRaWAN Network Server]
            AS[LoRaWAN Application Server]
            MSD[Message Serialization & Deserialization Layer]
        end

        subgraph Security [Validation & Storage]
            direction TB
            MA[Message Authentication]
            CLD[Confidence Logic & Database]
        end

        Auth[Authentication & Authorization]
    end

    Frontend[fa:fa-desktop Frontend<br/>Pilot's Dashboard]

    %% Verbindungen
    Nodes --> GW
    GW --> Inbound
    Inbound --> Processing
    Processing --> Security
    Security --> Auth
    Auth -->|HTTP + Websockets API| Frontend

    %% Styling
    style LoRa_Link fill:#99cc00,color:#000
    style BLE_Link fill:#9999ff,color:#000
    style MSD fill:#0099ff,color:#fff
    style CLD fill:#663399,color:#fff
    style Auth fill:#006666,color:#fff
    style Backend fill:#000,color:#fff,stroke:#fff
```

### Verschlüsselung
```mermaid
graph TD
    %% Knoten-Definitionen
    TTN["fa:fa-cloud THE THINGS NETWORK"]
    Backend["fa:fa-server Backend"]
    Frontend["fa:fa-desktop Frontend<br/>(Pilot Dashboard)"]
    Gateway["fa:fa-broadcast-tower LoRa Wan Gateways"]
    
    Gate1["fa:fa-microchip Gate 1<br/>(Sensor/Actor)"]
    SenseMate["fa:fa-tablet-alt SenseMate<br/>(Display Unit)"]

    %% Verschlüsselte Verbindungen (Dicke Linien)
    Backend <== "fa:fa-key TTN API Key<br/>(Encrypted)" ==> TTN
    TTN <== "fa:fa-key TTN Creds<br/>(Encrypted)" ==> Gateway
    Gateway <== "fa:fa-key TTN Creds<br/>(Encrypted)" ==> Gate1
    Gateway <== "fa:fa-key TTN Creds<br/>(Encrypted)" ==> SenseMate
    Backend <== "fa:fa-key JWT<br/>(Encrypted)" ==> Frontend

    %% Unverschlüsselte / Signierte Verbindung (Rote Linie)
    Gate1 -. "fa:fa-unlock NOT encrypted<br/>(ed25519 Signing)" .-> SenseMate

    %% Key-Anmerkungen (Zusatzinformationen)
    subgraph Keys [Key Management]
        direction TB
        K1[fa:fa-key Public Keys<br/>flashed from Backend]
        K2[fa:fa-key Private Key<br/>ed25519 Signing]
    end

    %% Styling für Security-Status
    linkStyle 0,1,2,3,4 stroke:#28a745,stroke-width:3px;
    linkStyle 5 stroke:#dc3545,stroke-width:2px,stroke-dasharray: 5 5;

    style TTN fill:#007bff,color:#fff
    style Backend fill:#333,color:#fff
    style Frontend fill:#f8f9fa,stroke:#333
    style Gate1 fill:#e9ecef
    style SenseMate fill:#e9ecef
    style Keys fill:#fff9c4,stroke:#fbc02d,color:#000
```