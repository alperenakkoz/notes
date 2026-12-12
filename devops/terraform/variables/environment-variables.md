# Environment variables

### TF\_LOG <a href="#tf_log" id="tf_log"></a>

Enables detailed logs to appear on stderr which is useful for debugging. For example:

```
export TF_LOG=trace
```

To disable, either unset it, or set it to `off`. For example:

```
export TF_LOG=off
```

For more on debugging Terraform, check out the section on [Debugging](https://developer.hashicorp.com/terraform/internals/debugging).

### TF\_VAR\_name <a href="#tf_var_name" id="tf_var_name"></a>

Environment variables can be used to set variables. The environment variables must be in the format `TF_VAR_name` and this will be checked last for a value. For example:

```
export TF_VAR_region=us-west-1
export TF_VAR_ami=ami-049d8641
export TF_VAR_alist='[1,2,3]'
export TF_VAR_amap='{ foo = "bar", baz = "qux" }'
```

For more on how to use `TF_VAR_name` in context, refer to [Environment variables](https://developer.hashicorp.com/terraform/language/parameterize#environment-variables).
