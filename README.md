# Monitoring Stack: Prometheus + Grafana

A ready-to-run monitoring stack for IT infrastructure, running in Docker. Collects system metrics and visualizes them in real time.

This project was built to practice DevOps monitoring workflows in a containerized environment.

## Quick start

Deployment is automated — no manual configuration needed.

**Windows:**
Run `setup.bat`. It creates the required directories and starts all containers.

**Linux / macOS:**
```bash
chmod +x setup.sh
./setup.sh
```

**Stack components**

- Prometheus: system for collecting and storing time-series metrics.
- Grafana: platform for data visualization and dashboards.
- Node Exporter: agent for collecting hardware metrics (CPU, RAM, disk, network).

**Access the services**

After a successful start, go to:
- Grafana: http://localhost:3000 (login/password: admin / admin — change on first login)
- Prometheus: http://localhost:9090

**Configure monitoring**

In Grafana, go to Data Sources → Add data source → Prometheus.
Set the URL to: http://prometheus:9090.
Import the ready-made dashboard with ID 1860 (Node Exporter Full).
