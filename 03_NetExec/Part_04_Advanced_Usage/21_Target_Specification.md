# 21. Target Specification

## 1. Overview

Target specification is one of the fundamental concepts in NetExec.

Before performing enumeration or authentication checks, an operator must define which systems are included in the assessment.

NetExec supports multiple target formats, allowing security professionals to work with individual hosts, network ranges, hostnames, and target files.

Understanding target specification helps prevent mistakes, improves assessment organization, and ensures that operations remain within the authorized scope.

This lesson covers:

- Single IP targets.
- Multiple IP addresses.
- IP ranges.
- CIDR notation.
- Hostnames and FQDNs.
- Target files.
- Combining target formats.
- DNS resolution considerations.
- Scope validation and responsible target management.

> **Lab restriction:** Only specify systems included in your authorized assessment scope. Never expand a target range without confirming permission.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain how NetExec receives target information.
- Specify a single IP address.
- Provide multiple target addresses.
- Use IP ranges and CIDR notation.
- Specify hostnames and fully qualified domain names.
- Load targets from a text file.
- Combine different target formats.
- Understand DNS-related target resolution.
- Validate a target list before execution.
- Avoid scanning systems outside the authorized scope.

---

## 3. Understanding Target Specification

### 3.1 What Is a Target?

A target is a system or network endpoint against which NetExec performs an operation.

Depending on the selected protocol, a target may represent:

- A Windows workstation.
- A Windows Server.
- A domain controller.
- A Linux server.
- A database server.
- A remote management endpoint.

NetExec uses the target information to establish connections through the selected protocol.

### 3.2 General Command Structure

The general command structure is:

```bash
nxc <protocol> <target(s)> [options]
```

For example:

```bash
nxc smb 192.168.56.10
```

Components:

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `smb` | Selected protocol |
| `192.168.56.10` | Target address |
| `[options]` | Optional protocol or operation arguments |

The target format is independent of the selected protocol, although protocol-specific functionality can differ.

---

## 4. Single IP Address

### 4.1 Specifying One Target

The simplest target format is a single IP address.

Example:

```bash
nxc smb 192.168.56.10
```

This directs NetExec to the specified host using SMB.

### 4.2 Using Other Protocols

The same target can be used with other supported protocols.

Examples:

```bash
nxc winrm 192.168.56.10
```

```bash
nxc ldap 192.168.56.10
```

```bash
nxc mssql 192.168.56.10
```

The target address stays the same, but the connection method changes according to the selected protocol.

### 4.3 When to Use a Single Target

Single-target specification is useful when:

- Testing a known lab machine.
- Validating a service.
- Troubleshooting a connection.
- Reviewing a specific server.
- Confirming the result of an earlier assessment.

Starting with a single target makes it easier to understand the results before expanding an assessment.

---

## 5. Multiple IP Addresses

NetExec supports specifying multiple individual targets in the same command.

Example:

```bash
nxc smb 192.168.56.10 192.168.56.11
```

This defines two targets.

A larger authorized example:

```bash
nxc smb 192.168.56.10 192.168.56.11 192.168.56.12
```

### 5.1 Advantages

Multiple target specification is useful when:

- Assessing a small group of known servers.
- Comparing service configurations.
- Checking a predefined set of lab machines.
- Performing controlled inventory collection.

### 5.2 Important Considerations

Before supplying multiple targets:

1. Confirm that every address is in scope.
2. Remove duplicate addresses.
3. Verify that the targets belong to the intended environment.
4. Keep a record of the target list.
5. Consider the impact of concurrent connections.

Do not assume that adjacent IP addresses belong to the same organization or assessment scope.

---

## 6. IP Ranges

### 6.1 What Is an IP Range?

An IP range specifies a sequence of addresses between two boundaries.

NetExec supports IP range notation.

Example:

```bash
nxc smb 192.168.56.10-20
```

This represents the addresses from:

```text
192.168.56.10
```

through:

```text
192.168.56.20
```

Another example:

```bash
nxc smb 10.10.10.10-15
```

This represents:

```text
10.10.10.10
10.10.10.11
10.10.10.12
10.10.10.13
10.10.10.14
10.10.10.15
```

### 6.2 Multiple Ranges

NetExec supports multiple ranges in a single command.

Example:

```bash
nxc smb 192.168.56.10-20 10.10.10.10-15
```

This specifies two separate ranges.

### 6.3 Range Validation

Before using an IP range:

- Confirm both boundaries.
- Calculate the expected number of addresses.
- Verify that the entire range is authorized.
- Avoid accidentally including unrelated systems.

A range is not automatically safe just because it belongs to a private address space.

---

## 7. CIDR Notation

### 7.1 What Is CIDR?

CIDR stands for Classless Inter-Domain Routing.

It represents an IP network using an address and a prefix length.

Example:

```text
192.168.56.0/24
```

The `/24` prefix indicates that the first 24 bits identify the network.

For IPv4, this corresponds to the subnet mask:

```text
255.255.255.0
```

### 7.2 Using CIDR with NetExec

Example:

```bash
nxc smb 192.168.56.0/24
```

This specifies the network represented by that CIDR block.

Another example:

```bash
nxc smb 10.10.10.0/28
```

A `/28` network contains 16 IPv4 addresses in total.

### 7.3 Common CIDR Examples

| CIDR | Total IPv4 Addresses | Subnet Mask |
|---|---:|---|
| `/24` | 256 | 255.255.255.0 |
| `/25` | 128 | 255.255.255.128 |
| `/26` | 64 | 255.255.255.192 |
| `/27` | 32 | 255.255.255.224 |
| `/28` | 16 | 255.255.255.240 |
| `/29` | 8 | 255.255.255.248 |
| `/30` | 4 | 255.255.255.252 |

The total address count includes network and broadcast addresses where those concepts apply.

### 7.4 Calculating the Number of Addresses

For an IPv4 prefix length \(p\):

\[
\text{Total addresses} = 2^{32-p}
\]

Example:

\[
2^{32-28}=2^4=16
\]

Therefore, a `/28` contains 16 IPv4 addresses.

### 7.5 Why CIDR Matters

CIDR is useful when:

- Working with predefined lab networks.
- Reviewing multiple systems in a subnet.
- Organizing assessment targets.
- Translating network documentation into target specifications.

Always confirm the authorized network boundary before using a CIDR block.

---

## 8. Hostnames and Fully Qualified Domain Names

### 8.1 Hostname Targets

NetExec also supports hostnames.

Example:

```bash
nxc smb server01
```

The hostname must resolve to the intended target.

### 8.2 Fully Qualified Domain Names

A Fully Qualified Domain Name (FQDN) identifies a host within a DNS namespace.

Example:

```bash
nxc smb server01.corp.example
```

This is particularly useful in Active Directory environments where hostnames are registered in DNS.

### 8.3 Why Use Hostnames?

Hostnames can be useful when:

- IP addresses change.
- DNS records are maintained centrally.
- Domain services rely on name resolution.
- The assessment requires preserving host identity.

### 8.4 DNS Resolution

NetExec may need to resolve hostnames before connecting.

DNS problems can result in:

- Unknown host errors.
- Incorrect IP resolution.
- Connection failures.
- Unexpected destination selection.

The result should always be checked against the intended target inventory.

---

## 9. Target Files

### 9.1 What Is a Target File?

A target file is a text file containing a list of target addresses or hostnames.

This is useful when working with larger, predefined assessment scopes.

Example file:

```text
targets.txt
```

Contents:

```text
192.168.56.10
192.168.56.11
192.168.56.12
server01.corp.example
server02.corp.example
```

### 9.2 Using a Target File

Pass the file path as the target:

```bash
nxc smb ~/targets.txt
```

NetExec reads the target list and processes its entries.

### 9.3 Example Directory Structure

```text
NetExec-Lab/
├── targets/
│   ├── targets.txt
│   ├── servers.txt
│   └── workstations.txt
│
├── results/
│
└── notes/
```

Separating target lists by system type makes larger assessments easier to organize.

### 9.4 Target File Best Practices

A good target file should:

- Contain one target per line.
- Use valid IP addresses or hostnames.
- Avoid accidental duplicates.
- Exclude out-of-scope systems.
- Be reviewed before execution.
- Be stored securely when it contains internal infrastructure details.

---

## 10. Combining Target Formats

NetExec supports combinations of target formats.

For example:

```bash
nxc smb 192.168.56.10 192.168.56.0/28 server01.corp.example
```

This combines:

- A single IP address.
- A CIDR network.
- A hostname.

Another example combines separate ranges:

```bash
nxc smb 192.168.56.10-15 10.10.10.10-12
```

Combining formats can be useful when the authorized scope contains several network segments.

However, separate target files may be easier to review and maintain in larger engagements.

---

## 11. DNS Configuration and Target Resolution

### 11.1 Custom DNS Server

NetExec supports specifying a DNS server.

General structure:

```bash
nxc smb <target> \
--dns-server <dns_server_ip>
```

This can be useful in environments where the default DNS resolver cannot resolve internal hostnames.

### 11.2 DNS Timeout

The DNS timeout can be configured:

```bash
nxc smb <target> \
--dns-timeout <seconds>
```

This controls the timeout used for DNS resolution.

### 11.3 DNS over TCP

NetExec also provides an option to use TCP for DNS:

```bash
nxc smb <target> --dns-tcp
```

### 11.4 IPv6

NetExec supports an option to enforce IPv6:

```bash
nxc smb <target> -6
```

The selected target and network environment must support the relevant address family.

### 11.5 DNS Troubleshooting

When hostname-based targets fail:

1. Check the hostname spelling.
2. Confirm the expected DNS server.
3. Verify that the hostname resolves correctly.
4. Check whether the target is reachable.
5. Review the NetExec error output.

Do not assume that a DNS resolution failure means the target service itself is unavailable.

---

## 12. Target Scope and Responsible Assessment

### 12.1 Define Scope Before Execution

A professional assessment should begin with a documented target scope.

For example:

```text
Authorized Assessment Scope

Network:
192.168.56.0/24

Included:
- Lab domain controller
- Lab file server
- Lab workstation

Excluded:
- Host systems outside the lab
- Public IP addresses
- Unrelated network segments
```

This prevents accidental testing outside the intended environment.

### 12.2 Start Small

A recommended workflow:

```text
             Define Scope
                  |
                  v
           Select One Target
                  |
                  v
          Validate Connectivity
                  |
                  v
          Review Target Identity
                  |
                  v
          Expand to Approved List
                  |
                  v
          Perform Assessment
                  |
                  v
          Record Results
```

### 12.3 Authentication Testing Considerations

Target specification is separate from credential testing.

When authentication options are added to a target list, consider:

- Account lockout policies.
- Authentication rate limits.
- Approved testing windows.
- The number of target systems.
- The authorization for credential validation.

Do not use large target lists to conduct unapproved password guessing or password spraying.

---

## 13. Practical Exercises

All exercises must be performed in an authorized lab.

### Exercise 1: Single Target

Run:

```bash
nxc smb <authorized_target>
```

Tasks:

1. Identify the selected protocol.
2. Identify the target.
3. Record the connection result.
4. Explain why starting with one target is useful.

### Exercise 2: Multiple Targets

Use two approved lab addresses:

```bash
nxc smb <target_one> <target_two>
```

Tasks:

1. Record both targets.
2. Compare their output.
3. Identify any differences.
4. Explain how multiple targets are specified.

### Exercise 3: IP Range

Use a small authorized range:

```bash
nxc smb <lab_network_start>-<lab_network_end>
```

Tasks:

1. Calculate the expected number of addresses.
2. Confirm the authorized boundaries.
3. Execute the command.
4. Compare the actual output with the expected target list.

### Exercise 4: CIDR Calculation

Calculate the following:

| Network | Total Addresses |
|---|---:|
| `192.168.56.0/24` | ? |
| `192.168.56.0/26` | ? |
| `192.168.56.0/28` | ? |
| `10.10.10.0/29` | ? |

Tasks:

1. Calculate each address count.
2. Identify the subnet mask.
3. Explain which network contains the fewest addresses.

### Exercise 5: Create a Target File

Create:

```text
targets.txt
```

Add several approved lab targets.

Run:

```bash
nxc smb ~/targets.txt
```

Tasks:

1. Confirm that NetExec reads the file.
2. Record the number of targets.
3. Check for duplicate entries.
4. Explain why target files are useful for repeatable assessments.

### Exercise 6: Hostname Resolution

Use an approved lab hostname:

```bash
nxc smb <lab_hostname>
```

Tasks:

1. Check DNS resolution.
2. Compare the hostname with its expected IP address.
3. Record the connection result.
4. Explain what could cause resolution failure.

### Exercise 7: Combine Target Formats

Create a controlled command using:

- One individual IP.
- One small CIDR block.
- One approved hostname.

Tasks:

1. Verify that all entries belong to the authorized scope.
2. Run the command in your lab.
3. Record the results.
4. Explain the advantages and disadvantages of combining target formats.

---

## 14. Knowledge Check

**Question 1:** Which is the general NetExec command structure?

A. `nxc <target> <protocol>`  
B. `nxc <protocol> <target(s)> [options]`  
C. `nxc <username> <target>`  
D. `nxc <protocol> <password>`

**Question 2:** Which format represents a CIDR network?

A. `192.168.56.10-20`  
B. `192.168.56.0/24`  
C. `server01`  
D. `192.168.56.10`

**Question 3:** What does `/24` represent in an IPv4 CIDR address?

A. 24 hosts  
B. 24 network bits  
C. 24 subnets  
D. 24 routers

**Question 4:** Which format specifies an individual hostname?

A. `192.168.56.0/24`  
B. `192.168.56.10-20`  
C. `server01.corp.example`  
D. `255.255.255.0`

**Question 5:** How can a target file be supplied to NetExec?

A. `nxc smb ~/targets.txt`  
B. `nxc smb --database targets.txt`  
C. `nxc smb -M targets.txt`  
D. `nxc smb -u targets.txt`

**Question 6:** What does `--dns-server` configure?

A. The target port  
B. The DNS server used for resolution  
C. The authentication protocol  
D. The output directory

**Question 7:** How many total IPv4 addresses are in a `/28` network?

A. 8  
B. 16  
C. 32  
D. 64

**Question 8:** What should be checked before scanning a CIDR range?

A. Whether the entire range is authorized  
B. Whether the password is complex  
C. Whether the output directory exists  
D. Whether the computer has a GUI

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | A |

---

## 16. Key Takeaways

- NetExec supports individual IP addresses, multiple targets, ranges, CIDR networks, hostnames, and target files.
- The general command structure is `nxc <protocol> <target(s)> [options]`.
- IP ranges use start and end notation.
- CIDR notation defines a network using a prefix length.
- Hostname targets depend on DNS resolution.
- Target files are useful for repeatable assessments.
- Different target formats can be combined.
- DNS behavior can be configured using supported DNS options.
- Always validate target scope before execution.
- Start with a single target before expanding to a larger authorized list.
- Target specification and authentication testing are separate concerns.

---

## 17. Next Lesson

**Lesson 22 — Credential Handling**

In the next lesson, we will explore:

- How NetExec accepts credentials.
- Username and password arguments.
- Credential files.
- Hash-based authentication.
- Domain and local account contexts.
- Credential storage.
- Credential IDs and database integration.
- Secure credential handling practices.

---

## 18. References

1. NetExec Official Documentation — Target Formats  
   https://www.netexec.wiki/getting-started/target-formats

2. NetExec Official Documentation — DNS Options  
   https://www.netexec.wiki/getting-started/dns-options

3. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

4. NetExec Official Documentation — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

5. RFC 4632 — Classless Inter-domain Routing (CIDR)  
   https://www.rfc-editor.org/rfc/rfc4632

---

**NetExec Master Academy**  
*Understand the protocol. Master the tool. Practice responsibly.*