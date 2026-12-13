# Terraform Variables

## Best Practices

* Always define a `type` and `description` for every variable.
* Provide a sensible `default` if the variable is optional.
* Mark secrets (passwords, API keys) with `sensitive = true` to redact them from `plan`/`apply` output. Note that sensitive values are still stored in plain text in state—see [Secrets Management](https://developer.hashicorp.com/terraform/language/style#secrets-management).
* Add [custom validation rules](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules) when constraints go beyond basic type checks.

## Variable Types

* [`string`](https://developer.hashicorp.com/terraform/language/expressions/types#string): Unicode text, e.g., `"hello"`.
* [`number`](https://developer.hashicorp.com/terraform/language/expressions/types#number): Integers or floats, e.g., `15`, `6.283185`.
* [`bool`](https://developer.hashicorp.com/terraform/language/expressions/types#bool): `true` or `false`.
* [`list`](https://developer.hashicorp.com/terraform/language/expressions/types#list) (or `tuple`): Ordered, zero-indexed sequence, e.g., `["us-west-1a", "us-west-1c"]`.
* [`set`](https://developer.hashicorp.com/terraform/language/expressions/types#set): Unordered collection of unique values.
* [`map`](https://developer.hashicorp.com/terraform/language/expressions/types#map) (or `object`): Key-value pairs, e.g., `{ name = "Mabel", age = 52 }`.
* [`null`](https://developer.hashicorp.com/terraform/language/expressions/types#null): Represents absence/omission; setting a resource argument to `null` behaves as if it were omitted (useful in conditionals).

## Custom Validation Example

```hcl
variable "web_instance_count" {
  type        = number
  description = "Number of web instances to deploy (minimum 2)."

  validation {
    condition     = var.web_instance_count > 1
    error_message = "This application requires at least two web instances."
  }
}
```

## Variable Precedence (Highest to Lowest)

| Rank | Variable Source |
| --- | --- |
| 1 (Highest) | CLI `-var` and `-var-file` flags (later flags override earlier ones) |
| 2 | `*.auto.tfvars` and `*.auto.tfvars.json` *(loaded alphabetically)* |
| 3 | `terraform.tfvars.json` |
| 4 | `terraform.tfvars` |
| 5 | Environment variables (`TF_VAR_<name>`) |
| 6 (Lowest) | `default` values in `.tf` files |
