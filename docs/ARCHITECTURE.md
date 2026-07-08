# Architecture - self-healing-controller

> Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

**Pain:** production pain - architect pick  
**Success metric:** TBD

## Decision log

We chose K8s + python because the team already runs 40 services on K8s. Serverless would be cheaper at low scale but vendor lock-in wasn't worth it for this.

We also prioritized We protect the observability pipeline and limit noisy automation so the system helps instead of distracting. and AIOps means actionable alerts, correlated incidents, and self-healing automation built around real production signals. so the architecture is built around real operational signal, not just feature scope.

See `docs/architecture/ADR-001-runtime-choice.md`

## Components

- python service, Prometheus metrics, /healthz /readyz
- Docker distroless, non-root
- K8s Deployment + HPA 2-10, 70% CPU
- GitOps (FluxCD)
- Prometheus + Grafana

## Trade-offs

| Choice | Why | Cost |
|---|---|---|
| K8s over serverless | team expertise, portability | more YAML |
| Prometheus self-hosted | $0 vs $800/mo Datadog | we run it |
| RollingUpdate vs Canary | simpler for v0.1, canary in v0.2 | faster ship |

## Data flow

```
Client -> Ingress -> Service -> Pod
Pod -> /metrics -> Prometheus -> Alertmanager -> Slack
Logs -> stdout -> Loki
```

## Scaling

HPA 2-10 pods. Stateless. 50m/64Mi request.

## Why not...

- **Serverless?** Cold start would kill our p95. Also, team knows K8s.
- **Managed Prometheus?** $400/mo. We run kube-prometheus for $0.
