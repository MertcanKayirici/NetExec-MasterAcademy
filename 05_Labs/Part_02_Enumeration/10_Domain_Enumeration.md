# Lab 10 — Domain Enumeration

> **NetExec Master Academy**  
> **Part:** 02 — Enumeration  
> **Protocols:** SMB / LDAP  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Discover Active Directory domain information, identify domain infrastructure, and understand the relationship between domain controllers, computers, users, and domain policies.

---

## 1. Lab Objectives

Domain enumeration is the process of collecting information about an Active Directory environment.

In this lab, you will learn how to:

- Identify the domain associated with a Windows system.
- Understand Active Directory domain structure.
- Identify domain controllers.
- Enumerate domain users and groups.
- Identify domain-joined computers.
- Understand domain SID information.
- Inspect domain password policies.
- Understand SMB and LDAP enumeration differences.
- Document domain infrastructure and security observations.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Domain discovery | Identify the target's domain |
| Domain controller discovery | Understand how to identify DCs |
| Domain information | Understand domain identity and structure |
| User enumeration | Identify domain user information |
| Group enumeration | Understand domain group information |
| Computer enumeration | Identify domain computer accounts |
| Password policy | Inspect domain password policy |
| Domain SID | Understand domain security identifiers |
| Documentation | Produce a domain inventory |

---

## 2. Active Directory Fundamentals

**Active Directory Domain Services (AD DS)** is Microsoft's directory service for managing identities, computers, groups, and resources in Windows domain environments.

It provides centralized authentication and authorization.

### Core Components

| Component | Description |
|---|---|
| Domain | Administrative and security boundary for directory objects |
| Domain Controller | Server running AD DS and providing domain services |
| Forest | One or more domains sharing a common directory structure |
| Tree | Hierarchical collection of domains |
| Organizational Unit (OU) | Container used to organize directory objects |
| User | Human or service identity |
| Group | Collection of security principals |
| Computer | Domain-joined machine identity |
| Group Policy | Centralized configuration management |

### Simplified Active Directory Structure

```text
                    Forest
                       |
                 corp.local
                       |
                Domain Controller
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Users        Groups      Computers
          |            |            |
          +------------+------------+
                       |
                       v
                Organizational Units
                       |
                       v
                Domain Resources
```

This is a conceptual diagram. Actual Active Directory structures can contain multiple domains, sites, OUs, and domain controllers.

---

## 3. Common Active Directory Ports

Understanding the ports used by Active Directory helps identify the services required for domain operations.

| Port | Protocol | Service |
|---:|---|---|
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 135 | TCP | RPC Endpoint Mapper |
| 139 | TCP | NetBIOS Session Service |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB |
| 464 | TCP/UDP | Kerberos Password Change |
| 636 | TCP | LDAPS |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog over SSL |
| 9389 | TCP | Active Directory Web Services |

Not every domain controller exposes every service to every network segment.

### Important Services

- **DNS:** Resolves domain names and helps locate domain services.
- **Kerberos:** Provides ticket-based authentication.
- **LDAP:** Provides directory access and queries.
- **SMB:** Supports file sharing and other Windows network operations.
- **Global Catalog:** Supports forest-wide directory searches.

---

## 4. Domain Discovery Through SMB

A basic NetExec SMB connection can reveal domain-related information.

### 4.1 Single Target

```bash
nxc smb <authorized_target>
```

### 4.2 Multiple Targets

```bash
nxc smb <authorized_target_range>
```

### 4.3 Example Output

```text
SMB  192.0.2.10  445  DC01  Windows Server
[*] Windows Server
(name:DC01)
(domain:CORP)
(signing:True)
```

This is illustrative output.

### Information to Record

| Field | Description |
|---|---|
| IP address | Target network address |
| Hostname | Computer name |
| Domain | Domain associated with the target |
| Operating system | Detected operating system |
| Signing | SMB signing information |
| SMB service | Availability of SMB |

### Analysis Questions

1. Does the target belong to a domain?
2. What is the domain name?
3. Does the hostname suggest a domain controller?
4. Is SMB signing enabled or required?
5. What additional evidence is needed to confirm the target's role?

A hostname such as `DC01` is only an indicator. It does not independently prove that the machine is a domain controller.

---

## 5. Identifying Domain Controllers

A Domain Controller (DC) provides authentication and directory services for an Active Directory domain.

Domain controllers are important infrastructure components.

### Common Indicators

- Hostnames such as `DC01` or `AD01`.
- Active Directory-related DNS records.
- LDAP service availability.
- Kerberos service availability.
- Domain controller-specific server roles.

### 5.1 DNS SRV Records

Active Directory uses DNS service records to advertise domain services.

Examples of important records:

| Record | Purpose |
|---|---|
| `_ldap._tcp.dc._msdcs.<domain>` | LDAP domain controller discovery |
| `_kerberos._tcp.<domain>` | Kerberos service discovery |
| `_ldap._tcp.<domain>` | LDAP service discovery |

### 5.2 Query Domain Controller Records

From a Linux lab machine:

```bash
dig SRV _ldap._tcp.dc._msdcs.<lab_domain>
```

Query Kerberos service records:

```bash
dig SRV _kerberos._tcp.<lab_domain>
```

Alternative using `nslookup`:

```bash
nslookup -type=SRV _ldap._tcp.dc._msdcs.<lab_domain>
```

### 5.3 Record the Results

| Field | Value |
|---|---|
| Domain | |
| Domain Controller FQDN | |
| Domain Controller IP | |
| LDAP Service | |
| Kerberos Service | |
| DNS Server | |

### Important Note

DNS SRV records can help identify domain controllers, but DNS configuration and network access determine which records are returned.

---

## 6. SMB vs LDAP Domain Enumeration

NetExec supports multiple protocols for interacting with Windows domain infrastructure.

SMB and LDAP provide different types of access to domain information.

### SMB Enumeration

SMB is useful for:

- Identifying Windows hosts.
- Inspecting SMB server information.
- Enumerating accessible shares.
- Enumerating domain users through supported SMB methods.
- Inspecting account and group-related information where permitted.

### LDAP Enumeration

LDAP is useful for querying directory objects directly.

It can provide access to information about:

- Users
- Groups
- Computers
- Organizational Units
- Domain properties
- Directory attributes
- Domain relationships

### Comparison

| Feature | SMB | LDAP |
|---|---|---|
| Host discovery | Yes | Not its primary purpose |
| Share enumeration | Yes | No |
| Domain user information | Supported methods | Direct directory queries |
| Domain group information | Supported methods | Direct directory queries |
| OU enumeration | Limited | Supported |
| Directory attributes | Limited | Extensive |
| Domain SID information | Method-dependent | Supported methods |

For detailed Active Directory directory enumeration, LDAP is generally the more appropriate protocol.

---

## 7. Domain User Enumeration

Domain user enumeration identifies user objects associated with the domain.

### 7.1 SMB Method

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### 7.2 Export Domain Users

NetExec supports exporting enumerated domain users:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--users-export users.txt
```

Check your installed version for the exact supported options:

```bash
nxc smb --help
```

### 7.3 LDAP Method

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### 7.4 Analysis

Record:

- Usernames
- Account descriptions
- Available account attributes
- Account status, when returned
- Domain context

Do not assume that every account in the domain is visible to every authenticated user.

---

## 8. Domain Group Enumeration

Domain groups organize identities and control access to domain resources.

For detailed group enumeration, NetExec's LDAP protocol provides dedicated functionality.

### 8.1 LDAP Group Enumeration

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

### 8.2 Domain Group Analysis

Important groups include:

| Group | Purpose |
|---|---|
| Domain Admins | Domain-level administration |
| Domain Users | Standard domain users |
| Domain Computers | Domain computer accounts |
| Domain Controllers | Domain controller computer accounts |
| Enterprise Admins | Forest-level administration |
| Schema Admins | Directory schema administration |
| Group Policy Creator Owners | Group Policy creation and ownership |

### 8.3 Questions

1. Which privileged groups exist?
2. Which groups contain administrative identities?
3. Are there unexpected group memberships?
4. Are service accounts assigned unnecessary privileges?
5. Are group descriptions exposing unnecessary information?

Group existence does not establish that a particular user belongs to the group. Membership must be evaluated separately.

---

## 9. Domain Computer Enumeration

Active Directory stores computer objects representing domain-joined machines.

These objects have computer accounts and are commonly identified by a trailing `$` in their account names.

Example:

```text
DC01$
FILE01$
WORKSTATION01$
```

### 9.1 LDAP Computer Enumeration

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--computers
```

### 9.2 Information to Record

| Field | Description |
|---|---|
| Computer name | Machine identity |
| DNS hostname | Fully qualified hostname, when available |
| Operating system | OS attribute, when available |
| Domain | Associated domain |
| Account status | Enabled or disabled, when available |

### 9.3 Computer Inventory

| Computer | Type | Operating System | Notes |
|---|---|---|---|
| DC01 | Domain Controller | | |
| FILE01 | File Server | | |
| WORKSTATION01 | Workstation | | |
| SQL01 | Database Server | | |

This is an example inventory structure. Verify machine roles independently.

---

## 10. Domain SID Enumeration

A Security Identifier (SID) uniquely identifies a security principal.

An Active Directory domain has a domain SID.

Individual domain users and groups have SIDs derived from that domain SID with their own RID values.

### SID Structure

```text
S-1-5-21-<domain-part-1>-<domain-part-2>-<domain-part-3>-<RID>
```

### Example

```text
S-1-5-21-111111111-222222222-333333333-1105
```

In this illustrative example:

- `S-1-5-21` identifies the general domain SID structure.
- The three numeric components identify the domain SID.
- `1105` is the RID of the individual principal.

### 10.1 LDAP Domain SID

NetExec supports domain SID discovery through LDAP:

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--domain-id
```

### 10.2 Record the Result

| Field | Value |
|---|---|
| Domain | |
| Domain SID | |
| Domain Controller | |
| Enumeration Method | LDAP |

### Why Domain SID Matters

Domain SIDs help distinguish security principals belonging to different domains.

They are useful for:

- Identifying domain security principals.
- Understanding user and group SID structures.
- Interpreting RID values.
- Analyzing domain identity information.

A SID is an identifier, not an authentication secret.

---

## 11. Domain Password Policy Enumeration

Domain password policies define rules related to passwords and account lockout behavior.

NetExec supports password policy enumeration through SMB.

### 11.1 SMB Password Policy

```bash
nxc smb <domain_controller_fqdn> \
-u <lab_username> \
-p '<lab_password>' \
--pass-pol
```

### 11.2 Anonymous Policy Query

Some configurations may allow limited policy information to be retrieved without credentials.

Only test this in an authorized lab:

```bash
nxc smb <domain_controller_fqdn> \
-u '' \
-p '' \
--pass-pol
```

### 11.3 Important Policy Attributes

| Attribute | Description |
|---|---|
| Minimum password length | Minimum required password length |
| Password history length | Number of previous passwords remembered |
| Maximum password age | Maximum password lifetime |
| Minimum password age | Minimum time before changing a password |
| Password complexity | Complexity requirement |
| Lockout threshold | Failed attempts before lockout |
| Lockout duration | How long the account remains locked |
| Reset lockout counter | Time before failed-attempt counter resets |

### 11.4 Security Analysis

Evaluate whether the policy:

- Enforces suitable password requirements.
- Avoids unnecessarily short passwords.
- Uses appropriate account lockout controls.
- Aligns with current organizational security standards.
- Is consistent with the domain's identity security strategy.

### Important Distinction

A domain password policy may not be the only policy affecting accounts.

Fine-Grained Password Policies (PSOs) can apply different password and lockout settings to specific users or groups.

Do not assume that the default domain policy applies identically to every account.

---

## 12. LDAP Domain Enumeration

LDAP provides direct access to Active Directory directory objects.

### 12.1 Basic LDAP Connection

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>'
```

### 12.2 LDAP Help

```bash
nxc ldap --help
```

### 12.3 List LDAP Modules

```bash
nxc ldap -L
```

### 12.4 Inspect a Module's Options

```bash
nxc ldap -M <module_name> --options
```

Use only modules relevant to the authorized exercise.

### Common LDAP Enumeration Areas

| Area | Information |
|---|---|
| Users | User identities and attributes |
| Groups | Group objects and memberships |
| Computers | Domain-joined systems |
| OUs | Directory organization |
| Domain SID | Domain identity |
| Password policy | Password and lockout configuration |
| Trusts | Relationships between domains |
| Delegation | Delegation-related configuration |

This lab introduces the core concepts. More specialized LDAP operations are covered in later sections of the academy.

---

## 13. Practical Exercises

All exercises must be performed against your isolated Active Directory lab.

### Exercise 01 — Discover the Domain

**Objective:** Identify the domain associated with an SMB target.

```bash
nxc smb <authorized_target>
```

Record:

- Target IP
- Hostname
- Domain
- Operating system
- SMB signing information

### Exercise 02 — Discover Domain Controllers

**Objective:** Identify domain controller DNS records.

```bash
dig SRV _ldap._tcp.dc._msdcs.<lab_domain>
```

```bash
dig SRV _kerberos._tcp.<lab_domain>
```

Record:

- Domain controller hostname
- IP address
- LDAP service
- Kerberos service

### Exercise 03 — Enumerate Domain Users

**Objective:** Identify domain user objects.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

Record:

- Returned user accounts
- Available attributes
- Account descriptions
- Enumeration limitations

### Exercise 04 — Enumerate Domain Groups

**Objective:** Identify domain groups.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

Classify:

- Standard groups
- Administrative groups
- Service-related groups
- Custom organizational groups

### Exercise 05 — Enumerate Domain Computers

**Objective:** Identify domain computer objects.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--computers
```

Create a computer inventory.

### Exercise 06 — Retrieve Domain SID

**Objective:** Understand the domain SID.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--domain-id
```

Record the domain SID and explain its structure.

### Exercise 07 — Inspect Password Policy

**Objective:** Retrieve the domain password policy.

```bash
nxc smb <domain_controller_fqdn> \
-u <lab_username> \
-p '<lab_password>' \
--pass-pol
```

Record:

- Minimum password length
- Password history
- Maximum password age
- Password complexity
- Account lockout threshold
- Lockout duration

### Exercise 08 — Build a Domain Inventory

**Objective:** Combine the information gathered in previous exercises.

| Category | Information |
|---|---|
| Domain | |
| Domain SID | |
| Domain Controllers | |
| Users | |
| Groups | |
| Computers | |
| Password Policy | |
| DNS Records | |
| LDAP Availability | |
| Kerberos Availability | |

---

## 14. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Domain not detected | Incorrect target or network configuration | Verify SMB output |
| LDAP connection failed | Port 389 unavailable or incorrect DC | Verify network and LDAP service |
| Kerberos errors | DNS or time synchronization problem | Check domain DNS and system time |
| Domain users unavailable | Insufficient permissions or query restrictions | Verify authentication |
| Domain groups unavailable | Incorrect protocol or option | Check LDAP help |
| Computer enumeration incomplete | Directory permissions or filtering | Record limitations |
| Domain SID unavailable | LDAP query restrictions | Verify account and target |
| Password policy unavailable | SMB access or permission restriction | Verify DC connectivity |
| DC DNS lookup fails | Incorrect DNS server or domain | Verify resolver configuration |

### DNS Troubleshooting

Check domain resolution:

```bash
nslookup <lab_domain>
```

Check the domain controller hostname:

```bash
nslookup <domain_controller_fqdn>
```

Check LDAP connectivity:

```bash
nc -vz <domain_controller_fqdn> 389
```

Check Kerberos connectivity:

```bash
nc -vz <domain_controller_fqdn> 88
```

A successful TCP connection does not prove that authentication or directory queries will succeed.

### Time Synchronization

Kerberos authentication is sensitive to clock differences.

Check the local system time:

```bash
date
```

Compare it with the domain controller's time using an authorized lab method.

---

## 15. Recommended Domain Enumeration Workflow

Use this sequence when performing a basic Active Directory assessment.

```text
1. Confirm assessment scope
          |
          v
2. Identify Windows hosts
          |
          v
3. Discover domain name
          |
          v
4. Identify domain controllers
          |
          v
5. Verify DNS and LDAP
          |
          v
6. Enumerate domain users
          |
          v
7. Enumerate domain groups
          |
          v
8. Enumerate computers
          |
          v
9. Retrieve domain SID
          |
          v
10. Inspect password policy
          |
          v
11. Analyze domain structure
          |
          v
12. Document findings
```

### Suggested Evidence Structure

```text
evidence/
└── lab-10-domain-enumeration/
    ├── 01-domain-discovery.txt
    ├── 02-domain-controller-discovery.txt
    ├── 03-domain-users.txt
    ├── 04-domain-groups.txt
    ├── 05-domain-computers.txt
    ├── 06-domain-sid.txt
    ├── 07-password-policy.txt
    └── findings.md
```

Do not store passwords, hashes, tokens, or private keys in evidence files.

---

## 16. Security Recommendations

| Observation | Recommended Action |
|---|---|
| Unnecessary privileged accounts | Apply least privilege |
| Excessive Domain Admin membership | Restrict privileged group membership |
| Unmanaged service accounts | Use managed service identities where appropriate |
| Weak password policy | Review and strengthen identity controls |
| Excessive account exposure | Restrict directory information where appropriate |
| Unnecessary LDAP exposure | Apply network segmentation and access controls |
| Unmanaged domain computers | Maintain accurate device inventory |
| Poor DNS configuration | Secure and monitor domain DNS |
| Unreviewed domain trusts | Review trust relationships regularly |

### Assessment Principles

1. Do not assume every discovered domain account is active.
2. Do not assume every domain controller has identical configuration.
3. Distinguish domain objects from local machine objects.
4. Verify account and group membership.
5. Record enumeration limitations.
6. Avoid modifying domain configuration during discovery.
7. Protect collected directory information.

---

## 17. Reporting Template

```markdown
# Active Directory Domain Enumeration Report

## Assessment Information

- Date:
- Target Scope:
- NetExec Version:
- Assessment Environment:

## Domain Information

- Domain Name:
- Domain SID:
- Forest:
- Domain Functional Level:

## Domain Controllers

| Hostname | FQDN | IP Address | Services |
|---|---|---|---|
| | | | |

## Domain Users

- Total Enumerated:
- Administrative Accounts:
- Service Accounts:
- Other Accounts:

## Domain Groups

| Group | Purpose | Privilege Level |
|---|---|---|
| | | |

## Domain Computers

| Computer | Operating System | Role |
|---|---|---|
| | | |

## Password Policy

- Minimum Password Length:
- Password History:
- Maximum Password Age:
- Complexity:
- Lockout Threshold:
- Lockout Duration:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

Document unavailable information and access restrictions.

## Conclusion

Summarize the domain configuration and security observations.
```

Only report functional levels and other attributes when they have actually been verified.

---

## 18. Quick Reference

| Task | Command |
|---|---|
| SMB domain discovery | `nxc smb <target>` |
| SMB user enumeration | `nxc smb <target> -u <user> -p '<pass>' --users` |
| Export SMB users | `nxc smb <target> -u <user> -p '<pass>' --users-export users.txt` |
| LDAP connection | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>'` |
| LDAP user enumeration | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --users` |
| LDAP group enumeration | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --groups` |
| LDAP computer enumeration | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --computers` |
| Domain SID | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --domain-id` |
| Password policy | `nxc smb <dc> -u <user> -p '<pass>' --pass-pol` |
| LDAP help | `nxc ldap --help` |
| LDAP modules | `nxc ldap -L` |
| SMB help | `nxc smb --help` |
| LDAP SRV lookup | `dig SRV _ldap._tcp.dc._msdcs.<domain>` |
| Kerberos SRV lookup | `dig SRV _kerberos._tcp.<domain>` |

---

## 19. Lab Completion Checklist

```text
[ ] Understand Active Directory fundamentals.
[ ] Understand domains and forests.
[ ] Understand domain controllers.
[ ] Recognize common Active Directory ports.
[ ] Identify a domain through SMB.
[ ] Discover domain controllers through DNS.
[ ] Understand SMB and LDAP enumeration differences.
[ ] Enumerate domain users.
[ ] Enumerate domain groups.
[ ] Enumerate domain computers.
[ ] Retrieve domain SID information.
[ ] Inspect domain password policy.
[ ] Understand DNS and Kerberos dependencies.
[ ] Build a domain inventory.
[ ] Document security observations.
[ ] Complete the knowledge check.
```

### Final Lab Report

| Field | Value |
|---|---|
| Lab | 10 — Domain Enumeration |
| Domain | |
| Domain SID | |
| Domain Controllers | |
| Domain Users | |
| Domain Groups | |
| Domain Computers | |
| Password Policy | |
| DNS Configuration | |
| LDAP Availability | |
| Kerberos Availability | |
| Security Observations | |
| Limitations | |

---

## 20. Knowledge Check

Answer these questions before moving to Part 03.

1. What is Active Directory?
2. What is a domain controller?
3. What is the difference between a domain and a forest?
4. What is an Organizational Unit?
5. What is the purpose of DNS SRV records?
6. Which ports are commonly used by LDAP and Kerberos?
7. What is the difference between SMB and LDAP enumeration?
8. How can NetExec enumerate domain users through LDAP?
9. How can NetExec enumerate domain groups through LDAP?
10. What is a domain SID?
11. What is the purpose of a domain password policy?
12. What are Fine-Grained Password Policies?
13. Why is time synchronization important for Kerberos?
14. Why should domain controller identification be verified rather than inferred from a hostname?
15. What information should be included in a domain inventory?

---

## 21. References

- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec Wiki — LDAP Protocol](https://www.netexec.wiki/ldap-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/active-directory-domain-services-overview)
- [Microsoft Learn — Active Directory DNS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Microsoft Learn — Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)
- [Microsoft Learn — Password Policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy)

---

**Lab 10 Complete — Domain Enumeration**

**Part 02 Complete — Enumeration**

**Next Section:** `Part_03_Protocols_and_Modules/`

**Next Lab:** `11_SMB_Modules.md`

The next section moves beyond basic enumeration and introduces NetExec's protocol-specific modules, module discovery, arguments, and execution workflows.