ADR-001: Use MQTT for device-to-backend communication

Context

SenseGate and SenseMate devices need to communicate their status and observations to the backend. The communication should support distributed IoT devices and tolerate devices being connected independently of the backend.

Decision

MQTT is used as the communication protocol between the SenseGate/SenseMate devices and the backend.

Rationale

MQTT is designed for lightweight publish/subscribe communication and is suitable for resource-constrained IoT devices. The MQTT broker also decouples the devices from the backend application.

Consequences

Devices do not need a direct connection to the backend.
The broker handles message distribution.
The backend can process different message types through the MQTT message handler.
An additional MQTT infrastructure component is required.