# Terraform Style Guide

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

## Code Style

* Run `terraform fmt` and `terraform validate` before committing.
* Use a linter such as [TFLint](https://github.com/terraform-linters/tflint) to enforce team conventions.
* Use nouns for resource names and **do not repeat the resource type in the name** (e.g., `aws_instance.web`, not `aws_instance.web_instance`).
* **Use underscores** (`snake_case`) to separate words in identifiers.
* Include a `type` and `description` on every variable, and a `description` on every output.
* Avoid overusing variables and local values.
* Always include a default (unaliased) provider configuration.
* Use `count` and `for_each` judiciously.

## Code Formatting

* Indent with **two spaces** per nesting level.
* Align `=` signs for consecutive single-line arguments at the same level:

```hcl
ami           = "abc123"
instance_type = "t2.micro"
```

* Place meta-arguments like `count`/`for_each` at the **top** of a resource block and `lifecycle` at the **bottom**:

```hcl
resource "aws_instance" "example" {
  # Meta-argument first
  count = 2

  ami           = "abc123"
  instance_type = "t2.micro"

  network_interface {
    # ...
  }

  # Meta-argument block last
  lifecycle {
    create_before_destroy = true
  }
}
```

## Formatting & Validation

* `terraform fmt`: Automatically formats `.tf` files to canonical style. Runs in the current directory by default; pass `-recursive` to format subdirectories.
* `terraform validate`: Verifies syntax, internal consistency, and argument types without accessing remote state or provider APIs (it does not verify whether provider-specific values like an AMI ID exist).
