```markdown
# API & Communication Reference

LinkedBench uses a dual-protocol approach: **REST** for on-demand status queries and **MQTT** for real-time event streaming.

## 🌐 REST API

The system runs a Flask server on port `5000` (default).

### 1. Get Bench Status
Returns the current real-time state of the bench.

* **Endpoint:** `GET /api/status`
* **Response:**
    ```json
    {
      "bench_id": "BENCH_001",
      "occupied": true,
      "mode": 2,
      "mode_name": "Open to chat",
      "timestamp": "2025-11-28T10:30:00"
    }
    ```

### 2. Control Mode
Manually set the social mode of the bench.

* **Endpoint:** `POST /api/mode`
* **Header:** `Content-Type: application/json`
* **Body:**
    ```json
    { "mode": 2 }
    ```
* **Modes Reference:**
    * `0`: Empty/Available (Blue)
    * `1`: Studying (Red)
    * `2`: Open to Chat (Green)
    * `3`: Study Buddy (Cyan)

### 3. Historical Analytics
Retrieve aggregated usage data.

* **Endpoint:** `GET /api/statistics?days=7`
* **Response:**
    ```json
    {
      "total_events": 150,
      "mode_distribution": {
        "Studying": 20,
        "Open to chat": 15
      },
      "period_days": 7
    }
    ```

---

## 📡 MQTT Integration

The system publishes events to the broker configured in `config.ini`.

### Topic Structure

| Topic | Access | Description |
| :--- | :--- | :--- |
| `linkedbench/{bench_id}/events` | Publish | Real-time stream of sensor triggers |
| `linkedbench/{bench_id}/status` | Publish | Periodic status heartbeats |

### Event Payloads

**Occupation Event:**
```json
{
  "type": "occupation",
  "value": true,
  "timestamp": 1702483200
}