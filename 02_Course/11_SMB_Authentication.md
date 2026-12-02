# 11 - SMB Authentication

> **NetExec Master Academy — Course 11**

---

## 1. Introduction

SMB authentication is the process of verifying the identity of a user or computer before allowing access to SMB resources.

NetExec supports several authentication methods when connecting to remote SMB services.

Common authentication methods include:

- Username and password authentication.
- Domain account authentication.
- Local account authentication.
- NTLM hash authentication.
- Kerberos authentication.
- Certificate-based authentication.

General command structure:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Here, `<authorized_target>` represents a system that you are explicitly authorized to assess in your lab environment.

**Lesson objective:** Understand how SMB authentication works and learn how to authenticate to authorized SMB targets using different authentication methods supported by NetExec.

---

## 2. SMB Authentication Overview

When a client connects to an SMB server, the server must establish an authenticated session before granting access to protected resources.

A simplified authentication process:

```text
SMB Client
    |
    v
Connection to SMB Server
    |
    v
Authentication Request
    |
    v
Credential Verification
    |
    v
Authentication Result
    |
    v
Access to Authorized Resources
```

Authentication and authorization are different processes.

| Concept | Description |
|---|---|
| Authentication | Verifies the identity of an account |
| Authorization | Determines which resources and operations the account can access |

A successful authentication does not automatically provide administrative privileges.

### Authentication in NetExec

NetExec displays authentication results through its output.

Common indicators include:

| Indicator | Meaning |
|---|---|
| `[+]` | Authentication successful |
| `[-]` | Authentication failed |
| `[+] ... (Pwn3d!)` | Authentication successful and administrative privileges are indicated for the SMB connection |

The exact output depends on the authentication method and the remote system.

---

## 3. Username and Password Authentication

The most common authentication method is providing a username and password.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

In this command:

- `-u`: Specifies the username.
- `-p`: Specifies the password.
- `smb`: Selects the SMB protocol.

### Authentication with Multiple Credentials

NetExec supports providing multiple usernames or passwords.

The following options accept multiple values or files containing credential entries:

```bash
-u
-p
```

Credential combinations must be handled carefully.

For authorized assessments, use controlled test accounts and avoid unnecessary authentication attempts.

### Important Considerations

- Credentials must be valid for the intended authentication context.
- Passwords containing special characters may require appropriate shell quoting.
- Authentication failures may result from account restrictions or network configuration.
- Avoid placing real passwords directly in shared command histories or public documentation.

---

## 4. Domain Account Authentication

A domain account is managed by Active Directory.

When authenticating with a domain account, NetExec can use the domain name to identify the authentication context.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -d <domain_name>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -d EXAMPLE
```

In this command:

- `-u`: Specifies the domain username.
- `-p`: Specifies the password.
- `-d`: Specifies the domain name.

### Domain Authentication Structure

```text
Active Directory Domain
          |
          v
    Domain Controller
          |
          v
   Credential Validation
          |
          v
      SMB Server
          |
          v
   Access Decision
```

The domain controller is responsible for validating domain account credentials when domain authentication is used.

### Domain Account vs Local Account

| Feature | Domain Account | Local Account |
|---|---|---|
| Management | Active Directory | Individual Windows machine |
| Authentication context | Domain | Local computer |
| Account scope | Domain environment | Specific machine |
| Example | `EXAMPLE\user01` | `SERVER01\administrator` |

### Important Considerations

- Verify the domain name before authentication.
- Domain account permissions may differ between systems.
- A domain account does not automatically have administrative access to every machine.
- Domain authentication depends on the environment's configuration and connectivity.

---

## 5. Local Account Authentication

A local account is managed by the Windows machine itself.

NetExec provides the `--local-auth` option to authenticate using local account credentials.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-auth
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-auth
```

### Understanding Local Authentication

Consider the following environment:

```text
SERVER01
   |
   ├── Administrator
   ├── User01
   └── Guest

SERVER02
   |
   ├── Administrator
   ├── User02
   └── Guest
```

Even if two machines contain accounts with the same username, they may have different passwords and permissions.

Local authentication evaluates credentials in the context of the target machine.

### When to Use Local Authentication

- Testing a local administrative account.
- Assessing standalone Windows systems.
- Verifying local account configuration.
- Distinguishing local authentication from domain authentication.

### Important Considerations

- Local accounts are managed independently by each machine.
- Identical usernames do not guarantee identical credentials.
- Local account restrictions may prevent remote authentication.
- Remote UAC and Windows security policies may affect the resulting access.

---

## 6. NTLM Hash Authentication

NTLM hash authentication allows NetExec to authenticate using an NTLM hash instead of a plaintext password.

This technique is commonly associated with Pass-the-Hash.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NTLM_hash>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NTLM_HASH>
```

In this command:

- `-u`: Specifies the username.
- `-H`: Specifies the NTLM hash.

### NTLM Hash Format

A complete NTLM credential record may contain both LM and NT hashes.

Example format:

```text
LM_HASH:NT_HASH
```

NetExec can accept either the NT hash alone or the combined LM and NT hash format.

Examples:

NT hash only:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NT_HASH>
```

Combined hash:

```bash
nxc smb <authorized_target> -u <lab_username> -H <LM_HASH>:<NT_HASH>
```

### Password Authentication vs Hash Authentication

| Feature | Password Authentication | Hash Authentication |
|---|---|---|
| Credential supplied | Plaintext password | NTLM hash |
| NetExec option | `-p` | `-H` |
| Authentication context | Account credentials | NTLM authentication |
| Password must be supplied | Yes | No plaintext password required |

### Understanding Pass-the-Hash

Pass-the-Hash is an authentication technique that uses an existing NTLM hash rather than recovering the original plaintext password.

The hash is used as authentication material.

This does not mean that the original password has been decrypted.

### Important Considerations

- NTLM hashes are sensitive authentication material.
- Possession of a hash may allow authentication without knowing the original password.
- Hash-based authentication depends on NTLM being available.
- Protect hash files and avoid exposing them in public repositories.
- Perform hash authentication only with credentials explicitly authorized for the assessment.

---

## 7. Kerberos Authentication

Kerberos is a network authentication protocol commonly used in Active Directory environments.

Unlike NTLM, Kerberos relies on tickets issued by a Key Distribution Center (KDC).

NetExec supports Kerberos authentication through the `-k` or `--kerberos` option.

General syntax:

```bash
nxc smb <authorized_hostname> -u <lab_username> -p <lab_password> -k
```

Example:

```bash
nxc smb server.example.invalid -u <lab_username> -p <lab_password> -k
```

### Kerberos Authentication Components

| Component | Description |
|---|---|
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| Service Ticket | Ticket used to access a specific service |

### Simplified Kerberos Workflow

```text
Client
  |
  v
Authentication Service
  |
  v
Ticket Granting Ticket (TGT)
  |
  v
Ticket Granting Service
  |
  v
Service Ticket
  |
  v
SMB Server
  |
  v
Authenticated Session
```

### Using an Existing Kerberos Ticket

NetExec can use an existing Kerberos credential cache.

The `KRB5CCNAME` environment variable specifies the credential cache file.

Example:

```bash
export KRB5CCNAME=/path/to/lab-ticket.ccache
```

Then authenticate using the cached ticket:

```bash
nxc smb <authorized_hostname> --use-kcache
```

The `--use-kcache` option tells NetExec to use the existing Kerberos credential cache.

### Specifying the Domain Controller

NetExec supports the `--kdcHost` option to specify the fully qualified domain name of the Key Distribution Center.

Example:

```bash
nxc smb <authorized_hostname> -u <lab_username> -p <lab_password> -k --kdcHost <authorized_dc_hostname>
```

### Important Considerations

- Kerberos commonly depends on correct DNS configuration.
- Hostnames and domain names are important for service principal resolution.
- Time synchronization is important in Kerberos environments.
- An existing ticket must be valid and available to the current process.
- Kerberos authentication may fail if the required domain infrastructure is unavailable.

---

## 8. Certificate-Based Authentication

NetExec also supports certificate-based authentication.

Certificates can be used to authenticate through mechanisms supported by the Active Directory environment.

Supported certificate input options include:

| Option | Description |
|---|---|
| `--pfx-cert` | Uses a PFX certificate file |
| `--pfx-base64` | Uses a Base64-encoded PFX certificate |
| `--pfx-pass` | Specifies the PFX file password |
| `--pem-cert` | Specifies a PEM certificate |
| `--pem-key` | Specifies the private key associated with the PEM certificate |

### PFX Certificate Authentication

General syntax:

```bash
nxc smb <authorized_target> --pfx-cert <certificate_file> -u <lab_username>
```

Example:

```bash
nxc smb <authorized_target> --pfx-cert lab-user.pfx -u <lab_username>
```

If the PFX file is password-protected:

```bash
nxc smb <authorized_target> --pfx-cert lab-user.pfx --pfx-pass <certificate_password> -u <lab_username>
```

### PEM Certificate Authentication

General syntax:

```bash
nxc smb <authorized_target> --pem-cert <certificate_file> --pem-key <private_key_file> -u <lab_username>
```

Example:

```bash
nxc smb <authorized_target> --pem-cert lab-user.pem --pem-key lab-user.key -u <lab_username>
```

### PKINIT

NetExec uses PKINIT by default for certificate authentication.

PKINIT allows a client to obtain a Kerberos Ticket Granting Ticket using a certificate.

The Domain Controller must support the required Kerberos certificate authentication configuration.

### Important Considerations

- A certificate must be valid for the intended authentication process.
- The associated private key must be available.
- PFX files may be protected by a password.
- Certificate authentication depends on the Active Directory certificate configuration.
- Certificate and private key files must be protected as sensitive credentials.

---

## 9. Authentication Result Interpretation

NetExec displays authentication results in its terminal output.

Understanding these results helps distinguish successful authentication from privilege-related findings.

### Successful Authentication

A successful authentication is commonly displayed with a green `[+]` indicator.

Simplified example:

```text
SMB 192.0.2.10 445 SERVER01 [+] EXAMPLE\user01
```

This indicates that the supplied account successfully authenticated.

### Failed Authentication

A failed authentication is commonly displayed with a red `[-]` indicator.

Simplified example:

```text
SMB 192.0.2.10 445 SERVER01 [-] EXAMPLE\user01
```

Possible reasons include:

- Incorrect username.
- Incorrect password.
- Invalid hash.
- Account restrictions.
- Authentication protocol mismatch.
- Network or domain configuration problems.

### Administrative Privileges

NetExec may display `(Pwn3d!)` after a successful authentication.

Simplified example:

```text
SMB 192.0.2.10 445 SERVER01 [+] EXAMPLE\administrator (Pwn3d!)
```

This indicates that NetExec identified administrative privileges relevant to its SMB operations.

It should not be interpreted as proof that every possible administrative operation will succeed.

### Authentication Result Summary

| Result | Interpretation |
|---|---|
| `[+]` | Authentication successful |
| `[-]` | Authentication failed |
| `[+] ... (Pwn3d!)` | Authentication successful with administrative privileges indicated |

---

## 10. Authentication Method Comparison

The following table summarizes the authentication methods discussed in this lesson.

| Authentication Method | NetExec Option | Required Information |
|---|---|---|
| Username and Password | `-u`, `-p` | Username and password |
| Domain Authentication | `-u`, `-p`, `-d` | Domain account credentials |
| Local Authentication | `--local-auth` | Local account credentials |
| NTLM Hash | `-u`, `-H` | Username and NTLM hash |
| Kerberos | `-k` | Kerberos-compatible credentials or ticket |
| Existing Kerberos Ticket | `--use-kcache` | Existing credential cache |
| Certificate Authentication | `--pfx-cert` or `--pem-cert` | Certificate and associated credentials |

### Choosing an Authentication Method

The appropriate authentication method depends on the environment and the credentials available.

A simplified decision process:

```text
Available Credentials
        |
        v
Plaintext Password?
        |
        +---- Yes ----> Username and Password
        |
        v
NTLM Hash Available?
        |
        +---- Yes ----> NTLM Hash Authentication
        |
        v
Kerberos Ticket Available?
        |
        +---- Yes ----> Kerberos Authentication
        |
        v
Certificate Available?
        |
        +---- Yes ----> Certificate Authentication
```

This diagram presents common choices. The actual authentication process also depends on the target's configuration and supported mechanisms.

---

## 11. Common SMB Authentication Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Logon failure | Invalid credentials | Verify the username and password |
| Access denied | Insufficient permissions | Review account privileges |
| Domain not found | Incorrect domain information | Verify the domain name and DNS |
| Kerberos authentication failed | Ticket, time, or KDC configuration issue | Check the ticket, system time, and KDC |
| NTLM authentication failed | Invalid hash or NTLM restrictions | Verify the hash format and authentication policy |
| Certificate authentication failed | Invalid certificate or private key | Check certificate validity and key association |
| Account locked | Account lockout policy triggered | Follow the organization's account recovery process |
| Account disabled | Account is not enabled | Review account status with the administrator |
| Name resolution failed | Hostname cannot be resolved | Check DNS configuration |

### Troubleshooting Approach

```text
Authentication Error
        |
        v
Verify Target
        |
        v
Check Username and Domain
        |
        v
Verify Credential Format
        |
        v
Check Authentication Method
        |
        v
Review DNS and Time Configuration
        |
        v
Check Account Restrictions
        |
        v
Review NetExec Output
```

---

## 12. SMB Authentication Best Practices

Follow these practices when working with SMB authentication.

### 12.1 Protect Credentials

- Never publish real passwords or hashes.
- Store credentials in protected locations.
- Avoid sharing credential files through public repositories.
- Remove temporary credential files when they are no longer required.

### 12.2 Use the Correct Authentication Context

- Distinguish between domain and local accounts.
- Verify the domain name.
- Use Kerberos when the environment requires it.
- Confirm that the target supports the selected authentication method.

### 12.3 Avoid Unnecessary Authentication Attempts

Repeated authentication attempts may trigger account lockout policies.

Use only approved test credentials and follow the assessment rules.

### 12.4 Validate Authentication Results

- Confirm successful authentication.
- Distinguish authentication from authorization.
- Verify administrative privileges separately.
- Document relevant authentication errors.

### 12.5 Follow the Authorized Scope

Authentication testing must only be performed against systems and accounts included in the approved assessment scope.

---

## 13. Practical Exercises

Perform these exercises only in your own authorized lab environment.

### Exercise 1 — Username and Password

Authenticate to a lab SMB server using a test account.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Questions:

- Which options specify the credentials?
- What does `[+]` indicate?
- Does successful authentication automatically mean administrative access?

### Exercise 2 — Domain Authentication

Authenticate using a domain account.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

Questions:

- What does the `-d` option specify?
- How is a domain account different from a local account?
- What role does Active Directory play?

### Exercise 3 — Local Authentication

Use the local authentication option.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-auth
```

Questions:

- What does `--local-auth` do?
- Why can the same username have different credentials on different machines?

### Exercise 4 — NTLM Hash Authentication

Using an authorized lab hash, construct the following command:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NTLM_HASH>
```

Questions:

- What does `-H` specify?
- Does the original plaintext password need to be supplied?
- Why must NTLM hashes be protected?

### Exercise 5 — Kerberos Authentication

Use Kerberos authentication with an authorized lab account.

```bash
nxc smb <authorized_hostname> -u <lab_username> -p <lab_password> -k
```

Questions:

- What does `-k` enable?
- What is a TGT?
- Why are DNS and time synchronization important?

### Exercise 6 — Existing Kerberos Ticket

Set the credential cache environment variable.

```bash
export KRB5CCNAME=/path/to/lab-ticket.ccache
```

Then use the existing ticket:

```bash
nxc smb <authorized_hostname> --use-kcache
```

Questions:

- What does `KRB5CCNAME` specify?
- What is the purpose of `--use-kcache`?
- Why must the ticket be valid?

### Exercise 7 — Authentication Result Analysis

Review the following simplified outputs:

```text
[+] EXAMPLE\user01
```

```text
[-] EXAMPLE\user01
```

```text
[+] EXAMPLE\administrator (Pwn3d!)
```

Explain what each result indicates.

---

## 14. Knowledge Check

1. What is SMB authentication?
2. What is the difference between authentication and authorization?
3. Which options specify a username and password?
4. What does the `-d` option specify?
5. What is the purpose of `--local-auth`?
6. Which option is used for NTLM hash authentication?
7. What is Pass-the-Hash?
8. What is Kerberos?
9. What does a Ticket Granting Ticket (TGT) represent?
10. Which option enables Kerberos authentication?
11. What is the purpose of `--use-kcache`?
12. What does `KRB5CCNAME` specify?
13. Which options support certificate-based authentication?
14. What does `(Pwn3d!)` indicate in NetExec output?
15. Why does successful authentication not guarantee access to every resource?

---

## 15. Key Takeaways

After completing this lesson, you should be able to:

- Understand the SMB authentication process.
- Distinguish authentication from authorization.
- Authenticate using a username and password.
- Understand domain account authentication.
- Understand local account authentication.
- Use NTLM hashes in an authorized lab environment.
- Explain the purpose of Pass-the-Hash.
- Understand Kerberos authentication.
- Work with existing Kerberos credential caches.
- Understand certificate-based authentication.
- Interpret NetExec authentication results.
- Recognize common authentication errors.
- Apply credential security best practices.
- Perform authentication testing within an authorized scope.

---

## 16. Next Lesson

We have learned how NetExec authenticates to SMB targets using different authentication methods.

Now we will examine how NetExec can perform remote operations through the SMB protocol.

**Next:** `12_SMB_Execution.md`

---

## References

- [NetExec Wiki — SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [NetExec Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec Wiki — Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
- [NetExec Wiki — Using Certificates](https://www.netexec.wiki/getting-started/using-certificates)
- [NetExec GitHub — Connection Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py)
- [Microsoft Learn — Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>