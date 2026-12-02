# NetExec Kerberos Reference

## 1. Overview

Kerberos is a network authentication protocol widely used in Microsoft Active Directory environments.

It provides authentication through tickets instead of transmitting passwords directly to every network service.

NetExec supports Kerberos authentication across multiple protocols, including SMB, LDAP, WinRM and other compatible services.

This reference covers:

- Kerberos fundamentals
- TGT and TGS tickets
- Domain Controller and KDC communication
- Kerberos authentication with NetExec
- Password, NTLM hash and AES key authentication
- Existing ticket cache authentication
- KDC configuration
- SPN concepts
- Kerberoasting and AS-REP Roasting assessment
- Common Kerberos errors
- Troubleshooting and best practices

**Important:** Kerberos authentication is not a separate NetExec protocol. It is an authentication method used with supported protocols.

---

## 2. Kerberos Fundamentals

### 2.1 What Is Kerberos?

Kerberos uses a trusted Key Distribution Center (KDC) to authenticate users and services.

In Active Directory, the KDC runs on Domain Controllers.

The authentication process relies on encrypted tickets.

### 2.2 Important Components

| Component | Description |
|---|---|
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| TGS Ticket | Service ticket |
| SPN | Service Principal Name |
| KRB5CCNAME | Environment variable identifying a Kerberos credential cache |
| Realm | Kerberos administrative domain |
| KDC Host | Server providing Kerberos services |

### 2.3 Kerberos Ports

| Port | Protocol | Description |
|---|---|---|
| 88 | TCP/UDP | Kerberos authentication |
| 464 | TCP/UDP | Kerberos password change |
| 389 | TCP | LDAP |
| 636 | TCP | LDAPS |
| 445 | TCP | SMB |
| 5985 | TCP | WinRM HTTP |
| 5986 | TCP | WinRM HTTPS |

Kerberos normally uses port 88. The target service still uses its own service port after authentication.

---

## 3. TGT and TGS Tickets

### 3.1 Ticket Granting Ticket (TGT)

A TGT is issued by the Authentication Service after successful initial authentication.

It allows a user to request service tickets without repeatedly submitting their password.

### 3.2 Ticket Granting Service Ticket (TGS)

A TGS ticket provides access to a particular network service.

Examples:

| SPN | Service |
|---|---|
| `cifs/server.domain.local` | SMB |
| `http/server.domain.local` | HTTP |
| `ldap/server.domain.local` | LDAP |
| `MSSQLSvc/server.domain.local:1433` | Microsoft SQL Server |
| `host/server.domain.local` | Host service |

### 3.3 Authentication Flow

```text
User
 |
 | 1. Authentication Request (AS-REQ)
 v
Domain Controller / KDC
 |
 | 2. TGT Response (AS-REP)
 v
User
 |
 | 3. Service Ticket Request (TGS-REQ)
 v
Domain Controller / KDC
 |
 | 4. Service Ticket Response (TGS-REP)
 v
User
 |
 | 5. Service Authentication
 v
Target Service
```

### 3.4 TGT vs TGS

| Feature | TGT | TGS |
|---|---|---|
| Purpose | Request service tickets | Access a specific service |
| Issued by | Authentication Service | Ticket Granting Service |
| Scope | Kerberos realm/domain | Specific service |
| Typical use | Initial authenticated session | Service access |

---

## 4. Basic NetExec Kerberos Authentication

### 4.1 General Syntax

```bash
nxc <protocol> <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k
```

The `-k` option enables Kerberos authentication.

### 4.2 SMB Kerberos Authentication

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k
```

### 4.3 LDAP Kerberos Authentication

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k
```

### 4.4 WinRM Kerberos Authentication

```bash
nxc winrm <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k
```

### 4.5 Important Requirements

- The target must support the requested service.
- The Kerberos realm/domain must be correct.
- The Domain Controller must be reachable.
- DNS resolution must be configured correctly.
- System time must be sufficiently synchronized.
- The hostname used for authentication must match the service's SPN requirements.

---

## 5. Kerberos with NTLM Hash

### 5.1 Overview

NetExec can use an NTLM hash as Kerberos authentication material.

This is commonly referred to as Overpass-the-Hash.

The hash is used to obtain Kerberos authentication material rather than performing a normal NTLM network authentication.

### 5.2 Basic Syntax

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -H <NT_HASH> \
    -d <lab_domain> \
    -k
```

### 5.3 LDAP Example

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -H <NT_HASH> \
    -d <lab_domain> \
    -k
```

### 5.4 Important Notes

- A valid account hash is required.
- The target must support Kerberos authentication.
- The correct domain and hostname are important.
- This is different from using `-H` without `-k`, which may select NTLM hash authentication depending on the protocol.

---

## 6. Kerberos with AES Key

### 6.1 Overview

Kerberos supports AES encryption types.

NetExec provides the `--aesKey` option for supplying an AES key.

### 6.2 Basic Syntax

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    --aesKey <AES_KEY> \
    -d <lab_domain> \
    -k
```

### 6.3 LDAP Example

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    --aesKey <AES_KEY> \
    -d <lab_domain> \
    -k
```

### 6.4 AES Encryption Types

| Encryption Type | Description |
|---|---|
| AES128 | AES encryption with a 128-bit key |
| AES256 | AES encryption with a 256-bit key |
| RC4-HMAC | Legacy Kerberos encryption type |

### 6.5 Security Considerations

- Prefer modern AES encryption where supported.
- Review accounts that still depend on RC4.
- Protect AES keys as sensitive authentication material.
- Avoid storing keys in command history or public repositories.

---

## 7. Existing Kerberos Ticket Cache

### 7.1 Overview

NetExec can authenticate using an existing Kerberos ticket cache.

This is useful when a valid TGT or service ticket is already available.

The `KRB5CCNAME` environment variable identifies the ticket cache file.

### 7.2 Set Ticket Cache

```bash
export KRB5CCNAME=/path/to/<ticket_file>.ccache
```

### 7.3 Use Existing Ticket

```bash
nxc smb <authorized_hostname> \
    --use-kcache
```

### 7.4 LDAP Example

```bash
nxc ldap <authorized_hostname> \
    --use-kcache
```

### 7.5 WinRM Example

```bash
nxc winrm <authorized_hostname> \
    --use-kcache
```

### 7.6 Inspect Cache Environment

```bash
echo "$KRB5CCNAME"
```

### 7.7 Important Notes

- The ticket must be valid.
- The ticket must be appropriate for the requested service.
- The target hostname must match the ticket's service identity.
- The cache must be accessible to the current process.
- The ticket may expire or become invalid.

---

## 8. KDC Host Configuration

### 8.1 Overview

NetExec normally resolves the KDC through domain information and DNS.

In some environments, explicitly specifying the Domain Controller is necessary.

### 8.2 Specify KDC Host

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k \
    --kdcHost <domain_controller_fqdn>
```

### 8.3 Example with SMB

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k \
    --kdcHost <domain_controller_fqdn>
```

### 8.4 When to Use --kdcHost

Use this option when:

- Automatic KDC discovery fails.
- DNS records are incomplete.
- The lab uses a custom DNS configuration.
- A specific Domain Controller must be used for the assessment.

---

## 9. Kerberos and DNS

### 9.1 Why DNS Matters

Kerberos relies heavily on domain and service name resolution.

Incorrect DNS configuration can prevent the client from locating the KDC or resolving the target service.

### 9.2 Check Domain Resolution

```bash
nslookup <lab_domain>
```

### 9.3 Check Domain Controller Resolution

```bash
nslookup <domain_controller_fqdn>
```

### 9.4 Check Kerberos SRV Records

```bash
nslookup -type=SRV _kerberos._tcp.<lab_domain>
```

### 9.5 Check LDAP SRV Records

```bash
nslookup -type=SRV _ldap._tcp.dc._msdcs.<lab_domain>
```

### 9.6 Hostname vs IP Address

Kerberos service authentication depends on SPNs.

Using an IP address instead of the service hostname can cause SPN resolution or ticket matching problems.

Prefer the correct fully qualified domain name (FQDN) when using Kerberos.

---

## 10. Service Principal Names (SPNs)

### 10.1 Overview

An SPN uniquely identifies a service instance in Active Directory.

It associates a service with the account under which the service runs.

### 10.2 SPN Format

```text
service_class/hostname[:port]
```

Examples:

```text
HTTP/web01.lab.local
CIFS/fileserver.lab.local
MSSQLSvc/sql01.lab.local:1433
LDAP/dc01.lab.local
```

### 10.3 Why SPNs Matter

SPNs are used by Kerberos to identify the service for which a ticket is requested.

Incorrect or duplicate SPNs can cause authentication problems.

### 10.4 Query SPNs with LDAP

An authorized LDAP query can identify accounts with registered SPNs.

Example LDAP filter:

```text
(servicePrincipalName=*)
```

### 10.5 SPN Security Review

Review:

- Accounts with registered SPNs
- Service account privileges
- Password strength and rotation
- Duplicate SPNs
- Service account ownership
- Unnecessary service registrations

---

## 11. Kerberoasting

### 11.1 Overview

Kerberoasting is an Active Directory security assessment technique involving service tickets associated with accounts that have SPNs.

A user with domain access may request service tickets for SPN-bearing accounts.

The ticket contains encrypted material associated with the service account's credentials.

Weak service account passwords can make offline password guessing feasible.

### 11.2 Security Assessment

Review:

- Accounts with SPNs
- Service account password strength
- Service account privileges
- Encryption types
- Password rotation policies

### 11.3 NetExec LDAP Option

NetExec LDAP provides a `--kerberoasting` option.

For an authorized lab, inspect the installed syntax first:

```bash
nxc ldap --help
```

### 11.4 Example

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    --kerberoasting <output_file>
```

### 11.5 Defensive Recommendations

- Use long, random service account passwords.
- Prefer Group Managed Service Accounts (gMSA) where appropriate.
- Avoid unnecessary privileged group membership.
- Monitor unusual service ticket request patterns.
- Review RC4 usage and move to stronger encryption where possible.

---

## 12. AS-REP Roasting

### 12.1 Overview

AS-REP Roasting targets accounts configured not to require Kerberos pre-authentication.

When pre-authentication is disabled, an unauthenticated request may obtain an AS-REP response containing encrypted material associated with the account's password.

Weak passwords can be vulnerable to offline guessing.

### 12.2 Security Assessment

Review accounts with the following Active Directory property:

```text
DONT_REQUIRE_PREAUTH
```

### 12.3 NetExec LDAP Option

NetExec LDAP supports the `--asreproast` option.

Inspect the installed syntax:

```bash
nxc ldap --help
```

### 12.4 Example

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    --asreproast <output_file>
```

The exact behavior depends on the NetExec version and the supplied account context. Use this only in an authorized assessment.

### 12.5 Defensive Recommendations

- Require Kerberos pre-authentication for normal user accounts.
- Review accounts where pre-authentication is disabled.
- Use strong passwords for service accounts.
- Monitor unusual AS-REQ activity.
- Avoid granting unnecessary privileges to accounts with exceptions.

---

## 13. Ticket Cache Management

### 13.1 Overview

A Kerberos credential cache stores tickets for later authentication.

NetExec can consume an existing cache through `--use-kcache`.

### 13.2 Environment Variable

```bash
export KRB5CCNAME=/path/to/<ticket_file>.ccache
```

### 13.3 Verify Cache Path

```bash
echo "$KRB5CCNAME"
```

### 13.4 Use Cache with Multiple Protocols

```bash
# SMB
nxc smb <authorized_hostname> --use-kcache

# LDAP
nxc ldap <authorized_hostname> --use-kcache

# WinRM
nxc winrm <authorized_hostname> --use-kcache
```

### 13.5 Cache Security

- Protect cache files with restrictive file permissions.
- Do not share ticket files.
- Remove temporary lab credentials when no longer needed.
- Do not assume a ticket is valid simply because a cache file exists.

---

## 14. Common Kerberos Options

| Option | Description |
|---|---|
| `-k` | Enable Kerberos authentication |
| `--use-kcache` | Use an existing Kerberos credential cache |
| `--aesKey` | Supply an AES key |
| `--kdcHost` | Specify the KDC hostname |
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--kerberoasting` | LDAP Kerberoasting assessment option |
| `--asreproast` | LDAP AS-REP Roasting assessment option |

Always verify protocol-specific options using:

```bash
nxc <protocol> --help
```

---

## 15. Common Kerberos Workflows

### Workflow 1: Authenticate with a Password

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k
```

### Workflow 2: Authenticate with an NTLM Hash

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -H <NT_HASH> \
    -d <lab_domain> \
    -k
```

### Workflow 3: Authenticate with an AES Key

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    --aesKey <AES_KEY> \
    -d <lab_domain> \
    -k
```

### Workflow 4: Authenticate with a Ticket Cache

```bash
export KRB5CCNAME=/path/to/<ticket_file>.ccache

nxc smb <authorized_hostname> \
    --use-kcache
```

### Workflow 5: Specify the KDC

```bash
nxc ldap <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    -k \
    --kdcHost <domain_controller_fqdn>
```

### Workflow 6: Review SPN-Related Accounts

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain> \
    --kerberoasting <output_file>
```

---

## 16. Kerberos Troubleshooting

| Error / Problem | Possible Cause | Recommended Action |
|---|---|---|
| `KDC_ERR_PREAUTH_FAILED` | Incorrect credentials or key material | Verify account credentials |
| `KDC_ERR_C_PRINCIPAL_UNKNOWN` | User principal not found | Check username and domain |
| `KDC_ERR_S_PRINCIPAL_UNKNOWN` | SPN not found | Verify service SPN |
| `KDC_ERR_ETYPE_NOSUPP` | Unsupported encryption type | Review supported encryption types |
| `KRB_AP_ERR_SKEW` | Clock difference | Synchronize system time |
| `KDC_ERR_PADATA_TYPE_NOSUPP` | Required pre-authentication method unsupported | Review KDC and authentication configuration |
| Ticket expired | Expired TGT or TGS | Obtain a valid ticket |
| KDC unreachable | Network or DNS issue | Check DNS and port 88 |
| Authentication fails with IP | SPN mismatch | Use the correct FQDN |
| Cache not found | Invalid `KRB5CCNAME` path | Verify cache path and permissions |
| Service access denied | Insufficient target permissions | Review service authorization |

### 16.1 Time Synchronization

Kerberos is sensitive to time differences.

Check current system time:

```bash
date
```

Check the Domain Controller time through an approved administrative method.

### 16.2 DNS Diagnostics

```bash
nslookup <lab_domain>

nslookup <domain_controller_fqdn>

nslookup -type=SRV _kerberos._tcp.<lab_domain>
```

### 16.3 Network Diagnostics

```bash
nc -zv <domain_controller_fqdn> 88
```

### 16.4 Cache Diagnostics

```bash
echo "$KRB5CCNAME"

ls -l "$KRB5CCNAME"
```

---

## 17. Best Practices

1. Prefer Kerberos when the environment supports it.
2. Use FQDNs instead of IP addresses for service authentication.
3. Verify DNS and KDC discovery before troubleshooting credentials.
4. Keep system time synchronized.
5. Use the correct domain and KDC.
6. Protect TGT and TGS ticket files.
7. Treat NTLM hashes and AES keys as sensitive credentials.
8. Review accounts with registered SPNs.
9. Review accounts without Kerberos pre-authentication.
10. Use strong service account passwords.
11. Prefer managed service accounts where appropriate.
12. Monitor unusual Kerberos ticket requests.
13. Verify encryption configuration.
14. Use only authorized targets and lab credentials.
15. Verify protocol-specific options against the installed NetExec version.

---

## 18. Kerberos Quick Reference

| Task | Command |
|---|---|
| Kerberos authentication | `-k` |
| Password authentication | `-u <user> -p <password> -k` |
| NTLM hash with Kerberos | `-u <user> -H <hash> -k` |
| AES key authentication | `--aesKey <key> -k` |
| Existing ticket cache | `--use-kcache` |
| Set cache path | `export KRB5CCNAME=<path>` |
| Specify KDC | `--kdcHost <domain_controller_fqdn>` |
| Kerberoasting option | `--kerberoasting <output_file>` |
| AS-REP Roasting option | `--asreproast <output_file>` |
| Check protocol help | `nxc <protocol> --help` |
| Check domain DNS | `nslookup <lab_domain>` |
| Check Kerberos SRV | `nslookup -type=SRV _kerberos._tcp.<lab_domain>` |
| Check port 88 | `nc -zv <domain_controller_fqdn> 88` |

---

## 19. References

### Official NetExec Documentation

- [Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
- [Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [Selecting and Using Protocols](https://www.netexec.wiki/getting-started/using-netexec)
- [LDAP Protocol](https://www.netexec.wiki/ldap-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Microsoft Documentation

- [Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Service Principal Names](https://learn.microsoft.com/en-us/windows/win32/ad/service-principal-names)
- [Kerberos Authentication Technical Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

### Security References

- [MITRE ATT&CK - Kerberoasting (T1558.003)](https://attack.mitre.org/techniques/T1558/003/)
- [MITRE ATT&CK - AS-REP Roasting (T1558.004)](https://attack.mitre.org/techniques/T1558/004/)
- [CISA - Detecting and Mitigating Active Directory Compromises](https://media.defense.gov/2024/sep/25/2003553985/-1/-1/0/ctr-detecting-and-mitigating-ad-compromises.pdf)

---

## 20. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 09 - Kerberos Reference |
| Document Type | Authentication Reference |
| Language | English |
| Authentication | Kerberos |
| Default Port | TCP/UDP 88 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*