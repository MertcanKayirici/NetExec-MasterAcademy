# 15 - LDAP Enumeration

> **NetExec Master Academy — Course 15**

---

## 1. Introduction

LDAP enumeration is the process of retrieving information from a directory service by sending LDAP search requests.

In Active Directory environments, LDAP provides access to directory objects such as:

- Domain users
- Domain groups
- Organizational Units (OUs)
- Computer accounts
- Directory attributes
- Group membership information

NetExec provides LDAP enumeration capabilities through its `ldap` protocol.

This lesson explains how to enumerate directory objects, interpret LDAP search results, and perform custom LDAP queries.

All commands in this lesson are intended for authorized environments and isolated training labs.

---

## 2. LDAP Enumeration Fundamentals

LDAP enumeration uses search requests to retrieve directory objects that match a specified search filter.

A typical LDAP search involves three main components:

| Component | Description |
|---|---|
| Search Base | Defines where the search begins in the directory |
| Search Filter | Defines which objects should be returned |
| Attributes | Defines which properties should be retrieved |

For example, a search can request all user objects and return only their usernames and descriptions.

### 2.1 LDAP Search Structure

A simplified LDAP search can be represented as:

```text
LDAP Search
    |
    +-- Search Base
    |
    +-- Search Filter
    |
    +-- Requested Attributes
    |
    +-- Search Results
```

### 2.2 Search Scope

LDAP searches can operate at different directory levels.

| Scope | Description |
|---|---|
| Base | Searches only the specified object |
| One Level | Searches direct children of the specified object |
| Subtree | Searches the specified object and its descendants |

The search scope determines how much of the directory is examined.

---

## 3. LDAP RootDSE Information

RootDSE is a special LDAP entry that provides information about the directory server and its capabilities.

It is not a normal user or group object.

RootDSE can provide information such as:

- Default naming context
- Configuration naming context
- Schema naming context
- Supported LDAP capabilities
- Supported LDAP controls
- Supported SASL mechanisms

### 3.1 Naming Contexts

Naming contexts identify important directory partitions.

| Naming Context | Description |
|---|---|
| defaultNamingContext | Default domain directory partition |
| configurationNamingContext | Forest configuration information |
| schemaNamingContext | Active Directory schema information |
| rootDomainNamingContext | Root domain of the forest |

Example:

```text
defaultNamingContext:
DC=example,DC=local

configurationNamingContext:
CN=Configuration,DC=example,DC=local

schemaNamingContext:
CN=Schema,CN=Configuration,DC=example,DC=local
```

These values help identify the directory structure and determine where LDAP searches should be performed.

---

## 4. Enumerating Domain Users

Domain user enumeration retrieves user objects from Active Directory.

User objects contain attributes that describe an account and its directory properties.

Common attributes include:

| Attribute | Description |
|---|---|
| sAMAccountName | Account logon name |
| userPrincipalName | User principal name |
| cn | Common name |
| displayName | Display name |
| description | Account description |
| distinguishedName | Full directory path |
| pwdLastSet | Last password modification timestamp |
| badPwdCount | Number of recorded failed password attempts |

### 4.1 Enumerating All Domain Users

NetExec provides the `--users` option for LDAP user enumeration.

General command structure:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --users
```

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --users
```

The command requests domain user information through LDAP.

The output can include usernames, password modification timestamps, failed password attempt counts, and descriptions.

### 4.2 Enumerating Specific Users

NetExec also supports specifying usernames with the `--users` option.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --users Administrator
```

This limits the user lookup to the specified account name.

### 4.3 Enumerating Active Users

The `--active-users` option retrieves user accounts while excluding accounts marked as disabled.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --active-users
```

This is useful when an assessment requires a separate view of enabled accounts.

An enabled account is not necessarily an account that is currently being used. Account status and actual user activity are different concepts.

### 4.4 Exporting Usernames

NetExec provides an export option for saving enumerated usernames.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --users-export users.txt
```

The resulting file can be used for authorized reporting and further offline analysis.

---

## 5. Enumerating Domain Groups

Domain groups organize users and other security principals.

They are commonly used to assign permissions and manage access to resources.

Important group attributes include:

| Attribute | Description |
|---|---|
| cn | Group name |
| description | Group description |
| member | Direct group members |
| distinguishedName | Full directory path |
| objectSid | Security identifier |

### 5.1 Enumerating All Groups

NetExec uses the `--groups` option to enumerate domain groups.

General command structure:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --groups
```

The output provides information about groups and their membership.

### 5.2 Enumerating Members of a Specific Group

A group name can be supplied to retrieve its members.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --groups "Domain Admins"
```

This helps identify which directory objects belong to a particular group.

### 5.3 Understanding Group Membership

Active Directory supports different types of group membership relationships.

| Concept | Description |
|---|---|
| Direct Membership | An object is explicitly added to a group |
| Nested Membership | A group is a member of another group |
| Primary Group | A special group relationship represented by the primaryGroupID attribute |

When interpreting group membership, distinguish between direct membership and nested membership.

A simple group listing does not necessarily provide a complete picture of every effective permission relationship.

---

## 6. Enumerating Organizational Units

Organizational Units are directory containers used to organize objects within a domain.

Administrators use OUs to structure users, computers, and groups and to apply Group Policy settings.

Common OU attributes include:

| Attribute | Description |
|---|---|
| ou | Organizational Unit name |
| distinguishedName | Full directory path |
| description | OU description |
| objectCategory | Object category |

### 6.1 Enumerating All OUs

NetExec provides the `--ous` option for LDAP Organizational Unit enumeration.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --ous
```

The output includes OU names and their Distinguished Names.

Example directory structure:

```text
DC=example,DC=local
|
+-- OU=Users
|
+-- OU=Servers
|
+-- OU=Workstations
|
+-- OU=ServiceAccounts
```

### 6.2 Enumerating Users Inside a Specific OU

A specific OU name can be supplied to retrieve users within that OU.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --ous "Users"
```

This performs a user search scoped to the matching Organizational Unit.

The search is useful when the directory contains many objects and the assessment requires information from a specific organizational area.

---

## 7. Enumerating Computer Accounts

Computer accounts represent computers joined to an Active Directory domain.

They are directory objects with their own security identities.

Computer account names commonly end with `$`.

Example:

```text
DC01$
WS01$
FILESERVER$
```

Computer objects can contain attributes such as:

| Attribute | Description |
|---|---|
| sAMAccountName | Computer account name |
| dNSHostName | DNS hostname |
| operatingSystem | Operating system information |
| operatingSystemVersion | Operating system version |
| distinguishedName | Full directory path |
| servicePrincipalName | Service principal names |

NetExec's LDAP implementation includes computer account enumeration.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --computers
```

Computer enumeration helps build an inventory of domain-joined systems.

---

## 8. LDAP Filters

LDAP filters determine which directory objects should be returned by a search.

Filters use parentheses and LDAP attribute names.

### 8.1 Basic Filter Structure

General structure:

```text
(attribute=value)
```

Example:

```text
(sAMAccountName=Administrator)
```

This filter matches an object whose `sAMAccountName` attribute is `Administrator`.

### 8.2 Common LDAP Filter Operators

| Operator | Description |
|---|---|
| `&` | AND |
| `|` | OR |
| `!` | NOT |
| `=` | Equality |
| `*` | Wildcard |

### 8.3 AND Operator

The AND operator requires all conditions to match.

Example:

```text
(&(objectCategory=person)(objectClass=user))
```

This filter matches objects that satisfy both conditions.

### 8.4 OR Operator

The OR operator requires at least one condition to match.

Example:

```text
(|(sAMAccountName=Administrator)(sAMAccountName=Guest))
```

This filter matches either of the specified account names.

### 8.5 NOT Operator

The NOT operator excludes objects that match a condition.

Example:

```text
(!(objectClass=computer))
```

This filter excludes computer objects.

### 8.6 Wildcard Searches

The wildcard character can match different values.

Example:

```text
(description=*IT*)
```

This filter matches objects whose description contains the text `IT`.

LDAP filter syntax follows the LDAP search filter specification. Special characters must be escaped when they are used as literal values.

---

## 9. Querying LDAP with NetExec

NetExec provides the `--query` option for executing custom LDAP searches.

This is useful when the standard enumeration options do not return the attributes required for an assessment.

### 9.1 General Command Structure

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --query "<ldap_filter>" "<attributes>"
```

The query option accepts two main values:

| Parameter | Description |
|---|---|
| LDAP Filter | Defines which directory objects should match |
| Attributes | Defines which attributes should be returned |

### 9.2 Querying a Specific User

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --query "(sAMAccountName=Administrator)" "sAMAccountName objectClass pwdLastSet"
```

This query requests selected attributes for the specified account.

### 9.3 Querying User Objects

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --query "(&(objectCategory=person)(objectClass=user))" "sAMAccountName cn description"
```

This query requests account names, common names, and descriptions for matching user objects.

### 9.4 Querying Computer Objects

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!' --query "(objectCategory=computer)" "sAMAccountName dNSHostName"
```

This query requests computer account names and DNS hostnames.

### 9.5 Understanding Query Results

The `--query` option returns LDAP values without converting them into the formatted output used by some dedicated enumeration options.

Therefore, the result should be interpreted according to the requested attributes and LDAP filter.

---

## 10. Understanding Distinguished Names

A Distinguished Name (DN) identifies the location of an object inside an LDAP directory.

Example:

```text
CN=Administrator,CN=Users,DC=example,DC=local
```

This DN can be separated into components:

| Component | Meaning |
|---|---|
| CN=Administrator | Common Name |
| CN=Users | Container |
| DC=example | Domain component |
| DC=local | Domain component |

Another example:

```text
CN=John Smith,OU=Employees,DC=example,DC=local
```

This identifies a user object inside the `Employees` Organizational Unit.

Understanding Distinguished Names is important when reading LDAP output and constructing directory searches.

---

## 11. Interpreting Enumeration Results

LDAP enumeration results should be analyzed rather than simply collected.

Different attributes provide different types of information.

### 11.1 User Information

| Attribute | Assessment Value |
|---|---|
| sAMAccountName | Identifies the account |
| description | Provides additional account information |
| pwdLastSet | Indicates the last password modification time |
| badPwdCount | Shows recorded failed password attempts |
| distinguishedName | Identifies the object's directory location |

### 11.2 Group Information

Group enumeration can help identify:

- Administrative groups
- Department-specific groups
- Service-related groups
- Nested group relationships
- Unexpected group membership

Group names alone do not prove that an account has administrative privileges. Membership and effective permissions must be evaluated in context.

### 11.3 OU Information

OU enumeration helps understand how the domain is organized.

For example:

```text
example.local
|
+-- Users
|   |
|   +-- Administrator
|   +-- User01
|
+-- Servers
|   |
|   +-- DC01
|   +-- FILESERVER
|
+-- Workstations
    |
    +-- WS01
    +-- WS02
```

This structure can help organize findings and identify where particular objects are located.

---

## 12. Common Errors and Troubleshooting

LDAP enumeration may fail for several reasons.

| Error or Situation | Possible Explanation |
|---|---|
| Invalid credentials | Username or password is incorrect |
| Insufficient access rights | The account cannot read the requested information |
| Connection refused | LDAP service is unavailable or the port is blocked |
| Connection timeout | Network connectivity or firewall issue |
| No entries found | The filter returned no matching objects |
| Invalid search filter | LDAP filter syntax is incorrect |
| OU not found | The specified OU name does not match an available object |

### 12.1 Authentication Problems

Verify the credentials and domain information.

Example:

```bash
nxc ldap 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

### 12.2 Connectivity Problems

Verify that the target is reachable and that the LDAP service is accessible.

Standard LDAP and LDAPS commonly use:

| Port | Service |
|---|---|
| 389 | LDAP |
| 636 | LDAPS |

### 12.3 Empty Results

An empty result does not always mean that the directory contains no objects.

Possible reasons include:

- Incorrect search filters
- Incorrect search base
- Insufficient permissions
- Incorrect object attributes
- No matching objects in the selected directory scope

Review the query and verify that it matches the intended directory objects.

---

## 13. Best Practices

Follow these practices during LDAP enumeration:

1. Confirm that the target belongs to the authorized assessment scope.
2. Verify LDAP connectivity before starting enumeration.
3. Use a dedicated lab account with the minimum required permissions.
4. Begin with basic user, group, OU, and computer enumeration.
5. Use custom LDAP filters when standard options are insufficient.
6. Request only the attributes needed for the assessment.
7. Distinguish between enabled accounts and accounts that are actively used.
8. Record relevant Distinguished Names and group relationships.
9. Protect exported directory information.
10. Document the commands and findings used during the assessment.

LDAP enumeration can reveal a significant amount of directory information. Treat collected data as sensitive assessment material.

---

## 14. Practical Exercises

Complete the following exercises in an authorized Active Directory lab.

### Exercise 1 — Enumerate Domain Users

Retrieve the domain user list.

Expected result:

- Usernames
- Password modification information
- Failed password attempt counts
- Available descriptions

### Exercise 2 — Enumerate Active Users

Retrieve accounts that are not marked as disabled.

Compare the result with the complete user enumeration.

### Exercise 3 — Enumerate Domain Groups

Retrieve all domain groups.

Identify administrative and department-related groups.

### Exercise 4 — Enumerate Group Members

Select one group from the previous exercise and retrieve its members.

Record the group name and returned objects.

### Exercise 5 — Enumerate Organizational Units

Retrieve all Organizational Units.

Document their names and Distinguished Names.

### Exercise 6 — Enumerate Computer Accounts

Retrieve domain computer accounts.

Record their account names and available host information.

### Exercise 7 — Perform a Custom LDAP Query

Use `--query` to retrieve selected attributes from a specific lab user.

Try the following filter:

```text
(sAMAccountName=<lab_username>)
```

Request these attributes:

```text
sAMAccountName objectClass distinguishedName
```

### Exercise 8 — Analyze Directory Structure

Create a simple diagram showing:

- Domain
- Organizational Units
- Users
- Groups
- Computers

Use the information collected during the previous exercises.

---

## 15. Knowledge Check

**1. What is the main purpose of LDAP enumeration?**

A) Execute commands on remote systems  
B) Retrieve information from directory services  
C) Transfer files through SMB  
D) Manage local Windows services  

**2. Which NetExec option enumerates domain users through LDAP?**

A) `--shares`  
B) `--users`  
C) `--sessions`  
D) `--disks`  

**3. What does the `--groups` option retrieve?**

A) Network interfaces  
B) Domain group information  
C) Local disk information  
D) Running processes  

**4. What is an Organizational Unit?**

A) A network protocol  
B) A directory container used to organize objects  
C) A Windows service  
D) A database table  

**5. What does the LDAP AND operator do?**

A) Requires all conditions to match  
B) Requires only one condition to match  
C) Excludes matching objects  
D) Sorts search results  

**6. What does a Distinguished Name identify?**

A) A network port  
B) An object's location in the directory  
C) A user's password  
D) A computer's IP address  

**7. Which NetExec option supports custom LDAP searches?**

A) `--query`  
B) `--shares`  
C) `--local-auth`  
D) `--exec-method`  

---

## 16. Key Takeaways

In this lesson, you learned:

- The fundamentals of LDAP enumeration.
- The purpose of RootDSE and naming contexts.
- How to enumerate domain users.
- How to enumerate active users.
- How to enumerate domain groups and their members.
- How to enumerate Organizational Units.
- How to retrieve computer account information.
- How LDAP search filters work.
- How to perform custom LDAP queries with NetExec.
- How to interpret LDAP results and troubleshoot common errors.

LDAP enumeration provides a structured view of Active Directory. Understanding directory objects, attributes, and relationships is essential for effective domain assessment.

---

## 17. Next Lesson

In the next lesson, we will study **WinRM Protocol**.

Topics will include:

- Introduction to Windows Remote Management
- WinRM architecture
- HTTP and HTTPS communication
- WinRM ports
- Authentication methods
- WinRM and PowerShell Remoting
- WinRM security considerations
- WinRM in NetExec

---

## 18. References

- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Wiki — LDAP Protocol](https://github.com/Pennyw0rth/NetExec-Wiki/tree/main/ldap-protocol)
- [NetExec — LDAP Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py)
- [NetExec Wiki — Query LDAP](https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/ldap-protocol/query-ldap.md)
- [Microsoft — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [RFC 4511 — Lightweight Directory Access Protocol](https://www.rfc-editor.org/rfc/rfc4511)
- [RFC 4515 — LDAP Search Filters](https://www.rfc-editor.org/rfc/rfc451