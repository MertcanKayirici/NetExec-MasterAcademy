# Lab 04 — Target Specification

**Version:** 1.0

**Document Type:** Practical Lab Guide

**Language:** English

**Difficulty Level:** Beginner

**Prerequisites:** Lab 01 — Lab Environment, Lab 02 — NetExec Installation, Lab 03 — Basic Connection

**Lab Section:** Part 01 — Basic Usage

---

## Description

This lab explains how to specify targets in NetExec.

Target specification determines which systems NetExec will communicate with during an assessment.

NetExec supports multiple target formats, including:

- Single IP addresses.
- Multiple IP addresses.
- CIDR network notation.
- IP address ranges.
- Hostnames.
- Target files.
- Combinations of supported target formats.

Understanding target specification is essential for performing controlled and accurate network assessments.

This lab focuses on target selection, validation, and practical usage.

---

# 1. Lab Objectives

### Learning Objectives

By completing this lab, you should be able to:

- Specify a single target.
- Specify multiple IP addresses.
- Understand CIDR notation.
- Specify IP ranges.
- Use hostnames as targets.
- Create and use target files.
- Combine different target formats.
- Validate target addresses.
- Understand target scope.
- Document target selection.

### Requirements

| Requirement | Description |
|---|---|
| NetExec | Installed and operational |
| Attacker Machine | Kali Linux or Ubuntu |
| Lab Network | Isolated virtual network |
| Target Systems | Authorized lab machines |
| Protocol | SMB |
| Target Inventory | IP addresses and hostnames |

### Example Lab Network

```text
                 LAB NETWORK
               192.168.56.0/24
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Linux       Windows 01    Windows 02
       Attacker      .101          .102
          |
          v
       NetExec
```

Example addresses are illustrative. Replace them with the addresses assigned to your own lab.

---

# 2. Understanding Target Specification

NetExec uses the following general syntax:

```bash
nxc <protocol> <target> [options]
```

The target parameter identifies the system or systems that NetExec should contact.

### Supported Target Formats

| Target Format | Example |
|---|---|
| Single IP | `192.168.56.101` |
| Multiple IPs | `192.168.56.101 192.168.56.102` |
| CIDR | `192.168.56.0/24` |
| IP Range | `192.168.56.101-110` |
| Hostname | `WIN-LAB01` |
| Target File | `targets.txt` |
| Multiple CIDRs | `192.168.56.0/24 10.10.10.0/24` |

### General Examples

```bash
nxc smb <authorized_target>
```

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

```bash
nxc smb <authorized_target_range>
```

```bash
nxc smb <authorized_hostname>
```

```bash
nxc smb <authorized_target_file>
```

**Important:** The syntax supported by the installed NetExec version should always be verified through its documentation and protocol help.

---

# 3. Single IP Address

A single IP address identifies one specific network interface or host.

This is the simplest target format.

### Syntax

```bash
nxc smb <authorized_target>
```

### Example

```bash
nxc smb 192.168.56.101
```

### Explanation

NetExec attempts to communicate with the SMB service on the specified target.

### When to Use

- Initial connectivity testing.
- Single-server assessment.
- Troubleshooting.
- Controlled authentication validation.
- Detailed examination of one lab machine.

### Practical Exercise

1. Identify the Windows target IP.
2. Verify that the address belongs to the lab network.
3. Execute the SMB connection command.
4. Record the returned hostname and service information.

```bash
nxc smb <authorized_target>
```

---

# 4. Multiple IP Addresses

NetExec supports specifying multiple individual targets in one command.

### Syntax

```bash
nxc smb <target_1> <target_2> <target_3>
```

### Example

```bash
nxc smb 192.168.56.101 192.168.56.102 192.168.56.103
```

### Expected Workflow

```text
              NetExec
                 |
                 v
           Target List
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Host 01   Host 02   Host 03
       |         |         |
       v         v         v
    SMB Check SMB Check SMB Check
       |         |         |
       +---------+---------+
                 |
                 v
          Results Displayed
```

### Advantages

- No need to execute separate commands for every host.
- Easier comparison of multiple systems.
- Useful for small, predefined lab inventories.
- Supports consistent protocol checks.

### Practical Exercise

Check two authorized Windows lab machines:

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

Record the hostname and connection result for each target.

---

# 5. CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

It represents an IP network using an address and a prefix length.

### CIDR Structure

```text
192.168.56.0/24
            |
            +-- Prefix Length
```

The prefix length determines how many bits belong to the network portion of the address.

### Common CIDR Prefixes

| CIDR | Subnet Mask | Total IPv4 Addresses |
|---|---|---:|
| `/32` | 255.255.255.255 | 1 |
| `/30` | 255.255.255.252 | 4 |
| `/29` | 255.255.255.248 | 8 |
| `/28` | 255.255.255.240 | 16 |
| `/27` | 255.255.255.224 | 32 |
| `/26` | 255.255.255.192 | 64 |
| `/25` | 255.255.255.128 | 128 |
| `/24` | 255.255.255.0 | 256 |
| `/23` | 255.255.254.0 | 512 |
| `/22` | 255.255.252.0 | 1,024 |
| `/16` | 255.255.0.0 | 65,536 |

The total address count includes network and broadcast addresses where applicable.

### Example: /24 Network

```text
Network:       192.168.56.0/24
Subnet Mask:   255.255.255.0
Network:       192.168.56.0
Broadcast:     192.168.56.255
Host Range:    192.168.56.1 - 192.168.56.254
Total:         256 addresses
```

### NetExec CIDR Syntax

```bash
nxc smb <authorized_target_range>
```

### Example

```bash
nxc smb 192.168.56.0/24
```

This specifies the entire subnet as a target range.

### Smaller Subnet Example

```bash
nxc smb 192.168.56.0/29
```

This represents a much smaller address block.

### CIDR Validation

Before using a CIDR target, inspect the network configuration:

```bash
ip -br addr
```

Display routing information:

```bash
ip route
```

Inspect a network range:

```bash
ipcalc 192.168.56.0/24
```

If `ipcalc` is unavailable:

```bash
sudo apt install ipcalc
```

### Important Scope Consideration

A CIDR range can represent hundreds or thousands of addresses.

Do not assume that an entire connected subnet is authorized for testing.

Always verify the permitted network range before executing a multi-host assessment.

---

# 6. IP Address Ranges

NetExec also supports IP range notation.

This format is useful when the assessment scope contains a continuous sequence of addresses.

### Syntax

```bash
nxc smb <network_prefix>.<start>-<end>
```

### Example

```bash
nxc smb 192.168.56.101-110
```

This specifies the address sequence:

```text
192.168.56.101
192.168.56.102
192.168.56.103
192.168.56.104
192.168.56.105
192.168.56.106
192.168.56.107
192.168.56.108
192.168.56.109
192.168.56.110
```

### Multiple Ranges

NetExec also supports specifying multiple ranges.

```bash
nxc smb <authorized_range_1> <authorized_range_2>
```

Example:

```bash
nxc smb 192.168.56.101-110 192.168.57.101-105
```

### Range vs CIDR

| Feature | IP Range | CIDR |
|---|---|---|
| Representation | Start and end | Network and prefix |
| Flexibility | Specific continuous range | Subnet-based range |
| Example | `192.168.56.101-110` | `192.168.56.0/24` |
| Use Case | Small defined address sequence | Defined network block |

### Practical Exercise

Specify only the assigned Windows lab address range.

```bash
nxc smb <authorized_target_range>
```

Record:

- Starting IP.
- Ending IP.
- Number of addresses.
- Number of responding systems.

---

# 7. Hostname Targets

NetExec can use hostnames instead of IP addresses.

This is particularly useful in Active Directory environments.

### Syntax

```bash
nxc smb <authorized_hostname>
```

### Example

```bash
nxc smb WIN-LAB01
```

### Fully Qualified Domain Name

A Fully Qualified Domain Name (FQDN) identifies a host within its DNS hierarchy.

Example:

```bash
nxc smb win-lab01.lab.local
```

### Hostname Resolution

Before using a hostname, verify that it resolves correctly.

```bash
getent hosts <authorized_hostname>
```

Alternative:

```bash
nslookup <authorized_hostname>
```

### Inspect DNS Configuration

```bash
cat /etc/resolv.conf
```

### Local Hosts File

The `/etc/hosts` file can provide local hostname-to-IP mappings.

Example:

```text
192.168.56.101 WIN-LAB01
192.168.56.102 WIN-LAB02
```

Edit the file:

```bash
sudo nano /etc/hosts
```

### Hostname vs IP

| Feature | IP Address | Hostname |
|---|---|---|
| DNS Required | No | Usually |
| Direct Addressing | Yes | Requires resolution |
| Readability | Lower | Higher |
| AD Environment | Useful | Very useful |
| DNS Problems | Avoided | May be affected |

### Troubleshooting

If hostname resolution fails:

1. Verify the hostname spelling.
2. Check the DNS server.
3. Check `/etc/hosts`.
4. Verify network connectivity.
5. Compare the result with an IP-based connection.

---

# 8. Target Files

Target files allow operators to store multiple target addresses in a text file.

This is useful for repeatable lab exercises and structured assessments.

### Step 1 — Create a Target File

```bash
nano targets.txt
```

### Step 2 — Add Authorized Targets

Example:

```text
192.168.56.101
192.168.56.102
192.168.56.103
WIN-LAB01
WIN-LAB02
```

Each target should be placed on a separate line.

### Step 3 — Save the File

Save the file as:

```text
targets.txt
```

### Step 4 — Inspect the File

```bash
cat targets.txt
```

### Step 5 — Execute NetExec

```bash
nxc smb targets.txt
```

### Alternative: Absolute File Path

```bash
nxc smb /home/<lab_username>/targets.txt
```

### Target File Structure

```text
targets.txt
    |
    +-- 192.168.56.101
    |
    +-- 192.168.56.102
    |
    +-- 192.168.56.103
    |
    +-- WIN-LAB01
    |
    +-- WIN-LAB02
```

### Target File Best Practices

- Use one target per line.
- Avoid unnecessary entries.
- Verify the scope before execution.
- Keep target files organized.
- Use descriptive filenames.
- Do not store passwords in target files.

### Recommended Directory Structure

```text
NetExec-Lab/
│
├── targets/
│   ├── windows-targets.txt
│   ├── linux-targets.txt
│   ├── domain-controllers.txt
│   └── all-lab-targets.txt
│
├── results/
│
└── notes/
```

---

# 9. Combining Target Formats

NetExec allows combinations of supported target formats.

This means that a command can contain different types of targets.

### Example: IP + Hostname

```bash
nxc smb 192.168.56.101 WIN-LAB02
```

### Example: IP + CIDR

```bash
nxc smb 192.168.56.101 192.168.57.0/29
```

### Example: Range + Target File

```bash
nxc smb 192.168.56.101-105 targets.txt
```

### Example: Multiple CIDR Networks

```bash
nxc smb 192.168.56.0/29 192.168.57.0/29
```

### Important Notes

- Confirm every supplied target is within the authorized scope.
- Avoid duplicate entries where possible.
- Keep large assessments separated into manageable target groups.
- Verify target resolution before protocol testing.

---

# 10. Target Validation

Target validation is the process of checking whether the specified targets are correct and belong to the intended assessment scope.

### 10.1 Identify Local IP Addresses

```bash
ip -br addr
```

### 10.2 Inspect Routing Table

```bash
ip route
```

### 10.3 Check Target Reachability

```bash
ping -c 4 <authorized_target>
```

ICMP may be blocked, so a failed ping does not prove that a target is offline.

### 10.4 Check SMB Port

```bash
nc -vz -w 3 <authorized_target> 445
```

### 10.5 Validate Hostname

```bash
getent hosts <authorized_hostname>
```

### 10.6 Validate Target File

```bash
cat targets.txt
```

Count the lines:

```bash
wc -l targets.txt
```

Remove empty lines for inspection:

```bash
grep -v '^[[:space:]]*$' targets.txt
```

Check for duplicate entries:

```bash
sort targets.txt | uniq -d
```

### Validation Checklist

| Check | Purpose |
|---|---|
| IP validation | Confirm address format |
| CIDR validation | Confirm network boundaries |
| Hostname resolution | Confirm DNS mapping |
| Target file review | Confirm listed systems |
| Scope verification | Confirm authorization |
| Service validation | Confirm protocol availability |

---

# 11. Target Scope Management

Target scope defines which systems are permitted to be assessed.

This is an important part of professional security testing.

### Example Scope Document

```text
Assessment Name: NetExec Lab Assessment

Authorized Network:
192.168.56.0/24

Authorized Targets:
192.168.56.101
192.168.56.102
192.168.56.103

Excluded Targets:
192.168.56.1

Allowed Protocol:
SMB

Assessment Type:
Basic Enumeration

Restrictions:
No destructive testing.
No production systems.
No unauthorized credential testing.
```

### Scope Management Principles

- Use only explicitly authorized targets.
- Keep excluded systems out of target files.
- Verify network boundaries.
- Document any scope changes.
- Avoid using broad ranges without approval.

### Why Is Scope Important?

Incorrect target selection can result in:

- Unintended service requests.
- Contact with production systems.
- Testing outside the authorized environment.
- Unnecessary network traffic.
- Inaccurate assessment results.

---

# 12. Practical Exercises

## Exercise 01 — Single Target

**Objective:** Specify one Windows lab machine.

Command:

```bash
nxc smb <authorized_target>
```

Tasks:

- [ ] Identify the target IP.
- [ ] Verify the address.
- [ ] Execute the command.
- [ ] Record the result.

---

## Exercise 02 — Multiple Targets

**Objective:** Specify multiple authorized hosts.

Command:

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

Tasks:

- [ ] Execute the command.
- [ ] Compare both results.
- [ ] Record hostnames.
- [ ] Identify unsuccessful connections.

---

## Exercise 03 — CIDR

**Objective:** Specify a small authorized lab subnet.

Command:

```bash
nxc smb <authorized_target_range>
```

Tasks:

- [ ] Identify the subnet.
- [ ] Calculate the address range.
- [ ] Confirm authorization.
- [ ] Execute the command.
- [ ] Record responding systems.

---

## Exercise 04 — IP Range

**Objective:** Specify a continuous sequence of lab addresses.

Command:

```bash
nxc smb <authorized_ip_range>
```

Tasks:

- [ ] Identify the starting address.
- [ ] Identify the ending address.
- [ ] Verify the range.
- [ ] Execute the command.
- [ ] Document the results.

---

## Exercise 05 — Hostname

**Objective:** Connect using a hostname.

Command:

```bash
nxc smb <authorized_hostname>
```

Tasks:

- [ ] Verify hostname resolution.
- [ ] Execute the command.
- [ ] Compare with the IP-based connection.
- [ ] Document differences.

---

## Exercise 06 — Target File

**Objective:** Create and use a target file.

Create:

```bash
nano targets.txt
```

Add authorized targets:

```text
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

Execute:

```bash
nxc smb targets.txt
```

Tasks:

- [ ] Create the target file.
- [ ] Add valid targets.
- [ ] Inspect the file.
- [ ] Execute NetExec.
- [ ] Record the results.

---

# 13. Troubleshooting

## 13.1 Invalid IP Address

**Possible Problem:**

```text
Invalid target
```

Possible causes:

- Incorrect IP format.
- Typographical error.
- Unsupported target syntax.

Suggested actions:

```bash
ip -br addr
```

Verify the target address and compare it with the lab inventory.

---

## 13.2 CIDR Syntax Error

**Possible Problem:**

The supplied network range is invalid.

Example of valid CIDR:

```text
192.168.56.0/24
```

Example of invalid CIDR:

```text
192.168.56.0/abc
```

Use a subnet calculator to verify the network prefix.

---

## 13.3 Target File Not Found

**Example:**

```text
No such file or directory
```

Check the current directory:

```bash
pwd
```

List files:

```bash
ls -la
```

Use the absolute path:

```bash
nxc smb /home/<lab_username>/targets.txt
```

---

## 13.4 Hostname Resolution Failure

**Example:**

```text
Name or service not known
```

Check:

```bash
getent hosts <authorized_hostname>
```

Verify DNS configuration and local hostname mappings.

---

## 13.5 Unexpected Targets

If the command includes systems outside the intended scope:

1. Stop the assessment.
2. Review the supplied target parameters.
3. Inspect the target file.
4. Verify the CIDR boundaries.
5. Correct the target list.
6. Resume only after confirming scope.

---

## 13.6 Troubleshooting Reference

| Problem | Likely Cause | Suggested Action |
|---|---|---|
| Invalid target | Incorrect syntax | Verify target format |
| CIDR error | Incorrect prefix | Validate CIDR |
| File not found | Wrong path | Check `pwd` and file location |
| DNS error | Hostname unresolved | Check DNS |
| Unexpected host | Incorrect scope | Review target list |
| No response | Service or network issue | Verify routing and service availability |

---

# 14. Quick Reference

### Single IP

```bash
nxc smb <authorized_target>
```

### Multiple IPs

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### CIDR

```bash
nxc smb <authorized_target_range>
```

### IP Range

```bash
nxc smb <authorized_ip_range>
```

### Hostname

```bash
nxc smb <authorized_hostname>
```

### FQDN

```bash
nxc smb <authorized_fqdn>
```

### Target File

```bash
nxc smb targets.txt
```

### Multiple Networks

```bash
nxc smb <authorized_range_1> <authorized_range_2>
```

### Check Local IP

```bash
ip -br addr
```

### Check Routes

```bash
ip route
```

### Validate Hostname

```bash
getent hosts <authorized_hostname>
```

### Count Target Entries

```bash
wc -l targets.txt
```

### Find Duplicate Targets

```bash
sort targets.txt | uniq -d
```

---

# 15. Lab Notes Template

| Field | Recorded Value |
|---|---|
| Lab Date | `<date>` |
| NetExec Version | `<nxc_version>` |
| Protocol | SMB |
| Target Format | `<ip_cidr_range_hostname_file>` |
| Target | `<authorized_target>` |
| Scope | `<authorized_scope>` |
| Number of Targets | `<target_count>` |
| Responding Systems | `<responding_count>` |
| Failed Connections | `<failed_count>` |
| Observations | `<notes>` |

---

# 16. Lab Completion Checklist

### Target Formats

- [ ] Single IP address.
- [ ] Multiple IP addresses.
- [ ] CIDR notation.
- [ ] IP ranges.
- [ ] Hostnames.
- [ ] Fully qualified domain names.
- [ ] Target files.
- [ ] Combined target formats.

### Validation

- [ ] Local network identified.
- [ ] Routing inspected.
- [ ] Target addresses verified.
- [ ] Hostname resolution tested.
- [ ] Target files inspected.
- [ ] Scope confirmed.

### Practical Skills

- [ ] Execute a single-target command.
- [ ] Execute a multiple-target command.
- [ ] Execute a CIDR command.
- [ ] Execute an IP range command.
- [ ] Execute a target-file command.
- [ ] Document results.

---

# 17. Lab Summary

This lab covered the target specification capabilities of NetExec.

| Topic | Result |
|---|---|
| Single IP | Can specify one target |
| Multiple IPs | Can specify multiple hosts |
| CIDR | Understands subnet notation |
| IP Ranges | Can specify continuous ranges |
| Hostnames | Can use DNS-resolved names |
| Target Files | Can manage target inventories |
| Combined Formats | Understands mixed target input |
| Validation | Can verify target definitions |
| Scope Management | Understands authorized boundaries |

Target specification is a foundational skill for every NetExec assessment.

Correct target selection reduces unnecessary traffic and prevents accidental testing outside the approved scope.

---

# 18. Next Lab

## Lab 05 — Basic Authentication

The next lab introduces authentication methods in NetExec.

Topics:

- Username and password authentication.
- Domain authentication.
- Local authentication.
- NTLM hash authentication.
- Authentication result interpretation.
- Credential handling.
- Authentication troubleshooting.
- Safe credential validation workflows.

---

# References

- NetExec Official Wiki — Target Formats: https://www.netexec.wiki/getting-started/target-formats
- NetExec Official GitHub Repository: https://github.com/Pennyw0rth/NetExec
- NetExec Official Documentation: https://www.netexec.wiki/
- Python IP Address Library: https://docs.python.org/3/library/ipaddress.html
- ipcalc Documentation: https://github.com/kjokjo/ipcalc

---

# Document Information

| Field | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 05 — Labs |
| Part | Part 01 — Basic Usage |
| Lab Number | 04 |
| Document | Target Specification |
| Version | 1.0 |
| Difficulty | Beginner |
| Type | Practical Lab Guide |
| Status | Initial Version |

---

**NetExec Master Academy**

*Learn. Practice. Validate. Document.*

**Authorized Lab Use Only.**