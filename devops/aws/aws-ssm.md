# AWS SSM

AWS Systems Manager is a comprehensive management service that allows you to manage your infrastructure, automate operations, and ensure the security and compliance of your environment. It’s designed to help you manage your Amazon EC2 instances, on-premises servers, and other resources in a unified manner. Let's dive into the specific features you mentioned across different areas:

[https://aws.amazon.com/systems-manager/pricing/](https://aws.amazon.com/systems-manager/pricing/)

#### 1. **Operation Management**

These tools are designed to help you manage and monitor the operational health of your AWS resources and troubleshoot issues in a systematic way.

**Explorer**

* **Overview**: AWS Systems Manager Explorer provides a unified interface to visualize and analyze operational data from across your AWS environment. It helps you view, filter, and explore insights from different systems in your AWS ecosystem. Customizable dashboard.

**OpsCenter**

* **Overview**: AWS OpsCenter enables you to manage and resolve operational issues from a single location. It aggregates and provides context around operational issues, such as system failures, performance issues, and configuration changes.

#### 2. **Application Management**

These services help you manage and configure your applications, parameters, and their settings.

**App Manager**

* **Overview**: Application Manager, a tool in AWS Systems Manager, helps DevOps engineers investigate and remediate issues with their AWS resources in the context of their applications and clusters. Application Manager aggregates operations information from multiple AWS services and Systems Manager tools to a single AWS Management Console.

**AppConfig**

* **Overview**: AWS AppConfig is specifically used for configuration management of applications. It allows you to store and retrieve configuration data for your app (e.g., environment variables, feature flags).

**Parameter Store**

* **Overview**: AWS Systems Manager Parameter Store provides secure, scalable storage for configuration data and secrets. You can store sensitive data like database passwords or API keys, and retrieve them programmatically.

#### 3. **Change Management**

Change management is about controlling and automating changes to your environment to minimize disruptions and manage risk.

**Change Manager**

* **Overview**: Change Manager, a tool in AWS Systems Manager, is an enterprise change management framework for requesting, approving, implementing, and reporting on operational changes to your application configuration and infrastructure. From a single _delegated administrator account_, if you use AWS Organizations, you can manage changes across multiple AWS accounts and across AWS Regions.

**Automation**

* **Overview**: AWS Systems Manager Automation enables you to create and run automation workflows for tasks like patching, deployments, or troubleshooting. Automation helps you save time by reducing the need for manual intervention.

**Change Calendar**

* **Overview**: Change Calendar, a tool in AWS Systems Manager, allows you to set up date and time ranges when actions you specify (for example, in [Systems Manager Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html) runbooks) might or might not be performed in your AWS account. In Change Calendar, these ranges are called _events_.&#x20;

**Maintenance Windows**

* **Overview**: With Maintenance Windows, you can schedule actions on numerous other AWS resource types, such as Amazon Simple Storage Service (Amazon S3) buckets, Amazon Simple Queue Service (Amazon SQS) queues, AWS Key Management Service (AWS KMS) keys, and many more.

#### 4. **Node Management**

Node management focuses on managing your compute resources and ensuring compliance, patching, and configuration consistency.

**Fleet Manager**

* **Overview**: Fleet Manager provides a centralized console for managing a fleet of instances or servers. You can manage multiple EC2 instances or on-premises servers from one place, perform remote management tasks, and view inventory details.

**Compliance**

* **Overview**: Compliance features in AWS Systems Manager help ensure that your systems comply with internal or external policies and standards. You can use it to assess the compliance status of your infrastructure and manage remediation.

**Inventory**

* **Overview**: The Inventory feature collects detailed information about the resources in your environment (e.g., EC2 instances, applications, operating systems) and their configurations.

**Session Manager**

* **Overview**: Session Manager enables secure, auditable remote access to your EC2 instances and on-premises systems without needing to open inbound ports or manage SSH keys.

**Run Command**

* **Overview**: Run Command allows you to run remote commands on your instances or servers. You can execute scripts or commands on multiple instances simultaneously.

**State Manager**

* **Overview**: State Manager ensures that your EC2 instances or on-premises servers stay in a desired state. It automatically applies configuration settings (like ensuring a specific application version is installed) to instances and resources.

**Patch Manager**

* **Overview**: Patch Manager automates the process of patching your EC2 instances or on-premises servers. It allows you to define patch baselines, apply patches to instances, and even schedule when patches are applied.

**Distributor**

* **Overview**: AWS Systems Manager Distributor helps you distribute and install software packages across your managed instances. It integrates with other tools in Systems Manager, like Patch Manager and State Manager.

#### 5. **Shared Resources**

Shared resources in AWS Systems Manager are the underlying services and functionalities that can be used across multiple tools or environments to optimize management operations.
