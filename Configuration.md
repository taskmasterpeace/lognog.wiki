# Configuration

## Environment Variables

### API Server

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | 4000 | API server port |
| `LOGNOG_BACKEND` | clickhouse | Storage backend (`clickhouse` or `sqlite`) |
| `SQLITE_PATH` | ./lognog.db | SQLite database path |
| `CLICKHOUSE_HOST` | localhost | ClickHouse host |
| `CLICKHOUSE_PORT` | 8123 | ClickHouse HTTP port |

### SMTP (for alerts & reports)

| Variable | Default | Description |
|----------|---------|-------------|
| `SMTP_HOST` | localhost | SMTP server |
| `SMTP_PORT` | 25 | SMTP port |
| `SMTP_USER` | - | SMTP username |
| `SMTP_PASS` | - | SMTP password |
| `SMTP_FROM` | lognog@localhost | From address |
| `SMTP_SECURE` | false | Use TLS |

### Example .env file

```bash
PORT=4000
LOGNOG_BACKEND=sqlite
SQLITE_PATH=/data/lognog.db

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=alerts@yourdomain.com
SMTP_PASS=your-app-password
SMTP_FROM=alerts@yourdomain.com
SMTP_SECURE=true
```

---

## Docker Configuration

### docker-compose.yml overrides

```yaml
services:
  api:
    environment:
      - SMTP_HOST=smtp.example.com
      - SMTP_PORT=587
    volumes:
      - ./my-data:/data
```

### Persistent Storage

By default, Docker volumes are used:
- `clickhouse-data` - Log storage
- `api-data` - SQLite metadata

To use host directories:
```yaml
volumes:
  - /path/on/host:/var/lib/clickhouse
```

---

## Agent Configuration

The agent stores config in:
- Windows: `%APPDATA%\LogNog In\config.json`
- macOS: `~/Library/Application Support/LogNog In/config.json`
- Linux: `~/.config/lognog-in/config.json`

### config.json structure

```json
{
  "server_url": "http://localhost:4000",
  "api_key": "lnog_xxxxxxxxxxxxx",
  "hostname": "my-computer",
  "watch_paths": [
    {"path": "C:\Logs", "pattern": "*.log", "enabled": true}
  ],
  "fim_enabled": true,
  "fim_paths": [
    {"path": "C:\Windows\System32\drivers\etc", "pattern": "*", "enabled": true}
  ],
  "debug_logging": false,
  "start_on_boot": true
}
```

---

## Retention Settings

### ClickHouse (Docker)

Edit `clickhouse/init/01-schema.sql`:
```sql
TTL timestamp + INTERVAL 90 DAY
```

### SQLite (Lite)

Currently unlimited. Manual cleanup:
```sql
DELETE FROM logs WHERE timestamp < datetime('now', '-90 days');
VACUUM;
```
