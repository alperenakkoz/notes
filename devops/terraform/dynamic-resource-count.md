# Dynamic Resource Count (`for_each` & `count`)

The `for_each` and `count` meta-arguments create multiple instances from a single `resource` (or `module`) block based on runtime values, reducing duplicate code.

## Choosing Between `count` and `for_each`

| Aspect | `count` | `for_each` |
| --- | --- | --- |
| **Input type** | Whole number (`number`) | `map` or `set` of strings |
| **Instance reference** | `count.index` (zero-based integer) | `each.key` and `each.value` |
| **State address** | `aws_instance.web[0]` | `aws_instance.web["ui"]` |
| **Best for** | Conditional creation (`0` or `1`) or truly identical instances | Distinct instances or collections where items may be added/removed |
| **Removing a middle item** | Shifts indices and recreates subsequent resources | Destroys only the removed key's resource |

> **Warning:** Avoid using `count` with a `list` whose elements may be removed or reordered—shifting indices causes Terraform to destroy and recreate unaffected resources. Prefer `for_each` with `toset(...)` or a `map` instead.

> **Note:** A single `resource` or `module` block cannot specify both `count` and `for_each`. Additionally, the `count` value or `for_each` keys must be known at **plan time** (not derived from attributes only known after apply).

## `for_each`

`for_each` accepts a `map` or `set` and creates one resource instance per element, exposing `each.key` and `each.value`. Reference: [`for_each` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each).

In the example below, Terraform creates one `aws_instance` per element in `var.web_instances`, builds a map of private IPs using a [`for` expression](https://developer.hashicorp.com/terraform/language/expressions/for), and reads the `"ui"` instance directly by key:

```hcl
variable "web_instances" {
  type        = list(string)
  description = "A list of instances for the web application."
  default     = ["ui", "api", "db", "metrics"]
}

resource "aws_instance" "web" {
  for_each      = toset(var.web_instances)
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  tags = {
    Name = "web_${each.key}" # each.key == each.value for sets
  }
}

output "web_private_ips" {
  description = "Private IPs of the web instances."
  value = {
    for k, v in aws_instance.web : k => v.private_ip
  }
}

output "web_ui_public_ip" {
  description = "Public IP of the web UI instance."
  value       = aws_instance.web["ui"].public_ip
}
```

## `count`

`count` accepts a whole number and exposes `count.index` (zero-based). Reference: [`count` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/count).

A common pattern is combining `count` with a [conditional expression](https://developer.hashicorp.com/terraform/language/expressions/conditionals) to toggle a resource on or off (`1` if enabled, `0` if disabled):

```hcl
variable "enable_metrics" {
  description = "True if the metrics server should be deployed."
  type        = bool
  default     = true
}

resource "aws_instance" "metrics" {
  count         = var.enable_metrics ? 1 : 0
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  tags = {
    Name = "metrics-${count.index}"
  }
}
```

> **Tip:** Meta-arguments reduce boilerplate but add indirection—use them in moderation and add comments when the behavior is not immediately obvious.
