# 46. Group Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** Windows Group Enumeration  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocols:** LDAP and SMB  
**Environment:** Authorized Windows Active Directory Lab

---

## 1. Overview

Windows groups are collections of user and computer accounts that can share permissions and access rights.

In Active Directory environments, group membership is an important part of understanding the security structure of an organization.

For example, a user who belongs to a privileged administrative group may have significantly more access than an ordinary domain user.

NetExec provides different enumeration capabilities for domain groups and local Windows groups.

An important version-related distinction:

- **Domain groups:** Enumerated through the LDAP protocol.
- **Local groups:** Enumerated through the SMB protocol.

The older SMB domain-group enumeration option has been moved to LDAP.

This lesson covers:

- Domain group enumeration.
- Local group enumeration.
- Group membership.
- Built-in Windows groups.
- Administrative group concepts.
- Interpreting enumeration results.
- Documenting group-related security findings.

All exercises must be performed in an authorized lab.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain Windows security groups.
2. Distinguish domain groups from local groups.
3. Enumerate domain groups using LDAP.
4. Enumerate local groups using SMB.
5. Query members of a specific domain group.
6. Understand well-known Windows groups.
7. Interpret group membership information.
8. Identify potentially sensitive group memberships.
9. Document group enumeration results.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Domain Controller | Authorized Windows Server |
| Domain | Isolated Active Directory domain |
| Target workstation | Authorized Windows VM |
| LDAP | Available on the Domain Controller |
| SMB | Available on the target |
| Account | Approved lab account |

### 3.2 Example Configuration

```text
Domain Controller:
IP: 192.168.56.10
Hostname: DC01
Domain: LAB.LOCAL

Windows Workstation:
IP: 192.168.56.20
Hostname: WINLAB01

Lab Account:
Username: labuser
Domain: LAB.LOCAL
```

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<domain_controller>` | Authorized Domain Controller IP |
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Domain name |
| `<group_name>` | Domain group name |

### 3.4 Verify NetExec

```bash
nxc --version
```

Check LDAP options:

```bash
nxc ldap --help
```

Check SMB options:

```bash
nxc smb --help
```

---

## 4. Core Concepts

### 4.1 What Is a Windows Security Group?

A security group is a collection of security principals that can be assigned permissions.

Instead of assigning permissions individually to every user, administrators can assign permissions to a group.

Example:

```text
Shared Folder
     |
     v
Domain Users Group
     |
     +-- alice
     |
     +-- bob
     |
     +-- charlie
```

If a resource grants access to the group, its members may inherit that access, subject to other security controls.

### 4.2 Domain Groups

Domain groups are managed through Active Directory.

Example:

```text
LAB.LOCAL
    |
    +-- Domain Admins
    |
    +-- Domain Users
    |
    +-- Domain Computers
    |
    +-- IT Department
    |
    +-- Finance Department
```

Domain groups can be used to organize accounts and assign permissions across the domain.

### 4.3 Local Groups

Local groups exist on an individual Windows computer.

Example:

```text
WINLAB01
    |
    +-- Administrators
    |
    +-- Users
    |
    +-- Guests
    |
    +-- Remote Desktop Users
```

Local groups control access to resources and functions on that computer.

A domain user can also be a member of a local group.

For example:

```text
WINLAB01\Administrators
    |
    +-- LAB.LOCAL\ITAdmin
    |
    +-- WINLAB01\Administrator
```

This is an important distinction: a domain account can receive local administrative privileges on an individual workstation through local group membership.

### 4.4 Domain Groups vs. Local Groups

| Feature | Domain Groups | Local Groups |
|---|---|---|
| Managed by | Active Directory | Individual Windows computer |
| Scope | Domain or directory | Local computer |
| Enumeration protocol in this lesson | LDAP | SMB |
| Example | Domain Admins | Administrators |
| Membership | Domain security principals | Local and permitted domain principals |

---

## 5. Understanding Group Types

Active Directory supports different group scopes.

### 5.1 Domain Local Groups

Domain Local groups are primarily used to assign permissions to resources within their domain.

Example:

```text
LAB.LOCAL\FileServer_Readers
```

A domain local group might be assigned read permissions to a file server directory.

### 5.2 Global Groups

Global groups are commonly used to organize users according to their roles or departments.

Example:

```text
LAB.LOCAL\IT_Employees
```

Users from the same domain can be organized into a global group.

### 5.3 Universal Groups

Universal groups can be used across multiple domains within an Active Directory forest.

Example:

```text
CORP\Enterprise_Application_Users
```

They are useful in multi-domain environments.

### 5.4 Group Scope Comparison

| Group Scope | Typical Purpose |
|---|---|
| Global | Organize users from a domain |
| Domain Local | Assign permissions to domain resources |
| Universal | Organize access across a forest |

The exact membership and nesting rules depend on Active Directory group-scope rules.

---

## 6. Practical Exercise 1 — Enumerate Domain Groups

Domain groups are enumerated through LDAP in current NetExec documentation.

Use:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups
```

Example:

```bash
nxc ldap 192.168.56.10 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL \
  --groups
```

### What Does the Command Do?

| Component | Purpose |
|---|---|
| `ldap` | Selects LDAP protocol |
| `<domain_controller>` | Specifies the Domain Controller |
| `-u` | Specifies the username |
| `-p` | Specifies the password |
| `-d` | Specifies the domain |
| `--groups` | Enumerates domain groups |

### Illustrative Output

```text
Group                                   Members   Description
-----                                   -------   -----------
Domain Admins                           2         Designated administrators
Domain Users                            25        Standard domain users
Domain Computers                        12        Domain computer accounts
IT_Employees                            5         IT department
Finance_Employees                       4         Finance department
```

This output is illustrative. Actual output depends on the Active Directory environment and account permissions.

### Record Your Findings

| Field | Result |
|---|---|
| Domain | |
| Domain Controller | |
| Total groups returned | |
| Administrative groups identified | |
| Custom groups identified | |

---

## 7. Practical Exercise 2 — Query a Specific Domain Group

NetExec supports querying the members of a specific domain group.

For example, query a lab group:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups "<group_name>"
```

Example:

```bash
nxc ldap 192.168.56.10 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL \
  --groups "IT_Employees"
```

This operation identifies members of the specified group.

### Example Output

```text
Enumerating members of IT_Employees

alice
bob
charlie
```

The actual results depend on the group membership configured in your lab.

### Why Is This Useful?

It allows an assessor to understand:

- Which accounts belong to a group.
- Whether privileged groups contain unexpected members.
- Whether organizational groups are configured appropriately.
- Whether access assignments match the intended structure.

Do not assume that a group name alone proves its effective privileges.

---

## 8. Practical Exercise 3 — Enumerate Local Groups

Local groups are enumerated through SMB.

Use:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-group
```

Example:

```bash
nxc smb 192.168.56.20 \
  -u labuser \
  -p '<lab_password>' \
  --local-group
```

### What Does `--local-group` Do?

It requests local group enumeration on the remote Windows target.

The result may include:

- Local group names.
- Relative Identifiers.
- Group information.
- Additional membership information when requested.

### Illustrative Output

```text
Enumerating local groups

500 - Administrators
501 - Guests
513 - Users
1001 - Remote Desktop Users
1002 - Remote Management Users
```

The exact output and identifiers depend on the target operating system and configuration.

### Important

Local group enumeration is different from domain group enumeration.

Use the correct protocol:

```text
Domain Groups  -> nxc ldap --groups
Local Groups   -> nxc smb --local-group
```

---

## 9. Practical Exercise 4 — Examine Local Group Membership

Understanding which users belong to local groups is important for identifying local privilege assignments.

NetExec's SMB local group functionality supports querying local group membership.

Inspect the available options:

```bash
nxc smb --help
```

The local group functionality accepts a group name for membership enumeration in supported versions.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-group "Administrators"
```

Use this only against your approved lab workstation.

### Illustrative Output

```text
Local Group: Administrators

Members:
- WINLAB01\Administrator
- LAB\ITAdmin
```

This example demonstrates a domain account included in a local Administrators group.

### Why Is This Important?

A domain user does not need to belong to Domain Admins to have administrative privileges on a particular workstation.

Local group membership can grant substantial access to that computer.

Therefore, privilege assessment should consider both:

- Domain group membership.
- Local group membership.

---

## 10. Understanding Important Windows Groups

The following groups are useful to recognize during an assessment.

### 10.1 Domain Groups

| Group | General Purpose |
|---|---|
| Domain Admins | Administrative privileges within the domain |
| Domain Users | Standard domain user group |
| Domain Computers | Domain computer accounts |
| Domain Controllers | Domain controller computer accounts |
| Enterprise Admins | Forest-level administrative group |
| Schema Admins | Active Directory schema administration |

### 10.2 Local Groups

| Group | General Purpose |
|---|---|
| Administrators | Local administrative access |
| Users | Standard local user access |
| Guests | Restricted guest access |
| Remote Desktop Users | Permission to use Remote Desktop, subject to other policies |
| Remote Management Users | Remote management access under applicable configuration |
| Backup Operators | Backup and restore-related privileges |

Group membership does not guarantee that every expected operation will succeed.

Effective access also depends on user rights, security policies, service configuration, and other controls.

---

## 11. Nested Groups

Groups can contain other groups.

This is known as group nesting.

Example:

```text
Domain Admins
     |
     +-- IT_Administrators
              |
              +-- alice
              |
              +-- bob
```

In this example, the group structure is nested.

A direct membership query and an effective authorization evaluation are not necessarily equivalent.

When assessing privileges, distinguish between:

- Direct group membership.
- Nested group membership.
- Effective permissions.
- Actual authorization on a resource.

Do not assume that a simple group listing fully resolves every nested membership relationship.

---

## 12. Common Errors and Troubleshooting

### 12.1 LDAP Connection Failure

Possible causes:

- Domain Controller unavailable.
- LDAP port inaccessible.
- Incorrect target.
- DNS resolution problems.
- Firewall restrictions.

Check the LDAP service:

```bash
nc -zv <domain_controller> 389
```

For LDAP over TLS, the commonly used port is 636.

### 12.2 LDAP Authentication Failure

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain context.
- Account restrictions.
- Authentication policy.

Verify the approved account through the lab administrator.

Do not repeatedly retry credentials.

### 12.3 Group Not Found

Example:

```text
Group 'IT_Employees' not found
```

Possible explanations:

- Incorrect group name.
- Wrong domain.
- Group does not exist.
- Incorrect spelling or capitalization.
- The account cannot query the expected directory data.

Verify the group using the full domain group listing.

### 12.4 SMB Local Group Enumeration Failure

Possible causes:

- Target unavailable.
- SMB service unavailable.
- Insufficient permissions.
- SAMR access restrictions.
- RPC connectivity problems.

Check:

```bash
nxc smb <authorized_target>
```

Then review the error output and account permissions.

Do not attempt to bypass the target's security controls.

---

## 13. Security Assessment Considerations

Group enumeration is useful because group membership can reveal how access is assigned.

However, a group name alone does not establish a vulnerability.

Consider the following questions:

1. Does the group contain the expected members?
2. Are administrative groups restricted?
3. Are local administrators controlled appropriately?
4. Are unnecessary users included in privileged groups?
5. Are nested groups understood?
6. Do group permissions match organizational responsibilities?

### Example Finding

```text
Finding:
Unexpected Domain User in Local Administrators

Target:
WINLAB01

Group:
WINLAB01\Administrators

Observation:
The domain account LAB\ITAdmin is a member of
the local Administrators group.

Impact:
The account may have administrative capabilities
on the workstation.

Recommendation:
Review the account's operational requirements
and remove unnecessary local administrative
membership through the approved administration
process.
```

This is an example finding, not a claim about your actual lab.

---

## 14. Practical Exercises

Complete these exercises in your authorized lab.

### Exercise 1 — Domain Group Enumeration

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups
```

Record the returned group names and descriptions.

### Exercise 2 — Specific Group Membership

Choose an instructor-provided group:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups "<group_name>"
```

Record its returned members.

### Exercise 3 — Local Group Enumeration

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-group
```

Record the local groups.

### Exercise 4 — Local Administrators

Inspect the membership of the local Administrators group using the supported local-group query syntax.

Record:

- Group name.
- Returned members.
- Local or domain identity.
- Any unexpected membership.

### Exercise 5 — Domain vs. Local Comparison

Prepare a comparison:

| Category | Domain Group | Local Group |
|---|---|---|
| Example | Domain Admins | Administrators |
| Authority | Active Directory | Local computer |
| Enumeration | LDAP | SMB |
| Scope | Domain | Individual computer |

Explain why a domain account can be a local administrator without belonging to Domain Admins.

### Exercise 6 — Assessment Report

Prepare a report containing:

- Domain information.
- Domain groups.
- Local groups.
- Selected group memberships.
- Potential privilege concerns.
- Recommended administrative actions.

Do not publish complete account inventories or unnecessary personal information.

---

## 15. Knowledge Check

**Question 1**

Which NetExec protocol is used for domain group enumeration in the current documented workflow?

A. SMB  
B. LDAP  
C. SSH  
D. RDP

**Question 2**

Which option enumerates domain groups?

A. `--shares`  
B. `--users`  
C. `--groups`  
D. `--local-group`

**Question 3**

Which option enumerates local Windows groups through SMB?

A. `--local-group`  
B. `--domain-group`  
C. `--shares`  
D. `--sessions`

**Question 4**

Can a domain user be a member of a local Administrators group?

A. Yes.  
B. No.

**Question 5**

What is group nesting?

A. Creating a network share.  
B. Adding one group as a member of another group.  
C. Disabling an account.  
D. Changing an SID.

**Question 6**

Does membership in a group automatically prove that every expected administrative operation will succeed?

A. Yes.  
B. No.

**Question 7**

Why should local group membership be examined separately from domain group membership?

A. They represent different security scopes.  
B. They are always identical.  
C. Local groups do not contain users.  
D. Domain groups are not security principals.

---

## 16. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Domain groups are enumerated through LDAP. |
| 2 | C | `--groups` enumerates domain groups through LDAP. |
| 3 | A | `--local-group` enumerates local Windows groups through SMB. |
| 4 | A | Domain users can be included in local groups. |
| 5 | B | Group nesting means a group is a member of another group. |
| 6 | B | Effective access depends on additional security controls. |
| 7 | A | Domain and local groups have different authorities and scopes. |

---

## 17. Key Takeaways

1. Windows groups organize security principals.
2. Domain groups are managed through Active Directory.
3. Local groups are managed by individual Windows computers.
4. NetExec uses LDAP for domain group enumeration.
5. NetExec uses SMB for local group enumeration.
6. `nxc ldap --groups` enumerates domain groups.
7. `nxc ldap --groups "<group_name>"` queries a specific group's members.
8. `nxc smb --local-group` enumerates local groups.
9. Domain accounts can belong to local Windows groups.
10. Group nesting affects the broader authorization structure.
11. Group membership does not automatically prove effective access.
12. Privileged group membership should be reviewed and documented carefully.

---

## 18. Next Lesson

**Lesson 47 — LDAP Enumeration Lab**

In the next lesson, we will examine LDAP enumeration more broadly.

Topics will include:

- LDAP connection and authentication.
- Active Directory directory structure.
- Domain information.
- User and group queries.
- LDAP search filters.
- Distinguished Names.
- Understanding directory attributes.
- Interpreting LDAP enumeration results.

---

## 19. References

1. NetExec Official Wiki — Enumerate Domain Groups  
   https://www.netexec.wiki/ldap-protocol/enumerate-group-members

2. NetExec Official Wiki — Enumerate Local Groups  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-local-groups

3. NetExec Official Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

4. NetExec Official Wiki — LDAP Enumeration  
   https://www.netexec.wiki/ldap-protocol/enumeration

5. NetExec Source Code — LDAP Protocol  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

6. Microsoft Learn — Security Groups  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups

---

**NetExec Master Academy**  
*Understand the Groups. Analyze the Privileges. Assess Responsibly.*