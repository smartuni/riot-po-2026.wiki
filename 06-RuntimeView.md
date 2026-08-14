### Time synchronisation
```mermaid
sequenceDiagram
    participant SG as SenseGate
    participant MQTT as MQTT Handler
    participant GS as Gate Service
    participant HLC as HlcClock
    participant DB as Database

    SG->>MQTT: Uplink
    MQTT->>GS: Gate status + HLC data
    GS->>HLC: receive(hlc_phy, hlc_log)
    HLC-->>GS: Merged HLC timestamp
    GS->>DB: Persist gate state + timestamp
```