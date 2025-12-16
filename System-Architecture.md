# System Architecture

## High-Level Architecture

[ Pressure Plates ] ─┐
[ Mode Button ] ├──> linkedbench2.py ──> REST API
│ └──> MQTT Broker
[ LCD / LED ] ┘ └──> SQLite DB
[ Buzzer ]

## Threads

- Sensor reading thread
- REST API server thread
- MQTT publishing thread
- CPU monitoring thread
