# Design Discussion - self-healing-controller

Aisha: I propose we add a retry mechanism to the self-healing controller to handle transient errors. This will prevent unnecessary pager alerts and align with our SLOs.

Marcus: But adding retries complicates the codebase and slows down development. We need to ship fast.

Aisha: Complexity isn't the issue; it's about focusing on reliability. Without retries, we risk violating our error budget and waking up the dev team more often than necessary.

Marcus: Fair point, but let's keep the implementation simple. Over-engineering can lead to bugs.

Aisha: Simplicity is key, but not at the expense of SLOs. We should aim for a balance where reliability is prioritized without unnecessary overhead.

Marcus: Alright, how about we implement retries with a basic config that can be adjusted later? This way, we maintain speed and still address the most common issues.
