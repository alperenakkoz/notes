# LDAP

**LDAP (Lightweight Directory Access Protocol)** is an open protocol for accessing and managing directory services—specialized databases optimized for reading and querying information about network objects such as users, groups, devices, and other resources.

It is commonly used in enterprise environments for user authentication, authorization, and centralized identity or configuration management.

## Directory Service

* A **directory** in LDAP is a structured database that stores information hierarchically rather than in relational tables.
* Entries are organized in a tree structure called a **Directory Information Tree (DIT)**.
* Every entry has a unique **Distinguished Name (DN)** that identifies its exact location in the tree.

## LDAP Structure

An LDAP directory starts at a root and branches into organizational units, departments, and leaf objects:

```text
dc=example,dc=com
├── ou=Users
│   ├── uid=john.doe
│   └── uid=jane.doe
└── ou=Groups
    └── cn=Admins
```

* `dc` (**domain component**): Represents a part of the organization's domain name.
* `ou` (**organizational unit**): Groups entries into logical containers or departments.
* `uid` (**user ID**): Unique identifier for a user.
* `cn` (**common name**): Human-readable name, often used for users or groups.

## LDAP Operations

* **Bind**: Authenticate a client session to the directory server.
* **Search**: Query entries matching specific filter criteria (e.g., looking up a user's email).
* **Add**: Create a new entry in the directory.
* **Modify**: Update attributes of an existing entry.
* **Delete**: Remove an entry from the directory.
* **Compare**: Check whether an entry's attribute matches a given value.

## Common Uses

* **Authentication**: Verifying usernames and passwords across enterprise apps and systems (such as **Active Directory**).
* **Authorization**: Controlling access to resources via group memberships and roles.
* **Centralized Directory**: Storing employee, device, and service records in a single source of truth.
* **Address Books**: Providing contact lookups for corporate email clients.

## LDAP vs. Active Directory (AD)

**LDAP** is a protocol, whereas **Active Directory (AD)** is Microsoft's directory service implementation that uses LDAP alongside additional capabilities such as Kerberos authentication, Group Policy, and integrated DNS.

## Security & Ports

* Standard LDAP communicates over TCP port `389` (unencrypted by default, or upgraded to TLS via **StartTLS**).
* **LDAPS** (LDAP over TLS/SSL) encrypts traffic from the start of the connection on TCP port `636` to protect credentials and sensitive data in transit.
* Clients such as `ldapsearch` and enterprise management tools connect over these ports to query or administer directory servers.
