# Lab 20 — Active Directory Enumeration

## 1. Lab Overview

Active Directory (AD) is Microsoft's directory service for managing users, computers, groups, authentication, and access control in Windows domain environments.

In this lab, you will use NetExec's LDAP and SMB protocols to build an inventory of an authorized Active Directory environment.

The objective is to understand the directory structure and identify important relationships without modifying domain objects or attempting exploitation.

### Learning Objectives

By completing this lab, you will be able to:

- Identify and validate a Domain Controller.
- Connect to an Active Directory LDAP service.
- Enumerate domain users and groups.
- Identify computer accounts and organizational units.
- Inspect domain information and directory attributes.
- Understand group membership and account status.
- Perform focused LDAP queries.
- Correlate LDAP and SMB enumeration results.
- Document findings in a structured assessment report.

### Lab Requirements

| Component | Requirement |
|---|---|
| Operating system | Kali Linux or another supported Linux distribution |
| Tool | NetExec |
| Target | Authorized Active Directory lab |
| Protocol | LDAP / LDAPS / SMB |
| Credentials | Authorized lab account |
| Network access | Connectivity to the Domain Controller |

**Scope restriction:** All commands must target systems explicitly included in your lab authorization. This exercise focuses on directory enumeration, not credential attacks, privilege escalation, or unauthorized modifications.

---

## 2. Active Directory Fundamentals

Before running commands, understand the objects you are investigating.

### 2.1 Core Components

| Component | Description |
|---|---|
| Domain | Administrative boundary containing directory objects |
| Domain Controller (DC) | Server providing domain authentication and directory services |
| LDAP | Protocol used to query and interact with directory services |
| LDAPS | LDAP over TLS |
| Organizational Unit (OU) | Container used to organize directory objects |
| User Account | Identity representing a person or service |
| Computer Account | Identity representing a domain-joined computer |
| Security Group | Object used to assign permissions |
| Domain SID | Security identifier associated with the domain |
| Distinguished Name (DN) | Full directory path identifying an object |
| Global Catalog | Directory service providing searchable information across a forest |

### 2.2 Common Active Directory Ports

| Port | Service | Purpose |
|---|---|---|
| 389/TCP | LDAP | Directory queries |
| 636/TCP | LDAPS | Encrypted LDAP |
| 445/TCP | SMB | Windows file sharing and domain-related information |
| 88/TCP/UDP | Kerberos | Authentication |
| 53/TCP/UDP | DNS | Domain name resolution |
| 3268/TCP | Global Catalog | Directory searches |
| 3269/TCP | Global Catalog SSL | Encrypted Global Catalog |

A successful LDAP connection does not automatically mean that every directory object or attribute is readable.

---

## 3. Prepare the Assessment

### 3.1 Define Lab Variables

Use placeholders for the target environment:

```bash
export DC_IP="<authorized_target>"
export DC_HOST="<domain_controller_fqdn>"
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASS="<lab_password>"
```

Example placeholder usage:

```bash
echo "$DC_IP"
echo "$DC_HOST"
echo "$DOMAIN"
```

Do not place real passwords in shared scripts, screenshots, or reports.

### 3.2 Verify NetExec

```bash
nxc --version
nxc --help
```

Inspect LDAP and SMB options:

```bash
nxc ldap --help
nxc smb --help
```

NetExec options can change between releases. Always verify the installed version's help output before using an unfamiliar option.  
Reference: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

### 3.3 Verify Network Connectivity

```bash
ping -c 3 "$DC_IP"
```

Check the relevant ports:

```bash
nc -zv "$DC_IP" 389
nc -zv "$DC_IP" 636
nc -zv "$DC_IP" 445
```

Interpretation:

- `succeeded`: The TCP connection was established.
- `Connection refused`: The host responded, but the port is not accepting connections.
- `timed out`: The connection did not complete within the timeout.
- DNS errors: The hostname may not resolve correctly.

A failed ping does not necessarily mean the Domain Controller is unavailable. ICMP may be blocked.

---

## 4. Identify the Domain Controller

Start by checking the target using SMB.

```bash
nxc smb "$DC_IP"
```

If authorized credentials are available:

```bash
nxc smb "$DC_IP" -u "$USER" -p "$PASS"
```

Review the output for:

- Hostname
- Operating system information
- Domain name
- SMB signing information
- Authentication result

The SMB output can help establish the domain context before LDAP enumeration.

### 4.1 Test LDAP Connectivity

Unauthenticated connectivity test:

```bash
nxc ldap "$DC_IP"
```

Authenticated connection:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS"
```

The LDAP authentication documentation describes these connection patterns and the use of domain credentials.  
Reference: https://www.netexec.wiki/ldap-protocol/authentication

### 4.2 Use LDAPS When Available

LDAPS commonly uses TCP port 636.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" -p 636
```

**Important:** Do not assume that `-p` selects a port. In NetExec, `-p` is commonly used for the password. Check `nxc ldap --help` for the installed release's actual port option.

Use the port option documented by your version when connecting to LDAPS.

---

## 5. Enumerate Domain Information

### 5.1 Identify the Domain SID

The domain SID is an important identifier used throughout Windows security.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --get-sid
```

Record the returned SID.

Example format:

```text
S-1-5-21-111111111-222222222-333333333
```

The example is illustrative, not a real domain identifier.

### 5.2 Identify Domain Controllers

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --dc-list
```

This operation can identify Domain Controllers associated with the current domain and may also inspect trusted-domain information, depending on the version.

Record:

- Domain Controller hostname
- Resolved IP address
- Domain association
- Whether multiple DCs were identified

### 5.3 Verify Domain Context

Compare the results from:

```bash
nxc smb "$DC_IP"
```

and:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS"
```

Look for consistent domain and hostname information.

A mismatch may indicate DNS configuration issues, a different domain context, or that the target is not the expected Domain Controller.

---

## 6. Enumerate Domain Users

User enumeration helps establish an inventory of identities in the domain.

### 6.1 List Domain Users

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users
```

The output may include:

- Username
- Password last-set timestamp
- Bad password count
- Description

These attributes provide useful context for account inventory and security review.

### 6.2 Export Users

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users-export users.txt
```

Inspect the resulting file:

```bash
cat users.txt
```

Keep exported directory information inside the authorized assessment workspace.

### 6.3 Enumerate Active Users

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --active-users
```

This operation filters disabled user accounts based on the account-control information returned by LDAP.

**Important distinction:**

- `--users` enumerates domain user accounts.
- `--active-users` filters out accounts identified as disabled.
- An account being enabled does not prove that it can authenticate successfully.

Reference: https://www.netexec.wiki/ldap-protocol/enumerate-users

### 6.4 User Enumeration Checklist

For each relevant account, record:

| Attribute | Assessment purpose |
|---|---|
| Username | Identity inventory |
| Description | Organizational context |
| Password last set | Password maintenance review |
| Bad password count | Account troubleshooting context |
| Account status | Enabled or disabled status |
| Group membership | Authorization context |

Do not interpret a missing attribute as proof that an account has no associated configuration.

---

## 7. Enumerate Domain Groups

Groups help explain how permissions and access are organized.

### 7.1 List Domain Groups

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --groups
```

Review:

- Group name
- Description
- Member count, when displayed
- Administrative or operational purpose

### 7.2 Enumerate a Specific Group

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --groups "<group_name>"
```

Replace `<group_name>` with an actual group name from the authorized lab.

### 7.3 Understand Important Groups

| Group | General purpose |
|---|---|
| Domain Admins | Domain-level administrative privileges |
| Enterprise Admins | Forest-wide administrative privileges |
| Schema Admins | Schema modification privileges |
| Domain Users | Default domain user group |
| Domain Computers | Domain computer accounts |
| Administrators | Administrative permissions within the relevant scope |
| Account Operators | Delegated account-management privileges |
| Backup Operators | Backup-related privileges |

Group names alone do not establish the effective permissions of an account. Membership, nested groups, delegated permissions, and ACLs must be considered together.

### 7.4 Build a Membership Inventory

Create a table:

| Group | Member | Object type | Notes |
|---|---|---|---|
| `<group_name>` | `<account_name>` | User | Lab observation |
| `<group_name>` | `<computer_name>` | Computer | Lab observation |

Do not assume that a user is a direct member of a group merely because they have inherited or nested membership.

---

## 8. Enumerate Computer Accounts

Computer objects represent domain-joined systems.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --computers
```

Review the returned computer account names.

Typical computer account naming:

```text
WORKSTATION01$
FILESERVER01$
DC01$
```

The trailing `$` is commonly used in computer account names.

### 8.1 Create a Computer Inventory

| Computer | Role | Domain membership | Notes |
|---|---|---|---|
| `<computer_name>` | Workstation | Confirmed | Lab observation |
| `<computer_name>` | Server | Confirmed | Lab observation |
| `<computer_name>` | Domain Controller | Verify separately | Lab observation |

Do not infer a machine's exact role from its hostname alone.

### 8.2 Correlate with SMB

For an individually authorized computer:

```bash
nxc smb <authorized_target>
```

With authorized credentials:

```bash
nxc smb <authorized_target> -u "$USER" -p "$PASS"
```

Compare the SMB hostname and domain information with the LDAP computer inventory.

---

## 9. Enumerate Organizational Units

Organizational Units provide a hierarchical structure for directory objects.

### 9.1 List Organizational Units

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --ous
```

### 9.2 Inspect a Specific OU

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --ous "<ou_name>"
```

Check the installed version's LDAP help if the OU options differ.

### 9.3 Understand Distinguished Names

Example:

```text
CN=Administrator,CN=Users,DC=example,DC=local
```

Breakdown:

| Component | Meaning |
|---|---|
| CN | Common Name |
| OU | Organizational Unit |
| DC | Domain Component |

Another example:

```text
CN=John Doe,OU=IT,OU=Employees,DC=example,DC=local
```

This identifies an object named John Doe under the Employees and IT organizational structure.

### 9.4 OU Assessment Questions

- Are users organized into logical departments?
- Are computer accounts separated from user accounts?
- Are service accounts stored in identifiable locations?
- Are administrative accounts organized separately?
- Are there unexpected or undocumented OUs?

An OU's existence does not prove that a specific Group Policy Object is applied. Group Policy links and inheritance require separate analysis.

---

## 10. Focused LDAP Queries

NetExec supports LDAP queries for retrieving specific directory attributes.

This is useful when a complete enumeration is unnecessary.

### 10.1 Query a Specific User

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" \
  --query "(sAMAccountName=<lab_username>)" ""
```

The empty attribute argument requests the query without specifying an explicit attribute list.

### 10.2 Request Specific Attributes

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" \
  --query "(sAMAccountName=<lab_username>)" \
  "sAMAccountName objectClass pwdLastSet"
```

### 10.3 Common LDAP Attributes

| Attribute | Description |
|---|---|
| `sAMAccountName` | Account logon name |
| `objectClass` | Object class information |
| `distinguishedName` | Full directory path |
| `memberOf` | Group memberships represented by the attribute |
| `description` | Object description |
| `pwdLastSet` | Password last-set timestamp |
| `userAccountControl` | Account configuration flags |
| `dNSHostName` | DNS hostname |
| `servicePrincipalName` | Service principal names |

### 10.4 Common LDAP Filters

| Filter | Purpose |
|---|---|
| `(objectClass=user)` | Objects classified as users |
| `(objectClass=group)` | Group objects |
| `(objectCategory=computer)` | Computer objects |
| `(sAMAccountName=<name>)` | Match an account name |
| `(objectCategory=organizationalUnit)` | Organizational Units |
| `(&(objectClass=user)(sAMAccountName=<name>))` | Combine multiple conditions |

LDAP filters support logical operators:

- `&` — AND
- `|` — OR
- `!` — NOT

Example:

```text
(&(objectClass=user)(sAMAccountName=<lab_username>))
```

This requests objects that satisfy both conditions.

**Note:** LDAP query results depend on the account's read permissions and the attributes requested.

Reference: https://www.netexec.wiki/ldap-protocol/query-ldap

---

## 11. Correlate LDAP and SMB Results

Using multiple protocols provides a more complete picture of the environment.

### 11.1 SMB User Enumeration

```bash
nxc smb "$DC_IP" -u "$USER" -p "$PASS" --users
```

### 11.2 LDAP User Enumeration

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users
```

### 11.3 Compare Results

| Information | SMB | LDAP |
|---|---|---|
| User inventory | Supported | Supported |
| Group information | Supported | Supported |
| Domain context | Supported | Supported |
| Directory attributes | Limited | More extensive |
| OU structure | Limited | Supported |
| Computer inventory | Supported | Supported |

The exact output and available options depend on the protocol implementation and installed version.

### 11.4 Correlation Questions

1. Are the domain names consistent?
2. Are the same user accounts visible?
3. Are disabled accounts identified consistently?
4. Does the computer inventory match the observed SMB hosts?
5. Are there differences in the information available to the authenticated account?

Differences are not automatically security findings. Permissions, query filters, and protocol behavior can explain them.

---

## 12. Create an Assessment Workspace

Keep the results organized.

```bash
mkdir -p ad-assessment/{discovery,users,groups,computers,ous,logs,reports}
```

Suggested structure:

```text
ad-assessment/
├── discovery/
│   ├── domain-info.txt
│   └── domain-controllers.txt
├── users/
│   ├── users.txt
│   └── active-users.txt
├── groups/
│   └── groups.txt
├── computers/
│   └── computers.txt
├── ous/
│   └── organizational-units.txt
├── logs/
│   └── assessment.log
└── reports/
    └── final-report.md
```

### 12.1 Save Command Output

Example:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users \
  | tee ad-assessment/users/users-enumeration.txt
```

For groups:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --groups \
  | tee ad-assessment/groups/groups-enumeration.txt
```

For computer accounts:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --computers \
  | tee ad-assessment/computers/computers-enumeration.txt
```

Be aware that command output may contain sensitive organizational information. Protect the workspace and remove sensitive material according to the engagement's retention policy.

---

## 13. Troubleshooting

### 13.1 LDAP Connection Failed

Possible causes:

- LDAP port is unavailable.
- Firewall blocks the connection.
- Incorrect target address.
- Domain Controller is offline.
- LDAP service is not listening.

Check:

```bash
nc -zv "$DC_IP" 389
nc -zv "$DC_IP" 636
```

### 13.2 Authentication Failed

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain context.
- Account restrictions.
- Authentication method mismatch.

Verify credentials using the approved lab process.

Do not repeatedly retry passwords against production accounts.

### 13.3 Domain Resolution Problems

Check:

```bash
getent hosts "$DC_HOST"
```

Inspect DNS configuration:

```bash
cat /etc/resolv.conf
```

If the lab requires a specific DNS server, configure it according to the lab's network instructions.

### 13.4 LDAP Returns Incomplete Results

Possible causes:

- Insufficient directory permissions.
- Search filters are too restrictive.
- Requested attributes are unavailable.
- Server-side limits.
- Referral or query-scope behavior.

Try a narrower query and compare the returned attributes.

### 13.5 NetExec Option Not Recognized

Check:

```bash
nxc ldap --help
```

Do not copy an option from an older tutorial without checking whether it exists in your installed release.

---

## 14. Practical Exercises

### Exercise 1 — Domain Controller Identification

**Task:**

Identify the authorized Domain Controller.

Required observations:

- IP address
- Hostname
- Domain name
- LDAP availability
- SMB availability

**Expected result:** A short Domain Controller identification record.

### Exercise 2 — User Inventory

**Task:**

Enumerate domain users and export the results.

Commands:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users
```

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --users-export users.txt
```

**Expected result:** A user inventory with relevant attributes.

### Exercise 3 — Group Inventory

**Task:**

Enumerate domain groups.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --groups
```

Select one group and inspect its membership:

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --groups "<group_name>"
```

**Expected result:** A group membership record.

### Exercise 4 — Computer Inventory

**Task:**

Enumerate computer accounts and compare them with SMB observations.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --computers
```

**Expected result:** A computer inventory with verified host information.

### Exercise 5 — OU Enumeration

**Task:**

Enumerate organizational units and document the hierarchy.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" --ous
```

**Expected result:** An OU inventory and a short explanation of the directory structure.

### Exercise 6 — Focused LDAP Query

**Task:**

Query one authorized lab account.

```bash
nxc ldap "$DC_IP" -u "$USER" -p "$PASS" \
  --query "(sAMAccountName=<lab_username>)" \
  "sAMAccountName objectClass pwdLastSet"
```

**Expected result:** A focused attribute record.

---

## 15. Assessment Report Template

Use the following structure for your lab report.

```markdown
# Active Directory Enumeration Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Authorized Target:
- Domain:
- Assessor:

## 2. Domain Controller

- IP Address:
- Hostname:
- Domain Name:
- LDAP Status:
- SMB Status:

## 3. Domain Information

- Domain SID:
- Domain Controllers:
- Trust Information:

## 4. User Enumeration

- Total Users:
- Active Users:
- Disabled Users:
- Notable Observations:

## 5. Group Enumeration

- Total Groups:
- Important Groups:
- Membership Observations:

## 6. Computer Enumeration

- Total Computer Accounts:
- Identified Hosts:
- Hostname Correlation:

## 7. Organizational Units

- Total OUs:
- OU Structure:
- Organizational Observations:

## 8. LDAP Query Results

- Query:
- Requested Attributes:
- Result Summary:

## 9. Findings

- Finding:
- Evidence:
- Impact:
- Recommendation:

## 10. Conclusion

Summarize the directory structure and the most relevant observations.
```

---

## 16. Best Practices

- Confirm authorization before every enumeration activity.
- Identify the Domain Controller before querying the directory.
- Prefer LDAP for directory-specific information.
- Use SMB to correlate host and domain observations.
- Avoid unnecessary repeated queries.
- Keep credentials out of shell history and shared documentation.
- Store exported information securely.
- Distinguish enabled accounts from successfully authenticated accounts.
- Distinguish direct group membership from nested membership.
- Validate important observations using more than one source when possible.
- Do not modify directory objects during this enumeration lab.
- Record the NetExec version used in the report.

---

## 17. Quick Reference Cheat Sheet

| Objective | Command |
|---|---|
| Check LDAP options | `nxc ldap --help` |
| Test LDAP | `nxc ldap <target>` |
| Authenticated LDAP | `nxc ldap <target> -u <user> -p '<pass>'` |
| Get domain SID | `nxc ldap <target> -u <user> -p '<pass>' --get-sid` |
| List Domain Controllers | `nxc ldap <target> -u <user> -p '<pass>' --dc-list` |
| Enumerate users | `nxc ldap <target> -u <user> -p '<pass>' --users` |
| Export users | `nxc ldap <target> -u <user> -p '<pass>' --users-export users.txt` |
| Enumerate active users | `nxc ldap <target> -u <user> -p '<pass>' --active-users` |
| Enumerate groups | `nxc ldap <target> -u <user> -p '<pass>' --groups` |
| Enumerate group members | `nxc ldap <target> -u <user> -p '<pass>' --groups '<group>'` |
| Enumerate computers | `nxc ldap <target> -u <user> -p '<pass>' --computers` |
| Enumerate OUs | `nxc ldap <target> -u <user> -p '<pass>' --ous` |
| Query LDAP | `nxc ldap <target> -u <user> -p '<pass>' --query '<filter>' '<attributes>'` |
| Check SMB | `nxc smb <target>` |

---

## 18. Knowledge Check

Answer these questions before completing the lab.

1. What is the primary purpose of LDAP in Active Directory?
2. What is the difference between LDAP and LDAPS?
3. What information does a Domain SID identify?
4. What is the purpose of a Domain Controller?
5. What is the difference between a user object and a computer object?
6. What does the `memberOf` attribute represent?
7. What is a Distinguished Name?
8. Why should enabled accounts not automatically be considered usable credentials?
9. Why is group membership important during an assessment?
10. Why should LDAP and SMB results be correlated?
11. What is the purpose of an Organizational Unit?
12. Why must the installed NetExec version be checked before using protocol options?

### Completion Criteria

- [ ] Domain Controller identified.
- [ ] LDAP connectivity verified.
- [ ] Domain SID recorded.
- [ ] Domain users enumerated.
- [ ] Active user information reviewed.
- [ ] Domain groups enumerated.
- [ ] Group membership inspected.
- [ ] Computer accounts enumerated.
- [ ] Organizational Units reviewed.
- [ ] At least one focused LDAP query completed.
- [ ] LDAP and SMB observations compared.
- [ ] Results stored in the assessment workspace.
- [ ] Report completed.

---

## 19. References

- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — LDAP Authentication: https://www.netexec.wiki/ldap-protocol/authentication
- NetExec — Enumerate Domain Users: https://www.netexec.wiki/ldap-protocol/enumerate-users
- NetExec — Query LDAP: https://www.netexec.wiki/ldap-protocol/query-ldap
- NetExec — LDAP Protocol Implementation: https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

**Lab 20 Complete — Active Directory Enumeration**

You have completed the directory-enumeration workflow and established an inventory of the domain's major objects and relationships.