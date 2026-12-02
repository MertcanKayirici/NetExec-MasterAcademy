# 10. LDAP Protocol

## 1. Overview

Lightweight Directory Access Protocol (LDAP) is a network protocol used to access and manage directory services.

LDAP provides a standardized way for applications and systems to search, retrieve, and modify directory information.

In Windows domain environments, LDAP is particularly important because Active Directory Domain Services (AD DS) uses LDAP to expose directory information.

A directory can contain information about:

- Users.
- Groups.
- Computers.
- Organizational Units (OUs).
- Domain controllers.
- Group memberships.
- Policies and other directory objects.

NetExec includes an LDAP implementation that allows security professionals to authenticate to directory services, enumerate domain information, inspect users and groups, and perform LDAP queries.

This lesson introduces LDAP fundamentals and explains how NetExec interacts with LDAP services.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what LDAP is and why it is used.
- Understand the relationship between LDAP and Active Directory.
- Identify common LDAP ports.
- Explain directory information structures.
- Understand Distinguished Names (DNs).
- Identify common LDAP attributes.
- Understand LDAP search operations and filters.
- Explain LDAP authentication methods.
- Understand LDAP signing and encryption.
- Perform basic LDAP enumeration with NetExec.
- Recognize important LDAP security considerations.

## 3. What Is LDAP?

LDAP stands for **Lightweight Directory Access Protocol**.

It is a protocol designed to access and manage directory information over a network.

Unlike a traditional relational database, a directory service organizes information as a hierarchical collection of objects.

LDAP defines how clients communicate with directory servers to perform operations such as:

- Bind: Establish an LDAP session and authenticate.
- Search: Find directory objects.
- Compare: Compare an attribute value.
- Add: Create an object.
- Modify: Change object attributes.
- Delete: Remove an object.
- Modify DN: Rename or move an object.

The operations available to a client depend on its permissions and the server's configuration.

### 3.1 LDAP Client-Server Architecture

LDAP follows a client-server model.

```text
                  LDAP CLIENT
                       |
                       |
                 LDAP REQUEST
                       |
                       v
                NETWORK CONNECTION
                       |
                       v
                  LDAP SERVER
                       |
                       |
                DIRECTORY SERVICE
                       |
                       v
                 LDAP RESPONSE
                       |
                       v
                  LDAP CLIENT
```

The client sends requests to the LDAP server.

The server processes the request and returns the result, subject to authentication, access controls, and directory configuration.

### 3.2 Common LDAP Use Cases

LDAP is commonly used for:

| Use Case | Description |
|---|---|
| Authentication | Verify user credentials |
| Directory Search | Find users, groups, and computers |
| Identity Management | Access identity-related information |
| Group Management | Retrieve group membership information |
| Application Integration | Connect applications to directory services |
| Centralized Administration | Access organizational directory data |

## 4. LDAP and Active Directory

LDAP and Active Directory are related, but they are not the same thing.

**LDAP is a protocol. Active Directory is a directory service.**

Active Directory Domain Services supports LDAP so that clients and applications can interact with its directory.

A simplified relationship:

```text
                  APPLICATION
                       |
                       v
                   LDAP CLIENT
                       |
                       v
                  LDAP PROTOCOL
                       |
                       v
                ACTIVE DIRECTORY
                       |
                       v
                 DIRECTORY DATA
```

Active Directory stores information about objects in a domain.

Examples include:

- User accounts.
- Security groups.
- Computer accounts.
- Organizational Units.
- Domain configuration.

LDAP provides a standard way to query this information.

### 4.1 Why LDAP Matters in Security Assessments

LDAP can expose valuable information about a domain environment.

Depending on permissions, an authorized assessment may identify:

- Domain users.
- Domain groups.
- Group memberships.
- Computer accounts.
- Organizational Units.
- Domain configuration.
- Account attributes.
- Password policy-related information.

LDAP enumeration is therefore an important part of Active Directory assessment.

## 5. LDAP Network Ports

LDAP commonly operates over TCP.

Important ports include:

| Port | Protocol | Purpose |
|---|---|---|
| TCP 389 | LDAP | Standard LDAP communication |
| TCP 636 | LDAPS | LDAP over SSL/TLS |
| TCP 3268 | Global Catalog | Active Directory Global Catalog |
| TCP 3269 | Global Catalog over SSL/TLS | Secure Global Catalog access |

### 5.1 LDAP on Port 389

TCP port 389 is the standard LDAP port.

It can support different security configurations, including StartTLS and SASL-based security mechanisms.

A connection on port 389 is not automatically encrypted.

The actual protection depends on how the connection is configured.

### 5.2 LDAPS on Port 636

LDAPS uses SSL/TLS to protect LDAP communication.

It establishes a secure connection before LDAP operations are exchanged.

```text
          LDAP CLIENT
               |
               v
          TLS HANDSHAKE
               |
               v
        ENCRYPTED CONNECTION
               |
               v
          LDAP SERVER
```

LDAPS protects directory queries and authentication information while they travel across the network.

### 5.3 Global Catalog Ports

Active Directory Global Catalog services provide directory information across domains in a forest.

Common ports:

- TCP 3268: Global Catalog.
- TCP 3269: Global Catalog over SSL/TLS.

These services are useful when applications need to search directory information across multiple domains.

## 6. LDAP Directory Structure

LDAP organizes directory information hierarchically.

Directory objects are arranged in a tree-like structure.

This structure is commonly called the **Directory Information Tree (DIT)**.

### 6.1 Example Directory Tree

Consider the following Active Directory domain:

```text
                    example.local
                          |
              +-----------+-----------+
              |                       |
             Users                  Computers
              |                       |
        +-----+------+          +-----+------+
        |            |          |            |
      Alice         Bob       PC-01        PC-02
```

This is a simplified representation.

Actual Active Directory structures may contain several Organizational Units, nested containers, and additional object types.

### 6.2 Directory Objects

An LDAP directory contains objects.

Each object has attributes that describe it.

For example, a user object may contain:

| Attribute | Example |
|---|---|
| cn | Alice Smith |
| sAMAccountName | alice |
| userPrincipalName | alice@example.local |
| mail | alice@example.local |
| objectClass | user |
| distinguishedName | CN=Alice Smith,OU=Users,DC=example,DC=local |

The attributes stored on an object depend on its object class and directory configuration.

## 7. Distinguished Names (DN)

A Distinguished Name identifies a specific object in an LDAP directory.

A DN describes the object's location within the directory hierarchy.

Example:

```text
CN=Alice Smith,OU=Users,DC=example,DC=local
```

This DN can be separated into several components.

| Component | Meaning |
|---|---|
| CN | Common Name |
| OU | Organizational Unit |
| DC | Domain Component |

### 7.1 Understanding the Example

```text
CN=Alice Smith
OU=Users
DC=example
DC=local
```

Interpretation:

- `CN=Alice Smith`: The object's common name.
- `OU=Users`: The Organizational Unit containing the object.
- `DC=example`: First domain component.
- `DC=local`: Second domain component.

Together, these components identify the object's directory location.

### 7.2 Other Important LDAP Names

**Relative Distinguished Name (RDN)**

The RDN identifies an object relative to its parent in the directory tree.

For example:

```text
CN=Alice Smith
```

**Base Distinguished Name**

A base DN identifies the starting point for an LDAP search.

Example:

```text
DC=example,DC=local
```

This represents the domain's directory naming context in the example.

## 8. LDAP Attributes and Object Classes

LDAP objects contain attributes.

An attribute stores a particular piece of information about an object.

### 8.1 Common Active Directory Attributes

| Attribute | Description |
|---|---|
| cn | Common Name |
| distinguishedName | Full directory object name |
| sAMAccountName | Windows account logon name |
| userPrincipalName | User principal name |
| objectClass | Object class information |
| objectCategory | Object category |
| member | Group membership references |
| memberOf | Groups associated with an object |
| description | Object description |
| mail | Email address |
| pwdLastSet | Password last-set timestamp |
| lastLogon | Last logon timestamp on a particular domain controller |

Some attributes have important interpretation details.

For example, `lastLogon` is not replicated between domain controllers in the same way as `lastLogonTimestamp`. A complete assessment may require checking multiple domain controllers.

### 8.2 Object Classes

An object class describes the type of directory object.

Examples:

| Object Class | Description |
|---|---|
| user | User-related object |
| computer | Computer account |
| group | Group object |
| organizationalUnit | Organizational Unit |
| domain | Domain object |

The object class determines which attributes are available or expected for an object.

## 9. LDAP Search Operations

LDAP search is one of the most important directory operations.

A search request generally includes:

1. Base DN.
2. Search scope.
3. Search filter.
4. Requested attributes.

### 9.1 Base DN

The base DN defines where the search begins.

Example:

```text
DC=example,DC=local
```

### 9.2 Search Scope

LDAP search scope determines how much of the directory is searched.

Common scopes:

| Scope | Description |
|---|---|
| Base | Searches only the specified object |
| One-Level | Searches immediate child objects |
| Subtree | Searches the specified object and its descendants |

### 9.3 Search Filters

LDAP filters determine which objects should match a search.

Example:

```text
(objectClass=user)
```

This searches for objects with the `user` object class.

Another example:

```text
(sAMAccountName=alice)
```

This searches for an object with the specified account name.

### 9.4 Common LDAP Filter Operators

| Operator | Meaning |
|---|---|
| `=` | Equality |
| `&` | AND |
| `|` | OR |
| `!` | NOT |
| `*` | Wildcard |

Examples:

**Find user objects:**

```text
(objectClass=user)
```

**Find a specific account:**

```text
(sAMAccountName=alice)
```

**Find users whose names start with Alice:**

```text
(cn=Alice*)
```

**Find objects that match two conditions:**

```text
(&(objectClass=user)(sAMAccountName=alice))
```

**Find objects matching either condition:**

```text
(|(objectClass=user)(objectClass=computer))
```

LDAP filters can be combined to construct more specific directory queries.

## 10. LDAP Authentication

LDAP authentication is commonly performed using the LDAP Bind operation.

A Bind request establishes an LDAP session and may authenticate the client.

### 10.1 Simple Bind

Simple Bind uses a distinguished name or other supported identity representation together with a password.

Example identity:

```text
CN=Alice Smith,OU=Users,DC=example,DC=local
```

The client submits its identity and password to the LDAP server.

Simple Bind should be protected by TLS or another appropriate secure transport mechanism.

Sending simple Bind credentials over an unprotected connection can expose sensitive information.

### 10.2 SASL Authentication

SASL stands for Simple Authentication and Security Layer.

It provides a framework for authentication mechanisms that can be used by LDAP.

In Active Directory environments, SASL can be used with mechanisms such as Kerberos and NTLM.

### 10.3 LDAP Authentication vs. LDAP Authorization

These concepts are different.

| Concept | Purpose |
|---|---|
| Authentication | Determines who the client is |
| Authorization | Determines what the client can access |

A successful LDAP Bind does not automatically grant permission to read or modify every directory object.

Directory permissions still apply.

## 11. LDAP Signing and Channel Binding

LDAP security includes mechanisms designed to protect communication and authentication.

Two important concepts are LDAP signing and channel binding.

### 11.1 LDAP Signing

LDAP signing helps protect LDAP communication integrity.

It can help prevent attackers from modifying LDAP messages during transmission.

In Active Directory, signing requirements can be configured on domain controllers.

Unsigned LDAP communication can increase exposure to certain man-in-the-middle and replay scenarios.

### 11.2 LDAP Channel Binding

Channel binding associates authentication with the underlying secure channel.

It helps protect against certain relay attacks involving authentication over TLS-protected connections.

Channel binding is particularly relevant when evaluating NTLM-based LDAP authentication over TLS.

### 11.3 Signing vs. Encryption vs. Channel Binding

| Mechanism | Primary Purpose |
|---|---|
| LDAP Signing | Message integrity |
| TLS / LDAPS | Confidentiality and transport protection |
| Channel Binding | Binds authentication to the secure channel |

These mechanisms address different security concerns.

They should not be treated as interchangeable.

## 12. How NetExec Interacts with LDAP

NetExec provides LDAP functionality through its LDAP protocol implementation.

The implementation is located in:

```text
nxc/
└── protocols/
    └── ldap.py
```

The LDAP implementation supports protocol-specific operations such as:

- LDAP connections.
- Authentication.
- Domain information retrieval.
- User enumeration.
- Group enumeration.
- LDAP searches.
- LDAP-specific modules.

NetExec uses the following command structure:

```bash
nxc ldap <authorized_target> [options]
```

### 12.1 View LDAP Options

```bash
nxc ldap --help
```

This displays the options supported by the LDAP protocol implementation.

### 12.2 Basic LDAP Connection

```bash
nxc ldap <authorized_target>
```

This attempts to communicate with the LDAP service and retrieve available information.

### 12.3 LDAP Authentication

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

This attempts to authenticate using the supplied lab credentials.

### 12.4 Domain User Enumeration

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --users
```

This requests domain user information.

### 12.5 Active User Enumeration

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --active-users
```

This requests the active-user enumeration functionality provided by NetExec.

The exact interpretation of active-user results depends on the tool's implementation and the directory attributes available.

### 12.6 Domain Group Enumeration

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups
```

This requests domain group information.

### 12.7 Enumerating Members of a Specific Group

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups "Domain Admins"
```

This requests information about members of the specified group.

### 12.8 Exporting User Information

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --users-export users.txt
```

This exports enumerated user information to a file.

### 12.9 Custom LDAP Query

NetExec supports LDAP queries using filters and requested attributes.

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --query "(sAMAccountName=Administrator)" ""
```

The example searches for the specified account.

To request particular attributes:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --query "(sAMAccountName=Administrator)" "sAMAccountName objectClass pwdLastSet"
```

This requests the selected attributes for matching objects.

The query functionality is useful when a standard enumeration option does not provide the exact information required.

## 13. LDAP Enumeration Workflow

LDAP enumeration should follow a structured process.

A basic authorized assessment workflow:

```text
             LDAP TARGET
                  |
                  v
           CHECK CONNECTIVITY
                  |
                  v
           IDENTIFY LDAP SERVICE
                  |
                  v
          REVIEW DOMAIN INFORMATION
                  |
                  v
          AUTHENTICATE WITH LAB ACCOUNT
                  |
                  v
            ENUMERATE USERS
                  |
                  v
            ENUMERATE GROUPS
                  |
                  v
          REVIEW GROUP MEMBERSHIP
                  |
                  v
            CUSTOM LDAP QUERY
                  |
                  v
            DOCUMENT RESULTS
```

Each stage should have a clear objective.

Avoid collecting unnecessary directory information outside the assessment scope.

## 14. LDAP Security Considerations

LDAP provides access to important identity and directory information.

Misconfigured LDAP services can expose sensitive organizational data.

### 14.1 Unprotected Simple Bind

Simple Bind over an unencrypted connection can expose credentials.

Recommendation:

- Use TLS-protected connections.
- Avoid sending credentials over untrusted networks.
- Enforce appropriate LDAP security policies.

### 14.2 LDAP Signing Not Required

If LDAP signing is not required where it should be, certain message-tampering and relay scenarios may become possible.

Recommendation:

- Evaluate LDAP signing requirements.
- Enforce signing where compatible.
- Monitor unsigned LDAP communication.

### 14.3 Excessive Directory Permissions

Users may have more directory permissions than their responsibilities require.

Recommendation:

- Apply least privilege.
- Review delegated permissions.
- Audit sensitive directory objects.
- Monitor changes to privileged groups.

### 14.4 Sensitive Information in Attributes

Directory attributes may contain information that should not be publicly accessible.

Examples:

- Internal descriptions.
- Contact information.
- Operational details.
- Application-related metadata.

Recommendation:

- Review directory attributes.
- Avoid storing secrets in descriptions.
- Restrict access to sensitive information.

### 14.5 Anonymous and Guest Access

Some LDAP environments may permit limited anonymous access.

Recommendation:

- Review anonymous access configuration.
- Restrict unauthenticated directory searches.
- Verify that sensitive attributes are protected.

## 15. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify the LDAP Service

Run:

```bash
nxc ldap <authorized_target>
```

Record:

1. Whether the LDAP service is reachable.
2. Whether domain information is returned.
3. Whether the connection succeeds.
4. Any available LDAP security information.

### Exercise 2 — Authenticate to LDAP

Run:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Whether authentication succeeds.
- The account identity.
- The domain information.
- Any returned security indicators.

### Exercise 3 — Enumerate Domain Users

Run:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --users
```

Identify:

- Account names.
- Distinguished Names.
- Available user attributes.
- Differences between user objects.

### Exercise 4 — Enumerate Domain Groups

Run:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Then inspect a specific group:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --groups "Domain Admins"
```

Document the group name and its returned members.

### Exercise 5 — Perform a Custom LDAP Query

Run:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --query "(objectClass=user)" "sAMAccountName distinguishedName"
```

Explain:

1. What the search filter does.
2. Which attributes are requested.
3. Why a custom query can be useful.

### Exercise 6 — Understand a Distinguished Name

Analyze this DN:

```text
CN=Alice Smith,OU=Engineering,DC=example,DC=local
```

Identify:

- Common Name.
- Organizational Unit.
- First Domain Component.
- Second Domain Component.

Draw its position in a directory tree.

### Exercise 7 — Review LDAP Security

Inspect your lab environment and document:

- Whether LDAP uses TLS.
- Whether LDAP signing is required.
- Whether channel binding is configured.
- Whether anonymous access is permitted.
- Whether directory permissions follow least privilege.

## 16. Knowledge Check

### Question 1

What does LDAP stand for?

A. Lightweight Directory Access Protocol  
B. Local Data Authentication Process  
C. Lightweight Database Application Protocol  
D. Logical Directory Administration Process  

### Question 2

Which statement correctly describes LDAP and Active Directory?

A. LDAP is an operating system.  
B. Active Directory is a network port.  
C. LDAP is a protocol used to access directory services such as Active Directory.  
D. LDAP and Active Directory are identical.  

### Question 3

Which TCP port is commonly used by standard LDAP?

A. 22  
B. 389  
C. 445  
D. 3389  

### Question 4

Which TCP port is commonly used by LDAPS?

A. 139  
B. 389  
C. 636  
D. 8080  

### Question 5

What does DN stand for?

A. Directory Network  
B. Distinguished Name  
C. Domain Number  
D. Directory Node  

### Question 6

What does `DC` represent in a Distinguished Name?

A. Domain Component  
B. Directory Connection  
C. Data Container  
D. Domain Client  

### Question 7

Which LDAP operation is used to establish a session and authenticate a client?

A. Search  
B. Delete  
C. Bind  
D. Compare  

### Question 8

What does the LDAP filter `(objectClass=user)` search for?

A. User objects  
B. Computer objects only  
C. Group objects only  
D. Deleted objects only  

### Question 9

What is the main purpose of LDAP signing?

A. Message integrity  
B. File compression  
C. Password generation  
D. DNS resolution  

### Question 10

Which NetExec command requests domain group enumeration?

A. `nxc smb <authorized_target> --groups`  
B. `nxc ldap <authorized_target> --groups`  
C. `nxc ssh <authorized_target> --groups`  
D. `nxc ftp <authorized_target> --groups`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | C |
| 8 | A |
| 9 | A |
| 10 | B |

## 17. Key Takeaways

- LDAP is a protocol used to access and manage directory information.
- Active Directory supports LDAP for directory communication.
- LDAP commonly uses TCP port 389.
- LDAPS commonly uses TCP port 636.
- Active Directory Global Catalog services use ports 3268 and 3269.
- LDAP directories organize information in a hierarchical structure.
- Distinguished Names identify directory objects.
- Attributes describe the properties of directory objects.
- LDAP filters define which objects match a search.
- Bind operations establish LDAP sessions and handle authentication.
- LDAP signing protects message integrity.
- TLS protects LDAP communication in transit.
- Channel binding helps protect authentication against certain relay scenarios.
- NetExec supports LDAP authentication, enumeration, and custom queries.

## 18. Next Lesson

**Lesson 11 — WinRM Protocol**

In the next lesson, we will examine Windows Remote Management (WinRM).

Topics will include:

- WinRM fundamentals.
- WS-Management.
- HTTP and HTTPS communication.
- Authentication mechanisms.
- Remote management architecture.
- WinRM security considerations.
- NetExec's WinRM implementation.

## 19. References

1. NetExec Official Documentation — LDAP Protocol  
   https://www.netexec.wiki/ldap-protocol

2. NetExec Official Documentation — LDAP Authentication  
   https://www.netexec.wiki/ldap-protocol/authentication

3. NetExec Official Documentation — Enumerate Domain Users  
   https://www.netexec.wiki/ldap-protocol/enumerate-users

4. NetExec Official Documentation — Enumerate Domain Groups  
   https://www.netexec.wiki/ldap-protocol/enumerate-group-members

5. NetExec Official Documentation — Query LDAP  
   https://www.netexec.wiki/ldap-protocol/query-ldap

6. NetExec Official GitHub Repository — LDAP Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

7. Microsoft Learn — LDAP ADsPath  
   https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-adspath

8. Microsoft Learn — Service Overview and Network Port Requirements  
   https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-port-requirements

9. Microsoft Learn — LDAP Signing for Active Directory Domain Services  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/ldap-signing

10. Microsoft Learn — Configure LDAP over SSL Certificates  
    https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/configure-ldap-signing-certificates

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>