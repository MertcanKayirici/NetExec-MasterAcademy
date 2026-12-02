# 14 - LDAP Protocol

> **NetExec Master Academy — Course 14**

---

## 1. Introduction

LDAP (Lightweight Directory Access Protocol) is a network protocol used to access and manage directory information.

In Windows environments, LDAP is commonly associated with Active Directory.

Active Directory stores information about objects such as:

- Users
- Groups
- Computers
- Organizational Units
- Domains
- Security policies
- Directory attributes

LDAP allows clients and applications to communicate with directory services and retrieve information about these objects.

NetExec supports LDAP operations, making it possible to authenticate against directory services and perform authorized directory enumeration.

General command structure:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

**Lesson objective:** Understand LDAP fundamentals, identify its network ports, examine its relationship with Active Directory, and learn how NetExec communicates with LDAP services.

---

## 2. What Is LDAP?

LDAP is a protocol designed for accessing and managing directory services.

A directory service organizes information into a hierarchical structure.

Unlike a traditional relational database, a directory service is optimized for storing and retrieving directory objects and their attributes.

### Directory Structure

A simplified Active Directory structure:

```text
Domain: example.local
        |
        +-- Users
        |     |
        |     +-- Administrator
        |     +-- User01
        |     +-- User02
        |
        +-- Groups
        |     |
        |     +-- Domain Admins
        |     +-- Domain Users
        |
        +-- Computers
        |     |
        |     +-- SERVER01
        |     +-- WORKSTATION01
        |
        +-- Organizational Units
              |
              +-- IT
              +-- Finance
              +-- HR
```

LDAP provides a standardized way to access information stored in this directory.

### Common LDAP Operations

| Operation | Description |
|---|---|
| Bind | Establishes an LDAP session and authentication context |
| Search | Searches directory objects |
| Compare | Checks whether an attribute has a specified value |
| Add | Creates a directory entry |
| Modify | Changes an existing directory entry |
| Delete | Removes a directory entry |
| Unbind | Closes the LDAP session |

The operations available to a client depend on its permissions and the directory configuration.

---

## 3. LDAP and Active Directory

Active Directory Domain Services (AD DS) is Microsoft's directory service for Windows domain environments.

LDAP is one of the protocols used to communicate with Active Directory.

### Relationship Between LDAP and Active Directory

```text
Client Application
       |
       v
LDAP Protocol
       |
       v
Active Directory Domain Controller
       |
       v
Directory Database
       |
       +-- Users
       +-- Groups
       +-- Computers
       +-- Organizational Units
       +-- Other Directory Objects
```

A domain controller provides directory services and processes LDAP requests.

### Important Components

| Component | Description |
|---|---|
| Active Directory | Microsoft's directory service |
| AD DS | Active Directory Domain Services |
| Domain Controller | Server that provides domain services |
| LDAP | Protocol used to access directory information |
| Directory Object | An entry stored in the directory |
| Attribute | A property associated with an object |

### LDAP vs Active Directory

LDAP and Active Directory are not the same thing.

- LDAP is a communication protocol.
- Active Directory is a directory service.
- Active Directory supports LDAP communication.
- LDAP can also be used with other directory implementations.

---

## 4. LDAP Ports

LDAP uses specific network ports depending on the connection type.

The most important ports in Active Directory environments are:

| Port | Protocol | Description |
|---|---|---|
| 389 | TCP | Standard LDAP |
| 389 | UDP | LDAP-related directory services and DC Locator traffic |
| 636 | TCP | LDAP over SSL/TLS (LDAPS) |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog over SSL/TLS |

### Port 389 — LDAP

Port 389 is the standard LDAP port.

It is commonly used for LDAP communication with domain controllers.

Example:

```text
LDAP Server: dc01.example.local
Port: 389
Protocol: TCP
```

### Port 636 — LDAPS

Port 636 is used for LDAP over SSL/TLS.

LDAPS establishes an encrypted connection between the client and the directory server.

Example:

```text
LDAP Server: dc01.example.local
Port: 636
Protocol: TCP
```

### Port 3268 — Global Catalog

Port 3268 is used to access the Active Directory Global Catalog.

The Global Catalog provides directory information across domains in a forest.

It is useful when searching for objects beyond a single domain.

### Port 3269 — Secure Global Catalog

Port 3269 provides secure Global Catalog access through SSL/TLS.

### Port Summary

```text
LDAP
 |
 +-- 389  : Standard LDAP
 |
 +-- 636  : LDAPS
 |
 +-- 3268 : Global Catalog
 |
 +-- 3269 : Secure Global Catalog
```

---

## 5. LDAP vs LDAPS

LDAP and LDAPS provide directory communication, but they differ in how the connection is protected.

### LDAP

Standard LDAP commonly uses TCP port 389.

The connection may use additional security mechanisms, such as LDAP signing or StartTLS, depending on the server and client configuration.

### LDAPS

LDAPS uses SSL/TLS to establish an encrypted connection.

It commonly operates over TCP port 636.

### Comparison

| Feature | LDAP | LDAPS |
|---|---|---|
| Default port | 389 | 636 |
| Encryption | Depends on configuration | SSL/TLS connection |
| Certificate requirement | Not required for basic LDAP | Server certificate required |
| Main purpose | Directory communication | Encrypted directory communication |

### Important Considerations

- Standard LDAP should not automatically be assumed to be encrypted.
- LDAPS protects communication through SSL/TLS.
- LDAP signing and channel binding provide additional security mechanisms.
- LDAPS requires an appropriately configured server certificate.
- Secure LDAP configuration depends on both the client and server.

---

## 6. Understanding LDAP Directory Objects

LDAP stores information in directory entries.

Each entry represents an object and contains attributes describing that object.

### Example User Object

A simplified LDAP user entry:

```text
dn: CN=User01,CN=Users,DC=example,DC=local
objectClass: user
sAMAccountName: user01
displayName: User One
userPrincipalName: user01@example.local
```

This example represents a user object in an Active Directory domain.

### Important LDAP Attributes

| Attribute | Description |
|---|---|
| `distinguishedName` | Full distinguished name of an object |
| `objectClass` | Identifies the object's class |
| `cn` | Common Name |
| `sAMAccountName` | Windows account name |
| `displayName` | Display name |
| `userPrincipalName` | User principal name |
| `objectGUID` | Unique identifier of an object |
| `memberOf` | Groups to which an object belongs |
| `description` | Description associated with an object |
| `whenCreated` | Object creation timestamp |

These attributes help administrators and assessment tools identify and understand directory objects.

---

## 7. Distinguished Names

A Distinguished Name (DN) uniquely identifies an object within an LDAP directory.

A DN describes the object's position in the directory hierarchy.

Example:

```text
CN=User01,CN=Users,DC=example,DC=local
```

This DN contains three important components.

| Component | Meaning |
|---|---|
| `CN=User01` | Common Name |
| `CN=Users` | Parent container |
| `DC=example` | Domain component |
| `DC=local` | Domain component |

### Understanding DN Structure

```text
DC=example
    |
    v
DC=local
    |
    v
CN=Users
    |
    v
CN=User01
```

The DN identifies the object and its location within the directory hierarchy.

### Common DN Components

| Abbreviation | Full Name |
|---|---|
| CN | Common Name |
| OU | Organizational Unit |
| DC | Domain Component |

Example using an Organizational Unit:

```text
CN=User01,OU=IT,DC=example,DC=local
```

This identifies a user object located inside the IT Organizational Unit.

---

## 8. LDAP Search and Filters

LDAP search operations allow clients to retrieve directory entries matching specific conditions.

LDAP filters define which objects should be returned.

### Basic LDAP Filter

Example:

```text
(objectClass=user)
```

This filter selects objects whose `objectClass` attribute includes `user`.

### Additional Examples

Find an account by its username:

```text
(sAMAccountName=user01)
```

Find objects with a specific display name:

```text
(displayName=User One)
```

Find computer objects:

```text
(objectCategory=computer)
```

Find enabled accounts:

```text
(!(userAccountControl:1.2.840.113556.1.4.803:=2))
```

This filter uses the Active Directory bitwise matching rule to exclude accounts with the disabled-account flag.

### LDAP Filter Operators

| Operator | Description |
|---|---|
| `=` | Equality |
| `*` | Wildcard |
| `!` | NOT |
| `&` | AND |
| `|` | OR |

### AND Filter

Find objects matching both conditions:

```text
(&(objectClass=user)(sAMAccountName=user01))
```

### OR Filter

Find objects matching either condition:

```text
(|(objectClass=user)(objectClass=computer))
```

### NOT Filter

Exclude objects matching a condition:

```text
(!(objectClass=computer))
```

LDAP filters are an important part of directory enumeration and querying.

---

## 9. LDAP Authentication

LDAP supports different authentication mechanisms.

One common method is Simple Bind, which uses a distinguished name and password.

Active Directory environments can also use SASL authentication mechanisms, including Kerberos and NTLM-related mechanisms.

NetExec provides LDAP authentication functionality.

General syntax:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

### Authentication Using an NTLM Hash

NetExec also supports hash-based authentication for LDAP.

General syntax:

```bash
nxc ldap <authorized_target> -u <lab_username> -H <NTLM_HASH>
```

### Kerberos Authentication

NetExec supports Kerberos authentication through the `-k` option.

General syntax:

```bash
nxc ldap <authorized_hostname> -u <lab_username> -p <lab_password> -k
```

### Authentication Comparison

| Method | NetExec Option | Description |
|---|---|---|
| Username and password | `-u`, `-p` | Uses account credentials |
| NTLM hash | `-u`, `-H` | Uses an NTLM hash |
| Kerberos | `-k` | Uses Kerberos authentication |

### Important Considerations

- LDAP authentication depends on the server's security configuration.
- Domain information may be required.
- Kerberos commonly requires correct DNS and time configuration.
- LDAP authentication success does not automatically provide permission to modify directory objects.

---

## 10. LDAP and Global Catalog

The Global Catalog is a distributed data repository in Active Directory.

It contains information about objects across the domains of an Active Directory forest.

A Global Catalog server maintains:

- A complete, writable replica of objects in its own domain.
- A partial, read-only replica of objects from other domains in the forest.

### Global Catalog Ports

| Port | Description |
|---|---|
| 3268 | Global Catalog |
| 3269 | Secure Global Catalog |

### Why Is the Global Catalog Important?

The Global Catalog helps clients locate directory objects across multiple domains.

Without it, searching across an entire forest may require communication with multiple domain controllers.

Simplified structure:

```text
Active Directory Forest
        |
        +-- Domain A
        |
        +-- Domain B
        |
        +-- Domain C
        |
        v
Global Catalog
        |
        v
Forest-Wide Object Search
```

The Global Catalog contains a partial attribute set for objects from other domains, rather than every attribute.

---

## 11. LDAP Signing and Security

LDAP security is important because directory services contain sensitive organizational information.

LDAP signing and channel binding help protect LDAP communication against certain types of network-based attacks.

### LDAP Signing

LDAP signing provides integrity protection for LDAP messages.

It helps prevent unauthorized modification of communication between the client and server.

### LDAP Channel Binding

Channel binding helps associate authentication with the underlying TLS connection.

It provides additional protection against certain relay and man-in-the-middle scenarios.

### LDAPS

LDAPS encrypts LDAP communication using SSL/TLS.

This protects credentials and directory queries while they are transmitted over the network.

### Security Comparison

| Security Mechanism | Main Purpose |
|---|---|
| LDAP Signing | Protects message integrity |
| Channel Binding | Links authentication to the TLS channel |
| LDAPS | Encrypts LDAP communication |
| Access Control Lists | Control access to directory objects |

### Important Considerations

- Encryption and message signing provide different protections.
- LDAPS does not replace directory access controls.
- LDAP signing requirements depend on domain policy and client compatibility.
- Administrators should review LDAP security settings and event logs.

---

## 12. LDAP in NetExec

NetExec supports LDAP as one of its available protocols.

The LDAP protocol can be selected using:

```bash
nxc ldap
```

General command structure:

```bash
nxc ldap <authorized_target> <options>
```

### Viewing LDAP Options

Use the `--help` option to display protocol-specific arguments.

```bash
nxc ldap --help
```

### Basic LDAP Authentication

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

### Domain Authentication

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

### Kerberos Authentication

```bash
nxc ldap <authorized_hostname> -u <lab_username> -p <lab_password> -k
```

### Disabling the Initial SMB Connection

NetExec's LDAP protocol normally attempts an SMB connection to the domain controller to obtain domain information.

The `--no-smb` option disables this initial SMB connection.

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --no-smb
```

This can be useful when SMB connectivity is unavailable but LDAP communication is permitted.

### Important Considerations

- LDAP and SMB are separate protocols.
- NetExec may use SMB to obtain domain information during LDAP initialization.
- `--no-smb` changes this behavior.
- LDAP operations depend on the target's LDAP configuration and account permissions.

---

## 13. Common LDAP Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Connection refused | LDAP service unavailable or port blocked | Verify LDAP service and port |
| Invalid credentials | Incorrect username or password | Verify credentials |
| Strong authentication required | Server requires stronger authentication protection | Review LDAP signing and TLS requirements |
| Domain resolution failed | Incorrect domain information or DNS configuration | Verify domain name and DNS |
| Kerberos authentication failed | Ticket, time, or KDC configuration problem | Check Kerberos configuration |
| TLS certificate error | Invalid or untrusted certificate | Verify certificate validity and trust |
| Insufficient access rights | Account lacks directory permissions | Review directory permissions |
| LDAP server unavailable | Network or service problem | Check connectivity and server status |

### Troubleshooting Workflow

```text
LDAP Connection Error
        |
        v
Verify Target Address
        |
        v
Check LDAP Port
        |
        v
Verify DNS and Domain
        |
        v
Check Authentication
        |
        v
Review LDAP Security Requirements
        |
        v
Verify Account Permissions
        |
        v
Review NetExec Output
```

---

## 14. Practical Exercises

Perform these exercises only in your own authorized Active Directory lab environment.

### Exercise 1 — Identify LDAP Ports

Review the following ports:

```text
389
636
3268
3269
```

Questions:

- Which port is used by standard LDAP?
- Which port is used by LDAPS?
- What is the purpose of port 3268?
- What is the purpose of port 3269?

### Exercise 2 — Understand a Distinguished Name

Analyze the following DN:

```text
CN=User01,OU=IT,DC=example,DC=local
```

Questions:

- What does `CN` represent?
- What does `OU` represent?
- What do the `DC` components represent?
- Where is the user object located?

### Exercise 3 — Analyze LDAP Filters

Review the following filters:

```text
(objectClass=user)
```

```text
(sAMAccountName=user01)
```

```text
(&(objectClass=user)(sAMAccountName=user01))
```

Questions:

- What does each filter search for?
- What does the `&` operator do?
- How does an LDAP filter restrict search results?

### Exercise 4 — Basic LDAP Authentication

Connect to an authorized lab domain controller.

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

Questions:

- Which protocol is selected?
- Which options provide credentials?
- How can you identify successful authentication?

### Exercise 5 — Kerberos Authentication

Test Kerberos authentication against an authorized lab domain controller.

```bash
nxc ldap <authorized_hostname> -u <lab_username> -p <lab_password> -k
```

Questions:

- What does `-k` enable?
- Why is the hostname important?
- Why are DNS and time synchronization relevant?

### Exercise 6 — LDAP Without Initial SMB Connection

Use the `--no-smb` option.

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --no-smb
```

Questions:

- Why might NetExec normally connect to SMB during LDAP initialization?
- What does `--no-smb` change?
- When could this option be useful?

---

## 15. Knowledge Check

1. What does LDAP stand for?
2. What is the primary purpose of LDAP?
3. What is the relationship between LDAP and Active Directory?
4. What is a Domain Controller?
5. Which port is used by standard LDAP?
6. Which port is used by LDAPS?
7. What is the Global Catalog?
8. What is the difference between LDAP and LDAPS?
9. What is a Distinguished Name?
10. What does the `CN` component represent?
11. What does the `OU` component represent?
12. What is an LDAP filter?
13. What does the `&` operator do in LDAP filters?
14. What is LDAP signing?
15. What is LDAP channel binding?
16. Which command selects the LDAP protocol in NetExec?
17. What does `--no-smb` do?
18. Why does successful LDAP authentication not guarantee permission to modify directory objects?

---

## 16. Key Takeaways

After completing this lesson, you should be able to:

- Understand the purpose of LDAP.
- Explain the relationship between LDAP and Active Directory.
- Identify the important LDAP ports.
- Distinguish LDAP from LDAPS.
- Understand directory objects and attributes.
- Read and interpret Distinguished Names.
- Understand LDAP search filters.
- Explain basic LDAP authentication.
- Understand the purpose of the Global Catalog.
- Recognize LDAP signing and channel binding.
- Select LDAP through NetExec.
- Understand the `--no-smb` option.
- Troubleshoot common LDAP connection errors.

---

## 17. Next Lesson

We have learned the fundamentals of LDAP and its role in Active Directory environments.

Next, we will examine how NetExec uses LDAP to enumerate domain information, including users, groups, organizational units, and other directory objects.

**Next:** `15_LDAP_Enumeration.md`

---

## References

- [NetExec Wiki — LDAP Protocol](https://www.netexec.wiki/ldap-protocol)
- [NetExec Wiki — LDAP Authentication](https://www.netexec.wiki/ldap-protocol/authentication)
- [NetExec Wiki — Query LDAP](https://www.netexec.wiki/ldap-protocol/query-ldap)
- [NetExec Wiki — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [Microsoft Learn — Service Overview and Network Port Requirements](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements)
- [Microsoft Learn — Active Directory LDAP and Global Catalog Ports](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/specify-server-port-active-directory-powershell-cmdlet)
- [Microsoft Learn — Configure LDAP over SSL](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/configure-ldap-signing-certificates)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>