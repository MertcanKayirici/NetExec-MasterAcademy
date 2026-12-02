# Lab 03 — Basic Connection

**Version:** 1.0

**Document Type:** Practical Lab Guide

**Language:** English

**Difficulty Level:** Beginner

**Prerequisites:** Lab 01 — Lab Environment, Lab 02 — NetExec Installation

**Lab Section:** Part 01 — Basic Usage

---

## Description

This lab introduces the fundamental connection workflow of NetExec.

NetExec uses a protocol-oriented command structure. The operator specifies a protocol, one or more targets, and optional authentication parameters.

The primary objective is to establish basic connections to authorized lab systems and understand the information returned by NetExec.

This lab covers:

- NetExec command structure.
- Protocol selection.
- Basic SMB connections.
- Target identification.
- Connection status interpretation.
- Hostname and IP-based connections.
- Basic authenticated connections.
- Connection troubleshooting.
- Practical verification exercises.

All commands must be executed against systems within an authorized lab environment.

---

# 1. Lab Objectives

### Learning Objectives

By completing this lab, you should be able to:

- Understand the basic NetExec command structure.
- Select the appropriate protocol.
- Connect to a target using its IP address.
- Connect to a target using its hostname.
- Understand basic SMB connection results.
- Distinguish network connectivity from authentication success.
- Identify common connection failures.
- Document connection results.

### Lab Requirements

| Requirement | Description |
|---|---|
| NetExec | Installed and operational |
| Attacker Machine | Kali Linux or Ubuntu |
| Target Machine | Authorized Windows or Linux VM |
| Network | Isolated lab network |
| Protocol | SMB |
| Target Address | `<authorized_target>` |
| Credentials | Optional lab credentials |

### Lab Topology

```text
              ISOLATED LAB NETWORK
                       |
          +------------+------------+
          |                         |
          v                         v
   ATTACKER MACHINE            TARGET MACHINE
       Linux                      Windows
          |                         |
          |                         |
       NetExec  ---------------->  SMB
          |                       TCP 445
          |
       nxc smb
```

---

# 2. Understanding the NetExec Command Structure

NetExec follows a consistent command structure.

### General Syntax

```bash
nxc <protocol> <target> [options]
```

### Command Components

| Component | Description |
|---|---|
| `nxc` | NetExec command-line executable |
| `<protocol>` | Protocol used for communication |
| `<target>` | Target IP, hostname, range, or file |
| `[options]` | Optional parameters |

### Basic Example

```bash
nxc smb <authorized_target>
```

This command attempts to establish an SMB connection to the specified target.

### Command Structure Diagram

```text
nxc
 |
 +-- Protocol
 |      |
 |      +-- smb
 |      +-- ldap
 |      +-- winrm
 |      +-- mssql
 |      +-- ssh
 |
 +-- Target
 |      |
 |      +-- IP Address
 |      +-- Hostname
 |      +-- IP Range
 |      +-- CIDR
 |      +-- Target File
 |
 +-- Options
        |
        +-- Username
        +-- Password
        +-- Domain
        +-- Authentication Options
```

### Important Concept

The protocol determines how NetExec communicates with the target.

For example:

```bash
nxc smb <authorized_target>
```

uses SMB.

```bash
nxc ssh <authorized_target>
```

uses SSH.

```bash
nxc winrm <authorized_target>
```

uses WinRM.

A protocol must be supported by the target system and reachable through the network.

---

# 3. Checking NetExec Availability

Before connecting to a target, verify that NetExec is operational.

### Step 1 — Check Version

```bash
nxc --version
```

### Step 2 — Display General Help

```bash
nxc --help
```

### Step 3 — Check SMB Help

```bash
nxc smb --help
```

### Step 4 — Verify Executable Location

```bash
command -v nxc
```

### Verification Checklist

- [ ] NetExec command is available.
- [ ] Version information is displayed.
- [ ] General help is available.
- [ ] SMB protocol is available.
- [ ] No installation errors are present.

---

# 4. Understanding SMB Connections

SMB stands for Server Message Block.

It is a network protocol commonly used by Windows systems for:

- File sharing.
- Printer sharing.
- Remote resource access.
- Authentication.
- Named pipe communication.

### Common SMB Ports

| Port | Protocol | Description |
|---|---|---|
| TCP 445 | SMB | Direct-hosted SMB |
| TCP 139 | NetBIOS Session Service | Legacy SMB transport |
| UDP 137 | NetBIOS Name Service | Name resolution |
| UDP 138 | NetBIOS Datagram Service | Datagram communication |

Modern Windows environments commonly use TCP 445 for SMB communication.

### Basic SMB Connection Command

```bash
nxc smb <authorized_target>
```

### Example

```bash
nxc smb 192.168.56.101
```

The address above is an example only. Replace it with the actual address assigned to your authorized lab target.

### What Happens During the Connection?

```text
NetExec
   |
   v
Resolve Target
   |
   v
Connect to SMB Service
   |
   v
Negotiate SMB Protocol
   |
   v
Retrieve Available Server Information
   |
   v
Display Connection Result
```

A basic SMB connection attempt does not require supplying a username and password.

However, successful communication with the SMB service does not mean that authenticated access has been obtained.

---

# 5. Basic Connection Exercises

## Exercise 01 — Connect Using an IP Address

### Objective

Establish an SMB connection using the target's IP address.

### Command

```bash
nxc smb <authorized_target>
```

### Example

```bash
nxc smb 192.168.56.101
```

### Expected Information

Depending on the target and server configuration, NetExec may display:

| Field | Description |
|---|---|
| SMB | Protocol identifier |
| Target IP | Remote system address |
| Port | SMB service port |
| Hostname | Remote computer name |
| OS | Operating system information |
| SMB Version | Negotiated SMB version |
| Signing | SMB signing information |
| Result | Connection or error status |

### Questions

1. Did NetExec reach the target?
2. Which port was used?
3. Was the hostname identified?
4. Was operating system information returned?
5. Was the SMB service available?

Record your results in the lab notes.

---

## Exercise 02 — Connect Using a Hostname

### Objective

Connect to a target using its hostname.

### Command

```bash
nxc smb <authorized_hostname>
```

### Example

```bash
nxc smb WIN-LAB01
```

### Requirements

The attacker machine must be able to resolve the hostname.

Check DNS resolution:

```bash
getent hosts <authorized_hostname>
```

Check name resolution using:

```bash
nslookup <authorized_hostname>
```

### If Hostname Resolution Fails

Verify:

- DNS server configuration.
- Local hosts file.
- Network connectivity.
- Target hostname spelling.

For a controlled lab, a hostname mapping can be added to `/etc/hosts`:

```text
<authorized_target> <authorized_hostname>
```

Example format:

```text
192.168.56.101 WIN-LAB01
```

Edit the file:

```bash
sudo nano /etc/hosts
```

Retry the connection:

```bash
nxc smb <authorized_hostname>
```

---

## Exercise 03 — Connect to Multiple Authorized Targets

### Objective

Check SMB connectivity to multiple known lab systems.

### Command

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### Example

```bash
nxc smb 192.168.56.101 192.168.56.102
```

NetExec processes the supplied targets individually.

### Expected Workflow

```text
                 NetExec
                    |
                    v
             Target List
                    |
          +---------+---------+
          |                   |
          v                   v
     Target 01           Target 02
          |                   |
          v                   v
      SMB Check           SMB Check
          |                   |
          v                   v
       Result 01           Result 02
```

### Important Notes

- Only include targets you are authorized to assess.
- Keep the target list limited to the current lab.
- Record unsuccessful connections.
- Do not interpret a timeout as proof that a system does not exist.

---

# 6. Understanding Connection Output

NetExec displays structured output that helps identify the connection state and target information.

### Example Output Structure

```text
SMB  192.168.56.101  445  WIN-LAB01  Windows 10 / Server ... 
```

The exact output depends on the target, SMB implementation, and NetExec version.

### Output Field Reference

| Field | Meaning |
|---|---|
| SMB | Selected protocol |
| IP Address | Target address |
| 445 | SMB TCP port |
| Hostname | Remote system name |
| Operating System | Detected OS information |
| SMB Information | Negotiated SMB details |

### Common Result Categories

| Result | Meaning |
|---|---|
| Connection successful | NetExec established the protocol connection |
| Connection refused | Target actively rejected the connection |
| Connection timed out | No response was received within the timeout |
| Host unreachable | Network routing or reachability problem |
| Name resolution failed | Hostname could not be resolved |
| Authentication failed | Credentials were rejected |
| Access denied | Connection or operation was not authorized |

### Important Distinction

Three different stages must be understood:

```text
1. NETWORK REACHABILITY
          |
          v
2. PROTOCOL CONNECTION
          |
          v
3. AUTHENTICATION
```

These stages are not interchangeable.

A target may be reachable while its SMB service is unavailable.

An SMB service may be available while authentication fails.

Authentication may succeed while the account has limited permissions.

---

# 7. Basic Authenticated Connection

This section introduces a basic authenticated SMB connection using credentials created specifically for the lab.

### General Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Example

```bash
nxc smb 192.168.56.101 -u labuser -p 'LabPassword123!'
```

The example credentials are placeholders for a controlled training environment. Do not reuse them on real systems.

### Parameter Reference

| Parameter | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-d` | Domain |
| `--local-auth` | Use local authentication where supported |

### Domain Authentication Example

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Local Account Authentication Example

```bash
nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

### Authentication Result Interpretation

NetExec commonly uses the following indicators:

| Indicator | Meaning |
|---|---|
| `[+]` | Successful authentication |
| `[-]` | Failed authentication |
| `(Pwn3d!)` | NetExec identified a level of administrative capability associated with the protocol |

**Important:** `(Pwn3d!)` is not a generic connection-success indicator. It indicates additional privilege or execution capability according to the protocol-specific checks. Its meaning must be interpreted in context.

### Security Notes

- Use dedicated lab accounts.
- Do not place real passwords in shared scripts.
- Avoid storing credentials in Git repositories.
- Do not test guessed credentials against systems without explicit authorization.
- Prefer controlled authentication exercises with known credentials.

---

# 8. Checking SMB Signing Information

SMB signing helps protect SMB communication against certain forms of message tampering and relay attacks.

A basic NetExec SMB connection can display signing information when it is available.

### Command

```bash
nxc smb <authorized_target>
```

### Example Output Concept

```text
SMB  192.168.56.101  445  WIN-LAB01  Windows ... (signing:True)
```

The exact formatting varies by version.

### SMB Signing Reference

| Result | General Meaning |
|---|---|
| `signing:True` | Signing is required or reported as enabled |
| `signing:False` | Signing is not reported as required |

The distinction between signing being supported, enabled, and required matters. Do not interpret a single output field as a complete security assessment.

### Learning Questions

1. Is SMB signing reported?
2. Is signing required?
3. Why does SMB signing matter?
4. What additional checks would be needed to assess SMB security?

Detailed SMB security analysis is covered in the SMB enumeration labs.

---

# 9. Basic Connection Workflow

The following workflow provides a repeatable approach for basic NetExec connections.

### Step 1 — Identify Target

```bash
ip route
```

Record the authorized target address.

### Step 2 — Verify Network Reachability

```bash
ping -c 4 <authorized_target>
```

A failed ping does not necessarily mean that the target is offline. ICMP may be blocked.

### Step 3 — Check SMB Port

```bash
nc -vz -w 3 <authorized_target> 445
```

This checks whether a TCP connection can be established to the SMB port.

### Step 4 — Run NetExec

```bash
nxc smb <authorized_target>
```

### Step 5 — Review Output

Record:

- Target IP.
- Hostname.
- Port.
- OS information.
- SMB information.
- Connection result.

### Step 6 — Test Known Lab Credentials

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Step 7 — Document Results

Save the output and record the test conditions.

### Complete Workflow

```text
Identify Target
      |
      v
Check Network Route
      |
      v
Check Reachability
      |
      v
Check TCP 445
      |
      v
Run NetExec SMB
      |
      v
Review Connection Result
      |
      v
Test Authorized Credentials
      |
      v
Document Findings
```

---

# 10. Troubleshooting

## 10.1 Connection Timed Out

**Example:**

```text
Connection timed out
```

### Possible Causes

- Target is offline.
- Network route is unavailable.
- Firewall blocks TCP 445.
- Target is on another virtual network.
- SMB service is not reachable.

### Diagnostic Commands

```bash
ip route
```

```bash
ping -c 4 <authorized_target>
```

```bash
nc -vz -w 3 <authorized_target> 445
```

### Resolution

Verify the VM network configuration, firewall rules, target address, and service availability.

---

## 10.2 Connection Refused

**Example:**

```text
Connection refused
```

### Possible Causes

- SMB service is not listening.
- Target is rejecting TCP 445.
- Firewall actively rejects the connection.
- Incorrect target address.

### Resolution

Verify that SMB is enabled on the Windows lab target and that TCP 445 is accessible from the attacker machine.

---

## 10.3 Hostname Resolution Failure

**Example:**

```text
Name or service not known
```

### Possible Causes

- DNS configuration problem.
- Incorrect hostname.
- Missing local hostname mapping.
- Network DNS server unavailable.

### Diagnostic Commands

```bash
getent hosts <authorized_hostname>
```

```bash
nslookup <authorized_hostname>
```

### Resolution

Verify DNS settings or use the correct target IP address.

---

## 10.4 Authentication Failure

**Example:**

```text
[-] <lab_domain>\<lab_username>:<redacted>
```

### Possible Causes

- Incorrect username.
- Incorrect password.
- Incorrect domain.
- Account disabled or locked.
- Authentication restrictions.
- Unsupported authentication method.

### Resolution

Verify the lab account configuration and use the correct authentication context.

Avoid repeated authentication attempts that could trigger account lockout.

---

## 10.5 SMB Service Unavailable

### Possible Causes

- SMB disabled.
- TCP 445 blocked.
- Windows file sharing not configured.
- Network profile or firewall configuration prevents access.

### Diagnostic Command

```bash
nc -vz -w 3 <authorized_target> 445
```

### Resolution

Verify the Windows SMB service and firewall configuration.

---

## 10.6 Troubleshooting Matrix

| Problem | Likely Cause | Diagnostic Action |
|---|---|---|
| Timeout | Network or firewall | Check route and TCP 445 |
| Connection refused | Service unavailable | Verify SMB service |
| Hostname error | DNS problem | Check name resolution |
| Authentication failed | Invalid credentials | Verify lab account |
| Access denied | Insufficient permissions | Review account permissions |
| Missing SMB output | Service or protocol issue | Check NetExec help and target configuration |

---

# 11. Lab Exercises

## Exercise 01 — Basic SMB Connection

**Objective:** Connect to the Windows lab target.

Command:

```bash
nxc smb <authorized_target>
```

Tasks:

- [ ] Identify the target IP.
- [ ] Execute the SMB connection command.
- [ ] Record the hostname.
- [ ] Record the reported operating system.
- [ ] Record the SMB port.
- [ ] Interpret the result.

---

## Exercise 02 — Hostname Connection

**Objective:** Connect using a hostname.

Command:

```bash
nxc smb <authorized_hostname>
```

Tasks:

- [ ] Verify hostname resolution.
- [ ] Execute the connection.
- [ ] Compare the result with the IP-based connection.
- [ ] Record any differences.

---

## Exercise 03 — Multiple Target Connections

**Objective:** Check two authorized lab targets.

Command:

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

Tasks:

- [ ] Execute the command.
- [ ] Identify which targets responded.
- [ ] Compare SMB information.
- [ ] Record unsuccessful connections.

---

## Exercise 04 — Authenticated Connection

**Objective:** Authenticate using a known lab account.

Command:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Tasks:

- [ ] Use the dedicated lab account.
- [ ] Execute the command.
- [ ] Identify the authentication result.
- [ ] Determine whether additional privileges are reported.
- [ ] Document the result without exposing the password.

---

## Exercise 05 — Connection Troubleshooting

**Objective:** Identify the reason for a failed connection in a controlled test.

Tasks:

- [ ] Check the target IP.
- [ ] Check network routing.
- [ ] Check TCP 445.
- [ ] Verify SMB availability.
- [ ] Verify hostname resolution if applicable.
- [ ] Identify the failure stage.

---

# 12. Lab Notes Template

Use the following template to document each connection exercise.

| Field | Recorded Value |
|---|---|
| Date | `<date>` |
| Attacker Machine | `<attacker_hostname>` |
| Target Machine | `<authorized_hostname>` |
| Target IP | `<authorized_target>` |
| Protocol | SMB |
| Port | TCP 445 |
| NetExec Version | `<nxc_version>` |
| Authentication | `<anonymous_or_authenticated>` |
| Connection Result | `<result>` |
| Observations | `<notes>` |

### Example Result Record

```text
Target: WIN-LAB01
IP: 192.168.56.101
Protocol: SMB
Port: 445
Connection: Successful
Hostname: WIN-LAB01
Authentication: Not attempted
Notes: Basic SMB connection information retrieved.
```

---

# 13. Best Practices

### Connection Management

- Verify the target before executing commands.
- Use the correct protocol.
- Start with a single authorized target.
- Avoid unnecessary requests.
- Record the exact command and result.

### Authentication

- Use dedicated lab credentials.
- Avoid exposing passwords in screenshots.
- Do not store plaintext credentials in source control.
- Understand the difference between authentication and authorization.

### Network Assessment

- Check network connectivity independently.
- Do not assume ICMP failure means a host is offline.
- Verify the relevant service port.
- Document firewall and routing limitations.

### Reporting

- Record the NetExec version.
- Record the target address.
- Preserve relevant output.
- Redact sensitive information.
- Distinguish confirmed findings from assumptions.

---

# 14. Quick Reference

### General Command

```bash
nxc <protocol> <target>
```

### Basic SMB Connection

```bash
nxc smb <authorized_target>
```

### Hostname Connection

```bash
nxc smb <authorized_hostname>
```

### Multiple Targets

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### Authenticated SMB Connection

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Domain Authentication

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Local Authentication

```bash
nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

### Check SMB Port

```bash
nc -vz -w 3 <authorized_target> 445
```

### Check Network Route

```bash
ip route
```

### Check Target Reachability

```bash
ping -c 4 <authorized_target>
```

### Check Hostname Resolution

```bash
getent hosts <authorized_hostname>
```

### SMB Help

```bash
nxc smb --help
```

---

# 15. Lab Completion Checklist

### Basic Understanding

- [ ] Understand the NetExec command structure.
- [ ] Understand protocol selection.
- [ ] Understand the target parameter.
- [ ] Understand basic SMB communication.

### Practical Exercises

- [ ] Connect using an IP address.
- [ ] Connect using a hostname.
- [ ] Connect to multiple authorized targets.
- [ ] Perform a basic authenticated connection.
- [ ] Interpret SMB connection output.

### Troubleshooting

- [ ] Understand connection timeout.
- [ ] Understand connection refused.
- [ ] Understand hostname resolution errors.
- [ ] Understand authentication failures.
- [ ] Verify TCP 445 independently.

### Documentation

- [ ] Record target information.
- [ ] Record NetExec version.
- [ ] Save relevant output.
- [ ] Document connection failures.
- [ ] Complete lab notes.

---

# 16. Lab Summary

This lab introduced the basic NetExec connection workflow.

| Topic | Result |
|---|---|
| Command Structure | Understands NetExec syntax |
| Protocol Selection | Understands protocol selection |
| SMB Connection | Can establish basic SMB connections |
| Target Identification | Can use IP addresses and hostnames |
| Multiple Targets | Can test multiple authorized hosts |
| Authentication | Understands basic credential usage |
| Output Interpretation | Can interpret connection results |
| Troubleshooting | Can identify common connection failures |

The next step is to learn how NetExec accepts and processes different target specifications.

---

# 17. Next Lab

## Lab 04 — Target Specification

Topics:

- Single IP addresses.
- Multiple IP addresses.
- CIDR notation.
- IP ranges.
- Hostnames.
- Target files.
- Mixed target lists.
- Target validation.
- Practical target selection exercises.

---

# References

- NetExec Official Repository: https://github.com/Pennyw0rth/NetExec
- NetExec Wiki — Target Formats: https://www.netexec.wiki/getting-started/target-formats
- NetExec Wiki — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
- NetExec Wiki — SMB Protocol: https://www.netexec.wiki/smb-protocol
- NetExec Wiki — Database General Usage: https://www.netexec.wiki/getting-started/database-general-usage

---

# Document Information

| Field | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 05 — Labs |
| Part | Part 01 — Basic Usage |
| Lab Number | 03 |
| Document | Basic Connection |
| Version | 1.0 |
| Difficulty | Beginner |
| Type | Practical Lab Guide |
| Status | Initial Version |

---

**NetExec Master Academy**

*Learn. Practice. Validate. Document.*

**Authorized Lab Use Only.**