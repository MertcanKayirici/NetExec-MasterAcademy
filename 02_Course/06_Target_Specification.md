# 06 - Target Specification

> **NetExec Master Academy — Course 06**

---

## 1. Introduction

NetExec accepts different network target formats through a consistent command structure.

A target can be specified using the following formats:

- Single IP address
- Multiple IP addresses
- CIDR notation
- IP range
- Hostname
- File containing a list of targets
- A combination of these formats

General command structure:

```bash
nxc <protocol> <target(s)> [options]
```

Example:

```bash
nxc smb <authorized_target>
```

Here, `<authorized_target>` represents a system that you are explicitly authorized to assess in your lab environment.

**Lesson objective:** Understand the different ways targets can be specified in NetExec and how these inputs are processed.

---

## 2. Single IP Address

The most basic target specification method is using a single IP address.

Example:

```bash
nxc smb 192.0.2.10
```

`192.0.2.10` belongs to the TEST-NET-1 address range reserved for documentation and examples. It is not a real lab target.

An IPv4 address consists of four octets:

```text
192 . 0 . 2 . 10
 |   |   |   |
 1   2   3   4
```

IPv4 addresses are 32 bits long.

### Use Cases

- Identifying a single lab machine.
- Assessing a specific server.
- Verifying a target in a test environment.

---

## 3. Multiple IP Addresses

NetExec supports specifying multiple targets in a single command.

General syntax:

```bash
nxc <protocol> <target_1> <target_2> <target_3>
```

Documentation example:

```bash
nxc smb 192.0.2.10 192.0.2.20
```

In this format, each target is provided as a separate argument.

### Important Considerations

- Ensure every target is within the authorized scope.
- Execution time and resource consumption may increase as the number of targets grows.
- Target accessibility is evaluated independently.
- A connection failure on one target does not necessarily mean that all other targets will fail.

---

## 4. CIDR Notation

CIDR (Classless Inter-Domain Routing) is a notation that specifies an IP address together with its network prefix length.

Example:

```text
192.0.2.0/24
```

In this example:

- `192.0.2.0`: Network address
- `/24`: Network prefix length

IPv4 addresses consist of 32 bits.

A `/24` network contains:

- Network bits: 24
- Host bits: 8
- Total addresses: \(2^8 = 256\)

### CIDR Examples

| CIDR | Total IPv4 Addresses |
|---|---:|
| `/24` | 256 |
| `/25` | 128 |
| `/26` | 64 |
| `/27` | 32 |
| `/28` | 16 |
| `/30` | 4 |

These values represent total address counts. The number of usable host addresses depends on the network type and addressing rules.

### Using CIDR with NetExec

General syntax:

```bash
nxc <protocol> <network>/<prefix>
```

Documentation example:

```bash
nxc smb 192.0.2.0/24
```

Before using this format against a real network, verify that the entire network range is included in your authorized testing scope.

### CIDR Calculation Example

For `192.0.2.0/26`:

\[
2^{32-26}=2^6=64
\]

The network contains 64 total IPv4 addresses.

---

## 5. IP Range

NetExec also supports specifying IP address ranges.

General format:

```text
192.0.2.10-25
```

This notation represents a range within the final octet.

Multiple ranges can be specified in the same command.

Documentation example:

```bash
nxc smb 192.0.2.10-15 198.51.100.20-25
```

This example contains two separate IP ranges.

### CIDR vs IP Range

| Feature | CIDR | IP Range |
|---|---|---|
| Notation | Such as `/24` | Such as `10-20` |
| Network prefix | Uses a prefix | Does not use a prefix |
| Flexibility | Based on network boundaries | Explicitly specified range |
| Use case | Defining a subnet | Defining a specific address range |

Always verify the authorized target scope when using either format.

---

## 6. Hostname Targets

NetExec supports hostnames in addition to IP addresses.

General syntax:

```bash
nxc <protocol> <hostname>
```

Documentation example:

```bash
nxc smb server.example.invalid
```

The `.invalid` domain is reserved for example usage and is not intended to resolve to a real destination.

### DNS Resolution When Using Hostnames

When a hostname is specified, its corresponding IP address must be resolved.

Simplified resolution process:

```text
Hostname
   |
   v
DNS Resolution
   |
   v
IP Address
   |
   v
Connection Attempt
```

If DNS resolution fails, NetExec may be unable to establish a connection to the target.

### Hostname vs IP Address

| Hostname | IP Address |
|---|---|
| Human-readable name | Numeric address |
| May require DNS resolution | Can be used directly as an address |
| Depends on DNS records | Does not require DNS resolution |
| Important in environments using Kerberos | May behave differently in certain authentication scenarios |

Hostname and domain information are particularly important in environments that use Kerberos.

---

## 7. Target Files

Target files can be used to manage multiple targets more efficiently.

Example `targets.txt`:

```text
192.0.2.10
192.0.2.20
198.51.100.10
server.example.invalid
```

NetExec command:

```bash
nxc smb ~/targets.txt
```

Here, `~/targets.txt` is the path to the file containing the target list.

### Recommended Directory Structure

```text
NetExec-Lab/
│
├── targets/
│   ├── targets.txt
│   ├── lab-servers.txt
│   └── lab-workstations.txt
│
└── notes/
    └── target-scope.md
```

### Example Target File

`lab-servers.txt`:

```text
192.0.2.10
192.0.2.20
server1.example.invalid
```

Command:

```bash
nxc smb ~/NetExec-Lab/targets/lab-servers.txt
```

### Target File Best Practices

- Use one target per line.
- Check for empty or malformed entries.
- Compare the target list against the authorized testing scope.
- Verify file paths before execution.
- Do not publish sensitive information about real systems in public repositories.
- Keep target files up to date.

---

## 8. Combining Target Formats

NetExec supports specifying different target formats in the same command.

Examples documented in the official target format documentation:

```bash
nxc <protocol> 192.168.1.0 192.168.0.2
```

```bash
nxc <protocol> 192.168.1.0/24
```

```bash
nxc <protocol> 192.168.1.0-28 10.0.0.1-67
```

```bash
nxc <protocol> ~/targets.txt
```

These examples demonstrate different ways of specifying targets.

**Important:** When combining target formats, ensure that the target arguments are separated correctly. Also inspect the help output for the selected protocol.

---

## 9. Target Processing in NetExec

NetExec does not simply receive a target from the command line and immediately execute an operation. It also includes a processing stage that handles target inputs before execution.

The source code performs this operation through the `process_targets(args)` function.

Relevant file:

```text
nxc/
└── parsers/
    └── ip.py
```

Relevant section of the main execution flow:

```python
args, version_info = gen_cli_args()
targets = process_targets(args)
```

After this stage, the processed targets are passed to the protocol execution mechanism.

### Simplified Processing Flow

```text
Command Line Input
        |
        v
   Argument Parsing
        |
        v
   Target Processing
        |
        v
   Protocol Selection
        |
        v
   Target Execution
```

This flow provides a conceptual overview of how NetExec handles target inputs.

### DNS Resolution

Target DNS resolution may also occur in the connection layer.

In the source code, this operation is performed through the `resolver()` method.

Therefore, correct DNS configuration is important when using hostnames.

---

## 10. Target Specification Best Practices

Follow these practices when specifying targets.

### 10.1 Scope Validation

The fact that a target is reachable does not mean that you are authorized to test it.

Always follow the formally defined testing scope.

### 10.2 Use Separate Target Lists

Create separate target files for different groups of systems.

Example:

```text
targets/
├── domain-controllers.txt
├── servers.txt
└── workstations.txt
```

### 10.3 Validate Network Information

Before executing a command:

- Validate IP addresses.
- Check CIDR prefixes.
- Verify IP ranges.
- Validate hostname records.
- Review target file contents.

### 10.4 Avoid Unnecessary Scope Expansion

Assessing an entire `/24` network is not the same as assessing a single server.

Only include targets that are necessary for the authorized assessment.

---

## 11. Common Target Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Invalid target | Incorrect target format | Verify the IP or hostname format |
| DNS resolution failed | Hostname cannot be resolved | Check DNS records and configuration |
| File not found | Target file cannot be located | Verify the file path |
| Connection refused | Target refuses the connection | Check the service and port in the authorized environment |
| Timeout | Target does not respond or network access is unavailable | Check network connectivity |
| Unexpected targets | Target file contains unintended entries | Review the file contents |

### Troubleshooting Approach

```text
Command Error
     |
     v
Check Target Syntax
     |
     v
Check File Path
     |
     v
Check DNS Resolution
     |
     v
Check Network Connectivity
     |
     v
Review Protocol Configuration
```

---

## 12. Practical Exercises

Perform these exercises only in your own authorized lab environment.

### Exercise 1 — Single Target

Construct a command using a single IP address.

```bash
nxc smb <authorized_target>
```

Questions:

- Which protocol is selected?
- Which argument specifies the target?
- What is the purpose of this command?

### Exercise 2 — CIDR Understanding

Calculate the total number of addresses represented by the following CIDR ranges:

```text
192.0.2.0/24
192.0.2.0/26
192.0.2.0/28
```

### Exercise 3 — Target File

Create a `targets.txt` file.

Add only systems from your authorized lab environment.

Use the file path as a target in a NetExec command.

### Exercise 4 — Hostname

Construct a command using the hostname of a test machine in your lab environment.

Verify whether DNS resolution is successful.

### Exercise 5 — Target Format Comparison

Compare the following formats:

```text
192.0.2.10
192.0.2.0/24
192.0.2.10-20
server.example.invalid
~/targets.txt
```

Explain when each format should be used.

---

## 13. Knowledge Check

1. Which target formats does NetExec support?
2. What does `/24` represent in CIDR notation?
3. How is an IP range specified?
4. Why is DNS important when using hostnames?
5. How can a file containing a target list be used?
6. What is the name of the function responsible for processing targets in the NetExec source code?
7. Why does target accessibility not imply authorization to test it?

---

## 14. Key Takeaways

After completing this lesson, you should be able to:

- Specify a target using a single IP address.
- Understand how multiple IP addresses are provided.
- Interpret CIDR notation.
- Recognize IP range formats.
- Understand hostname-based target specification.
- Create and use target files.
- Distinguish between different target formats.
- Understand NetExec's target processing workflow.
- Manage target scope correctly.

---

## 15. Next Lesson

We have learned how to specify targets.

Now we will examine the authentication mechanisms used when connecting to these targets.

**Next:** `07_Authentication_Basics.md`

---

## References

- [NetExec Wiki — Target Formats](https://www.netexec.wiki/getting-started/target-formats)
- [NetExec Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec GitHub — nxc/netexec.py](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py)
- [NetExec GitHub — nxc/parsers/ip.py](https://github.com/Pennyw0rth/NetExec/tree/main/nxc/parsers)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>