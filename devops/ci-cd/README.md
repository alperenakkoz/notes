# Ci/cd

The basic idea is that creating pipelines that help you for continuous integration and continuous delivery (or deployment).

[https://blog.bytebytego.com/p/a-crash-course-in-cicd](https://blog.bytebytego.com/p/a-crash-course-in-cicd) (Nice picture)

### Continuous Integration <a href="#id-2fbf" id="id-2fbf"></a>

Continuous Integration (CI) is a software development practice that engages developers to **regularly implement changes** in the code to the central repo with further automated build processes and automated tests.

The main goals of CI are to find and fix mistakes and bugs as early as possible, which leads to improved product quality and reduces the time for validation before releases. Although automated testing is not strictly part of CI, it is usually implicit.

**The basic principles of CI are:**

* to have a **managed repository** of code
* **to integrate the changes as often as possible and build every commit**
* to **make builds self-tested**
* to store each build, and to have a history of these builds, the **archive**

### Continuous Delivery <a href="#id-6373" id="id-6373"></a>

Continuous Delivery extends Continuous Integration with the deployment of builds to testing or staging environments, where they pass expanded testing. If everything is done correctly, the outcome is an artifact that has passed all the tests and is ready for production deployment.

CI -> Deploy -> QA tests -> Staging -> Prod

* Test coverage is as complete as possible, including; unit tests, acceptance tests, performance/stability tests.

> If deployment is done automatically — it is called **Continuous Deployment**. (Staging to prod)

\
CI/CD Pipelines

A continuous integration/continuous delivery (CI/CD) pipeline is **a set of steps** that must be followed to deliver a new version of the software.

### Some Tools <a href="#id-10fd" id="id-10fd"></a>

1. **Github Actions**
2. **GitLab CI**
3. **CircleCI**
4. **TeamCity**
5. **Bamboo**
6. **Jenkins**

#### Continuous Deployment <a href="#id-2c08" id="id-2c08"></a>

Establishing continuous deployment requires a substantial investment in engineering. The following is a list of tasks that are needed to build a continuous deployment pipeline.

* Automated Testing
* Rolling Deployments
* Monitoring and alerts

Tools:

* DeployBot
* AWS CodeDeploy
* Octopus Deploy
* Argo CD

\
<br>
