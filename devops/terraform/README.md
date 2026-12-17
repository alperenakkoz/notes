# Terraform

**Terraform** is an Infrastructure as Code (IaC) tool by HashiCorp for provisioning and managing **immutable** infrastructure using **HashiCorp Configuration Language (HCL)**.

* **Declarative**: Define *what* end state you want; Terraform determines how to achieve it.
* **Idempotent**: Running the same configuration repeatedly converges to the same infrastructure state.
* **Infrastructure provisioning**: Unlike Ansible (primarily a configuration management tool), Terraform focuses on provisioning and orchestrating infrastructure across cloud and on-premises providers.
* **Licensing**: Source-available under BSL 1.1. **[OpenTofu](https://opentofu.org/)** is the Linux Foundation-hosted, community-maintained open-source fork (MPL 2.0) that remains largely syntax- and workflow-compatible.

## Core Concepts

Terraform Core compares two inputs: your **configuration files** (desired state) and the **Terraform state** (known provisioned state), then builds a dependency graph to calculate the minimal execution plan.

### Configuration Files

Written in **HCL**, configuration files (`.tf`) describe the **desired state** of your infrastructure across one or more files and directories.

### Terraform State

[Terraform state](https://developer.hashicorp.com/terraform/language/state) is a structured record mapping your configuration to real-world provisioned resources so Terraform knows **what to create, update, or destroy**.

State can be stored locally (`terraform.tfstate`) or in a remote backend. Remote backends support **state locking**, preventing concurrent runs from corrupting shared state.

### Providers

[Providers](https://developer.hashicorp.com/terraform/language/providers) are plugins that interact with target platforms (such as AWS, Azure, GCP, or Kubernetes) and expose their resource types, data sources, and ephemeral resources. Use [version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#version-constraint-syntax) (such as `~>`) to avoid unexpected breaking upgrades:

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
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

### Data Sources, Ephemeral Resources, and Outputs

* [Data sources](https://developer.hashicorp.com/terraform/language/data-sources) query existing external resources or another Terraform state without managing their lifecycle.
* [Ephemeral resources](https://developer.hashicorp.com/terraform/language/resources/ephemeral) *(Terraform 1.10+)* fetch short-lived values (such as temporary credentials or Secrets Manager secrets) during a run **without persisting them to state or plan files**. They pair with **write-only arguments** (`_wo` attributes, *Terraform 1.11+*) to pass secrets safely to managed resources.
* [Outputs](https://developer.hashicorp.com/terraform/language/values/outputs) expose values from a configuration or module (for CLI inspection via `terraform output` or consumption by other configurations).

```hcl
data "aws_ami" "example" {
  most_recent = true
  owners      = ["self"]

  tags = {
    Name   = "app-server"
    Tested = "true"
  }
}

output "ami_id" {
  value       = data.aws_ami.example.id
  description = "ID of the latest tested app-server AMI."
  sensitive   = false
  ephemeral   = false # Set true (Terraform 1.10+) for child-module outputs that must not persist in state

  precondition {
    condition     = data.aws_ami.example.id != ""
    error_message = "No matching AMI was found."
  }
}
```

```bash
terraform output
```

### Modules

[Modules](https://developer.hashicorp.com/terraform/language/modules) are reusable containers of Terraform resources—similar to libraries—that accept input variables and expose outputs. Official and community modules are hosted on the [Terraform Registry](https://registry.terraform.io/) (for example, the [AWS EKS module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)).

Use the built-in [`terraform test`](https://developer.hashicorp.com/terraform/language/tests) framework *(Terraform 1.6+)* with `.tftest.hcl` files to write unit and integration tests for modules.

### Variables and Locals

* [Variables](https://developer.hashicorp.com/terraform/language/values/variables) act like **function parameters**, letting you customize a module or configuration without modifying its source code (see [Variables](variables/README.md)).
* [Locals](https://developer.hashicorp.com/terraform/language/values/locals) act like **internal local variables** for computing intermediate or reusable expressions.

### Functions

HCL includes a built-in library of [functions](https://developer.hashicorp.com/terraform/language/functions) for transforming strings, collections, dates, encodings, and other values.

### Workspaces

Each configuration has a backend where state is stored. Persistent state belongs to a [workspace](https://developer.hashicorp.com/terraform/language/state/workspaces) (starting with `default`). Backends supporting multiple named workspaces allow deploying separate state instances from the same configuration.

Orchestration tools such as [Terragrunt](https://github.com/gruntwork-io/terragrunt) or [HCP Terraform Stacks](https://developer.hashicorp.com/terraform/language/stacks) can also help manage multi-environment layouts.

## Expressions Quick Reference

### Conditional Expressions

```hcl
condition ? true_val : false_val
```

Both result values should resolve to the same type (Terraform attempts automatic type conversion when possible).

### Resource Attribute References

```hcl
<resource_type>.<resource_name>.<attribute>
example = "a ${<resource_type>.<resource_name>.<attribute>}"
```

## Backends, State & Refactoring

### S3 Remote Backend

Reference: [Backend Overview](https://developer.hashicorp.com/terraform/language/backend) | [Backend Type: `s3`](https://developer.hashicorp.com/terraform/language/backend/s3)

```hcl
terraform {
  backend "s3" {
    bucket       = "remote-state"
    key          = "terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # Native S3 state locking (Terraform 1.10+, GA in 1.11+)
  }
}
```

> **Note:** Native S3 state locking (`use_lockfile = true`) uses S3 conditional writes and replaces the deprecated `dynamodb_table` locking mechanism, removing the need to provision a separate DynamoDB table.

### Declarative State Refactoring & Importing

Prefer declarative HCL blocks over imperative `terraform state` CLI commands so changes are reviewed in version control and applied safely in CI/CD:

| Block | Introduced | Purpose | Replaces |
| --- | --- | --- | --- |
| [`moved`](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring#moved-block-syntax) | 1.1+ | Rename resources or move them into/out of modules without destroying them | `terraform state mv` |
| [`import`](https://developer.hashicorp.com/terraform/language/import) | 1.5+ | Bring existing cloud infrastructure under Terraform management (supports `-generate-config-out`) | `terraform import` |
| [`removed`](https://developer.hashicorp.com/terraform/language/resources/syntax#removing-resources) | 1.7+ | Remove a resource from state without destroying the real object (`lifecycle { destroy = false }`) | `terraform state rm` |

```hcl
moved {
  from = aws_instance.old_name
  to   = aws_instance.new_name
}

import {
  to = aws_s3_bucket.existing
  id = "my-existing-bucket-name"
}

removed {
  from = aws_instance.legacy

  lifecycle {
    destroy = false
  }
}
```

For ad-hoc local state migrations between separate state files, [`terraform state mv`](https://developer.hashicorp.com/terraform/cli/commands/state/mv) is still available:

```bash
terraform state mv \
  -state="../base/terraform.tfstate" \
  -state-out="./terraform.tfstate" \
  aws_key_pair.name_of_it \
  aws_key_pair.name_of_it
```

### Debugging

Reference: [Enable logs to debug Terraform](https://developer.hashicorp.com/terraform/internals/debugging)

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="./terraform.log"
```
