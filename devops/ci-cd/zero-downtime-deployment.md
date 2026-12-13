# Zero-Downtime Deployment

Deployment strategies designed to release new application versions without interrupting live users:

* **Blue-Green Deployment**: Runs two identical environments—**blue** (current production) and **green** (new release). Once the green environment is verified, the load balancer switches all production traffic to green while blue remains on standby for instant rollback.
* **Canary Deployment**: Routes a small percentage of live traffic to the new release first to validate stability and gather metrics, then gradually shifts the remaining traffic once verified.
* **Rolling Deployment**: Incrementally replaces instances of the old version with the new version in batches. Because both versions run side-by-side without full environment isolation, it uses less extra infrastructure than blue-green, though rollbacks are slower and require backward compatibility.
* **Shadow Deployment**: Runs the new version (B) alongside production (A) and **mirrors (forks)** incoming live requests to B without returning B's responses to users. Useful for realistic load/behavior testing, though complex to set up (especially preventing duplicate side effects on external/egress traffic).
* **A/B Testing Deployment**: Splits users into groups—Group A receives the control version and Group B receives the experimental version—to measure business or UX metrics before committing to a change.

## Non-Zero-Downtime Alternative

* **Recreate**: Shuts down the existing version completely before starting the new version, resulting in brief downtime. Simple and cheap, often suitable for dev/staging or stateful apps that cannot run two versions simultaneously.

> **Info:** Every strategy has trade-offs across infrastructure cost, operational complexity, blast radius, and rollback speed.
