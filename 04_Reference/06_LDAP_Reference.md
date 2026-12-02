# NetExec LDAP Protocol Reference

## 1. Overview

LDAP (Lightweight Directory Access Protocol) is a directory access protocol used to query and manage directory services.

In Windows Active Directory environments, LDAP provides access to information about:

- Domain users
- Security groups
- Computer accounts
- Organizational Units (OUs)
- Domain Controllers
- Domain password policies
- Trust relationships
- Service Principal Names (SPNs)
- Group Managed Service Accounts (gMSAs)
- Delegation configurations

NetExec provides LDAP functionality for authorized Active Directory assessments.

**Protocol command:**

```bash
nxc ldap <target> [options]
```

LDAP enumeration is particularly useful when assessing Active Directory environments because it exposes directory objects and their attributes through structured queries.

---

## 2. LDAP Protocol Basics

### 2.1 Common LDAP Ports

| Port | Protocol | Description |
|---|---|---|
| 389/TCP | LDAP | Standard LDAP |
| 636/TCP | LDAPS | LDAP over TLS |
| 3268/TCP | Global Catalog | Active Directory Global Catalog |
| 3269/TCP | Global Catalog over TLS | Secure Global Catalog |

### 2.2 LDAP and Active Directory

Active Directory stores directory objects in a hierarchical structure.

Common object types include:

| Object | Description |
|---|---|
| User | User account |
| Group | Security or distribution group |
| Computer | Domain-joined computer account |
| Organizational Unit | Administrative directory container |
| Domain | Active Directory domain |
| Domain Controller | Server hosting Active Directory Domain Services |
| Service Account | Account associated with an application or service |

### 2.3 Important LDAP Concepts

| Concept | Description |
|---|---|
| Distinguished Name (DN) | Unique directory object path |
| Relative Distinguished Name (RDN) | Name component within a DN |
| Base DN | Starting point for an LDAP search |
| Search Filter | Criteria used to select directory objects |
| Attribute | Property associated with an object |
| ObjectClass | Identifies an object's directory type |
| sAMAccountName | Windows account logon name |
| userPrincipalName | User principal name |
| objectSid | Security Identifier |
| memberOf | Group membership attribute |
| servicePrincipalName | Service Principal Name |

### 2.4 Example Distinguished Name

```text
CN=Administrator,CN=Users,DC=lab,DC=local
```

Interpretation:

- `CN=Administrator`: Common Name
- `CN=Users`: Container
- `DC=lab`: Domain component
- `DC=local`: Domain component

The corresponding domain name is:

```text
lab.local
```

---

## 3. Basic LDAP Commands

### 3.1 Display LDAP Help

```bash
nxc ldap --help
```

### 3.2 Basic LDAP Connection

```bash
nxc ldap <authorized_target>
```

### 3.3 Authenticate with a Password

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 3.4 Authenticate with a Domain Account

```bash
nxc ldap <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 3.5 Authenticate with an NTLM Hash

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 3.6 Kerberos Authentication

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k
```

### 3.7 Use an Existing Kerberos Cache

```bash
export KRB5CCNAME=<path_to_authorized_ccache>

nxc ldap <authorized_hostname> \
    --use-kcache
```

### 3.8 Disable Initial SMB Connection

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --no-smb
```

By default, NetExec may use an SMB connection to retrieve domain information.

`--no-smb` disables this initial SMB connection behavior.

This can be useful when SMB connectivity is unavailable but LDAP connectivity is permitted.

---

## 4. LDAP Authentication

### 4.1 Authentication Methods

| Method | Option | Description |
|---|---|---|
| Password | `-u` and `-p` | Username and password |
| NTLM Hash | `-H` | NTLM hash authentication |
| Kerberos | `-k` | Kerberos authentication |
| Ticket Cache | `--use-kcache` | Existing Kerberos ticket cache |
| Domain | `-d` | Domain context |
| AES Key | `-aesKey` | Kerberos AES key |
| Credential ID | `-id` | Credential stored in NetExec database |

### 4.2 Password Authentication

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.3 Hash Authentication

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.4 Kerberos Authentication

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k
```

### 4.5 Authentication Considerations

- Domain name resolution is important for LDAP operations.
- Kerberos authentication generally requires correct DNS and time synchronization.
- Use the domain controller hostname when Kerberos service resolution requires it.
- Authentication success does not imply directory write permissions.
- LDAP access depends on the permissions granted to the authenticated account.

---

## 5. Domain User Enumeration

### 5.1 Overview

User enumeration retrieves user objects from Active Directory.

This can reveal:

- Account names
- Password last-set timestamps
- Failed password attempt counters
- Descriptions
- Account status information

### 5.2 Enumerate All Domain Users

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users
```

### 5.3 Export Users to a File

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users-export users.txt
```

### 5.4 Enumerate Active Users

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --active-users
```

### 5.5 Compare User Enumeration Options

| Option | Description |
|---|---|
| `--users` | Enumerate domain user accounts |
| `--users-export` | Export enumerated usernames |
| `--active-users` | Enumerate accounts not marked as disabled |

An active account is not necessarily an account that is currently being used.

### 5.6 Important User Attributes

| Attribute | Description |
|---|---|
| `sAMAccountName` | Account logon name |
| `userPrincipalName` | User principal name |
| `displayName` | Display name |
| `description` | Account description |
| `pwdLastSet` | Last password change timestamp |
| `badPwdCount` | Failed password attempt counter |
| `userAccountControl` | Account configuration flags |
| `memberOf` | Group membership information |
| `objectSid` | Security Identifier |

---

## 6. Domain Group Enumeration

### 6.1 Overview

LDAP can enumerate domain groups and their membership.

Group enumeration is useful for understanding:

- Administrative group membership
- Security group structure
- Application access groups
- Nested group relationships
- Delegated permissions

### 6.2 Enumerate All Domain Groups

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --groups
```

### 6.3 Enumerate Members of a Specific Group

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --groups "Domain Admins"
```

### 6.4 Common Active Directory Groups

| Group | General Purpose |
|---|---|
| Domain Admins | Administrative privileges across the domain |
| Enterprise Admins | Forest-level administrative privileges |
| Schema Admins | Active Directory schema administration |
| Domain Users | Standard domain users |
| Domain Computers | Domain computer accounts |
| Account Operators | Account management privileges |
| Backup Operators | Backup-related privileges |
| Server Operators | Server administration privileges |
| Administrators | Local administrative group |

### 6.5 Group Enumeration Considerations

- Domain groups and local groups are different.
- Group membership may be nested.
- `memberOf` does not always represent every effective membership relationship.
- Primary group membership requires additional consideration.
- Administrative group membership should be reviewed alongside object permissions.

---

## 7. Computer Account Enumeration

### 7.1 Overview

Computer objects represent systems registered in Active Directory.

They can provide information about:

- Domain-joined systems
- Computer account names
- Domain infrastructure
- Server inventory
- Domain Controller discovery

### 7.2 Enumerate Domain Computers

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --computers
```

### 7.3 Computer Account Naming

Computer account names commonly end with `$`.

Example:

```text
WORKSTATION01$
SERVER01$
DC01$
```

### 7.4 Important Computer Attributes

| Attribute | Description |
|---|---|
| `sAMAccountName` | Computer account name |
| `dNSHostName` | Fully qualified DNS hostname |
| `operatingSystem` | Reported operating system |
| `operatingSystemVersion` | OS version |
| `lastLogon` | Last logon timestamp |
| `servicePrincipalName` | Registered service identifiers |
| `objectSid` | Computer security identifier |

Attribute availability depends on the directory configuration and permissions.

---

## 8. Organizational Unit Enumeration

### 8.1 Overview

Organizational Units (OUs) are directory containers used to organize users, computers, and other objects.

They are commonly used for:

- Administrative delegation
- Group Policy organization
- Department structures
- Computer management
- User management

### 8.2 Enumerate All OUs

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --ous
```

### 8.3 Enumerate Objects Within a Specific OU

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --ous "<ou_name>"
```

### 8.4 OU Example

```text
DC=lab,DC=local
│
├── OU=IT
│   ├── CN=Admin01
│   └── CN=Admin02
│
├── OU=HR
│   ├── CN=User01
│   └── CN=User02
│
└── OU=Servers
    ├── CN=SERVER01
    └── CN=SERVER02
```

### 8.5 Important Considerations

- An OU is not the same as a default AD container.
- Group Policy can be linked to OUs.
- Delegated permissions may differ between OUs.
- An OU's existence does not imply that its objects are accessible to every user.

---

## 9. Domain Controller Enumeration

### 9.1 Overview

Domain Controllers provide authentication and directory services for Active Directory.

Identifying them is important for understanding the domain infrastructure.

### 9.2 Enumerate Domain Controllers

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --dc-list
```

### 9.3 Information to Record

| Field | Description |
|---|---|
| Hostname | Domain Controller hostname |
| IP Address | Resolved network address |
| Domain | Associated domain |
| DNS Name | Fully qualified hostname |
| LDAP Port | Directory service port |

### 9.4 DNS Discovery

Active Directory uses DNS service records to advertise domain services.

An important record is:

```text
_ldap._tcp.dc._msdcs.<lab_domain>
```

This record can help identify LDAP domain controllers.

---

## 10. Domain SID Enumeration

### 10.1 Overview

A Security Identifier (SID) uniquely identifies a security principal.

A domain SID is the common prefix used by many domain user and group SIDs.

### 10.2 Retrieve the Domain SID

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --get-sid
```

### 10.3 SID Structure

Example:

```text
S-1-5-21-111111111-222222222-333333333-500
```

| Component | Meaning |
|---|---|
| `S` | SID identifier |
| `1` | SID revision |
| `5` | Identifier authority |
| `21` | Domain or machine identifier |
| Remaining values | Domain-specific identifier components |
| `500` | Relative Identifier (RID) |

### 10.4 Common RIDs

| RID | Account |
|---|---|
| 500 | Built-in Administrator |
| 501 | Guest |
| 502 | KRBTGT |
| 512 | Domain Admins |
| 513 | Domain Users |
| 514 | Domain Guests |
| 515 | Domain Computers |
| 516 | Domain Controllers |

RIDs identify well-known accounts and groups when combined with the relevant domain SID.

---

## 11. LDAP Query

### 11.1 Overview

NetExec supports direct LDAP searches through the `--query` option.

This provides a flexible way to retrieve directory attributes using LDAP search filters.

### 11.2 Basic Syntax

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "<ldap_filter>" "<attribute_list>"
```

### 11.3 Query a Specific User

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(sAMAccountName=<lab_username>)" "sAMAccountName"
```

### 11.4 Retrieve Multiple Attributes

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(sAMAccountName=<lab_username>)" \
    "sAMAccountName displayName description memberOf"
```

### 11.5 Query All User Objects

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(&(objectCategory=person)(objectClass=user))" \
    "sAMAccountName displayName"
```

### 11.6 Query Disabled Accounts

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=2))" \
    "sAMAccountName userAccountControl"
```

### 11.7 Query Objects with Descriptions

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(&(objectCategory=person)(description=*))" \
    "sAMAccountName description"
```

### 11.8 Query Administrative Count

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(adminCount=1)" \
    "sAMAccountName adminCount"
```

### 11.9 Query Notes

- LDAP filters determine which objects are returned.
- Attribute names determine which object properties are displayed.
- An empty attribute argument can be used when the goal is to request the default result behavior supported by the command.
- Returned attributes are not automatically interpreted or normalized by NetExec.
- LDAP query results depend on directory permissions.

---

## 12. LDAP Filter Reference

LDAP filters provide a structured way to select directory objects.

### 12.1 Comparison Operators

| Operator | Meaning |
|---|---|
| `=` | Equality |
| `=*` | Attribute exists |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `~=` | Approximate match |

### 12.2 Logical Operators

| Operator | Meaning |
|---|---|
| `&` | AND |
| `\|` | OR |
| `!` | NOT |

### 12.3 Filter Examples

Find a user:

```text
(sAMAccountName=administrator)
```

Find objects with a description:

```text
(description=*)
```

Find user objects:

```text
(&(objectCategory=person)(objectClass=user))
```

Find computer objects:

```text
(objectCategory=computer)
```

Find groups:

```text
(objectCategory=group)
```

Find objects with a specific SPN:

```text
(servicePrincipalName=*)
```

Find objects with an administrative count:

```text
(adminCount=1)
```

### 12.4 Bitwise Matching Rule

Active Directory supports matching rules for bitwise operations.

Example: identify disabled accounts.

```text
(userAccountControl:1.2.840.113556.1.4.803:=2)
```

The matching rule OID:

```text
1.2.840.113556.1.4.803
```

represents a bitwise AND matching rule.

---

## 13. Domain Password Policy

### 13.1 Overview

Password policy controls how domain accounts manage passwords and account lockouts.

### 13.2 Retrieve Domain Password Policy

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --pass-pol
```

### 13.3 Important Password Policy Attributes

| Attribute | Description |
|---|---|
| `minPwdLength` | Minimum password length |
| `pwdHistoryLength` | Password history length |
| `maxPwdAge` | Maximum password age |
| `minPwdAge` | Minimum password age |
| `lockoutThreshold` | Failed attempts before lockout |
| `lockoutDuration` | Lockout duration |
| `lockOutObservationWindow` | Failed-attempt counter reset window |
| `pwdProperties` | Password policy flags |

### 13.4 Fine-Grained Password Policies

Active Directory can apply different password policies to different users and groups through Password Settings Objects (PSOs).

A domain-wide password policy result does not necessarily describe every user's effective password policy.

When reviewing a domain, consider:

- Default domain password policy
- Fine-grained password policies
- PSO precedence
- PSO application scope
- Direct and group-based assignments

---

## 14. Domain Trust Enumeration

### 14.1 Overview

Domain trusts allow authentication relationships between Active Directory domains.

Trust relationships can exist between:

- Domains in the same forest
- Different forests
- External domains
- Other directory environments

### 14.2 Enumerate Trusted Domains

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --trusted-for-delegation
```

**Important:** `--trusted-for-delegation` enumerates objects configured for unconstrained delegation. It is not a general domain trust enumeration option.

For domain trust discovery, inspect the LDAP trust objects with a query:

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(objectClass=trustedDomain)" \
    "name flatName trustDirection trustType trustAttributes"
```

### 14.3 Trust Direction

| Value | Meaning |
|---|---|
| 0 | Disabled |
| 1 | Inbound |
| 2 | Outbound |
| 3 | Bidirectional |

### 14.4 Important Trust Attributes

| Attribute | Description |
|---|---|
| `name` | Trusted domain name |
| `flatName` | NetBIOS-style domain name |
| `trustDirection` | Trust direction |
| `trustType` | Trust type |
| `trustAttributes` | Additional trust configuration |

### 14.5 Assessment Considerations

- Identify all trusted domains.
- Determine trust direction.
- Distinguish intra-forest and external trusts.
- Review trust filtering and security configuration.
- Do not assume that a trust automatically grants administrative access.

---

## 15. Delegation Enumeration

### 15.1 Overview

Kerberos delegation allows a service to act on behalf of a user when accessing another service.

Active Directory supports multiple delegation configurations.

### 15.2 Enumerate Unconstrained Delegation

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --trusted-for-delegation
```

### 15.3 Delegation Types

| Type | Description |
|---|---|
| Unconstrained Delegation | Allows a service to delegate credentials according to its configuration |
| Constrained Delegation | Restricts delegation to specified services |
| Resource-Based Constrained Delegation | Delegation permissions are controlled by the target resource |

### 15.4 Additional LDAP Options

Current NetExec versions provide delegation-related functionality such as:

```bash
nxc ldap --help
```

Review the installed version for options including:

- `--trusted-for-delegation`
- `--find-delegation`

### 15.5 Security Review

Delegation settings should be evaluated alongside:

- Account privileges
- Service Principal Names
- Service account configuration
- Domain Controller security
- Resource-based delegation permissions

---

## 16. gMSA Enumeration

### 16.1 Overview

Group Managed Service Accounts (gMSAs) are Active Directory accounts designed for service workloads.

Their passwords are managed by Active Directory rather than manually maintained by administrators.

### 16.2 Enumerate gMSA Accounts

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --gmsa
```

### 16.3 Security Considerations

Review:

- gMSA account names
- Service purpose
- Authorized password retrieval principals
- Group membership
- Service permissions
- Associated SPNs

Access to gMSA password material is controlled by Active Directory permissions.

Only perform password retrieval or related operations within an explicitly authorized assessment scope.

---

## 17. Administrative Count Enumeration

### 17.1 Overview

The `adminCount` attribute is associated with administrative protection behavior in Active Directory.

An object with `adminCount=1` has historically been associated with membership in protected administrative groups.

However, this attribute is not a definitive indicator of current administrative privileges.

### 17.2 Enumerate Objects with Admin Count

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --admin-count
```

### 17.3 Direct LDAP Query

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --query "(adminCount=1)" \
    "sAMAccountName distinguishedName adminCount"
```

### 17.4 Assessment Notes

- Check current group membership.
- Review object permissions.
- Identify stale administrative attributes.
- Do not treat `adminCount=1` as proof of current privileged access.

---

## 18. LDAP Security Assessment Features

NetExec provides additional LDAP-related assessment capabilities.

Inspect the installed version:

```bash
nxc ldap --help
```

Commonly available features include:

| Option | General Purpose |
|---|---|
| `--active-users` | Enumerate enabled user accounts |
| `--trusted-for-delegation` | Identify unconstrained delegation objects |
| `--find-delegation` | Identify delegation configurations |
| `--admin-count` | Enumerate objects with administrative count |
| `--gmsa` | Enumerate gMSA-related information |
| `--bloodhound` | Collect Active Directory relationship data |
| `--asreproast` | Assess accounts configured without Kerberos pre-authentication |
| `--kerberoasting` | Assess Kerberos service account exposure |

Some of these features perform sensitive security assessments and may generate credential-related output. Use them only in authorized environments.

---

## 19. BloodHound Collection

### 19.1 Overview

BloodHound analyzes Active Directory relationships and permissions.

It helps visualize:

- Users
- Groups
- Computers
- Sessions
- Group membership
- Object permissions
- Delegation
- Trust relationships
- Attack paths

### 19.2 Basic Collection

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --bloodhound
```

### 19.3 Specify Collection Methods

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --bloodhound \
    --collection <collection_methods>
```

Collection methods and output behavior depend on the installed BloodHound integration and NetExec configuration.

### 19.4 Typical Collection Categories

| Category | General Purpose |
|---|---|
| Group | Group membership |
| LocalAdmin | Local administrative relationships |
| Session | User sessions |
| Trusts | Domain trust relationships |
| ACL | Object permissions |
| ObjectProps | Directory object properties |
| Container | OU and container relationships |
| DCOnly | Domain Controller-focused collection |

### 19.5 Important Notes

- Verify BloodHound compatibility.
- Review collection permissions.
- Protect exported data.
- Avoid collecting unnecessary information.
- Treat relationship graphs as assessment evidence, not proof of exploitability.

---

## 20. LDAP Output and Logging

### 20.1 Save Output to a Log

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users \
    --log ldap-assessment.log
```

### 20.2 Export User Names

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users-export users.txt
```

### 20.3 Shell Output Redirection

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --computers | tee computers.txt
```

### 20.4 Evidence Checklist

Record:

- Domain name
- Domain Controller hostname
- Target IP
- LDAP port
- Authentication method
- Account used
- User enumeration results
- Group enumeration results
- Computer enumeration results
- OU structure
- Trust relationships
- Delegation settings
- Password policy
- Collection timestamp
- NetExec version

---

## 21. LDAP Command Quick Reference

| Task | Command |
|---|---|
| Help | `nxc ldap --help` |
| Basic connection | `nxc ldap <target>` |
| Password authentication | `-u <user> -p <password>` |
| Hash authentication | `-u <user> -H <hash>` |
| Kerberos | `-k` |
| Existing ticket | `--use-kcache` |
| Disable initial SMB connection | `--no-smb` |
| Enumerate users | `--users` |
| Export users | `--users-export <file>` |
| Enumerate active users | `--active-users` |
| Enumerate groups | `--groups` |
| Enumerate group members | `--groups "<group_name>"` |
| Enumerate computers | `--computers` |
| Enumerate OUs | `--ous` |
| Enumerate OU contents | `--ous "<ou_name>"` |
| Enumerate Domain Controllers | `--dc-list` |
| Retrieve domain SID | `--get-sid` |
| LDAP query | `--query "<filter>" "<attributes>"` |
| Password policy | `--pass-pol` |
| Unconstrained delegation | `--trusted-for-delegation` |
| Delegation discovery | `--find-delegation` |
| gMSA enumeration | `--gmsa` |
| Administrative count | `--admin-count` |
| BloodHound collection | `--bloodhound` |
| AS-REP assessment | `--asreproast` |
| Kerberos service account assessment | `--kerberoasting` |
| Save log | `--log <file>` |

---

## 22. LDAP Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| LDAP connection timeout | Network or firewall issue | Verify TCP 389 or 636 connectivity |
| Authentication failure | Invalid credentials | Verify username, password, and domain |
| Domain resolution failure | DNS configuration issue | Verify domain DNS records |
| Kerberos failure | Time or SPN mismatch | Verify hostname, DNS, and time |
| No users returned | Search permissions or incorrect target | Verify LDAP connectivity and account permissions |
| Group enumeration failure | LDAP access restrictions | Review directory permissions |
| Computer enumeration failure | Incorrect search scope or permissions | Verify target domain and query |
| Query returns no results | Invalid filter or attribute | Review LDAP filter syntax |
| TLS connection failure | Certificate or LDAPS configuration | Verify certificate trust and TLS configuration |
| BloodHound collection failure | Collector compatibility or permissions | Review installed versions and collection requirements |

### Diagnostic Commands

```bash
# Check installed NetExec version
nxc --version

# Display LDAP options
nxc ldap --help

# Test basic LDAP connectivity
nxc ldap <authorized_target>

# Test authenticated LDAP access
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'

# Enable debug output
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --debug
```

---

## 23. Best Practices

1. Identify the correct domain before LDAP enumeration.
2. Verify DNS resolution for the domain and Domain Controllers.
3. Prefer Kerberos when the environment and assessment scope support it.
4. Use dedicated lab credentials.
5. Distinguish user objects from computer objects.
6. Review nested group membership carefully.
7. Do not confuse OUs with groups.
8. Evaluate domain and fine-grained password policies separately.
9. Review trust direction and trust attributes.
10. Treat delegation configuration as a security-sensitive area.
11. Protect BloodHound collection data.
12. Avoid collecting unnecessary directory attributes.
13. Validate LDAP filters before running large queries.
14. Verify command options against the installed NetExec version.
15. Record evidence and assessment timestamps.

---

## 24. References

### Official NetExec Documentation

- [LDAP Protocol](https://www.netexec.wiki/ldap-protocol)
- [LDAP Authentication](https://www.netexec.wiki/ldap-protocol/authentication)
- [Enumerate Domain Users](https://www.netexec.wiki/ldap-protocol/enumerate-users)
- [Enumerate Domain Groups](https://www.netexec.wiki/ldap-protocol/enumerate-group-members)
- [Query LDAP](https://www.netexec.wiki/ldap-protocol/query-ldap)
- [Unconstrained Delegation](https://www.netexec.wiki/ldap-protocol/unconstrained-delegation)
- [Admin Count](https://www.netexec.wiki/ldap-protocol/admin-count)

### Source Code

- [NetExec LDAP Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Microsoft Documentation

- [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [LDAP Search Filters](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax)
- [Active Directory Schema](https://learn.microsoft.com/en-us/windows/win32/adsi/active-directory-schema)

---

## 25. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 06 - LDAP Reference |
| Document Type | Protocol Command Reference |
| Language | English |
| Protocol | LDAP |
| Default Port | TCP 389 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*