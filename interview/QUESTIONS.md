# Interview Questions - self-healing-controller

**Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.**

Pain: production pain - architect pick
Metric: TBD


## Beginner

**Q1:** What problem does self-healing-controller solve for this project?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For alert correlation, the goal is to group symptoms into one incident instead of paging repeatedly. I would call it successful when we can show TBD with clear logs and metrics.

**Q2:** Which two health endpoints would you explain first, and why?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For anomaly detection, the goal is to spot unusual logs or metrics before users complain. I would call it successful when we can show TBD with clear logs and metrics.

**Q3:** How would you describe root-cause ranking in this project to a new teammate?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For root-cause ranking, the goal is to connect deploys, traces, logs, and metrics into a likely cause. I would call it successful when we can show TBD with clear logs and metrics.

**Q4:** What metric proves the project is working?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For self-healing, the goal is to automate low-risk remediation with clear guardrails. I would call it successful when we can show TBD with clear logs and metrics.

**Q5:** What is the safest first deployment path for this service?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For noise reduction, the goal is to reduce false positives without hiding real incidents. I would call it successful when we can show TBD with clear logs and metrics.

**Q6:** How would you test the happy path locally?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For feedback loop, the goal is to learn from postmortems and on-call labels. I would call it successful when we can show TBD with clear logs and metrics.

**Q7:** What failure would you expect first in production?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For alert correlation, the goal is to group symptoms into one incident instead of paging repeatedly. I would call it successful when we can show TBD with clear logs and metrics.

**Q8:** Where do logs, metrics, and alerts fit in the design?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For anomaly detection, the goal is to spot unusual logs or metrics before users complain. I would call it successful when we can show TBD with clear logs and metrics.

**Q9:** What secret or credential should never be committed?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For root-cause ranking, the goal is to connect deploys, traces, logs, and metrics into a likely cause. I would call it successful when we can show TBD with clear logs and metrics.

**Q10:** How would you roll back if the first release breaks users?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For self-healing, the goal is to automate low-risk remediation with clear guardrails. I would call it successful when we can show TBD with clear logs and metrics.

**Q11:** What part of the stack matters most for the use case?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For noise reduction, the goal is to reduce false positives without hiding real incidents. I would call it successful when we can show TBD with clear logs and metrics.

**Q12:** How would you explain the project in one interview minute?

**A:** For self-healing-controller, I would anchor the answer on the use case: Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The project exists because production pain - architect pick. The basic flow is commit, build, validate, deploy, observe, and rollback. For feedback loop, the goal is to learn from postmortems and on-call labels. I would call it successful when we can show TBD with clear logs and metrics.

## Intermediate

**Q1:** How would you design self-healing-controller end to end for Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting alert correlation in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q2:** Where would you place the control for anomaly detection, and why there?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting anomaly detection in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q3:** What trade-off did the stack make compared with a managed service?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting root-cause ranking in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q4:** How would you make the rollout safe for a busy production cluster?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting self-healing in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q5:** What alerts would you create from day one?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting noise reduction in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q6:** How would you handle false positives or noisy failures?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting feedback loop in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q7:** What would you measure before calling this production ready?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting alert correlation in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q8:** How would you secure the pipeline and runtime path?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting anomaly detection in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q9:** What data would you keep for audit or incident review?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting root-cause ranking in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q10:** How would you scale this from one team to twenty teams?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting self-healing in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q11:** What operational runbook step would you automate first?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting noise reduction in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

**Q12:** What is the hardest incident this design is likely to face?

**A:** I would design it as a aiops service around Python, FastAPI, PyTorch, OpenTelemetry, Loki, Prometheus. The key is putting feedback loop in the delivery path, then measuring whether it improves TBD. The trade-off is speed versus control: we should automate the common case, but keep an auditable exception path for real production pressure. My runbook would include deploy, rollback, alert triage, and the first three checks for the pain point: production pain - architect pick.

## Expert

**Q1:** What architecture risk in self-healing-controller would you challenge first?

**A:** I would challenge bypass paths first. If alert correlation matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q2:** How would you prove anomaly detection cannot be bypassed under deploy pressure?

**A:** I would challenge bypass paths first. If anomaly detection matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q3:** How would you design multi-cluster or multi-region behavior?

**A:** I would challenge bypass paths first. If root-cause ranking matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q4:** What is the failure mode if the control plane is unavailable?

**A:** I would challenge bypass paths first. If self-healing matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q5:** How would you set SLOs and error budgets for this project?

**A:** I would challenge bypass paths first. If noise reduction matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q6:** What would you change to meet a strict compliance audit?

**A:** I would challenge bypass paths first. If feedback loop matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q7:** How would you reduce blast radius for a compromised workload?

**A:** I would challenge bypass paths first. If alert correlation matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q8:** How would you debug a severe incident with partial telemetry?

**A:** I would challenge bypass paths first. If anomaly detection matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q9:** What cost or cardinality problem could appear at scale?

**A:** I would challenge bypass paths first. If root-cause ranking matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q10:** How would you run a game day for this project?

**A:** I would challenge bypass paths first. If self-healing matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q11:** What should be build-vs-buy, and what should stay custom?

**A:** I would challenge bypass paths first. If noise reduction matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.

**Q12:** How would you mentor a team to own this after handoff?

**A:** I would challenge bypass paths first. If feedback loop matters, it needs ownership, policy-as-code, metrics, and a break-glass process that leaves evidence. At scale, I would separate control-plane failure from workload failure, test the recovery path, and define SLOs around the user impact of Use case: DevOps team; constantly woken up by auto-recoverable issues; Pager alerts reduce to 3x/night → 1x/week.. The strong interview answer is not just the tool choice; it is how we prove TBD, limit blast radius, and learn from the next incident.
