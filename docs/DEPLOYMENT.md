# Deployment - self-healing-controller

**Use case:** Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

## Infra requirements
→ `terraform/INFRA_REQUIREMENTS.md` - CPU/RAM/storage/network/cost breakdown

## GitOps
Flux watches `main` and reconciles changes automatically.

## Rollback
```
./scripts/rollback.sh
kubectl rollout undo deploy/self-healing-controller -n self-healing-controller
```
Usually < 30 sec.

## Cost
Neon - $0/mo

We protect the observability pipeline and limit noisy automation so the system helps instead of distracting.
