# Jenkins

**Jenkins** is an open-source, Java-based automation server widely used to build, test, and deploy software via extensible plugins and Pipeline-as-Code.

## Why Jenkins?

* Rich ecosystem of [plugins](https://plugins.jenkins.io/) (managed via **Plugin Manager** in the web UI or CLI)
* Platform-independent (Java-based)
* Supports **distributed** builds across multiple agents
* Free and open source

## Runtime Requirements

* Modern Jenkins LTS releases require **Java 21 or Java 25** for both the controller and agent JVM (`remoting.jar`). Support for Java 17 reached end-of-life in early 2026.

> **Note:** The Java version requirement applies only to the Jenkins controller and agent runtime—individual build jobs can still compile and test applications using any JDK or language toolchain.

## Jenkins Pipeline

**Jenkins Pipeline** is a suite of plugins that enables modeling simple to complex delivery pipelines as code using a **Pipeline Domain-Specific Language (DSL)**.

Pipelines are defined in a text file called a `Jenkinsfile` stored in source control—the foundation of **Pipeline-as-Code**, allowing CI/CD logic to be versioned and reviewed alongside application code.

A `Jenkinsfile` can be written in two syntaxes: **Declarative** and **Scripted**.

| Feature | Declarative Pipeline | Scripted Pipeline |
| --- | --- | --- |
| **Syntax** | Structured, opinionated `pipeline { ... }` block | Imperative Groovy inside `node { ... }` |
| **Validation** | Pre-execution syntax validation and clearer errors | Runtime Groovy evaluation |
| **Learning Curve** | Easier to read and maintain (recommended default) | Higher flexibility for complex dynamic logic |
| **Post-Build Actions** | Built-in `post { success / failure / always }` | Manual `try / catch / finally` blocks |

### Declarative Pipeline

Provides a structured, opinionated syntax that is easier to read, write, and validate than Scripted Pipeline.

Reference: [Jenkins Blog — Declarative Pipeline](https://www.jenkins.io/blog/2017/09/25/declarative-1/)

```groovy
pipeline { // Defines the overall structure of the Jenkins pipeline
    agent any // Runs the pipeline on any available agent

    environment {
        MY_ENV_VAR = 'value'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building the project'
                // Add build commands here, e.g., mvn clean install
                sh 'echo "Building the project..."'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                sh 'echo "Running unit tests..."'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the project'
                sh 'echo "Deploying to production..."'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the logs for errors.'
        }
        always {
            echo 'Cleaning up resources after pipeline execution.'
        }
    }
}
```

### Scripted Pipeline

The traditional way of writing Jenkins pipelines using full **Groovy-based syntax**. It offers greater flexibility for complex, dynamic workflows, at the cost of less built-in structure and validation.

```groovy
node {
    env.MY_ENV_VAR = 'value'

    try {
        stage('Build') {
            echo 'Building the project'
            sh 'echo "Building the project..."'
        }

        stage('Test') {
            echo 'Running tests'
            sh 'echo "Running unit tests..."'
        }

        stage('Deploy') {
            echo 'Deploying the project'
            sh 'echo "Deploying to production..."'
        }

        echo 'Pipeline completed successfully!'
    } catch (err) {
        echo 'Pipeline failed. Check the logs for errors.'
        error "Error: ${err}"
    } finally {
        echo 'Cleaning up resources after pipeline execution.'
    }
}
```

## UI & Resources

* [Pipeline Graph View Plugin](https://plugins.jenkins.io/pipeline-graph-view/) — the modern, actively maintained visualization UI integrated directly into Jenkins.
* [Jenkins Pipeline Documentation](https://www.jenkins.io/doc/book/pipeline/)

> **Warning:** **Blue Ocean** was officially deprecated in July 2026 and no longer receives feature updates or security fixes. Use **Pipeline Graph View** and the built-in **Snippet Generator** instead.
