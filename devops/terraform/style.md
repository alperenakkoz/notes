# Style

```hcl
#Arguments: An argument assigns a value to a particular name
image_id = "abc123"

#A block is a container for other content
#A block has a type (resource in this example).
#Each block type defines how many labels must follow the type keyword. 
resource "aws_instance" "example" {
  ami = "abc123"

  network_interface {
    # ...
  }
}

#Identifiers
#Identifiers can contain letters, digits, underscores (_), and hyphens (-). 
#The first character of an identifier must not be a digit, 
#to avoid ambiguity with literal numbers.

#comment
//comment
/* comment */
```

#### [Style Guide](https://developer.hashicorp.com/terraform/language/style) <a href="#id-2ff1" id="id-2ff1"></a>

#### Code style <a href="#id-9f22" id="id-9f22"></a>

* Run `terraform fmt` and `terraform validate` before committing your code to version control.
* Use a linter such as [TFLint](https://github.com/terraform-linters/tflint) to enforce your organization’s own coding best practices.
* Use nouns for resource names and **do not include the resource type in the name**.
* **Use underscores** to separate multiple words in names.
* Include a **type and description** for every variable.
* Include a description for every output.
* Avoid overuse of variables and local values.
* Always include a default provider configuration.
* Use `count` and `for_each` sparingly.

#### Code formatting <a href="#id-22b3" id="id-22b3"></a>

* Indent two spaces for each nesting level
* When multiple arguments with single-line values appear on consecutive lines at the same nesting level, **align their equals signs**:

```hcl
ami           = "abc123"
instance_type = "t2.micro"
```

```hcl
resource "aws_instance" "example" {
  # meta-argument first
  count = 2

  ami           = "abc123"
  instance_type = "t2.micro"

  network_interface {
    # ...
  }

  # meta-argument block last
  lifecycle {
    create_before_destroy = true
  }
}
```

The `terraform fmt` command formats your Terraform configuration to a subset of the above recommendations. By default, the `terraform fmt` command will only modify your Terraform code in the directory that you execute it in, but you can include the `-recursive` flag to modify code in all subdirectories as well.

The `terraform validate` command checks that your configuration is syntactically valid and internally consistent. **The `validate` command does not check if argument values are valid for a specific provider**, but it will verify that they are the correct type. It does not evaluate any existing state.
