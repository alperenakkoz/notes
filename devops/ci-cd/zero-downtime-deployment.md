# Zero-Downtime Deployment

Zero-downtime deployment strategies allow releasing new application versions without interrupting active users or dropping in-flight requests.

## Strategy Comparison

| Strategy | Downtime | Extra Infrastructure | Rollback Speed | Best For |
| --- | --- | --- | --- | --- |
| **Blue-Green** | None | High (2× production) | Instant (traffic switch) | Mission-critical apps needing instant rollback |
| **Canary** | None | Low–Moderate | Fast (shift traffic back) | Gradual validation with real production traffic |
| **Rolling** | None | Minimal | Slower (roll back batch by batch) | Stateless services (Kubernetes default) |
| **Shadow** | None | High (2× compute) | N/A (no user impact) | Testing performance/behavior with real traffic |
| **A/B Testing** | None | Moderate | Fast (routing rule change) | Measuring UX or business conversion metrics |
| **Recreate** | Brief | None | Slow (redeploy old version) | Dev/staging or stateful apps that cannot coexist |

## Zero-Downtime Strategies

* **Blue-Green Deployment**: Runs two identical environments—**blue** (current production) and **green** (new release). Once the green environment is verified, the load balancer switches all production traffic to green while blue remains on standby for instant rollback.
* **Canary Deployment**: Routes a small percentage of live traffic to the new release first to validate stability and gather metrics, then gradually shifts the remaining traffic once verified.
* **Rolling Deployment**: Incrementally replaces instances of the old version with the new version in batches. Because both versions run side-by-side without full environment isolation, it uses less extra infrastructure than blue-green, though rollbacks are slower and require backward compatibility.
* **Shadow Deployment**: Runs the new version (B) alongside production (A) and **mirrors (forks)** incoming live requests to B without returning B's responses to users. Useful for realistic load/behavior testing, though complex to set up (especially preventing duplicate side effects on external/egress traffic).
* **A/B Testing Deployment**: Splits users into groups—Group A receives the control version and Group B receives the experimental version—to measure business or UX metrics before committing to a change.

## Non-Zero-Downtime Alternative

* **Recreate**: Shuts down the existing version completely before starting the new version, resulting in brief downtime. Simple and cheap, often suitable for dev/staging or stateful apps that cannot run two versions simultaneously.

> **Note:** Every strategy has trade-offs across infrastructure cost, operational complexity, blast radius, and rollback speed. Ensure database schema migrations follow the **expand-and-contract** pattern whenever two application versions run concurrently.
