# 29. Share Enumeration

## 1. Overview

Server Message Block (SMB) allows Windows systems to expose shared resources over a network.

These resources are called **SMB shares**. They can contain documents, application data, backups, installation files, and administrative resources.

Share enumeration is the process of identifying available SMB shares and determining which operations an authenticated identity can perform on them.

NetExec provides the `--shares` option to enumerate SMB shares and report access information.

This lesson covers:

- SMB share fundamentals.
- Administrative and standard shares.
- Share permissions and access rights.
- NetExec's `--shares` option.
- Read and write access filtering.
- Anonymous and authenticated share enumeration.
- Interpreting share enumeration output.
- Common share enumeration problems.
- Building a structured share assessment.

All practical examples are intended for authorized lab environments.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain what SMB shares are.
2. Identify common Windows administrative shares.
3. Understand share-level access permissions.
4. Use NetExec to enumerate SMB shares.
5. Filter readable and writable shares.
6. Distinguish authentication from share authorization.
7. Interpret share enumeration results.
8. Identify potentially sensitive shared resources.
9. Document SMB share assessment findings.

---

## 3. Understanding SMB Shares

### 3.1 What Is an SMB Share?

An SMB share is a network-accessible resource exposed by an SMB server.

A share usually maps to a directory or another shared resource on the server.

For example:

```text
Windows Server: FILESERVER01

Shares:
    Public
    Documents
    Backups
    Projects
    Shared
```

Users can connect to these resources if their accounts have the required permissions.

### 3.2 Share Names

Every SMB share has a name.

Examples:

| Share | Typical Purpose |
|---|---|
| Public | Shared files |
| Documents | Organizational documents |
| Backups | Backup files |
| Projects | Project-related data |
| IPC$ | Inter-process communication |
| ADMIN$ | Remote administration |
| C$ | Administrative access to the C: drive |

The actual purpose and permissions depend on the server configuration.

### 3.3 Why Share Enumeration Matters

Share enumeration helps identify:

- Available shared resources.
- Accessible directories.
- Read permissions.
- Write permissions.
- Administrative shares.
- Potentially exposed sensitive information.

A share may contain information that is not intended to be publicly accessible.

---

## 4. Common Windows SMB Shares

Windows systems may expose several default administrative shares.

### 4.1 ADMIN$

`ADMIN$` is an administrative share that typically maps to the Windows installation directory.

It is commonly used for remote administration.

### 4.2 C$

`C$` is an administrative share that provides access to the C: drive.

Similar administrative shares may exist for other drive letters.

### 4.3 IPC$

`IPC$` is used for inter-process communication over SMB.

It supports communication mechanisms such as named pipes.

It is not an ordinary file-storage share.

### 4.4 Administrative Share Comparison

| Share | Typical Purpose |
|---|---|
| ADMIN$ | Windows directory access |
| C$ | C: drive access |
| D$ | D: drive access |
| IPC$ | Inter-process communication |

These shares are commonly restricted to administrators.

Their presence does not automatically indicate a security vulnerability.

### 4.5 Standard Shares

Organizations can create custom shares for different purposes.

Examples:

```text
Public
Finance
HR
Backups
Software
Engineering
```

Custom shares require careful permission review because they may expose sensitive organizational data.

---

## 5. Share Permissions

Share enumeration is not simply about identifying names. It is also about understanding access rights.

### 5.1 Read Access

Read access allows an identity to view or retrieve permitted content.

Depending on the underlying permissions, this may include:

- Listing directories.
- Reading files.
- Downloading accessible files.

### 5.2 Write Access

Write access allows an identity to modify permitted content.

Depending on the effective permissions, this may include:

- Creating files.
- Writing data.
- Modifying existing files.
- Creating directories.
- Deleting or renaming resources when additional permissions allow it.

Write access should not be interpreted as unrestricted control over every file in a share.

### 5.3 Share Permissions vs NTFS Permissions

Windows uses multiple permission layers.

Two important layers are:

1. SMB share permissions.
2. NTFS file system permissions.

The effective access to a file or directory depends on both layers.

For ordinary network access, the effective permission is constrained by the applicable share and NTFS permissions.

### 5.4 Example

Suppose a user has:

```text
Share Permission:
    Read, Change

NTFS Permission:
    Read
```

The user cannot necessarily modify files because the NTFS permission restricts the effective access.

A useful simplified rule:

**Effective access is limited by the most restrictive applicable permission.**

For a complete assessment, inspect the actual permissions at both layers.

---

## 6. NetExec Share Enumeration

NetExec provides the `--shares` option for SMB share enumeration.

### 6.1 Basic Syntax

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

This attempts to enumerate available SMB shares using the supplied credentials.

### 6.2 Example

```bash
nxc smb 192.0.2.10 \
    -u 'student' \
    -p '<lab_password>' \
    --shares
```

The IP address belongs to a documentation-only example range. Replace it with an authorized lab target.

### 6.3 Example Output

```text
SMB  192.0.2.10  445  FILESERVER01
[+] CORP\student:<redacted>
[*] Enumerated shares
Share       Permissions
-----       -----------
ADMIN$      READ
C$          READ
IPC$        READ
Public      READ
Backups     READ,WRITE
```

This output is illustrative. Actual formatting and permission results depend on the NetExec version and target.

### 6.4 Understanding the Output

| Field | Meaning |
|---|---|
| SMB | Protocol |
| 192.0.2.10 | Target IP |
| 445 | SMB port |
| FILESERVER01 | Hostname |
| CORP\student | Authenticated identity |
| Share | Shared resource name |
| Permissions | Access reported for the identity |

The output describes the access NetExec was able to determine. It should not be treated as a complete replacement for reviewing the server's underlying ACLs.

---

## 7. Filtering Readable Shares

NetExec supports filtering share enumeration by access type.

To display shares reported as readable:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ
```

### 7.1 Why Filter READ?

Filtering readable shares helps identify resources that the supplied identity can access for reading.

Potential findings include:

- Public documents.
- Internal reports.
- Configuration files.
- Shared project files.
- Backup information.

A readable share may still contain sensitive data.

### 7.2 Assessment Considerations

When reviewing readable shares:

1. Record the share name.
2. Record the account used.
3. Identify the reported access.
4. Review only authorized content.
5. Avoid copying sensitive information unnecessarily.

---

## 8. Filtering Writable Shares

To display shares reported as writable:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares WRITE
```

### 8.1 Why Filter WRITE?

Writable shares deserve particular attention because they allow an identity to modify shared resources.

Potential risks include:

- Unauthorized document modification.
- Unintended data replacement.
- Exposure of sensitive files through incorrect placement.
- Changes to shared application resources.

Write access alone does not prove that executable files can be deployed or executed.

### 8.2 Important Distinction

A writable share does not automatically mean:

- Administrative access.
- Remote command execution.
- Access to every file on the server.
- Permission to modify system directories.

Always evaluate the actual share and file system permissions.

---

## 9. Filtering READ and WRITE Together

NetExec supports combining the access filters.

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ,WRITE
```

This requests shares matching the specified access filters.

### 9.1 Comparison

| Command | Purpose |
|---|---|
| `--shares` | Enumerate shares and access information |
| `--shares READ` | Filter for readable shares |
| `--shares WRITE` | Filter for writable shares |
| `--shares READ,WRITE` | Filter for shares matching both requested access types |

For precise interpretation, check the installed version's output and documentation.

---

## 10. Anonymous Share Enumeration

Some SMB servers permit anonymous access to certain shares.

NetExec can test this using empty credentials.

### 10.1 Basic Null Session Test

```bash
nxc smb <authorized_target> \
    -u '' \
    -p ''
```

### 10.2 Enumerate Shares Anonymously

```bash
nxc smb <authorized_target> \
    -u '' \
    -p '' \
    --shares
```

### 10.3 Interpretation

Possible outcomes include:

| Result | Meaning |
|---|---|
| Connection rejected | Anonymous authentication was not accepted |
| Authentication accepted | The server accepted the supplied anonymous context |
| Shares returned | Some share information was exposed |
| Access denied | The identity lacks the required permissions |

A successful anonymous connection does not necessarily mean that files can be read or modified.

### 10.4 Guest Authentication

Guest authentication is different from a null session.

A server may accept guest authentication even when anonymous access is restricted.

NetExec documents guest-logon testing separately.

Refer to:

https://www.netexec.wiki/smb-protocol/enumeration/enumerate-guest-logon

---

## 11. Share Enumeration with Domain and Local Accounts

The authentication context determines which identity is evaluated by the SMB server.

### 11.1 Domain Account

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>' \
    --shares
```

### 11.2 Local Account

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth \
    --shares
```

### 11.3 Why Does This Matter?

A domain account and a local account may have different permissions on the same server.

For example:

```text
CORP\student
FILESERVER01\student
```

These are different identities.

The same username does not imply identical share access.

For more information, review:

- Lesson 26 — Domain Authentication.
- Lesson 27 — Local Authentication.

---

## 12. Share Enumeration Workflow

A structured assessment helps avoid incomplete findings.

### Step 1: Identify the SMB Host

```bash
nxc smb <authorized_target>
```

Record:

- IP address.
- Hostname.
- Domain.
- SMB signing.
- SMBv1 information.

### Step 2: Authenticate

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>'
```

Confirm whether authentication succeeds.

### Step 3: Enumerate All Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

Record the returned share names and access information.

### Step 4: Identify Readable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ
```

### Step 5: Identify Writable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares WRITE
```

### Step 6: Document Findings

Create a table:

| Share | Read | Write | Notes |
|---|---|---|---|
| Public | Yes | No | General documents |
| Backups | Yes | Yes | Review access policy |
| Finance | No | No | Access denied |
| IPC$ | Reported | Reported | Special-purpose share |

The values above are illustrative only.

---

## 13. Common Share Enumeration Problems

| Problem | Possible Cause | What to Check |
|---|---|---|
| No shares returned | Insufficient permissions | Authentication context |
| Access denied | Account lacks share access | Share and NTFS ACLs |
| Authentication fails | Invalid credentials | Username and password |
| ADMIN$ unavailable | Non-administrative account | Local administrative privileges |
| C$ unavailable | Administrative share restrictions | Windows configuration |
| Anonymous enumeration fails | Anonymous access disabled | Server security policy |
| Share visible but files inaccessible | File system permissions | NTFS permissions |
| WRITE not reported | Insufficient effective write access | Share and NTFS ACLs |

### 13.1 Visible Share vs Accessible Share

A share may appear in an enumeration result without allowing the user to access all its contents.

These are different conditions:

- Share exists.
- Share is visible.
- Share can be connected to.
- Directory contents can be listed.
- Files can be read.
- Files can be modified.

A proper assessment distinguishes each condition.

---

## 14. Practical Examples

All examples below use authorized lab placeholders.

### Example 1: Enumerate All Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

Objective:

- Identify available shares.
- Record reported permissions.
- Determine which resources deserve further review.

### Example 2: Find Readable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ
```

Objective:

- Identify shares reported as readable.
- Document accessible resources.

### Example 3: Find Writable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares WRITE
```

Objective:

- Identify shares reported as writable.
- Review whether the access is appropriate.

### Example 4: Test Anonymous Share Access

```bash
nxc smb <authorized_target> \
    -u '' \
    -p '' \
    --shares
```

Objective:

- Test anonymous share enumeration.
- Record whether information is exposed.

### Example 5: Domain Share Enumeration

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>' \
    --shares
```

Objective:

- Enumerate shares using a domain identity.
- Record the account context.

---

## 15. Practical Exercises

### Exercise 1: Basic Enumeration

Given:

```text
Target: <authorized_target>
Username: <lab_username>
Password: <lab_password>
```

Write a command to enumerate all SMB shares.

### Exercise 2: Readable Shares

Modify your command to display only readable shares.

### Exercise 3: Writable Shares

Write a command that filters for writable shares.

### Exercise 4: Anonymous Access

Write a command that attempts anonymous share enumeration.

Explain why anonymous authentication success does not guarantee file access.

### Exercise 5: Interpret the Output

Analyze this example:

```text
Share       Permissions
-----       -----------
ADMIN$      READ
C$          READ
IPC$        READ
Public      READ
Backups     READ,WRITE
```

Answer:

1. Which share is reported as writable?
2. Which share appears intended for public access?
3. Which shares are administrative or special-purpose shares?
4. Does `Backups` being writable prove remote command execution?
5. What additional permission information may be necessary?

### Exercise 6: Authentication Context

Explain why the following accounts may receive different share permissions:

```text
CORP\student
FILESERVER01\student
```

### Exercise 7: Write an Assessment Report

Create a report with:

- Target IP.
- Hostname.
- Domain.
- Account used.
- Authentication type.
- Share names.
- Read access.
- Write access.
- Security observations.

Do not include passwords or hashes.

---

## 16. Knowledge Check

**Question 1**

What is an SMB share?

A. A Windows user account  
B. A network-accessible shared resource  
C. A DNS record  
D. A Kerberos ticket  

**Question 2**

Which NetExec option enumerates SMB shares?

A. `--users`  
B. `--groups`  
C. `--shares`  
D. `--pass-pol`  

**Question 3**

Which filter requests readable shares?

A. `--shares READ`  
B. `--shares ADMIN`  
C. `--shares USER`  
D. `--shares ALL`  

**Question 4**

Which filter requests writable shares?

A. `--shares WRITE`  
B. `--shares MODIFY-ALL`  
C. `--shares ROOT`  
D. `--shares EXEC`  

**Question 5**

What is the purpose of IPC$?

A. General document storage  
B. Inter-process communication  
C. Windows installation files  
D. Backup storage  

**Question 6**

Which permission layers affect effective network file access?

A. DNS and DHCP  
B. Share permissions and NTFS permissions  
C. Kerberos and LDAP only  
D. Firewall and routing only  

**Question 7**

Does successful share enumeration prove that every file is accessible?

A. Yes  
B. No  

**Question 8**

Does a writable share automatically provide remote command execution?

A. Yes  
B. No  

---

## 17. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | An SMB share exposes a network-accessible resource. |
| 2 | C | `--shares` performs SMB share enumeration. |
| 3 | A | `READ` filters for readable shares. |
| 4 | A | `WRITE` filters for writable shares. |
| 5 | B | IPC$ supports inter-process communication. |
| 6 | B | Both share and NTFS permissions affect effective access. |
| 7 | B | Visibility and file access are separate permissions. |
| 8 | B | Write access alone does not establish execution capability. |

---

## 18. Key Takeaways

- SMB shares expose network resources.
- Windows includes administrative shares such as ADMIN$, C$, and IPC$.
- Custom shares can expose organizational information.
- Share permissions and NTFS permissions both affect effective access.
- NetExec uses `--shares` to enumerate SMB shares.
- `--shares READ` filters readable shares.
- `--shares WRITE` filters writable shares.
- Anonymous and guest authentication are different concepts.
- A visible share is not necessarily fully accessible.
- Write access does not automatically imply administrative access or remote execution.
- Share findings should be documented with their authentication context.

---

## 19. Next Lesson

**Lesson 30 — User and Group Enumeration**

In the next lesson, we will explore:

- Active Directory user enumeration.
- Local user enumeration.
- Domain and local groups.
- NetExec's `--users` and `--groups` options.
- Authentication requirements.
- RID-related concepts.
- Understanding enumeration output.
- Practical user and group enumeration workflows.

---

## 20. References

1. NetExec Wiki — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

2. NetExec Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

3. NetExec Wiki — Enumerate Null Sessions  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-null-sessions

4. NetExec Wiki — Enumerate Guest Logon  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-guest-logon

5. Microsoft Learn — Server Message Block (SMB)  
   https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview

6. Microsoft Learn — Access Control  
   https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control

---

## NetExec Master Academy

**Part 04 — Advanced Usage**

Previous Lesson: 28 — SMB Enumeration  
Current Lesson: 29 — Share Enumeration  
Next Lesson: 30 — User and Group Enumeration

*Learn systematically. Practice responsibly. Understand before executing.*