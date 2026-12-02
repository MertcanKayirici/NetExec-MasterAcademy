# Answer Key — Quiz 02: Protocols and Enumeration

## NetExec Master Academy

**Part:** 02 — Protocols and Enumeration  
**Related Quiz:** `Quiz_02.md`  
**Question Count:** 35  
**Passing Score:** 70%

---

## 1. Answer Summary

| Question | Correct Answer | Topic |
|---:|:---:|---|
| 01 | B | Enumeration Fundamentals |
| 02 | A | SMB |
| 03 | C | LDAP |
| 04 | B | SSH |
| 05 | C | RDP |
| 06 | A | MSSQL |
| 07 | A | SMB Enumeration |
| 08 | A | SMB Command |
| 09 | A | SMB Information |
| 10 | A | Share Enumeration |
| 11 | A | Share Permissions |
| 12 | A | Access Interpretation |
| 13 | A | LDAP Fundamentals |
| 14 | A | Active Directory |
| 15 | A | Distinguished Name |
| 16 | A | LDAP Search Base |
| 17 | A | Group Enumeration |
| 18 | A | LDAP Result Interpretation |
| 19 | A | WinRM |
| 20 | A | WinRM Command |
| 21 | A | Authentication |
| 22 | A | Protocol Permissions |
| 23 | A | MSSQL |
| 24 | B | MSSQL Command |
| 25 | A | SQL Server Roles |
| 26 | A | Encryption Requirement |
| 27 | A | Authentication vs. Authorization |
| 28 | B | SSH Command |
| 29 | A | SSH Authentication |
| 30 | A | SSH Permissions |
| 31 | C | RDP Command |
| 32 | A | RDP Authentication |
| 33 | B | Protocol Availability |
| 34 | B | Multi-Protocol Analysis |
| 35 | B | Enumeration Reporting |

---

## 2. Detailed Explanations

### Section 1 — Protocol Fundamentals

**Question 1 — B**

NetExec protocol-specific enumeration collects information exposed by accessible network services.

The collected information depends on the selected protocol, service configuration, permissions, and authentication context.

**Question 2 — A**

SMB is commonly associated with Windows file sharing and network resource access.

**Question 3 — C**

LDAP provides access to directory information. It is frequently used when interacting with Active Directory environments.

**Question 4 — B**

SSH provides secure remote command-line access and is widely used on Linux and Unix-like systems.

**Question 5 — C**

RDP provides remote graphical desktop access, commonly for Windows systems.

**Question 6 — A**

MSSQL is Microsoft's relational database management system. NetExec uses the `mssql` protocol selector for supported SQL Server assessments.

---

### Section 2 — SMB Enumeration

**Question 7 — A**

SMB enumeration examines information exposed through the SMB service, including host details and accessible network resources.

**Question 8 — A**

```bash
nxc smb <authorized_target>
```

The `smb` argument selects the SMB protocol.

**Question 9 — A**

Depending on configuration and permissions, SMB enumeration may reveal:

- Host information.
- Domain information.
- SMB configuration details.
- Accessible resources.

The exact results vary between environments.

**Question 10 — A**

Share enumeration identifies SMB shares and evaluates their accessibility under the tested authentication context.

**Question 11 — A**

Share accessibility helps determine which resources an account can access.

A visible share does not necessarily mean that its contents are readable or writable.

**Question 12 — A**

A share can exist and be visible while access to it is denied.

This usually indicates that the tested identity does not have the required permissions, although other configuration and authentication factors may also affect the result.

---

### Section 3 — LDAP and Active Directory

**Question 13 — A**

LDAP is used to access and manage directory information.

**Question 14 — A**

Active Directory enumeration may expose information about:

- Users.
- Groups.
- Computers.
- Domains.
- Organizational directory structure.

The available information depends on permissions and directory configuration.

**Question 15 — A**

A Distinguished Name (DN) identifies an entry within an LDAP directory.

Example:

```text
CN=Alice,CN=Users,DC=example,DC=local
```

This identifies an entry named Alice within the specified directory hierarchy.

**Question 16 — A**

An LDAP search base determines the directory location from which a search begins.

It helps define the scope of a directory query.

**Question 17 — A**

Group enumeration helps analysts understand membership relationships and how access may be organized within a domain.

**Question 18 — A**

LDAP results should be interpreted with consideration for:

- Query scope.
- Directory permissions.
- Authentication context.
- Returned attributes.
- Incomplete or restricted results.

A limited result does not necessarily mean that the directory contains no additional information.

---

### Section 4 — WinRM

**Question 19 — A**

Windows Remote Management is a remote management service based on the WS-Management protocol.

It provides a mechanism for managing Windows systems remotely.

**Question 20 — A**

The NetExec protocol selector is:

```bash
nxc winrm <authorized_target>
```

**Question 21 — A**

Successful WinRM authentication indicates that the supplied credentials were accepted for the tested connection.

It does not establish unrestricted administrative access.

**Question 22 — A**

Different protocols may apply different permissions and access requirements.

An account that authenticates through SMB may not have the permissions or configuration required for WinRM access.

---

### Section 5 — MSSQL

**Question 23 — A**

Microsoft SQL Server is a relational database management system used to store and manage structured data.

**Question 24 — B**

The NetExec protocol selector is:

```bash
nxc mssql <authorized_target>
```

**Question 25 — A**

The `sysadmin` role is a highly privileged fixed server role in SQL Server.

Membership in this role provides extensive server-level administrative capabilities.

**Question 26 — A**

`EncryptionReq` indicates whether SQL Server requires encryption for connections.

It is not, by itself, a complete assessment of TLS configuration or certificate validation.

**Question 27 — A**

A successful SQL Server connection and membership in the `sysadmin` role are different conditions.

Authentication establishes an identity; authorization determines the operations that identity can perform.

---

### Section 6 — SSH and RDP

**Question 28 — B**

The NetExec SSH command uses the `ssh` protocol selector:

```bash
nxc ssh <authorized_target>
```

**Question 29 — A**

SSH commonly supports password and public-key authentication.

The methods available depend on server configuration and account policy.

**Question 30 — A**

Successful SSH authentication does not imply root access.

The authenticated user remains subject to the permissions and restrictions assigned to that account.

**Question 31 — C**

The NetExec RDP protocol selector is:

```bash
nxc rdp <authorized_target>
```

Its available functionality should be verified against the installed NetExec release.

**Question 32 — A**

Successful RDP authentication means the credentials were accepted for the tested RDP authentication context.

It does not prove that the account has unrestricted administrative permissions.

---

### Section 7 — Enumeration Analysis and Practical Scenarios

**Question 33 — B**

SMB and LDAP are separate services with different availability, configuration, and access requirements.

Successful SMB enumeration does not guarantee that LDAP is available or accessible.

**Question 34 — B**

Authentication results should be recorded separately for each protocol.

An account may have different permissions on SMB, WinRM, MSSQL, SSH, or RDP.

**Question 35 — B**

A reliable enumeration report should record:

- Target.
- Protocol.
- Authentication context.
- Observed information.
- Supporting evidence.
- Errors and limitations.

This preserves traceability and prevents unsupported conclusions.

---

## 3. Scoring Guide

| Score | Correct Answers | Result |
|---|---:|---|
| 90–100% | 32–35 | Excellent |
| 80–89% | 28–31 | Very Good |
| 70–79% | 25–27 | Passed |
| 60–69% | 21–24 | Needs Improvement |
| Below 60% | 0–20 | Review Required |

**Passing requirement:** At least 25 correct answers out of 35.

---

## 4. Recommended Review by Topic

| Topic | Questions | Recommended Review |
|---|---|---|
| Protocol Fundamentals | 1–6 | Protocol purposes and differences |
| SMB Enumeration | 7–12 | SMB service and share accessibility |
| LDAP and Active Directory | 13–18 | Directory structure and enumeration |
| WinRM | 19–22 | Remote management and permissions |
| MSSQL | 23–27 | SQL Server and authorization |
| SSH and RDP | 28–32 | Remote access and authentication |
| Practical Analysis | 33–35 | Multi-protocol interpretation and reporting |

---

## 5. Student Result Record

```text
NetExec Master Academy
Quiz 02 — Protocols and Enumeration

Student:
Date:

Total Questions: 35
Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Instructor Notes:
```

---

## 6. Completion Criteria

The student successfully completes Quiz 02 when:

- At least 70% of questions are answered correctly.
- The purpose of the major supported protocols is understood.
- SMB share visibility and accessibility are distinguished.
- LDAP directory concepts are understood.
- WinRM, SSH, and RDP authentication results are interpreted correctly.
- MSSQL connection results and server privileges are distinguished.
- Multi-protocol findings can be documented accurately.

**End of Answer Key — Quiz 02: Protocols and Enumeration**