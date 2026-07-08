# Monitoring - self-healing-controller

- Prometheus scrapes `/metrics` every 15s
- Grafana dashboard: `monitoring/grafana-dashboard.json`
- Alerts include high error rate, crash loops, and latency spikes.

SLO: 99.9% availability, p95 < 250ms
Error budget: 43m/month

AIOps means actionable alerts, correlated incidents, and self-healing automation built around real production signals.
