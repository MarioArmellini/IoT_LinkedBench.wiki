# REST API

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