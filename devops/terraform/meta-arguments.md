# Meta-Arguments

Source: [HashiCorp Developer — Resource Meta-Arguments](https://developer.hashicorp.com/terraform/language/meta-arguments)

Meta-arguments are special arguments supported by all `resource` blocks (and many `module` blocks) that change how Terraform manages resource lifecycles, dependencies, and multiplicity.

## `lifecycle`

Reference: [The `lifecycle` Meta-Argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

Customizes how Terraform creates, updates, and destroys a resource:

* [`create_before_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#create_before_destroy) (`bool`): Creates the replacement resource before destroying the existing one (useful to minimize downtime).
* [`prevent_destroy`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#prevent_destroy) (`bool`): Causes Terraform to reject any plan that would destroy the resource (protects critical infrastructure like databases).
* [`ignore_changes`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#ignore_changes) (`list` of attribute names, or `all`): Tells Terraform to ignore drift on specified attributes modified outside Terraform.
* [`replace_triggered_by`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle#replace_triggered_by) (`list` of resource or attribute references): Forces replacement of the resource whenever any referenced resource or attribute changes.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.webapp.id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    ignore_changes        = [tags]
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

## Other Meta-Arguments

* `count` and `for_each`: Create multiple instances from a single block (see [Dynamic Resource Count](dynamic-resource-count.md)).
* `provider`: Select a non-default aliased provider configuration (see [Provider Aliasing](provider-aliasing.md)).
