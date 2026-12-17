# Meta-Arguments

Meta-arguments are special arguments supported by all `resource` blocks (and many `module` blocks) that change how Terraform manages resource lifecycles, dependencies, provider selection, and multiplicity.

Reference: [HashiCorp Developer — Resource Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments)

## Overview

| Meta-Argument | Supported On | Purpose |
| --- | --- | --- |
| `depends_on` | `resource`, `data`, `module`, `output` | Declare explicit dependencies not inferred from attribute references |
| `count` | `resource`, `data`, `module` | Create a fixed number of instances indexed by `count.index` ([details](dynamic-resource-count.md)) |
| `for_each` | `resource`, `data`, `module` | Create one instance per item in a `map` or `set` ([details](dynamic-resource-count.md)) |
| `provider` / `providers` | `resource`, `data`, `module` | Select a non-default aliased provider configuration ([details](provider-aliasing.md)) |
| `lifecycle` | `resource`, `data` *(conditions only)* | Customize create/update/destroy behavior and custom validation checks |

## `lifecycle`

Reference: [The `lifecycle` Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

Customizes how Terraform creates, updates, validates, and destroys a resource:

| Argument / Block | Type | Purpose |
| --- | --- | --- |
| [`create_before_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#create_before_destroy) | `bool` | Creates the replacement resource before destroying the existing one (minimizes downtime) |
| [`prevent_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#prevent_destroy) | `bool` | Rejects any plan that would destroy the resource (protects stateful resources like databases) |
| [`ignore_changes`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#ignore_changes) | `list` or `all` | Ignores drift on specified attributes modified outside Terraform |
| [`replace_triggered_by`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#replace_triggered_by) | `list` | Forces replacement of this resource whenever any referenced resource or attribute changes |
| [`precondition` / `postcondition`](https://developer.hashicorp.com/terraform/language/expressions/custom-conditions#preconditions-and-postconditions) | `block` | Validates assumptions before creating/updating or guarantees after applying *(Terraform 1.2+)* |
| `action_trigger` | `block` | Invokes a declarative `action` block on lifecycle events *(Terraform 1.14+)* |

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [tags]

    precondition {
      condition     = data.aws_ami.webapp.architecture == "x86_64"
      error_message = "The selected AMI must be for the x86_64 architecture."
    }
  }
}
```

## `depends_on`

Explicitly defines dependencies between resources that do not directly reference each other's attributes, ensuring Terraform creates them in the required order (and destroys them in reverse order).

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  depends_on = [aws_iam_role_policy.app_policy]
}
```

> **Tip:** Only use `depends_on` for hidden dependencies (such as IAM permissions that must propagate before a resource starts). Prefer implicit dependencies via attribute references whenever possible so Terraform can optimize parallelism.

## Related Top-Level Lifecycle & Refactoring Blocks

While not meta-arguments inside a `resource` block, these top-level HCL blocks manage state lifecycle declaratively:

* [`moved`](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring#moved-block-syntax) *(Terraform 1.1+)*: Refactor resource or module addresses without destroying infrastructure.
* [`import`](https://developer.hashicorp.com/terraform/language/import) *(Terraform 1.5+)*: Adopt existing cloud resources into Terraform state.
* [`removed`](https://developer.hashicorp.com/terraform/language/resources/syntax#removing-resources) *(Terraform 1.7+)*: Stop managing a resource without destroying it (`lifecycle { destroy = false }`).
