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
text```
Software Installation
Option A: Quick Start (Recommended)
Clone the repository:

Bash

git clone [https://github.com/yourusername/linkedbench-iot.git](https://github.com/yourusername/linkedbench-iot.git)
cd linkedbench-iot
Run the automated installer:

Bash

sudo bash install.sh
This script updates packages, enables I2C, installs Python dependencies, and sets up permissions.

Reboot:

Bash

sudo reboot

Configuration
The system is controlled by the config.ini file in the root directory.

[bench]
bench_id = BENCH_001    # Unique identifier for this unit

[mqtt]
enabled = true
broker = test.mosquitto.org
port = 1883

[api]
port = 5000             # REST API listening port

[display]
i2c_address = 0x27      # Check with 'i2cdetect -y 1'

Running the Application
Manual Run (Debug Mode)

python3 linkedbench.py --debug