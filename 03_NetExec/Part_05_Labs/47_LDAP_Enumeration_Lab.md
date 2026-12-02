# 47. LDAP Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** LDAP Enumeration  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** LDAP  
**Environment:** Authorized Windows Active Directory Lab

---

## 1. Overview

LDAP (Lightweight Directory Access Protocol) is a protocol used to access and manage directory information.

In Microsoft environments, LDAP is commonly used to communicate with Active Directory.

Active Directory stores information about:

- Users.
- Groups.
- Computers.
- Organizational Units.
- Domains.
- Directory attributes.
- Security-related objects.

NetExec provides LDAP enumeration capabilities that allow authorized assessors to query directory information.

In this lesson, we will explore LDAP connectivity, directory structure, search filters, and common Active Directory attributes.

The goal is to understand how directory information is organized and how to retrieve relevant information in a controlled lab.

**Authorization requirement:** Perform all exercises only against your own Active Directory lab or systems explicitly included in your assessment scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain LDAP and its relationship with Active Directory.
2. Identify common LDAP ports.
3. Understand Base DN and Distinguished Name.
4. Understand LDAP directory hierarchy.
5. Enumerate domain users.
6. Enumerate domain groups.
7. Enumerate Organizational Units.
8. Use LDAP search filters.
9. Retrieve selected LDAP attributes.
10. Interpret LDAP enumeration results.
11. Document directory information safely.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Domain Controller | Windows Server |
| Active Directory | Configured domain |
| LDAP service | Enabled |
| Domain account | Approved lab account |
| Network | Isolated lab network |

### 3.2 Example Configuration

```text
Domain Controller:
IP: 192.168.56.10
Hostname: DC01
FQDN: dc01.lab.local
Domain: LAB.LOCAL

Lab Account:
Username: labuser
Password: <lab_password>
```

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<domain_controller>` | Authorized Domain Controller IP |
| `<domain_controller_fqdn>` | Domain Controller FQDN |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Active Directory domain |
| `<base_dn>` | LDAP search base |

### 3.4 Verify NetExec

```bash
nxc --version
```

Display LDAP options:

```bash
nxc ldap --help
```

---

## 4. Core Concepts

### 4.1 What Is LDAP?

LDAP stands for Lightweight Directory Access Protocol.

It provides a standardized method for accessing directory services.

A directory service stores structured information about objects and allows clients to search and retrieve that information.

In an Active Directory environment, LDAP can be used to query:

```text
Active Directory
       |
       +-- Users
       |
       +-- Groups
       |
       +-- Computers
       |
       +-- Organizational Units
       |
       +-- Domain Information
```

LDAP is not exclusive to Active Directory. Other directory services also implement LDAP.

### 4.2 LDAP and Active Directory

Active Directory is Microsoft's directory service.

LDAP is one of the protocols used to communicate with it.

The relationship can be represented as:

```text
Assessment Machine
        |
        | LDAP Query
        |
        v
Domain Controller
        |
        v
Active Directory
        |
        +-- User Objects
        +-- Group Objects
        +-- Computer Objects
        +-- OU Objects
```

### 4.3 LDAP Ports

Common LDAP ports include:

| Port | Protocol | Description |
|---:|---|---|
| 389 | LDAP | Standard LDAP |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog LDAP | Forest-wide directory queries |
| 3269 | Global Catalog LDAPS | Global Catalog over TLS |

The actual availability of these services depends on the domain controller configuration.

### 4.4 LDAP vs. SMB

| Feature | LDAP | SMB |
|---|---|---|
| Main purpose | Directory queries | File and resource sharing |
| Common port | 389 | 445 |
| Typical target | Domain Controller | Windows workstation or server |
| Information | Users, groups, OUs, attributes | Shares, sessions, local groups |
| NetExec command | `nxc ldap` | `nxc smb` |

Both protocols are useful during an authorized Windows security assessment.

---

## 5. Understanding Active Directory Structure

### 5.1 Directory Hierarchy

Active Directory uses a hierarchical structure.

Example:

```text
LAB.LOCAL
    |
    +-- Users
    |
    +-- Computers
    |
    +-- Domain Controllers
    |
    +-- OU=IT
    |      |
    |      +-- alice
    |      +-- bob
    |
    +-- OU=Finance
           |
           +-- charlie
           +-- david
```

Objects are organized within containers and Organizational Units.

### 5.2 Distinguished Name (DN)

A Distinguished Name identifies an object within an LDAP directory.

Example:

```text
CN=alice,OU=IT,DC=lab,DC=local
```

Breakdown:

| Component | Meaning |
|---|---|
| `CN=alice` | Common Name |
| `OU=IT` | Organizational Unit |
| `DC=lab` | Domain Component |
| `DC=local` | Domain Component |

The DN describes the object's location in the directory hierarchy.

### 5.3 Base DN

The Base Distinguished Name identifies the starting point for an LDAP search.

For the example domain:

```text
DC=lab,DC=local
```

This represents:

```text
LAB.LOCAL
```

A search can start at the domain root or at a narrower directory location.

### 5.4 Organizational Unit (OU)

An Organizational Unit is a directory container used to organize objects.

Example:

```text
LAB.LOCAL
    |
    +-- OU=IT
    |
    +-- OU=Finance
    |
    +-- OU=HR
```

OUs are commonly used for administrative delegation and Group Policy organization.

They should not be confused with security groups.

---

## 6. Practical Exercise 1 — Verify LDAP Connectivity

First, check whether the LDAP port is reachable.

```bash
nc -zv <domain_controller> 389
```

For LDAPS:

```bash
nc -zv <domain_controller> 636
```

For Global Catalog LDAP:

```bash
nc -zv <domain_controller> 3268
```

A successful TCP connection indicates that the port is reachable.

It does not prove that LDAP authentication or directory queries will succeed.

### Record Your Findings

| Field | Result |
|---|---|
| Domain Controller | |
| LDAP port | |
| TCP connectivity | |
| LDAPS availability | |
| Global Catalog availability | |

---

## 7. Practical Exercise 2 — LDAP Authentication

NetExec uses the LDAP protocol through:

```bash
nxc ldap
```

Perform an authentication test:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Example:

```bash
nxc ldap 192.168.56.10 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL
```

### Expected Result

A successful authentication may display:

```text
LDAP  192.168.56.10  389  DC01
[+] LAB\labuser:<redacted>
```

Exact output depends on the NetExec version and environment.

### Important Considerations

- Confirm the domain name.
- Confirm the Domain Controller address.
- Use an approved domain account.
- Do not repeatedly retry failed credentials.
- Do not confuse TCP connectivity with successful authentication.

---

## 8. Practical Exercise 3 — Enumerate Domain Users

Use the `--users` option:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users
```

The command retrieves domain user information.

The documented default output includes attributes such as:

- `sAMAccountName`
- `description`
- `badPwdCount`
- `pwdLastSet`

### Illustrative Output

```text
Username       Last PW Set         BadPW   Description
--------       ------------        -----   -----------
alice          2026-10-01          0       IT employee
bob            2026-09-15          1       Finance employee
charlie        2026-08-20          0       Lab account
```

This is fictional training data.

### Exporting User Results

NetExec also supports exporting user enumeration results:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users-export users.txt
```

Protect exported account inventories because they contain organizational identity information.

---

## 9. Practical Exercise 4 — Enumerate Active Users

NetExec provides `--active-users` to enumerate accounts that are not disabled according to the Active Directory account-control information it evaluates.

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --active-users
```

### Understanding the Difference

| Option | Purpose |
|---|---|
| `--users` | Enumerates domain users |
| `--active-users` | Filters out accounts marked as disabled |

An account being enabled does not necessarily mean that a person is currently using it.

Likewise, an enabled account may still be restricted by other policies.

Do not interpret the word "active" as proof of recent interactive activity.

---

## 10. Practical Exercise 5 — Enumerate Domain Groups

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

Illustrative output:

```text
Group                 Members   Description
-----                 -------   -----------
Domain Admins         2         Administrators
Domain Users          25        Standard users
Domain Computers      12        Computer accounts
IT_Employees          5         IT department
Finance_Employees     4         Finance department
```

### Query a Specific Group

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups "<group_name>"
```

This queries the membership of a particular group.

Use the exact group name discovered during enumeration.

---

## 11. Practical Exercise 6 — Enumerate Organizational Units

NetExec supports OU enumeration through the `--ous` option.

To enumerate OUs:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --ous
```

To query users inside a specific OU:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --ous "<ou_name>"
```

Example:

```bash
nxc ldap 192.168.56.10 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL \
  --ous "IT"
```

The specific OU must exist in your lab.

### Why Is OU Enumeration Useful?

It helps an assessor understand:

- How accounts are organized.
- Which departments have separate OUs.
- How computer accounts are structured.
- Where administrative boundaries may exist.
- How directory organization relates to Group Policy.

An OU is an organizational container, not automatically a security group.

---

## 12. Practical Exercise 7 — Understand LDAP Search Filters

LDAP search filters determine which directory objects match a query.

A filter uses a defined syntax.

### 12.1 Equality Filter

Example:

```text
(sAMAccountName=alice)
```

This matches an object whose `sAMAccountName` attribute equals `alice`.

### 12.2 Object Class Filter

Example:

```text
(objectClass=user)
```

This matches objects with the specified object class.

### 12.3 Logical AND

Example:

```text
(&(objectClass=user)(sAMAccountName=alice))
```

Both conditions must match.

### 12.4 Logical OR

Example:

```text
(|(sAMAccountName=alice)(sAMAccountName=bob))
```

At least one condition must match.

### 12.5 Logical NOT

Example:

```text
(!(objectClass=computer))
```

This excludes objects matching the specified condition.

### Filter Operators

| Operator | Meaning |
|---|---|
| `=` | Equality |
| `&` | AND |
| `|` | OR |
| `!` | NOT |
| `*` | Wildcard |

These operators can be combined to create more specific directory searches.

---

## 13. Practical Exercise 8 — Query LDAP Attributes

NetExec supports raw LDAP queries through `--query`.

The documented syntax is:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --query "<ldap_filter>" "<attributes>"
```

For example, query an instructor-created lab account:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --query "(sAMAccountName=<known_lab_user>)" "sAMAccountName objectClass"
```

This requests:

- `sAMAccountName`
- `objectClass`

The returned values are raw LDAP values and are not parsed into NetExec's usual enumeration format.

### Query Another Attribute

Example:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --query "(sAMAccountName=<known_lab_user>)" "sAMAccountName description"
```

Only query attributes needed for your approved assessment.

Avoid retrieving password-related secrets or unnecessary personal information.

---

## 14. Important LDAP Attributes

Active Directory objects contain attributes describing their identity and configuration.

| Attribute | Description |
|---|---|
| `cn` | Common Name |
| `name` | Object name |
| `distinguishedName` | Full directory path |
| `sAMAccountName` | Account logon name |
| `objectClass` | Object class |
| `objectCategory` | Object category |
| `memberOf` | Group memberships represented by the attribute |
| `description` | Object description |
| `pwdLastSet` | Password last-set value |
| `userAccountControl` | Account configuration flags |
| `objectSid` | Security Identifier |
| `mail` | Email attribute, if populated |
| `department` | Department information, if populated |

### Important Notes

- Attributes may be missing.
- Attribute visibility depends on permissions.
- A single attribute does not provide a complete security assessment.
- `memberOf` does not necessarily represent every effective nested group membership.
- `pwdLastSet` is a Windows time value, not an ordinary human-readable date in raw LDAP responses.

---

## 15. Common Errors and Troubleshooting

### 15.1 LDAP Connection Failure

Possible causes:

- Domain Controller unavailable.
- LDAP port blocked.
- Firewall restrictions.
- Incorrect target address.
- DNS problems.

Check:

```bash
nc -zv <domain_controller> 389
```

### 15.2 Invalid Credentials

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain.
- Account restrictions.

Verify the account with the lab administrator.

Do not repeatedly retry credentials.

### 15.3 Empty LDAP Query Result

Possible causes:

- Incorrect search filter.
- Incorrect account name.
- Wrong Base DN or search context.
- Object does not exist.
- Insufficient visibility.

Check the filter syntax and compare the requested object with a known lab object.

### 15.4 Attribute Not Returned

Possible explanations:

- Attribute is not populated.
- Attribute is not applicable to the object.
- The account cannot read it.
- The requested attribute name is incorrect.

An absent attribute is not necessarily an error.

---

## 16. Security and Operational Considerations

LDAP enumeration can reveal significant organizational information.

Treat the following as sensitive assessment data:

- User inventories.
- Group memberships.
- Department information.
- Organizational structure.
- Domain naming information.
- Account descriptions.

Follow these principles:

1. Use approved accounts.
2. Limit queries to the required information.
3. Avoid unnecessary exports.
4. Do not publish directory inventories.
5. Protect reports containing personal information.
6. Do not use discovered usernames for password guessing.
7. Avoid querying secrets or sensitive attributes outside explicit authorization.

---

## 17. Practical Exercises

Complete the following tasks in your isolated Active Directory lab.

### Exercise 1 — LDAP Connectivity

Check:

```bash
nc -zv <domain_controller> 389
```

Record the result.

### Exercise 2 — LDAP Authentication

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Record the authentication result.

### Exercise 3 — User Enumeration

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users
```

Record the number of returned users and relevant attributes.

### Exercise 4 — Active User Enumeration

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --active-users
```

Compare the results with Exercise 3.

### Exercise 5 — Group Enumeration

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups
```

Record group names and descriptions.

### Exercise 6 — OU Enumeration

Run:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --ous
```

Record the directory structure.

### Exercise 7 — LDAP Query

Query a known synthetic lab account:

```bash
nxc ldap <domain_controller> \
  -u <lab_username> \
  -p '<lab_password>' \
  --query "(sAMAccountName=<known_lab_user>)" "sAMAccountName objectClass"
```

Explain the meaning of the returned attributes.

### Exercise 8 — Prepare an LDAP Assessment Report

Include:

- Domain Controller.
- Domain name.
- LDAP connectivity.
- Authentication result.
- User enumeration summary.
- Group enumeration summary.
- OU structure.
- Selected LDAP attributes.
- Limitations.
- Security observations.

Redact unnecessary identity information.

---

## 18. Knowledge Check

**Question 1**

What is LDAP primarily used for?

A. File transfer.  
B. Directory access and queries.  
C. Remote desktop.  
D. Network routing.

**Question 2**

Which port is commonly used for LDAP?

A. 22  
B. 80  
C. 389  
D. 445

**Question 3**

What does Base DN represent?

A. A password hash.  
B. The starting point of an LDAP search.  
C. A Windows service.  
D. An SMB share.

**Question 4**

What does `DC=lab,DC=local` represent?

A. A domain naming context.  
B. A local Windows group.  
C. A network share.  
D. A user password.

**Question 5**

Which NetExec option enumerates domain users through LDAP?

A. `--shares`  
B. `--users`  
C. `--local-group`  
D. `--sessions`

**Question 6**

Which option enumerates Organizational Units?

A. `--ous`  
B. `--groups`  
C. `--spider`  
D. `--dir`

**Question 7**

What does the LDAP filter below mean?

```text
(&(objectClass=user)(sAMAccountName=alice))
```

A. Match every object.  
B. Match an object that satisfies both conditions.  
C. Exclude all users.  
D. Search only for computers.

**Question 8**

What does `--query` provide?

A. A way to execute Windows commands.  
B. A raw LDAP query using a filter and requested attributes.  
C. A way to modify local groups.  
D. A way to enumerate SMB shares.

---

## 19. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | LDAP provides access to directory information. |
| 2 | C | TCP 389 is the standard LDAP port. |
| 3 | B | Base DN identifies the starting search location. |
| 4 | A | It represents the domain naming context. |
| 5 | B | `--users` enumerates domain users. |
| 6 | A | `--ous` enumerates Organizational Units. |
| 7 | B | `&` means both conditions must match. |
| 8 | B | `--query` executes a raw LDAP search. |

---

## 20. Key Takeaways

1. LDAP is a directory access protocol.
2. Active Directory uses LDAP to expose directory information.
3. LDAP commonly uses TCP 389.
4. LDAPS commonly uses TCP 636.
5. Base DN identifies the starting point of a directory search.
6. Distinguished Names identify objects within the directory.
7. Organizational Units organize directory objects.
8. NetExec supports user, group, and OU enumeration through LDAP.
9. `--active-users` filters out accounts marked as disabled.
10. `--query` supports raw LDAP filters and attribute retrieval.
11. LDAP filters support logical AND, OR, and NOT operations.
12. Directory information should be collected and protected responsibly.

---

## 21. Next Lesson

**Lesson 48 — WinRM Connection Lab**

In the next lesson, we will move from LDAP enumeration to Windows Remote Management.

Topics will include:

- What WinRM is.
- WinRM ports.
- WinRM connectivity.
- Authentication.
- Successful and unsuccessful connection results.
- Understanding remote management permissions.
- Troubleshooting WinRM connection problems.

---

## 22. References

1. NetExec Official Wiki — LDAP Protocol  
   https://www.netexec.wiki/ldap-protocol

2. NetExec Official Wiki — Enumerate Domain Users  
   https://www.netexec.wiki/ldap-protocol/enumerate-users

3. NetExec Official Wiki — Query LDAP  
   https://www.netexec.wiki/ldap-protocol/query-ldap

4. NetExec Official Wiki — Enumerate Domain Groups  
   https://www.netexec.wiki/ldap-protocol/enumerate-group-members

5. NetExec Official Wiki — Enumerate Domain OUs  
   https://www.netexec.wiki/ldap-protocol/enumerate-domain-ous

6. NetExec GitHub Repository — LDAP Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

7. Microsoft Learn — Active Directory Domain Services  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

8. Microsoft Learn — LDAP Search Filters  
   https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax

---

**NetExec Master Academy**  
*Understand the Directory. Query the Structure. Assess Responsibly.*