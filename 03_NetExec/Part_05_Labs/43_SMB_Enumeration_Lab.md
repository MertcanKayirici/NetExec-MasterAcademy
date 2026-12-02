# 43. SMB Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** SMB Enumeration  
**Level:** Beginner to Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** SMB  
**Environment:** Authorized Windows Lab

---

## 1. Overview

SMB enumeration is the process of collecting information from an SMB service and identifying the resources exposed by a Windows system.

After successfully authenticating to an SMB service, an assessor can examine:

- Available SMB shares.
- Share names and descriptions.
- Read permissions.
- Write permissions.
- Accessible network resources.
- Differences between authenticated access and actual resource permissions.

NetExec provides the `--shares` option to enumerate SMB shares and assess the access available to the supplied account.

This lesson focuses on controlled SMB enumeration using a known, authorized lab account.

**Scope restriction:** All exercises must be performed against systems you own or have explicit authorization to assess. Do not access, download, modify, or delete files outside the approved lab scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of SMB enumeration.
2. Identify common Windows SMB shares.
3. Enumerate SMB shares with NetExec.
4. Interpret share access permissions.
5. Filter shares by READ and WRITE permissions.
6. Understand the difference between share permissions and file-system permissions.
7. Recognize common SMB enumeration errors.
8. Document SMB enumeration results in a professional assessment report.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux system with NetExec |
| Target machine | Authorized Windows VM |
| Network | Isolated host-only or internal network |
| SMB service | Enabled |
| Account | Approved lab account |
| Credentials | Known lab credentials |

### 3.2 Example Lab Configuration

```text
Target IP:       192.168.56.20
Hostname:        WINLAB01
Domain:          LAB.LOCAL
Username:        labuser
SMB Port:        445
```

Use the following placeholders throughout this lesson:

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Windows domain |
| `<share_name>` | Share discovered during enumeration |

### 3.3 Verify NetExec

Check the installed version:

```bash
nxc --version
```

Display SMB help:

```bash
nxc smb --help
```

---

## 4. Core Concepts

### 4.1 What Is SMB Enumeration?

SMB enumeration is the process of discovering information exposed through the Server Message Block protocol.

A Windows computer can expose multiple shared resources over SMB.

For example:

```text
Windows Server
     |
     | SMB - TCP 445
     |
     +-- ADMIN$
     |
     +-- C$
     |
     +-- IPC$
     |
     +-- Public
     |
     +-- Shared
```

Not every share is accessible to every account.

Enumeration helps determine which resources exist and what access the authenticated account has.

### 4.2 What Is an SMB Share?

An SMB share is a named resource exposed over a network.

A share may provide access to:

- Directories.
- Documents.
- Application data.
- Shared administrative resources.
- Inter-process communication resources.

Example:

```text
\\WINLAB01\Shared
```

This represents the `Shared` resource exposed by the Windows computer named `WINLAB01`.

### 4.3 Common Windows Shares

The following are common examples:

| Share | Purpose |
|---|---|
| `ADMIN$` | Administrative access to the Windows directory |
| `C$` | Administrative access to the C: drive |
| `IPC$` | Inter-process communication |
| `SYSVOL` | Domain policy and logon script distribution |
| `NETLOGON` | Domain logon scripts and related resources |

Some shares are created automatically by Windows.

Their visibility and accessibility depend on the operating system, configuration, account privileges, and network policies.

**Important:** Seeing a share name does not mean that the current account can access it.

### 4.4 Share Permissions vs. NTFS Permissions

Windows file access can be controlled by two permission layers.

**Share permissions**

These control access through the network share.

**NTFS permissions**

These control access to files and directories on the underlying file system.

When accessing a resource over SMB, both permission layers can affect the final result.

A simplified model:

```text
SMB Client
    |
    v
Share Permissions
    |
    v
NTFS Permissions
    |
    v
Effective Access
```

A user may have permission at the share level but still be denied by NTFS permissions.

Therefore, a share-level permission indicator should not be treated as proof of unrestricted access to every file.

---

## 5. Practical Exercise 1 — Verify SMB Connectivity

Start with a basic SMB connection check:

```bash
nxc smb <authorized_target>
```

Example:

```bash
nxc smb 192.168.56.20
```

Observe the output.

Depending on the target configuration, NetExec may display:

- IP address.
- Hostname.
- Operating system information.
- SMB signing information.
- Domain or workgroup information.

### Record Your Findings

| Field | Observed Value |
|---|---|
| Target IP | |
| Hostname | |
| Operating System | |
| SMB Port | |
| Domain / Workgroup | |
| SMB Signing | |

This information establishes the initial context for the enumeration process.

---

## 6. Practical Exercise 2 — Enumerate SMB Shares

Use an approved account to enumerate available SMB shares:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

For a domain account:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --shares
```

For a local account:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth \
  --shares
```

### Understanding the Output

Example output:

```text
SMB  192.168.56.20  445  WINLAB01
Share           Permissions
-----           -----------
ADMIN$          NO ACCESS
C$              NO ACCESS
IPC$            READ
Public          READ
Shared          READ,WRITE
```

This is illustrative output. Actual share names and permissions depend on the Windows configuration and account.

Interpretation:

| Share | Permissions | Interpretation |
|---|---|---|
| ADMIN$ | NO ACCESS | The account cannot access the share |
| C$ | NO ACCESS | The account cannot access the share |
| IPC$ | READ | The account has the reported access |
| Public | READ | The account has readable access |
| Shared | READ,WRITE | The account has readable and writable access |

### Important Observation

The result describes the access NetExec identifies for the authenticated account.

It does not automatically prove that every file or subdirectory has identical permissions.

---

## 7. Practical Exercise 3 — Filter Readable Shares

Sometimes you only want to identify shares with READ access.

Use:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares READ
```

This filters the results to shares identified as readable.

Example:

```text
Share           Permissions
-----           -----------
IPC$            READ
Public          READ
Shared          READ,WRITE
```

### Why Is This Useful?

Readable shares may expose:

- Internal documents.
- Configuration files.
- Application resources.
- Shared scripts.
- General-purpose company data.

In a security assessment, the presence of readable access should be evaluated in context.

A publicly readable share is not automatically a vulnerability. Its contents, intended purpose, and exposure determine the actual risk.

---

## 8. Practical Exercise 4 — Filter Writable Shares

To identify shares with WRITE access:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares WRITE
```

Example:

```text
Share           Permissions
-----           -----------
Shared          READ,WRITE
```

### Why Is Writable Access Important?

Write access may allow an authenticated user to modify or create files in a shared resource.

Depending on the environment, this can introduce risks such as:

- Unauthorized document modification.
- Accidental deletion or corruption.
- Modification of shared scripts.
- Tampering with application data.
- Abuse of poorly designed deployment workflows.

Writable access must be evaluated according to the intended function of the share.

**Safety boundary:** This lesson does not require uploading executable files, modifying production data, or testing code execution through writable shares.

---

## 9. Practical Exercise 5 — Identify Shares with Both Permissions

To filter for shares with both READ and WRITE access:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares READ,WRITE
```

This helps identify resources where the account has both reported access types.

### Comparison

| Command | Purpose |
|---|---|
| `--shares` | Enumerate shares and access |
| `--shares READ` | Filter for readable shares |
| `--shares WRITE` | Filter for writable shares |
| `--shares READ,WRITE` | Filter for shares with both access types |

These filters help narrow the results during an assessment.

---

## 10. Understanding Enumeration Results

### 10.1 NO ACCESS

Example:

```text
ADMIN$    NO ACCESS
```

The account could not obtain the tested access to that share.

Possible reasons include:

- Insufficient permissions.
- Administrative restrictions.
- Share configuration.
- Authentication context.

### 10.2 READ

Example:

```text
Public    READ
```

The account has the reported read access.

This does not guarantee access to every file or subdirectory.

### 10.3 WRITE

Example:

```text
Shared    WRITE
```

The account has the reported write capability.

Write access should be evaluated carefully because it may permit modification of shared resources.

### 10.4 READ,WRITE

Example:

```text
Shared    READ,WRITE
```

The account has both reported access capabilities.

Document this result and assess whether the permissions match the resource's intended purpose.

### 10.5 Enumeration Failure

Example:

```text
Error enumerating shares
```

Possible causes:

- SMB connectivity failure.
- Authentication failure.
- Share enumeration restrictions.
- Firewall or network filtering.
- SMB protocol compatibility issues.

Recommended troubleshooting:

1. Confirm the target is reachable.
2. Confirm TCP port 445 is available.
3. Verify authentication.
4. Confirm that the account is permitted to enumerate shares.
5. Review the NetExec error message.
6. Repeat the test only after identifying and resolving the issue.

---

## 11. Practical Exercise 6 — Build a Share Inventory

A professional assessment should record findings in a structured format.

Use this table to document the results:

| Share Name | Access | Intended Purpose | Risk Observation |
|---|---|---|---|
| ADMIN$ | | | |
| C$ | | | |
| IPC$ | | | |
| Public | | | |
| Shared | | | |

### Example Assessment Notes

```text
Target: WINLAB01
Address: 192.168.56.20
Protocol: SMB
Port: 445
Account: LAB\labuser

Findings:
- Public share: READ
- Shared share: READ,WRITE
- ADMIN$ share: NO ACCESS
- C$ share: NO ACCESS

Assessment:
The lab account has read access to Public and
read/write access to Shared.

Further review should determine whether the
permissions are consistent with the intended
business purpose of each resource.
```

Do not include actual passwords, hashes, or other secrets in the report.

---

## 12. Practical Exercises

Complete the following tasks in your authorized Windows lab.

### Exercise 1 — Initial SMB Check

Run:

```bash
nxc smb <authorized_target>
```

Record the hostname, operating system, and SMB information returned.

### Exercise 2 — Full Share Enumeration

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

Record all discovered shares and their reported access.

### Exercise 3 — READ Filtering

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares READ
```

Compare the output with Exercise 2.

### Exercise 4 — WRITE Filtering

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares WRITE
```

Identify the shares with reported write access.

### Exercise 5 — Domain vs. Local Account

If your lab contains both account types, compare the results of:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --shares
```

And:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth \
  --shares
```

Explain why the results may differ.

### Exercise 6 — Assessment Report

Prepare a short report containing:

- Target information.
- Account context.
- Discovered shares.
- Reported permissions.
- Potential security observations.
- Recommended follow-up actions.

Do not modify or download files from the shares during this exercise.

---

## 13. Knowledge Check

**Question 1**

Which NetExec option enumerates SMB shares?

A. `--users`  
B. `--shares`  
C. `--sessions`  
D. `--groups`

**Question 2**

Which filter identifies shares with READ access?

A. `--shares READ`  
B. `--shares ADMIN`  
C. `--shares USER`  
D. `--shares LIST`

**Question 3**

What does `READ,WRITE` indicate?

A. The share is offline.  
B. The account has both reported read and write access.  
C. The account is a domain administrator.  
D. SMB signing is disabled.

**Question 4**

Does seeing `C$` in an enumeration result prove that the account can access it?

A. Yes.  
B. No.

**Question 5**

Which permission layer can further restrict access after share-level permissions are considered?

A. DNS permissions.  
B. NTFS permissions.  
C. DHCP permissions.  
D. Routing permissions.

**Question 6**

What is the recommended approach when a share is unexpectedly writable?

A. Immediately upload an executable file.  
B. Delete an existing file to test permissions.  
C. Document the access and assess whether it is intended.  
D. Attempt to execute a remote command.

---

## 14. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | `--shares` enumerates SMB shares. |
| 2 | A | `READ` filters for readable shares. |
| 3 | B | Both read and write access are reported. |
| 4 | B | Share visibility does not prove access. |
| 5 | B | NTFS permissions can further restrict access. |
| 6 | C | Unexpected permissions should be documented and assessed safely. |

---

## 15. Key Takeaways

1. SMB enumeration identifies network shares exposed by Windows systems.
2. NetExec uses `--shares` to enumerate shares and assess access.
3. `--shares READ` filters readable shares.
4. `--shares WRITE` filters writable shares.
5. `--shares READ,WRITE` filters shares with both reported permissions.
6. Share permissions and NTFS permissions are separate layers.
7. Share visibility does not guarantee access.
8. Writable access should be evaluated according to the resource's purpose.
9. Assessment results should be recorded without exposing credentials.
10. Enumeration should remain within the authorized scope.

---

## 16. Next Lesson

**Lesson 44 — Share Enumeration Lab**

In the next lesson, we will focus more closely on the resources discovered during SMB enumeration.

Topics will include:

- Understanding share contents.
- Listing directory information.
- Inspecting file metadata.
- Understanding access-denied responses.
- Safely reviewing approved lab resources.
- Documenting exposed information.

---

## 17. References

1. NetExec Official Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Official Wiki — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

3. NetExec Source Code — SMB Protocol  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py

4. Kali Linux Tools — NetExec  
   https://www.kali.org/tools/netexec/

---

**NetExec Master Academy**  
*Learn the Protocol. Understand the Permissions. Assess Responsibly.*