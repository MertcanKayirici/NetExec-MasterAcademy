# Lab 09 — Group Enumeration

> **NetExec Master Academy**  
> **Part:** 02 — Enumeration  
> **Protocol:** SMB  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Identify Windows and Active Directory groups, understand group membership, and evaluate how group assignments affect access control.

---

## 1. Lab Objectives

Group enumeration helps security professionals understand how permissions and privileges are organized in Windows environments.

In this lab, you will learn how to:

- Understand Windows local groups.
- Understand Active Directory domain groups.
- Identify important built-in groups.
- Enumerate group information using NetExec.
- Understand group membership.
- Recognize privileged groups.
- Interpret group-related security information.
- Identify excessive group assignments.
- Document group-related security observations.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Group identification | Understand local and domain groups |
| Group enumeration | Identify available group information |
| Membership analysis | Understand user-to-group relationships |
| Privileged groups | Recognize important security groups |
| Access control | Understand how groups influence permissions |
| Security analysis | Identify potentially excessive privileges |
| Documentation | Build a group inventory |

---

## 2. Windows Group Fundamentals

Windows uses groups to organize accounts and assign permissions.

Instead of granting permissions individually to every user, administrators can assign permissions to a group.

Users who belong to that group can inherit its permissions through their group membership.

### Basic Group Model

```text
                Windows System
                      |
                      v
                Security Groups
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Users      Services    Computers
           |          |          |
           +----------+----------+
                      |
                      v
               Assigned Permissions
                      |
                      v
                Resource Access
```

### Why Groups Matter

Group membership can influence:

- File and folder access.
- Administrative privileges.
- Remote management permissions.
- Application access.
- Domain resource access.
- Security policy application.

A user may have significant privileges because of group membership even when the user account itself does not appear privileged.

---

## 3. Local Groups vs Domain Groups

Windows environments contain different types of security groups.

### 3.1 Local Groups

Local groups exist on an individual Windows computer.

They are managed by that computer and generally control access to local resources.

Examples:

| Local Group | Typical Purpose |
|---|---|
| Administrators | Local administrative privileges |
| Users | Standard local user permissions |
| Guests | Guest-related access |
| Remote Desktop Users | Remote Desktop access |
| Remote Management Users | Remote management access |
| Backup Operators | Backup-related privileges |
| Event Log Readers | Event log reading permissions |
| Power Users | Legacy compatibility-related group |

### 3.2 Domain Groups

Domain groups are managed centrally through Active Directory.

They can be used to assign permissions across domain resources.

Examples:

| Domain Group | Typical Purpose |
|---|---|
| Domain Admins | Domain-level administrative privileges |
| Domain Users | Standard domain users |
| Domain Computers | Domain-joined computer accounts |
| Domain Guests | Domain guest accounts |
| Enterprise Admins | Forest-wide administrative privileges |
| Schema Admins | Active Directory schema administration |
| Group Policy Creator Owners | Group Policy creation and ownership |

### 3.3 Comparison

| Feature | Local Group | Domain Group |
|---|---|---|
| Management | Individual machine | Active Directory |
| Scope | Local computer | Domain or forest |
| Storage | Local security database | Active Directory |
| Example | `FILE01\Administrators` | `CORP\Domain Admins` |
| Main Purpose | Local access control | Centralized access control |

---

## 4. Group Types and Scopes

Active Directory supports different group scopes.

Understanding these scopes is important when analyzing domain permissions.

### 4.1 Domain Local Groups

Domain Local groups are generally used to assign permissions to resources within their own domain.

Example:

```text
CORP\FileServer_Readers
```

### 4.2 Global Groups

Global groups commonly organize users and groups from the same domain.

Example:

```text
CORP\Finance_Users
```

### 4.3 Universal Groups

Universal groups can contain accounts from multiple domains within a forest and are commonly used for cross-domain access organization.

Example:

```text
CORP\Enterprise_Application_Users
```

### Group Scope Comparison

| Group Scope | Typical Usage |
|---|---|
| Domain Local | Assign permissions to resources in the group's domain |
| Global | Organize users and groups from the same domain |
| Universal | Organize access across multiple domains in a forest |

Group scope determines where a group can be used and what types of members it can contain.

---

## 5. NetExec Group Enumeration

NetExec provides SMB-related enumeration functionality.

Check the options supported by your installed version:

```bash
nxc smb --help
```

The `--groups` option is used to enumerate group information.

### Basic Syntax

```bash
nxc smb <target> -u <username> -p '<password>' --groups
```

### Domain Group Enumeration

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

### Local Authentication Context

```bash
nxc smb <authorized_target> \
--local-auth \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

The actual information returned depends on the target, authentication context, privileges, and NetExec version.

**Important:** Local authentication specifies the account context. It does not guarantee that every local group can be enumerated through the same command.

---

## 6. Understanding Group Enumeration Results

An illustrative group inventory might contain:

```text
Administrators
Users
Guests
Remote Desktop Users
Backup Operators
Event Log Readers
```

A domain environment might expose groups such as:

```text
Domain Admins
Domain Users
Domain Computers
Domain Guests
Enterprise Admins
Schema Admins
```

These are example names, not guaranteed output.

### Group Classification

| Group | Classification | Security Importance |
|---|---|---|
| Administrators | Local privileged group | High |
| Users | Standard local group | Normal |
| Guests | Guest access group | Context-dependent |
| Remote Desktop Users | Remote access group | Elevated access concern |
| Backup Operators | Backup-related privileged group | High |
| Event Log Readers | Monitoring-related group | Context-dependent |
| Domain Admins | Domain privileged group | Critical |
| Enterprise Admins | Forest privileged group | Critical |
| Schema Admins | Schema administration group | Critical |

### Questions to Ask

- Is the group local or domain-based?
- What permissions does it provide?
- Which accounts belong to it?
- Is the membership expected?
- Is the group required for the account's job?
- Does the group grant administrative access?

---

## 7. Important Windows Groups

### 7.1 Administrators

The local Administrators group grants extensive administrative privileges on the associated computer.

Membership should be limited to authorized administrators and approved management identities.

### 7.2 Remote Desktop Users

This group is commonly associated with Remote Desktop access.

Membership can allow users to connect remotely, subject to other system and policy requirements.

### 7.3 Remote Management Users

This group is associated with remote management permissions on Windows systems.

Its exact effective access depends on the remote management configuration and authorization policies.

### 7.4 Backup Operators

Backup Operators is a privileged local group associated with backup and restore operations.

Membership deserves careful review because backup-related privileges can have significant security implications.

### 7.5 Event Log Readers

This group is associated with permissions to read event logs.

Event logs may contain useful operational and security information, so membership should follow organizational requirements.

---

## 8. Important Active Directory Groups

Some Active Directory groups provide powerful privileges.

### Domain Admins

Domain Admins is a highly privileged domain group.

Membership generally provides extensive administrative control over the domain.

### Enterprise Admins

Enterprise Admins is associated with forest-wide administration.

It should be restricted to a very small number of authorized identities.

### Schema Admins

Schema Admins can perform Active Directory schema modifications.

Schema changes can affect the directory infrastructure, so membership should be tightly controlled.

### Group Policy Creator Owners

This group is associated with creating and managing Group Policy Objects.

Group Policy can influence security settings and system configuration across many domain-joined machines.

### Privileged Group Reference

| Group | Scope | Typical Privilege |
|---|---|---|
| Domain Admins | Domain | Domain administration |
| Enterprise Admins | Forest | Forest administration |
| Schema Admins | Forest | Schema modification |
| Domain Users | Domain | Standard domain membership |
| Domain Computers | Domain | Computer account membership |
| Group Policy Creator Owners | Domain | Group Policy creation and ownership |

---

## 9. Group Membership Analysis

Identifying groups is only one part of the assessment.

You also need to understand which users and computers belong to those groups.

### Example Membership Structure

```text
CORP\Domain Admins
    |
    +-- administrator
    +-- admin01

CORP\Finance_Users
    |
    +-- alice
    +-- bob

CORP\IT_Support
    |
    +-- helpdesk01
    +-- helpdesk02
```

This is illustrative data.

### Why Membership Matters

A user may have elevated permissions through:

- Direct group membership.
- Nested group membership.
- Local group membership.
- Domain group membership.
- Privileged groups assigned through organizational roles.

### Membership Review Table

| User | Group | Expected Membership | Observation |
|---|---|---|---|
| administrator | Domain Admins | Yes | |
| alice | Finance_Users | Yes | |
| bob | IT_Support | No | |
| helpdesk01 | Remote Desktop Users | Depends | |

Do not assume that a user is privileged simply because its name contains `admin`.

Verify actual group membership and effective permissions.

---

## 10. RID Reference for Important Groups

Windows security groups have associated security identifiers.

For domain groups, the final SID component is often a well-known RID.

| RID | Common Domain Group |
|---:|---|
| 512 | Domain Admins |
| 513 | Domain Users |
| 514 | Domain Guests |
| 515 | Domain Computers |
| 516 | Domain Controllers |
| 517 | Cert Publishers |
| 518 | Schema Admins |
| 519 | Enterprise Admins |
| 520 | Group Policy Creator Owners |

Example:

```text
S-1-5-21-111111111-222222222-333333333-512
```

In this illustrative SID, `512` corresponds to the Domain Admins group.

### Important Distinction

A RID identifies a security principal within its SID namespace.

It does not independently prove that the principal has a particular effective permission on every resource.

Always evaluate the security context.

---

## 11. Practical Exercises

All exercises must use your isolated lab environment.

### Exercise 01 — Basic Group Enumeration

**Objective:** Enumerate group information from an authorized Windows target.

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

Record:

- Returned group names
- Available descriptions
- Domain context
- Any enumeration limitations

### Exercise 02 — Identify Privileged Groups

**Objective:** Identify important privileged groups in the returned inventory.

Look for groups such as:

```text
Administrators
Domain Admins
Enterprise Admins
Schema Admins
Backup Operators
Remote Desktop Users
```

Classify each group by scope and privilege level.

### Exercise 03 — Local vs Domain Groups

**Objective:** Understand the difference between local and domain groups.

Create a comparison:

| Group | Local / Domain | Scope | Purpose |
|---|---|---|---|
| Administrators | | | |
| Users | | | |
| Domain Admins | | | |
| Domain Users | | | |
| Remote Desktop Users | | | |

### Exercise 04 — RID and Group Analysis

**Objective:** Connect well-known RIDs with group identities.

Use the RID reference in this lab to identify:

- Domain Admins
- Domain Users
- Domain Computers
- Schema Admins
- Enterprise Admins

Explain why RID identification alone does not establish effective access.

### Exercise 05 — Build a Group Inventory

**Objective:** Create a structured group inventory.

| Group Name | Scope | Privilege Level | Purpose | Notes |
|---|---|---|---|---|
| | | | | |

### Exercise 06 — Privilege Review

**Objective:** Review group assignments against the intended lab configuration.

Answer:

1. Are privileged groups restricted?
2. Are standard users members of administrative groups?
3. Are service accounts assigned unnecessary privileges?
4. Are remote access groups appropriately controlled?
5. Are there unexpected group memberships?

Do not change group membership during this exercise.

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| No groups returned | Enumeration restrictions | Verify permissions |
| Authentication failed | Incorrect credentials | Check account and domain context |
| Local groups unavailable | Unsupported method or insufficient access | Review installed options |
| Domain groups missing | Incorrect domain context | Verify domain configuration |
| Incomplete membership data | Enumeration method limitation | Record the limitation |
| Unexpected groups | Local and domain groups mixed | Classify group scope |
| Option not recognized | Version-specific syntax | Run `nxc smb --help` |

### Diagnostic Sequence

```text
1. Verify SMB connectivity.
2. Verify authentication.
3. Confirm local or domain context.
4. Check supported group enumeration options.
5. Execute the authorized enumeration.
6. Classify returned groups.
7. Review privileged groups.
8. Document limitations.
```

---

## 13. Security Recommendations

| Observation | Recommended Action |
|---|---|
| Excessive Domain Admin membership | Restrict privileged membership |
| Unnecessary local Administrators membership | Apply least privilege |
| Excessive Remote Desktop access | Restrict remote access groups |
| Unnecessary Backup Operators membership | Review backup-related privileges |
| Unmanaged service account privileges | Apply dedicated service permissions |
| Unused privileged groups | Review and remove unnecessary assignments |
| Poor group documentation | Maintain an access-control inventory |
| Unreviewed nested groups | Periodically review effective membership |

### Best Practices

1. Apply least privilege.
2. Keep privileged groups small.
3. Review group membership regularly.
4. Use dedicated administrative identities.
5. Avoid unnecessary nested group structures.
6. Separate standard and privileged accounts.
7. Monitor changes to privileged groups.
8. Document why each privileged membership exists.

---

## 14. Reporting Template

```markdown
# Group Enumeration Assessment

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

## Group Inventory

| Group | Scope | Privilege Level | Purpose |
|---|---|---|---|
| | | | |

## Privileged Groups

- Administrators:
- Domain Admins:
- Enterprise Admins:
- Schema Admins:
- Backup Operators:
- Other:

## Membership Analysis

| User | Group | Expected Membership | Observation |
|---|---|---|---|
| | | | |

## Findings

### Finding 01

- Group:
- Observation:
- Security Impact:
- Evidence:
- Recommendation:

## Limitations

Document unavailable information or access restrictions.

## Conclusion

Summarize the group-related security observations.
```

---

## 15. Quick Reference

| Task | Command |
|---|---|
| SMB help | `nxc smb --help` |
| Domain group enumeration | `nxc smb <target> -d <domain> -u <user> -p '<pass>' --groups` |
| Local authentication context | `nxc smb <target> --local-auth -u <user> -p '<pass>'` |
| Basic SMB connection | `nxc smb <target>` |

### Important Group Reference

| Group | Purpose |
|---|---|
| Administrators | Local administration |
| Users | Standard local access |
| Guests | Guest-related access |
| Remote Desktop Users | Remote Desktop access |
| Remote Management Users | Remote management access |
| Backup Operators | Backup and restore privileges |
| Event Log Readers | Event log reading |
| Domain Admins | Domain administration |
| Enterprise Admins | Forest administration |
| Schema Admins | Schema administration |
| Domain Users | Standard domain users |
| Domain Computers | Domain computer accounts |

---

## 16. Lab Completion Checklist

```text
[ ] Understand Windows group fundamentals.
[ ] Understand local groups.
[ ] Understand domain groups.
[ ] Understand group scopes.
[ ] Understand Domain Local groups.
[ ] Understand Global groups.
[ ] Understand Universal groups.
[ ] Perform authorized group enumeration.
[ ] Identify important privileged groups.
[ ] Understand group membership.
[ ] Understand well-known group RIDs.
[ ] Distinguish local and domain groups.
[ ] Evaluate excessive group assignments.
[ ] Build a group inventory.
[ ] Document security observations.
[ ] Complete the knowledge check.
```

### Final Lab Report

| Field | Value |
|---|---|
| Lab | 09 — Group Enumeration |
| Target | |
| Domain | |
| Authentication Context | |
| Total Groups | |
| Local Groups | |
| Domain Groups | |
| Privileged Groups | |
| Unexpected Memberships | |
| Security Observations | |
| Limitations | |

---

## 17. Knowledge Check

Answer these questions before continuing.

1. What is a Windows security group?
2. What is the difference between local and domain groups?
3. What is a Domain Local group?
4. What is a Global group?
5. What is a Universal group?
6. What does the Administrators group provide?
7. What is the purpose of Domain Admins?
8. What is the purpose of Enterprise Admins?
9. Why is Schema Admins membership sensitive?
10. What is the purpose of Remote Desktop Users?
11. How can group membership affect resource access?
12. What is a nested group?
13. Why is least privilege important?
14. Why should group membership be reviewed regularly?

---

## 18. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Wiki — SMB Protocol](https://www.netexec.wiki/smb-protocol)
- [Microsoft Learn — Security Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Microsoft Learn — Active Directory Security Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Microsoft Learn — Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)

---

**Lab 09 Complete — Group Enumeration**

**Next Lab:** `10_Domain_Enumeration.md`

The next lab focuses on Active Directory domain discovery, domain information, domain controllers, and the relationship between Windows systems and their domain infrastructure.