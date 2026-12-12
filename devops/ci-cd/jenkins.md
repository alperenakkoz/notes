# Jenkins

**Why Jenkins?**

* Rich in [plugins ](https://plugins.jenkins.io/)(**Plugin Manager** in the web user interface or **install-plugin**)
* Easy to use
* Platform independent
* Supports **distributed** builds
* Free

### Jenkins Pipeline <a href="#id-6e34" id="id-6e34"></a>

The Jenkins Pipeline is a set of plug-ins that support the implementation and integration of Continuous Delivery pipelines into Jenkins.

Every change to your software (commits) goes through a complicated process before it is released. Pipeline provides a set of extensible tools for modeling simple to complex delivery pipelines “as code” through **Pipeline Domain Specific Language (DSL)** syntax.

The definition of the Jenkins pipeline is written to a text file (called a **Jenkinsfile**), which can be submitted to the project’s source control repository. It is the basis of “**Pipeline-as-code**”; treat the CD pipeline as part of the application to be versioned and reviewed, just like any other code.

Jenkinsfile can be written in two types of syntax: **declarative and scripted**. The construction of declarative pipelines and scripted pipelines are fundamentally different.

#### Declarative <a href="#id-0cd8" id="id-0cd8"></a>

It provides richer syntax features than Scripted Pipeline syntax and is designed to make it easier to write and read pipeline code.

```groovy
pipeline { //Defines the overall structure of the Jenkins pipeline
    agent any  // Runs the pipeline on any available agent
    
    environment {
        // Define environment variables here
        MY_ENV_VAR = 'value'
    }

    stages { //Contains the sequence of stages in the pipeline
        stage('Build') {
            steps {
                script {
                    echo "Building the project"
                    // Add your build commands here, e.g., mvn clean install for Java
                    sh 'echo "Building the project..."'
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    echo "Running tests"
                    // Add your test commands here
                    sh 'echo "Running unit tests..."'
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    echo "Deploying the project"
                    // Add your deployment commands here
                    sh 'echo "Deploying to production..."'
                }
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

[https://www.jenkins.io/blog/2017/09/25/declarative-1/](https://www.jenkins.io/blog/2017/09/25/declarative-1/)

#### Scripted <a href="#id-3df9" id="id-3df9"></a>

A scripted pipeline is a **traditional way** of writing Jenkins pipeline as code. Ideally, the scripted pipeline is written in Jenkinsfiles on Jenkins’ Web UI. Unlike declarative pipelines, scripted pipelines strictly use **groovy-based syntax**. It helps developers create advanced and complex pipelines.

```groovy
node {
    // Define environment variables
    env.MY_ENV_VAR = 'value'

    try {
        stage('Build') {
            echo "Building the project"
            // Add your build commands here
            sh 'echo "Building the project..."'
        }

        stage('Test') {
            echo "Running tests"
            // Add your test commands here
            sh 'echo "Running unit tests..."'
        }

        stage('Deploy') {
            echo "Deploying the project"
            // Add your deployment commands here
            sh 'echo "Deploying to production..."'
        }

        // Success block
        echo 'Pipeline completed successfully!'
    } catch (err) {
        // Failure block
        echo 'Pipeline failed. Check the logs for errors.'
        error "Error: ${err}"
    } finally {
        // Always block
        echo 'Cleaning up resources after pipeline execution.'
    }
}
```

#### [Getting started with Blue Ocean](https://www.jenkins.io/doc/book/blueocean/getting-started/#installing-blue-ocean) <a href="#id-6edf" id="id-6edf"></a>

<br>
