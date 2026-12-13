# Terraform

**Terraform** is an Infrastructure as Code (IaC) tool by HashiCorp designed to provision and manage **immutable** infrastructure using **HashiCorp Configuration Language (HCL)**.

* **Declarative**: Define *what* end state you want; Terraform determines how to achieve it.
* **Idempotent**: Running the same configuration repeatedly converges to the same infrastructure state.
* **Infrastructure provisioning**: Unlike Ansible (primarily a configuration management tool), Terraform focuses on provisioning and orchestrating infrastructure across cloud and on-prem providers.
* **Licensing**: Source-available under BSL 1.1 (**OpenTofu** is the community-maintained open-source fork).

## Core Concepts

Terraform Core compares two inputs: your **configuration files** (desired state) and the **Terraform state** (known provisioned state).

### Configuration Files

Written in **HCL**, configuration files (`.tf`) describe the **desired state** of your infrastructure across one or more files and directories.

### Terraform State

[Terraform state](https://www.terraform.io/language/state) is a structured record mapping your configuration to real-world provisioned resources so Terraform knows **what to create, update, or destroy**.

State can be stored locally (`terraform.tfstate`) or in a remote backend. Remote backends support **state locking**, preventing concurrent runs from corrupting shared state.

### Providers

[Providers](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#version-constraint-syntax) are plugins that interact with target platforms (such as AWS, Azure, GCP, or Kubernetes) and expose their resource types.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.34.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  region = "eu-west-3"
  alias  = "second"
}

resource "aws_s3_bucket" "west_bucket" {
  provider = aws.second
  bucket   = "my-west-bucket"
}
```

### Data Sources and Outputs

* [Data sources](https://www.terraform.io/language/data-sources) query existing external resources or another Terraform state without managing their lifecycle.
* [Outputs](https://www.terraform.io/language/values/outputs) expose values from a configuration or module (for CLI inspection via `terraform output` or consumption by other configurations).

```hcl
output "<LABEL>" {
  value       = <EXPRESSION>
  description = "<STRING>"
  sensitive   = <true|false>
  ephemeral   = <true|false>
  depends_on  = [<REFERENCE>]

  precondition {
    condition     = <EXPRESSION>
    error_message = "<STRING>"
  }
}
```

```hcl
data "aws_ami" "example" {
  most_recent = true
  owners      = ["self"]

  tags = {
    Name   = "app-server"
    Tested = "true"
  }
}
```

```bash
terraform output
```

### Modules

[Modules](https://www.terraform.io/language/modules) are reusable containers of Terraform resources—similar to classes or libraries—that accept input variables and expose outputs. Official and community modules are hosted on the [Terraform Registry](https://registry.terraform.io/) (for example, the [AWS EKS module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)).

### Variables and Locals

* [Variables](https://www.terraform.io/language/values/variables) act like **function parameters**, letting you customize a module or configuration without modifying its source code.
* [Locals](https://www.terraform.io/language/values/locals) act like **internal local variables** for computing intermediate or reusable expressions.

### Functions

HCL includes a built-in library of [functions](https://www.terraform.io/language/functions) for transforming strings, collections, dates, encodings, and other values.

### Workspaces

Each configuration has a backend where state is stored. Persistent state belongs to a [workspace](https://www.terraform.io/language/state/workspaces) (starting with `default`). Backends supporting multiple named workspaces allow deploying separate state instances from the same configuration.

Wrapper tools such as [Terragrunt](https://github.com/gruntwork-io/terragrunt) or [Terraspace](https://github.com/boltops-tools/terraspace) can also help manage multi-environment layouts.

## Conditional Expressions

```hcl
condition ? true_val : false_val
```

Both result values should resolve to the same type (Terraform attempts automatic type conversion when possible).

## Resource Attribute References

```hcl
<resource_type>.<resource_name>.<attribute>
example = "a ${<resource_type>.<resource_name>.<attribute>}"
```

## Backends, State & Debugging Snippets

### S3 Remote Backend

Reference: [Backend Overview](https://developer.hashicorp.com/terraform/language/backend) | [Backend Type: `s3`](https://developer.hashicorp.com/terraform/language/backend/s3)

```hcl
terraform {
  backend "s3" {
    bucket = "remote-state"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}
```

### Moving State (`terraform state mv`)

Reference: [`terraform state mv`](https://developer.hashicorp.com/terraform/cli/commands/state/mv)

```bash
terraform state mv \
  -state="../base/terraform.tfstate" \
  -state-out="./terraform.tfstate" \
  aws_key_pair.name_of_it \
  aws_key_pair.name_of_it
```

### Importing & Debugging

* [Import existing infrastructure resources](https://developer.hashicorp.com/terraform/cli/import)
* [Enable logs to debug Terraform](https://developer.hashicorp.com/terraform/internals/debugging)

```bash
export TF_LOG=TRACE
```
