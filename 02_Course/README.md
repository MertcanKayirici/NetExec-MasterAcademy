# NetExec Master Academy — Course Guide

> **NetExec Master Academy — Course Materials**

---

## 1. Overview

The `02_Course` directory contains the complete educational material for NetExec Master Academy.

This course is designed to provide a structured learning path for understanding NetExec, its architecture, supported protocols, authentication methods, enumeration capabilities, execution features, and operational workflows.

The lessons progress from fundamental concepts to practical protocol-based assessments and complete laboratory workflows.

Each lesson builds upon the concepts introduced in previous lessons.

## 2. Learning Objectives

By completing the course, learners should be able to:

- Understand NetExec's purpose, architecture, and command structure.
- Configure and install NetExec in a suitable environment.
- Identify and specify targets correctly.
- Understand authentication methods and credential management.
- Work with SMB, LDAP, WinRM, MSSQL, SSH, and other supported protocols.
- Perform protocol-specific enumeration and authentication assessments.
- Understand remote execution capabilities and their security implications.
- Use NetExec workspaces and its database functionality.
- Manage output, logging, performance, and troubleshooting.
- Develop structured and responsible assessment workflows.

## 3. Course Structure

The course consists of 26 lessons organized into progressive learning stages.

### Stage 1 — Foundations

| Lesson | File | Subject |
|---|---|---|
| 01 | `01_Introduction.md` | Introduction to NetExec |
| 02 | `02_Network_and_Domain_Basics.md` | Network and Domain Fundamentals |
| 03 | `03_NetExec_Installation.md` | NetExec Installation |
| 04 | `04_NetExec_Architecture.md` | NetExec Architecture |
| 05 | `05_Command_Structure.md` | Command Structure |
| 06 | `06_Target_Specification.md` | Target Specification |

### Stage 2 — Authentication and Credentials

| Lesson | File | Subject |
|---|---|---|
| 07 | `07_Authentication_Basics.md` | Authentication Fundamentals |
| 08 | `08_Credential_Management.md` | Credential Management |

### Stage 3 — SMB Protocol

| Lesson | File | Subject |
|---|---|---|
| 09 | `09_SMB_Protocol.md` | SMB Protocol Fundamentals |
| 10 | `10_SMB_Enumeration.md` | SMB Enumeration |
| 11 | `11_SMB_Authentication.md` | SMB Authentication |
| 12 | `12_SMB_Execution.md` | SMB Remote Execution |
| 13 | `13_SMB_Modules.md` | SMB Modules |

### Stage 4 — Directory Services and Remote Management

| Lesson | File | Subject |
|---|---|---|
| 14 | `14_LDAP_Protocol.md` | LDAP Protocol Fundamentals |
| 15 | `15_LDAP_Enumeration.md` | LDAP Enumeration |
| 16 | `16_WinRM_Protocol.md` | WinRM Protocol Fundamentals |
| 17 | `17_WinRM_Execution.md` | WinRM Remote Execution |

### Stage 5 — Additional Protocols

| Lesson | File | Subject |
|---|---|---|
| 18 | `18_MSSQL_Protocol.md` | MSSQL Protocol |
| 19 | `19_SSH_Protocol.md` | SSH Protocol |
| 20 | `20_RDP_and_Other_Protocols.md` | RDP and Other Protocols |

### Stage 6 — Advanced Usage and Operations

| Lesson | File | Subject |
|---|---|---|
| 21 | `21_Workspaces_and_Database.md` | Workspaces and Database |
| 22 | `22_Output_and_Reporting.md` | Output and Reporting |
| 23 | `23_Threads_and_Performance.md` | Threads and Performance |
| 24 | `24_Logging_and_Troubleshooting.md` | Logging and Troubleshooting |
| 25 | `25_Best_Practices.md` | Best Practices |

### Stage 7 — Practical Workflows

| Lesson | File | Subject |
|---|---|---|
| 26 | `26_Real_World_Workflows.md` | Real-World Assessment Workflows |

## 4. Recommended Learning Path

Follow the lessons in numerical order.

The course is designed around the following progression:

1. **Understand the fundamentals:** Learn networking, domain environments, and NetExec's architecture.
2. **Learn command usage:** Understand command syntax, target specification, and authentication.
3. **Study individual protocols:** Work through SMB, LDAP, WinRM, MSSQL, SSH, and RDP.
4. **Understand operational features:** Learn database management, reporting, performance, and troubleshooting.
5. **Apply the knowledge:** Combine the concepts in structured laboratory workflows.

Do not skip the foundational lessons. Understanding authentication, target specification, and protocol fundamentals makes the advanced lessons easier to follow.

## 5. Lesson Format

Each lesson follows a consistent educational structure.

Depending on the subject, lessons may include:

- Concept explanations.
- Command syntax and usage examples.
- Option and parameter descriptions.
- Markdown reference tables.
- Practical command examples.
- Laboratory exercises.
- Knowledge check questions.
- Key takeaways.
- References and further reading.

The practical exercises are intended to reinforce the concepts introduced in each lesson.

## 6. Laboratory Requirements

Practical exercises should be performed only in environments where explicit authorization has been granted.

Recommended laboratory components include:

- A dedicated Linux environment for running NetExec.
- Windows machines or virtual machines for protocol testing.
- An isolated Active Directory laboratory for domain-related exercises.
- Test accounts and credentials created specifically for the laboratory.
- A controlled network environment.

Never use course examples against systems, accounts, or networks without permission.

Use the following placeholders when adapting examples:

| Placeholder | Description |
|---|---|
| `<authorized_target>` | Authorized target IP address, hostname, or network range |
| `<lab_username>` | Laboratory username |
| `<lab_password>` | Laboratory password |

Replace placeholders only with values from your authorized laboratory environment.

## 7. Documentation and Version Compatibility

NetExec is actively developed, and its available options, modules, and behavior may change between releases.

For accurate command usage, consult the installed version:

General help:

```bash
nxc --help
```

Protocol-specific help:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
```

Module information:

```bash
nxc smb -L
```

Always verify commands and options against the installed NetExec version before using them.

## 8. How to Use This Directory

Recommended study procedure:

1. Open the first lesson.
2. Read the explanations and command examples.
3. Review the referenced documentation.
4. Perform the practical exercises in an authorized laboratory.
5. Complete the Knowledge Check.
6. Review the Key Takeaways.
7. Continue to the next lesson.

Keep the original lesson numbering and filenames unchanged to maintain the course structure.

## 9. References

- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec Documentation](https://www.netexec.wiki/)
- [Kali Linux NetExec Documentation](https://www.kali.org/tools/netexec/)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>