# Hardware Setup

## Sensors

- Pressure plates detect physical presence
- Mode button allows user interaction

## Actuators

- RGB LED indicates system state
- Buzzer provides audio feedback
- LCD displays the current state

## Electrical Considerations

Pressure plates use inverted logic (normally closed). Signal polarity is corrected in the hardware abstraction layer (`sensors2.py`), ensuring consistent semantics across the system.
