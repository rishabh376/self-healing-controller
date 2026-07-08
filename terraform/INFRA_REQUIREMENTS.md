# Infrastructure Requirements - self-healing-controller

**Use Case:** Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

## Compute
- Kubernetes cluster (K3s / EKS / AKS / GKE)
- Minimum nodes: 1 x 2vCPU / 4GB
- CPU per pod: 100m request / 500m limit
- Memory per pod: 128Mi request / 512Mi limit
- Replicas: 2-10 (HPA)

## Storage
- Model cache: 1GB
- Logs: Loki

## Network
- Ingress controller (nginx / traefik)
- Service type: ClusterIP
- TLS: cert-manager recommended

## Dependencies
- OpenTelemetry Collector
- Loki
- Prometheus

## Free Tier Options
- Oracle Cloud Always Free: 4 ARM OCPUs, 24GB RAM - FREE
- Fly.io: 3 shared VMs - FREE
- Render/Railway: $5 free credit

## Cost Estimate
**$0/month** on Oracle Always Free / Fly.io

## Setup Steps
1. `terraform init`
2. `terraform plan -out=tfplan`
3. `terraform apply tfplan`
4. `kubectl get pods -n self-healing-controller`
5. `kubectl port-forward svc/self-healing-controller 8080:80 -n self-healing-controller`

## Scaling
HPA configured: 70% CPU target, 2-10 pods

## Disaster Recovery
RTO 15m, RPO 1h. Backup with Velero.
