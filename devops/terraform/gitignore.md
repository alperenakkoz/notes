# Terraform `.gitignore`

Use a `.gitignore` file to prevent sensitive or generated Terraform files (such as state files and provider binaries) from being committed to version control.

## Do Not Commit

* `terraform.tfstate` and backup files (`terraform.tfstate.*`)
* `.terraform.tfstate.lock.info` (temporary local [state lock](https://developer.hashicorp.com/terraform/language/state/locking) file)
* `.terraform/` directory (downloaded providers and modules)
* [Saved plan files](https://developer.hashicorp.com/terraform/cli/commands/plan#out-filename) generated with `terraform plan -out=...`
* `.tfvars` / `.tfvars.json` files containing secrets or sensitive values

## Always Commit

* All Terraform configuration files (`.tf`)
* `.terraform.lock.hcl` ([dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock))
* `.gitignore`
* `README.md` documenting usage, inputs, and outputs

## Example `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
.terraform.tfstate.lock.info
*.tfplan
*.tfvars
*.tfvars.json
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```
