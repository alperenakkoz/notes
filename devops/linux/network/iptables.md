# iptables

**`iptables`** is a command-line utility in Linux that allows system administrators to configure and manage firewall rules for controlling network traffic.&#x20;

#### Key Concepts in `iptables`

1.  **Chains**:

    * `iptables` works by defining **chains** of rules that packets are filtered through.&#x20;

    Prerouting -> forward -> postrouting\
    prerouting -> input -> user space -> output -> postrouting&#x20;



    | **Chain**       | **Purpose**                                              | **Tables Involved**                                                        | **Typical Use Case**                                    |
    | --------------- | -------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------- |
    | **PREROUTING**  | Modifying packets before routing decisions               | `raw,mangle,nat`                                                           | DNAT, packet metadata modification (TTL, TOS)           |
    | **FORWARD**     | Handling packets being routed through the system         | `mangle`,`filter`                                                          | Forwarding traffic between interfaces, packet filtering |
    | **POSTROUTING** | Modifying packets after routing decisions                | `mangle`,`nat`                                                             | SNAT, Masquerading, packet metadata modification        |
    | **INPUT**       | Handling incoming packets destined for the local machine | `mangle,filter`, `nat`                                                     | Incoming connections, access control                    |
    | **OUTPUT**      | Handling outgoing packets from the local machine         | <p><code>raw</code>,<code>mangle,</code></p><p><code>nat,filter</code></p> | Outgoing traffic, controlling application access        |
    | **User-Space**  | Sending packets for further user-space processing        |                                                                            | Deep packet inspection, custom filtering in user-space  |
2. **Tables**:
   * **Tables** define the context in which the rules are applied. `iptables` supports the following tables:
     * **filter**: This is the default table, responsible for packet filtering (deciding whether packets are allowed to pass).
     * **nat (Network Address Translation)**: This table is responsible for modifying packets to alter their source/destination IP addresses, primarily used for implementing NAT (e.g., when you share an internet connection).
     * **mangle**: This table is used for more specialized packet alterations (like changing the Type of Service (TOS) or TTL values). Alters IP header.
     * **raw**: This table is used to track connections and is typically used to disable connection tracking for certain packets. Only purpose is marking packets.
3. **Rules**:
   * A rule defines how a specific type of network traffic should be handled. A rule contains the following components:
     * **Match criteria**: Conditions under which the rule applies, such as source/destination IP address, port number, protocol, etc.
     * **Action (Target)**: This defines what to do with the traffic that matches the criteria, such as:
       * `ACCEPT`: Allow the packet.
       * `DROP`: Silently discard the packet.
       * `REJECT`: Reject the packet and optionally send an error message.
       * `LOG`: Log the packet in the system logs.
       * **RETURN**: Stop processing rules in the current chain and return to the previous chain.
       * **SNAT**: Perform Source Network Address Translation (used in the `nat` table).
       * **DNAT**: Perform Destination Network Address Translation (used in the `nat` table).
       * **MASQUERADE**: Dynamically map the source IP address to the IP address of the outgoing interface (used in `nat` for internet sharing).
       * **REDIRECT**: Redirect packets to a different local port (used in `nat` for port forwarding).
       * **MARK**: Set a mark on the packet for further processing by other rules or systems.
       * **QUEUE**: This target allows a packet to be passed to user-space for further processing by user-space programs like **`nfqueue`**, which is part of the **netfilter** framework.&#x20;
4. **Packets**:
   * `iptables` works by examining individual network packets. These packets can be filtered based on various properties, such as source/destination IP address, protocol type (TCP, UDP, ICMP), port number, etc.

***

#### Using `iptables` — Basic Commands

**1. Viewing Current Rules**

To list the current firewall rules:

```bash
sudo iptables -L
```

* `-L`: List all the rules.
* `-n`: Show numeric output (e.g., IP addresses instead of domain names).
* `-v`: Show verbose output (e.g., packet counts).

**2. Adding Rules**

To allow incoming SSH traffic (port 22):

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

* `-A INPUT`: Append the rule to the INPUT chain.
* `-p tcp`: Match TCP protocol.
* `--dport 22`: Match destination port 22 (SSH).
* `-j ACCEPT`: Jump to the ACCEPT target, allowing the traffic.

**3. Deleting Rules**

To delete a specific rule, you can either specify the rule exactly or refer to its line number:

```bash
sudo iptables -D INPUT -p tcp --dport 22 -j ACCEPT
```

Or to delete by line number:

```bash
sudo iptables -D INPUT 1
```

* This deletes the rule on line 1 in the INPUT chain.

**4. Flushing All Rules**

If you want to delete all rules in a chain, you can flush it:

```bash
sudo iptables -F
```

* `-F`: Flush all rules in the selected chain (or in all chains if no chain is specified).

**5. Saving Rules**

`iptables` rules are not persistent by default across reboots. To save your configuration:

```bash
sudo iptables-save > /etc/iptables/rules.v4
sudo iptables-save > /etc/iptables/rules.v6 #IPv6
```

This will save the rules to a file that can be restored later.

**6. Restoring Rules**

To restore saved rules:

```bash
sudo iptables-restore < /etc/iptables/rules.v4
```

***

#### Common Use Cases

1. **Allowing or Denying Specific IPs**:
   *   To allow traffic from a specific IP:

       ```bash
       sudo iptables -A INPUT -s 192.168.1.100 -j ACCEPT
       ```
   *   To block traffic from a specific IP:

       ```bash
       sudo iptables -A INPUT -s 192.168.1.100 -j DROP
       ```
2.  **Port Forwarding (NAT)**:\
    If you're running a service behind a router or firewall and want to forward traffic from an external port to an internal server, you can use NAT:

    ```bash
    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 192.168.1.10:80
    ```

    * This forwards external port 80 to port 80 on an internal server at `192.168.1.10`.
3.  **Rate Limiting**:\
    To prevent DoS (Denial of Service) attacks by limiting the rate of incoming packets:

    ```bash
    sudo iptables -A INPUT -p tcp --dport 80 -m limit --limit 10/minute -j ACCEPT
    ```

    * This allows a maximum of 10 incoming connections per minute to port 80.
4.  **Logging**:\
    To log packets that are dropped or rejected:

    ```bash
    sudo iptables -A INPUT -j LOG --log-prefix "Dropped Packet: "
    ```

***

#### Advanced Features

1. **Connection Tracking**:
   * `iptables` can track the state of network connections (e.g., new, established, related, or invalid). This is useful for ensuring that packets associated with legitimate connections are allowed, while others are dropped.
   *   Example:

       ```bash
       sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
       ```
2.  **Connection Limiting**:\
    To prevent an attacker from making too many connections (e.g., flood protection):

    ```bash
    sudo iptables -A INPUT -p tcp --syn -m limit --limit 1/s --limit-burst 4 -j ACCEPT
    ```
3.  **IP Masquerading (Source NAT)**:\
    Masquerading allows a network device to act as a gateway for other devices on a private network. This is commonly used for sharing an internet connection.

    ```bash
    sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
    ```
4.  **Custom Chains**:\
    You can create your own chains for better rule management:

    ```bash
    sudo iptables -N MYCHAIN
    sudo iptables -A MYCHAIN -p tcp --dport 80 -j ACCEPT
    sudo iptables -A INPUT -j MYCHAIN
    ```

***

#### Troubleshooting

*   **Checking Logs**:\
    After applying `LOG` targets in your rules, you can view the logs by checking the system logs (`/var/log/syslog` or `/var/log/messages`).

    ```bash
    sudo tail -f /var/log/syslog
    ```
* **Testing**:\
  Test your firewall rules using tools like `ping`, `telnet`, or `nmap` to ensure they are behaving as expected.
