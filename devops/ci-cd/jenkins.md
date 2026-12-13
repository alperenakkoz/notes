# Jenkins

## Why Jenkins?

* Rich ecosystem of [plugins](https://plugins.jenkins.io/) (managed via **Plugin Manager** in the web UI or CLI)
* Platform-independent (Java-based)
* Supports **distributed** builds across multiple agents
* Free and open source

## Jenkins Pipeline

**Jenkins Pipeline** is a suite of plugins that enables modeling simple to complex delivery pipelines as code using a **Pipeline Domain-Specific Language (DSL)**.

Pipelines are defined in a text file called a `Jenkinsfile` stored in source control—the foundation of **Pipeline-as-Code**, allowing CI/CD logic to be versioned and reviewed alongside application code.

A `Jenkinsfile` can be written in two syntaxes: **Declarative** and **Scripted**.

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

## Resources

* [Getting Started with Blue Ocean](https://www.jenkins.io/doc/book/blueocean/getting-started/#installing-blue-ocean) *(legacy UI; newer Jenkins setups typically use the Pipeline Graph View plugin)*
