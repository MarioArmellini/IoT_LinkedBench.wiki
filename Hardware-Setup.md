# Hardware Setup

## Sensors

- Pressure plates detect physical presence
- Mode button allows user interaction

```mermaid
| Componente       | Tipo      | Interfaz | Pin BCM | Propósito              |
|-----------------|----------|----------|---------|-----------------------|
| Pressure Plate 1 | Sensor   | GPIO     | 18      | Detectar presencia    |
| Pressure Plate 2 | Sensor   | GPIO     | 16      | Detectar presencia    |
| Mode Button      | Sensor   | GPIO     | 22      | Selección de modo     |
| RGB LED          | Actuator | GPIO     | 24      | Indicador de estado   |
| Buzzer           | Actuator | GPIO     | 5       | Señalización de alerta|
| LCD Display      | Actuator | I2C      | 0x3E    | Mostrar estado        |

```

## Actuators

- RGB LED indicates system state
- Buzzer provides audio feedback
- LCD displays the current state

## Electrical Considerations

Pressure plates use inverted logic (normally closed). Signal polarity is corrected in the hardware abstraction layer (`sensors2.py`), ensuring consistent semantics across the system.
