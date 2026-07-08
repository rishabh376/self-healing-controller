# self-healing-controller

> Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

**Domain:** aiops | **Complexity:** intermediate | **Stack:** Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus

| | |
|---|---|
| Use case | Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week. |
| Pain point | production pain - architect pick |
| Success metric | TBD |
| Cost | $0/mo on Neon |

## Why this exists

production pain - architect pick. Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

> This tool reduces alert fatigue and helps ops teams find root cause faster with automated analysis.

## Quick start

```bash
docker build -t self-healing-controller:local .
docker run -p 8080:8080 self-healing-controller:local
curl http://localhost:8080/healthz
```


## Infrastructure

Full spec: `terraform/INFRA_REQUIREMENTS.md`

TL;DR: K8s cluster, 2-10 pods HPA, $0 on Neon

## Docs

- `docs/ARCHITECTURE.md` - components, tradeoffs
- `docs/DESIGN_DISCUSSION.md` - how we decided to build this
- `docs/DEPLOYMENT.md` - GitOps, rollback
- `docs/SECURITY.md` - threat model
- `docs/TROUBLESHOOTING.md` - 3am runbook
- `terraform/INFRA_REQUIREMENTS.md` - **infra: CPU/RAM/storage/cost**

Interview prep: `interview/`
