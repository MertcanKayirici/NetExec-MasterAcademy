# 26. Domain Authentication

## 1. Overview

Domain authentication is a fundamental concept when working with Windows Active Directory environments.

In a domain-based network, user accounts are centrally managed by Active Directory. Instead of maintaining separate credentials on every computer, organizations can authenticate users through domain controllers.

NetExec supports domain-based authentication across several protocols. Understanding how domain context is identified and supplied is essential for reliable authentication and enumeration.

This lesson explains:

- Active Directory domain authentication.
- Domain-qualified usernames.
- User Principal Names (UPNs).
- The `-d` option in NetExec.
- Domain authentication across different protocols.
- Domain controllers, DNS, and name resolution.
- The difference between authentication and authorization.
- Common domain authentication problems.

All commands in this lesson are intended for authorized lab environments.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain how domain authentication works.
2. Identify the difference between domain and local accounts.
3. Recognize common domain username formats.
4. Use the `-d` option where supported.
5. Understand how DNS affects domain authentication.
6. Distinguish successful authentication from administrative privileges.
7. Identify common domain authentication failures.
8. Understand domain authentication in multi-domain environments.

---

## 3. Understanding Domain Authentication

### 3.1 What Is a Domain Account?

A domain account is an identity managed centrally by Active Directory.

For example, an organization might have:

```text
Domain: CORP.LOCAL

Users:
    alice
    bob
    administrator

Computers:
    WS01
    WS02
    SERVER01
```

These accounts are stored and managed through Active Directory.

A domain user can potentially authenticate to multiple domain-joined systems, depending on the account's permissions and the target system's security configuration.

### 3.2 Domain Controller

A Domain Controller (DC) is a Windows Server system that provides Active Directory authentication and directory services.

Its responsibilities include:

- Authenticating domain users.
- Managing directory information.
- Processing Kerberos authentication requests.
- Supporting NTLM authentication where enabled.
- Providing domain-related information.
- Enforcing domain security policies.

NetExec may need to identify or communicate with domain infrastructure depending on the selected protocol and authentication method.

### 3.3 Domain Authentication Flow

A simplified domain authentication process looks like this:

```text
+------------------+
| NetExec Client   |
+------------------+
         |
         | Authentication request
         v
+------------------+
| Target System    |
+------------------+
         |
         | Domain authentication
         v
+------------------+
| Domain Controller|
+------------------+
         |
         | Authentication result
         v
+------------------+
| Target System    |
+------------------+
         |
         | Access decision
         v
+------------------+
| NetExec Result   |
+------------------+
```

The exact communication flow depends on the protocol and authentication mechanism.

For Kerberos, the Key Distribution Center (KDC) is part of the domain controller infrastructure.

For a deeper explanation of Kerberos tickets and authentication, review Lesson 25.

---

## 4. Domain Username Formats

Domain authentication commonly uses two username formats.

### 4.1 DOMAIN\Username

The traditional Windows domain-qualified username format is:

```text
DOMAIN\username
```

Example:

```text
CORP\alice
```

This identifies:

- Domain: `CORP`
- Username: `alice`

In NetExec, a domain-qualified username can be supplied directly:

```bash
nxc smb <authorized_target> -u 'CORP\alice' -p '<lab_password>'
```

The exact domain name depends on the lab environment.

### 4.2 User Principal Name (UPN)

A UPN resembles an email address:

```text
username@domain
```

Example:

```text
alice@corp.local
```

A UPN identifies the user through a domain-style sign-in name.

Example:

```bash
nxc smb <authorized_target> -u 'alice@corp.local' -p '<lab_password>'
```

The UPN suffix does not always have to match the Active Directory DNS domain name. Organizations can configure alternative UPN suffixes.

### 4.3 Comparing Username Formats

| Format | Example | Description |
|---|---|---|
| Domain-qualified | `CORP\alice` | Explicit domain and username |
| UPN | `alice@corp.local` | User Principal Name |
| Username only | `alice` | Requires domain context to be determined or supplied |

The correct format depends on the target protocol, authentication mechanism, and environment configuration.

---

## 5. The `-d` Domain Option

NetExec provides the `-d` option to specify a domain.

General syntax:

```bash
nxc <protocol> <target> -u <username> -p <password> -d <domain>
```

Example:

```bash
nxc smb <authorized_target> -u '<lab_username>' -p '<lab_password>' -d '<lab_domain>'
```

This tells NetExec which domain context to use for authentication.

### 5.1 Why Is `-d` Important?

Sometimes NetExec cannot automatically determine the domain.

This can happen when:

- SMB is unavailable.
- The target does not expose sufficient domain information.
- The selected protocol does not provide domain discovery.
- The environment requires an explicitly supplied domain.

The NetExec Wiki documents the use of `-d DOMAIN` for WinRM and MSSQL authentication when SMB is unavailable.

### 5.2 WinRM Example

```bash
nxc winrm <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

### 5.3 MSSQL Example

```bash
nxc mssql <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

**Important:** Do not assume that `-d` behaves identically across every protocol. Consult the relevant protocol documentation for protocol-specific authentication options.

### 5.4 `-d` vs Domain-Qualified Username

These approaches provide domain context in different ways:

```bash
# Domain supplied as part of the username
nxc smb <authorized_target> \
    -u '<lab_domain>\<lab_username>' \
    -p '<lab_password>'
```

```bash
# Domain supplied separately
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

Avoid supplying conflicting domain information through multiple formats. Use a consistent identity representation.

---

## 6. Domain Authentication vs Local Authentication

One of the most important distinctions in Windows environments is the difference between domain accounts and local accounts.

### 6.1 Domain Account

A domain account is managed by Active Directory.

Example:

```text
CORP\administrator
```

The account belongs to the `CORP` domain.

### 6.2 Local Account

A local account is managed by the individual Windows computer.

Example:

```text
SERVER01\administrator
```

The account belongs to the local computer named `SERVER01`.

Even if two computers have accounts with identical usernames and passwords, they are not automatically the same identity.

### 6.3 NetExec Local Authentication

For protocols that support it, NetExec provides the `--local-auth` option.

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

This requests authentication using the target's local account context rather than a domain account context.

The option is protocol-dependent. Review the relevant protocol documentation before using it.

### 6.4 Comparison

| Feature | Domain Account | Local Account |
|---|---|---|
| Account management | Active Directory | Individual computer |
| Identity scope | Domain | Local machine |
| Example | `CORP\alice` | `SERVER01\alice` |
| Central management | Yes | No |
| NetExec context | Domain credentials | `--local-auth` where supported |

Local authentication is covered in more detail in Lesson 27.

---

## 7. DNS and Domain Controller Discovery

Domain authentication depends heavily on correct name resolution.

Active Directory environments commonly use DNS records to locate domain services.

### 7.1 Why DNS Matters

Consider the following environment:

```text
Domain:
    corp.local

Domain Controller:
    dc01.corp.local

Domain Controller IP:
    192.0.2.10
```

The hostname `dc01.corp.local` must resolve to the correct IP address.

If DNS is incorrectly configured, domain-related authentication can fail even when the credentials are valid.

### 7.2 Important DNS Concepts

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| SRV | Locates services such as LDAP and Kerberos |
| PTR | Maps an IP address to a hostname |

Active Directory uses DNS SRV records to advertise important domain services.

### 7.3 Basic DNS Checks

On a Linux lab machine:

```bash
nslookup <domain_controller_fqdn>
```

Check a domain's LDAP service records:

```bash
nslookup -type=SRV _ldap._tcp.dc._msdcs.<lab_domain>
```

Check Kerberos service records:

```bash
nslookup -type=SRV _kerberos._tcp.<lab_domain>
```

These commands help determine whether the domain's DNS infrastructure is discoverable.

### 7.4 Hostname vs IP Address

For some authentication workflows, especially Kerberos, using the target's hostname or FQDN is important.

Example:

```bash
nxc smb <authorized_hostname> -u '<lab_username>' -p '<lab_password>' -k
```

Using an IP address instead of a hostname can cause Kerberos service principal name or name-resolution problems.

Refer to Lesson 25 for Kerberos-specific requirements.

---

## 8. Domain Authentication and Authentication Protocols

Domain authentication can involve different authentication mechanisms.

### 8.1 NTLM

NTLM is a challenge-response authentication protocol.

In an Active Directory environment, NTLM authentication may be used when the protocol and system configuration permit it.

NetExec can perform NTLM-based authentication using supported credentials.

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

### 8.2 Kerberos

Kerberos is a ticket-based authentication protocol.

It relies on domain infrastructure and requires appropriate domain and service information.

Example:

```bash
nxc smb <authorized_hostname> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>' \
    -k
```

The `-k` option enables Kerberos authentication.

Depending on the environment, Kerberos may also require additional configuration, such as specifying a KDC host:

```bash
nxc smb <authorized_hostname> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>' \
    -k \
    --kdcHost '<domain_controller_fqdn>'
```

### 8.3 NTLM vs Kerberos

| Feature | NTLM | Kerberos |
|---|---|---|
| Authentication model | Challenge-response | Ticket-based |
| KDC required | No | Yes |
| DNS importance | Environment-dependent | Particularly important |
| Service tickets | No | Yes |
| NetExec option | Protocol defaults and configuration | `-k` |

The authentication method available to NetExec depends on the protocol, target configuration, and supplied options.

---

## 9. Authentication Success vs Authorization

A successful login does not automatically mean administrative access.

These are two different security concepts.

### 9.1 Authentication

Authentication answers:

> Is this identity valid?

For example:

```text
[+] CORP\alice:<redacted>
```

This indicates that the credentials were accepted.

### 9.2 Authorization

Authorization answers:

> What is this identity allowed to do?

A domain user may successfully authenticate but still have limited permissions on the target system.

For example:

```text
[+] CORP\alice:<redacted>
```

does not necessarily mean that the user:

- Is a local administrator.
- Is a Domain Admin.
- Can execute remote commands.
- Can access every network share.
- Can modify Active Directory objects.

### 9.3 Understanding `Pwn3d!`

NetExec can append `(Pwn3d!)` to successful authentication output when its protocol-specific checks indicate relevant execution or administrative capability.

Example:

```text
[+] CORP\administrator:<redacted> (Pwn3d!)
```

The exact meaning depends on the protocol.

For SMB, it most commonly indicates local administrative access to the target.

For LDAP, the indicator relates to directory privileges and is not equivalent to SMB local administrator access.

Never interpret `Pwn3d!` as a universal indication of Domain Admin membership.

---

## 10. Multi-Domain Environments

Some Active Directory environments contain multiple domains.

Example:

```text
corp.local
    |
    +--- europe.corp.local
    |
    +--- asia.corp.local
```

Each domain may have its own users, computers, and domain controllers.

### 10.1 Domain-Qualified Usernames

A credential file can contain users from multiple domains.

Example file:

```text
# users.txt

CORP\alice
EUROPE\bob
ASIA\charlie
```

NetExec's credential documentation describes using a username file containing domain-qualified usernames.

Example:

```bash
nxc smb <authorized_target> \
    -u users.txt \
    -p '<lab_password>'
```

Use only credentials and targets explicitly authorized for the exercise.

### 10.2 Domain Trust

A domain trust is a relationship that can allow authentication across domain boundaries.

However, a trust relationship does not automatically grant access to every resource in another domain.

Access still depends on:

- Trust configuration.
- Account permissions.
- Resource permissions.
- Authentication policies.
- Domain security restrictions.

### 10.3 Important Consideration

A user from one domain may be able to authenticate to a system in another domain, but authentication and authorization must still be evaluated separately.

Do not assume that every domain account is valid across every trusted domain.

---

## 11. Common Domain Authentication Problems

| Problem | Possible Cause | What to Check |
|---|---|---|
| Authentication fails | Incorrect credentials | Username and password |
| Domain not identified | Missing domain context | Username format or `-d` |
| Kerberos fails | Incorrect hostname | FQDN and SPN |
| KDC unavailable | DNS or network issue | KDC reachability |
| Clock skew error | Time synchronization problem | Client and domain controller clocks |
| SMB works but WinRM fails | Different service permissions | WinRM authorization |
| Login succeeds without admin access | Insufficient privileges | Local groups and permissions |
| Wrong account context | Domain/local mismatch | `--local-auth` and domain format |

### 11.1 Troubleshooting Checklist

Before assuming credentials are invalid:

1. Confirm the username.
2. Confirm the password or other credential.
3. Verify the domain name.
4. Check whether the account is local or domain-based.
5. Verify DNS resolution.
6. Confirm target service availability.
7. Check the selected authentication protocol.
8. Verify the account's permissions on the target.

---

## 12. Practical Examples

All examples below use placeholders for an authorized lab.

### Example 1: Domain Authentication over SMB

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

Purpose:

- Connect to the target through SMB.
- Supply a domain username.
- Supply the domain context.
- Attempt authentication.

### Example 2: Domain Authentication over WinRM

```bash
nxc winrm <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

Purpose:

- Authenticate through WinRM.
- Explicitly provide the domain.
- Evaluate whether the account has the necessary WinRM access.

### Example 3: Domain Authentication over MSSQL

```bash
nxc mssql <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

Purpose:

- Attempt Windows-based authentication to MSSQL.
- Supply domain context.

### Example 4: Kerberos Domain Authentication

```bash
nxc smb <authorized_hostname> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>' \
    -k
```

Purpose:

- Use Kerberos authentication.
- Provide a hostname suitable for the Kerberos workflow.
- Supply the domain context.

### Example 5: Domain Authentication with a Username File

Create a file:

```text
# users.txt

CORP\alice
CORP\bob
CORP\charlie
```

Run:

```bash
nxc smb <authorized_target> \
    -u users.txt \
    -p '<lab_password>'
```

Purpose:

- Supply multiple domain-qualified usernames.
- Use the same authorized lab password for the test.
- Observe the authentication results.

---

## 13. Practical Exercises

### Exercise 1: Identify Username Formats

Given:

```text
Domain: LAB.LOCAL
Username: student
```

Write:

1. The domain-qualified username.
2. The UPN.
3. The username without domain context.

### Exercise 2: Build a Domain Authentication Command

You have:

```text
Target: <authorized_target>
Domain: LAB
Username: student
Password: <lab_password>
Protocol: SMB
```

Write a NetExec command using the `-d` option.

### Exercise 3: WinRM Authentication

Create a command that:

- Uses the WinRM protocol.
- Targets an authorized lab system.
- Uses a domain username.
- Explicitly supplies the domain.

### Exercise 4: DNS Troubleshooting

The domain controller is:

```text
dc01.lab.local
```

Write commands to:

1. Resolve its hostname.
2. Query the LDAP SRV record.
3. Query the Kerberos SRV record.

### Exercise 5: Authentication vs Authorization

NetExec reports:

```text
[+] LAB\student:<redacted>
```

No `Pwn3d!` indicator is displayed.

Explain what can and cannot be concluded from this output.

### Exercise 6: Multi-Domain Environment

Create a username file containing:

```text
LAB\student
EUROPE\analyst
ASIA\operator
```

Write a command that uses this file for an authorized SMB lab target.

---

## 14. Knowledge Check

**Question 1**

What is the primary purpose of a domain controller?

A. Hosting websites  
B. Managing domain authentication and directory services  
C. Encrypting every network packet  
D. Assigning application permissions only  

**Question 2**

Which format represents a domain-qualified username?

A. `username@ip`  
B. `DOMAIN\username`  
C. `ip\username`  
D. `username/domain/ip`  

**Question 3**

What does the `-d` option specify in NetExec?

A. A destination directory  
B. A database name  
C. A domain context  
D. A DNS server  

**Question 4**

Which NetExec option requests local authentication where supported?

A. `-k`  
B. `--local-auth`  
C. `--kdcHost`  
D. `-x`  

**Question 5**

What does successful authentication prove?

A. The account is automatically Domain Admin  
B. The account has unrestricted access  
C. The supplied identity was accepted  
D. The account can execute remote commands everywhere  

**Question 6**

Which DNS record type is commonly used to advertise domain services?

A. SRV  
B. TXT only  
C. MX  
D. CNAME only  

**Question 7**

Which option enables Kerberos authentication in NetExec?

A. `-d`  
B. `-u`  
C. `-k`  
D. `-p`  

**Question 8**

Does a domain trust automatically grant access to every resource in another domain?

A. Yes  
B. No  

---

## 15. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | Domain controllers provide Active Directory services and authentication. |
| 2 | B | `DOMAIN\username` explicitly identifies the domain and account. |
| 3 | C | `-d` supplies domain context. |
| 4 | B | `--local-auth` requests local authentication where supported. |
| 5 | C | Authentication does not automatically establish authorization. |
| 6 | A | SRV records advertise service locations. |
| 7 | C | `-k` enables Kerberos authentication. |
| 8 | B | Trust does not automatically grant resource permissions. |

---

## 16. Key Takeaways

- Domain accounts are centrally managed through Active Directory.
- Domain controllers provide authentication and directory services.
- `DOMAIN\username` and UPN are common domain identity formats.
- NetExec provides `-d` to specify domain context.
- The exact behavior of domain authentication depends on the selected protocol.
- DNS is important for locating Active Directory services.
- Kerberos authentication requires appropriate domain and service information.
- Local authentication and domain authentication represent different identity contexts.
- Successful authentication does not automatically mean administrative access.
- Domain trusts do not automatically grant unrestricted access.

---

## 17. Next Lesson

**Lesson 27 — Local Authentication**

In the next lesson, we will explore:

- Windows local accounts.
- Local Security Authority (LSA) concepts.
- Local account authentication.
- NetExec's `--local-auth` option.
- Local administrator accounts.
- Domain account vs local account behavior.
- Practical local authentication workflows.

---

## 18. References

1. NetExec Wiki — Checking Credentials (Domain)  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/smb-protocol/authentication/checking-credentials-domain.md

2. NetExec Wiki — Using Credentials  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/using-credentials.md

3. NetExec Wiki — WinRM Authentication  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/winrm-protocol/authentication.md

4. NetExec Wiki — MSSQL Authentication  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/mssql-protocol/authentication.md

5. NetExec Wiki — Checking Credentials (Local)  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/smb-protocol/authentication/checking-credentials-local.md

6. Microsoft Learn — Active Directory Domain Services  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/

---

## NetExec Master Academy

**Part 04 — Advanced Usage**

Previous Lesson: 25 — Kerberos Authentication  
Current Lesson: 26 — Domain Authentication  
Next Lesson: 27 — Local Authentication

*Learn systematically. Practice responsibly. Understand before executing.*