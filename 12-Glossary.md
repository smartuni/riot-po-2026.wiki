
Term | Definition
-- | --
SenseGate | Device installed at a flood gate that monitors the gate state and sends status information to the backend.
SenseMate | Mobile/worker device used to observe and report gate states and other information to the backend.
Gate | A monitored flood gate whose current state and associated information are managed by the system.
GateActivity | A recorded event or observation associated with a gate, such as a state change, sensor update, or SenseMate report..
IST_STATE | Message type used to report the actual/current state of a gate, typically sent by a SenseGate.
SEEN_TABLE_STATE | Message type used to report a gate state observed by a SenseMate.
HEALTH_MONITORING | Message type used to transmit device health information such as battery status, voltage, and shock status.
MQTT | Lightweight publish/subscribe messaging protocol used for communication between SenseGate/SenseMate devices and the backend.
MQTT Broker | Infrastructure component that receives MQTT messages from devices and distributes them to subscribers such as the backend.
Uplink | Message sent from a SenseGate or SenseMate toward the backend.
HLC | Hybrid Logical Clock; a logical clock that combines physical time with a logical counter to establish an ordering of distributed events.
HlcClock | Backend component responsible for maintaining and updating the Hybrid Logical Clock.
HlcTimestamp | Timestamp consisting of a physical time component and a logical counter used for ordering events.
Physical Timestamp | Timestamp representing when an event occurred according to the device's physical clock.
Logical Timestamp | Logical counter used together with physical time to distinguish and order events with the same or conflicting physical timestamps.
GateService | Backend service responsible for managing the current state and information of gates.
GateActivityService | Backend service responsible for creating and retrieving activities associated with gates.
MqttMessageHandler | Backend component that receives and processes incoming MQTT messages and delegates their processing to the appropriate services.
WebSocket | Persistent communication channel used to push real-time updates from the backend to connected clients.
STOMP | Messaging protocol used over a WebSocket connection to exchange messages between the backend and frontend.
Frontend | Web-based user interface used to monitor and interact with the flood-gate system.
Backend | Server-side application responsible for processing device messages, managing gate data, and providing information to the frontend.
PostgreSQL | Relational database used to persist gate states, gate activities, and other application data.
Flyway | Database migration tool used to version and manage changes to the database schema.
State Confirmation | Information indicating whether the current gate state has been confirmed or is still unconfirmed.
SENSOR_VALUE_CHANGED | Gate activity type indicating that a received sensor value differs from the previously recorded gate state.
SENSOR_VALUE_KEEPALIVE | Gate activity type indicating that a sensor reported its current state without a state change.
SENSOR_NEW | Gate activity type indicating that a previously unknown gate was detected and created.
SENSEMATE_WORKER_REPORT | Gate activity type representing a gate-state observation reported by a SenseMate.
Device Registry | Backend component used to register and track devices that communicate with the system.
E2E Test | End-to-end test that verifies the complete flow through multiple system components, from device/message input to the resulting frontend behavior.
Playwright | Testing framework used to automate end-to-end tests of the web application.


