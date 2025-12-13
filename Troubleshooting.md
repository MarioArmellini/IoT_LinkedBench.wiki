# Troubleshooting and Verification

## Verification Tools

Before running the main application, use these snippets to verify your hardware connections.

### **1. Test I2C Display**
Check if the Raspberry Pi detects the LCD screen.
```bash
sudo i2cdetect -y 1
```
* **Success:** You should see a number (usually 27 or 3f) in the grid.

* **Failure:** If the grid is empty, check your SDA/SCL wiring and ensure I2C is enabled in raspi-config.

### **2. Test GPIO Inputs**
Simple Python script to check if the button is working.
```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
GPIO.setup(22, GPIO.IN, pull_up_down=GPIO.PUD_UP)

while True:
    print(f"Button State: {GPIO.input(22)}")
    time.sleep(0.5)
```

## Common Issues and Fixes
**Issue:** RuntimeError: No access to /dev/mem
* **Cause:** The user does not have permission to access GPIO pins.
* **Fix:** Add your user to the gpio group.

```bash
sudo usermod -a -G gpio $USER
# Log out and log back in
```

**Issue:** ModuleNotFoundError: No module named 'paho'
* **Cause:** Python dependencies are not installed globally or in the current environment.
* **Fix:** Install with the break-system-packages flag on newer Raspberry Pi OS versions.

```bash
pip3 install --break-system-packages paho-mqtt flask
```

**Issue: MQTT Connection Refused**
* **Cause:** Firewall issues or incorrect broker address.

* **Fix:**

1. Try pinging the broker: ping test.mosquitto.org
2. Check if port 1883 is open.
3. Verify credentials in config.ini.

**Issue: Database Locked / Permission Denied**
* **Cause:** The service runs as root but you are trying to run manually as user (or vice versa), creating permission conflicts on events.db.
* **Fix:** Reset permissions on the data folder.

```bash
sudo chown -R $USER:$USER /var/lib/linkedbench/
```