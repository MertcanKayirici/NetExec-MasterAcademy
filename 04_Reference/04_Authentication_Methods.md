# NetExec Authentication Methods Reference

## 1. Overview

Authentication is one of the core capabilities of NetExec.

NetExec supports several authentication mechanisms depending on the selected protocol and the target service configuration.

This document covers:

- Username and password authentication
- NTLM hash authentication
- Kerberos authentication
- Existing Kerberos ticket authentication
- Local account authentication
- Domain account authentication
- AES key authentication
- Certificate-based authentication
- Credential database integration
- Authentication troubleshooting

**General syntax:**

```bash
nxc <protocol> <target> [authentication_options]
```

> Authentication support varies by protocol. Always verify the options available for the selected protocol.

---

## 2. Authentication Methods Overview

| Authentication Method | NetExec Argument | Description |
|---|---|---|
| Password | `-u`, `-p` | Username and plaintext password |
| NTLM Hash | `-u`, `-H` | NTLM hash-based authentication |
| Kerberos | `-k` | Use Kerberos authentication |
| Existing Kerberos Ticket | `--use-kcache` | Use an existing Kerberos credential cache |
| AES Key | `-aesKey` | Authenticate using a Kerberos AES key |
| Local Authentication | `--local-auth` | Authenticate against a local account |
| Domain Authentication | `-d` | Specify the domain context |
| Certificate Authentication | `--pfx-cert`, `--pem-cert` | Certificate-based authentication |
| Database Credentials | `-id` | Use credentials stored in the NetExec database |

---

## 3. Username and Password Authentication

### 3.1 Overview

Password authentication is the most common authentication method.

It requires:

- A valid username
- A valid password
- A reachable target service
- Appropriate authentication configuration

### 3.2 Basic Syntax

```bash
nxc <protocol> <target> \
    -u <lab_username> \
    -p <lab_password>
```

### 3.3 SMB Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 3.4 LDAP Example

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 3.5 WinRM Example

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 3.6 Special Characters

Passwords containing special characters should be quoted.

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<password_with_special_characters>'
```

If a credential begins with a dash, the long argument format can avoid command-line parsing problems:

```bash
nxc smb <authorized_target> \
    -u='<lab_username>' \
    -p='<lab_password>'
```

### 3.7 Important Notes

- Password authentication does not guarantee administrative access.
- A successful login confirms authentication, not unrestricted authorization.
- Passwords should not be written directly into shared scripts or public documentation.
- Use dedicated lab accounts.

---

## 4. NTLM Hash Authentication

### 4.1 Overview

NTLM hash authentication allows NetExec to authenticate using an NTLM hash instead of the original plaintext password.

This technique is commonly called Pass-the-Hash (PtH).

NetExec supports NTLM hash authentication on applicable protocols.

### 4.2 Basic Syntax

```bash
nxc <protocol> <target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.3 SMB Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.4 NTLM Hash Structure

A traditional NTLM credential representation may contain two hashes:

```text
LM_HASH:NT_HASH
```

NetExec can accept the NT hash alone or the combined LM:NT representation where supported.

### 4.5 Authentication Options

| Argument | Description |
|---|---|
| `-u` | Username |
| `-H` | NTLM hash |
| `-d` | Domain context |
| `--local-auth` | Local account authentication |

### 4.6 Domain Hash Authentication

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.7 Local Hash Authentication

```bash
nxc smb <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.8 Important Notes

- An NTLM hash is sensitive authentication material.
- Hash authentication does not reveal the original plaintext password.
- Not all protocols support NTLM hash authentication.
- Kerberos authentication using a hash is a separate mechanism from ordinary NTLM Pass-the-Hash.
- Protect hashes as carefully as passwords.

---

## 5. Kerberos Authentication

### 5.1 Overview

Kerberos is a network authentication protocol commonly used in Active Directory environments.

It uses tickets to authenticate users and services.

NetExec supports Kerberos authentication through two main approaches:

1. Obtain and use Kerberos tickets through supplied credentials or keys.
2. Use an existing Kerberos credential cache.

### 5.2 Important Kerberos Components

| Component | Description |
|---|---|
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| ST | Service Ticket |
| SPN | Service Principal Name |
| KRB5CCNAME | Environment variable identifying the Kerberos credential cache |

### 5.3 Basic Kerberos Syntax

```bash
nxc <protocol> <authorized_hostname> \
    -u <lab_username> \
    -p <lab_password> \
    -k
```

### 5.4 SMB Kerberos Example

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k
```

### 5.5 LDAP Kerberos Example

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k \
    --kdcHost <domain_controller_fqdn>
```

### 5.6 KDC Host

The KDC host can be specified with:

```bash
--kdcHost <domain_controller_fqdn>
```

Example:

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k \
    --kdcHost <domain_controller_fqdn>
```

### 5.7 Kerberos Requirements

Kerberos authentication may require:

- Correct domain information
- Correct hostname resolution
- Reachability of the KDC
- Correct system time
- Valid credentials or keys
- Appropriate service principal names

**Important:** When Kerberos is used, hostnames and fully qualified domain names are generally preferred over IP addresses because service principal name resolution depends on the service identity.

---

## 6. Existing Kerberos Ticket Authentication

### 6.1 Overview

NetExec can use an existing Kerberos credential cache.

This is useful when a valid Kerberos ticket has already been obtained in an authorized environment.

The environment variable `KRB5CCNAME` identifies the credential cache file.

### 6.2 Set the Credential Cache

```bash
export KRB5CCNAME=<path_to_authorized_ccache>
```

### 6.3 Use the Existing Ticket

```bash
nxc smb <authorized_hostname> \
    --use-kcache
```

### 6.4 Specify a Username

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    --use-kcache
```

### 6.5 Verify the Environment Variable

```bash
echo "$KRB5CCNAME"
```

### 6.6 Important Notes

- The credential cache must exist.
- The ticket must be valid and suitable for the target service.
- DNS and time synchronization can affect Kerberos authentication.
- Protect credential cache files as sensitive authentication material.
- A ticket for one service does not automatically guarantee access to another service.

---

## 7. AES Key Authentication

### 7.1 Overview

Kerberos supports AES encryption keys as authentication material.

NetExec provides the `-aesKey` argument for this authentication method.

### 7.2 Basic Syntax

```bash
nxc <protocol> <authorized_hostname> \
    -u <lab_username> \
    -aesKey <AES_KEY>
```

### 7.3 SMB Example

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -aesKey <AES_KEY>
```

### 7.4 Important Notes

- AES keys are sensitive authentication material.
- The key must correspond to the intended account and encryption context.
- AES key authentication is Kerberos-related.
- Verify support and argument syntax with the installed NetExec version.

---

## 8. Local Authentication

### 8.1 Overview

Local authentication uses an account defined on the target computer rather than a domain account.

This is common in Windows environments where local administrator accounts are configured independently.

### 8.2 Basic Syntax

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --local-auth
```

### 8.3 Local Hash Authentication

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH> \
    --local-auth
```

### 8.4 Local Authentication vs Domain Authentication

| Feature | Local Authentication | Domain Authentication |
|---|---|---|
| Account location | Target computer | Active Directory |
| Identity context | Local Security Account Manager | Domain account database |
| Account scope | Usually one computer | Domain-wide |
| Typical use | Local administration | Domain access |
| NetExec option | `--local-auth` | `-d` |

### 8.5 Important Notes

- A local account may have different credentials on different computers.
- Local account permissions are defined on the target.
- A successful local login does not automatically provide domain privileges.
- Local account authentication behavior can be affected by Windows security policies.

---

## 9. Domain Authentication

### 9.1 Overview

Domain authentication uses an account associated with an Active Directory domain.

The domain context can be specified using the `-d` argument.

### 9.2 Basic Syntax

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p <lab_password>
```

### 9.3 Domain Hash Authentication

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 9.4 Domain Username Format

A domain identity may also be represented using:

```text
DOMAIN\username
```

Example command:

```bash
nxc smb <authorized_target> \
    -u '<lab_domain>\<lab_username>' \
    -p '<lab_password>'
```

The exact domain parsing behavior can vary with protocol and command-line options. Use `-d` when an explicit domain argument is appropriate.

### 9.5 Important Notes

- Domain authentication requires a valid domain identity.
- The target must support the selected authentication mechanism.
- Domain membership does not imply administrative permissions.
- Kerberos may require a hostname rather than an IP address.

---

## 10. Certificate-Based Authentication

### 10.1 Overview

NetExec supports certificate-based authentication.

Depending on the authentication mode, certificates can be used for Kerberos PKINIT or LDAP Schannel authentication.

Supported certificate input formats include:

- PFX certificate files
- Base64-encoded PFX certificates
- PEM certificate and private key files

### 10.2 PFX Certificate

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    --pfx-cert <certificate_file>
```

If the PFX file is password-protected:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    --pfx-cert <certificate_file> \
    --pfx-pass <certificate_password>
```

### 10.3 Base64 PFX Certificate

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    --pfx-base64 <base64_certificate>
```

### 10.4 PEM Certificate

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    --pem-cert <certificate_file> \
    --pem-key <private_key_file>
```

### 10.5 PKINIT

PKINIT allows certificate-based authentication through Kerberos.

NetExec can request a Ticket Granting Ticket using the certificate.

This requires suitable certificate and KDC configuration.

### 10.6 LDAP Schannel

LDAP Schannel provides certificate-based LDAP authentication without using Kerberos PKINIT.

Example:

```bash
nxc ldap <authorized_target> \
    --pfx-cert <certificate_file> \
    --schannel
```

With LDAPS:

```bash
nxc ldap <authorized_target> \
    --pfx-cert <certificate_file> \
    --schannel \
    --port 636
```

**Important distinctions:**

- PKINIT uses the certificate to obtain a Kerberos ticket.
- Schannel presents the certificate during the LDAP TLS connection.
- `--schannel` is LDAP-specific.
- Schannel does not provide a Kerberos ticket or reusable password/hash.
- Certificate and private key files must be protected.

---

## 11. Credentials Stored in the NetExec Database

### 11.1 Overview

NetExec can store credentials in its database.

Instead of specifying a credential repeatedly, an assessment can reference its database credential ID.

### 11.2 Basic Syntax

```bash
nxc <protocol> <target> \
    -id <credential_id>
```

### 11.3 Example

```bash
nxc smb <authorized_target> \
    -id <credential_id>
```

### 11.4 Multiple Credential IDs

```bash
nxc smb <authorized_target> \
    -id <credential_id_1> <credential_id_2>
```

### 11.5 Benefits

- Reduces repeated credential entry.
- Supports organized assessment workflows.
- Keeps credential references within the NetExec database.
- Makes it easier to reuse authorized test credentials.

Database credentials remain sensitive and should be protected.

---

## 12. Authentication Result Interpretation

NetExec displays authentication results in its command output.

### 12.1 Common Indicators

| Indicator | General Meaning |
|---|---|
| `[+]` | Successful authentication or operation |
| `[-]` | Failed authentication or operation |
| `[!]` | Warning or notable condition |
| `[*]` | Informational output |
| `(Pwn3d!)` | Indicates a protocol-specific administrative or execution capability check succeeded |

### 12.2 Important Interpretation Rules

A successful authentication does not necessarily mean:

- The account is a domain administrator.
- The account is a local administrator.
- The account can access every share.
- The account can execute commands through every protocol.
- The account has unrestricted access to the target.

The meaning of `(Pwn3d!)` is protocol-dependent.

For example:

- SMB: commonly indicates local administrative access.
- WinRM: indicates a level of remote execution capability.
- SSH: can indicate root-level access.
- LDAP: may indicate a directory privilege-related result.

Always interpret output in the context of the selected protocol.

---

## 13. Authentication Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Login failed | Incorrect username or password | Verify credentials |
| Domain authentication failed | Incorrect domain context | Check `-d` and account format |
| Local authentication failed | Account is not valid locally | Verify target-local account |
| Hash authentication failed | Invalid or unsupported hash format | Check hash format and protocol |
| Kerberos error | KDC or ticket issue | Verify DNS, time, and KDC |
| Ticket cache not found | Incorrect `KRB5CCNAME` | Verify the cache path |
| Certificate authentication failed | Invalid certificate or unsupported configuration | Check certificate and KDC requirements |
| Access denied | Insufficient permissions | Review target permissions |
| Authentication works by hostname but not IP | Kerberos SPN or name resolution issue | Use the correct FQDN |
| Account lockout | Authentication policy triggered | Stop attempts and investigate policy |

### Diagnostic Commands

```bash
# Check NetExec version
nxc --version

# Check protocol options
nxc smb --help

# Check Kerberos cache variable
echo "$KRB5CCNAME"

# Check current Kerberos tickets
klist
```

---

## 14. Authentication Decision Matrix

| Situation | Recommended Method |
|---|---|
| Valid plaintext credentials | Password authentication |
| Authorized NTLM hash available | NTLM hash authentication |
| Active Directory Kerberos environment | Kerberos authentication |
| Existing valid Kerberos ticket | `--use-kcache` |
| Valid Kerberos AES key available | AES key authentication |
| Target-local account | `--local-auth` |
| Active Directory account | Domain authentication |
| Authorized certificate available | Certificate authentication |
| Credentials already stored in NXC database | `-id` |

---

## 15. Security Best Practices

1. Use only credentials explicitly authorized for the assessment.
2. Treat passwords, hashes, AES keys, tickets, and private keys as secrets.
3. Avoid placing real credentials in shell history.
4. Do not share credential cache files.
5. Prefer dedicated lab accounts.
6. Verify whether an account is local or domain-based.
7. Understand the distinction between NTLM and Kerberos.
8. Check certificate validity and trust configuration.
9. Avoid excessive authentication attempts.
10. Stop testing if account lockout or unexpected security alerts occur.
11. Protect NetExec database files.
12. Record authentication results without exposing secret material.

---

## 16. Quick Authentication Command Index

| Method | Command Pattern |
|---|---|
| Password | `-u <lab_username> -p <lab_password>` |
| NTLM hash | `-u <lab_username> -H <NT_HASH>` |
| Kerberos | `-u <lab_username> -p <lab_password> -k` |
| Existing ticket | `--use-kcache` |
| AES key | `-u <lab_username> -aesKey <AES_KEY>` |
| Local account | `--local-auth` |
| Domain account | `-d <lab_domain>` |
| PFX certificate | `--pfx-cert <certificate_file>` |
| PEM certificate | `--pem-cert <certificate_file> --pem-key <private_key_file>` |
| LDAP Schannel | `--schannel` |
| Database credential | `-id <credential_id>` |

---

## 17. References

### Official NetExec Documentation

- [Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
- [Using Certificates](https://www.netexec.wiki/getting-started/using-certificates)
- [SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [Checking Credentials — Local](https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local)
- [NetExec Official Wiki](https://www.netexec.wiki/)

### Additional References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

---

## 18. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 04 - Authentication Methods |
| Document Type | Authentication Reference |
| Language | English |
| Tool | NetExec |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*