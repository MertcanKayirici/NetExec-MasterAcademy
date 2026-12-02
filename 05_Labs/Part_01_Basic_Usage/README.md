# Part 01 — Basic Usage

> **NetExec Master Academy**  
> **Module:** Basic Usage  
> **Level:** Beginner  
> **Labs:** 01–05  
> **Primary Protocol:** SMB  
> **Objective:** Build a reliable foundation for using NetExec in authorized lab environments.

---

## 1. Overview

Part 01 introduces the fundamental concepts required to use NetExec effectively.

Before moving into protocol-specific enumeration, module execution, or realistic network assessments, you should understand how to:

- Prepare an isolated penetration-testing lab.
- Install and verify NetExec.
- Establish basic connections to authorized targets.
- Specify targets using different addressing methods.
- Authenticate using supported credential formats.
- Interpret basic command output.
- Maintain a clearly defined assessment scope.

This section focuses on command-line fundamentals rather than advanced exploitation or extensive enumeration.

### Learning Outcomes

By completing this section, you should be able to:

1. Prepare a functional lab environment.
2. Verify your NetExec installation.
3. Execute basic protocol connection tests.
4. Identify and specify individual and multiple targets.
5. Use username and password authentication.
6. Understand local and domain authentication contexts.
7. Recognize common authentication results.
8. Troubleshoot basic connectivity and authentication problems.

---

## 2. Lab Structure

```text
Part_01_Basic_Usage/
│
├── 01_Lab_Environment.md
├── 02_NetExec_Installation.md
├── 03_Basic_Connection.md
├── 04_Target_Specification.md
├── 05_Basic_Authentication.md
│
└── README.md
```

### Lab Index

| Lab | Document | Main Objective |
|---|---|---|
| 01 | Lab Environment | Prepare the testing environment |
| 02 | NetExec Installation | Install and verify NetExec |
| 03 | Basic Connection | Establish basic protocol connections |
| 04 | Target Specification | Learn target addressing methods |
| 05 | Basic Authentication | Understand authentication methods |

---

## 3. Learning Path

Complete the labs in the following order.

### Lab 01 — Lab Environment

**File:** [`01_Lab_Environment.md`](./01_Lab_Environment.md)

Prepare the infrastructure required for the academy.

Topics:

- Virtual machine preparation
- Attacker machine configuration
- Windows target preparation
- Linux target preparation
- Network topology
- IP addressing
- Connectivity verification
- Lab credentials
- Network isolation

**Expected result:** A working and isolated testing environment.

### Lab 02 — NetExec Installation

**File:** [`02_NetExec_Installation.md`](./02_NetExec_Installation.md)

Install NetExec and verify that its command-line interface works correctly.

Topics:

- Installation prerequisites
- Python environment
- Package installation
- Dependency management
- Version verification
- Protocol availability
- Installation troubleshooting

**Expected result:** A functional NetExec installation.

### Lab 03 — Basic Connection

**File:** [`03_Basic_Connection.md`](./03_Basic_Connection.md)

Learn the basic structure of NetExec commands and establish connections to lab targets.

Topics:

- NetExec command structure
- Protocol selection
- Target selection
- Basic connection tests
- Output interpretation
- Connection troubleshooting

**Expected result:** Ability to execute and interpret basic NetExec connection commands.

### Lab 04 — Target Specification

**File:** [`04_Target_Specification.md`](./04_Target_Specification.md)

Learn how to define targets for individual and multi-host assessments.

Topics:

- Single IP addresses
- Multiple IP addresses
- CIDR notation
- IP ranges
- Hostnames
- Fully qualified domain names
- Target files
- Mixed target lists
- Scope validation

**Expected result:** Ability to define authorized assessment targets accurately.

### Lab 05 — Basic Authentication

**File:** [`05_Basic_Authentication.md`](./05_Basic_Authentication.md)

Understand how NetExec handles authentication across supported environments.

Topics:

- Username and password authentication
- Local authentication
- Domain authentication
- NTLM hash authentication
- Null authentication
- Guest authentication
- Kerberos authentication basics
- Authentication result interpretation
- Credential handling

**Expected result:** Ability to perform basic authentication tests using authorized lab credentials.

---

## 4. Prerequisites

Before starting, make sure you have the following:

| Requirement | Description |
|---|---|
| Attacker machine | Linux environment or supported Python environment |
| NetExec | Installed and operational |
| Windows target | Authorized Windows lab machine |
| Network | Isolated virtual network |
| Credentials | Lab-specific accounts |
| Terminal | Bash or compatible command-line interface |
| Basic knowledge | IP addressing and basic networking |

### Recommended Knowledge

You should have a basic understanding of:

- IPv4 addressing
- TCP and UDP
- Common network ports
- SMB fundamentals
- Windows local accounts
- Windows domain accounts
- Linux command-line usage

You do not need advanced Active Directory knowledge to complete this section.

---

## 5. Lab Environment Reference

Use the following placeholders throughout the academy.

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Single authorized target IP |
| `<authorized_target_range>` | Authorized target range |
| `<authorized_hostname>` | Target hostname |
| `<lab_username>` | Lab username |
| `<lab_password>` | Lab password |
| `<lab_domain>` | Lab domain |
| `<domain_controller_fqdn>` | Domain controller FQDN |

Example lab topology:

```text
                 Isolated Lab Network
                         |
          +--------------+--------------+
          |              |              |
       Attacker       Windows         Linux
       Machine        Target          Target
          |              |              |
     NetExec         SMB/RPC          SSH
```

Example addressing scheme:

| Machine | Example Address |
|---|---|
| Attacker | `192.168.56.10` |
| Windows Target | `192.168.56.20` |
| Linux Target | `192.168.56.30` |
| Domain Controller | `192.168.56.40` |

These addresses are illustrative. Replace them with the actual addresses configured in your isolated lab.

---

## 6. Core Command Reference

The following examples summarize the basic command patterns introduced in Part 01.

### General Syntax

```bash
nxc <protocol> <target> [options]
```

### Display Help

```bash
nxc --help
```

### Display Protocol Help

```bash
nxc smb --help
```

### Check a Single Target

```bash
nxc smb <authorized_target>
```

### Check Multiple Targets

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### Check an Authorized Network Range

```bash
nxc smb <authorized_target_range>
```

### Authenticate with Credentials

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Authenticate with Domain Credentials

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Authenticate with an NTLM Hash

```bash
nxc smb <authorized_target> -u <lab_username> -H <NT_HASH>
```

> **Important:** Command availability and supported options can vary by protocol and NetExec version. Consult the corresponding protocol help output before using an option.

---

## 7. Basic Output Interpretation

During the first five labs, pay attention to the information returned by NetExec.

| Output Element | What to Understand |
|---|---|
| Target address | Which machine was contacted |
| Hostname | Remote machine identity |
| Operating system | Detected operating system information |
| Protocol | Service or protocol being tested |
| Port | Service port |
| Signing | Protocol signing information, when reported |
| Authentication status | Whether authentication succeeded |
| Domain | Authentication or domain context |
| Error message | Why a connection or authentication attempt failed |

### Common Result Categories

- **Connection successful:** The target service responded.
- **Authentication successful:** The supplied credentials were accepted.
- **Authentication failed:** The supplied credentials were not accepted.
- **Connection failed:** The target or service could not be reached.
- **Timeout:** The operation did not complete within the allowed time.

A successful network connection does not automatically mean authentication succeeded.

Likewise, failed authentication does not necessarily mean the target is unavailable.

---

## 8. Operational Safety Rules

All practical exercises in NetExec Master Academy must follow these rules.

1. Use only systems you own or have explicit permission to assess.
2. Keep the lab network isolated from production networks.
3. Use dedicated lab accounts.
4. Do not reuse personal or production credentials.
5. Never publish passwords, hashes, tokens, or private keys.
6. Define the target scope before executing commands.
7. Avoid unnecessary authentication attempts.
8. Record the commands and results of each exercise.
9. Stop if a target falls outside the authorized scope.
10. Treat all collected information as sensitive lab data.

### Scope Validation

Before running a command, confirm:

```text
[ ] Target belongs to the authorized lab.
[ ] Target address is correct.
[ ] Protocol is appropriate.
[ ] Credentials belong to the lab.
[ ] The action is within the exercise scope.
```

---

## 9. Progress Tracker

Use this table to track your progress.

| Lab | Topic | Status | Notes |
|---|---|---|---|
| 01 | Lab Environment | [ ] Not Started | |
| 02 | NetExec Installation | [ ] Not Started | |
| 03 | Basic Connection | [ ] Not Started | |
| 04 | Target Specification | [ ] Not Started | |
| 05 | Basic Authentication | [ ] Not Started | |

### Completion Requirements

Before marking Part 01 as complete, verify that you can:

```text
[ ] Prepare an isolated lab environment.
[ ] Verify the attacker and target machines.
[ ] Install NetExec successfully.
[ ] Display NetExec help information.
[ ] Identify available protocols.
[ ] Execute a basic SMB connection test.
[ ] Specify a single target.
[ ] Specify multiple targets.
[ ] Use CIDR notation.
[ ] Use a target file.
[ ] Authenticate with a username and password.
[ ] Understand local and domain authentication.
[ ] Interpret successful and failed authentication results.
[ ] Troubleshoot basic connection problems.
[ ] Document your lab results.
```

---

## 10. Lab Notes Template

Use this template to record the results of each exercise.

```markdown
# Lab Notes

## Lab Information

- Lab Number:
- Lab Name:
- Date:
- NetExec Version:
- Attacker IP:
- Target IP:

## Objective

Describe what you wanted to test.

## Commands Executed

```bash
# Record the commands used in the lab.
```

## Results

- Connection Status:
- Authentication Status:
- Detected Information:
- Errors:

## Analysis

Explain what the results mean.

## Troubleshooting

Record any problems and how they were resolved.

## Key Takeaways

- 
- 
- 
```

Do not include real passwords, private keys, or reusable authentication secrets in your notes.

---

## 11. Troubleshooting Checklist

If a command does not work, check the following:

| Problem | Things to Verify |
|---|---|
| `nxc: command not found` | Installation and PATH |
| Connection timeout | Target address, routing, firewall |
| Connection refused | Target service and listening port |
| Authentication failure | Username, password, account context |
| DNS resolution failure | DNS configuration and hostname |
| Unexpected output | Protocol help and NetExec version |
| Permission denied | Account privileges and access policy |

### Recommended Diagnostic Order

```text
1. Verify the target address.
2. Verify network connectivity.
3. Verify that the required service is reachable.
4. Verify the selected protocol.
5. Verify authentication parameters.
6. Inspect the complete error output.
7. Consult protocol-specific help.
```

---

## 12. Knowledge Check

Answer these questions before moving to Part 02.

1. What is the general structure of a NetExec command?
2. What is the difference between a protocol and a target?
3. What is CIDR notation used for?
4. Why should target scope be defined before an assessment?
5. What is the difference between local and domain authentication?
6. Does a successful connection guarantee successful authentication?
7. What information can NetExec return about a remote machine?
8. Why should lab credentials be separated from production credentials?
9. What should you check when a target connection times out?
10. Why is it important to record command output and observations?

---

## 13. Next Section

<details>
<summary>Part 02 — Enumeration</summary>

**Next directory:** `Part_02_Enumeration/`

The next section moves from basic connections into structured information gathering.

Planned labs:

| Lab | Topic |
|---|---|
| 06 | SMB Enumeration |
| 07 | Share Enumeration |
| 08 | User Enumeration |
| 09 | Group Enumeration |
| 10 | Domain Enumeration |

**Next document:** [`../Part_02_Enumeration/06_SMB_Enumeration.md`](../Part_02_Enumeration/06_SMB_Enumeration.md)

</details>

---

## 14. Completion Summary

After completing Part 01, you should have a working NetExec environment and a solid understanding of its basic command structure.

You should be comfortable with:

- Preparing the lab.
- Installing and verifying NetExec.
- Connecting to authorized targets.
- Specifying target addresses.
- Supplying authentication parameters.
- Interpreting basic results.
- Troubleshooting common problems.

**Part 01 Complete — Basic Usage**

**Next:** Part 02 — Enumeration