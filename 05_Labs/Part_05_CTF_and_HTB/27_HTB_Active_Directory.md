# Lab 27 — HTB Active Directory Enumeration

## 1. Lab Overview

Active Directory (AD) is a directory service used to manage users, computers, groups, authentication, and access within Windows domain environments.

In this lab, you will investigate an authorized Hack The Box Active Directory environment using NetExec.

The focus is on understanding the relationship between:

- Domain Controllers
- Domain users
- Domain groups
- Computer accounts
- Organizational Units (OUs)
- SMB and LDAP services
- Domain authentication

This lab focuses on enumeration and assessment. It does not require exploitation, credential extraction, password attacks, or unauthorized access.

### Learning Objectives

By completing this lab, you will be able to:

- Identify a Windows domain environment.
- Recognize common Domain Controller services.
- Determine domain information and SID.
- Enumerate domain users and groups.
- Enumerate domain computers.
- Identify Domain Controllers.
- Compare SMB and LDAP enumeration.
- Interpret Active Directory relationships.
- Document findings in a structured report.

### Required Tools

| Tool | Purpose |
|---|---|
| NetExec | SMB and LDAP enumeration |
| Nmap | Service discovery |
| DNS utilities | Domain and host resolution |
| Kerberos utilities | Protocol and environment verification |
| SMB client | Optional SMB inspection |
| Terminal | Command execution |

---

## 2. Understanding the Active Directory Environment

### 2.1 Active Directory Components

| Component | Description |
|---|---|
| Domain | Logical administrative boundary |
| Domain Controller (DC) | Server responsible for domain services |
| Domain User | User account managed by the domain |
| Domain Group | Collection of domain security principals |
| Computer Account | Identity assigned to a domain-joined computer |
| Organizational Unit | Container used to organize directory objects |
| Group Policy | Centralized configuration management |
| Domain SID | Security identifier associated with a domain |
| Forest | Collection of one or more related domains |
| Trust | Relationship that allows authentication across domains |

### 2.2 Common Active Directory Services

| Port | Service | Purpose |
|---:|---|---|
| 53 | DNS | Domain name resolution |
| 88 | Kerberos | Domain authentication |
| 135 | RPC | Remote procedure calls |
| 139 | NetBIOS | Legacy Windows networking |
| 389 | LDAP | Directory access |
| 445 | SMB | Windows file sharing |
| 464 | Kerberos Password Change | Password operations |
| 636 | LDAPS | LDAP over TLS |
| 3268 | Global Catalog | Forest-wide directory searches |
| 3269 | Global Catalog SSL | Encrypted Global Catalog access |

An individual domain controller may expose additional services. Port availability alone does not prove that a host is a Domain Controller.

---

## 3. Phase 1 — Prepare the HTB Environment

### 3.1 Define Lab Variables

Use the values supplied by the active HTB exercise.

```bash
export TARGET="<authorized_target>"
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASS="<lab_password>"
```

For environments where a Domain Controller hostname is provided:

```bash
export DC="<domain_controller_fqdn>"
```

Verify the variables:

```bash
echo "$TARGET"
echo "$DOMAIN"
echo "$DC"
```

Avoid displaying passwords in shared terminals, screenshots, or reports.

### 3.2 Verify Network Connectivity

```bash
ip route
```

```bash
ping -c 4 "$TARGET"
```

If the Domain Controller has a separate address:

```bash
ping -c 4 "$DC"
```

ICMP may be blocked. A failed ping does not necessarily mean the target is unavailable.

### 3.3 Verify Name Resolution

```bash
getent hosts "$DC"
```

Inspect the configured DNS resolver:

```bash
cat /etc/resolv.conf
```

If the lab requires a specific DNS server, verify that your environment is configured to use the appropriate authorized resolver.

---

## 4. Phase 2 — Discover Active Directory Services

Before using NetExec, identify the services exposed by the target.

### 4.1 Initial Nmap Scan

```bash
nmap -sV "$TARGET"
```

### 4.2 Active Directory Service Scan

```bash
nmap -sV -p 53,88,135,139,389,445,464,636,3268,3269 "$TARGET"
```

### 4.3 Interpret the Results

| Service | Possible Significance |
|---|---|
| DNS | May provide domain name resolution |
| Kerberos | Commonly associated with AD authentication |
| LDAP | May expose directory information |
| SMB | May expose Windows host and domain information |
| Global Catalog | May indicate a forest-wide directory service |

### 4.4 Create a Service Inventory

| Port | Service | State | Observation |
|---:|---|---|---|
| 53 | DNS | | |
| 88 | Kerberos | | |
| 135 | RPC | | |
| 389 | LDAP | | |
| 445 | SMB | | |
| 636 | LDAPS | | |
| 3268 | Global Catalog | | |
| 3269 | Global Catalog SSL | | |

Do not classify a machine as a Domain Controller based on one open port alone. Correlate multiple observations.

---

## 5. Phase 3 — Identify the Domain Controller

### 5.1 SMB Host Identification

```bash
nxc smb "$TARGET"
```

Depending on the target and permissions, NetExec may display:

- Hostname.
- Operating system information.
- Domain or workgroup.
- SMB signing information.
- SMB service availability.

### 5.2 LDAP Host Identification

```bash
nxc ldap "$TARGET"
```

LDAP enumeration can provide additional domain context when the service is available.

### 5.3 Domain Controller Identification

If the environment supports LDAP enumeration and you have authorized credentials:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --dc-list
```

This requests Domain Controller information for the current domain.

### 5.4 Retrieve the Domain SID

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --get-sid
```

The Domain SID is useful for understanding the security identity structure of the domain.

### 5.5 Record Domain Information

| Field | Result |
|---|---|
| Domain Name | |
| Domain SID | |
| Domain Controller | |
| Domain Controller IP | |
| Operating System | |
| DNS Server | |
| Kerberos Available | |
| LDAP Available | |

---

## 6. Phase 4 — DNS and Kerberos Context

DNS and Kerberos are important parts of an Active Directory environment.

### 6.1 DNS Resolution

```bash
getent hosts "$DC"
```

If `dig` is installed:

```bash
dig "$DOMAIN"
```

Query the Domain Controller's hostname:

```bash
dig "$DC"
```

### 6.2 Kerberos Service Discovery

Active Directory environments commonly publish service records.

```bash
dig SRV _ldap._tcp.dc._msdcs."$DOMAIN"
```

Kerberos service records can also be inspected:

```bash
dig SRV _kerberos._tcp."$DOMAIN"
```

These records can help identify domain services and relevant hostnames.

### 6.3 Kerberos Port Verification

```bash
nmap -sV -p 88 "$TARGET"
```

An open Kerberos port indicates that a Kerberos service is reachable. It does not, by itself, establish that authentication will succeed.

### 6.4 DNS and Kerberos Notes

Record:

- Domain DNS name.
- Domain Controller hostname.
- Resolved IP addresses.
- LDAP service records.
- Kerberos service availability.
- DNS resolution problems.

---

## 7. Phase 5 — Domain User Enumeration

Domain user enumeration helps establish which user objects exist in the directory.

### 7.1 LDAP User Enumeration

With authorized credentials:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

NetExec may return fields such as:

- Username.
- Password last-set information.
- Bad password count.
- Account description.

The returned attributes depend on the installed version and available directory permissions.

### 7.2 SMB User Enumeration

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

SMB and LDAP use different enumeration mechanisms. Their results may differ depending on permissions and the target configuration.

### 7.3 Compare the Results

| Attribute | LDAP | SMB |
|---|---|---|
| Usernames | | |
| Password last-set | | |
| Account descriptions | | |
| Bad password count | | |
| Enumeration successful | | |

### 7.4 User Inventory

| Username | Description | Password Last Set | Notes |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### 7.5 Important Considerations

- A listed account is not necessarily active.
- A user description is not proof of account privileges.
- A password timestamp does not reveal the password.
- A failed enumeration request does not prove that no users exist.
- Do not use the resulting list for unauthorized authentication attempts.

---

## 8. Phase 6 — Domain Group Enumeration

Groups help explain how permissions and administrative responsibilities are organized.

### 8.1 Enumerate Domain Groups

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 8.2 Enumerate a Specific Group

The exact argument format should be checked against the installed NetExec version.

A commonly supported form is:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups "Domain Admins"
```

### 8.3 SMB Group Enumeration

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 8.4 Common Active Directory Groups

| Group | General Purpose |
|---|---|
| Domain Admins | Domain-wide administrative privileges |
| Domain Users | General domain user membership |
| Domain Computers | Domain computer accounts |
| Domain Controllers | Domain Controller computer accounts |
| Enterprise Admins | Forest-level administrative responsibilities |
| Schema Admins | Active Directory schema administration |
| Account Operators | Delegated account-management responsibilities |
| Backup Operators | Backup-related privileges |
| Server Operators | Delegated server-management privileges |
| Administrators | Local administrative group on Windows systems |

Group names and memberships can differ between environments.

### 8.5 Group Inventory

| Group | Member Count | Important Observations |
|---|---:|---|
| Domain Admins | | |
| Domain Users | | |
| Domain Computers | | |
| Administrators | | |
| Other | | |

### 8.6 Why Group Membership Matters

Group membership provides context for understanding:

- Administrative responsibilities.
- Access boundaries.
- Delegated permissions.
- Domain organization.
- Potentially sensitive accounts.

A group name alone does not establish the effective permissions of every member. Nested groups and delegated access can affect the final permission model.

---

## 9. Phase 7 — Computer Account Enumeration

Computer accounts represent systems joined to the domain.

### 9.1 Enumerate Domain Computers

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --computers
```

### 9.2 Identify Important Systems

Look for naming patterns such as:

| Naming Pattern | Possible Role |
|---|---|
| DC01 | Domain Controller |
| FILE01 | File server |
| WEB01 | Web server |
| SQL01 | Database server |
| WS01 | Workstation |

These are examples only. Actual roles must be verified.

### 9.3 Computer Inventory

| Computer Name | DNS Hostname | Possible Role | Verified |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

### 9.4 Correlate Computer Information

Compare:

- Computer account names.
- DNS hostnames.
- Nmap service discovery.
- SMB host information.
- LDAP directory attributes.

This helps build a more accurate domain asset inventory.

---

## 10. Phase 8 — Organizational Unit Enumeration

Organizational Units are directory containers used to organize objects and apply administrative policies.

### 10.1 Why OUs Matter

OUs can organize:

- Users.
- Computers.
- Departments.
- Servers.
- Workstations.
- Administrative objects.

Their structure can reveal how an organization manages its domain.

### 10.2 OU Enumeration

NetExec versions may expose additional LDAP enumeration options for Organizational Units.

First inspect the installed help:

```bash
nxc ldap --help
```

If your installed version provides an OU enumeration option, use the exact syntax documented by that version.

### 10.3 LDAP Distinguished Names

An example distinguished name:

```text
CN=Alice,OU=IT,DC=example,DC=local
```

Components:

| Component | Meaning |
|---|---|
| CN | Common Name |
| OU | Organizational Unit |
| DC | Domain Component |

### 10.4 OU Documentation

| OU Name | Distinguished Name | Object Types | Notes |
|---|---|---|---|
| | | | |
| | | | |

Do not assume that an OU automatically represents a security boundary.

---

## 11. Phase 9 — Compare SMB and LDAP Enumeration

SMB and LDAP provide different perspectives on the same domain environment.

### 11.1 SMB Enumeration

SMB can help identify:

- Hostname.
- Operating system information.
- Domain context.
- Share availability.
- Share permissions.
- Domain user and group information where supported.

Example:

```bash
nxc smb "$TARGET"
```

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares
```

### 11.2 LDAP Enumeration

LDAP provides directory-oriented information.

Example:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 11.3 Comparison Table

| Information | SMB | LDAP |
|---|---|---|
| Host identification | Yes | Possible |
| Domain context | Yes | Yes |
| Domain users | Supported | Supported |
| Domain groups | Supported | Supported |
| Computer accounts | Supported in applicable versions | Supported |
| Share permissions | Yes | No |
| Directory structure | Limited | Directory-oriented |
| Domain SID | Available through supported operations | Available through supported operations |

### 11.4 Correlation Exercise

Compare the results of both protocols.

Questions:

1. Do both protocols identify the same domain?
2. Are the user counts identical?
3. Are the group results consistent?
4. Are there differences in returned attributes?
5. Which protocol provides the most useful information for each assessment objective?

Differences should be documented rather than automatically treated as errors.

---

## 12. Phase 10 — Analyze Active Directory Relationships

Enumeration becomes more useful when individual objects are connected.

### 12.1 User-to-Group Relationships

Example:

```text
User: alice
    |
    +---- Domain Users
    |
    +---- IT Support
```

This illustrates how a user can belong to multiple groups.

### 12.2 Computer-to-Domain Relationships

```text
Domain
  |
  +---- Domain Controllers
  |       |
  |       +---- DC01
  |
  +---- Domain Computers
          |
          +---- WS01
          |
          +---- FILE01
```

### 12.3 Build a Relationship Inventory

| Object | Relationship | Related Object | Evidence |
|---|---|---|---|
| User | Member of | Group | LDAP output |
| Computer | Joined to | Domain | LDAP output |
| Host | Provides | SMB | Nmap and NetExec |
| Host | Provides | LDAP | Nmap and NetExec |
| Domain | Managed by | Domain Controller | Directory evidence |

### 12.4 Relationship Analysis Principles

- Separate observed facts from assumptions.
- Record the source of each relationship.
- Distinguish direct from nested group membership.
- Verify host roles using multiple sources.
- Do not infer administrative access from naming conventions.

---

## 13. Phase 11 — Optional Directory Assessment Indicators

The following topics may appear in advanced Active Directory environments.

This lab introduces their meaning without performing credential attacks or changing directory configuration.

### 13.1 Password Policy

Password policies define account password requirements and related controls.

A supported NetExec operation may be available through:

```bash
nxc smb --help
```

If supported, inspect the `--pass-pol` option and use it only against the authorized lab target.

### 13.2 Account Configuration

Important account attributes can include:

- Account enabled or disabled state.
- Password last-set timestamp.
- Account description.
- Bad password count.
- Account expiration information.

Interpret each attribute in context.

### 13.3 Delegation

Delegation allows a service or account to act on behalf of another identity under specific conditions.

Relevant concepts include:

- Unconstrained delegation.
- Constrained delegation.
- Resource-based constrained delegation.

These configurations require careful review because their security implications depend on the surrounding permissions and service design.

### 13.4 Service Principal Names

A Service Principal Name (SPN) identifies a service instance associated with an account.

SPNs are useful for understanding service identities in Active Directory.

Their presence alone does not establish a vulnerability.

### 13.5 Group Policy

Group Policy centrally manages Windows configuration.

Examples of managed settings include:

- Password policies.
- Security settings.
- Software deployment.
- User restrictions.
- Computer configuration.

Group Policy assessment is outside the main scope of this introductory enumeration lab.

---

## 14. Evidence Collection and Reporting

Every important observation should have supporting evidence.

### 14.1 Suggested Directory Structure

```text
htb-lab-27/
├── discovery/
│   ├── nmap-services.txt
│   └── dns-records.txt
├── smb/
│   ├── smb-host.txt
│   └── smb-shares.txt
├── ldap/
│   ├── domain-info.txt
│   ├── users.txt
│   ├── groups.txt
│   └── computers.txt
├── notes.md
└── report.md
```

Create the directories:

```bash
mkdir -p htb-lab-27/{discovery,smb,ldap}
```

### 14.2 Save Nmap Results

```bash
nmap -sV -oN htb-lab-27/discovery/nmap-services.txt "$TARGET"
```

### 14.3 Save SMB Results

NetExec logging behavior can vary by version. Check the installed help before selecting the logging syntax.

```bash
nxc smb --help
```

### 14.4 Save LDAP Results

```bash
nxc ldap --help
```

Use supported output options if available. Otherwise, capture terminal output using a controlled logging method.

### 14.5 Evidence Quality

Good evidence should include:

- Target identifier.
- Date and time.
- Protocol.
- Command or operation performed.
- Relevant output.
- Interpretation.
- Limitations.

Avoid including plaintext passwords, private keys, or unrelated personal information.

---

## 15. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| LDAP connection fails | Port unavailable or filtering | Check TCP 389 and 636 |
| SMB connection fails | SMB unavailable or filtered | Check TCP 445 |
| Domain cannot be resolved | DNS configuration issue | Inspect `/etc/resolv.conf` |
| Kerberos errors | DNS, clock, or domain configuration mismatch | Verify hostname, resolver, and time |
| Authentication fails | Incorrect credentials or account context | Verify domain and username format |
| No users returned | Permission restrictions or incorrect domain | Review LDAP connection and account permissions |
| No groups returned | Directory query limitations | Check protocol help and authentication |
| Domain Controller not identified | Incomplete service discovery | Review LDAP, DNS, Kerberos, and SMB results |
| Target appears offline | Routing or VPN problem | Check network route and target status |
| Different SMB and LDAP results | Different query methods or permissions | Compare evidence and access context |

### 15.1 Verify NetExec Version

```bash
nxc --version
```

### 15.2 Review Protocol Help

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

### 15.3 Verify DNS

```bash
getent hosts "$DC"
```

### 15.4 Verify Time

Kerberos authentication is time-sensitive.

```bash
date -u
```

If the lab environment has a clock synchronization problem, resolve it using the environment's supported configuration before troubleshooting authentication further.

---

## 16. Practical Exercises

### Exercise 1 — Identify the Domain

Tasks:

1. Connect to the authorized HTB environment.
2. Identify the target address.
3. Scan the common Active Directory ports.
4. Identify SMB, LDAP, and Kerberos availability.
5. Record the likely domain environment.

Expected output:

- Port inventory.
- Service inventory.
- Initial domain assessment.

### Exercise 2 — Identify the Domain Controller

Tasks:

1. Perform SMB identification.
2. Perform LDAP identification.
3. Retrieve the Domain SID where permitted.
4. Identify the Domain Controller.
5. Compare DNS and service information.

Expected output:

- Domain name.
- Domain SID.
- Domain Controller hostname.
- Domain Controller address.

### Exercise 3 — Enumerate Users

Tasks:

1. Authenticate using credentials supplied by the exercise.
2. Enumerate domain users through LDAP.
3. Compare SMB user enumeration where available.
4. Record relevant user attributes.
5. Document differences between the results.

Expected output:

- User inventory.
- Enumeration comparison.

### Exercise 4 — Enumerate Groups

Tasks:

1. Enumerate domain groups.
2. Identify important administrative groups.
3. Record member counts where available.
4. Investigate relevant membership relationships.
5. Separate direct and nested membership observations.

Expected output:

- Group inventory.
- Membership observations.

### Exercise 5 — Enumerate Computers

Tasks:

1. Enumerate domain computer objects.
2. Record computer account names.
3. Compare computer names with discovered hosts.
4. Identify possible infrastructure roles.
5. Verify roles using available evidence.

Expected output:

- Domain computer inventory.
- Host correlation table.

### Exercise 6 — Build an AD Relationship Map

Tasks:

1. Select several enumerated users.
2. Identify their reported group memberships.
3. Select several computer objects.
4. Associate them with the domain.
5. Draw a simple relationship diagram.

Expected output:

- User-to-group relationships.
- Computer-to-domain relationships.
- Evidence references.

### Exercise 7 — Final Assessment Report

Tasks:

1. Consolidate all enumeration results.
2. Identify the Domain Controller.
3. Summarize domain users and groups.
4. Summarize computer objects.
5. Record service availability.
6. Document limitations and observations.

Expected output:

- Complete Active Directory enumeration report.

---

## 17. HTB Active Directory Report Template

```markdown
# HTB Active Directory Enumeration Report

## 1. Machine Information

- Machine Name:
- Target IP:
- Date:
- HTB Environment:
- NetExec Version:
- Nmap Version:

## 2. Domain Information

- Domain Name:
- Domain SID:
- Domain Controller:
- Domain Controller IP:
- DNS Server:

## 3. Service Discovery

| Port | Service | State | Notes |
|---|---|---|---|
| | | | |

## 4. SMB Enumeration

- Hostname:
- Operating System:
- Domain:
- SMB Signing:
- Shares:
- Access Results:

## 5. LDAP Enumeration

- Connection:
- Domain:
- Domain SID:
- Users:
- Groups:
- Computers:
- Organizational Units:

## 6. User Inventory

| Username | Description | Notes |
|---|---|---|
| | | |

## 7. Group Inventory

| Group | Member Count | Notes |
|---|---:|---|
| | | |

## 8. Computer Inventory

| Computer | DNS Hostname | Possible Role |
|---|---|---|
| | | |

## 9. Domain Relationships

- Important User-to-Group Relationships:
- Computer-to-Domain Relationships:
- Domain Controller Relationships:

## 10. Security Observations

1.
2.
3.

## 11. Limitations

- Unavailable services:
- Restricted enumeration:
- Missing evidence:

## 12. Conclusion

Summarize the domain structure, discovered objects,
available services, and important observations.
```

---

## 18. Knowledge Check

1. What is the primary responsibility of a Domain Controller?
2. What is the difference between LDAP and SMB?
3. Which port is commonly associated with Kerberos?
4. What is a Domain SID?
5. What is the purpose of a domain group?
6. What is a computer account?
7. What is an Organizational Unit?
8. Why should DNS be verified during an Active Directory assessment?
9. Does an open LDAP port prove that the host is a Domain Controller?
10. Why should SMB and LDAP enumeration results be compared?
11. What is a Service Principal Name?
12. Why does successful authentication not automatically imply administrative access?

### Suggested Answers

1. It provides domain services, including authentication and directory management.
2. LDAP accesses directory information; SMB provides file-sharing and related Windows networking functionality.
3. TCP/UDP 88.
4. A security identifier associated with the domain.
5. To organize identities and manage permissions.
6. An identity representing a computer in the domain.
7. A directory container used to organize objects and apply administrative policies.
8. Active Directory relies on DNS for service and domain discovery.
9. No. Additional evidence is needed.
10. The protocols expose different information and may have different access restrictions.
11. An identifier associated with a service instance and account.
12. Authentication confirms identity; authorization determines permitted actions.

---

## 19. Completion Checklist

### Environment
- [ ] HTB environment connected.
- [ ] Target scope verified.
- [ ] Domain and target variables configured.
- [ ] DNS resolution checked.
- [ ] Network connectivity verified.

### Discovery
- [ ] Active Directory ports scanned.
- [ ] SMB identified.
- [ ] LDAP identified.
- [ ] Kerberos identified.
- [ ] Domain Controller investigated.

### Enumeration
- [ ] Domain information collected.
- [ ] Domain SID retrieved where permitted.
- [ ] Domain users enumerated.
- [ ] Domain groups enumerated.
- [ ] Computer accounts enumerated.
- [ ] OU structure investigated where supported.
- [ ] SMB and LDAP results compared.

### Documentation
- [ ] User inventory prepared.
- [ ] Group inventory prepared.
- [ ] Computer inventory prepared.
- [ ] Relationships documented.
- [ ] Evidence saved.
- [ ] Limitations recorded.
- [ ] Final report completed.
- [ ] Knowledge check completed.

---

## 20. Quick Reference

| Goal | Command |
|---|---|
| SMB identification | `nxc smb <authorized_target>` |
| LDAP identification | `nxc ldap <authorized_target>` |
| LDAP domain SID | `nxc ldap <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --get-sid` |
| Domain Controller list | `nxc ldap <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --dc-list` |
| LDAP users | `nxc ldap <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --users` |
| LDAP groups | `nxc ldap <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups` |
| LDAP computers | `nxc ldap <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --computers` |
| SMB users | `nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --users` |
| SMB groups | `nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups` |
| SMB shares | `nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --shares` |
| DNS domain lookup | `dig <lab_domain>` |
| LDAP SRV lookup | `dig SRV _ldap._tcp.dc._msdcs.<lab_domain>` |
| Kerberos SRV lookup | `dig SRV _kerberos._tcp.<lab_domain>` |
| NetExec version | `nxc --version` |
| LDAP help | `nxc ldap --help` |
| SMB help | `nxc smb --help` |

---

## 21. References

- Hack The Box: https://www.hackthebox.com/
- Hack The Box Academy: https://academy.hackthebox.com/
- NetExec Documentation: https://www.netexec.wiki/
- NetExec SMB Enumeration: https://www.netexec.wiki/smb-protocol/enumeration
- NetExec LDAP Documentation: https://www.netexec.wiki/ldap-protocol
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- Microsoft Active Directory Documentation: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/
- Microsoft LDAP Documentation: https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-adsi-provider

Command availability and syntax may differ between NetExec releases. Always verify the installed version's protocol-specific help before running a command.

---

**Lab 27 Complete — HTB Active Directory Enumeration**

You have completed the introductory Active Directory enumeration workflow.

You can now identify domain services, investigate Domain Controllers, enumerate directory objects, compare SMB and LDAP results, and document domain relationships.

The next lab introduces NetExec usage in TryHackMe training environments.