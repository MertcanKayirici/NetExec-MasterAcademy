# Lab 08 — User Enumeration

> **NetExec Master Academy**  
> **Part:** 02 — Enumeration  
> **Protocol:** SMB  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand how user information can be enumerated from authorized Windows and Active Directory environments.

---

## 1. Lab Objectives

User enumeration is an important part of Windows network assessment.

It helps security professionals understand:

- Which user accounts exist.
- Which accounts belong to a domain.
- Which accounts are local to a machine.
- Which accounts are enabled or disabled, when information is exposed.
- Which accounts have administrative privileges.
- How user information differs between authenticated and unauthenticated contexts.
- How to document account-related security observations.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| User discovery | Understand available user enumeration methods |
| Domain users | Identify domain user information |
| Local users | Understand local account enumeration |
| Account analysis | Interpret account-related information |
| Authentication context | Understand local vs domain identities |
| Security assessment | Identify account-management concerns |
| Documentation | Create a structured user inventory |

---

## 2. User Enumeration Fundamentals

User enumeration is the process of identifying user accounts and associated information exposed by a system or directory service.

In Windows environments, user accounts generally fall into two categories.

### 2.1 Local Accounts

Local accounts are stored in the Security Accounts Manager (SAM) database of an individual Windows machine.

Examples:

| Account | Typical Purpose |
|---|---|
| Administrator | Local administrative account |
| Guest | Guest access account |
| DefaultAccount | Windows-managed account |
| WDAGUtilityAccount | Windows Defender Application Guard-related account |
| Custom local user | User-created account |

### 2.2 Domain Accounts

Domain accounts are managed centrally through Active Directory.

Examples:

| Account | Typical Purpose |
|---|---|
| Domain Administrator | Domain administration |
| Standard domain user | General domain access |
| Service account | Application or service identity |
| Helpdesk account | Support operations |
| Domain-managed account | Organizational identity |

### 2.3 Local vs Domain Accounts

| Feature | Local Account | Domain Account |
|---|---|---|
| Storage | Local SAM database | Active Directory |
| Management | Individual machine | Domain environment |
| Authentication | Local computer | Domain infrastructure |
| Scope | Usually one machine | Domain resources |
| Example | `FILE01\user` | `CORP\user` |

**Important:** An account name alone does not identify its authentication context. Always record whether the account is local or domain-based.

---

## 3. User Enumeration Workflow

```text
Authorized Target
       |
       v
SMB Connectivity
       |
       v
Authentication Context
       |
       v
User Enumeration Method
       |
       v
Account Information
       |
       v
Local / Domain Classification
       |
       v
Account Analysis
       |
       v
Documentation
```

Before running enumeration commands, confirm that the target and account are within the approved lab scope.

---

## 4. NetExec User Enumeration Options

NetExec provides SMB enumeration functionality through protocol-specific options.

Check the options supported by your installed version:

```bash
nxc smb --help
```

Two important options to understand are:

| Option | Purpose |
|---|---|
| `--users` | Enumerate user information |
| `--rid-brute` | Perform RID-based account enumeration |

The exact behavior and availability of enumeration methods depend on the target configuration, account privileges, and NetExec version.

---

## 5. Domain User Enumeration

Domain user enumeration focuses on identifying user accounts associated with an Active Directory domain.

### 5.1 Basic Syntax

```bash
nxc smb <target> -u <username> -p '<password>' --users
```

### 5.2 Domain Authentication

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### 5.3 Example with a Target Placeholder

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### Information to Observe

Depending on the target and permissions, output may expose:

- Username
- Account description
- Account status
- Domain context
- Additional account metadata

Do not assume every field will be available.

### Analysis Questions

1. How many accounts were returned?
2. Are the accounts domain users?
3. Are descriptions available?
4. Are there service-related account names?
5. Does the output contain unexpected account information?

---

## 6. RID-Based User Enumeration

RID-based enumeration uses Relative Identifiers (RIDs) associated with Windows security identifiers (SIDs).

### 6.1 Understanding SIDs and RIDs

A Windows SID identifies a security principal.

A simplified domain SID structure looks like:

```text
S-1-5-21-<domain-identifier>-<RID>
```

The RID is the final component.

For example:

```text
S-1-5-21-111111111-222222222-333333333-500
```

In this illustrative SID, `500` is the RID.

### 6.2 Common Well-Known RIDs

| RID | Common Account or Group |
|---:|---|
| 500 | Built-in Administrator account |
| 501 | Built-in Guest account |
| 502 | KRBTGT account |
| 512 | Domain Admins group |
| 513 | Domain Users group |
| 514 | Domain Guests group |
| 515 | Domain Computers group |
| 516 | Domain Controllers group |
| 518 | Schema Admins group |
| 519 | Enterprise Admins group |
| 520 | Group Policy Creator Owners |

These are well-known RID assignments. The meaning of a returned SID should still be interpreted in its security context.

### 6.3 RID Enumeration with NetExec

For an authorized lab target:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--rid-brute
```

### 6.4 Domain Context

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--rid-brute
```

### 6.5 Understanding the Results

RID enumeration may return security principals such as:

- User accounts
- Groups
- Built-in accounts
- Domain-related principals
- Machine accounts

Not every returned principal is a human user.

### Important Distinction

RID enumeration is not the same as retrieving a complete Active Directory user list.

It identifies security principals through SID/RID-related enumeration and is affected by permissions, server behavior, and the selected enumeration range.

Use the command only within the authorized lab scope.

---

## 7. Local User Enumeration

Local account enumeration focuses on accounts associated with an individual Windows machine.

The local SAM database is an important source of local account information.

### 7.1 Local Account Context

A local account can be represented as:

```text
TARGET-HOST\username
```

A domain account can be represented as:

```text
DOMAIN\username
```

### 7.2 Local Authentication

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>'
```

Local authentication specifies the account context. It does not automatically guarantee that a command will enumerate every local account.

### 7.3 Local User Enumeration

The availability of local account enumeration depends on the permissions and enumeration mechanisms supported by the target.

Use the installed help output:

```bash
nxc smb --help
```

For this lab, distinguish between:

- Authenticating with a local account.
- Enumerating domain users.
- Enumerating local machine accounts.
- Enumerating SIDs and security principals.

These are related but different operations.

---

## 8. Account Types and Their Security Significance

### 8.1 Standard Users

Standard users generally have limited permissions.

Potential concerns:

- Excessive permissions
- Unnecessary access to shared resources
- Weak account policies
- Unmanaged credentials

### 8.2 Administrative Accounts

Administrative accounts have elevated privileges.

Examples:

- Local Administrator
- Domain Administrator
- Enterprise Administrator

Security considerations:

- Administrative accounts should be limited.
- Privileged accounts should not be used for routine tasks.
- Administrative credentials should be protected.
- Privileged access should be monitored.

### 8.3 Service Accounts

Service accounts are used by applications, services, or automated processes.

Potential concerns:

- Excessive privileges
- Unnecessary interactive logon rights
- Poor credential management
- Long-lived passwords
- Unmonitored service identities

### 8.4 Machine Accounts

Active Directory computer accounts represent domain-joined machines.

They commonly end with `$`.

Example:

```text
WORKSTATION01$
```

A machine account is not a human user account.

### Account Classification

| Account Pattern | Possible Type |
|---|---|
| `Administrator` | Built-in administrative account |
| `Guest` | Guest account |
| `krbtgt` | Kerberos service account |
| `username` | User account |
| `SERVER01$` | Computer account |
| `svc_application` | Possible service account |

Names are indicators, not definitive proof of account purpose.

---

## 9. User Enumeration with Different Authentication Contexts

Enumeration results can vary depending on the account used.

### Standard Domain User

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### Local Account Authentication

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>'
```

### Administrative Lab Account

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

Use the dedicated administrative lab account only if the exercise explicitly requires it.

### Comparison Table

| Enumeration Context | Information Available | Notes |
|---|---|---|
| Unauthenticated | Configuration-dependent | Often restricted |
| Standard domain user | Permission-dependent | May expose domain information |
| Local account | Target-dependent | Local identity context |
| Administrative account | Potentially broader | Use only when authorized |

---

## 10. Understanding Enumeration Results

An account list should be analyzed rather than simply collected.

### Example Inventory

```text
Administrator
Guest
krbtgt
alice
bob
svc_backup
FILE01$
```

This is illustrative data.

### Classification Example

| Account | Possible Type | Investigation Focus |
|---|---|---|
| Administrator | Built-in privileged account | Privileged account management |
| Guest | Guest account | Whether guest access is required |
| krbtgt | Kerberos service account | Account protection |
| alice | Standard user | Normal account lifecycle |
| bob | Standard user | Normal account lifecycle |
| svc_backup | Service account | Service permissions and credential management |
| FILE01$ | Computer account | Machine identity |

### Questions to Ask

- Are there unexpected accounts?
- Are service accounts clearly identifiable?
- Are machine accounts being confused with users?
- Are privileged accounts limited?
- Are descriptions exposing unnecessary information?
- Are disabled or stale accounts present, if status information is available?

Do not infer that an account is compromised merely because it exists.

---

## 11. Practical Exercises

All exercises must use the isolated lab environment.

### Exercise 01 — Basic User Enumeration

**Objective:** Enumerate user information from an authorized Windows target.

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

Record:

- Total returned entries
- Account names
- Descriptions
- Available status information

### Exercise 02 — RID-Based Enumeration

**Objective:** Understand SID/RID-based principal discovery.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--rid-brute
```

Record:

- Returned SIDs
- RIDs
- User principals
- Group principals
- Machine accounts

### Exercise 03 — Account Classification

**Objective:** Classify returned principals.

Create a table:

| Account | Classification | Evidence | Notes |
|---|---|---|---|
| | | | |

Use the following categories:

- Standard user
- Administrative account
- Service account
- Machine account
- Group
- Built-in account
- Unknown

### Exercise 04 — Authentication Context

**Objective:** Understand the difference between local and domain accounts.

Compare:

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>'
```

With:

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>'
```

Record the differences.

### Exercise 05 — Build a User Inventory

**Objective:** Create a structured account inventory.

Use this format:

| Username | Account Type | Domain / Local | Description | Notes |
|---|---|---|---|---|
| | | | | |

Do not include passwords, hashes, or other authentication secrets.

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| No users returned | Enumeration restricted | Verify permissions and method |
| Authentication failed | Incorrect credentials | Check account context |
| RID enumeration fails | Target restrictions | Verify SMB connectivity and permissions |
| Unexpected principals | Groups or machine accounts included | Classify SIDs and RIDs |
| Local account rejected | Wrong local identity context | Verify local account configuration |
| Domain account rejected | Incorrect domain | Verify domain name and account |
| Incomplete results | Permissions or enumeration limitations | Record limitations |
| Option not recognized | Version-specific syntax | Run `nxc smb --help` |

### Diagnostic Sequence

```text
1. Verify target connectivity.
2. Verify authentication.
3. Confirm local or domain context.
4. Check supported enumeration options.
5. Execute the approved enumeration method.
6. Interpret returned principals.
7. Document limitations.
```

---

## 13. Security Recommendations

| Observation | Recommended Action |
|---|---|
| Excessive privileged accounts | Apply least privilege |
| Unnecessary guest accounts | Disable or restrict guest access |
| Stale user accounts | Review and disable unused accounts |
| Unmanaged service accounts | Establish managed service identities where appropriate |
| Excessive service privileges | Restrict service permissions |
| Exposed account descriptions | Avoid storing sensitive information in descriptions |
| Weak account lifecycle controls | Implement account review procedures |
| Unmonitored privileged identities | Enable appropriate auditing and monitoring |

### Account Management Best Practices

1. Use dedicated administrative accounts.
2. Avoid routine use of domain administrator privileges.
3. Review service accounts regularly.
4. Disable unused accounts according to policy.
5. Apply least privilege.
6. Monitor privileged account activity.
7. Protect service credentials.
8. Maintain an accurate account inventory.

---

## 14. Reporting Template

```markdown
# User Enumeration Assessment

## Target Information

- Target IP:
- Hostname:
- Domain:
- Date:
- NetExec Version:

## Authentication Context

- Account:
- Account Type:
- Local / Domain:
- Authentication Result:

## Enumeration Method

- [ ] Domain User Enumeration
- [ ] RID-Based Enumeration
- [ ] Local Account Context
- [ ] Other Authorized Method

## User Inventory

| Username | Type | Domain / Local | Description |
|---|---|---|---|
| | | | |

## Principal Classification

- Standard Users:
- Administrative Accounts:
- Service Accounts:
- Machine Accounts:
- Groups:
- Unknown Principals:

## Findings

### Finding 01

- Account:
- Observation:
- Security Impact:
- Evidence:
- Recommendation:

## Limitations

Document unavailable information or access restrictions.

## Conclusion

Summarize the account-related security observations.
```

---

## 15. Quick Reference

| Task | Command |
|---|---|
| SMB help | `nxc smb --help` |
| Domain user enumeration | `nxc smb <target> -d <domain> -u <user> -p '<pass>' --users` |
| RID-based enumeration | `nxc smb <target> -u <user> -p '<pass>' --rid-brute` |
| Local authentication context | `nxc smb <target> --local-auth -u <user> -p '<pass>'` |
| Basic SMB connection | `nxc smb <target>` |

### Common RID Reference

| RID | Principal |
|---:|---|
| 500 | Administrator |
| 501 | Guest |
| 502 | KRBTGT |
| 512 | Domain Admins |
| 513 | Domain Users |
| 514 | Domain Guests |
| 515 | Domain Computers |
| 516 | Domain Controllers |
| 518 | Schema Admins |
| 519 | Enterprise Admins |
| 520 | Group Policy Creator Owners |

---

## 16. Lab Completion Checklist

```text
[ ] Understand local and domain accounts.
[ ] Understand the SAM database.
[ ] Understand Active Directory user accounts.
[ ] Understand SID and RID structures.
[ ] Recognize common well-known RIDs.
[ ] Perform authorized domain user enumeration.
[ ] Understand RID-based enumeration.
[ ] Distinguish users, groups, and machine accounts.
[ ] Understand local authentication context.
[ ] Classify returned principals.
[ ] Create a user inventory.
[ ] Document enumeration limitations.
[ ] Complete the knowledge check.
```

### Final Lab Report

| Field | Value |
|---|---|
| Lab | 08 — User Enumeration |
| Target | |
| Domain | |
| Authentication Context | |
| Enumeration Method | |
| Total Principals | |
| Standard Users | |
| Administrative Accounts | |
| Service Accounts | |
| Machine Accounts | |
| Groups | |
| Security Observations | |
| Limitations | |

---

## 17. Knowledge Check

Answer these questions before continuing.

1. What is user enumeration?
2. Where are local Windows accounts stored?
3. Where are domain accounts managed?
4. What is the difference between a local and domain account?
5. What is a SID?
6. What is a RID?
7. What is the purpose of RID-based enumeration?
8. What does RID 500 represent?
9. What does RID 512 represent?
10. Why should machine accounts not be classified as human users?
11. What is a service account?
12. Why should privileged accounts be limited?
13. Does a successful authentication automatically grant permission to enumerate every account?
14. Why is account inventory important for security assessments?

---

## 18. References

- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Learn — Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)
- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)

---

**Lab 08 Complete — User Enumeration**

**Next Lab:** `09_Group_Enumeration.md`

The next lab focuses on Windows and Active Directory groups, group membership, and understanding how group assignments influence access control.