# Terraform

Terraform is designed to work with **immutable** infrastructure which (generally) doesn’t change after provisioning and conveniently doesn’t require any of that.

Terraform uses **Hashicorp Configuration Language (HCL).**

* **Automate and manage infrastructure**
* **Open source**
* **Declarative** = define **what** end results you want
* Main difference from Ansible is that Ansible is mainly configuration tool. Terraform mainly infrastructure provisioning tool and more advenced in orchestration.
* **idempotency**

### Core Concepts <a href="#id-262d" id="id-262d"></a>

Core takes 2 inputs; TF-Config and Terraform state.

#### Configuration files <a href="#id-911d" id="id-911d"></a>

It is a complete document written in the **HCL language** that tells Terraform how to manage a given collection of infrastructure. A configuration can consist of multiple files and directories. It represents the **desired state** of resources and does not represent the actual **provisioned resources**.

#### Terraform state <a href="#id-327a" id="id-327a"></a>

Think of [Terraform state](https://www.terraform.io/language/state) as a special database where the tool stores what it knows about your provisioned resources. State allows Terraform to know **when and where to make changes described in configuration files.**

Terraform state can be stored locally and in remote storage. When Terraform runs, it locks the remote state so it can’t be modified by other users while the infrastructure is being provisioned; this prevents state errors that can occur when two or more engineers modify the same resources at the same time.

#### Providers <a href="#id-0eca" id="id-0eca"></a>

**Each handle the interactions with specific platform** like AWS or Azure. A provider allows you to address resources specific to them.

It is important to note that even mature providers don’t have some resources offered by their corresponding native services.

[https://developer.hashicorp.com/terraform/language/expressions/version-constraints#version-constraint-syntax](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#version-constraint-syntax)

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
  region  = "us-east-1"
}

provider "aws" {
  region  = "eu-west-3"
  alias   = "second"
}

#to access
resource "aws_s3_bucket" "west_bucket" {
  provider = aws.second
  bucket   = "nameee"
}

```

#### Data sources and outputs <a href="#f761" id="f761"></a>

Terraform [data sources](https://www.terraform.io/language/data-sources) encompass various queries that Terraform can execute to get the necessary information from outside of Terraform itself, another configuration or some function.

So, how a data source gets some data from another Terraform state? That state needs to have defined [outputs](https://www.terraform.io/language/values/outputs). Outputs are also used in modules.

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
  owners = ["self"]
  tags = {
    Name   = "app-server"
    Tested = "true"
  }
}

```

```
terraform output
```

#### Modules <a href="#id-9762" id="id-9762"></a>

Terraform [modules](https://www.terraform.io/language/modules) are basically classes. They can make your code reusable in multiple configurations. Need to provision EKS clusters for Application A and Application B? Use [the official module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)!

A module usually needs you to provide the necessary variables. It then uses its own configuration with predefined providers and resources to quickly provision the specified infrastructure piece, while also providing useful outputs.

Modules are, again, [plentiful](https://registry.terraform.io/) and are developed by a massive worldwide community.

#### Variables and locals <a href="#id-5851" id="id-5851"></a>

You can think Terraform [variables](https://www.terraform.io/language/values/variables) as _function arguments_. They let you customize aspects of Terraform modules without altering the module’s own source code. This allows you to share modules across different Terraform configurations, making your module composable and reusable.

[Locals](https://www.terraform.io/language/values/locals) are simply transformed values used by a module or configuration. You can think of them as temporary local variables of a function needed for it to work properly.

#### Functions <a href="#fe65" id="fe65"></a>

HCL, as most other languages, provides a standard library of [functions](https://www.terraform.io/language/functions) you can use to make mutations to variables and any other data you need to pass around.

#### Workspaces <a href="#e4e0" id="e4e0"></a>

Each Terraform configuration has an associated backend that defines how operations are executed and where persistent data such as the Terraform state are stored.

The persistent data stored in the backend belongs to a [workspace](https://www.terraform.io/language/state/workspaces). Initially the backend has only one workspace, called “default”, and thus there is only one Terraform state associated with that configuration. Certain backends support multiple named workspaces, allowing multiple states to be associated with a single configuration. The configuration still has only one backend, but multiple distinct instances of that configuration to be deployed without configuring a new backend or changing authentication credentials.

You can also use an additional tool like [Terraspace](https://github.com/boltops-tools/terraspace) or [Terragrunt](https://github.com/gruntwork-io/terragrunt).



### Conditional Expressions <a href="#id-1603" id="id-1603"></a>

```hcl
condition ? true_val : false_val
```

The two result values may be of any type, but they must both be of the _same_ type so that Terraform can determine what type the whole conditional expression will return without knowing the condition value.

If the two result expressions don’t produce the same type then Terraform will attempt to find a type that they can both convert to, and make those conversions automatically if so.

#### [Backend block configuration overview | Terraform | HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend) <a href="#adf0" id="adf0"></a>

#### [terraform state mv command reference | Terraform | HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/state/mv) <a href="#c9aa" id="c9aa"></a>

```bash
terraform state mv `
  -state="../base/terraform.tfstate" `
  -state-out="./terraform.tfstate" `
  aws_key_pair.name_of_it `
  aws_key_pair.name_of_it
```

#### [Backend Type: s3 | Terraform | HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3) <a href="#e984" id="e984"></a>

```hcl
terraform {
  backend "s3" {
    key = "terraform.tfstate"
    region = "us-east-1"
    bucket = "remote-state"

  }
}
```

#### [Import existing infrastructure resources | Terraform | HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/import) <a href="#id-42c8" id="id-42c8"></a>

#### [Enable logs to debug Terraform | Terraform | HashiCorp Developer](https://developer.hashicorp.com/terraform/internals/debugging) <a href="#id-3c48" id="id-3c48"></a>

```bash
TF_LOG=TRACE
```



```
<resource_type>.<resource_name>.<attribute>
example = "a ${<resource_type>.<resource_name>.<attribute>}"
```
