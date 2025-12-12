# LogNog Query Language

> **Your Data, Your Way** - A powerful Splunk-like DSL for log analysis

![Query Interface](images/02-search-query.png)

The LogNog Query Language is a powerful, intuitive Domain Specific Language (DSL) inspired by Splunk. It provides a simple yet expressive syntax for searching, filtering, and analyzing logs in real-time.

---

## Table of Contents

1. [Basic Syntax](#basic-syntax)
2. [Operators](#operators)
3. [Commands Reference](#commands-reference)
   - [search](#search-command)
   - [filter](#filter-command)
   - [stats](#stats-command)
   - [sort](#sort-command)
   - [limit](#limit-command)
   - [table](#table-command)
   - [dedup](#dedup-command)
   - [rename](#rename-command)
4. [Complex Query Examples](#complex-query-examples)
5. [Common Use Cases](#common-use-cases)

---

## Basic Syntax

Every LogNog query follows a simple pipeline structure:

```
search <conditions> | command1 | command2 | command3
```

### Key Concepts

- **Pipeline**: Commands are connected using the pipe operator (`|`)
- **Left-to-right**: Data flows from left to right through each command
- **Filtering**: Start with `search` to filter your logs
- **Transformation**: Use additional commands to transform, aggregate, and format results

### Simple Examples

```bash
# Find all error logs
search severity<=3

# Find logs from a specific host
search host=web-server-01

# Find failed login attempts
search message~"failed password"

# Combine multiple conditions
search host=firewall severity<=4 message~"BLOCK"
```

---

## Operators

LogNog supports a variety of operators for comparing field values.

### Comparison Operators

| Operator | Description | Example | Notes |
|----------|-------------|---------|-------|
| `=` | Equals (exact match) | `hostname=router` | Case-sensitive |
| `!=` | Not equals | `severity!=6` | Negation |
| `>` | Greater than | `severity>4` | Numeric comparison |
| `>=` | Greater or equal | `bytes>=1000` | Numeric comparison |
| `<` | Less than | `severity<3` | Numeric comparison |
| `<=` | Less or equal | `duration<=100` | Numeric comparison |
| `~` | Contains (regex) | `message~"error"` | Case-insensitive by default |
| `!~` | Not contains | `message!~"debug"` | Regex negation |

### Operator Examples

```bash
# Exact match
search hostname=web-server-01

# Numeric comparison
search severity<=3

# Pattern matching (case insensitive)
search message~"failed password"

# Multiple conditions (implicit AND)
search hostname=router severity<=4 app_name=kernel

# Negation
search hostname!=localhost message!~"debug"
```

### Pattern Matching (Regex)

The `~` operator supports regular expressions:

```bash
# Contains "error" anywhere
message~"error"

# Starts with ERROR:
message~"^ERROR:"

# Ends with "failed"
message~"failed$"

# Complex pattern - user login/logout
message~"user=\w+ action=(login|logout)"

# IP address pattern
source_ip~"192\.168\."

# Multiple alternatives (OR logic)
hostname~"^(router|firewall)$"
```

### Boolean Logic

- **AND**: Multiple conditions in `search` are implicitly ANDed
  ```bash
  # This means: hostname=router AND severity<=4
  search hostname=router severity<=4
  ```

- **OR**: Use regex alternation for OR logic
  ```bash
  # hostname is router OR firewall
  search hostname~"^(router|firewall)$"

  # message contains error OR warning
  search message~"(error|warning)"
  ```

---

## Commands Reference

### search Command

The entry point for every query. Filters logs based on field conditions.

**Syntax:**
```
search <field><operator><value> [<field><operator><value>...]
```

**Examples:**
```bash
# Single condition
search hostname=web-server-01

# Multiple conditions (AND)
search hostname=router severity<=4

# Pattern matching
search message~"failed password"

# Mixed conditions
search hostname~"prod" severity<=3 app_name=nginx
```

**Field Aliases:**

LogNog automatically translates common aliases:

| Alias | Actual Field |
|-------|--------------|
| `host` | `hostname` |
| `app` | `app_name` |
| `src` | `source_ip` |
| `dst` | `dest_ip` |
| `srcport` | `source_port` |
| `dstport` | `dest_port` |
| `msg` | `message` |

```bash
# These are equivalent:
search host=router
search hostname=router
```

---

### filter Command

Additional filtering after the initial search. Also aliased as `where`.

**Syntax:**
```
... | filter <conditions>
... | where <conditions>
```

**Examples:**
```bash
# Two-stage filtering
search severity<=4 | filter app_name~"nginx"

# Multiple filters in pipeline
search hostname~"prod" | filter severity<=3 | filter message~"error"

# Filter after aggregation
search * | stats count by hostname | filter count>100
```

---

### stats Command

Aggregate and summarize your data.

**Syntax:**
```
stats <function>(<field>) [<function>(<field>)...] [by <field1> [<field2>...]]
```

**Aggregation Functions:**

| Function | Description | Example |
|----------|-------------|---------|
| `count` | Count all events | `stats count` |
| `count(<field>)` | Count non-null values | `stats count(user)` |
| `sum(<field>)` | Sum numeric values | `stats sum(bytes)` |
| `avg(<field>)` | Average value | `stats avg(duration)` |
| `min(<field>)` | Minimum value | `stats min(severity)` |
| `max(<field>)` | Maximum value | `stats max(response_time)` |
| `dc(<field>)` | Distinct count | `stats dc(source_ip)` |
| `values(<field>)` | List unique values | `stats values(app_name)` |
| `earliest(<field>)` | First value by time | `stats earliest(message)` |
| `latest(<field>)` | Last value by time | `stats latest(status)` |

**Examples:**
```bash
# Simple count
search severity<=3 | stats count

# Count by field
search severity<=4 | stats count by hostname

# Multiple aggregations
search app_name=nginx | stats count sum(bytes) avg(duration) by status

# Multiple group-by fields
search severity<=4 | stats count by hostname app_name

# Distinct count
search message~"login" | stats dc(user) by hostname

# Get all unique values
search hostname=router | stats values(source_ip)
```

**Advanced Stats Examples:**
```bash
# Top talkers by bytes
search * | stats sum(bytes) as total_bytes by source_ip | sort desc total_bytes | limit 10

# Unique users per host
search message~"login" | stats dc(user) as unique_users by hostname | sort desc unique_users
```

---

### sort Command

Order results by field values.

**Syntax:**
```
sort [asc|desc] [<field>]
```

**Examples:**
```bash
# Sort by count descending (default)
search ... | stats count by host | sort desc

# Sort by specific field
search ... | stats count by host | sort desc count

# Sort ascending
search ... | sort asc timestamp

# Sort by field name (ascending by default)
search ... | sort timestamp
```

---

### limit Command

Restrict the number of results returned.

**Syntax:**
```
limit <number>
```

**Examples:**
```bash
# Top 10 results
search severity<=3 | limit 10

# Top 5 hosts by event count
search ... | stats count by host | sort desc | limit 5

# Always limit when exploring
search * | limit 100
```

---

### table Command

Select specific fields for output. Also aliased as `fields`.

**Syntax:**
```
table <field1> [<field2>...]
fields <field1> [<field2>...]
```

**Examples:**
```bash
# Show only specific fields
search severity<=3 | table timestamp hostname message

# With stats
search ... | stats count by hostname app_name | table hostname count

# Show selected fields from raw logs
search message~"error" | table timestamp hostname app_name message | limit 20
```

---

### dedup Command

Remove duplicate events based on field values, keeping only the first occurrence.

**Syntax:**
```
dedup <field1> [<field2>...]
```

**Examples:**
```bash
# One event per hostname
search severity<=3 | dedup hostname

# Unique combinations of multiple fields
search message~"error" | dedup hostname app_name

# Dedup with sort (keeps first occurrence based on sort order)
search ... | sort desc timestamp | dedup source_ip | limit 10

# Most recent error per application
search severity<=3 | sort desc timestamp | dedup app_name | table timestamp app_name message
```

---

### rename Command

Rename fields in the output.

**Syntax:**
```
rename <old_field> as <new_field>
```

**Examples:**
```bash
# Single rename
search ... | rename hostname as host

# Multiple renames
search ... | rename hostname as host app_name as application

# With stats for clearer output
search ... | stats count by hostname | rename hostname as server count as events

# Make output more readable
search ... | stats sum(bytes) as total_bytes by source_ip | rename source_ip as "IP Address" total_bytes as "Total Bytes"
```

---

## Complex Query Examples

### Example 1: Security Investigation

Find failed SSH login attempts from unique IPs in the last hour:

```bash
search message~"failed password" app_name=sshd
| stats count by source_ip
| sort desc count
| limit 20
```

### Example 2: Performance Analysis

Find slowest web requests with response time over 1 second:

```bash
search app_name=nginx duration>1000
| sort desc duration
| table timestamp url duration status_code user
| limit 50
```

### Example 3: Traffic Analysis

Top 10 talkers by bytes transferred:

```bash
search *
| stats sum(bytes) as total_bytes by source_ip
| sort desc total_bytes
| limit 10
| rename source_ip as "Source IP" total_bytes as "Total Bytes"
```

### Example 4: Error Rate by Application

Calculate error rate for each application:

```bash
search *
| stats count as total count(severity<=3) as errors by app_name
| eval error_rate=errors/total*100
| sort desc error_rate
| table app_name total errors error_rate
```

### Example 5: Firewall Analysis

Most blocked connections by destination port:

```bash
search message~"UFW BLOCK"
| stats count by dest_port source_ip
| sort desc count
| table dest_port source_ip count
| limit 20
```

### Example 6: Application Health Dashboard

Events by severity level for a specific application:

```bash
search app_name=nginx
| stats count by severity
| sort severity
| table severity count
```

### Example 7: Brute Force Detection

Detect potential brute force attacks (>10 failures from same IP):

```bash
search message~"authentication failure"
| stats count by source_ip
| filter count>10
| sort desc count
| rename source_ip as "Attacking IP" count as "Failed Attempts"
```

### Example 8: Port Scan Detection

Find IPs scanning multiple ports:

```bash
search action=deny
| stats dc(dest_port) as ports_scanned by source_ip
| filter ports_scanned>20
| sort desc ports_scanned
| table source_ip ports_scanned
```

### Example 9: System Resource Monitoring

Disk and memory related warnings:

```bash
search severity<=4 message~"(disk|memory|swap)"
| sort desc timestamp
| table timestamp hostname app_name message
| limit 100
```

### Example 10: Recent Unique Errors

Get most recent unique error messages:

```bash
search severity<=3
| sort desc timestamp
| dedup message
| table timestamp hostname app_name message
| limit 25
```

---

## Common Use Cases

### Security Monitoring

```bash
# Critical security events
search severity<=2 | stats count

# Auth failures by source IP
search message~"(failed|invalid|denied)" | stats count by source_ip | sort desc | limit 10

# Blocked connections by port
search action=deny | stats count by dest_port | sort desc | limit 10

# Privilege escalation attempts
search message~"sudo" user!=root | table timestamp hostname user message
```

### Application Monitoring

```bash
# Request volume
search app_name=nginx | stats count

# Error rate by status code
search app_name=nginx status_code>=400 | stats count by status_code

# Top endpoints by traffic
search app_name=nginx | stats count by url | sort desc | limit 10

# 5xx errors in detail
search app_name=nginx status_code>=500 | table timestamp url status_code duration | limit 50
```

### Infrastructure Monitoring

```bash
# Hosts reporting logs
search * | stats dc(hostname)

# Log volume by host
search * | stats count by hostname | sort desc | limit 10

# Severity distribution
search * | stats count by severity | sort severity

# Top applications logging
search * | stats count by app_name | sort desc | limit 10
```

### Network Analysis

```bash
# Top talkers
search * | stats sum(bytes) by source_ip | sort desc | limit 10

# Connection tracking
search source_ip=192.168.1.100 | stats count by dest_ip dest_port | sort desc

# DNS queries
search app_name~"named|dnsmasq" message~"query" | stats count by query_domain | sort desc

# Traffic by protocol
search * | stats sum(bytes) by protocol | sort desc
```

### Log Exploration

```bash
# What's logging?
search * | stats count by app_name | sort desc

# Severity breakdown
search * | stats count by severity | sort severity

# Recent errors (any)
search severity<=3 | sort desc timestamp | limit 50

# Unique hostnames
search * | stats dc(hostname) values(hostname)
```

---

## Field Reference

### Core Fields

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | DateTime | Event timestamp |
| `hostname` | String | Source hostname |
| `app_name` | String | Application/service name |
| `message` | String | Log message body |
| `severity` | Integer | Syslog severity (0-7) |
| `facility` | Integer | Syslog facility |
| `index_name` | String | Log index/source |

### Network Fields

| Field | Type | Description |
|-------|------|-------------|
| `source_ip` | String | Source IP address |
| `source_port` | Integer | Source port number |
| `dest_ip` | String | Destination IP address |
| `dest_port` | Integer | Destination port number |
| `protocol` | String | Network protocol (TCP/UDP/etc) |
| `action` | String | Action taken (allow/deny/etc) |

### Application Fields

| Field | Type | Description |
|-------|------|-------------|
| `user` | String | Username |
| `url` | String | Request URL |
| `method` | String | HTTP method (GET/POST/etc) |
| `status_code` | Integer | HTTP status code |
| `bytes` | Integer | Bytes transferred |
| `duration` | Integer | Request duration (ms) |
| `request_id` | String | Request identifier |

### Severity Levels

| Value | Level | Description |
|-------|-------|-------------|
| 0 | Emergency | System unusable |
| 1 | Alert | Immediate action required |
| 2 | Critical | Critical conditions |
| 3 | Error | Error conditions |
| 4 | Warning | Warning conditions |
| 5 | Notice | Normal but significant |
| 6 | Info | Informational messages |
| 7 | Debug | Debug messages |

**Common Severity Filters:**
```bash
# Critical and above (0-2)
search severity<=2

# Warnings and above (0-4)
search severity<=4

# Everything except debug
search severity<=6
```

---

## Best Practices

### Performance Tips

1. **Filter Early**: Put restrictive conditions in `search`
   ```bash
   # Good
   search severity<=3 hostname~"prod"

   # Less optimal
   search * | filter severity<=3 | filter hostname~"prod"
   ```

2. **Use Exact Matches**: Faster than regex when possible
   ```bash
   # Fast
   search hostname=web-server-01

   # Slower
   search hostname~"web-server-01"
   ```

3. **Limit Results**: Always use `limit` for exploration
   ```bash
   search severity<=4 | limit 1000
   ```

4. **Aggregate Instead of Raw**: Use stats to summarize
   ```bash
   # Better
   search severity<=4 | stats count by hostname

   # Avoid returning millions of rows
   search severity<=4
   ```

5. **Narrow Time Ranges**: Use the UI time picker appropriately
   - Last 15 min: Real-time monitoring
   - Last 1 hour: Recent issues
   - Last 24 hours: Standard analysis
   - Last 7 days: Trend analysis

### Query Writing Tips

1. **Start Simple**: Begin with basic search, add complexity incrementally
2. **Test Incrementally**: Add one pipe at a time, verify results
3. **Use Descriptive Renames**: Make output clear with `rename`
4. **Comment Complex Queries**: Add documentation for saved searches
5. **Use Field Aliases**: Shorter queries with `host` vs `hostname`

---

## DSL vs SQL Comparison

For those familiar with SQL:

| DSL | SQL Equivalent |
|-----|----------------|
| `search hostname=router` | `WHERE hostname = 'router'` |
| `search severity<=3` | `WHERE severity <= 3` |
| `search message~"error"` | `WHERE message LIKE '%error%'` |
| `\| stats count by hostname` | `GROUP BY hostname` |
| `\| sort desc count` | `ORDER BY count DESC` |
| `\| limit 10` | `LIMIT 10` |
| `\| table field1 field2` | `SELECT field1, field2` |

**Full Example:**

DSL:
```
search hostname~"web" severity<=4
| stats count by app_name
| sort desc count
| limit 5
```

Equivalent SQL:
```sql
SELECT app_name, count(*) as count
FROM logs
WHERE hostname LIKE '%web%' AND severity <= 4
GROUP BY app_name
ORDER BY count DESC
LIMIT 5
```

---

**Happy Querying!** Start exploring your logs with LogNog's powerful query language.
