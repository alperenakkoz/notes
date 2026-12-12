# LDAP

**LDAP** stands for **Lightweight Directory Access Protocol**. It's a protocol used for accessing and managing directory services, which are specialized databases that store information about objects in a network. These objects can include users, groups, devices, and other resources.

LDAP is primarily used for querying and modifying directory services data, and it's commonly employed in environments where user authentication, authorization, and configuration management are required. For example, LDAP is often used in enterprise settings to manage employee credentials, permissions, and other attributes across a network.

Here’s a breakdown of the key concepts of LDAP:

#### **Directory Service**:

* A **directory** in LDAP is a structured database designed to store information in a hierarchical manner.
* Unlike relational databases, which use tables, a directory stores data in a tree-like structure (called a **directory tree** or **DIT**), with entries organized in a hierarchy of nodes.
* Each node, or entry, has a unique **Distinguished Name (DN)**, which is used to reference it in the directory.

#### **LDAP Structure**:

* LDAP directories have a hierarchical structure resembling a tree. At the top, you typically have a root, and underneath, there are branches (organizational units, departments, etc.) that contain various objects (users, devices, etc.).
*   A typical directory structure could look like this:

    ```
    dc=example,dc=com
    ├── ou=Users
    │   ├── uid=john.doe
    │   └── uid=jane.doe
    └── ou=Groups
        └── cn=Admins
    ```

    * **dc** (domain component): Represents the domain part of the organization.
    * **ou** (organizational unit): Organizational groups or units.
    * **uid**: Unique identifier for a user.
    * **cn**: Common name, often used for groups.

#### **LDAP Operations**:

LDAP defines a series of operations that can be performed on the directory, including:

* **Search**: Retrieve information from the directory based on specific criteria (e.g., find a user’s email address).
* **Bind**: Authenticate a client to the directory.
* **Add**: Add new entries to the directory.
* **Modify**: Modify an existing entry in the directory.
* **Delete**: Remove an entry from the directory.
* **Compare**: Check if an entry matches a specified criterion.

#### **Common Uses**:

* **Authentication**: LDAP is often used as the backend for authenticating users in systems like **Active Directory (AD)** in Windows environments. It can verify usernames and passwords.
* **Authorization**: LDAP is used to control access to network resources by managing group memberships and roles.
* **Centralized Directory**: Many organizations use LDAP for centralized storage of employee, device, or service information, allowing users to be managed in a consistent way across applications and services.
* **Address Books**: LDAP is commonly used for storing and retrieving contact information in corporate email systems.

#### **LDAP vs. Active Directory (AD)**:

* While **Active Directory (AD)** is a specific implementation of a directory service based on LDAP, AD adds additional features like group policies and integrated DNS. So, LDAP is a protocol, and Active Directory is a directory service that uses LDAP for querying and updating data.

#### **LDAP Security**:

* LDAP itself can be secured using **LDAPS** (LDAP over SSL/TLS), which encrypts the communication between clients and the server to prevent eavesdropping or tampering with sensitive data (like usernames and passwords).

#### **LDAP Clients**:

* Various client software and applications (like **ldapsearch** or directory management tools) can interact with LDAP servers to perform queries or administration tasks.
* LDAP clients communicate with the server using the **LDAP protocol**, which is usually over port 389 (or port 636 for LDAPS).
