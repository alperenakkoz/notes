# Terraform Variables

Input variables parameterize Terraform configurations and modules so the same code can be reused across environments without modification.

Reference: [HashiCorp Developer — Input Variables](https://developer.hashicorp.com/terraform/language/values/variables)

## Best Practices

* Always define a `type` and `description` for every variable.
* Provide a sensible `default` only when the variable is truly optional.
* Set `nullable = false` when callers must not pass `null` to override a default.
* Add [custom validation rules](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules) when constraints go beyond basic type checks.
* Use `sensitive = true` or `ephemeral = true` for secrets (see [Handling Secrets](#handling-secrets-sensitive-vs-ephemeral) below).

## Variable Types

| Type | Category | Example | Notes |
| --- | --- | --- | --- |
| [`string`](https://developer.hashicorp.com/terraform/language/expressions/types#string) | Primitive | `"hello"` | Unicode text |
| [`number`](https://developer.hashicorp.com/terraform/language/expressions/types#number) | Primitive | `15`, `6.283185` | Integers or floating-point numbers |
| [`bool`](https://developer.hashicorp.com/terraform/language/expressions/types#bool) | Primitive | `true`, `false` | Boolean flags |
| [`list(T)`](https://developer.hashicorp.com/terraform/language/expressions/types#list) / `tuple([...])` | Collection / Structural | `["us-west-1a", "us-west-1c"]` | Ordered, zero-indexed sequence |
| [`set(T)`](https://developer.hashicorp.com/terraform/language/expressions/types#set) | Collection | `toset(["a", "b"])` | Unordered collection of unique values (ideal for `for_each`) |
| [`map(T)`](https://developer.hashicorp.com/terraform/language/expressions/types#map) / `object({...})` | Collection / Structural | `{ name = "Mabel", age = 52 }` | Key-value pairs (`object` supports mixed attribute types and `optional()`) |
| [`null`](https://developer.hashicorp.com/terraform/language/expressions/types#null) | Special | `null` | Represents absence/omission; setting a resource argument to `null` behaves as if omitted |

## Handling Secrets: `sensitive` vs. `ephemeral`

| Attribute | Effect on CLI Output | Stored in State / Plan? | When to Use |
| --- | --- | --- | --- |
| `sensitive = true` | Redacted (`(sensitive value)`) | **Yes** (plain text in state) | Passwords, tokens, or keys required by standard resource attributes |
| `ephemeral = true` *(Terraform 1.10+)* | Redacted | **No** (never persisted to state or plan) | Short-lived credentials or secrets passed to `ephemeral` resources or write-only arguments (`_wo`, *Terraform 1.11+*) |

> **Warning:** Marking a variable `sensitive = true` only hides it from CLI logs—it is **still stored in plain text in the state file**. Whenever supported by your provider, prefer `ephemeral = true` variables paired with write-only (`_wo`) resource arguments. See [Secrets Management](https://developer.hashicorp.com/terraform/language/style#secrets-management).

## Custom Validation Example

```hcl
variable "web_instance_count" {
  type        = number
  description = "Number of web instances to deploy (minimum 2)."
  nullable    = false

  validation {
    condition     = var.web_instance_count > 1
    error_message = "This application requires at least two web instances."
  }
}
```

## Variable Precedence (Highest to Lowest)

| Rank | Variable Source |
| --- | --- |
| 1 (Highest) | CLI `-var` and `-var-file` flags *(later flags override earlier ones)* |
| 2 | `*.auto.tfvars` and `*.auto.tfvars.json` *(loaded in lexical order)* |
| 3 | `terraform.tfvars.json` |
| 4 | `terraform.tfvars` |
| 5 | Environment variables (`TF_VAR_<name>`) |
| 6 (Lowest) | `default` values in `.tf` files |

> **Note:** If a variable has no `default` and is not supplied by any of the sources above, Terraform prompts interactively during `plan`/`apply` (unless `TF_INPUT=false` or `-input=false` is set, in which case it fails with an error).
