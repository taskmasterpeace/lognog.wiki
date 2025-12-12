# LogNog In Agent Setup Guide

> The lightweight agent that ships your logs, monitors file integrity, and receives alerts

**LogNog In** is a cross-platform agent that runs on Windows, macOS, and Linux to monitor log files, ship them to your LogNog server in real-time, and provide File Integrity Monitoring (FIM) capabilities. Designed for homelabs and self-hosted environments, it runs silently in your system tray and ensures you never lose logs—even when the server is offline.

**By Machine King Labs**

---

## Table of Contents

- [What the Agent Does](#what-the-agent-does)
- [Installation](#installation)
- [GUI Configuration](#gui-configuration)
- [Server URL and API Key Setup](#server-url-and-api-key-setup)
- [Watch Paths Configuration](#watch-paths-configuration)
- [File Integrity Monitoring (FIM)](#file-integrity-monitoring-fim)
- [Alert Notifications](#alert-notifications)
- [Viewing Alert History](#viewing-alert-history)
- [System Tray Menu](#system-tray-menu)
- [Troubleshooting](#troubleshooting)
- [Command Line Reference](#command-line-reference)

---

## What the Agent Does

LogNog In provides three core capabilities:

### 1. Log Shipping
- **Real-time monitoring** - Watches log files and directories for changes
- **Automatic detection** - Identifies new log entries as they're written
- **Batched shipping** - Efficiently sends logs to your LogNog server in batches
- **Offline buffering** - SQLite-backed queue ensures logs are never lost when the server is unreachable
- **Cross-platform** - Works on Windows, macOS, and Linux with native file system watchers

### 2. File Integrity Monitoring (FIM)
- **SHA-256 baseline tracking** - Creates cryptographic hashes of all monitored files
- **Change detection** - Alerts you when critical system files are modified, created, or deleted
- **Security monitoring** - Perfect for detecting unauthorized changes to system binaries, configs, or scripts
- **Hash comparison** - Re-hashes modified files and compares to baseline automatically

### 3. Alert Notifications
- **Receives alerts** - Server can push alerts to the agent
- **Visual notifications** - System tray icon changes color based on status
- **Alert history** - View past alerts and FIM events
- **Connection status** - Real-time feedback on server connectivity

### Key Features

- **Low resource footprint** - Under 50 MB RAM, <1% CPU during active monitoring
- **System tray integration** - Visual status indicators (green/yellow/red) with right-click controls
- **Automatic retry** - Exponential backoff for failed shipments with configurable retry limits
- **Flexible configuration** - YAML config file with glob pattern matching for paths
- **Headless mode** - Run as daemon/service without system tray for servers

---

## Installation

### Windows (Recommended)

Download the standalone executable from the [releases page](https://github.com/machinekinglabs/lognog/releases):

```powershell
# Download lognog-in.exe
# Double-click to run, or via PowerShell:
.\lognog-in.exe
```

**To install as a Windows service:**

```powershell
.\lognog-in.exe --install
```

### macOS

```bash
# Via Homebrew (recommended)
brew install lognog-in

# Or download the standalone binary
curl -LO https://github.com/machinekinglabs/lognog/releases/latest/download/lognog-in-macos
chmod +x lognog-in-macos
sudo mv lognog-in-macos /usr/local/bin/lognog-in
```

### Linux

```bash
# Debian/Ubuntu
sudo apt install lognog-in

# Or download the standalone binary
curl -LO https://github.com/machinekinglabs/lognog/releases/latest/download/lognog-in-linux
chmod +x lognog-in-linux
sudo mv lognog-in-linux /usr/local/bin/lognog-in
```

### Python Package (All Platforms)

```bash
# Install via pip
pip install lognog-in

# Verify installation
lognog-in --version
```

### From Source

```bash
# Clone the repository
git clone https://github.com/machinekinglabs/lognog.git
cd lognog/agent

# Install in development mode
pip install -e .

# Run the agent
lognog-in
```

---

## GUI Configuration

The LogNog In agent provides an intuitive GUI for configuration on desktop systems.

### Opening the Configuration Window

**Method 1: Double-click the system tray icon**
- Look for the LogNog icon in your system tray (Windows taskbar, macOS menu bar, or Linux panel)
- Double-click the icon to open the configuration window

**Method 2: Right-click menu**
- Right-click the system tray icon
- Select "Configure" from the menu

### Configuration Window Layout

```
┌─────────────────────────────────────────────────────────────┐
│  [Logo] LogNog In                        Machine King Labs  │
│         Lightweight Log Shipping Agent                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Server Connection                                          │
│  ─────────────────                                          │
│  Server URL: [http://localhost:4000                    ]    │
│  API Key:    [********************************         ]    │
│  ☐ Show   Get your API key from LogNog → Settings → API Keys│
│  [Test Connection]                                          │
│                                                             │
│  Log Watch Paths                                            │
│  ───────────────                                            │
│  Add folders containing log files. The agent will detect    │
│  new log entries in real-time.                              │
│  ┌───────────────────────────────────────────────────┐     │
│  │ ✓ C:\Logs (*.log)                                 │     │
│  │ ✓ C:\MyApp\logs (*.txt)                           │     │
│  └───────────────────────────────────────────────────┘     │
│  [Add Path...] [Remove]                                     │
│                                                             │
│  File Integrity Monitoring (FIM)                            │
│  ───────────────────────────────                            │
│  Monitor critical files for changes.                        │
│  ☑ Enable File Integrity Monitoring                         │
│  ┌───────────────────────────────────────────────────┐     │
│  │ ✓ C:\Windows\System32 (*.dll)                     │     │
│  └───────────────────────────────────────────────────┘     │
│  [Add Path...] [Remove]                                     │
│                                                             │
│  Advanced                                                   │
│  ────────                                                   │
│  ☐ Enable debug logging                                     │
│  ☐ Start on Windows boot                                    │
│                                                             │
│                                    [Save]  [Cancel]         │
└─────────────────────────────────────────────────────────────┘
```

### GUI Features

- **Tooltips** - Hover over any field for helpful information
- **Test Connection** - Verify your server URL and API key work before saving
- **Browse for folders** - Click "Add Path..." to select folders visually using file browser
- **Pattern specification** - Enter file patterns like `*.log`, `*.txt`, or `app-*.log`
- **Start on boot** - Automatically run when your operating system starts
- **Visual feedback** - Connection test shows green checkmark or red error message

### Quick Start with GUI (5 Minutes)

1. **Run LogNogIn.exe** - Double-click the executable
2. **Double-click the tray icon** - Opens the configuration window
3. **Enter your server URL** - e.g., `http://192.168.1.100:4000`
4. **Enter your API key** - Get this from LogNog → Settings → API Keys
5. **Add watch paths** - Click "Add Path..." to select folders with log files
6. **Click Test Connection** - Verify everything works
7. **Click Save** - Configuration is saved and agent starts monitoring

---

## Server URL and API Key Setup

### Server URL

The server URL tells the agent where to send logs. This should be the address where your LogNog server is running.

**Common formats:**

```
# Local development
http://localhost:4000

# Homelab server (by IP)
http://192.168.1.100:4000

# Homelab server (by hostname)
http://lognog.local:4000

# With HTTPS (recommended for production)
https://lognog.example.com:443
```

**Important notes:**
- Include the protocol (`http://` or `https://`)
- Include the port number if not using standard ports (80/443)
- For Docker containers, use `http://host.docker.internal:4000` on Mac/Windows
- For Docker containers on Linux, use the host machine's IP address

### Getting Your API Key

API keys provide secure authentication between the agent and your LogNog server.

#### Step 1: Generate an API Key

1. Open the LogNog web UI (e.g., `http://lognog.local:4000`)
2. Navigate to **Settings** > **API Keys**
3. Click **Create API Key**
4. Enter a name: `lognog-in-agent` (or something descriptive)
5. Set permissions: `ingest:write`
6. Click **Generate**
7. Copy the generated key: `lnog_abc123def456...`

**Important:** Save this key securely. It won't be shown again!

#### Step 2: Configure the Agent

**Via GUI:**
1. Open the configuration window
2. Paste the API key into the "API Key" field
3. Check "Show" to verify you pasted correctly (then uncheck)
4. Click "Test Connection" to verify
5. Click "Save"

**Via Command Line:**
```bash
lognog-in init --server https://lognog.local --api-key lnog_abc123def456
```

**Via Environment Variable:**
```bash
export LOGNOG_API_KEY=lnog_abc123def456
lognog-in
```

#### Testing the Connection

After configuring your server URL and API key, test the connection:

**Via GUI:**
- Click the "Test Connection" button
- You should see a green checkmark and "Connection successful!"

**Via Command Line:**
```bash
lognog-in test
```

Expected output:
```
Testing connection to https://lognog.local...
✓ Server health check passed
✓ Authenticated as: admin
Connection test successful!
```

### Security Notes

- API keys are stored in the config file with restricted permissions (0600 on Unix)
- Keys are redacted in agent logs to prevent exposure
- Always use HTTPS in production to prevent API key interception
- Rotate keys immediately if compromised

---

## Watch Paths Configuration

Watch paths tell the agent which log files and directories to monitor for changes.

### Adding Watch Paths via GUI

1. Open the configuration window
2. Locate the "Log Watch Paths" section
3. Click **"Add Path..."**
4. Browse to the folder containing log files
5. Enter a file pattern (e.g., `*.log`, `*.txt`)
6. Choose whether to monitor subdirectories (recursive)
7. Click OK
8. The path appears in the list with a checkmark
9. Click **Save** to apply changes

### Adding Watch Paths via Config File

Edit the config file (see [Config File Location](#config-file-location) below):

```yaml
watch_paths:
  # Windows example
  - path: C:\Logs\
    pattern: "*.log"
    recursive: true
    enabled: true

  # Linux/macOS example
  - path: /var/log/
    pattern: "*.log"
    recursive: true
    enabled: true

  # Application-specific
  - path: /home/user/myapp/logs/
    pattern: "app-*.log"
    recursive: false
    enabled: true
```

### Path Pattern Syntax

The agent uses glob patterns for flexible file matching:

| Pattern | Matches | Example |
|---------|---------|---------|
| `*` | Any characters in filename | `*.log` matches `app.log`, `error.log` |
| `**` | Any nested directories | `/var/log/**/*.log` matches all `.log` files recursively |
| `?` | Single character | `app-?.log` matches `app-1.log`, `app-2.log` |
| `[abc]` | Character class | `log[123].txt` matches `log1.txt`, `log2.txt`, `log3.txt` |
| `app-*` | Prefix matching | `app-*.log` matches `app-2024.log`, `app-error.log` |

### Common Watch Path Examples

**Windows:**
```yaml
watch_paths:
  # IIS logs
  - path: C:\inetpub\logs\LogFiles\
    pattern: "*.log"
    recursive: true

  # Application logs
  - path: C:\MyApp\logs\
    pattern: "*.txt"
    recursive: false

  # Windows Event Logs (exported)
  - path: C:\Logs\EventLogs\
    pattern: "*.evtx"
    recursive: false
```

**Linux:**
```yaml
watch_paths:
  # System logs
  - path: /var/log/
    pattern: "*.log"
    recursive: true

  # Nginx logs
  - path: /var/log/nginx/
    pattern: "*.log"
    recursive: false

  # Application logs
  - path: /opt/myapp/logs/
    pattern: "app-*.log"
    recursive: true

  # Home directory logs
  - path: /home/*/app/logs/
    pattern: "*.log"
    recursive: true
```

**macOS:**
```yaml
watch_paths:
  # System logs
  - path: /var/log/
    pattern: "*.log"
    recursive: true

  # Application logs
  - path: ~/Library/Logs/
    pattern: "*.log"
    recursive: true
```

### Recursive vs. Non-Recursive

- **Recursive** (`recursive: true`): Monitors the directory and all subdirectories
- **Non-recursive** (`recursive: false`): Monitors only the specified directory

**Example:**
```yaml
# This watches /var/log/app.log but not /var/log/nginx/access.log
- path: /var/log/
  pattern: "*.log"
  recursive: false

# This watches both /var/log/app.log AND /var/log/nginx/access.log
- path: /var/log/
  pattern: "*.log"
  recursive: true
```

### Disabling Watch Paths

To temporarily disable a watch path without deleting it:

**Via GUI:**
- Uncheck the path in the list
- Click Save

**Via Config File:**
```yaml
watch_paths:
  - path: /var/log/
    pattern: "*.log"
    recursive: true
    enabled: false  # Disabled
```

### Performance Considerations

- **Too many paths**: Each watched directory consumes file handles. Limit to necessary paths.
- **Large directories**: Watching `/` or `C:\` recursively is not recommended
- **Log rotation**: The agent handles log rotation automatically (e.g., `app.log` → `app.log.1`)
- **High-volume logs**: Use batching settings to optimize performance (see config file)

---

## File Integrity Monitoring (FIM)

FIM monitors critical files for unauthorized changes, providing security alerting for your systems.

### What is FIM?

File Integrity Monitoring creates cryptographic hashes (SHA-256) of important files and monitors them for changes. When a file is created, modified, or deleted, LogNog In:

1. Detects the change via file system events
2. Computes the new hash
3. Compares to the baseline hash
4. Sends a FIM event to LogNog with details

**Use cases:**
- Detect malware modifying system binaries
- Monitor configuration file tampering
- Track changes to critical scripts
- Audit file access and modifications

### Enabling FIM

**Via GUI:**
1. Open the configuration window
2. Locate "File Integrity Monitoring (FIM)" section
3. Check "Enable File Integrity Monitoring"
4. Click "Add Path..." to add directories/files to monitor
5. Enter file patterns (e.g., `*.dll`, `*.exe`, `*.conf`)
6. Click Save

**Via Config File:**
```yaml
fim_enabled: true

fim_paths:
  - path: /etc/
    pattern: "*"
    recursive: true
    enabled: true

  - path: /usr/local/bin/
    pattern: "*"
    recursive: false
    enabled: true
```

### Common FIM Monitoring Paths

**Windows:**
```yaml
fim_paths:
  # System DLLs
  - path: C:\Windows\System32\
    pattern: "*.dll"
    recursive: false

  # System executables
  - path: C:\Windows\System32\
    pattern: "*.exe"
    recursive: false

  # Critical system files
  - path: C:\Windows\System32\drivers\
    pattern: "*.sys"
    recursive: true

  # Application binaries
  - path: C:\Program Files\MyApp\
    pattern: "*.exe"
    recursive: true
```

**Linux:**
```yaml
fim_paths:
  # System configuration
  - path: /etc/
    pattern: "*"
    recursive: true

  # System binaries
  - path: /usr/bin/
    pattern: "*"
    recursive: false

  - path: /usr/sbin/
    pattern: "*"
    recursive: false

  # Local binaries
  - path: /usr/local/bin/
    pattern: "*"
    recursive: false

  # SSH configuration
  - path: /root/.ssh/
    pattern: "*"
    recursive: false
```

**macOS:**
```yaml
fim_paths:
  # System binaries
  - path: /usr/bin/
    pattern: "*"
    recursive: false

  # System configuration
  - path: /etc/
    pattern: "*"
    recursive: true

  # Application bundles
  - path: /Applications/
    pattern: "*.app"
    recursive: false
```

### FIM Event Format

When a file changes, the agent sends a FIM event to LogNog:

```json
{
  "timestamp": "2025-12-12T10:30:45.123Z",
  "hostname": "workstation-01",
  "source": "lognog-in",
  "source_type": "fim",
  "event_type": "modified",
  "file_path": "/etc/passwd",
  "previous_hash": "sha256:abc123...",
  "current_hash": "sha256:def456...",
  "file_owner": "root",
  "file_permissions": "0644",
  "metadata": {
    "file_size": 1024,
    "agent_version": "1.0.0"
  }
}
```

**Event types:**
- `created` - New file detected
- `modified` - Existing file changed
- `deleted` - File removed

### Baseline Database

FIM maintains a local SQLite database with hashes of all monitored files:

**Location:**
- Linux/macOS: `~/.local/share/lognog-in/baseline.db`
- Windows: `%LOCALAPPDATA%\MachineKingLabs\lognog-in\baseline.db`

**Initial baseline creation:**
When you first enable FIM or add new paths, the agent scans all matching files and computes SHA-256 hashes. This may take several minutes for large directories.

**Rebuilding baseline:**
```bash
# Delete the baseline database
rm ~/.local/share/lognog-in/baseline.db  # Linux/macOS
del %LOCALAPPDATA%\MachineKingLabs\lognog-in\baseline.db  # Windows

# Restart the agent - it will rebuild the baseline
lognog-in
```

### Performance Considerations

- **Scope carefully**: Don't monitor `/` or `C:\` recursively
- **Use specific patterns**: `*.conf` instead of `*` reduces baseline size
- **Disable recursive for large dirs**: Set `recursive: false` for `/usr/bin`
- **Baseline size**: Each file adds ~100 bytes to the baseline database
- **CPU usage**: Hashing is CPU-intensive; limit monitored files to critical paths

**Example - Good vs. Bad:**

**Bad** (monitors everything, huge baseline):
```yaml
fim_paths:
  - path: /
    pattern: "*"
    recursive: true
```

**Good** (focused on critical files):
```yaml
fim_paths:
  - path: /etc/
    pattern: "*.conf"
    recursive: true

  - path: /usr/bin/
    pattern: "sudo"
    recursive: false
```

---

## Alert Notifications

The LogNog In agent can receive alert notifications from the LogNog server and display them via the system tray.

### How Alerts Work

1. **LogNog Server generates an alert** (e.g., search query detects errors)
2. **Server pushes alert to connected agents** via WebSocket or polling
3. **Agent displays system tray notification** with alert details
4. **User can view alert history** by clicking the tray icon

### Alert Notification Features

- **Visual indicators**: System tray icon badge or color change
- **Native notifications**: OS-level notifications (Windows toast, macOS banner, Linux notification)
- **Sound alerts**: Optional audio notification (configurable)
- **Alert history**: View past alerts in the agent UI

### Configuring Alert Notifications

**Via Config File:**
```yaml
# Alert notification settings
alerts_enabled: true
alert_sound: true
alert_show_notification: true
```

### Alert Types

The agent can receive several types of alerts:

- **Search alerts**: Triggered by saved searches detecting events
- **FIM alerts**: File integrity violations detected by other agents
- **System alerts**: Server health or connectivity issues
- **Custom alerts**: User-defined alerts from the LogNog UI

### Viewing Received Alerts

**Via System Tray:**
1. Click the system tray icon
2. Select "View Alerts" from the menu
3. See list of recent alerts with timestamps and details

**Via Command Line:**
```bash
lognog-in alerts list
```

### Alert Example

```json
{
  "alert_id": "alert_abc123",
  "timestamp": "2025-12-12T10:30:45.123Z",
  "severity": "high",
  "title": "Multiple failed login attempts detected",
  "message": "15 failed SSH login attempts from IP 192.168.1.50",
  "source": "search:failed-logins",
  "action_url": "https://lognog.local/alerts/abc123"
}
```

---

## Viewing Alert History

The agent maintains a local history of received alerts that you can review at any time.

### Via GUI

1. Right-click the system tray icon
2. Select "Alert History" from the menu
3. View list of alerts sorted by timestamp (newest first)
4. Click an alert to see full details
5. Click "Open in LogNog" to view in the web UI

### Via Command Line

```bash
# List recent alerts
lognog-in alerts list

# Show last 50 alerts
lognog-in alerts list --limit 50

# Show alerts from last 24 hours
lognog-in alerts list --since 24h

# Show alerts by severity
lognog-in alerts list --severity high

# Show alert details
lognog-in alerts show alert_abc123
```

### Alert History Storage

Alerts are stored in the local SQLite database:

**Location:**
- Linux/macOS: `~/.local/share/lognog-in/alerts.db`
- Windows: `%LOCALAPPDATA%\MachineKingLabs\lognog-in\alerts.db`

**Retention:**
- Alerts are kept for 30 days by default
- Configurable via `alert_retention_days` in config file

```yaml
# Keep alerts for 90 days
alert_retention_days: 90
```

---

## System Tray Menu

The system tray icon provides quick access to agent features and status information.

### Tray Icon Status Indicators

| Icon | Status | Description |
|------|--------|-------------|
| Green | Connected | Actively shipping logs to server |
| Yellow | Buffering | Server unreachable, buffering locally |
| Red | Error | Configuration error or fatal issue |
| Blue | Paused | Monitoring paused by user |

### Right-Click Menu Options

**Status Section:**
- **Connected to lognog.local** - Current connection status
- **Events queued: 42** - Number of buffered events (if offline)
- **Last ship: 2 seconds ago** - Time since last successful shipment

**Actions:**
- **View Logs** - Opens the agent log file in default text editor
- **Configure** - Opens configuration window (GUI mode) or config file
- **Alert History** - View received alerts
- **Pause Monitoring** - Temporarily stop watching files (toggle)
- **Resume Monitoring** - Restart watching files
- **Test Connection** - Verify server connectivity
- **About** - Version information and credits

**Exit:**
- **Exit** - Gracefully shutdown the agent

### Tooltips

Hover over the tray icon to see a tooltip with quick status:

```
LogNog In
Status: Connected
Events shipped: 1,234
Last ship: 5 seconds ago
```

### Menu Behavior

- **Double-click**: Opens configuration window
- **Single-click** (some platforms): Shows quick status popup
- **Right-click**: Shows full context menu

---

## Troubleshooting

### Connection Issues

#### Agent won't connect to server

**Symptom**: System tray icon is yellow or red, logs show connection errors

**Solutions:**

1. **Verify server URL is correct**
   ```bash
   lognog-in config
   # Check that server_url matches your LogNog server
   ```

2. **Test server connectivity**
   ```bash
   # Ping the server
   curl http://lognog.local:4000/health

   # Expected response: {"status":"ok"}
   ```

3. **Check firewall rules**
   - Ensure port 4000 (or your configured port) is open
   - Allow outbound connections from the agent
   - Check Windows Firewall, iptables, or your router

4. **Verify API key**
   ```bash
   lognog-in test
   # Should show: ✓ Authenticated as: admin
   ```

5. **Check network connectivity**
   ```bash
   # Windows
   Test-NetConnection lognog.local -Port 4000

   # Linux/macOS
   telnet lognog.local 4000
   ```

6. **Docker host connectivity**
   - Mac/Windows: Use `http://host.docker.internal:4000`
   - Linux: Use host IP (e.g., `http://192.168.1.100:4000`)

#### System tray icon is yellow (buffering)

**Symptom**: Agent is buffering events offline

**What this means:**
- Server is unreachable
- Events are being saved to local SQLite buffer
- Agent will automatically reconnect and replay buffered events

**Solutions:**

1. **Check server is running**
   ```bash
   docker ps  # If using Docker
   systemctl status lognog  # If using systemd
   ```

2. **Wait for auto-reconnect**
   - Agent retries with exponential backoff
   - Should reconnect automatically when server is available

3. **Check buffered events**
   ```bash
   lognog-in status
   # Shows: "Events queued: 142"
   ```

4. **Manually test connection**
   ```bash
   lognog-in test
   ```

### Configuration Issues

#### Agent won't start

**Symptom**: Agent exits immediately or fails to start

**Solutions:**

1. **Check configuration file syntax**
   ```bash
   lognog-in config
   # Look for YAML syntax errors
   ```

2. **Validate paths exist**
   ```bash
   # Linux/macOS
   ls -la /var/log/

   # Windows
   dir C:\Logs\
   ```

3. **Enable debug logging**
   ```bash
   lognog-in --debug
   ```

4. **Check agent logs**
   - Linux/macOS: `~/.local/share/lognog-in/logs/agent.log`
   - Windows: `%LOCALAPPDATA%\MachineKingLabs\lognog-in\logs\agent.log`

   ```bash
   # View logs
   tail -f ~/.local/share/lognog-in/logs/agent.log
   ```

5. **Reset configuration**
   ```bash
   # Backup current config
   cp ~/.config/lognog-in/config.yaml ~/.config/lognog-in/config.yaml.bak

   # Reinitialize
   lognog-in init --server http://lognog.local --api-key YOUR_KEY
   ```

#### No logs are being shipped

**Symptom**: Agent is running but no logs appear in LogNog

**Solutions:**

1. **Verify watch paths exist**
   ```bash
   lognog-in status
   # Check "Watch paths" section
   ```

2. **Check file permissions**
   ```bash
   # Ensure agent can read log files
   ls -l /var/log/app.log

   # Add user to log group if needed (Linux)
   sudo usermod -aG adm $USER
   ```

3. **Test with a known file**
   ```bash
   # Add a test watch path
   echo "test message" >> /var/log/test.log

   # Check if event appears in LogNog
   ```

4. **Verify file patterns match**
   ```yaml
   # If pattern is "*.log" but files are "*.txt", they won't match
   watch_paths:
     - path: /var/log/
       pattern: "*.txt"  # Update pattern to match your files
   ```

5. **Check for file locks**
   - Some applications lock log files
   - Agent needs read access, not write access

6. **Review agent logs for errors**
   ```bash
   grep ERROR ~/.local/share/lognog-in/logs/agent.log
   ```

### Performance Issues

#### High memory usage

**Symptom**: Agent using more than 100 MB RAM

**Solutions:**

1. **Check buffer database size**
   ```bash
   # Linux/macOS
   ls -lh ~/.local/share/lognog-in/buffer.db

   # If > 100 MB, too many events are queued
   ```

2. **Reduce batch size**
   ```yaml
   batch_size: 50  # Default: 100
   ```

3. **Increase batch interval** (ship more frequently)
   ```yaml
   batch_interval_seconds: 2.0  # Default: 5.0
   ```

4. **Check for very large log files**
   - Agent may buffer large amounts of data
   - Consider excluding very large files (>1 GB)

5. **Reduce watch paths**
   - Too many watched directories increases memory usage

#### High CPU usage

**Symptom**: Agent using more than 5% CPU consistently

**Solutions:**

1. **Check FIM scope**
   - FIM hashing is CPU-intensive
   - Reduce FIM paths or use specific patterns

   ```yaml
   fim_paths:
     # Instead of this:
     - path: /etc/
       pattern: "*"
       recursive: true

     # Use this:
     - path: /etc/
       pattern: "*.conf"
       recursive: false
   ```

2. **Check for log file churn**
   - Rapidly changing files cause continuous processing
   - Consider excluding high-churn logs

3. **Disable debug logging**
   ```yaml
   debug_logging: false
   ```

### FIM Issues

#### FIM baseline too large

**Symptom**: Baseline creation is slow or database is huge

**Solutions:**

1. **Reduce FIM scope**
   ```yaml
   # Don't monitor entire filesystem
   fim_paths:
     # Bad: Monitors everything
     - path: /
       pattern: "*"
       recursive: true

     # Good: Monitors critical paths only
     - path: /etc/
       pattern: "*.conf"
       recursive: true
   ```

2. **Use specific patterns**
   ```yaml
   # Instead of "*", use specific extensions
   - path: /usr/bin/
     pattern: "sudo"  # Just the sudo binary
     recursive: false
   ```

3. **Disable recursive monitoring**
   ```yaml
   - path: /usr/local/bin/
     pattern: "*"
     recursive: false  # Don't descend into subdirectories
   ```

4. **Rebuild baseline**
   ```bash
   # Delete and recreate
   rm ~/.local/share/lognog-in/baseline.db
   lognog-in
   ```

#### False positive FIM alerts

**Symptom**: FIM alerts for expected file changes

**Solutions:**

1. **Exclude files that change frequently**
   - Don't monitor log files with FIM
   - Exclude cache files, temp files

2. **Whitelist expected changes**
   - Some files change during normal operations (e.g., package managers)
   - Exclude these from FIM monitoring

### Permission Issues

#### Permission denied errors

**Symptom**: Agent can't read log files

**Solutions:**

1. **Add user to log group** (Linux)
   ```bash
   # For /var/log access
   sudo usermod -aG adm $USER

   # Log out and back in for changes to take effect
   ```

2. **Run with elevated privileges** (not recommended)
   ```bash
   # Windows: Run as Administrator
   # Linux: sudo lognog-in (not recommended, use groups instead)
   ```

3. **Use read-only bind mounts** (Docker)
   ```bash
   docker run -v /var/log:/watch:ro machinekinglabs/lognog-in
   ```

4. **Check file ownership**
   ```bash
   ls -l /var/log/app.log
   # Ensure your user has read permissions
   ```

### Docker-Specific Issues

#### Can't connect to host from container

**Symptom**: Container can't reach LogNog server on host

**Solutions:**

1. **Use host network** (Linux)
   ```bash
   docker run --network host machinekinglabs/lognog-in
   ```

2. **Use host.docker.internal** (Mac/Windows)
   ```bash
   docker run -e LOGNOG_SERVER=http://host.docker.internal:4000 \
     machinekinglabs/lognog-in
   ```

3. **Use host IP** (Linux)
   ```bash
   # Find host IP
   ip addr show docker0

   # Use in container
   docker run -e LOGNOG_SERVER=http://172.17.0.1:4000 \
     machinekinglabs/lognog-in
   ```

#### Container can't access mounted volumes

**Symptom**: Permission denied accessing /watch paths

**Solutions:**

1. **Use read-only mounts**
   ```bash
   docker run -v /var/log:/watch:ro machinekinglabs/lognog-in
   ```

2. **Check SELinux** (Red Hat/CentOS)
   ```bash
   # Add :z flag
   docker run -v /var/log:/watch:z,ro machinekinglabs/lognog-in
   ```

### Getting Help

If you're still stuck:

1. **Check agent logs**
   ```bash
   tail -f ~/.local/share/lognog-in/logs/agent.log
   ```

2. **Run with debug mode**
   ```bash
   lognog-in --debug
   ```

3. **Check agent status**
   ```bash
   lognog-in status
   ```

4. **Open an issue**
   - GitHub: https://github.com/machinekinglabs/lognog/issues
   - Include agent version, OS, and relevant log excerpts

---

## Command Line Reference

For advanced users, the agent provides a comprehensive CLI.

### Main Commands

```bash
# Start agent with system tray
lognog-in

# Start in headless mode (daemon)
lognog-in --headless

# Use custom config file
lognog-in --config /path/to/config.yaml

# Enable debug logging
lognog-in --debug

# Quick setup (overrides config file)
lognog-in --server https://lognog.local --api-key lnog_abc123

# Add watch paths on the fly
lognog-in --watch /var/log/*.log --watch /home/user/app/logs/

# Enable FIM on the fly
lognog-in --fim /etc/ --fim /usr/local/bin/

# Show version
lognog-in --version
```

### Subcommands

#### `init` - Initialize configuration

```bash
lognog-in init --server https://lognog.local --api-key lnog_abc123def456
```

Creates a config file with server connection details.

#### `test` - Test server connection

```bash
lognog-in test

# Output:
# Testing connection to https://lognog.local...
# ✓ Server health check passed
# ✓ Authenticated as: admin
# Connection test successful!
```

#### `status` - Show agent status

```bash
lognog-in status

# Output:
# LogNog In Agent Status
# ========================================
# Version: 1.0.0
# Config: ~/.config/lognog-in/config.yaml
# Data: ~/.local/share/lognog-in
# Logs: ~/.local/share/lognog-in/logs
#
# Server: https://lognog.local
# Configured: Yes
# Hostname: workstation-01
#
# Watch paths: 2
#   ✓ /var/log/ (*.log)
#   ✓ /home/user/app/logs/ (*.log)
#
# FIM enabled: Yes
# FIM paths: 1
#   ✓ /etc/ (*)
```

#### `config` - Display configuration

```bash
lognog-in config

# Output:
# # Configuration from: ~/.config/lognog-in/config.yaml
#
# server_url: https://lognog.local
# api_key: lnog_abc123def456...
# hostname: workstation-01
# batch_size: 100
# batch_interval_seconds: 5.0
# ...
```

#### `alerts` - Manage alerts

```bash
# List recent alerts
lognog-in alerts list

# Show last 50 alerts
lognog-in alerts list --limit 50

# Show alerts from last 24 hours
lognog-in alerts list --since 24h

# Show alerts by severity
lognog-in alerts list --severity high

# Show alert details
lognog-in alerts show alert_abc123
```

### Config File Location

The agent stores configuration in platform-specific directories:

| Platform | Location |
|----------|----------|
| **Linux** | `~/.config/lognog-in/config.yaml` |
| **macOS** | `~/Library/Application Support/lognog-in/config.yaml` |
| **Windows** | `%APPDATA%\MachineKingLabs\lognog-in\config.yaml` |

### Data Directories

| Platform | Config | Data | Logs |
|----------|--------|------|------|
| **Linux** | `~/.config/lognog-in/` | `~/.local/share/lognog-in/` | `~/.local/share/lognog-in/logs/` |
| **macOS** | `~/Library/Application Support/lognog-in/` | `~/Library/Application Support/lognog-in/` | `~/Library/Logs/lognog-in/` |
| **Windows** | `%APPDATA%\MachineKingLabs\lognog-in\` | `%LOCALAPPDATA%\MachineKingLabs\lognog-in\` | `%LOCALAPPDATA%\MachineKingLabs\lognog-in\logs\` |

### Full Configuration Example

```yaml
# Server connection
server_url: https://lognog.local:443
api_key: lnog_abc123def456...

# Agent identification
hostname: workstation-01
send_hostname: true

# Log file paths to watch
watch_paths:
  - path: /var/log/
    pattern: "*.log"
    recursive: true
    enabled: true

  - path: /home/user/app/logs/
    pattern: "*.log"
    recursive: true
    enabled: true

# File Integrity Monitoring
fim_enabled: true
fim_paths:
  - path: /etc/
    pattern: "*"
    recursive: true
    enabled: true

  - path: /usr/local/bin/
    pattern: "*"
    recursive: false
    enabled: true

# Batching settings
batch_size: 100                    # Max events per batch
batch_interval_seconds: 5.0        # Max seconds to wait before shipping

# Retry settings
retry_max_attempts: 5              # Max retry attempts for failed shipments
retry_backoff_seconds: 2.0         # Initial backoff (doubles each retry)

# Alert settings
alerts_enabled: true
alert_sound: true
alert_show_notification: true
alert_retention_days: 30

# Behavior
start_on_boot: false               # Auto-start with system
debug_logging: false               # Enable verbose debug logs
```

---

## Additional Resources

- **Documentation**: [docs.lognog.io](https://docs.lognog.io)
- **GitHub Repository**: [github.com/machinekinglabs/lognog](https://github.com/machinekinglabs/lognog)
- **Issues**: [GitHub Issues](https://github.com/machinekinglabs/lognog/issues)
- **Discussions**: [GitHub Discussions](https://github.com/machinekinglabs/lognog/discussions)

---

**Machine King Labs** - Building tools for the self-hosted future.
