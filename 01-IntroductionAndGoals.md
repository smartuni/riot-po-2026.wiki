# Introduction and Goals

## Goals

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

## Requirements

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

## Quality Goals
The system requirements evaluate the following key quality attributes:

---

### 1. Reliability
The ability of the system to operate continuously and correctly under normal and fault conditions.

**Covers:**
- Accurate device & user tracking
- Handling undefined components without failure
- Structured logging without system crashes
- Docking station fallback operation during server downtime

**Short Scenario:**
- A node temporarily loses connection, but continues logging and syncing data once reconnected without data loss or crash.

---

### 2. Availability
The degree to which the system remains operational and accessible when needed.

**Covers:**
- Always-available system summary/dashboard
- Docking station local access when server is unavailable

**Short Scenario:**
- The main server goes offline, but users can still access stored data and summaries via the docking station.

---

### 3. Accuracy / Correctness
The degree to which system outputs are correct, consistent, and trustworthy.

**Covers:**
- Correct device-user tracking mappings
- Confidence scoring of results
- Integrity of data packaging/unpackaging

**Short Scenario:**
- The system correctly identifies a user-device pair and assigns a confidence score based on sensor reliability.

---

### 4. Performance (Efficiency)
How quickly and efficiently the system responds to operations and processes data.

**Covers:**
- Low-latency inter-node communication
- Time synchronization across nodes
- Responsive system dashboard updates

**Short Scenario:**
- A message sent between nodes is received and processed in near real-time with minimal delay.

---

### 5. Maintainability
How easily the system can be monitored, debugged, and modified over time.

**Covers:**
- Structured logging and reporting
- Modular hardware design (SenseMate/Gate boards)
- Standardized data serialization and packaging

**Short Scenario:**
- A hardware module is replaced, and the system automatically logs the change and adapts without code modification.

---

### 6. Interoperability
The ability of different system components and nodes to work together seamlessly.

**Covers:**
- Inter-node communication (including audio support)
- Data packaging/unpackaging across systems
- Docking station integration with devices and server

**Short Scenario:**
- A node sends data in one format, and another node successfully decodes and processes it without errors.

---

### 7. Scalability (Implied Attribute)
The ability of the system to grow in size and complexity without loss of performance or stability.

**Covers:**
- Multi-node communication design
- Mass-producible hardware architecture
- Distributed tracking system support

**Short Scenario:**
- New nodes are added to the system and immediately begin communicating without degrading overall performance.

---

## Summary
The system primarily measures a combination of:
**Reliability, Availability, Accuracy, Performance, Maintainability, Interoperability, and Scalability.**


## Stakeholders

| Role/Name          | Goal            | Expectations        |
|--------------------|-----------------|---------------------|
| Polder Pilot       | Wants a handy, working device thats easy to use. | Doenst want to read documentation |
| Polder Technicion  | Wants a understandable backend and reliable information. | Doesnt wants to read documentation but a place to check how things work.  |
| Polder Company     | Wants a reliable complete package that improves processes. | Want a documented Project for maintainabality and improving things. |
| RIOT Organisators  | *\<Contact-2\>* | Want Documentation for Maintainabaility and future Teams. |
| RIOT Team          | *\<Contact-2\>* | Want documentation to understand how things work and understand decisions. |

## Team Roles and Responsibilities

## Supervisors / Project Caretakers

- Michel Rottleuthner  
- Leandro Lanzieri  
- Professor Schmidt  

---

## Team 1: Software

| Name | Role | Studies | Competences |
|------|------|--------|--------------|
| Artin | Backend | AI | — |
| Daniel | Frontend / Nodes / Backend | ITS | Git, React, Spring, C, hardware, CAD, minimal PCB design |
| Julia | Backend | AI | — |
| Julian | Nodes / Backend | AI | Git, infrastructure, CI/CD, build systems |
| Ibrahim | Backend (flexible: C programming) | — | — |

---

## Team 2: Sense Mates

| Name | Role | Studies | Competences |
|------|------|--------|--------------|
| Nico | Coordinator / Nodes | AI | Java, PHP, CSS, Git |
| Raffael | Nodes / Frontend | AI | — |
| Dario | Nodes / Backend | AI | — |
| Samuel | Nodes | AI | — |

---

## Team 3: Sense Gates

| Name | Role | Studies | Competences |
|------|------|--------|--------------|
| Colin | Nodes | — | — |
| Felix | Nodes | — | — |
| Maverick | Backend / Nodes | ITS | Git, C/C++, architecture & design, configuration management |

## Summary
The project is divided into three focused teams:
- **Software Team:** Core system logic, backend, frontend, and infrastructure
- **Sense Mates Team:** Hardware Node coordination and device-level integration
- **Sense Gates Team:** Hardware nodes and system architecture support
