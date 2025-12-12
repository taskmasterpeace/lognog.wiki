# Roadmap

This page outlines LogNog's development progress and future plans. LogNog is actively developed with a focus on providing enterprise-grade log management for homelabs and small businesses.

---

## Completed Features (v1.0)

### Dashboard & Visualization
- **Custom Dashboards with Drag-and-Drop**  
  Create personalized dashboards with an intuitive drag-and-drop interface. Arrange panels, resize widgets, and build custom views tailored to your monitoring needs.

- **Report Generation & Email Scheduling**  
  Generate PDF reports on-demand or schedule them for automatic delivery. Perfect for weekly summaries, compliance reports, or executive dashboards.

### Security & Authentication
- **User Authentication & API Keys**  
  Secure access control with username/password authentication. Generate API keys for programmatic access and automation workflows.

- **File Integrity Monitoring (FIM)**  
  Monitor critical files and directories for unauthorized changes. Detect tampering, configuration drift, and security incidents in real-time.

### Agent & Data Collection
- **LogNog In Agent (Windows) with GUI**  
  Native Windows agent with a system tray GUI. Configure log sources, view agent status, and receive notifications without touching config files.

- **Agent Alert Notifications**  
  Push critical alerts directly to the system tray. Get immediate visibility into issues without opening the web interface.

- **OpenTelemetry (OTLP) Ingestion**  
  Full support for OpenTelemetry Protocol (OTLP) for logs, metrics, and traces. Integrate seamlessly with modern observability stacks.

### Storage & Flexibility
- **LogNog Lite (SQLite Backend)**  
  Lightweight deployment option using SQLite instead of ClickHouse. Perfect for single-server installations, edge devices, or low-volume environments.

### Alerting & Monitoring
- **Splunk-Style Alerting**  
  Comprehensive alerting engine with threshold-based triggers, scheduled searches, and real-time monitoring. Send notifications via email or webhooks.

- **SSE Live Tail (Real-Time Streaming)**  
  Stream logs in real-time using Server-Sent Events (SSE). Watch logs flow in as they arrive, perfect for debugging and incident response.

---

## Coming Soon

### Platform Expansion
- **macOS/Linux Agent Packages**  
  Native agents for macOS and Linux with the same GUI experience as Windows. Support for `.deb`, `.rpm`, and universal binaries.

- **Kubernetes Deployment (Helm Charts)**  
  Production-ready Helm charts for deploying LogNog on Kubernetes. Includes StatefulSets, persistent volumes, and auto-scaling configurations.

### Enterprise Features
- **Role-Based Access Control (RBAC)**  
  Fine-grained permissions for users and groups. Control access to dashboards, searches, indexes, and administrative functions.

- **LDAP/Active Directory Integration**  
  Centralized authentication using your existing directory services. Support for group mapping and SSO workflows.

### Collaboration & Sharing
- **Log Forwarding Between LogNog Instances**  
  Forward logs from edge LogNog instances to a central deployment. Build distributed logging architectures across multiple sites.

- **Saved Search Sharing**  
  Share saved searches and alerts with other users. Export/import searches as JSON for reuse across environments.

- **Dashboard Templates**  
  Pre-built dashboard templates for common use cases (firewall logs, web servers, databases, etc.). Import and customize to get started quickly.

### Visualization Enhancements
- **More Visualization Types**  
  Additional chart types including heatmaps, sankey diagrams, treemaps, and geographic maps. Enhanced support for time-series analysis.

---

## Future Ideas

### Advanced Analytics
- **Machine Learning Anomaly Detection**  
  Automatic detection of unusual patterns in log data using ML models. Identify security threats, performance issues, and operational anomalies.

- **Correlation Rules**  
  Define multi-event correlation rules to detect complex attack patterns and business logic violations. Think SIEM-style correlation for homelabs.

### Compliance & Reporting
- **Compliance Reporting (PCI, HIPAA, SOC 2)**  
  Pre-built compliance dashboards and reports for industry standards. Track audit trails, access logs, and configuration changes.

### Integrations
- **Slack/Teams Integration**  
  Send alerts and reports directly to Slack or Microsoft Teams channels. Run searches and view dashboards without leaving your collaboration tools.

- **Mobile App**  
  Native iOS/Android app for viewing dashboards, running searches, and acknowledging alerts on the go.

---

## Versioning & Releases

LogNog follows semantic versioning (`MAJOR.MINOR.PATCH`):
- **v1.0**: Current stable release with all completed features
- **v1.1-v1.x**: Coming Soon features (incremental releases)
- **v2.0+**: Major architectural changes or breaking updates

Release notes and upgrade guides are published with each version on the [Releases](https://github.com/your-repo/lognon/releases) page.

---

## Contributing

Want to influence the roadmap? We welcome:
- **Feature requests**: Open an issue with the `enhancement` label
- **Pull requests**: Contribute code for upcoming features
- **Feedback**: Share your use cases and pain points

Join the discussion on [GitHub Discussions](https://github.com/your-repo/lognon/discussions) or our community Discord.

---

**Last Updated**: December 2025  
**Current Version**: v1.0
