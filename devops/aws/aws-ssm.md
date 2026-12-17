# AWS Systems Manager (SSM)

**AWS Systems Manager (SSM)** is a unified operations hub for managing infrastructure, automating operational tasks, and maintaining security and compliance across Amazon EC2 instances, on-premises servers, and hybrid/multicloud resources.

Source: [AWS Systems Manager Pricing](https://aws.amazon.com/systems-manager/pricing/)

---

## Capability Groups Overview

| Group | Primary Goal | Key Capabilities |
| --- | --- | --- |
| **1. Operations Management** | Monitor operational health & resolve incidents | Explorer, OpsCenter |
| **2. Application Management** | Manage app config, parameters & context | Application Manager, AWS AppConfig, Parameter Store |
| **3. Change Management** | Control, schedule & automate changes | Change Manager, Automation, Change Calendar, Maintenance Windows |
| **4. Node Management** | Manage, patch & securely access instances | Fleet Manager, Compliance, Inventory, Session Manager, Run Command, State Manager, Patch Manager, Distributor |
| **5. Shared Resources** | Reusable templates shared across SSM | SSM Documents (JSON/YAML) |

---

## 1. Operations Management

Tools for monitoring operational health and troubleshooting issues across AWS resources.

* **Explorer**: Customizable dashboard that aggregates and visualizes operational data and insights across your AWS accounts and Regions.
* **OpsCenter**: Central workspace to view, investigate, and resolve operational work items (*OpsItems*) such as system failures, performance issues, and configuration drift.

---

## 2. Application Management

Tools for managing application resources, configurations, and parameters.

* **Application Manager**: Aggregates operational data, alarms, and runbooks from multiple AWS services in the context of your applications and clusters.
* **AWS AppConfig**: Creates, validates, and deploys application configurations (such as feature flags and runtime settings) safely with controlled rollouts.
* **Parameter Store**: Secure, hierarchical storage for configuration data and secrets (e.g., database connection strings, API keys), with **AWS KMS** encryption for `SecureString` parameters.

### Parameter Store vs. AWS AppConfig

| Feature | Parameter Store | AWS AppConfig |
| --- | --- | --- |
| **Primary Purpose** | Store hierarchical configuration values & secrets | Validate and safely roll out dynamic app configs & feature flags |
| **Secret Encryption** | Supports KMS-encrypted `SecureString` parameters | Focuses on configuration validation & gradual deployment |
| **Rollout Controls** | Immediate reads via API | Controlled rollouts with validation & automatic rollback |

---

## 3. Change Management

Tools for controlling and automating infrastructure changes to reduce risk and downtime.

| Capability | Purpose | Key Distinction |
| --- | --- | --- |
| **Change Manager** | Enterprise change-request workflow | Requests, approves, implements, and audits operational changes across single or multi-account AWS Organizations environments |
| **Automation** | Automated runbooks | Executes operational runbooks for patching, AMI building, deployments, and incident remediation |
| **Change Calendar** | Allow/block time windows | Defines date and time ranges (*events*) during which actions (such as [Systems Manager Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-automation.html) runbooks) are **allowed or blocked** |
| **Maintenance Windows** | Scheduled recurring tasks | Schedules recurring maintenance tasks on managed nodes and other AWS resources (e.g., Amazon S3, Amazon SQS, AWS KMS) |

---

## 4. Node Management

Tools for managing compute instances and enforcing patching, access, and configuration state.

### Remote Access, Execution & Desired State

| Capability | Purpose | Key Exam Distinction |
| --- | --- | --- |
| **Session Manager** | Interactive shell access | IAM-controlled, auditable shell access to EC2 and on-premises servers **without opening inbound ports, bastion hosts, or SSH keys** |
| **Run Command** | Ad-hoc remote execution | Runs scripts or commands remotely across multiple managed nodes simultaneously at scale |
| **State Manager** | Continuous desired state | Automatically applies configuration policies **on a schedule** to keep nodes in a defined state |
| **Patch Manager** | OS & app patching | Automates OS and application patching using **patch baselines** and schedules |
| **Distributor** | Software packaging | Packages, versions, and distributes software packages across managed nodes (integrates with State Manager and Run Command) |

### Fleet Visibility & Governance

* **Fleet Manager**: Unified console for managing fleets of EC2 instances and on-premises servers, performing remote tasks, and viewing node details.
* **Inventory**: Collects metadata from managed nodes, including OS details, installed applications, network configurations, and files.
* **Compliance**: Scans managed nodes against patch baselines and State Manager associations to report policy compliance.

---

## 5. Shared Resources

Reusable building blocks shared across Systems Manager capabilities—most notably **SSM Documents** (JSON or YAML templates that define actions for Run Command, Automation, and State Manager).

---

## Prerequisites for Managed EC2 Nodes (SAA-C03)

For an EC2 instance to be managed by Systems Manager (Session Manager, Patch Manager, Run Command):

1. **SSM Agent**: Installed and running on the instance (pre-installed on Amazon Linux 2/2023, Ubuntu, and Windows Server AMIs).
2. **IAM Instance Profile**: Attach an IAM role with the **`AmazonSSMManagedInstanceCore`** managed policy.
3. **Outbound HTTPS (`443`) Connectivity**: Needs outbound internet access (via IGW or NAT Gateway), **or**—for fully private/air-gapped subnets with no internet access—create **Interface VPC Endpoints** for:
   * `com.amazonaws.<region>.ssm`
   * `com.amazonaws.<region>.ssmmessages`
   * `com.amazonaws.<region>.ec2messages`

> **Tip:** On the exam, if a question asks how to grant shell access to EC2 instances in private subnets **without** opening port 22, managing SSH keys, or deploying bastion hosts, choose **SSM Session Manager** (with `AmazonSSMManagedInstanceCore` and the three Interface VPC Endpoints if there is no NAT Gateway).
