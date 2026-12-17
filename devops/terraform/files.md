# Terraform File Structure

Terraform loads all `.tf` files in the working directory as a single logical module. Following standard file naming conventions keeps configurations predictable and easy to navigate.

Reference: [HashiCorp Developer — Terraform Style Guide (File Names)](https://developer.hashicorp.com/terraform/language/style#file-names)

## Standard Configuration Files

| File | Purpose |
| --- | --- |
| `terraform.tf` | Single `terraform` block defining `required_version` and `required_providers` |
| `backend.tf` | [Backend configuration](https://developer.hashicorp.com/terraform/language/backend) for remote state storage (can alternatively live in `terraform.tf`) |
| `providers.tf` | All `provider` blocks and provider aliases |
| `main.tf` | Primary `resource` and `data` source blocks (split into domain-specific files like `network.tf` or `iam.tf` as the project grows) |
| `variables.tf` | Input `variable` declarations (sorted alphabetically) |
| `outputs.tf` | `output` declarations (sorted alphabetically) |
| `locals.tf` | [Local values](https://developer.hashicorp.com/terraform/language/values/locals) for computed or reused expressions |
| `data.tf` | Optional dedicated file for `data` source blocks when there are many |
| `override.tf` / `*_override.tf` | [Override files](https://developer.hashicorp.com/terraform/language/files/override) merged last on top of matching blocks in regular `.tf` files |

> **Warning:** Use `override.tf` sparingly and document its existence in the original files—overrides silently alter block arguments and make configurations harder to reason about.

## Supporting & Generated Files

| File / Pattern | Purpose | Commit to Git? |
| --- | --- | --- |
| `.terraform.lock.hcl` | [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) pinning exact provider versions and checksums | Yes (root modules) |
| `terraform.tfvars` / `*.auto.tfvars` | Variable value definitions loaded automatically by Terraform | Only if non-sensitive |
| `*.tftest.hcl` | Native test files executed by [`terraform test`](https://developer.hashicorp.com/terraform/language/tests) *(Terraform 1.6+)* | Yes |
| `*.tfquery.hcl` | Resource discovery queries executed by `terraform query` *(Terraform 1.14+)* | Yes |
| `terraform.tfstate` | Local state file mapping config to provisioned resources | **No** (use a remote backend) |
