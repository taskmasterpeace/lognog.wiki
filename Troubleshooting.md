# Troubleshooting

## Agent Issues

### Agent won't connect

1. **Check server URL** - Make sure it's correct (include port!)
   - ✅ `http://192.168.1.100:4000`
   - ❌ `192.168.1.100`

2. **Check API key** - Get a new one from Settings → API Keys

3. **Check firewall** - Port 4000 must be open

4. **Test manually**:
   ```bash
   curl http://YOUR_SERVER:4000/health
   ```

### Agent not shipping logs

1. **Check watch paths** - Are the paths correct?
2. **Check file patterns** - Is `*.log` matching your files?
3. **View agent logs** - Right-click tray → View Logs

### No alert notifications

1. Make sure agent is connected (green tray icon)
2. Check that alerts are actually triggering on server
3. Verify Windows notifications are enabled

---

## Server Issues

### Docker containers won't start

```bash
# Check logs
docker-compose logs -f

# Restart everything
docker-compose down
docker-compose up -d
```

### ClickHouse out of memory

Increase Docker memory limit or add to docker-compose.yml:
```yaml
services:
  clickhouse:
    deploy:
      resources:
        limits:
          memory: 4G
```

### SQLite database locked

Only one process can write at a time. Make sure you don't have multiple instances running.

---

## Search Issues

### Query returns no results

1. **Check time range** - Are you searching the right period?
2. **Check syntax** - Use the query validator
3. **Try broader search**: `search *`

### Query is slow

1. Add more specific filters
2. Reduce time range
3. Use `limit` command

---

## Alert Issues

### Alerts not firing

1. **Check schedule** - Is cron expression correct?
2. **Check time range** - Is `-5m` appropriate?
3. **Test the query** - Does it return results?
4. **Check throttling** - Is it being suppressed?

### Email alerts not sending

1. Check SMTP configuration
2. Test with a simple email client
3. Check spam folder
4. View API logs for errors

---

## Getting Help

- GitHub Issues: https://github.com/taskmasterpeace/lognog/issues
- Check logs in the `logs/` directory
- Enable debug logging for more detail
