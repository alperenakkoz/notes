# Tests

Reference: [GeeksforGeeks — Types of Software Testing](https://www.geeksforgeeks.org/software-testing/types-software-testing/)

## Quality Gates

**Quality gates** are automated checkpoints in a CI/CD pipeline where code must meet predefined criteria before advancing to the next stage. Each condition consists of a **metric**, a **comparison operator**, and an **error threshold**.

## Test Reports

A **test report** records test execution results, describes the environment and conditions, and compares actual outcomes against expected test objectives.

## Types of Software Tests

### Unit Testing

Tests **individual units** of code (typically functions or methods) in isolation to verify each unit meets its design requirements and behaves as expected.

### Code Quality Testing

Evaluates the long-term readability and maintainability of source code using static analysis tools to flag error-prone patterns, code smells, or security issues. High code quality improves:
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

Automated **vulnerability scanning** that inspects code, dependencies, or infrastructure for known security weaknesses (CVEs) and misconfigurations.

### End-to-End (E2E) Testing

Simulates real user workflows across a complete production-like environment, validating dependencies, data integrity, external interfaces, and database connectivity.

### User Interface (UI) Testing

Validates all visual and interactive elements of an application, focusing on **behavior** and **error handling** to ensure the UI meets functional and usability requirements.
