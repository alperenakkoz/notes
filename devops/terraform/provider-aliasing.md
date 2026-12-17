# Provider Aliasing

**Provider aliasing** lets you define multiple `provider` blocks for the same provider—commonly used to provision resources across multiple cloud accounts, IAM roles, or regions within a single configuration.

Reference: [HashiCorp Developer — `alias`: Multiple Provider Configurations](https://developer.hashicorp.com/terraform/language/providers/configuration#alias-multiple-provider-configurations)

## Define Default and Aliased Providers

Always include a default (unaliased) provider block, then add `alias` to any additional configurations:

```hcl
terraform {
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
  alias  = "west"
  region = "us-west-2"
}
```

## Reference an Aliased Provider in Resources

Use the `provider` meta-argument with `<PROVIDER>.<ALIAS>`:

```hcl
resource "aws_instance" "example" {
  provider      = aws.west
  ami           = data.aws_ami.west_webapp.id
  instance_type = "t3.micro"
}
```

## Pass Aliased Providers to a Child Module

Pass the provider mapping via the `providers` meta-argument in the `module` block:

```hcl
module "aws_vpc" {
  source = "./modules/aws_vpc"

  providers = {
    aws = aws.west
  }
}
```

If a child module itself requires multiple provider configurations (for example, both a primary and replica provider), declare `configuration_aliases` in the child module's `required_providers` block:

```hcl
# Inside ./modules/replication/terraform.tf
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = "~> 6.0"
      configuration_aliases = [aws.primary, aws.replica]
    }
  }
}
```

> **Note (AWS Provider v6.x):** Starting with `hashicorp/aws` **v6.0**, most AWS resources support an inline per-resource `region` argument directly. For simple multi-region AWS deployments within the same account, you can override `region` on individual resources without defining extra provider aliases—reserving aliases for multi-account setups, distinct IAM roles/credentials, or providers that do not support per-resource region overrides.
