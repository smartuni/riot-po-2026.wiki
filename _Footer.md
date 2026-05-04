## System Goals

| Priority | Goal |
|----------|------|
| 1 | Accurate device & user tracking |
| 2 | Design SenseMate/Gate with smaller boards that can be easily mass-produced |
| 3 | Improve communication between nodes (e.g., add better ways to communicate such as audio) |
| 4 | Refine how the system calculates its confidence in a result |
| 5 | Improve logging and reporting by recording important and crucial information about system operation |
| 6 | Implement time synchronization |
| 7 | Improve how data is packaged/unpackaged when saving, sending, or receiving it |
| 8 | Create a comprehensive, user-friendly summary available to users/admins at all times |
| 9 | Create a docking station for charging, through which the station can be updated; users can also read data directly from the docking station if the server is down |



## System Requirements

| Requirement ID | Requirement |
|----------------|-------------|
| R1 | The system shall uniquely identify and continuously track each device and user session, maintaining an updated mapping between device ID, user ID, and timestamped activity logs. |
| R2 | The system shall explicitly define and handle unspecified or unavailable system components by logging them as "undefined" states without breaking execution flow. |
| R3 | The system shall support a modular hardware design (SenseMate/Gate) using small-form-factor boards optimized for low-cost mass production and easy replacement. |
| R4 | The system shall support inter-node communication with low-latency messaging and provide optional audio-based communication as a secondary channel for status or alerts. |
| R5 | The system shall compute a confidence score for each output result based on input quality, sensor reliability, and historical accuracy, and store this score with the result. |
| R6 | The system shall implement structured logging that records critical events, system errors, state transitions, and operational metrics with timestamps. |
| R7 | The system shall synchronize time across all nodes using a centralized or distributed time protocol to ensure consistent timestamps system-wide. |
| R8 | The system shall define a standardized serialization format for data packaging and unpackaging during storage, transmission, and reception to ensure compatibility across nodes. |
| R9 | The system shall provide a real-time dashboard summarizing system health, device status, and key metrics, accessible to both users and administrators. |
| R10 | The docking station shall support device charging, firmware/software updates, and local read/write access to stored data when the main server is unavailable, with automatic sync when reconnected. |