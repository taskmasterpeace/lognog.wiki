# API Reference

LogNog exposes a REST API for all operations.

---

## Authentication

All API requests require authentication via API key:

```
Authorization: ApiKey lnog_xxxxxxxxxxxxx
```

Get your API key from **Settings → API Keys** in the web UI.

---

## Endpoints

### Search

**Execute Query**
```http
POST /api/search/query
Content-Type: application/json

{
  "query": "search * | stats count by hostname",
  "earliest": "2024-01-01T00:00:00Z",
  "latest": "2024-01-02T00:00:00Z"
}
```

**Get Fields**
```http
GET /api/search/fields
```

**Get Field Values**
```http
GET /api/search/fields/{field}/values?limit=100
```

---

### Log Ingestion

**Agent Ingest**
```http
POST /api/ingest/agent
Content-Type: application/json

{
  "events": [
    {
      "type": "log",
      "timestamp": "2024-01-01T00:00:00Z",
      "hostname": "server01",
      "source": "myapp",
      "source_type": "application",
      "message": "Application started"
    }
  ]
}
```

**OpenTelemetry (OTLP)**
```http
POST /api/ingest/otlp/v1/logs
Content-Type: application/json

{
  "resourceLogs": [...]
}
```

---

### Dashboards

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboards` | List all dashboards |
| GET | `/api/dashboards/:id` | Get dashboard |
| POST | `/api/dashboards` | Create dashboard |
| DELETE | `/api/dashboards/:id` | Delete dashboard |
| POST | `/api/dashboards/:id/panels` | Add panel |
| PUT | `/api/dashboards/:id/panels/:panelId` | Update panel |
| DELETE | `/api/dashboards/:id/panels/:panelId` | Delete panel |

---

### Alerts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/alerts` | List all alerts |
| GET | `/api/alerts/:id` | Get alert |
| POST | `/api/alerts` | Create alert |
| PUT | `/api/alerts/:id` | Update alert |
| DELETE | `/api/alerts/:id` | Delete alert |
| POST | `/api/alerts/:id/toggle` | Enable/disable |
| POST | `/api/alerts/:id/evaluate` | Test run |
| GET | `/api/alerts/history` | Get trigger history |

---

### Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reports` | List scheduled reports |
| POST | `/api/reports` | Create report |
| POST | `/api/reports/generate` | Generate on-demand |
| DELETE | `/api/reports/:id` | Delete report |

---

### Health

```http
GET /api/health
```

Response:
```json
{
  "status": "healthy",
  "services": {
    "api": "ok",
    "clickhouse": "ok"
  }
}
```

---

## Rate Limits

No rate limits are enforced by default. You're self-hosting!
