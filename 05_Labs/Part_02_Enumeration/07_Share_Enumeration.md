# Lab 07 — SMB Share Enumeration

> **NetExec Master Academy**  
> **Part:** 02 — Enumeration  
> **Protocol:** SMB  
> **Level:** Beginner → Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Discover SMB shares, evaluate access permissions, and understand the security implications of exposed network resources.

---

## 1. Lab Objectives

In this lab, you will focus specifically on SMB shares and their permissions.

You will learn how to:

- Enumerate available SMB shares.
- Identify readable and writable shares.
- Filter share enumeration results.
- Understand administrative and standard shares.
- Compare local and domain account permissions.
- Evaluate share access from a security perspective.
- Distinguish share permissions from file-system permissions.
- Document potentially sensitive resources without modifying them.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Share discovery | Identify available SMB shares |
| Permission analysis | Determine reported READ and WRITE access |
| Share classification | Distinguish administrative and standard shares |
| Access comparison | Understand differences between accounts |
| Security analysis | Identify excessive or unexpected permissions |
| Documentation | Produce a structured share inventory |

---

## 2. SMB Shares Fundamentals

An SMB share is a network-accessible resource exposed by an SMB server.

Shares commonly provide access to:

- Shared documents
- Department folders
- Application files
- Software deployment resources
- User directories
- Backup resources
- Administrative resources
- Domain policies and scripts

A share is an access point to a resource. Its existence does not automatically mean that every user can access it.

### Share Access Model

```text
User Account
     |
     v
Authentication
     |
     v
SMB Share Permission
     |
     v
File-System Permission (NTFS)
     |
     v
Effective Resource Access
```

The effective access depends on the combined security controls.

**Important:** SMB share permissions and NTFS permissions are separate layers. A share may permit writing while NTFS permissions restrict it, or the reverse.

---

## 3. Common SMB Share Types

### 3.1 Administrative Shares

Windows systems commonly expose administrative shares.

| Share | Typical Purpose |
|---|---|
| `ADMIN$` | Remote administrative access to the Windows directory |
| `C$` | Administrative access to the C: drive |
| `D$` | Administrative access to another drive |
| `IPC$` | Inter-process communication |

Administrative shares are generally intended for authorized administrative operations.

Their presence alone is not a vulnerability.

### 3.2 Standard Shares

Standard shares are created to provide access to specific folders or resources.

Examples:

| Share Name | Possible Purpose |
|---|---|
| `Public` | Shared documents |
| `Shared` | General organizational resources |
| `Software` | Application installation files |
| `Backup` | Backup-related resources |
| `Development` | Development files |
| `Projects` | Project documents |
| `Users` | User-related resources |
| `Finance` | Financial documents |
| `HR` | Human resources documents |
| `Scripts` | Administrative or application scripts |

Share names are only clues. They do not prove what the resource contains or whether it is sensitive.

### 3.3 Domain Shares

Two important shares in Active Directory environments are:

| Share | Purpose |
|---|---|
| `SYSVOL` | Stores domain policy and related files |
| `NETLOGON` | Provides access to domain logon scripts and related resources |

These shares are commonly available to authenticated domain users with appropriate permissions.

Their accessibility should be evaluated against the organization's intended configuration.

---

## 4. Basic Share Enumeration

NetExec provides the `--shares` option for enumerating SMB shares and their access permissions.

### 4.1 Basic Syntax

```bash
nxc smb <target> -u <username> -p '<password>' --shares
```

### 4.2 Single Target

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 4.3 Domain Authentication

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 4.4 Local Authentication

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 4.5 Multiple Targets

```bash
nxc smb <authorized_target_range> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

For larger assessments, use a predefined target file:

```bash
nxc smb targets.txt \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

Only include systems within the approved assessment scope.

---

## 5. Filtering Shares by Permission

One of the most useful NetExec share-enumeration features is permission filtering.

The `--shares` option accepts permission filters.

### 5.1 Enumerate All Shares

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 5.2 Readable Shares

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ
```

### 5.3 Writable Shares

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares WRITE
```

### 5.4 Readable and Writable Shares

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ,WRITE
```

### Permission Reference

| Filter | Purpose |
|---|---|
| `READ` | Display shares reported as readable |
| `WRITE` | Display shares reported as writable |
| `READ,WRITE` | Display shares matching the combined filter |

**Version note:** NetExec's share-filter syntax can change between releases. Check your installed version:

```bash
nxc smb --help
```

---

## 6. Understanding Share Enumeration Output

A representative output might look like this:

```text
SMB  192.0.2.10  445  FILE01  Enumerated shares
SMB  192.0.2.10  445  FILE01  Share       Permissions       Remark
SMB  192.0.2.10  445  FILE01  -----       -----------       ------
SMB  192.0.2.10  445  FILE01  ADMIN$      READ              Remote Admin
SMB  192.0.2.10  445  FILE01  C$          READ              Default share
SMB  192.0.2.10  445  FILE01  IPC$                          Remote IPC
SMB  192.0.2.10  445  FILE01  Public      READ,WRITE        Public Files
SMB  192.0.2.10  445  FILE01  Software    READ              Software
```

This is illustrative output, not a guaranteed result from every NetExec version or target.

### Output Fields

| Field | Description |
|---|---|
| Protocol | SMB |
| Target | Remote IP address |
| Port | SMB service port |
| Hostname | Remote computer name |
| Share | Share name |
| Permissions | Access reported for the supplied account |
| Remark | Share description returned by the server |

### Example Analysis

| Share | Reported Access | Initial Observation |
|---|---|---|
| `ADMIN$` | READ | Administrative share; investigate account context |
| `C$` | READ | Administrative share; investigate account privileges |
| `IPC$` | Not shown | IPC resource; filesystem-style access may not apply |
| `Public` | READ,WRITE | Review intended write access |
| `Software` | READ | Review whether the shared files are appropriate for this account |

A writable share is not automatically a vulnerability.

You need to understand:

- Who is supposed to access it?
- Who is supposed to modify it?
- What type of data is stored there?
- Which applications or services consume its contents?
- Could unauthorized modification affect business operations?

---

## 7. Share Permissions vs NTFS Permissions

Understanding the difference between SMB share permissions and NTFS permissions is essential.

### SMB Share Permissions

These permissions control access through the network share.

### NTFS Permissions

These permissions control access to files and directories on the underlying Windows file system.

### Effective Access

For network access, the effective permission is determined by the interaction of both permission layers.

A useful simplified model:

```text
SMB Share Permission
          +
NTFS Permission
          |
          v
Effective Network Access
```

### Example

Suppose a user has:

| Permission Layer | Access |
|---|---|
| SMB Share | Full Control |
| NTFS | Read |
| Effective Network Access | Read |

The share permission does not override the more restrictive NTFS permission.

### Permission Analysis Table

| SMB Share | NTFS | Expected Effective Access |
|---|---|---|
| Read | Read | Read |
| Read | Full Control | Read |
| Full Control | Read | Read |
| Full Control | Modify | Modify |
| Read | No Access | No Access |

This table is simplified. Actual Windows access decisions also depend on group memberships, explicit deny entries, inheritance, and other security rules.

---

## 8. Comparing Different Accounts

Share access should be evaluated in the context of the account being used.

Two accounts can receive different access results for the same share.

### Example Accounts

| Account | Context |
|---|---|
| `<lab_user_standard>` | Standard domain user |
| `<lab_user_local>` | Local machine account |
| `<lab_user_admin>` | Authorized administrative lab account |

### Standard Domain Account

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### Local Account

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### Comparison Exercise

Record the results:

| Share | Standard User | Local Account | Admin Account |
|---|---|---|---|
| Public | | | |
| Software | | | |
| Backup | | | |
| SYSVOL | | | |
| NETLOGON | | | |

### Questions

1. Which shares are available to standard users?
2. Which shares are accessible only to administrative accounts?
3. Are any standard accounts granted unexpected write access?
4. Does local authentication produce different results?
5. Are the permissions consistent with the lab's intended design?

---

## 9. Identifying Sensitive Share Categories

During an authorized assessment, some share categories deserve closer review.

| Category | Examples | Potential Concern |
|---|---|---|
| Backup | `Backup`, `Backups` | Data exposure |
| Software | `Software`, `Deploy` | Configuration or package integrity |
| Scripts | `Scripts`, `LogonScripts` | Unauthorized script modification |
| User data | `Users`, `Profiles` | Personal or organizational information |
| Finance | `Finance`, `Accounting` | Confidential business records |
| HR | `HR`, `Personnel` | Confidential employee information |
| Development | `Dev`, `Projects` | Source code or configuration exposure |
| Domain | `SYSVOL`, `NETLOGON` | Policy and script exposure |

### Important Considerations

A share name alone does not establish a security finding.

For example:

- A public document share may be intentionally readable.
- A software share may be intentionally writable by a deployment team.
- A backup share may be restricted to a dedicated backup account.
- A development share may contain non-sensitive test files.

The assessment must consider both access permissions and business purpose.

---

## 10. Safe Share Content Review

After identifying accessible shares, an assessor may need to inspect their contents.

This lab focuses on permission discovery and controlled review.

Do not download entire shares, modify files, upload test payloads, or access personal or confidential data without explicit authorization.

### Directory Listing with NetExec

NetExec supports directory enumeration through its SMB directory option.

Check the installed syntax first:

```bash
nxc smb --help
```

A basic directory listing example:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--dir \
--share <share_name>
```

Option availability and required arguments should be confirmed against the installed version.

### What to Record

- Share name
- Directory name
- File name
- File type
- File size, if reported
- Access restrictions
- Whether the content appears relevant to the assessment

### Sensitive Content Handling

If a file appears to contain:

- Passwords
- API keys
- Private keys
- Connection strings
- Personal information
- Financial records

Stop unnecessary inspection and follow the assessment's evidence-handling procedure.

Record the minimum information needed to document the finding. Do not copy secrets into ordinary lab notes.

---

## 11. Advanced Share Enumeration Options

NetExec exposes additional SMB share-related options. Their availability depends on the installed version.

### 11.1 Excluding Shares

The `--exclude-shares` option can exclude specified shares from enumeration.

Example:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares \
--exclude-shares ADMIN$ C$ IPC$
```

Use this when administrative or special shares are outside the focus of an exercise.

### 11.2 Avoiding Write Checks

The `--no-write-check` option is available in versions that support it.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares \
--no-write-check
```

This option skips write-permission checks.

It can be useful when the assessment requires minimizing interactions that may leave traces or when write checks are not permitted.

### 11.3 Review Current Options

```bash
nxc smb --help
```

Do not assume an option exists merely because it appears in an older cheat sheet or tutorial.

---

## 12. Practical Exercises

All exercises must be performed using your isolated lab environment.

### Exercise 01 — Enumerate All Shares

**Objective:** Identify the shares exposed by a lab Windows target.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

Record:

- Number of discovered shares
- Share names
- Descriptions
- Reported permissions

### Exercise 02 — Find Readable Shares

**Objective:** Identify shares accessible for reading.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ
```

Record:

- Readable shares
- Expected business purpose
- Any unexpected access

### Exercise 03 — Find Writable Shares

**Objective:** Identify shares where the account has reported write access.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares WRITE
```

Record:

- Writable shares
- Intended writers
- Whether the permissions are justified
- Potential integrity risks

Do not modify any files.

### Exercise 04 — Compare Account Permissions

**Objective:** Compare share access between a standard and an administrative lab account.

Execute the share enumeration command with each authorized account.

Create a comparison table:

| Share | Standard Account | Admin Account |
|---|---|---|
| Public | | |
| Software | | |
| Backup | | |
| SYSVOL | | |
| NETLOGON | | |

### Exercise 05 — Identify Administrative Shares

**Objective:** Identify standard Windows administrative shares.

Look for:

```text
ADMIN$
C$
D$
IPC$
```

Answer:

1. Which administrative shares are visible?
2. Which ones report access?
3. Does the account have administrative privileges?
4. Is the observed configuration expected?

### Exercise 06 — Build a Share Inventory

**Objective:** Produce a structured inventory of all discovered shares.

Use this template:

| Share | Type | Read | Write | Business Purpose | Notes |
|---|---|---|---|---|---|
| Public | Standard | | | | |
| Software | Standard | | | | |
| ADMIN$ | Administrative | | | | |
| SYSVOL | Domain | | | | |

---

## 13. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| No shares returned | Access restrictions or enumeration failure | Verify credentials and SMB connectivity |
| Authentication failed | Incorrect credentials | Check account and domain context |
| Access denied | Insufficient permissions | Verify share and NTFS access |
| Share visible but inaccessible | Listing and resource access differ | Check effective permissions |
| WRITE not reported | Write checks unavailable or denied | Review version and output |
| Special shares show no permissions | Non-filesystem share behavior | Interpret share type correctly |
| Different account results | Different group memberships | Compare account contexts |
| Unexpected option error | Version-specific syntax | Run `nxc smb --help` |

### Diagnostic Sequence

```text
1. Verify the target.
2. Verify SMB connectivity.
3. Verify authentication.
4. Run share enumeration.
5. Check the installed command syntax.
6. Review account permissions.
7. Compare the results with expected configuration.
```

---

## 14. Recommended Assessment Workflow

Use this sequence during a controlled SMB share assessment.

```text
Authorized Target
       |
       v
SMB Connectivity
       |
       v
Authentication
       |
       v
Enumerate Shares
       |
       v
Classify Share Types
       |
       v
Identify READ Access
       |
       v
Identify WRITE Access
       |
       v
Compare Account Permissions
       |
       v
Review Approved Resources
       |
       v
Evaluate Security Impact
       |
       v
Document Findings
```

### Finding Evaluation

A useful assessment should answer:

1. Is the access expected?
2. Is the account authorized?
3. Is the resource intended to be shared?
4. Does the resource contain sensitive information?
5. Can unauthorized users modify important files?
6. Could another application or privileged process consume modified files?
7. What is the actual business impact?

---

## 15. Reporting Template

Use the following template for your assessment report.

```markdown
# SMB Share Assessment

## Target Information

- Target IP:
- Hostname:
- Domain:
- Date:
- NetExec Version:

## Account Information

- Account Context:
- Account Type:
- Authentication Result:

## Share Inventory

| Share | Type | Read | Write | Description |
|---|---|---|---|---|
| | | | | |

## Findings

### Finding 01

- Share:
- Access:
- Expected Access:
- Observed Access:
- Security Impact:
- Evidence Reference:
- Recommended Remediation:

## Overall Assessment

- Total Shares:
- Readable Shares:
- Writable Shares:
- Administrative Shares:
- Unexpected Permissions:

## Conclusion

Summarize the security observations.
```

Never place passwords, hashes, or private keys in the report.

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Enumerate all shares | `nxc smb <target> -u <user> -p '<pass>' --shares` |
| Readable shares | `nxc smb <target> -u <user> -p '<pass>' --shares READ` |
| Writable shares | `nxc smb <target> -u <user> -p '<pass>' --shares WRITE` |
| Read and write filter | `nxc smb <target> -u <user> -p '<pass>' --shares READ,WRITE` |
| Domain enumeration | `nxc smb <target> -d <domain> -u <user> -p '<pass>' --shares` |
| Local authentication | `nxc smb <target> --local-auth -u <user> -p '<pass>' --shares` |
| Multiple targets | `nxc smb targets.txt -u <user> -p '<pass>' --shares` |
| Exclude shares | `nxc smb <target> -u <user> -p '<pass>' --shares --exclude-shares ADMIN$ C$` |
| Skip write checks | `nxc smb <target> -u <user> -p '<pass>' --shares --no-write-check` |
| SMB help | `nxc smb --help` |

---

## 17. Lab Completion Checklist

```text
[ ] Understand SMB share fundamentals.
[ ] Understand administrative shares.
[ ] Understand standard shares.
[ ] Understand SYSVOL and NETLOGON.
[ ] Enumerate all shares on an authorized target.
[ ] Filter readable shares.
[ ] Filter writable shares.
[ ] Interpret share enumeration output.
[ ] Understand SMB share permissions.
[ ] Understand NTFS permissions.
[ ] Compare different account contexts.
[ ] Identify potentially sensitive share categories.
[ ] Understand safe content-review procedures.
[ ] Create a share inventory.
[ ] Document security observations.
[ ] Complete the knowledge check.
```

### Final Lab Report

| Field | Value |
|---|---|
| Lab | 07 — SMB Share Enumeration |
| Target | |
| Account Context | |
| Total Shares | |
| Readable Shares | |
| Writable Shares | |
| Administrative Shares | |
| Domain Shares | |
| Unexpected Permissions | |
| Security Observations | |
| Recommended Remediation | |

---

## 18. Knowledge Check

Answer these questions before moving to the next lab.

1. What is an SMB share?
2. What is the purpose of `ADMIN$`?
3. What is the difference between `SYSVOL` and `NETLOGON`?
4. Which NetExec option enumerates SMB shares?
5. How do you filter readable shares?
6. How do you filter writable shares?
7. Why is a writable share not automatically a vulnerability?
8. What is the difference between SMB share permissions and NTFS permissions?
9. How can two different accounts receive different share access results?
10. Why should administrative shares be interpreted in the context of account privileges?
11. What risks can arise from excessive write permissions?
12. Why should sensitive files not be copied into ordinary assessment notes?

---

## 19. References

- [NetExec Wiki — Enumerate Shares and Access](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access)
- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Kali Linux — NetExec Documentation](https://www.kali.org/tools/netexec/)

---

**Lab 07 Complete — SMB Share Enumeration**

**Next Lab:** `08_User_Enumeration.md`

The next lab moves from shared resources to user enumeration, account identification, and understanding user-related information exposed by authorized Windows systems.