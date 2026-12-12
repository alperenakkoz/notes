# Variables

#### Variables <a href="#id-41a5" id="id-41a5"></a>

* Define a `type` and a `description` for every variable.
* If the variable is optional, define a reasonable `default`.
* For sensitive variables, such as passwords and private keys, set the `sensitive` parameter to `true`. Remember that Terraform will still store this value in plain text in its state, but it will not display it when you run `terraform plan` or `terraform apply`. Refer to [secrets management](https://developer.hashicorp.com/terraform/language/style#secrets-management) for more information on how to securely handle sensitive values.
* Use [input variable validation](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules) to create additional rules for your variable values in addition to Terraform’s type validation.
* Types
  * [`string`](https://developer.hashicorp.com/terraform/language/expressions/types#string): a sequence of Unicode characters representing some text, like `"hello"`.
  * [`number`](https://developer.hashicorp.com/terraform/language/expressions/types#number): a numeric value. The `number` type can represent both whole numbers like `15` and fractional values like `6.283185`.
  * [`bool`](https://developer.hashicorp.com/terraform/language/expressions/types#bool): a boolean value, either `true` or `false`. `bool` values can be used in conditional logic.
  * [`list`](https://developer.hashicorp.com/terraform/language/expressions/types#list) (or `tuple`): a sequence of values, like `["us-west-1a", "us-west-1c"]`. Identify elements in a list with consecutive whole numbers, starting with zero.
  * [`set`](https://developer.hashicorp.com/terraform/language/expressions/types#set): a collection of unique values that do not have any secondary identifiers or ordering.
  * [`map`](https://developer.hashicorp.com/terraform/language/expressions/types#map) (or `object`): a group of values identified by named labels, like `{name = "Mabel", age = 52}`.
  * [`null`](https://developer.hashicorp.com/terraform/language/expressions/types#null): a value that represents _absence_ or _omission._ If you set an argument of a resource to `null`, Terraform behaves as though you had completely omitted it — it will use the argument's default value if it has one, or raise an error if the argument is mandatory. `null` is most useful in conditional expressions, so you can dynamically omit an argument if a condition isn't met.

```hcl
variable "web_instance_count" {
  type        = number
  description = "Number of web instances to deploy. This application requires at least two instances."

  validation {
    condition     = var.web_instance_count > 1
    error_message = "This application requires at least two web instances."
  }
}
```

**Terraform variable precedence order (highest to lowest)**

| Precedence Rank | Variable Source                                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| 1 (Highest)     | <p>CLI <code>-var</code> flag<br>CLI <code>-var-file</code> flag<br></p>                                             |
| 2               | <p><code>*.auto.tfvars</code> files<br><code>*.auto.tfvars.json</code> files<br><em>(loaded alphabetically)</em></p> |
| 3               | `terraform.tfvars.json`                                                                                              |
| 4               | `terraform.tfvars`                                                                                                   |
| 5               | Environment variables (`TF_VAR_`)                                                                                    |
| 6 (Lowest)      | Default values in `.tf` files                                                                                        |

<br>
