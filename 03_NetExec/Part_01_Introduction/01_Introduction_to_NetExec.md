# 01 - Introduction to NetExec

> **NetExec Master Academy — Part 01: Introduction**

---

## 1. Overview

NetExec is an open-source network security assessment tool designed to automate interactions with network services across multiple systems.

It provides a unified command-line interface for performing authentication checks, information gathering, enumeration, and authorized remote operations across different network protocols.

NetExec is particularly useful in Windows network and Active Directory environments, where security professionals often need to assess multiple hosts and services using consistent workflows.

Instead of manually interacting with every service individually, NetExec provides protocol-specific functionality through a common interface.

The tool is commonly used during:

- Internal network security assessments.
- Active Directory security assessments.
- Penetration testing engagements.
- Infrastructure security reviews.
- Authorized enumeration activities.
- Security configuration assessments.

NetExec is the community-maintained continuation of CrackMapExec, developed under a new project name with an emphasis on open-source collaboration and continued development.

---

## 2. Learning Objectives

After completing this lesson, you will be able to:

- Understand the purpose of NetExec.
- Explain its role in network security assessments.
- Understand the relationship between NetExec and CrackMapExec.
- Identify the main capabilities of NetExec.
- Recognize the protocols supported by NetExec.
- Understand its basic command structure.
- Identify common environments where NetExec is used.
- Understand the importance of authorized usage.

---

## 3. What Is NetExec?

NetExec, commonly abbreviated as **NXC**, is a network execution and security assessment tool.

It is designed to interact with network services and automate common assessment operations across multiple systems.

NetExec provides functionality for:

- Authentication validation.
- Network service enumeration.
- User and group information gathering.
- Share enumeration.
- Domain information gathering.
- Remote command execution where supported and authorized.
- Protocol-specific module execution.
- Assessment data collection and organization.

The tool uses a protocol-based architecture.

This means that the user selects a protocol and then supplies the appropriate target, credentials, and options.

For example:

```bash
nxc smb <authorized_target>
```

This command selects the SMB protocol and attempts to communicate with the specified target.

The actual operations available depend on the selected protocol, supplied credentials, target configuration, and NetExec version.

---

## 4. Why NetExec Is Important

Modern enterprise networks contain many interconnected systems.

A typical Windows-based environment may include:

- Workstations.
- Windows servers.
- Domain controllers.
- File servers.
- Database servers.
- Remote management services.
- Authentication infrastructure.

Assessing these systems individually can become time-consuming.

NetExec helps simplify this process by providing a common interface for interacting with multiple network services.

### 4.1 Centralized Interaction

NetExec supports several network protocols through a unified command-line interface.

Instead of learning a completely different command structure for every supported protocol, users can work with a consistent general pattern.

### 4.2 Multi-Host Operations

NetExec can work with multiple targets.

This is useful when an authorized assessment requires checking several systems for service availability, authentication behavior, or configuration information.

### 4.3 Authentication Assessment

NetExec supports different authentication methods depending on the selected protocol.

These methods include:

- Username and password authentication.
- NTLM hash authentication where supported.
- Kerberos authentication where supported.
- Domain authentication.
- Local account authentication.

### 4.4 Enumeration Capabilities

NetExec can collect information from accessible network services.

Examples include:

- SMB shares.
- Domain users.
- Domain groups.
- Computer accounts.
- Session information.
- Password policy information.

The exact enumeration options vary by protocol.

### 4.5 Modular Functionality

NetExec includes protocol-specific modules that extend its functionality.

Modules allow users to perform additional operations without requiring every feature to be implemented directly in the main command structure.

---

## 5. NetExec and CrackMapExec

NetExec originated from the development history of CrackMapExec.

Understanding this relationship is important because older tutorials, documentation, and security assessment reports may still use the CrackMapExec name.

### 5.1 CrackMapExec

CrackMapExec was originally created in 2015 by byt3bl33d3r.

The project became widely used for network security assessments, particularly in Windows and Active Directory environments.

In 2019, mpgn began maintaining the project and continued its development for several years.

### 5.2 Transition to NetExec

In September 2023, mpgn retired from maintaining CrackMapExec.

Following this change, active contributors continued developing the project under the name **NetExec**.

The transition also aimed to provide a more community-driven development process.

### 5.3 Project Timeline

```text
2015
 │
 ▼
CrackMapExec Created
 │
 ▼
2019
 │
 ▼
Project Maintained by mpgn
 │
 ▼
September 2023
 │
 ▼
Maintainer Retirement
 │
 ▼
NetExec Development
 │
 ▼
Community-Driven Project
```

### 5.4 Key Differences in Project Identity

| CrackMapExec | NetExec |
|---|---|
| Original project name | Continued project under a new name |
| Commonly abbreviated CME | Commonly abbreviated NXC |
| Legacy documentation remains available | Current project documentation |
| Historical command name: `crackmapexec` | Command name: `nxc` or packaged `netexec` entry point, depending on installation |

NetExec maintains much of the original project's command-line philosophy, but it is an actively developed project with its own releases and changes.

Older CrackMapExec examples should not automatically be assumed to work identically in every NetExec version.

---

## 6. Main Capabilities of NetExec

NetExec provides several capabilities that support network security assessments.

| Capability | Description |
|---|---|
| Authentication | Tests authentication using supported methods. |
| Enumeration | Collects information from accessible network services. |
| Multi-Host Operations | Performs supported operations against multiple targets. |
| Remote Execution | Executes commands through supported protocols when authorized. |
| Module System | Extends protocol functionality through modules. |
| Database | Stores collected assessment information. |
| Workspaces | Separates assessment data into different workspaces. |
| Output Management | Provides structured command output and logging options. |

These capabilities are not identical across all protocols.

For example, SMB, LDAP, and SSH provide different operations because they interact with different services and authentication mechanisms.

---

## 7. Supported Protocols

NetExec supports multiple network protocols.

Each protocol provides access to a different type of network service.

The following table describes the main protocols commonly encountered in NetExec environments.

| Protocol | Description | Typical Environment |
|---|---|---|
| SMB | Server Message Block communication | Windows file sharing |
| LDAP | Lightweight Directory Access Protocol | Active Directory |
| WinRM | Windows Remote Management | Windows remote administration |
| MSSQL | Microsoft SQL Server communication | Database servers |
| SSH | Secure Shell | Linux and Unix systems |
| RDP | Remote Desktop Protocol | Windows remote access |
| FTP | File Transfer Protocol | File transfer services |
| VNC | Virtual Network Computing | Remote desktop services |
| NFS | Network File System | Unix and Linux file sharing |
| WMI | Windows Management Instrumentation | Windows administration |

The availability of protocols and their individual features depends on the installed NetExec version.

To inspect the protocols available in your installation:

```bash
nxc --help
```

Example protocol list:

```text
Available Protocols:

nfs
ldap
mssql
smb
ftp
vnc
ssh
rdp
wmi
winrm
```

This list is an illustrative example. Your installed version may expose a different set of protocols.

---

## 8. Basic Command Structure

NetExec follows a general command structure.

### General Syntax

```bash
nxc <protocol> <target> [options]
```

| Component | Description |
|---|---|
| `nxc` | NetExec command-line entry point |
| `<protocol>` | Protocol to interact with |
| `<target>` | Authorized target system or network |
| `[options]` | Additional arguments that control the operation |

### Examples

Basic SMB connection:

```bash
nxc smb <authorized_target>
```

Basic LDAP connection:

```bash
nxc ldap <authorized_target>
```

Basic WinRM connection:

```bash
nxc winrm <authorized_target>
```

Basic SSH connection:

```bash
nxc ssh <authorized_target>
```

These examples demonstrate protocol selection and basic target specification. They do not guarantee successful authentication or access.

---

## 9. Where NetExec Is Used

NetExec is primarily associated with authorized network security assessments.

### 9.1 Active Directory Assessments

Active Directory environments contain users, groups, computers, domain controllers, and authentication services.

NetExec can help assess these environments by interacting with protocols such as SMB and LDAP.

Typical assessment activities include:

- Identifying accessible services.
- Reviewing domain information.
- Enumerating users and groups.
- Reviewing SMB share permissions.
- Validating authorized test credentials.
- Collecting relevant assessment evidence.

### 9.2 Internal Network Assessments

Internal assessments often involve multiple network segments and different types of systems.

NetExec can help organize protocol-specific checks across authorized target systems.

### 9.3 Infrastructure Security Reviews

Administrators and security teams can use NetExec to review service accessibility and authentication behavior.

This can help identify configuration problems that require further investigation.

### 9.4 Security Research and Training

NetExec can also be used in isolated training environments to understand network protocols, authentication, and enumeration techniques.

---

## 10. NetExec in a Security Assessment Workflow

NetExec is most effective when used as part of a structured assessment process.

A simplified workflow is shown below.

```text
Define Assessment Scope
          │
          ▼
Identify Authorized Targets
          │
          ▼
Select Network Protocol
          │
          ▼
Establish Connection
          │
          ▼
Perform Authentication Checks
          │
          ▼
Collect Available Information
          │
          ▼
Review and Validate Results
          │
          ▼
Document Findings
```

Each stage has a different purpose.

- **Scope Definition:** Establish which systems can be assessed.
- **Target Identification:** Prepare the authorized target list.
- **Protocol Selection:** Choose the appropriate service.
- **Connection:** Determine whether the service is reachable.
- **Authentication:** Evaluate access using approved test credentials.
- **Enumeration:** Collect information permitted by the available access.
- **Validation:** Review the accuracy and significance of collected information.
- **Reporting:** Document observations and relevant evidence.

The detailed implementation of this workflow will be covered in later lessons.

---

## 11. Responsible Usage

NetExec is a powerful security assessment tool.

Its capabilities can affect remote systems, authentication infrastructure, and network services.

Therefore, it must be used responsibly.

### Important Rules

- Only interact with systems you own or are explicitly authorized to assess.
- Define the assessment scope before running commands.
- Use dedicated laboratory credentials during training.
- Avoid unnecessary authentication attempts.
- Understand the impact of remote execution operations.
- Protect collected information and credentials.
- Document assessment activities.
- Follow applicable organizational policies and legal requirements.

Understanding a tool's capabilities also means understanding the risks associated with its use.

---

## 12. Practical Exercises

Complete the following exercises in your local laboratory environment.

### Exercise 1 — Identify NetExec

Answer the following questions:

1. What is NetExec?
2. What does the abbreviation NXC represent?
3. What was the predecessor project of NetExec?
4. What is the main purpose of NetExec in security assessments?

### Exercise 2 — Explore Available Protocols

Run:

```bash
nxc --help
```

Identify:

1. The protocols available in your installation.
2. The general command structure.
3. The global options displayed by the help menu.

Record your observations.

### Exercise 3 — Inspect Protocol Help

Run:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
```

Compare the outputs.

Identify three differences between the protocol-specific options.

Do not execute assessment operations against systems outside your authorized laboratory.

---

## 13. Knowledge Check

**1. What is NetExec primarily designed for?**

A. Developing graphical applications

B. Automating network security assessment operations

C. Managing operating system updates

D. Creating database schemas

**2. Which project preceded NetExec?**

A. Nmap

B. Metasploit

C. CrackMapExec

D. Wireshark

**3. What does the following command select?**

```bash
nxc smb <authorized_target>
```

A. SSH protocol

B. SMB protocol

C. LDAP protocol

D. MSSQL protocol

**4. Which protocol is commonly associated with Active Directory directory queries?**

A. LDAP

B. FTP

C. VNC

D. NFS

**5. Why should protocol-specific help be inspected before using a command?**

A. Every protocol supports exactly the same options.

B. Protocols have different capabilities and available options.

C. It automatically authenticates to every target.

D. It disables network restrictions.

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | B |

---

## 14. Key Takeaways

- NetExec is an open-source network security assessment tool.
- It is the community-maintained continuation of CrackMapExec.
- Its command-line interface uses a protocol-based structure.
- It supports multiple network protocols.
- Its capabilities include authentication, enumeration, and authorized remote operations.
- Protocol-specific options and capabilities can differ.
- NetExec is commonly used in Windows and Active Directory security assessments.
- Structured workflows and authorization are essential for responsible usage.

---

## 15. Next Lesson

In the next lesson, we will examine NetExec in greater detail.

**Next Lesson: 02 — What Is NetExec?**

The next lesson will explore the tool's purpose, design philosophy, core functionality, and position within modern network security assessments.

---

## 16. References

- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [Kali Linux NetExec Documentation](https://www.kali.org/tools/netexec/)
- [NetExec Project History and Development](https://github.com/Pennyw0rth/NetExec#readme)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>