# Dashboards

Build custom visualizations to monitor your infrastructure.

![Dashboards](images/03-dashboards.png)

---

## Creating a Dashboard

1. Navigate to **Dashboards** page
2. Click **New Dashboard**
3. Enter a name and description
4. Click **Create**

---

## Adding Panels

1. Open your dashboard
2. Click **Add Panel**
3. Configure:
   - **Title**: Panel name
   - **Query**: LogNog DSL query
   - **Visualization**: Chart type
4. Click **Save**

---

## Visualization Types

| Type | Best For | Example Query |
|------|----------|---------------|
| **Table** | Raw data, lists | `search * \| limit 100` |
| **Time Series** | Trends over time | `search * \| stats count by timestamp` |
| **Bar Chart** | Comparisons | `search * \| stats count by hostname` |
| **Pie Chart** | Proportions | `search * \| stats count by severity` |
| **Stat Card** | Single metrics | `search * \| stats count` |
| **Gauge** | Thresholds | `search severity<=3 \| stats count` |

---

## Example Dashboard: Security Overview

### Panel 1: Error Count (Stat Card)
```
search severity<=3 | stats count
```

### Panel 2: Errors by Host (Bar Chart)
```
search severity<=3 | stats count by hostname | sort desc | limit 10
```

### Panel 3: Login Failures (Table)
```
search message~"failed" message~"login" | table timestamp hostname message
```

### Panel 4: Events Over Time (Time Series)
```
search * | stats count by timestamp
```

---

## Dashboard Tips

- **Refresh**: Dashboards auto-refresh every 30 seconds
- **Time Range**: Use the time picker to adjust the window
- **Drag & Drop**: Rearrange panels by dragging
- **Resize**: Drag panel corners to resize

---

## Sharing Dashboards

Dashboards are stored in the database and available to all authenticated users. Dashboard sharing via URL is on the [Roadmap](Roadmap).
