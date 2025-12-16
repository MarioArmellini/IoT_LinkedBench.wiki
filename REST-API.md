# REST API

```text
| Endpoint    | Método | Descripción                     | Payload ejemplo      |
| ----------- | ------ | ------------------------------- | ------------------- |
| /api/status | GET    | Devuelve estado del banco       | N/A                 |
| /api/mode   | POST   | Cambia modo (solo si permitido) | {"mode": "Studying"}|

```

## GET /api/status

Returns the current bench status.

Example response:
```json
{
  "bench_id": "BENCH_001",
  "occupied": true,
  "mode": 1,
  "mode_name": "Available"
}
```

## POST /api/mode

Allows remote mode selection when valid.