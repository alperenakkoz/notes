# Terraform Commands

Quick reference for the Terraform CLI (`terraform [global options] <subcommand> [args]`).

Reference: [HashiCorp Developer — Terraform CLI Overview](https://developer.hashicorp.com/terraform/cli/commands)

## Core Workflow Commands

| Command | Description |
| --- | --- |
| `terraform init` | Initialize a working directory, download providers and modules, and configure the backend |
| `terraform validate` | Check configuration syntax and internal consistency without accessing remote APIs |
| `terraform plan` | Generate and display an execution plan comparing desired state against real infrastructure |
| `terraform apply` | Execute the planned actions to create, update, or destroy infrastructure |
| `terraform destroy` | Destroy all Terraform-managed infrastructure in the current workspace |

## Formatting, Testing & Inspection

| Command | Description |
| --- | --- |
| `terraform fmt` | Reformat `.tf` files to canonical HCL style (use `-recursive` for subdirectories, `-check` in CI) |
| `terraform test` | Run native module unit and integration tests defined in `*.tftest.hcl` *(Terraform 1.6+)* |
| `terraform show` | Inspect the current state or a saved plan file in human-readable or JSON (`-json`) format |
| `terraform output` | Read output values from the root module |
| `terraform console` | Open an interactive shell to evaluate HCL expressions against current state |
| `terraform graph` | Generate a Graphviz DOT dependency graph of resources |
| `terraform providers` | Display the providers required by the configuration |
| `terraform modules` | List all declared modules in the working directory |
| `terraform query` | Query and discover unmanaged cloud resources via `.tfquery.hcl` *(Terraform 1.14+)* |
| `terraform version` | Print the installed Terraform and provider versions |

## State, Workspace & Auth Commands

| Command | Description |
| --- | --- |
| `terraform state` | Subcommands for low-level state inspection and manipulation (`list`, `show`, `mv`, `rm`, `pull`, `push`) |
| `terraform import` | Imperatively associate an existing cloud resource with a resource address in state |
| `terraform workspace` | Manage state workspaces (`list`, `select`, `new`, `delete`, `show`) |
| `terraform force-unlock` | Manually release a stuck state lock using its Lock ID |
| `terraform get` | Download or update modules referenced in the configuration |
| `terraform login` / `logout` | Obtain or remove credentials for a remote host (such as HCP Terraform) |

## Global Options

Place global options **before** the subcommand:

| Option | Description |
| --- | --- |
| `-chdir=DIR` | Switch to a different working directory before executing the subcommand |
| `-help` | Show CLI help output |
| `-version` | Alias for `terraform version` |

## Deprecated Commands & Modern Replacements

| Deprecated Command | Modern Replacement | Reason |
| --- | --- | --- |
| `terraform taint <addr>` | `terraform apply -replace="<addr>"` | Avoids modifying state before planning; safe for concurrent teams |
| `terraform refresh` | `terraform apply -refresh-only` | Shows a plan and asks for confirmation before updating state |
| `terraform state mv` / `rm` | `moved` / `removed` blocks in `.tf` | Declarative, version-controlled, and plan-reviewed |
| `terraform import` *(for IaC workflows)* | `import` blocks in `.tf` *(1.5+)* | Supports planning, CI/CD, and `-generate-config-out` |

## Typical Execution Flow

```text
init → fmt / validate → plan → apply
```

> **Note:** Both `terraform plan` and `terraform apply` automatically refresh state before computing changes—you do not need to run `terraform refresh` separately.

## Useful Command Examples

```bash
# Format all files recursively and fail if any file is unformatted (ideal for CI)
terraform fmt -recursive -check

# Save an execution plan to disk and apply that exact plan
terraform plan -out=tfplan
terraform apply tfplan

# Force-replace a specific resource (replaces deprecated `terraform taint`)
terraform apply -replace="aws_instance.example[0]"

# Reconcile state with real-world drift without modifying infrastructure
terraform apply -refresh-only

# Run native Terraform tests
terraform test

# Import an existing resource imperatively (or use an `import` block)
terraform import aws_instance.example i-0123456789abcdef0

# Run a command targeting a different directory
terraform -chdir=environments/prod plan
```
