# Lesson 30 — User and Group Enumeration

## 1. Overview

User and group enumeration is an important stage of Windows and Active Directory security assessments.

Before evaluating permissions, access paths, or domain security, an assessor needs to understand:

- Which user accounts exist?
- Which accounts belong to the local machine?
- Which accounts belong to the Active Directory domain?
- Which local groups exist on a Windows system?
- Which domain groups exist?
- What information can be obtained with the current authentication context?

NetExec provides several enumeration capabilities through its SMB and LDAP protocols.

This lesson focuses on understanding the distinction between local and domain accounts, using NetExec to enumerate users and groups, and interpreting the information returned by these operations.

> **Important:** Perform all practical exercises only against systems you own or are explicitly authorized to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the difference between local and domain user accounts.
2. Understand local groups and domain groups.
3. Enumerate domain users through NetExec SMB.
4. Enumerate local groups on a remote Windows system.
5. Understand why domain group enumeration uses LDAP.
6. Explain the purpose of RID enumeration.
7. Understand authentication requirements and enumeration limitations.
8. Interpret enumeration results and document findings.

---

## 3. Understanding Windows User Accounts

Windows environments can contain different types of user accounts.

### 3.1 Local User Accounts

A local user account exists only on a specific Windows computer.

For example:

```text
WORKSTATION01
├── Administrator
├── Guest
├── developer
└── support
```

These accounts are managed by the local Windows Security Accounts Manager (SAM).

A local account on one computer does not automatically exist on another computer.

For example:

```text
WORKSTATION01\developer
SERVER01\developer
```

These may be two completely different accounts, even though they have the same username.

### 3.2 Domain User Accounts

A domain user account belongs to an Active Directory domain.

For example:

```text
CORP.LOCAL
├── Administrator
├── alice
├── bob
├── charlie
└── service_account
```

Domain accounts are centrally managed through Active Directory.

A domain user can authenticate to multiple domain-joined systems, depending on the account configuration and access permissions.

Example account notation:

```text
CORP\alice
alice@corp.local
```

Both can represent the same domain identity.

### 3.3 Local vs Domain Accounts

| Feature | Local Account | Domain Account |
|---|---|---|
| Managed by | Local computer | Active Directory |
| Account database | Local SAM | Active Directory |
| Scope | One computer | Domain |
| Central management | No | Yes |
| Example | `WORKSTATION01\alice` | `CORP\alice` |

Understanding this distinction is essential when interpreting NetExec results.

---

## 4. Understanding Windows Groups

Groups allow administrators to assign permissions to multiple accounts collectively.

Instead of assigning permissions individually, administrators can add users to groups and assign permissions to those groups.

### 4.1 Local Groups

Local groups exist on an individual Windows computer.

Examples include:

- Administrators
- Users
- Guests
- Remote Desktop Users
- Remote Management Users

A local group can contain local accounts and, in domain environments, domain accounts.

For example:

```text
WORKSTATION01
└── Administrators
    ├── WORKSTATION01\Administrator
    └── CORP\IT_Admin
```

Membership in a local group can affect what an account is permitted to do on that specific computer.

### 4.2 Domain Groups

Domain groups are managed through Active Directory.

Examples include:

- Domain Admins
- Domain Users
- Domain Computers
- Enterprise Admins
- Account Operators

Domain groups can be used to organize users and assign permissions across domain resources.

For example:

```text
CORP.LOCAL
├── Domain Admins
│   ├── alice
│   └── administrator
│
├── IT Department
│   ├── bob
│   └── charlie
│
└── Helpdesk
    ├── support01
    └── support02
```

### 4.3 Security Groups and Distribution Groups

Active Directory supports different group types.

**Security Groups**

Security groups can be used to assign permissions to resources.

**Distribution Groups**

Distribution groups are primarily used for email distribution and are not used to assign Windows access permissions in the same way as security groups.

Group type and scope are separate concepts. Active Directory also defines group scopes such as Domain Local, Global, and Universal.

---

## 5. Enumerating Domain Users with NetExec SMB

NetExec provides the `--users` option for domain user enumeration through SMB.

### 5.1 Basic Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_user -p '<lab_password>' --users
```

The target above is a documentation-only example address. Replace it with an authorized lab target.

### 5.2 What Does `--users` Do?

The `--users` option requests domain user information through the SMB enumeration workflow.

Depending on the target configuration and permissions, returned information may include:

- Username
- Relative Identifier (RID)
- Account description
- Account-related metadata

The exact output depends on the Windows environment and the information exposed to the authenticated session.

### 5.3 Null Session Enumeration

A null session is an SMB connection attempt without supplying a normal username and password.

Example:

```bash
nxc smb <authorized_target> -u '' -p '' --users
```

This does not mean that every Windows system allows anonymous enumeration.

Whether the request succeeds depends on the target's configuration and security restrictions.

A null session is different from guest authentication:

- **Null session:** An anonymous connection attempt.
- **Guest authentication:** A connection associated with the Guest account or guest access behavior.

Do not assume that a successful SMB connection automatically provides access to user enumeration.

---

## 6. Enumerating Local Groups

NetExec supports local group enumeration through SMB.

### 6.1 Basic Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-group
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --local-group
```

The `--local-group` option requests local group information from the remote Windows system.

### 6.2 Understanding the Results

The output may contain local group names and their associated information.

For example, a Windows computer might contain:

```text
Administrators
Users
Guests
Remote Desktop Users
Remote Management Users
```

The exact information returned depends on the target and the privileges of the authenticated account.

### 6.3 Why Local Group Enumeration Matters

Local groups can reveal how access is organized on an individual computer.

For example:

```text
SERVER01
└── Remote Desktop Users
    ├── CORP\support01
    └── CORP\support02
```

This information can help an authorized assessor understand which accounts have been granted specific local access.

Remember:

**Being a member of a group does not automatically mean that every expected permission is available.**

Effective access can also depend on:

- User rights assignments
- Local security policies
- Group Policy
- Resource-specific permissions
- Deny permissions
- Other Windows security controls

---

## 7. Enumerating Domain Groups with LDAP

An important NetExec implementation detail:

**Domain group enumeration has moved from the SMB protocol to the LDAP protocol.**

The current NetExec documentation explicitly directs users to LDAP for domain group enumeration.

### 7.1 Enumerating All Domain Groups

Basic syntax:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Example:

```bash
nxc ldap dc01.corp.local -u lab_user -p '<lab_password>' --groups
```

### 7.2 Enumerating Members of a Specific Group

You can request information about a specific domain group:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups "Domain Admins"
```

Example:

```bash
nxc ldap dc01.corp.local -u lab_user -p '<lab_password>' --groups "Domain Admins"
```

This is useful when examining the membership of important domain groups.

### 7.3 SMB vs LDAP Group Enumeration

| Operation | Protocol | Option |
|---|---|---|
| Domain user enumeration | SMB | `--users` |
| Local group enumeration | SMB | `--local-group` |
| Domain group enumeration | LDAP | `--groups` |
| Specific domain group members | LDAP | `--groups "Group Name"` |

Do not confuse the two protocols.

SMB provides access to Windows network services and related enumeration capabilities. LDAP is designed to query directory information stored in Active Directory.

---

## 8. Understanding RID Enumeration

### 8.1 What Is a RID?

RID stands for Relative Identifier.

Windows uses Security Identifiers (SIDs) to identify security principals.

A domain SID can be followed by a RID to identify an individual account or group.

Conceptually:

```text
S-1-5-21-<domain-identifier>-<RID>
```

The RID identifies an object within the relevant security authority.

For example, a domain SID and a user RID together form that user's SID.

### 8.2 Why Is RID Important?

RID information can help an assessor understand the identities discovered during enumeration.

It can also help distinguish objects with similar names and provide additional context about accounts.

However, a RID does not reveal the account's password, permissions, or current activity by itself.

### 8.3 RID Enumeration in NetExec

NetExec documents RID-based user enumeration through SMB.

The option is:

```bash
--rid-brute
```

For an authorized lab:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --rid-brute
```

RID enumeration can help identify domain users and groups through their security identifiers.

The results depend on the target's configuration and the permissions available to the connection.

> **Operational note:** RID enumeration may generate many requests. Use a controlled range and appropriate testing limits when working in a production-authorized assessment. Check the installed NetExec help output and current documentation for the supported range controls before using additional arguments.

---

## 9. Authentication and Enumeration Limitations

Enumeration results are strongly influenced by the authentication context.

### 9.1 Authenticated Enumeration

An authenticated connection supplies credentials:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

The account's permissions determine which information can be accessed.

Successful authentication does not guarantee access to every enumeration function.

### 9.2 Anonymous Enumeration

An anonymous attempt can be made with:

```bash
nxc smb <authorized_target> -u '' -p '' --users
```

Anonymous access may be restricted by:

- Windows security policies
- SMB configuration
- Domain Controller settings
- Network security controls
- Restrictions on anonymous SAM or directory enumeration

### 9.3 Local Authentication

If the supplied account belongs to the target computer rather than the domain, use the local authentication option:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth --local-group
```

This tells NetExec to treat the supplied credentials as local account credentials.

Do not use `--local-auth` merely because the target is a workstation. Choose the authentication context that matches the account you are testing.

### 9.4 Common Reasons Enumeration Fails

| Problem | Possible Explanation |
|---|---|
| Authentication failure | Incorrect username or password |
| Access denied | Account lacks the required permissions |
| No user results | Enumeration is restricted or unavailable |
| No group results | Wrong protocol or insufficient access |
| SMB connection failure | Network, firewall, or SMB service issue |
| LDAP connection failure | LDAP service, connectivity, or authentication issue |

A failed enumeration attempt does not prove that the target contains no users or groups.

---

## 10. Practical Enumeration Workflow

A structured workflow helps prevent confusion between account types and protocols.

### Step 1 — Identify the Target

```bash
nxc smb <authorized_target>
```

Review the SMB response and determine whether the host is reachable.

### Step 2 — Test Authenticated Access

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Record whether authentication succeeds.

### Step 3 — Enumerate Domain Users

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

Record the returned usernames and available metadata.

### Step 4 — Enumerate Local Groups

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-group
```

Record the local groups discovered on the target.

### Step 5 — Enumerate Domain Groups

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --groups
```

Use LDAP for domain group enumeration.

### Step 6 — Inspect a Specific Domain Group

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --groups "Domain Admins"
```

Record the membership information returned.

### Step 7 — Document the Results

Organize findings into separate categories:

```text
Enumeration Results
├── Domain Users
├── Local Groups
├── Domain Groups
├── Important Group Memberships
└── Authentication Limitations
```

Keep discovered account information separate from assumptions about what those accounts can access.

---

## 11. Practical Exercises

All exercises must be performed inside your authorized lab.

### Exercise 1 — Domain User Enumeration

Use NetExec to enumerate domain users.

Tasks:

1. Connect to your lab SMB target.
2. Run the `--users` option.
3. Record the usernames returned.
4. Record any available RIDs.
5. Identify any descriptions or additional metadata.

**Expected Result:** A documented list of domain user information exposed by the target.

### Exercise 2 — Local Group Enumeration

Use the `--local-group` option.

Tasks:

1. Authenticate with an authorized lab account.
2. Enumerate local groups.
3. Identify the Administrators group.
4. Record other groups returned.
5. Explain why local groups are different from domain groups.

**Expected Result:** A local group inventory for the target computer.

### Exercise 3 — Domain Group Enumeration

Use LDAP to enumerate domain groups.

Tasks:

1. Connect to the lab Domain Controller using LDAP.
2. Run `--groups`.
3. Record the returned group names.
4. Query the Domain Admins group.
5. Compare the results of the general and specific group queries.

**Expected Result:** A domain group inventory and a focused group membership result.

### Exercise 4 — Authentication Comparison

Compare authenticated and anonymous user enumeration.

Commands:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

```bash
nxc smb <authorized_target> -u '' -p '' --users
```

Tasks:

1. Execute both commands where permitted.
2. Compare the results.
3. Identify which authentication context provides more information.
4. Explain why the results may differ.

**Expected Result:** A short comparison of enumeration access levels.

### Exercise 5 — RID Enumeration

Use the documented RID enumeration option:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --rid-brute
```

Tasks:

1. Execute the command in a controlled lab.
2. Review the returned identities.
3. Identify any users and groups.
4. Explain what the RID represents.
5. Explain why a RID alone does not establish effective permissions.

**Expected Result:** A short report describing the identities discovered through RID enumeration.

---

## 12. Knowledge Check

**Question 1**

Where are local Windows user accounts managed?

A. Active Directory  
B. Local SAM  
C. DNS  
D. DHCP

**Question 2**

Which NetExec option is used for domain user enumeration through SMB?

A. `--groups`  
B. `--local-group`  
C. `--users`  
D. `--shares`

**Question 3**

Which option is used to enumerate local groups through SMB?

A. `--local-group`  
B. `--users`  
C. `--pass-pol`  
D. `--loggedon-users`

**Question 4**

Which protocol should be used for domain group enumeration in the current NetExec documentation?

A. SMB  
B. SSH  
C. RDP  
D. LDAP

**Question 5**

What does RID stand for?

A. Remote Identity Database  
B. Relative Identifier  
C. Registered Internet Domain  
D. Resource Identification Directory

**Question 6**

Does successful authentication guarantee access to all user and group information?

A. Yes  
B. No

**Question 7**

What does `--local-auth` indicate?

A. Use anonymous authentication  
B. Treat supplied credentials as local account credentials  
C. Disable SMB authentication  
D. Authenticate through LDAP

---

## 13. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B — Local SAM |
| 2 | C — `--users` |
| 3 | A — `--local-group` |
| 4 | D — LDAP |
| 5 | B — Relative Identifier |
| 6 | B — No |
| 7 | B — Treat supplied credentials as local account credentials |

---

## 14. Key Takeaways

- Windows systems can contain both local and domain user accounts.
- Local accounts are managed through the local SAM database.
- Domain accounts are managed through Active Directory.
- NetExec uses `--users` for SMB domain user enumeration.
- NetExec uses `--local-group` for local group enumeration.
- Domain group enumeration is handled through LDAP in the current NetExec documentation.
- The LDAP `--groups` option can enumerate domain groups and query a specific group's members.
- RID values help identify security principals.
- Authentication success does not guarantee enumeration access.
- Enumeration results must be interpreted in their authentication and permission context.

---

## 15. Next Lesson

**Lesson 31 — Session Enumeration**

In the next lesson, we will examine how NetExec can discover logged-on users and active Windows sessions, understand the difference between user profiles and interactive sessions, and interpret session-related enumeration results.

---

## 16. References

1. NetExec Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Wiki — Null Session Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-null-sessions

3. NetExec Wiki — Local Group Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-local-groups

4. NetExec Wiki — Domain Group Enumeration  
   https://www.netexec.wiki/ldap-protocol/enumerate-group-members

5. NetExec Wiki — NetExec Documentation  
   https://www.netexec.wiki/

---

**NetExec Master Academy**  
*Advanced Network Enumeration and Security Assessment*

**Part 04 — Advanced Usage**  
**Lesson 30 — User and Group Enumeration**

