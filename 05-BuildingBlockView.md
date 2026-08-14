```mermaid
flowchart LR
    Nodes["SenseGate / SenseMate"] -->|"uplink with hlc_phy, hlc_log"| MQTT["MQTT Message Handler"]
    MQTT -->|"receive(remotePhysical, remoteLogical)"| Time["Time Synchronization<br/>com.riot.matesense.time"]
    Time -->|"merged HLC timestamp"| GateServices["Gate and Activity Services"]
    GateServices --> DB["Database"]
    Downlink["Downlink Service"] -->|"send()"| Time
    Downlink -->|"downlink with HLC metadata"| Nodes
```