# Monitoring Stack

A production-ready centralized monitoring infrastructure using open-source tools, deployable via Docker Compose.

## Architecture

```
Prometheus (metrics) ──┐
                       ├── Grafana (visualization)
Loki (logs) ──────────┘
    ▲
    │ (Promtail agents on each node)
    │
Node 1 │ Node 2 │ ... │ Node N
```

## Components

| Service | Role | Port |
|---------|------|------|
| Grafana | Unified dashboard | 3000 |
| Prometheus | Metric collection & alerting | 9090 |
| Loki | Log aggregation | 3100 |
| Alertmanager | Alert routing | 9093 |
| Node Exporter | Host metrics (per node) | 9100 |
| Promtail | Log shipping (per node) | 9080 |

## Usage

```bash
docker compose up -d
```
