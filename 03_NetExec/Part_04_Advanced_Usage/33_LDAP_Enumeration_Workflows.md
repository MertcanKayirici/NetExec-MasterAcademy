# Lesson 33 — LDAP Enumeration Workflows

## 1. Overview

LDAP (Lightweight Directory Access Protocol) is one of the primary protocols used to communicate with directory services such as Microsoft Active Directory.

Active Directory stores information about:

- Users
- Groups
- Computers
- Organizational Units
- Domain Controllers
- Service accounts
- Domain configuration
- Trust relationships

NetExec provides an LDAP protocol implementation that allows authorized assessors to query this directory information.

Instead of relying on individual commands without a plan, this lesson introduces structured LDAP enumeration workflows.

You will learn how to:

- Connect to an LDAP service.
- Enumerate domain users.
- Enumerate active users.
- Enumerate domain groups.
- Inspect group membership.
- Enumerate Organizational Units.
- Enumerate computer accounts.
- Execute custom LDAP queries.
- Organize the results into an assessment report.

> **Important:** All commands and exercises in this lesson are intended for authorized Active Directory environments.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the role of LDAP in Active Directory.
2. Establish an authenticated LDAP connection using NetExec.
3. Enumerate domain users and active users.
4. Enumerate domain groups and their members.
5. Discover Organizational Units.
6. Identify domain computer accounts.
7. Understand LDAP Distinguished Names.
8. Use LDAP filters with the `--query` option.
9. Interpret common Active Directory attributes.
10. Build a structured LDAP enumeration workflow.

---

## 3. Understanding LDAP in Active Directory

LDAP provides a standardized way to access and query directory information.

In Active Directory, directory objects are organized hierarchically.

Example:

```text
CORP.LOCAL
│
├── Domain Controllers
│   └── DC01
│
├── OU=Users
│   ├── alice
│   ├── bob
│   └── charlie
│
├── OU=Groups
│   ├── Domain Admins
│   ├── IT Department
│   └── Helpdesk
│
├── OU=Computers
│   ├── WORKSTATION01
│   └── WORKSTATION02
│
└── OU=Servers
    ├── FILESERVER01
    └── SQLSERVER01
```

This structure represents a simplified Active Directory environment.

### 3.1 LDAP and Active Directory

LDAP allows applications and administrative tools to search directory objects and retrieve their attributes.

For example, a user object may contain:

```text
sAMAccountName: alice
cn: Alice Smith
description: IT Department
memberOf: CN=IT Department,OU=Groups,DC=corp,DC=local
```

Each attribute describes a different property of the directory object.

### 3.2 LDAP Ports

Common LDAP-related ports include:

| Port | Protocol | Description |
|---|---|---|
| 389 | LDAP | Standard LDAP |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog | LDAP Global Catalog |
| 3269 | Global Catalog over TLS | Secure Global Catalog |

The availability of these services depends on the Active Directory configuration.

---

## 4. LDAP Authentication with NetExec

### 4.1 Basic Connection

NetExec uses the `ldap` protocol selector.

Basic syntax:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>'
```

Example:

```bash
nxc ldap dc01.corp.local -u lab_user -p '<lab_password>'
```

### 4.2 Understanding the Command

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `ldap` | Selects LDAP |
| `<authorized_target>` | LDAP server or Domain Controller |
| `-u` | Username |
| `-p` | Password |

### 4.3 Authentication with a Hash

NetExec also supports hash-based authentication.

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -H <NT_HASH>
```

This method uses an NT hash instead of a plaintext password.

Only use authorized test credentials.

### 4.4 Kerberos Authentication

NetExec supports Kerberos authentication.

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' -k
```

Kerberos authentication depends on the appropriate domain and DNS configuration.

### 4.5 Domain Name Resolution

NetExec's LDAP implementation may obtain domain information through an initial SMB connection.

If you want to avoid this initial SMB connection, the documentation provides:

```bash
--no-smb
```

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --no-smb
```

This option changes the domain discovery behavior. It does not disable LDAP.

---

## 5. Enumerating Domain Users

### 5.1 Basic User Enumeration

Use:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

This requests domain user information through LDAP.

### 5.2 Understanding User Attributes

NetExec's LDAP implementation requests attributes including:

| Attribute | Description |
|---|---|
| `sAMAccountName` | Account logon name |
| `description` | Object description |
| `badPwdCount` | Number of unsuccessful password attempts recorded |
| `pwdLastSet` | Time when the password was last set |

These attributes provide useful information about domain accounts.

### 5.3 Exporting Users

NetExec supports exporting enumerated usernames to a file:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users-export users.txt
```

This is useful when the results need to be analyzed separately.

### 5.4 Enumerating Specific Users

You can request specific usernames:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users alice bob
```

The exact number of usernames can vary according to the command-line argument format supported by your installed version.

Use the following command to inspect the available options:

```bash
nxc ldap --help
```

---

## 6. Enumerating Active Users

Not every user account in Active Directory is necessarily enabled.

Disabled accounts may remain in the directory for historical or administrative reasons.

NetExec provides:

```bash
--active-users
```

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --active-users
```

### 6.1 What Does It Do?

The LDAP implementation retrieves user information and filters accounts according to the `userAccountControl` disabled-account flag.

It can also display information such as:

- Username
- Last password set
- Failed password count
- Description

### 6.2 Active vs All Users

| Command | Purpose |
|---|---|
| `--users` | Enumerates domain users |
| `--active-users` | Filters out disabled user accounts |

The distinction is useful when creating an inventory of accounts that may currently be enabled.

However, an enabled account is not automatically an account that is actively being used.

Account activity requires additional investigation.

---

## 7. Enumerating Domain Groups

### 7.1 Basic Group Enumeration

Domain group enumeration is performed through LDAP.

Use:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups
```

### 7.2 Understanding the Results

The LDAP implementation can display:

- Group name
- Number of direct members
- Description

Example:

```text
Group                   Members
--------------------------------
Domain Admins           2
Domain Users            120
IT Department           8
Helpdesk                5
```

This is illustrative output, not an actual scan result.

### 7.3 Enumerating a Specific Group

To inspect the membership of a specific group:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups "Domain Admins"
```

The command queries the specified group and returns its members.

### 7.4 Why Group Enumeration Matters

Group membership helps explain how permissions and responsibilities are organized.

For example:

```text
Domain Admins
├── administrator
└── alice

IT Department
├── bob
├── charlie
└── david
```

Group membership alone does not prove the effective permissions of every member.

Additional access-control information may be necessary.

---

## 8. Enumerating Organizational Units

Organizational Units (OUs) are containers used to organize directory objects.

They are also important for Group Policy application and administrative delegation.

### 8.1 Basic OU Enumeration

Use:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --ous
```

This enumerates Organizational Units in the directory.

### 8.2 Enumerating Users Within an OU

You can specify an OU name:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --ous "IT"
```

The implementation first resolves the OU's Distinguished Name and then searches for user objects within that OU's search scope.

### 8.3 Understanding the Output

Example:

```text
OU                  Distinguished Name
------------------------------------------------
Users               OU=Users,DC=corp,DC=local
Groups              OU=Groups,DC=corp,DC=local
Servers             OU=Servers,DC=corp,DC=local
IT                  OU=IT,DC=corp,DC=local
```

### 8.4 Why OUs Matter

OUs can help identify:

- Department organization
- Administrative boundaries
- Server organization
- User account locations
- Group Policy structure

An OU is not the same as a security group.

An OU is primarily a directory container, while a security group is used to organize security principals and assign permissions.

---

## 9. Enumerating Computer Accounts

Active Directory stores computer accounts as directory objects.

NetExec provides computer enumeration through LDAP.

Basic syntax:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --computers
```

### 9.1 Understanding Computer Accounts

A computer account represents a domain-joined computer.

Examples:

```text
WORKSTATION01$
WORKSTATION02$
FILESERVER01$
SQLSERVER01$
```

The trailing `$` is commonly used in the `sAMAccountName` of computer accounts.

### 9.2 Why Computer Enumeration Matters

Computer enumeration helps build an inventory of the domain environment.

It can reveal:

- Workstations
- Servers
- Domain Controllers
- Naming conventions
- Computer account distribution

A computer account being present in Active Directory does not necessarily mean the associated computer is currently online.

Additional network discovery is required to determine availability.

---

## 10. Understanding LDAP Distinguished Names

A Distinguished Name (DN) identifies an object within an LDAP directory.

Example:

```text
CN=Alice Smith,OU=Users,DC=corp,DC=local
```

This can be broken down into:

| Component | Meaning |
|---|---|
| `CN=Alice Smith` | Common Name |
| `OU=Users` | Organizational Unit |
| `DC=corp` | Domain component |
| `DC=local` | Domain component |

The DN describes the object's position in the directory hierarchy.

### 10.1 Example Directory Structure

```text
DC=corp,DC=local
│
├── OU=Users
│   └── CN=Alice Smith
│
├── OU=Groups
│   └── CN=IT Department
│
└── OU=Computers
    └── CN=WORKSTATION01
```

### 10.2 Why DN Matters

DN values are used to:

- Identify directory objects
- Define LDAP search locations
- Understand directory hierarchy
- Reference users and groups
- Construct custom LDAP queries

---

## 11. Custom LDAP Queries

NetExec provides the `--query` option for performing custom LDAP searches.

This is especially useful when built-in enumeration options do not return the exact attributes you need.

### 11.1 Basic Syntax

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --query "<LDAP_FILTER>" "<ATTRIBUTES>"
```

The query accepts:

1. An LDAP filter.
2. A space-separated list of requested attributes.

The returned values are not parsed into a specialized NetExec table. They are returned as raw LDAP query results.

### 11.2 Query a Specific User

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --query "(sAMAccountName=alice)" "sAMAccountName objectClass pwdLastSet"
```

This searches for an account with the specified `sAMAccountName`.

### 11.3 Query User Objects

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --query "(&(objectCategory=person)(objectClass=user))" "sAMAccountName description"
```

This filter selects directory objects categorized as people and classified as users.

### 11.4 Query Computer Objects

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --query "(objectCategory=computer)" "sAMAccountName dNSHostName operatingSystem"
```

This requests computer-related attributes.

The returned attributes depend on their availability and permissions.

---

## 12. Understanding LDAP Filters

LDAP filters determine which directory objects are returned by a query.

### 12.1 Equality Filter

```text
(sAMAccountName=alice)
```

Matches an object with the specified account name.

### 12.2 AND Filter

```text
(&(objectCategory=person)(objectClass=user))
```

Both conditions must match.

### 12.3 OR Filter

```text
(|(cn=alice)(cn=bob))
```

At least one condition must match.

### 12.4 NOT Filter

```text
(!(objectClass=computer))
```

Excludes objects matching the specified condition.

### 12.5 Presence Filter

```text
(servicePrincipalName=*)
```

Matches objects that have the specified attribute.

### 12.6 Combining Filters

LDAP filters can be combined.

Example:

```text
(&(objectCategory=person)(objectClass=user)(sAMAccountName=alice))
```

This combines three conditions.

### 12.7 Common Filter Operators

| Operator | Meaning |
|---|---|
| `=` | Equality |
| `&` | AND |
| `|` | OR |
| `!` | NOT |
| `*` | Wildcard or attribute presence |

LDAP filters must follow the correct parenthesis structure.

---

## 13. Important Active Directory Attributes

Understanding attributes makes LDAP results easier to interpret.

| Attribute | Description |
|---|---|
| `sAMAccountName` | Account logon name |
| `cn` | Common Name |
| `distinguishedName` | Full directory object path |
| `objectClass` | Object class information |
| `objectCategory` | Object category |
| `description` | Object description |
| `member` | Direct group membership entries |
| `memberOf` | Groups associated with an object |
| `pwdLastSet` | Last password set timestamp |
| `badPwdCount` | Failed password attempt count |
| `userAccountControl` | Account configuration flags |
| `dNSHostName` | DNS hostname associated with a computer |
| `operatingSystem` | Operating system information |
| `servicePrincipalName` | Service Principal Name entries |

Not every object contains every attribute.

An attribute may also be unavailable because of permissions or directory configuration.

---

## 14. Building a Complete LDAP Enumeration Workflow

A structured workflow prevents duplicated work and makes findings easier to organize.

### Step 1 — Establish LDAP Connectivity

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>'
```

Confirm that the connection and authentication succeed.

### Step 2 — Enumerate Domain Users

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

Record the usernames and available metadata.

### Step 3 — Enumerate Active Users

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --active-users
```

Compare the results with the complete user inventory.

### Step 4 — Export User Information

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users-export users.txt
```

Store the username list for authorized analysis.

### Step 5 — Enumerate Domain Groups

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups
```

Record group names and member counts.

### Step 6 — Inspect Important Groups

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups "Domain Admins"
```

Document the returned membership information.

### Step 7 — Enumerate Organizational Units

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --ous
```

Record the OU structure.

### Step 8 — Enumerate Computer Accounts

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --computers
```

Create a domain computer inventory.

### Step 9 — Perform Custom LDAP Queries

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --query "(objectCategory=computer)" "sAMAccountName dNSHostName operatingSystem"
```

Retrieve additional attributes where required.

### Step 10 — Organize the Results

```text
LDAP_Enumeration_Report/
│
├── domain_information.txt
├── domain_users.txt
├── active_users.txt
├── domain_groups.txt
├── privileged_group_members.txt
├── organizational_units.txt
├── computer_accounts.txt
├── custom_queries.txt
└── findings.md
```

The filenames above are an example reporting structure.

---

## 15. Practical Exercises

All exercises must be performed in your authorized Active Directory lab.

### Exercise 1 — LDAP Authentication

Connect to your lab Domain Controller.

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>'
```

Tasks:

1. Establish an LDAP connection.
2. Confirm the authentication result.
3. Identify the domain information returned.
4. Record the target and authentication method.

**Expected Result:** A successful LDAP connection record.

### Exercise 2 — Domain User Inventory

Run:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --users
```

Then:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --active-users
```

Tasks:

1. Compare both results.
2. Identify disabled accounts, where applicable.
3. Record password-related metadata.
4. Export the user inventory.

**Expected Result:** A user inventory and an active-user comparison.

### Exercise 3 — Group Enumeration

Run:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --groups
```

Then inspect a specific group:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --groups "Domain Admins"
```

Tasks:

1. Record group names.
2. Record member counts.
3. Inspect the selected group.
4. Explain why group membership is relevant to access control.

**Expected Result:** A domain group inventory.

### Exercise 4 — Organizational Unit Discovery

Run:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --ous
```

Then inspect an existing OU:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --ous "IT"
```

Tasks:

1. Identify the available OUs.
2. Record their Distinguished Names.
3. Inspect the selected OU.
4. Explain the difference between an OU and a security group.

**Expected Result:** An OU inventory.

### Exercise 5 — Computer Enumeration

Run:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --computers
```

Tasks:

1. Record computer account names.
2. Identify server and workstation naming patterns.
3. Explain why an AD computer object does not prove that the host is online.

**Expected Result:** A computer account inventory.

### Exercise 6 — Custom LDAP Query

Run:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --query "(objectCategory=computer)" "sAMAccountName dNSHostName operatingSystem"
```

Tasks:

1. Identify the LDAP filter.
2. Identify the requested attributes.
3. Explain the difference between filtering objects and selecting attributes.
4. Record the returned computer information.

**Expected Result:** A custom LDAP query report.

### Exercise 7 — Complete LDAP Assessment

Combine all the previous exercises.

Create a report containing:

- LDAP connection details
- Domain users
- Active users
- Domain groups
- Important group memberships
- Organizational Units
- Computer accounts
- Custom query results
- Assessment observations

**Expected Result:** A structured Active Directory LDAP enumeration report.

---

## 16. Knowledge Check

**Question 1**

Which NetExec protocol selector is used for LDAP enumeration?

A. `smb`  
B. `ldap`  
C. `winrm`  
D. `mssql`

**Question 2**

Which option enumerates domain users through LDAP?

A. `--users`  
B. `--shares`  
C. `--local-group`  
D. `--pass-pol`

**Question 3**

Which option filters out disabled user accounts?

A. `--groups`  
B. `--active-users`  
C. `--computers`  
D. `--ous`

**Question 4**

Which option enumerates Organizational Units?

A. `--users`  
B. `--groups`  
C. `--ous`  
D. `--shares`

**Question 5**

What does `distinguishedName` represent?

A. A password hash  
B. A complete directory object path  
C. An IP address  
D. A network port

**Question 6**

Which LDAP filter operator represents AND?

A. `!`  
B. `|`  
C. `&`  
D. `*`

**Question 7**

What does `--query` allow you to do?

A. Execute arbitrary Windows commands  
B. Perform custom LDAP searches  
C. Enumerate SMB shares  
D. Modify Windows firewall rules

**Question 8**

Does an Active Directory computer account prove that the corresponding machine is online?

A. Yes  
B. No

---

## 17. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B — `ldap` |
| 2 | A — `--users` |
| 3 | B — `--active-users` |
| 4 | C — `--ous` |
| 5 | B — A complete directory object path |
| 6 | C — `&` |
| 7 | B — Custom LDAP searches |
| 8 | B — No |

---

## 18. Key Takeaways

- LDAP provides access to directory information stored in Active Directory.
- NetExec supports LDAP authentication through its `ldap` protocol.
- `--users` enumerates domain users.
- `--active-users` filters out disabled accounts.
- `--users-export` exports usernames to a file.
- `--groups` enumerates domain groups and can inspect a specific group's members.
- `--ous` discovers Organizational Units and can enumerate users within a selected OU.
- `--computers` enumerates domain computer accounts.
- `--query` enables custom LDAP filters and attribute selection.
- Distinguished Names identify objects within the directory hierarchy.
- LDAP filters use operators such as AND, OR, and NOT.
- Enumeration results should be organized into a structured assessment report.

---

## 19. Next Lesson

**Lesson 34 — Domain Information Gathering**

In the next lesson, we will focus on broader Active Directory domain discovery.

Topics will include:

- Domain identification
- Domain Controller discovery
- Domain SID
- Domain trusts
- DNS-based domain discovery
- Domain structure and relationships
- NetExec domain information gathering options

---

## 20. References

1. NetExec Wiki — LDAP Protocol  
   https://www.netexec.wiki/ldap-protocol

2. NetExec Wiki — Enumerate Domain Users  
   https://www.netexec.wiki/ldap-protocol/enumerate-users

3. NetExec Wiki — Enumerate Domain Groups  
   https://www.netexec.wiki/ldap-protocol/enumerate-groups

4. NetExec Wiki — Enumerate Domain OUs  
   https://www.netexec.wiki/ldap-protocol/enumerate-domain-ous

5. NetExec Wiki — Query LDAP  
   https://www.netexec.wiki/ldap-protocol/query-ldap

6. NetExec Source Code — LDAP Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

---

**NetExec Master Academy**  
*Advanced Network Enumeration and Security Assessment*

**Part 04 — Advanced Usage**  
**Lesson 33 — LDAP Enumeration Workflows**