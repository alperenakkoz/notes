# Terraform Style Guide

Conventions for writing clean, consistent, and maintainable HCL configurations.

Reference: [HashiCorp Developer — Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)

## HCL Syntax Basics

```hcl
# Arguments assign a value to a name
image_id = "abc123"

# Blocks are containers for arguments and nested blocks
# Each block type specifies how many labels follow the type keyword
resource "aws_instance" "example" {
  ami = "abc123"

  network_interface {
    # ...
  }
}

# Identifiers can contain letters, digits, underscores (_), and hyphens (-),
# and must not start with a digit.

# Single-line comment (preferred)
// Single-line comment
/* Multi-line comment */
```

## Naming & Code Style

| Practice | Good | Avoid |
| --- | --- | --- |
| Use `snake_case` for identifiers | `aws_instance.web_server` | `aws_instance.webServer` or `web-server` |
| Use nouns; don't repeat the resource type | `aws_instance.web` | `aws_instance.web_instance` |
| Document variables and outputs | `type` + `description` on every variable | Undocumented or untyped inputs |
| Always include a default provider | One unaliased `provider "aws" {}` | Only aliased providers |

Additional guidelines:

* Run `terraform fmt` and `terraform validate` before committing (or `tofu fmt` / `tofu validate` when using OpenTofu).
* Use a linter such as [TFLint](https://github.com/terraform-linters/tflint) to catch provider-specific issues and enforce team conventions.
* Avoid overusing variables and `locals` when a clear literal or direct reference is simpler.
* Use `count` and `for_each` judiciously, preferring `for_each` over `count` for collections.

## Code Formatting & Block Ordering

* Indent with **two spaces** per nesting level.
* Align `=` signs for consecutive single-line arguments at the same level:

```hcl
ami           = "abc123"
instance_type = "t3.micro"
```

* Place meta-arguments like `count` / `for_each` at the **top** of a resource block, and `depends_on` / `lifecycle` at the **bottom**:

```hcl
resource "aws_instance" "example" {
  # Meta-argument first
  count = 2

  ami           = "abc123"
  instance_type = "t3.micro"

  network_interface {
    # ...
  }

  # Meta-argument blocks last
  lifecycle {
    create_before_destroy = true
  }
}
```

## Formatting, Validation & Testing

| Command | Purpose |
| --- | --- |
| `terraform fmt -recursive` | Automatically formats `.tf` files across the directory tree to canonical style |
| `terraform fmt -recursive -check` | Checks formatting without modifying files (exits non-zero in CI if unformatted) |
| `terraform validate` | Verifies syntax, internal consistency, and argument types without accessing remote state or provider APIs |
| `terraform test` | Executes native module tests in `*.tftest.hcl` *(Terraform 1.6+)* |

> **Note:** `terraform validate` checks syntax and type safety locally—it does **not** verify whether provider-specific values (like an AMI ID or IAM role ARN) exist in your cloud account.
