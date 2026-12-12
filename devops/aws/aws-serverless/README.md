# AWS Serverless

**AWS Lambda** is a **serverless Function as a Service** that lets you run code without provisioning or managing servers.

Lambda executes your code only when needed and scales automatically to handle from a few to 1000 Lambda functions concurrently in seconds.

**You pay only for the compute time you consume. There is no charge when your code is not running.**

AWS Lambda supports multiple runtimes:

* Ruby
* Python
* Java
* Go
* Powershell
* Node.js
* C#
* Rust
* Or create your own custom environment

Lambda is commonly used to **glue different services together**, so the use cases are endless.

In interface;

1. You choose your runtime
2. You upload your code
3. You choose your triggers
4. You grant permission for outputs via IAM Role

***

#### Triggers

Lambdas can be invoked via the AWS SDK or triggered from other AWS Services. Some of them;

* S3
* SQS
* SNS
* DynamoDB
* CodeCommit
* ALB
* CloudFront

AWS Lambda can also be triggered from event sources via partner services (through event bridge). Like; Datadog, pagerduty etc.

***

#### Destinations

**AWS Lambda can be invoked in two ways:**

* **Sync Invocations** — data that waits for a response (e.g., HTTP response).
* **Async Invocations** — data that immediately returns to async AWS services.

**Async Destination:**

* SNS Topic
* SQS Queue
* Lambda Function
* EventBridge Bus

**Can go to destination on:**

* Successful execution
* Failed execution

***

#### Memory and Timeout

Time settings:

* Default : 3 seconds
* Min : 1 second
* Max : 15 minutes

Storage Settings:

* Default: 512 MB
* Min: 512 MB
* Max: 10240 mb (\~ 10 GB)

Memory (Increments of 1 MB):

* Default: 128 MB
* Min: 128 MB
* Max: 10240 mb (\~ 10 GB)

***

#### Function Versions

You can use versions to manage the deployment of your AWS Lambda functions. Each version has it's own unique ARNs.

**When you reference, a Lambda use its ARN.**

A Lambda has two initial versions:

* **Qualified ARN**\
  The function ARN _with_ the version suffix.\
  Example:\
  `arn:aws:lambda:aws-region:acct-id:function:helloworld:$LATEST`
* **Unqualified ARN**\
  The function ARN _without_ the version suffix.\
  Example:\
  `arn:aws:lambda:aws-region:acct-id:function:helloworld`

\
You **cannot** create Aliases with Unqualified ARN.&#x20;

Unqualified ARNs **point to the Latest.**

***

#### Aliases

Aliases allow you to give specific versions a **friendlier name** when accessing the lambda programmatically. Name and version needed to create it. You need to give them.

***

#### Layers

**Pull in additional code and content** in the form of layers. **A layer is a ZIP archive** that contains libraries, a custom runtime, or other dependencies. You can use libraries in your function without needing to include them in your deployment package.

You can have up to **5 layers** attached to a function. All layers can't exceed the unzipped deployment **package size limit of 250 MB.**

***

#### Instruction Set

arm64 or x86\_64 . When possible use Arm64 since it's most proficient.

All Amazon Linux 2 (AL2) runtimes support both instruction sets.

***

#### Runtimes

**Lambda Runtime** is a **preconfigured environment** **to run specific programming languages**. Runtimes are useful since it doesn’t require you to configure a container or OS configuration. Runtimes are fully managed and are security-hardened by AWS.

Lambda Runtimes are released as stable programming languages are released.

**Older Runtimes are deprecated**, which will force you to upgrade your Lambdas and their code to run on more recent runtime versions.

```bash
aws lambda create-function \
--function-name MyRubyFunction \
--handler lambda_function.lambda_handler \
--runtime ruby3.2 \
--role arn:aws:iam::123456789012:role/execution_role \
--zip-file fileb://function.zip
```

The identifier is used to **tell what runtime to use.**

A runtime will specify a:

* **Named Version**: eg. Node.js 20
* **Identifier**: eg. nodejs20.x
* **Operation System**: eg. Amazon Linux 2023

Code is delivered as a **ZIP archive** when using Lambda runtimes.

***

#### OS-Only Runtimes

**OS-Only Runtimes** is when there is not preinstalled programming language and language specific libraries installed when you want to compile your languages or programs to be used.

There are 3 cases when to use OS-Only Runtimes:

1. **Native ahead-of-time (AOT) compilation**\
   Languages such as Go, Rust, and C++, .NET Native AOT, Java GraalVM Native compile natively to an executable binary, which doesn't require a dedicated language runtime.
   * You must include a runtime interface client in your binary.
   * You must compile your binary for a Linux environment for the same instruction set architecture.
2. **Third-party runtimes**
   * Runtimes such as Bref for PHP
   * Swift AWS Lambda Runtime for Swift.
3. **Custom runtimes**\
   Build your own runtime for a language or language version that Lambda doesn't provide a managed runtime.

**The OS-Only Runtimes**:

* Amazon Linux 2 - provided.al2023
* Amazon Linux 2023 - provided.al2

***

#### Deployment Packages

**Deployment package** is the **package which contains your function code** that Lambda will deploy.

Lambda supports two types of deployment packages: **ZIP** (zip archive) and **IMAGE** (container image).

**Zip Archive**

You ZIP the contents of your code and additional programming libraries.

* AWS will upload the contents to an AWS managed S3 Bucket.
* Or you upload it to an S3 bucket and reference the object address to the Lambda.
  * ZIP larger than 50 MB have to be uploaded to an S3 bucket first.
* You rely on Lambda runtimes and are limited to these runtime environments.

**Container Image**

You build a container:

* You need to create a Dockerfile.
* You need to build the image.
* You need to push the image to Amazon Elastic Container Registry (ECR).
* You reference the container image to Lambda.

***

[https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)

***

#### **Lambda Function URLs**

Lambda Function URLs allow you to directly invoke Lambda functions via HTTP(S) requests without needing API Gateway or other intermediary services. The URL format is:

```
https://<url-id>.lambda-url.<region>.aws
```

Key details:

* **Available in certain regions**: Not all regions support Lambda Function URLs.
* **No API Gateway**: You don’t need to set up API Gateway or any other intermediary service. The function URL directly triggers the Lambda function.
* **Authentication**: You can secure the Lambda Function URL using AWS IAM, Amazon Cognito, or Lambda authorizers.
* **Limitations**:
  * The URL provides a simple and lightweight way to expose your Lambda functions over HTTP, but there are some trade-offs in terms of fine-grained control (like custom domain names or complex routing).

**Example URL:**

```
https://abcdef1234.lambda-url.us-east-1.aws
```
