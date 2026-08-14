```mermaid
flowchart LR
    Nodes["SenseGate / SenseMate"] -->|"uplink with hlc_phy, hlc_log"| MQTT["MQTT Message Handler"]
    MQTT -->|"receive(remotePhysical, remoteLogical)"| Time["Time Synchronization<br/>com.riot.matesense.time"]
    Time -->|"merged HLC timestamp"| GateServices["Gate and Activity Services"]
    GateServices --> DB["Database"]
    Downlink["Downlink Service"] -->|"send()"| Time
    Downlink -->|"downlink with HLC metadata"| Nodes
```


```mermaid
flowchart TB
    HlcClock["HlcClock<br/>Spring Component"]
    HlcTimestamp["HlcTimestamp<br/>Value Object"]
    Demo["HlcDemoTest<br/>Demonstration"]
    SystemClock["System.currentTimeMillis()"]

    SystemClock --> HlcClock
    HlcClock --> HlcTimestamp
    Demo --> HlcClock
```

| Building block | Type | Responsibility |
| --- | --- | --- |
| `HlcClock` | Component | Maintains the backend's last physical and logical HLC values. Provides `send()` for local events and `receive(...)` for merging remote timestamps. |
| `HlcTimestamp` | Value object | Holds the physical and logical parts of one HLC timestamp. |
| `HlcDemoTest` | Demo executable | Demonstrates how different incoming device timestamps are merged before storage. |

##### Blackbox Description: `HlcClock`

| Aspect | Description |
| --- | --- |
| Purpose | Provide monotonically ordered HLC timestamps for backend and device events. |
| Input | Current system time, optional remote physical timestamp, optional remote logical counter. |
| Output | `HlcTimestamp` containing merged physical and logical values. |
| Public interface | `send()`, `receive(long remotePhysical, long remoteLogical)`. |
| State | `lastPhysical` and `lastLogical`, stored in memory. |
| Quality requirement | Timestamps should preserve event ordering even when physical clocks are equal or remote device clocks are behind. |

##### Runtime Behavior

1. For an incoming uplink, the MQTT handler reads `hlc_phy` and `hlc_log` from the payload.
2. The handler calls `HlcClock.receive(remotePhysical, remoteLogical)`.
3. `HlcClock` compares backend system time, previous backend HLC state, and remote HLC state.
4. The largest physical time is selected.
5. The logical counter is reset or incremented depending on which physical time won.
6. The merged HLC timestamp is stored with the gate or gate activity.

##### Interfaces

| Interface | Used by | Description |
| --- | --- | --- |
| `HlcClock.send()` | Downlink service, local backend events | Creates a new local HLC timestamp before sending or recording a backend event. |
| `HlcClock.receive(...)` | MQTT message handling | Merges an incoming device HLC timestamp with backend time. |
| `HlcTimestamp.getPhysical()` | Services and persistence logic | Provides the physical timestamp value. |
| `HlcTimestamp.getLogical()` | Services and persistence logic | Provides the logical counter used for ordering events with the same physical time. |

##### Risks and Technical Debt

| Risk | Consequence | Possible improvement |
| --- | --- | --- |
| Device timestamps are trusted | Incorrect device HLC values may influence ordering. | Validate remote timestamp drift and reject impossible values. |
| Limited real-environment validation | Behavior under real LoRaWAN delay and device drift is not fully proven. | Run end-to-end tests with multiple physical devices. |
