# FAQ - self-healing-controller

**Q: What problem does this actually solve?**
A: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.

Pain point: production pain - architect pick

**Q: Free to run?**
A: Yep. Neon - $0/mo. See `terraform/INFRA_REQUIREMENTS.md`

**Q: Production ready?**
A: Yes - SLOs, security hardening, DR runbook, Helm, Terraform, monitoring.

**Q: Stack?**
A: Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus

**Q: What infra do I need?**
A: `terraform/INFRA_REQUIREMENTS.md` has the full breakdown - CPU/RAM/storage/network/cost.
