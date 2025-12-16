# System Architecture

The LinkedBench system follows a layered and modular architecture designed to separate hardware interaction, system logic, communication services, and data persistence. This approach improves scalability, maintainability, and robustness.

---

## High-Level Architecture Overview

The system integrates physical sensors and actuators with software services and external interfaces.

```text
+-------------------+     +----------------------+
| Pressure Plates   |     | Mode Button          |
| (GPIO Inputs)     |     | (GPIO Input)         |
+---------+---------+     +----------+-----------+
          |                       |
          +-----------------------+
                          |
                          v
                 +----------------------+
                 | linkedbench2.py      |
                 | Core System Logic    |
                 | - State machine      |
                 | - Thread management  |
                 | - Occupancy logic    |
                 +----------+-----------+
                            |
        +-------------------+-------------------+
        |                   |                   |
        v                   v                   v
+---------------+   +-----------------+   +-----------------+
| REST API      |   | MQTT Publisher  |   | SQLite Database |
| (Flask)       |   | (Events/Status) |   | (Local storage) |
+---------------+   +-----------------+   +-----------------+
        |                   |                   |
        v                   v                   v
+-------------------+
| External Clients  |
| (Browser / Apps)  |
+-------------------+
        ^
        |
+-------------------+
| Actuators         |
| LED / LCD /       |
| Buzzer (GPIO/I2C) |
+-------------------+
```

---

## Hardware Layer

| Component | Type | Interface | Purpose |
|---------|------|----------|--------|
| Pressure Plates | Sensor | GPIO | Detect physical occupancy |
| Mode Button | Sensor | GPIO | User interaction |
| RGB LED | Actuator | GPIO | Visual feedback |
| Buzzer | Actuator | GPIO | Audio feedback |
| LCD Display | Actuator | I2C | User information display |

All hardware components are abstracted through the `sensors2.py` module, ensuring consistent logic regardless of electrical signal polarity.

---

## Software Layers

### 1. Hardware Abstraction Layer

**Module:** `sensors2.py`

Responsibilities:
- GPIO setup and cleanup
- Signal inversion handling
- Debouncing
- Unified interfaces for sensors and actuators

This layer isolates hardware-specific details from system logic.

---

### 2. Core Logic Layer

**Module:** `linkedbench2.py`

Responsibilities:
- State machine implementation
- Occupancy interpretation (0 / 1 / 2 users)
- Mode selection logic
- Thread synchronization using locks
- Event generation

The system operates as a deterministic state machine driven by sensor inputs.

---

### 3. Communication Layer

| Interface | Technology | Purpose |
|--------|-----------|--------|
| REST API | Flask (HTTP) | Remote monitoring and control |
| MQTT | Mosquitto-compatible | Event and status publication |

The communication layer enables both synchronous (REST) and asynchronous (MQTT) interaction.

---

### 4. Data Persistence Layer

| Component | Technology | Purpose |
|---------|-----------|--------|
| Local Database | SQLite | Event logging and analytics |

Stored data can be queried to extract metrics such as usage frequency or average system temperature.

---

## Concurrency Model

The system uses multithreading to ensure responsiveness:

| Thread | Function |
|------|---------|
| Sensor Thread | Continuous sensor polling |
| API Thread | REST server |
| Event Thread | Database & MQTT publishing |
| Monitor Thread | CPU temperature monitoring |

Thread-safe access is guaranteed through mutex locks.

---

## Design Decisions

- **State-driven logic** prevents invalid system configurations
- **Hardware abstraction** improves portability
- **Multithreading** avoids blocking operations
- **Local storage** ensures resilience without network connectivity

---

## Scalability and Extensibility

The architecture allows:
- Adding new sensors or actuators
- Integrating dashboards (Grafana / InfluxDB)
- Deploying multiple benches via MQTT
- Remote interaction through web or mobile apps

---

## Summary

LinkedBench implements a complete IoT architecture combining physical sensing, embedded logic, cloud communication, and data persistence. The modular design reflects real-world IoT system patterns and supports future extensions.
