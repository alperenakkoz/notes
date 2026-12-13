# Terraform File Structure

Recommended file naming conventions for a Terraform configuration:

* `terraform.tf`: Single `terraform` block defining `required_version` and `required_providers`.
* `backend.tf`: [Backend configuration](https://developer.hashicorp.com/terraform/language/backend) for storing state.
* `providers.tf`: All `provider` blocks and configurations.
* `main.tf`: Primary `resource` and `data` source blocks.
* `variables.tf`: Input `variable` blocks (sorted alphabetically).
* `outputs.tf`: `output` blocks (sorted alphabetically).
* `locals.tf`: [Local values](https://developer.hashicorp.com/terraform/language/style#local-values) for computed/reused expressions.
* `override.tf` (or `*_override.tf`): [Override files](https://developer.hashicorp.com/terraform/language/files/override) loaded last by Terraform. Use sparingly and document in the original files, as overrides make configurations harder to reason about.
