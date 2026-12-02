# Final Exam — Section 02: Protocols and Authentication

## NetExec Master Academy

**Exam Section:** 02 — Protocols and Authentication  
**Difficulty:** Intermediate  
**Question Count:** 20  
**Recommended Time:** 30 minutes  
**Question Type:** Multiple Choice  
**Points:** 1 point per question

---

## 1. Exam Objectives

This section evaluates the student's understanding of:

- Network protocols supported by NetExec.
- Protocol-specific command structure.
- SMB and share access.
- LDAP and Active Directory authentication.
- WinRM remote management.
- MSSQL authentication and authorization.
- SSH and RDP access.
- Credential interpretation and protocol differences.

---

## 2. Questions

### Question 01 — SMB Fundamentals

What is the primary purpose of SMB?

A) Secure remote command-line access  
B) Network file and resource sharing  
C) Directory information management  
D) Remote graphical desktop access  

### Question 02 — SMB Authentication

Which command follows the general pattern for an authenticated SMB connection?

A) `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'`  
B) `nxc <lab_username> smb -M <authorized_target>`  
C) `nxc smb --install <lab_username>`  
D) `nxc -u smb <authorized_target>`  

### Question 03 — SMB Share Access

An SMB share appears in enumeration results. What does this establish?

A) The current account has full write access  
B) The share is visible under the tested conditions  
C) The share contains sensitive information  
D) The account is a local administrator  

### Question 04 — SMB Permissions

Why can a user see a share but fail to read its contents?

A) Share visibility and resource access are separate permission conditions  
B) SMB does not support access controls  
C) Every visible share is automatically writable  
D) NetExec always requires domain administrator credentials  

### Question 05 — LDAP Fundamentals

Which statement best describes LDAP?

A) It provides remote graphical desktop access  
B) It is used to access directory information  
C) It is a database query language  
D) It is a Linux remote shell protocol  

### Question 06 — LDAP Authentication

Why can two accounts receive different LDAP enumeration results?

A) LDAP results are always random  
B) Their directory permissions and authentication contexts may differ  
C) LDAP ignores account permissions  
D) NetExec automatically changes the directory structure  

### Question 07 — LDAP Search Scope

What is the purpose of an LDAP search base?

A) Define the directory location from which a search begins  
B) Specify the destination TCP port for SMB  
C) Set the SSH username  
D) Select an RDP display resolution  

### Question 08 — Active Directory

Which type of information may be exposed through permitted Active Directory enumeration?

A) Users, groups, computers, and directory relationships  
B) Only installed graphical applications  
C) Only Linux filesystem permissions  
D) Only database table contents  

### Question 09 — WinRM Fundamentals

What is Windows Remote Management primarily used for?

A) Remote management of Windows systems  
B) Network file sharing  
C) SQL database storage  
D) Linux package management  

### Question 10 — WinRM Authentication

An account authenticates successfully to SMB but fails to access WinRM. What is the most appropriate explanation?

A) SMB authentication automatically enables WinRM  
B) WinRM may have separate service configuration and permission requirements  
C) The account must be a domain administrator  
D) WinRM and SMB always share identical authorization rules  

### Question 11 — MSSQL Fundamentals

Which command selects the MSSQL protocol?

A) `nxc sql <authorized_target>`  
B) `nxc mssql <authorized_target>`  
C) `nxc database <authorized_target>`  
D) `nxc smb --mssql <authorized_target>`  

### Question 12 — MSSQL Authentication

What does successful MSSQL authentication establish?

A) The account is a SQL Server `sysadmin`  
B) The tested authentication was accepted  
C) Every database is accessible  
D) The SQL Server has no security weaknesses  

### Question 13 — SQL Server Authorization

Which role provides extensive server-level administrative privileges in SQL Server?

A) `public`  
B) `sysadmin`  
C) `guest`  
D) `db_datareader`  

### Question 14 — MSSQL Encryption

What does the `EncryptionReq` indication generally describe?

A) Whether SQL Server requires encryption for connections  
B) Whether all database files are encrypted at rest  
C) Whether the account belongs to `sysadmin`  
D) Whether the server uses Windows authentication  

### Question 15 — SSH Fundamentals

Which protocol is commonly used for secure remote command-line access?

A) RDP  
B) SMB  
C) SSH  
D) LDAP  

### Question 16 — SSH Authorization

A standard user successfully authenticates to SSH. What should the analyst conclude?

A) The user has root access  
B) SSH authentication succeeded, but the user's actual permissions must be evaluated separately  
C) The host is fully secure  
D) The user can access every system file  

### Question 17 — RDP Fundamentals

What is the primary purpose of RDP?

A) Remote graphical desktop access  
B) Directory enumeration  
C) Database replication  
D) Network file sharing  

### Question 18 — RDP Interpretation

Why should an RDP authentication result not automatically be interpreted as proof of local administrator privileges?

A) Authentication and administrative authorization are different conditions  
B) RDP does not support authentication  
C) Every RDP account is an administrator  
D) RDP only works with domain controllers  

### Question 19 — Multi-Protocol Authentication

An account succeeds through SMB but fails through SSH and RDP. What should be considered?

A) Every protocol must accept the same credentials under identical conditions  
B) Each service may have different availability, configuration, and authentication requirements  
C) SMB success proves that SSH and RDP are misconfigured  
D) The account must have unrestricted privileges  

### Question 20 — Authentication Analysis

Which statement best describes authentication analysis during a multi-protocol assessment?

A) A successful login proves unrestricted access across all services  
B) Authentication results should be evaluated separately for each protocol and followed by permission analysis  
C) Failed authentication always means the account does not exist  
D) Protocol-specific configuration is irrelevant  

---

## 3. Answer Submission

Record one answer for each question.

| Question | Answer | Question | Answer |
|---:|:---:|---:|:---:|
| 01 | | 11 | |
| 02 | | 12 | |
| 03 | | 13 | |
| 04 | | 14 | |
| 05 | | 15 | |
| 06 | | 16 | |
| 07 | | 17 | |
| 08 | | 18 | |
| 09 | | 19 | |
| 10 | | 20 | |

---

## 4. Scoring

Each correct answer is worth one point.

```text
Section Score = Correct Answers / 20 × 100
```

| Correct Answers | Result |
|---:|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 12–13 | Needs Improvement |
| 0–11 | Review Required |

**Section Passing Requirement:** At least 14 correct answers out of 20.

---

## 5. Review Objectives

After completing this section, the student should be able to:

- Explain the purposes of SMB, LDAP, WinRM, MSSQL, SSH, and RDP.
- Recognize the corresponding NetExec protocol selectors.
- Understand the difference between authentication and authorization.
- Interpret SMB share visibility and access restrictions.
- Explain LDAP directory search scope and permission differences.
- Distinguish SQL Server authentication from server-level privileges.
- Interpret SSH and RDP access results correctly.
- Explain why authentication results can differ between protocols.

---

## 6. Completion Record

```text
NetExec Master Academy
Final Exam — Section 02: Protocols and Authentication

Student:
Date:

Total Questions: 20
Correct Answers:
Incorrect Answers:
Section Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.
```

**End of Final Exam — Section 02: Protocols and Authentication**