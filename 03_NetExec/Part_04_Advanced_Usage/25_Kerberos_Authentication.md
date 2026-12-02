# 25. Kerberos Authentication

## NetExec Master Academy
**Part 04 — Advanced Usage**

---

## 1. Overview

Kerberos is a network authentication protocol commonly used in Microsoft Active Directory environments.

Unlike basic password authentication, Kerberos relies on tickets to authenticate users and access network services.

NetExec supports Kerberos authentication through several methods:

- Username and password.
- NTLM hash material used with Kerberos.
- AES keys.
- Existing Kerberos ticket caches.
- Explicit Key Distribution Center (KDC) selection.

Understanding Kerberos is essential when working with domain environments because many Windows services rely on Kerberos for authentication.

This lesson introduces Kerberos fundamentals and explains how NetExec integrates with the protocol.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of Kerberos.
2. Understand the Key Distribution Center.
3. Distinguish between TGT and TGS tickets.
4. Understand the Kerberos authentication workflow.
5. Recognize Service Principal Names (SPNs).
6. Use NetExec's `-k` argument.
7. Understand the `--use-kcache` option.
8. Identify the purpose of `--kdcHost`.
9. Understand Kerberos authentication with passwords, hashes, and AES keys.
10. Recognize common Kerberos authentication problems.

## 3. What Is Kerberos?

Kerberos is a ticket-based network authentication protocol.

It allows users and services to establish authenticated communication without repeatedly transmitting the user's plaintext password to every service.

Kerberos is widely used in Active Directory environments.

### 3.1 Main Characteristics

- Ticket-based authentication.
- Centralized authentication through a KDC.
- Mutual authentication support.
- Time-sensitive ticket validity.
- Service-specific authentication.
- Integration with Active Directory.

### 3.2 Kerberos vs. NTLM

| Feature | Kerberos | NTLM |
|---|---|---|
| Authentication model | Ticket-based | Challenge-response |
| Central component | KDC | No equivalent ticket-granting service |
| Service tickets | Yes | No |
| Mutual authentication | Supported | More limited |
| Common environment | Active Directory | Windows environments and compatibility scenarios |
| Time synchronization | Important | Less central to the protocol |

Kerberos is generally preferred in modern Active Directory environments when it is available and correctly configured.

NTLM remains relevant for compatibility and environments where Kerberos cannot be used.

## 4. Kerberos Architecture

Kerberos authentication relies on several important components.

### 4.1 Key Distribution Center (KDC)

The KDC is responsible for issuing Kerberos tickets.

In Active Directory, the KDC service runs on domain controllers.

It contains two logical components:

| Component | Responsibility |
|---|---|
| Authentication Service (AS) | Handles initial authentication and TGT issuance |
| Ticket-Granting Service (TGS) | Issues service tickets |

### 4.2 Client

The client is the user or system requesting authentication.

For example:

```text
User: analyst
Domain: lab.local
```

### 4.3 Service

A service is the resource the client wants to access.

Examples include:

- SMB file sharing.
- LDAP directory services.
- HTTP services.
- Microsoft SQL Server.

### 4.4 Service Principal Name (SPN)

An SPN identifies a service instance associated with an account.

Examples:

```text
cifs/fileserver.lab.local
ldap/dc01.lab.local
HTTP/webserver.lab.local
MSSQLSvc/sql01.lab.local:1433
```

SPNs are important because Kerberos uses service identity information when requesting service tickets.

## 5. Kerberos Tickets

Two ticket types are particularly important:

- Ticket-Granting Ticket (TGT).
- Ticket-Granting Service Ticket (TGS).

### 5.1 Ticket-Granting Ticket (TGT)

A TGT is issued after successful initial authentication with the Authentication Service.

It allows the client to request service tickets without repeating the complete initial authentication process for every service.

Conceptually:

```text
Client
  |
  | Initial Authentication
  v
KDC - Authentication Service
  |
  | TGT
  v
Client
```

### 5.2 Ticket-Granting Service Ticket (TGS)

A TGS ticket is issued when the client requests access to a particular service.

For example, a client wanting to access an SMB service may request a ticket associated with:

```text
cifs/fileserver.lab.local
```

Conceptually:

```text
Client with TGT
      |
      | Service Ticket Request
      v
KDC - Ticket-Granting Service
      |
      | TGS Ticket
      v
Client
      |
      | Service Authentication
      v
SMB Server
```

### 5.3 TGT vs. TGS

| Feature | TGT | TGS |
|---|---|---|
| Full name | Ticket-Granting Ticket | Ticket-Granting Service Ticket |
| Issued by | Authentication Service | Ticket-Granting Service |
| Main purpose | Request service tickets | Access a specific service |
| Associated with | User authentication | Service identity |
| Example | Domain authentication ticket | SMB service ticket |

## 6. Kerberos Authentication Workflow

A simplified Kerberos authentication process contains the following stages.

<escape>
[1. Client]
     |
     | AS-REQ
     v
[2. Authentication Service]
     |
     | AS-REP containing TGT
     v
[3. Client]
     |
     | TGS-REQ using TGT
     v
[4. Ticket-Granting Service]
     |
     | TGS-REP containing service ticket
     v
[5. Client]
     |
     | AP-REQ using service ticket
     v
[6. Target Service]
     |
     v
[Authentication Result]
</escape>

### 6.1 AS-REQ

The client requests initial authentication from the KDC.

### 6.2 AS-REP

The KDC responds with the authentication result and, when successful, a TGT.

### 6.3 TGS-REQ

The client requests a ticket for a specific service using its TGT.

### 6.4 TGS-REP

The KDC returns the requested service ticket.

### 6.5 AP-REQ

The client presents the service ticket to the target service.

### 6.6 Authentication

The service validates the ticket and determines whether the requested access is permitted.

## 7. Kerberos and Time Synchronization

Kerberos relies on timestamps and ticket validity periods.

Significant clock differences between the client, domain controller, and service can cause authentication failures.

A common Kerberos error is:

```text
KRB_AP_ERR_SKEW
```

This indicates a clock-skew problem.

### 7.1 Why Time Synchronization Matters

Consider:

```text
Client:        14:00:00
Domain Server: 14:08:00
```

If the difference exceeds the configured Kerberos clock-skew tolerance, authentication may fail.

### 7.2 Troubleshooting

Check the local time:

```bash
date
```

Check the time synchronization status on Linux systems:

```bash
timedatectl status
```

In an authorized lab, compare the client time with the domain controller's time.

Do not assume that every Kerberos failure is caused by incorrect credentials.

## 8. NetExec Kerberos Authentication

NetExec supports Kerberos authentication through the `-k` argument.

General syntax:

```bash
nxc <protocol> <hostname> -u <username> -p '<password>' -d <domain> -k
```

The `-k` argument enables Kerberos authentication.

NetExec can handle the TGT and service-ticket workflow when supplied with supported authentication material.

### 8.1 Important Hostname Requirement

Kerberos relies on service identity information, including SPNs.

For that reason, use the target's correct hostname or fully qualified domain name (FQDN) rather than assuming that an IP address will work identically.

Example:

```text
dc01.lab.local
```

Before using Kerberos, verify that:

- The hostname resolves correctly.
- The domain is correct.
- The target hostname matches the intended service identity.
- The KDC is reachable.

## 9. Password-Based Kerberos Authentication

NetExec can use a username and password with Kerberos.

Example:

```bash
nxc smb <authorized_hostname> -u <lab_username> -p '<lab_password>' -d <lab_domain> -k
```

This instructs NetExec to use Kerberos authentication rather than relying on the default NTLM authentication path.

### 9.1 What Happens Internally?

At a high level:

1. NetExec receives the username and password.
2. It uses the Kerberos authentication implementation.
3. It communicates with the KDC.
4. It obtains the required ticket material.
5. It requests or uses the service ticket.
6. It attempts authentication against the selected service.

The exact exchanges are handled by the underlying Kerberos implementation.

## 10. Kerberos with Hash Authentication

NetExec also supports Kerberos authentication using compatible NTLM hash material.

Example:

```bash
nxc smb <authorized_hostname> -u <lab_username> -H <NT_HASH> -d <lab_domain> -k
```

The `-H` argument supplies the hash material.

The `-k` argument selects Kerberos authentication.

This is different from a conventional NTLM Pass-the-Hash authentication attempt.

The supplied hash is used as authentication material in the Kerberos workflow.

**Important:** Do not assume that every hash or encryption configuration is compatible with every Kerberos environment.

## 11. AES Key Authentication

Kerberos supports AES encryption types.

NetExec provides the `--aesKey` argument for supplying an AES key.

General syntax:

```bash
nxc smb <authorized_hostname> -u <lab_username> --aesKey <AES_KEY> -k
```

An AES key is sensitive authentication material.

Protect it with the same care as passwords and NTLM hashes.

### 11.1 AES128 and AES256

Kerberos environments can use different AES encryption strengths.

| Type | Key size |
|---|---:|
| AES128 | 128 bits |
| AES256 | 256 bits |

The correct key must match the account and encryption configuration.

An arbitrary AES key will not authenticate successfully.

## 12. Existing Kerberos Ticket Cache

NetExec can use an existing Kerberos ticket cache.

A ticket cache stores Kerberos credentials and ticket information for an authenticated session.

NetExec supports this workflow through:

- The `KRB5CCNAME` environment variable.
- The `--use-kcache` argument.

### 12.1 Understanding KRB5CCNAME

`KRB5CCNAME` identifies the Kerberos credential cache to use.

Example:

```bash
export KRB5CCNAME=/path/to/lab_ticket.ccache
```

The path must point to a valid ticket cache accessible to the current user.

### 12.2 Using the Ticket Cache

Example:

```bash
export KRB5CCNAME=/path/to/lab_ticket.ccache

nxc smb <authorized_hostname> --use-kcache
```

NetExec reads the ticket cache and attempts Kerberos authentication using the available ticket material.

### 12.3 Specifying a Username

A username can also be supplied when using a ticket cache:

```bash
nxc smb <authorized_hostname> -u <lab_username> --use-kcache
```

The identity must be consistent with the available ticket and authentication context.

### 12.4 Why Ticket Caches Matter

Ticket caches are useful because they allow applications to reuse existing Kerberos authentication material.

However, a stolen or exposed ticket cache can create a serious security risk.

Treat `.ccache` files as sensitive credentials.

## 13. Selecting a Key Distribution Center

NetExec provides the `--kdcHost` argument to specify the KDC hostname.

Example:

```bash
nxc ldap <authorized_hostname> -u <lab_username> -p '<lab_password>' -d <lab_domain> -k --kdcHost <domain_controller_fqdn>
```

This can be useful when automatic KDC discovery is unavailable or when the assessment requires an explicit domain controller.

The specified KDC should be the correct domain controller for the authentication context.

### 13.1 Why Explicit KDC Selection Helps

Potential reasons include:

- DNS discovery problems.
- Multiple domain controllers.
- Isolated lab environments.
- Specific domain-controller selection.
- Troubleshooting authentication failures.

## 14. Kerberos Authentication Options

| Argument | Purpose |
|---|---|
| `-k` | Enable Kerberos authentication |
| `--use-kcache` | Use an existing Kerberos credential cache |
| `--aesKey` | Supply an AES key |
| `--kdcHost` | Specify the KDC hostname |
| `-u` | Specify the username |
| `-p` | Supply a plaintext password |
| `-H` | Supply hash material |
| `-d` | Specify the domain |

The exact supported combinations depend on the selected protocol and authentication implementation.

## 15. Common Kerberos Errors

### 15.1 Clock Skew

Example:

```text
KRB_AP_ERR_SKEW
```

Possible cause:

- Client and domain controller clocks differ significantly.

Recommended checks:

```bash
date
timedatectl status
```

### 15.2 Cannot Find KDC

Possible causes:

- Incorrect domain.
- DNS resolution failure.
- KDC hostname unavailable.
- Network connectivity problems.

Recommended checks:

- Verify the domain name.
- Verify DNS configuration.
- Confirm KDC reachability.
- Consider specifying `--kdcHost` when appropriate.

### 15.3 Service Principal Name Problems

Kerberos requires the correct service identity.

Potential causes:

- Incorrect target hostname.
- Missing or incorrect SPN.
- DNS alias mismatch.
- Incorrect service configuration.

Use the correct hostname associated with the target service.

### 15.4 Ticket Cache Problems

Possible causes:

- Incorrect `KRB5CCNAME` path.
- Missing ticket cache.
- Expired ticket.
- Incorrect file permissions.
- Ticket belonging to another domain or identity.

Inspect the cache using appropriate Kerberos tools in the lab.

### 15.5 Authentication Mechanism Mismatch

Kerberos may fail when:

- The target does not support the expected authentication mechanism.
- The selected service cannot use the supplied ticket.
- The account or domain context is incorrect.
- Encryption types are incompatible.

Do not immediately assume that the password is wrong.

## 16. Practical Exercises

All exercises must be performed in an authorized Active Directory lab.

Use synthetic credentials and lab-controlled systems.

### Exercise 1 — Identify Kerberos Components

Explain the responsibilities of:

- Client.
- KDC.
- Authentication Service.
- Ticket-Granting Service.
- Target service.

**Goal:** Understand the Kerberos architecture.

### Exercise 2 — Identify Ticket Types

Compare:

```text
TGT
TGS
```

Explain:

- Which ticket is used to request service tickets?
- Which ticket is associated with access to a specific service?

**Goal:** Understand the difference between TGT and TGS.

### Exercise 3 — Identify SPNs

Examine:

```text
cifs/fileserver.lab.local
ldap/dc01.lab.local
HTTP/webserver.lab.local
MSSQLSvc/sql01.lab.local:1433
```

Identify the service associated with each SPN.

**Goal:** Understand service identity naming.

### Exercise 4 — Construct a Kerberos Command

Given:

```text
Protocol: SMB
Target: <authorized_hostname>
Username: <lab_username>
Password: <lab_password>
Domain: <lab_domain>
```

Construct the NetExec command using Kerberos authentication.

**Goal:** Use the `-k` argument correctly.

### Exercise 5 — Existing Ticket Cache

Review:

```bash
export KRB5CCNAME=/path/to/lab_ticket.ccache
nxc smb <authorized_hostname> --use-kcache
```

Explain the purpose of each command.

**Goal:** Understand ticket-cache authentication.

### Exercise 6 — KDC Selection

Construct an LDAP Kerberos authentication command using:

```text
Target: <authorized_hostname>
Domain: <lab_domain>
KDC: <domain_controller_fqdn>
```

**Goal:** Understand the `--kdcHost` argument.

### Exercise 7 — Troubleshooting

A Kerberos authentication attempt fails with:

```text
KRB_AP_ERR_SKEW
```

Identify the likely cause and describe how you would investigate it.

**Goal:** Understand Kerberos time synchronization.

### Exercise 8 — Security Review

Write a short explanation of why the following files and values must be protected:

- NTLM hashes.
- AES keys.
- Kerberos ticket caches.
- Plaintext passwords.

**Goal:** Understand the security implications of credential exposure.

## 17. Knowledge Check

**Question 1**

What is Kerberos?

A. A file-sharing protocol.  
B. A ticket-based authentication protocol.  
C. A database engine.  
D. A network scanning tool.

**Question 2**

What does KDC stand for?

A. Key Distribution Center.  
B. Kerberos Domain Client.  
C. Key Data Connection.  
D. Kernel Distribution Controller.

**Question 3**

Which component issues TGT tickets?

A. SMB Server.  
B. Authentication Service.  
C. DNS Server.  
D. LDAP Client.

**Question 4**

What is the primary purpose of a TGT?

A. Access a specific SMB share directly.  
B. Request service tickets.  
C. Resolve DNS records.  
D. Encrypt a plaintext password.

**Question 5**

What does an SPN identify?

A. A network interface.  
B. A service instance associated with an account.  
C. A user's password.  
D. A DNS server.

**Question 6**

Which NetExec argument enables Kerberos authentication?

A. `-H`  
B. `-k`  
C. `-p`  
D. `-id`

**Question 7**

What does `--use-kcache` do?

A. Creates a new Windows account.  
B. Uses an existing Kerberos ticket cache.  
C. Disables Kerberos.  
D. Changes the target protocol.

**Question 8**

What does `--kdcHost` specify?

A. The target's SMB share.  
B. The KDC hostname.  
C. The username.  
D. The ticket expiration time.

**Question 9**

What can cause `KRB_AP_ERR_SKEW`?

A. Clock differences between systems.  
B. An incorrect SMB share name.  
C. A missing local administrator account.  
D. An incorrect output filename.

**Question 10**

Why should Kerberos ticket caches be protected?

A. They contain sensitive authentication material.  
B. They are ordinary log files.  
C. They contain no account information.  
D. They automatically expire immediately.

## 18. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Kerberos is a ticket-based authentication protocol. |
| 2 | A | KDC stands for Key Distribution Center. |
| 3 | B | The Authentication Service issues TGTs. |
| 4 | B | A TGT allows the client to request service tickets. |
| 5 | B | An SPN identifies a service instance. |
| 6 | B | `-k` enables Kerberos authentication. |
| 7 | B | `--use-kcache` uses an existing ticket cache. |
| 8 | B | `--kdcHost` specifies the KDC hostname. |
| 9 | A | Significant clock differences can cause Kerberos authentication failures. |
| 10 | A | Ticket caches contain sensitive authentication material. |

## 19. Key Takeaways

- Kerberos is a ticket-based authentication protocol.
- Active Directory domain controllers commonly host the KDC.
- The Authentication Service issues TGTs.
- The Ticket-Granting Service issues service tickets.
- SPNs identify service instances.
- NetExec uses `-k` to enable Kerberos authentication.
- `--use-kcache` allows authentication using an existing ticket cache.
- `--aesKey` supplies an AES key.
- `--kdcHost` specifies the KDC hostname.
- Correct DNS resolution and time synchronization are important.
- Ticket caches and authentication keys must be protected.

## 20. Next Lesson

**Lesson 26 — Domain Authentication**

In the next lesson, we will focus on domain authentication in Active Directory environments, including domain context, domain-qualified usernames, domain controllers, and the differences between domain and local account authentication.

---

## 21. References

1. [NetExec Wiki — Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
2. [NetExec Official Repository](https://github.com/Pennyw0rth/NetExec)
3. [Microsoft Learn — Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
4. [Microsoft Learn — Service Principal Names](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names)
5. [MIT Kerberos Documentation](https://web.mit.edu/kerberos/)

---

**NetExec Master Academy**  
*Advanced Network Security Assessment & Enumeration*  
**Part 04 — Advanced Usage**  
**Lesson 25 — Kerberos Authentication**