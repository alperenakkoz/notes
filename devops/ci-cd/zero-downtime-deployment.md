# Zero-Downtime Deployment

* **Blue Green Deployment :** Once the new release is complete, the load balancer switches all production traffic to the green version, while the blue version is kept as a backup.
* **Canary Deployment**: You start by releasing a software update to a small group of users to test it and receive feedback. The update is rolled out to the rest of the users once the change is accepted.
* **Rolling Deployment**: A rolling deployment is a strategy that gradually replaces older versions of an application with newer versions by completely replacing the infrastructure on which it runs. There is no environment isolation between the old and new application versions in a rolling deployment. This allows rolling deployments to be completed faster but also increases risks and complicates the rollback process if a deployment fails.
* **Shadow Deployment**: A shadow deployment is a technique that involves releasing a new version of an application (version B) alongside the existing version (version A), but without impacting production traffic. Instead, incoming requests to version A are **forked** and sent to version B for testing and evaluation. This technique is fairly complex to setup and needs special requirements, especially with egress traffic.
* **A/B deployment**: It involves dividing users into two groups: Group A, which receives the existing version (control group), and Group B, which receives the new version (experimental group).

**Recreate**: shutdown for a while

#### Of course every choice has its ups and downs. Some has high cost, some are complex other has bad rollback times etc. <a href="#d88c" id="d88c"></a>

<br>
