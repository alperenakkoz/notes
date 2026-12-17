# Environment Variables

Terraform supports environment variables to pass input values, control logging, customize CLI behavior, and configure non-interactive CI/CD runs.

Reference: [HashiCorp Developer — Environment Variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables)

## Common Terraform Environment Variables

| Variable | Purpose | Example |
| --- | --- | --- |
| `TF_VAR_<name>` | Sets the value of input variable `<name>` | `TF_VAR_region=us-west-1` |
| `TF_LOG` | Enables diagnostic logging (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, or `OFF`) | `TF_LOG=DEBUG` |
| `TF_LOG_CORE` / `TF_LOG_PROVIDER` | Sets log level independently for Terraform Core or provider plugins | `TF_LOG_PROVIDER=TRACE` |
| `TF_LOG_PATH` | Writes log output to a file instead of `stderr` (requires `TF_LOG` to be set) | `TF_LOG_PATH=./terraform.log` |
| `TF_INPUT` | Set to `false` or `0` to disable interactive prompts (essential in CI/CD) | `TF_INPUT=false` |
| `TF_IN_AUTOMATION` | Set to any non-empty value to adjust CLI output for automated pipelines | `TF_IN_AUTOMATION=true` |
| `TF_CLI_ARGS` / `TF_CLI_ARGS_<cmd>` | Appends default CLI flags globally or for a specific subcommand | `TF_CLI_ARGS_plan="-lock=false"` |
| `TF_DATA_DIR` | Changes the location of the `.terraform` working directory | `TF_DATA_DIR=/tmp/.terraform` |
| `TF_PLUGIN_CACHE_DIR` | Shares a local provider plugin cache across working directories | `TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"` |
| `TF_WORKSPACE` | Selects a workspace without running `terraform workspace select` | `TF_WORKSPACE=staging` |

## `TF_LOG` & `TF_LOG_PATH`

Enable detailed logging to `stderr` (or a file via `TF_LOG_PATH`) for troubleshooting (`TRACE` is the most verbose):

```bash
export TF_LOG=TRACE
export TF_LOG_PATH="./terraform.log"
```

To disable logging, unset the variable or set it to `off`:

```bash
unset TF_LOG
# or
export TF_LOG=off
```

Reference: [HashiCorp Developer — Debugging Terraform](https://developer.hashicorp.com/terraform/internals/debugging)

## `TF_VAR_<name>`

Sets input variables via environment variables using the `TF_VAR_` prefix. Environment variables take precedence over `.tf` `default` values, but are overridden by `.tfvars` files and CLI `-var` flags (see [Variable Precedence](README.md#variable-precedence-highest-to-lowest)).

```bash
export TF_VAR_region="us-west-1"
export TF_VAR_ami="ami-049d8641"
export TF_VAR_alist='[1, 2, 3]'
export TF_VAR_amap='{ foo = "bar", baz = "qux" }'
```

> **Tip:** In CI/CD pipelines, combine `TF_IN_AUTOMATION=true` and `TF_INPUT=false` so Terraform fails fast on missing variables instead of hanging on interactive prompts.
