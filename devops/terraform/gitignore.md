# Terraform `.gitignore`

Use a `.gitignore` file to prevent sensitive, local, or generated Terraform artifacts (such as state files, secrets, and downloaded provider binaries) from being committed to version control.

## What to Ignore vs. Commit

| File / Pattern | Action | Reason |
| --- | --- | --- |
| `*.tfstate`, `*.tfstate.*` | **Ignore** | Contains full infrastructure state, often including plain-text secrets |
| `.terraform.tfstate.lock.info` | **Ignore** | Temporary local [state lock](https://developer.hashicorp.com/terraform/language/state/locking) file |
| `.terraform/` | **Ignore** | Downloaded provider binaries and cached modules (recreated by `terraform init`) |
| `*.tfplan` | **Ignore** | [Saved plan files](https://developer.hashicorp.com/terraform/cli/commands/plan#out-filename) (`terraform plan -out=...`) may contain sensitive values |
| `*.tfvars`, `*.tfvars.json` | **Ignore** *(by default)* | Often hold secrets or environment-specific credentials |
| `override.tf`, `*_override.tf` | **Ignore** | Local-only overrides not meant for shared environments |
| `crash.log`, `crash.*.log` | **Ignore** | Local Terraform crash dumps |
| `.terraformrc`, `terraform.rc` | **Ignore** | Personal CLI configuration and credentials |
| `*.tf`, `*.tftest.hcl` | **Commit** | Source configuration and test files |
| `.terraform.lock.hcl` | **Commit** | [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) ensuring consistent provider versions across machines |
| `.gitignore`, `README.md` | **Commit** | Repo hygiene and module documentation |

> **Note:** If your team tracks non-secret environment variables in Git (e.g., `envs/prod.tfvars`), remove `*.tfvars` from `.gitignore` and ignore only secret files such as `*.secret.tfvars` instead.

## Example `.gitignore`

```gitignore
# Local .terraform directories
**/.terraform/*

# .tfstate files
*.tfstate
*.tfstate.*
.terraform.tfstate.lock.info

# Saved plan files
*.tfplan

# Crash log files
crash.log
crash.*.log

# Exclude all .tfvars files, which are likely to contain sensitive data
*.tfvars
*.tfvars.json

# Ignore override files as they are usually used for local overrides
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Ignore CLI configuration files
.terraformrc
terraform.rc
```
