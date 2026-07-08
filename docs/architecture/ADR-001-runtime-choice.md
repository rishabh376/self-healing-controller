# ADR-001: Runtime choice

## Architecture Decision Record: Kubernetes Over Serverless for Self-Healing Controller

### Context
Our DevOps team is frequently awakened by auto-recoverable issues due to our current setup, leading to high pager alert frequency (3x/night → 1x/week). We aim to reduce this burden while leveraging the team's existing knowledge of Kubernetes.

### Decision
We chose Kubernetes with Horizontal Pod Autoscaler (HPA) over serverless options like Fly.io / Render and AWS Lambda for running our Self-Healing Controller.

### Consequences

**Good:**
- **Predictable Performance:** Kubernetes provides more predictable performance and resource management, which is crucial for a self-healing controller.
- **Control and Customization:** Full control over the environment allows us to tailor configurations and optimize resources effectively.
- **Reusability:** Our team's existing familiarity with Kubernetes means quicker implementation and reduced learning curve.

**Bad:**
- **Complexity:** Kubernetes can be more complex to manage, requiring a higher initial setup cost and ongoing maintenance.
- **Cost:** While potentially cost-effective in the long run due to optimized resource usage, there is an upfront investment in infrastructure.

### Alternatives Rejected

**Fly.io / Render Serverless:**
Rejected due to unpredictable performance and limited control over execution environment, which could lead to unexpected issues that are harder to diagnose and fix.

**AWS Lambda:**
Rejected because of the lack of fine-grained resource management and potential cold start latency, which could impact the responsiveness of our self-healing mechanism.

---

This decision aligns with our need for a stable, predictable, and manageable environment while minimizing operational overhead.
