# Hardware & Installation Guide

## Hardware Requirements

### Components List
* **Raspberry Pi** (3B+, 4, or 5) with Raspberry Pi OS.
* **Sensors & Actuators:**
    * 2x Pressure Plate (Button) with integrated LED.
    * 1x Mode Selection Button.
    * 1x Grove RGB LED.
    * 1x Buzzer (Active/Passive).
    * 1x I2C LCD Display (16x2 or 20x4).

### Pin Configuration (BCM Mode)

| Component | Pin (BCM) | Physical Pin | Description |
| :--- | :--- | :--- | :--- |
| **Pressure Plate 1** | `18` | 12 | Detects left seat presence |
| **Pressure Plate 2** | `16` | 36 | Detects right seat presence |
| **Mode Button** | `22` | 15 | Toggles user status |
| **Buzzer** | `5` | 29 | Audio feedback |
| **RGB LED** | `24` | 18 | Status indicator |
| **LCD SDA** | `SDA` | 3 | Data Line for Display |
| **LCD SCL** | `SCL` | 5 | Clock Line for Display |

### Wiring Diagram
```text
Raspberry Pi GPIO (BCM)
┌────────────────────────┐
│                        │
│  18 ──── Pressure 1    │
│  16 ──── Pressure 2    │
│  22 ──── Mode Button   │
│  5  ──── Buzzer        │
│  24 ──── RGB LED       │
│  SDA ─── Display SDA   │
│  SCL ─── Display SCL   │
│  GND ─── Common Ground │
│  3.3V/5V ─ Power       │
└────────────────────────┘
```
## Software Installation

### Option A: Quick Start (Recommended)

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/yourusername/linkedbench-iot.git](https://github.com/yourusername/linkedbench-iot.git)
   cd linkedbench-iot