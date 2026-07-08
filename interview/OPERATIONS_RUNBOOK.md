# Operations Runbook - self-healing-controller

Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

**On-call? Read this first.**

## Deploy
```
kubectl apply -k k8s/ -n self-healing-controller
kubectl rollout status deploy/self-healing-controller -n self-healing-controller
```

## Rollback (when things go red)
```
./scripts/rollback.sh
# usually < 30sec
```

## Scale up NOW
```
kubectl scale deploy/self-healing-controller --replicas=10 -n self-healing-controller
```

## Logs
```
kubectl logs -l app=self-healing-controller -n self-healing-controller -f --tail=200
```

## Crashloop?
```
kubectl describe pod -l app=self-healing-controller -n self-healing-controller
kubectl logs <pod> --previous -n self-healing-controller
```
90% of the time: missing env var in ConfigMap.

## Metrics
`curl localhost:8080/metrics` or Grafana dashboard in `monitoring/`

## DR / Failover
See `docs/DISASTER_RECOVERY.md` - RTO 15m

We actually tested this. 11 min.
