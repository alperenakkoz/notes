# Environment Variables

## `TF_LOG`

Enables detailed logging to `stderr` for debugging (`TRACE`, `DEBUG`, `INFO`, `WARN`, or `ERROR`):

```bash
export TF_LOG=TRACE
```

To disable logging, unset the variable or set it to `off`:

```bash
export TF_LOG=off
```

Reference: [HashiCorp Developer — Debugging Terraform](https://developer.hashicorp.com/terraform/internals/debugging)

## `TF_VAR_<name>`

Sets input variables via environment variables using the `TF_VAR_` prefix. Environment variables take precedence over `.tf` default values, but are overridden by `.tfvars` files and CLI `-var` flags.

```bash
export TF_VAR_region=us-west-1
export TF_VAR_ami=ami-049d8641
export TF_VAR_alist='[1,2,3]'
export TF_VAR_amap='{ foo = "bar", baz = "qux" }'
```

Reference: [HashiCorp Developer — Environment Variables](https://developer.hashicorp.com/terraform/language/parameterize#environment-variables)
