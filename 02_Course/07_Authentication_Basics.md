# 07 - Authentication Basics

> **NetExec Master Academy — Course 07**

---

## 1. Introduction

Authentication is the process of verifying the identity of a user, computer, or service.

In network environments, authentication determines whether a system accepts the identity information presented by a client.

NetExec supports several authentication mechanisms across its protocols, including:

- Username and password authentication
- NTLM hash authentication
- Kerberos authentication
- Local account authentication
- Domain account authentication
- Authentication using existing Kerberos tickets

The exact authentication methods available depend on the selected protocol and its implementation.

This lesson introduces the fundamental concepts behind these mechanisms.

---

## 2. Authentication vs Authorization

Authentication and authorization are related but different security concepts.

### 2.1 Authentication

Authentication answers:

**Who are you?**

Examples:

- Username and password
- NTLM authentication
- Kerberos tickets
- Certificate-based identity verification

### 2.2 Authorization

Authorization answers:

**What are you allowed to do?**

Examples:

- Accessing a shared folder
- Reading a database
- Managing a server
- Executing administrative operations

### Comparison

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verify identity | Validate a username and password |
| Authorization | Determine permissions | Check whether the user can access a resource |

A successful authentication does not automatically grant administrative privileges.

A user may authenticate successfully but have very limited permissions.

---

## 3. Authentication in NetExec

NetExec provides a common authentication interface across its supported protocols.

General command structure:

```bash
nxc <protocol> <target> -u <username> -p '<password>'
```

Example using an authorized lab target:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

The command contains:

| Argument | Purpose |
|---|---|
| `nxc` | Starts NetExec |
| `smb` | Selects the SMB protocol |
| `<authorized_target>` | Specifies the authorized target |
| `-u` | Provides the username |
| `-p` | Provides the password |

NetExec passes the supplied authentication information to the selected protocol implementation.

Different protocols may handle credentials differently.

For example, SMB, LDAP, SSH, and MSSQL do not necessarily use identical authentication mechanisms.

---

## 4. Local Accounts vs Domain Accounts

Windows environments commonly contain two important account categories.

### 4.1 Local Accounts

A local account exists on an individual computer.

Its credentials and permissions are managed by that computer.

Example:

```text
WORKSTATION01\localuser
```

The account belongs to the local machine:

```text
WORKSTATION01
    |
    ├── localuser
    ├── administrator
    └── guest
```

A local account on one computer is not automatically a valid account on another computer.

### 4.2 Domain Accounts

A domain account is managed by a centralized directory service, commonly Active Directory.

Example:

```text
CORP\john
```

The account belongs to the domain:

```text
CORP.LOCAL
    |
    ├── john
    ├── administrator
    ├── helpdesk
    └── service-account
```

Domain accounts can be used across multiple domain-joined systems, depending on their permissions and the organization's security policies.

### 4.3 Main Differences

| Feature | Local Account | Domain Account |
|---|---|---|
| Management | Individual computer | Centralized directory |
| Scope | Usually one machine | Domain environment |
| Authentication authority | Local Security Authority | Domain authentication infrastructure |
| Example | `WORKSTATION01\user` | `CORP\user` |
| Central management | Limited | Supported |

---

## 5. Domain Authentication in NetExec

NetExec supports domain authentication in protocols that implement it.

The `-d` option specifies the domain.

General structure:

```bash
nxc smb <authorized_target> \
    -d <domain> \
    -u <username> \
    -p '<lab_password>'
```

Example with placeholders:

```bash
nxc smb <authorized_target> \
    -d CORP.LOCAL \
    -u labuser \
    -p '<lab_password>'
```

In this example:

- `CORP.LOCAL` is the domain.
- `labuser` is the domain account.
- `<lab_password>` is the lab credential.

The actual authentication mechanism depends on the protocol and its configuration.

---

## 6. Local Authentication in NetExec

The `--local-auth` option requests local-account authentication in supported protocols.

General structure:

```bash
nxc smb <authorized_target> \
    -u <local_username> \
    -p '<lab_password>' \
    --local-auth
```

This tells NetExec to authenticate using the local-account context rather than the normal domain-account context.

### Important Considerations

- The account must exist on the target system.
- The password must be valid for that local account.
- Local accounts may have different permissions on different machines.
- The option is protocol-dependent.

### Domain vs Local Authentication

```text
                 Authentication
                       |
             +---------+---------+
             |                   |
             v                   v
       Domain Account       Local Account
             |                   |
             v                   v
       Domain Context       Local Context
             |                   |
             v                   v
       Domain Policies      Local Policies
```

Understanding this distinction is essential when working with Windows environments.

---

## 7. NTLM Authentication

NTLM (NT LAN Manager) is a Microsoft authentication protocol.

It uses a challenge-response mechanism to authenticate users without directly transmitting their plaintext password during the normal NTLM authentication exchange.

### 7.1 Simplified NTLM Authentication Flow

```text
       Client
          |
          | 1. Authentication Request
          v
       Server
          |
          | 2. Challenge
          v
       Client
          |
          | 3. Challenge Response
          v
       Server
          |
          | 4. Validation
          v
   Authentication Result
```

The server or an authentication authority validates the response.

### 7.2 NTLM Hashes

Windows password storage and NTLM authentication involve password-derived hash values.

An NT hash is not the plaintext password.

However, possession of an NTLM hash can still be security-sensitive because some authentication protocols allow hash-based authentication.

### 7.3 Hash Authentication in NetExec

The `-H` option specifies an NTLM hash in supported protocols.

General structure:

```bash
nxc smb <authorized_target> \
    -u <username> \
    -H <NTLM_HASH>
```

NetExec also supports the traditional LM:NT hash representation in relevant contexts.

Example using placeholders:

```bash
nxc smb <authorized_target> \
    -u <username> \
    -H '<LM_HASH>:<NT_HASH>'
```

### 7.4 Pass-the-Hash Concept

Pass-the-Hash (PtH) is an authentication technique in which an NTLM hash is used instead of the corresponding plaintext password.

Conceptually:

```text
       NTLM Hash
           |
           v
   Authentication Request
           |
           v
     NTLM Validation
           |
           v
   Authentication Result
```

The technique does not require recovering the original plaintext password.

**Security implication:** NTLM hashes must be treated as sensitive authentication material, not as harmless password metadata.

---

## 8. Kerberos Authentication

Kerberos is a network authentication protocol designed to provide secure authentication using tickets.

It is widely used in Active Directory environments.

Unlike a simple username/password exchange, Kerberos uses a trusted Key Distribution Center (KDC).

### 8.1 Main Kerberos Components

| Component | Description |
|---|---|
| Client | Requests access to a service |
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| Service Ticket | Ticket used to access a particular service |
| SPN | Service Principal Name |

The KDC is commonly associated with a domain controller in an Active Directory environment.

### 8.2 Kerberos Authentication Flow

```text
             Client
                |
                | 1. Authentication Request
                v
       Authentication Service
                |
                | 2. TGT
                v
             Client
                |
                | 3. Service Ticket Request
                v
       Ticket Granting Service
                |
                | 4. Service Ticket
                v
             Client
                |
                | 5. Service Authentication
                v
             Service
```

### 8.3 Ticket Granting Ticket (TGT)

A TGT is issued after successful initial authentication.

It allows the client to request service tickets without repeating the complete initial authentication process for every service.

### 8.4 Service Ticket

A service ticket is associated with a particular service.

The client presents it when requesting access to that service.

### 8.5 Kerberos vs NTLM

| Feature | NTLM | Kerberos |
|---|---|---|
| Authentication model | Challenge-response | Ticket-based |
| Central component | Authentication authority | KDC |
| Service tickets | No | Yes |
| TGT | No | Yes |
| Typical Windows use | Legacy and compatibility scenarios | Active Directory environments |
| Mutual authentication | More limited | Supported |

Both mechanisms can exist in the same Windows environment.

---

## 9. Kerberos Authentication in NetExec

NetExec supports Kerberos authentication in applicable protocols.

The `-k` option enables Kerberos authentication.

General structure:

```bash
nxc smb <authorized_hostname> \
    -u <username> \
    -d <domain> \
    -k
```

Depending on the environment, NetExec can use supplied credentials to handle the Kerberos authentication process.

### 9.1 Existing Kerberos Tickets

NetExec can also use an existing Kerberos credential cache.

The `KRB5CCNAME` environment variable identifies the credential-cache file.

Linux example:

```bash
export KRB5CCNAME=/path/to/lab-ticket.ccache
```

Then:

```bash
nxc smb <authorized_hostname> --use-kcache
```

The `--use-kcache` option tells NetExec to use the available Kerberos credential cache.

### 9.2 Important Kerberos Requirements

Kerberos authentication can depend on:

- Correct domain information.
- Correct hostname.
- DNS resolution.
- Time synchronization.
- KDC availability.
- Valid tickets or credentials.
- Correct service principal information.

### 9.3 Hostname vs IP Address

Kerberos relies on service identity information, including SPNs.

For this reason, hostname-based connections are often important.

The NetExec Wiki specifically notes that when NTLM authentication is unavailable, Kerberos requires the hostname and domain name rather than simply using an IP address in the documented SMB scenario.

---

## 10. Credential Types Supported by NetExec

NetExec provides multiple ways to supply authentication information.

| Credential Type | NetExec Option | Description |
|---|---|---|
| Username | `-u` | Specifies the account |
| Password | `-p` | Specifies a password |
| NTLM hash | `-H` | Specifies an NTLM hash |
| Domain | `-d` | Specifies the domain |
| Kerberos | `-k` | Enables Kerberos authentication |
| Existing ticket | `--use-kcache` | Uses a Kerberos credential cache |
| Local account | `--local-auth` | Uses local-account authentication |
| Database credential | `-id` | Selects stored credential IDs |

The exact options available depend on the selected protocol.

---

## 11. Authentication Results

NetExec displays authentication results in its output.

The SMB documentation describes the following general indicators:

| Indicator | Meaning |
|---|---|
| `[+]` | Successful authentication |
| `[-]` | Failed authentication |
| `(Pwn3d!)` | A protocol-specific privileged capability or code-execution condition was identified |

Example output structure:

```text
SMB  <target>  445  <hostname>  [+] DOMAIN\username
```

A privileged result may appear as:

```text
SMB  <target>  445  <hostname>  [+] DOMAIN\username (Pwn3d!)
```

### Important: What Does Pwn3d! Mean?

`Pwn3d!` is not simply another way of saying that authentication succeeded.

It indicates that NetExec identified a protocol-specific privileged condition.

For example, in SMB it commonly indicates local administrative access.

The interpretation differs by protocol.

A successful login without `Pwn3d!` may still represent a valid account with limited permissions.

---

## 12. Credential Management and Security

Credentials are among the most sensitive elements in a security assessment.

Incorrect credential handling can expose accounts, systems, and entire network environments.

### 12.1 Avoid Plaintext Credential Exposure

Avoid:

- Publishing real passwords in Git repositories.
- Sharing credentials in screenshots.
- Storing passwords in unprotected text files.
- Reusing production credentials in test environments.
- Including secrets in publicly accessible documentation.

### 12.2 Protect Hashes and Tickets

NTLM hashes and Kerberos tickets should also be protected.

They can contain sufficient authentication material to create security risks even when the plaintext password is unknown.

### 12.3 Use Dedicated Lab Accounts

For academy exercises:

- Create disposable lab accounts.
- Use isolated test environments.
- Assign only the permissions required.
- Rotate credentials after exercises.
- Remove temporary accounts when no longer needed.

### 12.4 Credential Storage in NetExec

NetExec maintains backend databases for information collected during its operation.

Its credential functionality includes the ability to reference stored credentials using credential IDs.

General syntax:

```bash
nxc <protocol> <target> -id <credential_id>
```

The database and workspace system will be discussed in detail in:

`21_Workspaces_and_Database.md`

---

## 13. Common Authentication Problems

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Authentication failed | Incorrect username or password | Verify lab credentials |
| Domain authentication failed | Incorrect domain context | Verify domain information |
| Local authentication failed | Account does not exist locally | Check the local account |
| NTLM authentication unavailable | NTLM disabled or restricted | Review authentication policy |
| Kerberos authentication failed | Invalid ticket or configuration | Check ticket and KDC |
| Clock synchronization error | Client and domain time differ | Check time synchronization |
| Name resolution failure | Incorrect hostname or DNS | Verify DNS configuration |
| Access denied | Authentication succeeded but permissions are insufficient | Review authorization |

### Authentication Troubleshooting Flow

```text
       Authentication Failure
                 |
                 v
       Verify Username
                 |
                 v
       Verify Credential Type
                 |
                 v
       Check Domain or Local Context
                 |
                 v
       Check Protocol Support
                 |
                 v
       Check NTLM / Kerberos Settings
                 |
                 v
       Review Permissions
```

---

## 14. Practical Exercises

Perform these exercises only in an isolated environment using accounts and systems you control.

### Exercise 1 — Identify Authentication Types

Explain the difference between:

- Username/password authentication
- NTLM authentication
- Kerberos authentication

### Exercise 2 — Local vs Domain Accounts

Create a comparison table containing:

- Account scope
- Authentication authority
- Example account format
- Typical usage

### Exercise 3 — Understand NetExec Authentication Options

Use the local help output to identify the authentication-related options:

```bash
nxc smb --help
```

Record the purpose of:

```text
-u
-p
-H
-d
-k
--local-auth
--use-kcache
```

### Exercise 4 — Authentication Output

Study these hypothetical outputs:

```text
[+] DOMAIN\labuser
```

```text
[-] DOMAIN\labuser
```

```text
[+] DOMAIN\labuser (Pwn3d!)
```

Explain the difference between the three results.

### Exercise 5 — Kerberos Concepts

Explain the relationship between:

- KDC
- AS
- TGS
- TGT
- Service Ticket

Draw the authentication sequence using a diagram.

---

## 15. Knowledge Check

1. What is the difference between authentication and authorization?
2. What is the difference between a local account and a domain account?
3. What is the purpose of `--local-auth`?
4. What does the `-H` option represent?
5. What is Pass-the-Hash?
6. What is the primary role of a KDC?
7. What is a TGT?
8. What is a Service Ticket?
9. What is the difference between `-k` and `--use-kcache`?
10. Does successful authentication automatically mean administrative access?
11. What does `(Pwn3d!)` indicate in NetExec output?
12. Why should NTLM hashes and Kerberos tickets be protected?

---

## 16. Key Takeaways

After completing this lesson, you should understand:

- The difference between authentication and authorization.
- How NetExec handles authentication information.
- The difference between local and domain accounts.
- How NTLM authentication works conceptually.
- What NTLM hashes represent.
- The basic principles of Pass-the-Hash.
- How Kerberos authentication works.
- The roles of KDC, TGT, and Service Tickets.
- How NetExec uses Kerberos tickets.
- How to interpret authentication results.
- Why credentials and authentication material must be protected.

---

## 17. Next Lesson

We have introduced the authentication mechanisms used by NetExec.

The next lesson focuses on managing credentials, understanding credential input formats, and organizing authentication information.

**Next:** `08_Credential_Management.md`

---

## References

### Official NetExec Documentation

- [Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
- [SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [Checking Credentials — Domain](https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-domain)
- [Checking Credentials — Local](https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local)

### Source Code

- [NetExec — Connection Layer](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py)
- [NetExec — GitHub Repository](https://github.com/Pennyw0rth/NetExec)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>