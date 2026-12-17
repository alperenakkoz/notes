# Tests

Automated testing is the backbone of reliable CI/CD pipelines—providing fast feedback on correctness, code quality, security, and performance before changes reach production.

Reference: [GeeksforGeeks — Types of Software Testing](https://www.geeksforgeeks.org/software-testing/types-software-testing/)

## Quality Gates

**Quality gates** are automated checkpoints in a CI/CD pipeline where code must meet predefined criteria before advancing to the next stage. Each condition consists of a **metric**, a **comparison operator**, and an **error threshold** (e.g., unit test coverage ≥ 80%, 0 critical vulnerabilities).

## Test Reports

A **test report** records test execution results (commonly in formats like JUnit XML), describes the environment and conditions, and compares actual outcomes against expected test objectives.

## Overview of Test Types

| Test Type | Primary Focus | Typical Pipeline Stage |
| --- | --- | --- |
| **Unit** | Individual functions/methods in isolation | Every commit / PR (CI) |
| **Code Quality (Static Analysis)** | Code smells, complexity, style, maintainability | Every commit / PR (CI) |
| **Integration** | Interactions between modules, APIs, and databases | PR / Merge (CI) |
| **Smoke (BVT)** | Quick sanity check that core app functionality starts and works | Post-build / Post-deploy |
| **Regression** | Ensures existing features did not break after changes | Pre-release / Nightly |
| **Vulnerability (SAST/SCA/DAST)** | Known CVEs, insecure code patterns, misconfigurations | CI & Pre-deploy |
| **Performance / Load** | Latency, throughput, scalability, stability under load | Staging / Pre-release |
| **End-to-End (E2E) & UI** | Full user journeys and visual/interactive behavior | Staging / Pre-release |

## Types of Software Tests

### Unit Testing

Tests **individual units** of code (typically functions or methods) in isolation to verify each unit meets its design requirements and behaves as expected.

### Integration Testing

Verifies that multiple components—such as services, databases, message queues, or external APIs—work together correctly as a group.

### Code Quality Testing

Evaluates the long-term readability and maintainability of source code using static analysis tools (linters, SonarQube) to flag error-prone patterns, code smells, or security issues. High code quality improves:
* Readability and consistency
* Maintainability and reusability
* Effectiveness, testability, and robustness

### Smoke Testing (Build Verification Testing)

Quick, shallow tests run on a new build to verify that core functionality is **stable** enough to proceed to deeper testing phases.

### Performance Testing

Measures how an application behaves under a specific workload to identify and eliminate bottlenecks across:
* **Speed** (response time)
* **Scalability** (handling growth in load)
* **Stability** (reliability under sustained load)

### Regression Testing

Verifies that existing functionality still works after code changes and catches unintended side effects. Common approaches:
* **Retest all** (overall testing)
* **Selective testing**
* **Prioritized testing**

### Vulnerability Testing

Automated **vulnerability scanning** that inspects source code (**SAST**), third-party dependencies (**SCA**), running applications (**DAST**), or container/IaC configurations for known security weaknesses (CVEs) and misconfigurations.

### End-to-End (E2E) Testing

Simulates real user workflows across a complete production-like environment, validating dependencies, data integrity, external interfaces, and database connectivity.

### User Interface (UI) Testing

Validates all visual and interactive elements of an application, focusing on **behavior** and **error handling** to ensure the UI meets functional and usability requirements.
