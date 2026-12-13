# Provider Aliasing

**Provider aliasing** lets you define multiple `provider` blocks for the same provider—commonly used to provision resources across multiple regions or accounts within a single configuration.

## Define Default and Aliased Providers

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}
```

## Reference an Aliased Provider

```hcl
resource "aws_instance" "example" {
  provider = aws.west
  # ...
}

module "aws_vpc" {
  source = "./aws_vpc"
  providers = {
    aws = aws.west
  }
}
```
