# Installation Guide

## LogNog Lite (Recommended for Beginners)

Native Windows server with SQLite - no Docker required!

### Prerequisites
- Windows 10/11
- [Node.js 18+](https://nodejs.org/)

### Quick Start

1. **Download** `LogNogLite.zip` from [Releases](https://github.com/taskmasterpeace/lognog/releases)
2. **Extract** to any folder
3. **Run** `LogNogLite.exe`
4. **Done** - Browser opens automatically to http://localhost:4000

### What's Included

```
LogNogLite/
├── LogNogLite.exe    (run this)
├── api/              (server code)
├── ui/               (dashboard)
└── data/             (created on first run)
    ├── lognog.db     (settings)
    └── lognog-logs.db (your logs)
```

### Performance
- **Recommended**: Up to 100K logs/day
- **Storage**: ~100 bytes per log

---

## LogNog Full (Docker)

For large homelabs and enterprise deployments.

### Prerequisites
- Docker & Docker Compose
- 4GB+ RAM recommended

### Quick Start

```bash
# Clone the repository
git clone https://github.com/taskmasterpeace/lognog.git
cd lognog

# Start all services
docker-compose up -d

# Check status
docker-compose ps
```

### Access Points

| Service | URL | Description |
|---------|-----|-------------|
| **Web UI** | http://localhost | Main dashboard |
| **API** | http://localhost:4000 | REST API |
| **Syslog** | localhost:514 (UDP/TCP) | Log ingestion |

### Send Test Logs

```bash
# Quick test
echo "<14>$(date '+%b %d %H:%M:%S') testhost myapp[1234]: Hello LogNog!" | nc -u localhost 514

# Generate realistic test data
docker-compose --profile testing up -d
```

---

## LogNog In Agent

The lightweight agent that ships logs to your LogNog server.

### Quick Start

1. **Download** `LogNogIn.exe` from [Releases](https://github.com/taskmasterpeace/lognog/releases)
2. **Run** - Double-click the EXE
3. **Configure** - Double-click the tray icon
4. **Done** - Logs start flowing

See [Agent Setup](Agent-Setup) for detailed configuration.
