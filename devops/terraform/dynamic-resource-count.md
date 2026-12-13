# Dynamic Resource Count (`for_each` & `count`)

The `for_each` and `count` meta-arguments create multiple instances from a single `resource` (or `module`) block based on runtime values, reducing duplicate code.

* **If the resources are nearly *identical***, use `count`.
* **If arguments require *distinct* values** that cannot be derived from an integer index (or if items may be removed from the middle of a collection), use `for_each`.

## `for_each`

`for_each` accepts a `map` or `set` and creates one resource instance per element, exposing `each.key` and `each.value`.

In the example below, Terraform creates one `aws_instance` per element in `var.web_instances`, builds a map of private IPs using a [`for` expression](https://developer.hashicorp.com/terraform/language/expressions/for), and reads the `"ui"` instance directly by key:

```hcl
variable "web_instances" {
  type        = list(string)
  description = "A list of instances for the web application"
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
  description = "Private IPs of the web instances"
  value = {
    for k, v in aws_instance.web : k => v.private_ip
  }
}

output "web_ui_public_ip" {
  description = "Public IP of the web UI instance"
  value       = aws_instance.web["ui"].public_ip
}
```

## `count`

`count` accepts a whole number and exposes `count.index` (zero-based). Reference: [`count` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/count).

A common pattern is combining `count` with a [conditional expression](https://developer.hashicorp.com/terraform/language/expressions/conditionals) to conditionally create a resource (`1` if enabled, `0` if disabled):

```hcl
variable "enable_metrics" {
  description = "True if the metrics server should be deployed"
  type        = bool
  default     = true
}

resource "aws_instance" "web" {
  count         = var.enable_metrics ? 1 : 0 # or length(var.users)
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  tags = {
    Name = "metrics-${count.index}"
  }
}
```

> **Info:** Meta-arguments reduce boilerplate but add indirection—use them in moderation and add comments when the behavior is not immediately obvious.
