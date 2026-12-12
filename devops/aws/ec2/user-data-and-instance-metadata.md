# User Data & Instance Metadata

### **User Data**

A set of **commands or** [**cloud-init directives**](https://cloudinit.readthedocs.io/en/latest/explanation/introduction.html) provided at **instance launch** to automate configuration tasks.

* **Use Cases**:
  * Install packages
  * Configure services
  * Run scripts at first boot
*   **Delivery Endpoint**:

    ```
    http://169.254.169.254/latest/user-data
    ```
* **Accepted Formats**:
  * **Shell scripts** (for Linux)
  * **PowerShell scripts** (for Windows)
  * **Cloud-init directives** (`#cloud-config`, `#include`, etc.) cloud
  * Cloud config yaml file
* **Execution Details**:
  * Runs as **root** at **first boot only** (unless reconfigured for running for every reboot)
  * Processed by **cloud-init** on supported OSes
* **Logs & Debugging**:
  *   Execution logs:

      ```
      /var/log/cloud-init.log
      /var/log/cloud-init-output.log
      ```
  *   Config directories:

      ```
      /etc/cloud/
      /var/lib/cloud/
      ```
* **Limitations**:
  * Max size: **16 KB**
  * Avoid including secrets (use Secrets Manager or SSM Parameter Store)
  * Scripts must be base64 if you are using the API. CLI and Console will automatically convert.

***

### **Instance Metadata**

**Instance Metadata Service Version 1 and 2 (IMDSv1 and IMDSv2)**\
Version 1 is request/response , 2 is session oriented. Version 2 is more secured.\
In version 1 curl is enough but for version 2 you need token then curl.

* You can enforce the use of tokens with IMDSv2
* You can turn off the endpoint alltogether
* You can specify the amount of network hops allowed
* If you get a 401 you need to get the token.
* **Definition**: **Read-only information** about the **running EC2 instance**, accessible from **inside the instance**.
*   **Access Endpoint**:

    ```
    http://169.254.169.254/latest/meta-data/
    http://[fd00:ec2::254]/latest/meta-data/
    ```
*   **Common Categories**:

    | Category                      | Example                 |
    | ----------------------------- | ----------------------- |
    | `instance-id`                 | `i-0123456789abcdef0`   |
    | `ami-id`                      | `ami-0abcd1234efgh5678` |
    | `instance-type`               | `t3.micro`              |
    | `placement/availability-zone` | `us-east-1a`            |
    | `public-ipv4`                 | `3.84.XXX.XXX`          |
    | `local-ipv4`                  | `172.31.XX.XX`          |
    | `iam/security-credentials/`   | IAM role credentials    |
    | `security-groups`             | `web-sg`, `db-sg`       |
*   **Advanced Info via**:

    ```
    http://169.254.169.254/latest/dynamic/instance-identity/
    ```
