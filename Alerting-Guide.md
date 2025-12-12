# Alerting Guide

LogNog provides a powerful Splunk-style alerting system that monitors your logs and triggers actions when specified conditions are met. This guide covers everything you need to know about creating, configuring, and managing alerts.

## Overview

Alerts in LogNog work by:
1. Running scheduled searches using the DSL query language
2. Evaluating trigger conditions based on search results
3. Executing one or more actions when conditions are met
4. Recording alert history and managing throttling to prevent alert storms

## Key Concepts

### Alert Components

Every alert consists of:
- **Name & Description**: Identify and describe the alert
- **Search Query**: DSL query that retrieves log data
- **Time Range**: How far back to search (e.g., last 5 minutes)
- **Trigger Condition**: When the alert should fire
- **Schedule**: How often to run the alert (cron expression)
- **Severity Level**: Importance of the alert (info, low, medium, high, critical)
- **Actions**: What to do when triggered (email, webhook, log)
- **Throttling**: Prevent repeated triggers within a time window

## Trigger Types

LogNog supports three types of trigger conditions:

### 1. Number of Results
Triggers based on the count of events returned by the search query.

**Example**: Alert when error count exceeds 100
```
Trigger Type: Number of Results
Condition: greater_than
Threshold: 100
```

### 2. Number of Hosts
Triggers based on the count of unique hosts/sources in the results.

**Example**: Alert when errors appear on more than 5 hosts
```
Trigger Type: Number of Hosts
Condition: greater_than
Threshold: 5
```

### 3. Custom Condition
Triggers whenever any results are found (simple presence check).

**Example**: Alert on any critical system event
```
Trigger Type: Custom (any results)
Search: search severity=0 source="system"
```

## Trigger Conditions

Available conditions for numeric comparisons:

| Condition | Description | Use Case |
|-----------|-------------|----------|
| `greater_than` | Value > threshold | Alert when count exceeds limit |
| `less_than` | Value < threshold | Alert when activity drops below normal |
| `equal_to` | Value = threshold | Alert on exact match |
| `not_equal_to` | Value ≠ threshold | Alert when value differs |
| `drops_by` | Decrease >= threshold | Alert on significant drops (requires baseline) |
| `rises_by` | Increase >= threshold | Alert on significant spikes (requires baseline) |

**Note**: `drops_by` and `rises_by` require a previous value for comparison. On first run, these conditions will not trigger.

## Time Ranges

Specify how far back to search for events:

| Format | Description |
|--------|-------------|
| `-1m` | Last 1 minute |
| `-5m` | Last 5 minutes |
| `-15m` | Last 15 minutes |
| `-1h` | Last 1 hour |
| `-4h` | Last 4 hours |
| `-24h` | Last 24 hours |
| `-7d` | Last 7 days |

## Scheduling (Cron Expressions)

Alerts run on a schedule defined by cron expressions:

| Expression | Description |
|------------|-------------|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `*/15 * * * *` | Every 15 minutes |
| `0 * * * *` | Every hour (on the hour) |
| `0 */6 * * *` | Every 6 hours |
| `0 0 * * *` | Daily at midnight |
| `0 9 * * 1-5` | Weekdays at 9 AM |

**Format**: `minute hour day_of_month month day_of_week`

## Severity Levels

Classify alerts by importance:

| Severity | Icon | Color | Use Case |
|----------|------|-------|----------|
| **Info** | ℹ️ | Blue | Informational events, system status |
| **Low** | ◯ | Gray | Minor issues, non-urgent warnings |
| **Medium** | ⚠️ | Yellow | Notable issues requiring attention |
| **High** | ⚠️ | Orange | Serious problems needing prompt response |
| **Critical** | ⚡ | Red | Service outages, security breaches |

## Actions

When an alert triggers, it can execute multiple actions:

### Email Action

Send email notifications with alert details.

**Configuration**:
```json
{
  "type": "email",
  "config": {
    "to": "admin@example.com",
    "subject": "[LogNog Alert] High Error Rate - CRITICAL",
    "body": "Custom email body with alert details..."
  }
}
```

**Environment Variables** (required for email):
```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=true
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=lognog@yourdomain.com
```

**Default Email Template**:
- Alert name and severity
- Timestamp
- Result count
- Search query
- Sample results (up to 5 events)

### Webhook Action

Send HTTP requests to external services (Slack, PagerDuty, custom APIs).

**Configuration**:
```json
{
  "type": "webhook",
  "config": {
    "url": "https://hooks.slack.com/services/YOUR/WEBHOOK/URL",
    "method": "POST",
    "headers": {
      "Authorization": "Bearer token123"
    },
    "payload": "{\"text\": \"Alert: {{alert_name}} - {{result_count}} events\"}"
  }
}
```

**Template Variables** (available in payload):
- `{{alert_name}}` - Alert name
- `{{alert_severity}}` - Severity level
- `{{result_count}}` - Number of results
- `{{timestamp}}` - Current timestamp (ISO 8601)
- `{{search_query}}` - The DSL query
- `{{sample_results}}` - JSON array of sample events

**Default Payload Structure**:
```json
{
  "alert": {
    "id": "alert-uuid",
    "name": "High Error Rate",
    "severity": "critical",
    "search_query": "search severity<=3 | stats count"
  },
  "trigger": {
    "timestamp": "2025-12-12T10:30:00.000Z",
    "result_count": 150
  },
  "sample_results": [...]
}
```

### Log Action

Write alert details to console/logs (useful for debugging or integration with log aggregators).

**Configuration**:
```json
{
  "type": "log",
  "config": {}
}
```

**Output Format**:
```
[2025-12-12T10:30:00.000Z] ALERT: High Error Rate (critical) - 150 results
```

## Throttling

Prevent alert storms by suppressing repeated triggers within a time window.

**How it Works**:
1. Alert triggers and executes actions
2. Throttle window starts (e.g., 300 seconds)
3. If alert would trigger again within this window, it's suppressed
4. Alert history shows throttled events
5. After window expires, alert can trigger again

**Configuration**:
```
Enable Throttling: Yes
Suppress for: 300 seconds (5 minutes)
```

**Use Cases**:
- Prevent email flooding during prolonged outages
- Avoid webhook rate limits
- Reduce notification fatigue
- Allow time for incident response

**Best Practices**:
- Set throttle window > schedule interval
- For critical alerts, use shorter windows (1-5 minutes)
- For informational alerts, use longer windows (30-60 minutes)
- Consider different throttle settings for different action types

## Example Alert Configurations

### 1. High Error Rate Alert

**Scenario**: Alert when error logs exceed 100 events in 5 minutes

```
Name: High Error Rate
Description: Triggers when error count spikes
Search Query: search severity<=3
Time Range: -5m
Trigger Type: Number of Results
Condition: greater_than
Threshold: 100
Schedule: */5 * * * * (every 5 minutes)
Severity: high
Throttle: Enabled (300 seconds)
Actions:
  - Email to: ops@example.com
  - Webhook to: https://hooks.slack.com/...
```

### 2. Failed Login Attempts

**Scenario**: Alert on any failed SSH login attempts

```
Name: Failed SSH Logins
Description: Detects authentication failures
Search Query: search app_name="sshd" message~"Failed password"
Time Range: -1m
Trigger Type: Custom (any results)
Schedule: * * * * * (every minute)
Severity: medium
Throttle: Enabled (60 seconds)
Actions:
  - Log
  - Email to: security@example.com
```

### 3. Multi-Host Outage

**Scenario**: Alert when errors appear on multiple hosts simultaneously

```
Name: Multi-Host Outage
Description: Detects widespread issues
Search Query: search severity<=3 | dedup hostname
Time Range: -15m
Trigger Type: Number of Hosts
Condition: greater_than
Threshold: 5
Schedule: */5 * * * * (every 5 minutes)
Severity: critical
Throttle: Enabled (600 seconds)
Actions:
  - Email to: oncall@example.com
  - Webhook to: PagerDuty endpoint
```

### 4. Low Activity Warning

**Scenario**: Alert when log volume drops (potential ingestion issue)

```
Name: Low Log Volume
Description: Detects potential ingestion problems
Search Query: search *
Time Range: -5m
Trigger Type: Number of Results
Condition: less_than
Threshold: 10
Schedule: */5 * * * * (every 5 minutes)
Severity: medium
Throttle: Enabled (1800 seconds / 30 minutes)
Actions:
  - Email to: platform@example.com
```

### 5. Application-Specific Error

**Scenario**: Alert on specific application errors

```
Name: Payment Service Errors
Description: Critical payment processing failures
Search Query: search app_name="payment-service" severity=0 message~"transaction failed"
Time Range: -1m
Trigger Type: Custom (any results)
Schedule: * * * * * (every minute)
Severity: critical
Throttle: Enabled (180 seconds)
Actions:
  - Email to: payments-team@example.com
  - Webhook to: https://api.pagerduty.com/...
  - Log
```

### 6. Daily Summary

**Scenario**: Daily report of warning+ events

```
Name: Daily Warning Summary
Description: Summary of all warnings and errors
Search Query: search severity<=4 | stats count by app_name, severity
Time Range: -24h
Trigger Type: Custom (any results)
Schedule: 0 9 * * * (daily at 9 AM)
Severity: info
Throttle: Disabled
Actions:
  - Email to: team@example.com
```

## Testing Alerts Before Saving

Always test your alerts before deploying to ensure they work as expected.

**Test Process**:
1. Configure alert settings (query, trigger, time range)
2. Click "Test Alert" button
3. Review test results:
   - Would the alert trigger? (Yes/No)
   - How many results were found?
   - Sample results preview
4. Adjust configuration if needed
5. Test again until satisfied
6. Save alert

**Test Output Example**:
```
✅ Alert Would Not Trigger
23 results found. Would not trigger (threshold is 100)

Sample Results:
- 2025-12-12T10:25:30Z | router | Warning: High CPU usage
- 2025-12-12T10:24:15Z | firewall | Notice: Connection blocked
- ...
```

**Testing Best Practices**:
- Test with realistic time ranges
- Verify your DSL query returns expected results
- Check that trigger thresholds are appropriate
- Test webhook URLs with test endpoints first
- Use test email addresses during setup

## Alert History

LogNog maintains a complete history of all alert triggers:

**Recorded Information**:
- Trigger timestamp
- Result count at time of trigger
- Severity level
- Actions executed (success/failure)
- Sample results (up to 5 events)
- Throttled triggers

**Viewing History**:
1. Click "Alert History" button
2. Filter by specific alert (optional)
3. Review trigger events chronologically
4. Check action execution status
5. Analyze patterns and trends

**History Retention**:
Alert history is stored in SQLite and persists indefinitely. Consider periodic cleanup for long-running systems.

## Alert Management

### Enabling/Disabling Alerts

Toggle alerts without deleting configuration:
- Click the pause/play icon next to alert
- Disabled alerts don't run on schedule
- Useful for maintenance windows or testing

### Manual Trigger ("Run Now")

Force immediate alert evaluation:
- Click "Run Now" button (play icon)
- Bypasses schedule
- Useful for testing after configuration changes
- Still respects throttling rules

### Editing Alerts

Modify existing alerts:
1. Click settings icon on alert card
2. Update configuration
3. Test changes
4. Save

**Note**: Editing resets last_triggered timestamp if you change the trigger condition.

### Deleting Alerts

Remove alerts permanently:
1. Click delete icon (trash)
2. Confirm deletion
3. Alert and history are removed

**Warning**: This action cannot be undone. Consider disabling instead if you might need to re-enable later.

## Agent Notifications (System Tray)

When alerts trigger, LogNog can push notifications to the system tray via the desktop agent.

**Notification Details**:
- Alert name
- Severity level (color-coded)
- Result count
- Query snippet
- Auto-expires after 24 hours

**Requirements**:
- LogNog Desktop Agent installed and running
- Agent polling API for notifications

## Advanced Configuration

### DSL Query Tips

**Use pipes for precise filtering**:
```
search severity<=3
  | filter app_name~"payment|billing"
  | dedup hostname
  | stats count by hostname
```

**Time-based aggregations**:
```
search error
  | stats count by toStartOfHour(timestamp)
```

**Field extraction**:
```
search message~"user=(\w+)"
  | table timestamp, hostname, extracted_user
```

### Complex Trigger Logic

For advanced scenarios, use `custom_condition` with DSL aggregations:

**Example**: Alert when average response time > 500ms
```
Search: search api_name="orders" | stats avg(response_time_ms) as avg_response
Trigger: Custom (any results where avg > 500)
```

**Note**: With `custom_condition`, the alert triggers if ANY results are returned. Use filters in your DSL to implement the logic.

### Multiple Actions with Different Throttles

Currently, LogNog applies one throttle window to all actions. For different throttle behaviors:

**Workaround**: Create separate alerts with same query but different:
- Throttle windows
- Action configurations
- Severity levels (for filtering)

### Webhook Integration Examples

**Slack**:
```json
{
  "type": "webhook",
  "config": {
    "url": "https://hooks.slack.com/services/YOUR/WEBHOOK/URL",
    "method": "POST",
    "payload": "{\"text\": \"⚠️ *{{alert_name}}*\\nSeverity: {{alert_severity}}\\nResults: {{result_count}}\"}"
  }
}
```

**PagerDuty**:
```json
{
  "type": "webhook",
  "config": {
    "url": "https://events.pagerduty.com/v2/enqueue",
    "method": "POST",
    "headers": {
      "Authorization": "Token token=YOUR_INTEGRATION_KEY"
    },
    "payload": "{\"routing_key\":\"YOUR_KEY\",\"event_action\":\"trigger\",\"payload\":{\"summary\":\"{{alert_name}}\",\"severity\":\"{{alert_severity}}\",\"source\":\"LogNog\"}}"
  }
}
```

**Discord**:
```json
{
  "type": "webhook",
  "config": {
    "url": "https://discord.com/api/webhooks/YOUR/WEBHOOK",
    "method": "POST",
    "payload": "{\"content\": \"🚨 Alert: {{alert_name}}\\nSeverity: {{alert_severity}}\\nCount: {{result_count}}\"}"
  }
}
```

## Troubleshooting

### Alert Not Triggering

**Check**:
1. Alert is enabled (green checkmark icon)
2. Schedule is correct (cron expression)
3. Last run timestamp is updating
4. Test alert shows expected results
5. Trigger threshold is set correctly
6. Time range captures relevant events

**Debug**:
- Click "Run Now" to test immediately
- Review alert history for throttled triggers
- Check DSL query in Search page
- Verify log data exists in time range

### Email Not Sending

**Check**:
1. SMTP environment variables are set correctly
2. SMTP credentials are valid
3. Firewall/network allows SMTP port
4. Email address in "to" field is correct
5. Check API logs for SMTP errors

**Test SMTP**:
```bash
# From API container
npm run check-smtp
```

### Webhook Failing

**Check**:
1. URL is accessible from LogNog server
2. Endpoint accepts HTTP method (POST/GET/PUT)
3. Headers include required authentication
4. Payload format matches API requirements
5. Check alert history for error messages

**Debug**:
```bash
# Test webhook manually
curl -X POST https://your-webhook-url \
  -H "Content-Type: application/json" \
  -d '{"test": "message"}'
```

### Throttling Too Aggressive

**Symptoms**:
- Important alerts not firing
- History shows many throttled events
- Users miss critical notifications

**Solution**:
- Reduce throttle window (e.g., 300s → 60s)
- Create separate alerts for critical vs. warning events
- Use different throttle settings per severity

### Alert History Growing Too Large

**Symptoms**:
- SQLite database size increasing
- Alert history page slow to load
- Disk space concerns

**Solution**:
```sql
-- Manually clean old history (90+ days)
DELETE FROM alert_history
WHERE triggered_at < datetime('now', '-90 days');

-- Vacuum to reclaim space
VACUUM;
```

**Future**: Consider implementing automatic history rotation/archival.

## Best Practices

### Alert Design

1. **Start Simple**: Begin with basic alerts, add complexity as needed
2. **Test Thoroughly**: Always test before deploying to production
3. **Use Descriptive Names**: Make alert purpose clear from name
4. **Document in Description**: Explain why alert exists and who to notify
5. **Set Appropriate Severity**: Match severity to actual impact

### Query Optimization

1. **Be Specific**: Filter early in the query pipeline
2. **Use Indexes**: Leverage ClickHouse ordering (timestamp, hostname, app_name)
3. **Avoid Wildcards**: Prefer exact matches over regex when possible
4. **Limit Aggregations**: Stats operations can be expensive on large datasets
5. **Test Time Ranges**: Ensure time range matches schedule frequency

### Schedule Selection

1. **Match Frequency to Urgency**: Critical alerts every 1-5 minutes, info alerts hourly/daily
2. **Align with Time Range**: Schedule frequency ≤ time range (e.g., every 5 min with -5m range)
3. **Consider Load**: Too many frequent alerts can overwhelm ClickHouse
4. **Stagger Schedules**: Avoid all alerts running at same time (e.g., top of hour)

### Action Configuration

1. **Multiple Channels**: Use both email and webhook for critical alerts
2. **Actionable Notifications**: Include context for rapid response
3. **Routing**: Send to appropriate teams based on severity/source
4. **Test Recipients**: Use test addresses during setup
5. **Rate Limits**: Be aware of external service limits (Slack, PagerDuty, etc.)

### Throttling Strategy

1. **Always Enable for High-Frequency Alerts**: Prevent notification storms
2. **Match to MTTR**: Throttle window should allow time for response
3. **Balance Awareness vs. Noise**: Long windows may hide ongoing issues
4. **Different Settings per Severity**: Longer throttles for low severity
5. **Review Regularly**: Adjust based on false positive rates

### Operational Excellence

1. **Regular Reviews**: Audit alerts monthly for relevance
2. **Track False Positives**: Disable or tune noisy alerts
3. **Document On-Call Procedures**: Link alerts to runbooks
4. **Monitor Alert Health**: Track trigger rates and action success
5. **Version Control**: Export/backup alert configurations
6. **Capacity Planning**: Monitor alert evaluation performance

## Future Enhancements

Planned improvements to the alerting system:

- [ ] Alert templates/presets for common scenarios
- [ ] Alert dependencies (don't trigger if parent alert is active)
- [ ] Custom throttle windows per action type
- [ ] Alert acknowledgement workflow
- [ ] Machine learning-based anomaly detection
- [ ] Alert analytics dashboard
- [ ] Scheduled maintenance windows
- [ ] Alert configuration export/import
- [ ] Team/user-based alert ownership
- [ ] Mobile app push notifications

## Related Documentation

- [DSL Query Language Guide](./DSL-Guide.md) - Learn the query syntax used in alerts
- [Search Page Guide](./Search-Guide.md) - Test queries before creating alerts
- [Architecture Overview](./Architecture.md) - Understand alert evaluation flow
- [API Reference](./API-Reference.md) - Alert management API endpoints

## Support

For issues, questions, or feature requests:
- GitHub Issues: [spunk/issues](https://github.com/yourusername/spunk/issues)
- Documentation: [spunk.wiki](https://github.com/yourusername/spunk/wiki)

---

*Last Updated: 2025-12-12*
*LogNog Version: 1.0.0*
