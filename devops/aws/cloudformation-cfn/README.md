# CloudFormation CFN

AWS CloudFormation is a service that allows you to model, provision, and manage AWS and third-party resources by treating infrastructure as code. With CloudFormation, you can create a template that describes all the AWS resources you need, such as Amazon EC2 instances or Amazon RDS DB instances, and CloudFormation takes care of provisioning and configuring those resources for you.

#### **CFN JSON or YAML: Templates**

* **Overview**: CloudFormation templates are written in either **JSON** or **YAML** format. These templates define the infrastructure and resources (like EC2 instances, S3 buckets, VPCs, IAM roles, and more) that you want to provision and manage in AWS.
* **JSON vs YAML**:
  * **JSON**: JavaScript Object Notation, a lightweight data-interchange format that is more rigid and has more syntax overhead.
  * **YAML**: YAML Ain't Markup Language, a human-readable data format that is less verbose than JSON and tends to be more user-friendly. Also has comments.

***

#### **CloudFormation Designer**

* **Overview**: **AWS CloudFormation Designer** is a graphical tool that helps you visually create, view, and modify CloudFormation templates. It allows you to drag-and-drop AWS resources to build your infrastructure template without manually coding JSON or YAML.

***

#### **ChangeSets**

* **Overview**: **ChangeSets** allow you to preview the changes CloudFormation will make when you update a stack, before actually applying those changes. This helps you avoid potential mistakes and ensures a smoother update process.

***

#### **AWS Infrastructure Composer**

* **Overview**: **AWS Infrastructure Composer** is a tool that helps you design, visualize, and share AWS architecture in a structured manner. It enables the creation of infrastructure blueprints and helps organize resources visually, much like the CloudFormation Designer, but at a higher architectural level.

***

#### **IaC Generator**

* **Overview**: An **IaC Generator** is a tool that automatically generates **Infrastructure as Code** templates based on existing infrastructure or specific configurations. This can be based on user input (like selecting resources from a list), existing infrastructure setups (e.g., generating CloudFormation templates from existing AWS resources), or patterns.

***

#### **Where Are CloudFormation Templates Stored?**

* **Storage Locations**:
  * **Amazon S3**: You can store CloudFormation templates in S3, making them accessible for repeated use or to share across teams.
  * **Directly in AWS Console**: CloudFormation templates can be uploaded directly into the AWS CloudFormation Console when creating or updating stacks.
  * **Version Control**: Best practice involves storing CloudFormation templates in a version control system like **GitHub**, **GitLab**, or **AWS CodeCommit**, enabling you to track changes and collaborate with teams.

***

#### **Validation: CFN Linter & Rain**

*   **CFN Linter**:

    * **Overview**: **CFN Linter** is a command-line tool that helps you validate your CloudFormation templates to ensure they are syntactically correct and follow best practices. It checks for errors in JSON/YAML formatting, unrecognized resource properties, and misused AWS resource types.

    ```bash
    pip install cfn-lint
    ```
* **Rain**:
  * **Overview**: **Rain** is another tool used for validating AWS CloudFormation templates. It's a linter for CloudFormation written in Go. It aims to provide real-time feedback about best practices and potential issues in CloudFormation templates.

***

#### **Stacks, Modules, and Registry**

* **Stacks**:
  * **Overview**: A **CloudFormation stack** is a collection of AWS resources that you manage as a single unit. You can use CloudFormation to create, update, or delete all resources in a stack as a group.
* **Modules**:
  * **Overview**: **CloudFormation modules** are reusable and composable units that define collections of AWS resources. They encapsulate logic and configuration to help standardize and reuse infrastructure.
* **Registry**:
  * **Overview**: The **CloudFormation Registry** allows you to manage custom resource types or modules. It enables you to create reusable modules and share them across different CloudFormation templates, making infrastructure setup easier.

***

#### **Drift Detection**

* **Overview**: **Drift Detection** is a feature in AWS CloudFormation that allows you to detect changes in AWS resources that were made outside of CloudFormation. It helps you ensure that your stack’s actual state matches its defined state in the template.

```yaml
# Specifies the CloudFormation template version (optional but recommended)
AWSTemplateFormatVersion: '2010-09-09'
Description: |
  This template demonstrates various CloudFormation elements, including parameters, resources, outputs, 
  and more. It defines an S3 bucket, with metadata and validation rules.

Metadata:
  Author: "Your Name"
  Version: "1.0"
  LastUpdated: "2025-09-18"
  Description: "This is a demo template for CloudFormation structure."

# Rules are used for input validation of parameters (optional).
Rules:
  BucketNameRule:
    RuleCondition: !Sub "LengthOfBucketName >= 3"
    RuleAction: 'ALLOW'
    Description: 'Bucket name must be at least 3 characters long'

# Conditions determine when certain resources or outputs are created.
Conditions:
  CreateBucket: !Equals [!Ref BucketCreateFlag, 'yes']  # Only create bucket if parameter is 'yes'

# Parameters are used to input values when creating or updating the stack.
Parameters:
  BucketCreateFlag:
    Type: String
    Default: 'yes'
    AllowedValues:
      - 'yes'
      - 'no'
    Description: "Flag to determine whether to create an S3 bucket."
    
  BucketName:
    Type: String
    MinLength: 3  # Min length for the parameter
    MaxLength: 63 # Max length for the parameter
    AllowedPattern: "^[a-z0-9.-]+$"  # Must match this pattern (lowercase letters, numbers, hyphens, periods)
    Description: "The name of the S3 bucket."
  
# Mappings provide a way to create lookup tables, such as for different regions.
Mappings:
  RegionMap:
    us-east-1:
      "AMI": "ami-12345678"
    us-west-2:
      "AMI": "ami-87654321"
    eu-west-1:
      "AMI": "ami-11223344"
      
# Transform is used when you're using macros such as AWS::Include (used in Lambda-backed templates).
Transform: 'AWS::Serverless-2016-10-31'  # Required for AWS SAM (Serverless Application Model) templates

# Resources section where you define all your AWS resources.
Resources:
  MyS3Bucket:
    Type: 'AWS::S3::Bucket'
    Condition: CreateBucket  # Only create if CreateBucket condition is true
    Properties:
      BucketName: !Ref BucketName  # Reference to the 'BucketName' parameter to set bucket's name.
  
  MyEC2Instance:
    Type: 'AWS::EC2::Instance'
    Properties:
      InstanceType: 't2.micro'
      ImageId: !FindInMap [RegionMap, !Ref 'AWS::Region', AMI]  # Find the correct AMI based on region

# Outputs allow you to define values that are returned after the stack is created.
Outputs:
  BucketNameOutput:
    Description: "The name of the created S3 bucket."
    Value: !Ref MyS3Bucket  # 'Ref' returns the name of the S3 bucket resource defined above.
    
  EC2InstanceID:
    Description: "The ID of the created EC2 instance."
    Value: !Ref MyEC2Instance  # 'Ref' gives the instance ID of the EC2 instance

  RegionOutput:
    Description: "The current region where the stack is deployed."
    Value: !Ref 'AWS::Region'  # Reference to the region where the stack is running

```
