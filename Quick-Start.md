# Quick Start Guide

Get LogNog running in under 5 minutes!

---

## Option 1: LogNog Lite (Easiest)

```
1. Download LogNogLite.zip
2. Extract anywhere
3. Run LogNogLite.exe
4. Browser opens → You're done!
```

Default login: `admin` / `admin`

---

## Option 2: Docker (Full Features)

```bash
git clone https://github.com/taskmasterpeace/lognog.git
cd lognog
docker-compose up -d
```

Open http://localhost in your browser.

---

## Send Your First Log

### From the Agent
1. Download `LogNogIn.exe`
2. Double-click to run
3. Right-click tray icon → Configure
4. Enter server URL: `http://localhost:4000`
5. Add a watch path (e.g., `C:\Logs`)

### Via Syslog (Docker only)
```bash
echo "<14>Test message from LogNog!" | nc -u localhost 514
```

### Via API
```bash
curl -X POST http://localhost:4000/api/ingest/agent \
  -H "Authorization: ApiKey YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"events":[{"type":"log","timestamp":"2024-01-01T00:00:00Z","hostname":"mypc","source":"test","source_type":"manual","message":"Hello LogNog!"}]}'
```

---

## Your First Search

![Search Interface](images/02-search-query.png)

In the search bar, try:

```
search *
```

This shows all logs. Now try:

```
search * | stats count by hostname
```

This counts logs per host. See [Query Language](Query-Language) for more.

---

## Create Your First Alert

![Alerts Page](images/04-alerts.png)

1. Go to **Alerts** page
2. Click **New Alert**
3. Set:
   - Name: "Error Monitor"
   - Query: `search severity<=3`
   - Trigger: Results > 0
4. Add an action (email or webhook)
5. Save!

---

## Next Steps

- [Query Language](Query-Language) - Master the search DSL
- [Dashboards](Dashboards) - Build visualizations
- [Alerting Guide](Alerting-Guide) - Set up notifications
- [Agent Setup](Agent-Setup) - Configure log shipping
