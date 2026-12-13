# AWS CloudFormation (CFN)

**AWS CloudFormation** is an Infrastructure as Code (IaC) service that lets you model, provision, and manage AWS and third-party resources declaratively using templates.

## Templates (JSON or YAML)

CloudFormation templates define the resources you want to provision (EC2, S3, VPC, IAM, RDS, etc.) in either **JSON** or **YAML**:

* **JSON**: Strict, widely supported data format, more verbose and does not support comments.
* **YAML**: Concise, human-readable format that supports comments—generally preferred for authoring templates.

### Where Templates Are Stored

* **Amazon S3**: Required for large templates (> 51,200 bytes) and convenient for sharing across stacks and accounts.
* **Direct Upload**: Uploaded directly in the CloudFormation Console or via AWS CLI.
* **Version Control**: Store templates in Git (GitHub, GitLab, etc.) for code reviews, history, and CI/CD pipelines.

---

## Key Features & Tools

* **Change Sets**: Preview exact additions, modifications, and replacements CloudFormation will perform before applying a stack update.
* **Drift Detection**: Identifies configuration changes made to stack resources outside of CloudFormation (e.g., manual console edits).
* **AWS Infrastructure Composer**: Visual canvas for designing, connecting, and generating CloudFormation/SAM architecture templates (superseding legacy CloudFormation Designer). *(Note: Standalone web console support ends in December 2026; visual authoring continues in the **AWS Toolkit for Visual Studio Code**.)*
* **IaC Generator**: Scans existing resources in your AWS account and automatically generates CloudFormation templates to bring them under IaC management.
* **Stacks & Nested Stacks**: A **Stack** manages a collection of AWS resources as a single unit; **Nested Stacks** compose reusable sub-templates inside a parent stack.
* **CloudFormation StackSets**: Deploys, updates, or deletes stacks across **multiple AWS accounts and Regions** in a single operation (integrates with AWS Organizations).
* **DeletionPolicy & Termination Protection**:
  * **`DeletionPolicy`** (`Delete` default, `Retain`, `Snapshot` for supported resources like EBS/RDS): Controls what happens to a resource if it is removed from a template or the stack is deleted.
  * **Termination Protection**: Prevents accidental stack deletion until explicitly disabled.
* **Rollback & Custom Resources**: Automatically rolls back failed stack creations/updates (disable rollback for debugging). **Custom Resources** (`AWS::CloudFormation::CustomResource`) invoke a Lambda function or SNS topic during stack operations for non-native provisioning logic.
* **Modules & Registry**: **Modules** encapsulate reusable resource configurations; the **CloudFormation Registry** manages public and private resource types, modules, and hooks.

### Validation Tools: `cfn-lint` & Rain

* **`cfn-lint`**: CLI linter that validates CloudFormation YAML/JSON syntax, resource properties, and AWS specifications.
  ```bash
  pip install cfn-lint
  ```
* **Rain**: Open-source AWS CLI tool (written in Go) for developing, linting, formatting, diffing, forecasting, and deploying CloudFormation templates.

---

## Example Template Structure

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
