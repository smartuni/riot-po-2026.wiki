### Time synchronisation
```mermaid
sequenceDiagram
    participant SG as SenseGate
    participant MH as MQTT Message Handler
    participant HLC as HLC Clock
    participant GS as Gate Service
    participant GAS as Gate Activity Service

    SG->>MH: IST_STATE + HLC timestamp
    MH->>HLC: Merge remote HLC
    HLC-->>MH: HLC timestamp
    MH->>GS: Update Gate
    MH->>GAS: Record GateActivity
```

```mermaid
sequenceDiagram
    participant SM as SenseMate
    participant MH as MQTT Message Handler
    participant HLC as HLC Clock
    participant GAS as Gate Activity Service

    SM->>MH: SEEN_TABLE_STATE + HLC timestamp
    MH->>HLC: Merge remote HLC
    HLC-->>MH: HLC timestamp
    MH->>GAS: Check existing activities
    MH->>GAS: Record GateActivity

```