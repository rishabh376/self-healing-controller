# Setup - self-healing-controller

Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

1. **Infra first**: `cd terraform && terraform init && terraform apply`
2. `kubectl apply -k k8s/ -n self-healing-controller`
3. `kubectl port-forward svc/self-healing-controller 8080:80 -n self-healing-controller`
4. `curl localhost:8080/healthz`

Env vars: `PORT=8080`, `LOG_LEVEL=info`

AIOps means actionable alerts, correlated incidents, and self-healing automation built around real production signals.
