# AWS CloudFormation (CFN)

**AWS CloudFormation** is an Infrastructure as Code (IaC) service that lets you model, provision, and manage AWS and third-party resources declaratively using templates.

---

## Templates (JSON vs. YAML)

CloudFormation templates define the resources you want to provision (EC2, S3, VPC, IAM, RDS, etc.) in either **JSON** or **YAML**:

| Format | Characteristics | Comments Supported? | Best For |
| --- | --- | --- | --- |
| **JSON** | Strict, widely supported data format; more verbose | No | Programmatically generated templates |
| **YAML** | Concise, human-readable format | Yes | Human-authored templates *(generally preferred)* |

### Where Templates Are Stored

* **Amazon S3**: Required for large templates (**> 51,200 bytes**) and convenient for sharing across stacks and accounts.
* **Direct Upload**: Uploaded directly in the CloudFormation Console or via AWS CLI (for templates ≤ 51,200 bytes).
* **Version Control**: Store templates in Git (GitHub, GitLab, etc.) for code reviews, history, and CI/CD pipelines.

---

## Deployment Scopes: Stacks, Nested Stacks & StackSets

| Concept | Scope | Purpose |
| --- | --- | --- |
| **Stack** | Single account, single Region | Manages a collection of AWS resources as a single unit |
| **Nested Stack** | Parent stack composed of child stacks | Reuses common sub-templates (e.g., standard VPC or ALB templates) inside a parent stack |
| **StackSets** | **Multiple AWS accounts & Regions** | Deploys, updates, or deletes stacks across accounts and Regions in a single operation (integrates with **AWS Organizations**) |

---

## Safety, Lifecycle & Change Management

* **Change Sets**: Preview the exact additions, modifications, and replacements CloudFormation will perform *before* applying a stack update.
* **Drift Detection**: Identifies configuration changes made to stack resources outside of CloudFormation (e.g., manual console edits).
* **Automatic Rollback**: Automatically rolls back failed stack creations or updates to the last known good state (can be disabled for debugging).
* **Termination Protection**: Prevents accidental stack deletion until explicitly disabled.
* **`DeletionPolicy`**: Controls what happens to an individual resource when it is removed from a template or the stack is deleted:

| `DeletionPolicy` Value | Behavior |
| --- | --- |
| **`Delete`** *(default)* | Deletes the resource along with the stack |
| **`Retain`** | Keeps the resource intact even after stack deletion |
| **`Snapshot`** | Creates a final snapshot before deleting (for supported resources such as EBS volumes and RDS databases) |

---

## Extensibility, Authoring & Validation Tools

### Extensibility

* **Custom Resources (`AWS::CloudFormation::CustomResource`)**: Invokes an AWS Lambda function or Amazon SNS topic during stack operations to execute non-native provisioning logic.
* **Modules**: Encapsulate reusable resource configurations into versioned building blocks.
* **CloudFormation Registry**: Manages public and private resource types, modules, and hooks.

### Visual Authoring & Discovery

* **AWS Infrastructure Composer**: Visual canvas for designing, connecting, and generating CloudFormation/SAM architecture templates (superseding legacy CloudFormation Designer).
  > **Note:** Standalone web console support for AWS Infrastructure Composer ends in December 2026; visual authoring continues in the **AWS Toolkit for Visual Studio Code**.
* **IaC Generator**: Scans existing resources in your AWS account and automatically generates CloudFormation templates to bring them under IaC management.

### Validation CLI Tools

* **`cfn-lint`**: CLI linter that validates CloudFormation YAML/JSON syntax, resource properties, and AWS specifications:
  ```bash
  pip install cfn-lint
  ```
* **Rain**: Open-source AWS CLI tool (written in Go) for developing, linting, formatting, diffing, forecasting, and deploying CloudFormation templates.

---

## Template Structure & Example

### Core Template Sections

| Section | Required? | Purpose |
| --- | --- | --- |
| `AWSTemplateFormatVersion` | Optional | Template format version (`2010-09-09`) |
| `Description` | Optional | Human-readable description of the template |
| `Metadata` | Optional | Arbitrary JSON/YAML metadata (author, version, console layout) |
| `Parameters` | Optional | Runtime inputs passed when creating or updating a stack |
| `Rules` | Optional | Cross-parameter validation assertions |
| `Mappings` | Optional | Static key-value lookup tables (e.g., Region-to-AMI maps via `!FindInMap`) |
| `Conditions` | Optional | Conditional expressions controlling whether resources/outputs are created |
| `Transform` | Optional | Macros applied to the template (e.g., `AWS::Serverless-2016-10-31` for AWS SAM) |
| `Resources` | **Required** | AWS resources to provision and configure |
| `Outputs` | Optional | Values returned after stack creation (can be exported for cross-stack references) |

### Example Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Demo CloudFormation template illustrating core sections: Metadata,
  Parameters, Rules, Mappings, Conditions, Resources, and Outputs.

Metadata:
  Author: "Your Name"
  Version: "1.0"

Parameters:
  BucketCreateFlag:
    Type: String
    Default: 'yes'
    AllowedValues:
      - 'yes'
      - 'no'
    Description: "Whether to create an S3 bucket."

  BucketName:
    Type: String
    MinLength: 3
    MaxLength: 63
    AllowedPattern: "^[a-z0-9.-]+$"
    Description: "Name of the S3 bucket."

# Optional parameter validation rules across parameters
Rules:
  RequireBucketNameWhenCreating:
    RuleCondition: !Equals [!Ref BucketCreateFlag, 'yes']
    Assertions:
      - Assert: !Not [!Equals [!Ref BucketName, '']]
        AssertDescription: "BucketName must be provided when BucketCreateFlag is 'yes'."

Mappings:
  RegionMap:
    us-east-1:
      AMI: "ami-12345678"
    us-west-2:
      AMI: "ami-87654321"
    eu-west-1:
      AMI: "ami-11223344"

Conditions:
  CreateBucket: !Equals [!Ref BucketCreateFlag, 'yes']

# Optional: include only when using macros such as AWS SAM
# Transform: 'AWS::Serverless-2016-10-31'

Resources:
  MyS3Bucket:
    Type: 'AWS::S3::Bucket'
    Condition: CreateBucket
    Properties:
      BucketName: !Ref BucketName

  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      InstanceType: 't3.micro'
      ImageId: !FindInMap [RegionMap, !Ref 'AWS::Region', AMI]

Outputs:
  BucketNameOutput:
    Condition: CreateBucket
    Description: "Name of the created S3 bucket."
    Value: !Ref MyS3Bucket

  EC2InstanceID:
    Description: "ID of the created EC2 instance."
    Value: !Ref MyEC2Instance

  RegionOutput:
    Description: "Region where the stack is deployed."
    Value: !Ref 'AWS::Region'
```
