# Lab 05 — Basic Authentication

**Version:** 1.0

**Document Type:** Practical Lab Guide

**Language:** English

**Difficulty Level:** Beginner

**Prerequisites:** Lab 01–04

**Lab Section:** Part 01 — Basic Usage

---

## Description

This lab introduces the authentication capabilities of NetExec.

Authentication is the process of verifying the identity of a user or account before allowing access to a remote service.

NetExec supports multiple authentication methods depending on the selected protocol.

This lab focuses on:

- Username and password authentication.
- Domain authentication.
- Local account authentication.
- NTLM hash authentication.
- Null and guest authentication concepts.
- Authentication result interpretation.
- Credential storage and handling.
- Common authentication errors.

All exercises use dedicated lab accounts and explicitly authorized targets.

---

# 1. Lab Objectives

### Learning Objectives

By completing this lab, you should be able to:

- Understand how NetExec handles credentials.
- Authenticate using a username and password.
- Specify a domain account.
- Authenticate using a local account.
- Understand NTLM hash authentication.
- Recognize successful and failed authentication.
- Distinguish authentication from authorization.
- Protect credentials during assessments.
- Troubleshoot common authentication errors.

### Requirements

| Requirement | Description |
|---|---|
| NetExec | Installed and operational |
| Attacker | Kali Linux or Ubuntu |
| Target | Authorized Windows lab machine |
| Protocol | SMB |
| Lab Account | Dedicated test account |
| Domain | Optional Active Directory environment |
| Credentials | Authorized test credentials |

### Example Lab Credentials

```text
Target:       <authorized_target>
Username:     <lab_username>
Password:     <lab_password>
Domain:       <lab_domain>
NT Hash:      <NT_HASH>
```

These placeholders represent credentials created specifically for the lab.

---

# 2. Understanding Authentication

Authentication verifies who is attempting to access a system.

Authorization determines what that authenticated identity is allowed to do.

### Authentication Workflow

```text
       CLIENT
          |
          v
    Submit Credentials
          |
          v
      NetExec
          |
          v
    Remote Service
          |
          v
  Authentication Check
          |
     +----+----+
     |         |
     v         v
  Success    Failure
     |         |
     v         v
  Permission  Rejected
  Evaluation
     |
     v
  Access Level
```

### Authentication vs Authorization

| Concept | Meaning |
|---|---|
| Authentication | Verifies identity |
| Authorization | Determines permissions |
| Account | Identity used for authentication |
| Credential | Information used to prove identity |
| Privilege | Level of access granted to an account |

### Example

A user may authenticate successfully but still be unable to access an administrative share.

This means:

- The identity was verified.
- The account lacks the required permissions.

Successful authentication does not automatically mean administrative access.

---

# 3. NetExec Authentication Parameters

NetExec provides common authentication parameters across supported protocols.

### Parameter Reference

| Parameter | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--local-auth` | Authenticate using a local account |
| `-k` | Use Kerberos authentication |
| `--use-kcache` | Use an existing Kerberos credential cache |
| `--aesKey` | Specify a Kerberos AES key |

The exact supported parameters depend on the protocol.

Check protocol-specific help:

```bash
nxc smb --help
```

### General Authentication Syntax

```bash
nxc <protocol> <target> -u <username> -p '<password>'
```

### Example

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Important Notes

- Passwords containing special shell characters should be quoted.
- Credentials should never be committed to Git repositories.
- Do not use real production credentials in training exercises.
- Use the correct authentication context.

---

# 4. Username and Password Authentication

This is the most common authentication method.

The operator supplies a username and password.

### Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Example

```bash
nxc smb 192.168.56.101 -u labuser -p 'LabPassword123!'
```

The example uses fictional lab credentials.

### Parameter Explanation

| Parameter | Value | Purpose |
|---|---|---|
| `-u` | `labuser` | Specifies the account |
| `-p` | Password | Specifies the password |
| `smb` | Protocol | Selects SMB |
| Target | IP address | Identifies the remote system |

### Special Characters in Passwords

Passwords may contain characters interpreted by the shell.

Examples include:

```text
!
$
&
*
(
)
```

Use single quotes when passing such passwords:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Password Beginning with a Dash

NetExec documentation describes using the long argument form when credentials begin with a dash:

```bash
nxc smb <authorized_target> -u='<lab_username>' -p='<lab_password>'
```

### Practical Exercise

1. Identify the authorized Windows target.
2. Obtain the dedicated lab username.
3. Obtain the dedicated lab password.
4. Execute the authentication command.
5. Record the result.
6. Do not expose the password in your report.

---

# 5. Domain Authentication

Domain authentication is commonly used in Active Directory environments.

A domain account is validated through the domain authentication infrastructure rather than being treated as a local account on the target.

### General Syntax

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Example

```bash
nxc smb 192.168.56.101 -d lab.local -u labuser -p 'LabPassword123!'
```

### Alternative Username Format

A domain-qualified username can also be supplied:

```bash
nxc smb <authorized_target> -u '<lab_domain>\<lab_username>' -p '<lab_password>'
```

### Example

```bash
nxc smb 192.168.56.101 -u 'LAB\labuser' -p 'LabPassword123!'
```

### Domain Authentication Components

| Component | Description |
|---|---|
| Domain | Active Directory domain |
| Username | Domain account |
| Password | Account password |
| Domain Controller | Validates domain authentication |
| Target | Remote system being assessed |

### Domain Authentication Workflow

```text
          NetExec
             |
             v
       SMB Connection
             |
             v
    Domain Authentication
             |
             v
      Domain Controller
             |
             v
      Authentication
        Validation
             |
       +-----+-----+
       |           |
       v           v
    Success      Failure
```

### Important Kerberos Consideration

When NTLM authentication is unavailable and Kerberos is required, NetExec documentation notes that a hostname and domain name are needed rather than simply an IP address.

For a Kerberos-enabled lab:

```bash
nxc smb <authorized_hostname> -d <lab_domain> -u <lab_username> -p '<lab_password>' -k
```

The Kerberos environment, DNS resolution, time synchronization, and KDC configuration must also be correct.

---

# 6. Local Account Authentication

A local account belongs to an individual Windows machine rather than an Active Directory domain.

When NetExec performs SMB authentication, domain authentication is generally the default context.

Use `--local-auth` when the intention is to authenticate against a local account.

### Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

### Example

```bash
nxc smb 192.168.56.101 -u localuser -p 'LocalLabPassword123!' --local-auth
```

### Parameter Explanation

| Parameter | Description |
|---|---|
| `-u` | Local username |
| `-p` | Local account password |
| `--local-auth` | Selects local authentication |

### Domain vs Local Authentication

| Feature | Domain Account | Local Account |
|---|---|---|
| Account Location | Active Directory | Individual machine |
| Authentication Context | Domain | Local SAM |
| Domain Required | Yes | No |
| NetExec Parameter | `-d` | `--local-auth` |
| Common Use | Domain environments | Standalone systems |

### Practical Exercise

Use a dedicated local account created on the Windows lab machine.

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

Compare the result with the domain authentication exercise.

### Important Notes

The same username can exist as both a local and domain account.

These identities are not necessarily the same account and may have different passwords and permissions.

---

# 7. NTLM Hash Authentication

NTLM hash authentication allows a compatible authentication workflow to use an NTLM hash instead of a plaintext password.

This technique is commonly known as Pass-the-Hash (PtH).

It is important to understand that an NT hash is sensitive authentication material.

### General Syntax

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

### Example

```bash
nxc smb 192.168.56.101 -u labuser -H '<NT_HASH>'
```

### Parameter Reference

| Parameter | Description |
|---|---|
| `-u` | Account username |
| `-H` | NTLM hash |
| Target | Authorized remote system |
| Protocol | SMB |

### NTLM Hash Formats

NetExec supports the NT hash alone or the full LM:NT hash pair.

**NT-only format:**

```text
<NT_HASH>
```

**LM:NT format:**

```text
<LM_HASH>:<NT_HASH>
```

### Full Hash Example

```bash
nxc smb <authorized_target> -u <lab_username> -H '<LM_HASH>:<NT_HASH>'
```

### NT-Only Example

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

### Important Concepts

- An NT hash is not the plaintext password.
- Possession of a valid hash can be sufficient for certain NTLM authentication workflows.
- Hash material must be protected like a password.
- Not every protocol supports the same hash-based authentication method.
- NTLM authentication may be disabled or restricted in some environments.

### Practical Exercise

Use only a test hash generated for the lab.

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

Record:

- Whether authentication succeeded.
- Which account was used.
- Whether additional privileges were reported.
- Whether the target accepted the authentication method.

---

# 8. Null and Guest Authentication

Some systems may allow limited access without a normal user password.

Two concepts are relevant:

- Null authentication.
- Guest authentication.

These are not equivalent.

### 8.1 Null Authentication

Null authentication uses an empty username and an empty password.

### Syntax

```bash
nxc smb <authorized_target> -u '' -p ''
```

### Explanation

This attempts an authentication request with empty credential values.

Modern Windows configurations commonly restrict this behavior.

### 8.2 Guest Authentication

Guest authentication uses a guest account with an empty or configured password.

### Syntax

```bash
nxc smb <authorized_target> -u 'guest' -p ''
```

### Comparison

| Method | Username | Password |
|---|---|---|
| Null Authentication | Empty | Empty |
| Guest Authentication | `guest` | Empty or configured |
| Normal Authentication | Account name | Account password |

### Security Considerations

- Null sessions may expose limited information.
- Guest access can introduce unauthorized access paths.
- Modern Windows security policies frequently restrict these methods.
- A failed null or guest authentication attempt does not prove that the SMB service is unavailable.

### Practical Exercise

If your lab explicitly enables guest or anonymous access, compare the results of these two controlled tests.

```bash
nxc smb <authorized_target> -u '' -p ''
```

```bash
nxc smb <authorized_target> -u 'guest' -p ''
```

---

# 9. Authentication Result Interpretation

NetExec displays authentication results using visual indicators.

The exact formatting depends on the protocol and version.

### Common Indicators

| Indicator | General Meaning |
|---|---|
| `[+]` | Authentication successful |
| `[-]` | Authentication failed |
| `(Pwn3d!)` | Additional administrative or execution capability detected |

### Successful Authentication

Example output structure:

```text
SMB  192.168.56.101  445  WIN-LAB01  [+] LAB\labuser:<redacted>
```

Interpretation:

- SMB communication succeeded.
- The account authenticated successfully.
- The target accepted the credentials.

### Failed Authentication

Example:

```text
SMB  192.168.56.101  445  WIN-LAB01  [-] LAB\labuser:<redacted>
```

Interpretation:

- The authentication attempt failed.
- The account or credential combination was not accepted.

### Administrative Capability

Example:

```text
SMB  192.168.56.101  445  WIN-LAB01  [+] LAB\admin:<redacted> (Pwn3d!)
```

Interpretation:

- Authentication succeeded.
- NetExec detected additional capability associated with the authenticated account.

The precise meaning of `(Pwn3d!)` is protocol-dependent. For SMB, it commonly indicates that the account has local administrative privileges.

### Result Interpretation Table

| Connection | Authentication | Additional Privileges | Interpretation |
|---|---|---|---|
| Successful | Not attempted | Unknown | Service reachable |
| Successful | Failed | None confirmed | Credentials rejected |
| Successful | Successful | Not detected | Valid account |
| Successful | Successful | Detected | Additional capability identified |
| Failed | Not reached | Unknown | Network or service issue |

---

# 10. Credential Handling and Security

Credentials are sensitive security information.

During an assessment, credentials should be protected from accidental disclosure.

### 10.1 Avoid Exposing Credentials

Avoid placing real passwords directly in:

- Screenshots.
- Shared documentation.
- Git repositories.
- Public scripts.
- Terminal recordings.
- Unprotected log files.

### 10.2 Shell History Considerations

Commands containing passwords may be stored in shell history.

For example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

This may leave sensitive information in the user's command history.

For sensitive assessments, use an approved secret-management workflow and follow the organization's credential-handling policy.

### 10.3 Credential File Protection

If a lab requires storing credentials in a file, restrict access.

Example:

```bash
chmod 600 credentials.txt
```

Inspect permissions:

```bash
ls -l credentials.txt
```

Never commit credential files to Git.

### 10.4 Credential Management Checklist

- [ ] Use dedicated lab credentials.
- [ ] Avoid production credentials.
- [ ] Protect NTLM hashes.
- [ ] Restrict file permissions.
- [ ] Redact credentials from reports.
- [ ] Avoid committing secrets to Git.
- [ ] Remove temporary secrets when no longer needed.

---

# 11. Authentication Troubleshooting

## 11.1 Invalid Username or Password

**Example:**

```text
[-] LAB\labuser:<redacted>
```

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain.
- Account disabled.
- Account locked.
- Authentication restrictions.

Suggested checks:

1. Verify the username.
2. Verify the domain.
3. Confirm the lab account is enabled.
4. Confirm the password was entered correctly.
5. Check account lockout status.

Avoid repeated authentication attempts.

---

## 11.2 Incorrect Authentication Context

A local account may be interpreted as a domain account.

### Possible Problem

The username exists locally, but NetExec is attempting domain authentication.

### Suggested Action

Use:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

---

## 11.3 Domain Authentication Failure

Possible causes:

- Incorrect domain name.
- Domain controller unavailable.
- DNS resolution failure.
- Time synchronization problem.
- Authentication policy restrictions.

Check DNS resolution:

```bash
getent hosts <domain_controller_fqdn>
```

Check network configuration:

```bash
ip route
```

For Kerberos environments, verify time synchronization as well.

---

## 11.4 NTLM Hash Authentication Failure

Possible causes:

- Incorrect hash.
- Incorrect username.
- Wrong hash format.
- NTLM authentication disabled.
- Account restrictions.
- Target does not support the selected authentication method.

Verify that the hash belongs to the intended lab account.

---

## 11.5 Special Character Problems

Shell interpretation can change how a password is passed to NetExec.

Use single quotes:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

For credentials beginning with a dash, use the long argument format documented by NetExec:

```bash
nxc smb <authorized_target> -u='<lab_username>' -p='<lab_password>'
```

---

## 11.6 Authentication Troubleshooting Matrix

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Invalid credentials | Wrong username/password | Verify lab credentials |
| Domain failure | Incorrect domain | Verify domain configuration |
| Local account failure | Wrong authentication context | Use `--local-auth` |
| Hash failure | Incorrect hash format | Verify NT hash |
| Kerberos failure | DNS or time issue | Check hostname, DNS, and time |
| Account locked | Repeated failed attempts | Stop and check account status |
| Access denied | Insufficient privileges | Review permissions |

---

# 12. Practical Exercises

## Exercise 01 — Username and Password

**Objective:** Authenticate using a dedicated lab account.

Command:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Tasks:

- [ ] Identify the target.
- [ ] Use the lab username.
- [ ] Use the lab password.
- [ ] Execute the command.
- [ ] Interpret the result.
- [ ] Record the outcome without exposing credentials.

---

## Exercise 02 — Domain Authentication

**Objective:** Authenticate using a domain account.

Command:

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

Tasks:

- [ ] Identify the domain.
- [ ] Verify the domain account.
- [ ] Execute the command.
- [ ] Interpret the authentication result.
- [ ] Record the account context.

---

## Exercise 03 — Local Authentication

**Objective:** Authenticate using a local Windows account.

Command:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

Tasks:

- [ ] Identify the local account.
- [ ] Execute the command.
- [ ] Compare it with domain authentication.
- [ ] Record the result.

---

## Exercise 04 — NTLM Hash Authentication

**Objective:** Understand hash-based authentication using a lab-generated hash.

Command:

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

Tasks:

- [ ] Use an authorized lab hash.
- [ ] Execute the command.
- [ ] Interpret the authentication result.
- [ ] Record the outcome.
- [ ] Protect the hash from disclosure.

---

## Exercise 05 — Null and Guest Authentication

**Objective:** Compare empty credentials and guest authentication.

Commands:

```bash
nxc smb <authorized_target> -u '' -p ''
```

```bash
nxc smb <authorized_target> -u 'guest' -p ''
```

Tasks:

- [ ] Run the null authentication test.
- [ ] Run the guest authentication test.
- [ ] Compare the results.
- [ ] Identify the target's behavior.

Only perform these tests against your explicitly authorized lab target.

---

# 13. Authentication Comparison

| Method | Required Information | NetExec Parameter |
|---|---|---|
| Username / Password | Username and password | `-u`, `-p` |
| Domain Authentication | Domain, username, password | `-d`, `-u`, `-p` |
| Local Authentication | Local username and password | `-u`, `-p`, `--local-auth` |
| NTLM Hash | Username and NT hash | `-u`, `-H` |
| Null Authentication | Empty credentials | `-u ''`, `-p ''` |
| Guest Authentication | Guest account | `-u guest`, `-p` |
| Kerberos | Domain identity and Kerberos configuration | `-k` |

---

# 14. Quick Reference

### Username and Password

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Domain Authentication

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Domain-Qualified Username

```bash
nxc smb <authorized_target> -u '<lab_domain>\<lab_username>' -p '<lab_password>'
```

### Local Authentication

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

### NTLM Hash

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

### LM:NT Hash

```bash
nxc smb <authorized_target> -u <lab_username> -H '<LM_HASH>:<NT_HASH>'
```

### Null Authentication

```bash
nxc smb <authorized_target> -u '' -p ''
```

### Guest Authentication

```bash
nxc smb <authorized_target> -u 'guest' -p ''
```

### Kerberos Authentication

```bash
nxc smb <authorized_hostname> -d <lab_domain> -u <lab_username> -p '<lab_password>' -k
```

### Protocol Help

```bash
nxc smb --help
```

---

# 15. Lab Notes Template

| Field | Recorded Value |
|---|---|
| Lab Date | `<date>` |
| NetExec Version | `<nxc_version>` |
| Target | `<authorized_target>` |
| Protocol | SMB |
| Authentication Method | `<method>` |
| Username | `<lab_username>` |
| Domain | `<lab_domain>` |
| Authentication Result | `<success_or_failure>` |
| Privilege Information | `<result>` |
| Observations | `<notes>` |

**Credential Handling:** Never include plaintext passwords or complete hashes in the final lab report.

---

# 16. Lab Completion Checklist

### Authentication Fundamentals

- [ ] Understand authentication.
- [ ] Understand authorization.
- [ ] Understand NetExec authentication parameters.
- [ ] Understand authentication result indicators.

### Authentication Methods

- [ ] Username and password.
- [ ] Domain authentication.
- [ ] Local authentication.
- [ ] NTLM hash authentication.
- [ ] Null authentication.
- [ ] Guest authentication.
- [ ] Basic Kerberos authentication concepts.

### Security

- [ ] Understand credential sensitivity.
- [ ] Understand shell history risks.
- [ ] Protect credential files.
- [ ] Redact passwords and hashes.
- [ ] Avoid repeated failed authentication attempts.

### Troubleshooting

- [ ] Diagnose incorrect credentials.
- [ ] Diagnose domain authentication failures.
- [ ] Diagnose local authentication problems.
- [ ] Understand hash authentication errors.
- [ ] Understand Kerberos prerequisites.

---

# 17. Lab Summary

This lab covered the basic authentication methods available in NetExec.

| Topic | Result |
|---|---|
| Username / Password | Can authenticate with standard credentials |
| Domain Authentication | Understands domain account authentication |
| Local Authentication | Understands local account authentication |
| NTLM Hash | Understands hash-based authentication |
| Null Authentication | Understands empty credential attempts |
| Guest Authentication | Understands guest account authentication |
| Kerberos | Understands basic Kerberos parameters |
| Result Interpretation | Can distinguish authentication outcomes |
| Credential Security | Understands secure credential handling |

Authentication is a fundamental part of network security assessment.

A successful login does not automatically imply administrative access. Always evaluate authentication and authorization separately.

---

# 18. Next Lab

## Part 02 — Enumeration

### Lab 06 — SMB Enumeration

Topics:

- Understanding SMB enumeration.
- SMB service information.
- Server identification.
- SMB protocol versions.
- SMB signing information.
- Basic SMB security observations.
- Enumeration output interpretation.
- Practical SMB assessment exercises.

---

# References

- NetExec Official Wiki — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
- NetExec Official Wiki — SMB Authentication: https://www.netexec.wiki/smb-protocol/authentication
- NetExec Official Wiki — Domain Authentication: https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-domain
- NetExec Official Wiki — Local Authentication: https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local
- NetExec Official GitHub Repository: https://github.com/Pennyw0rth/NetExec

---

# Document Information

| Field | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 05 — Labs |
| Part | Part 01 — Basic Usage |
| Lab Number | 05 |
| Document | Basic Authentication |
| Version | 1.0 |
| Difficulty | Beginner |
| Type | Practical Lab Guide |
| Status | Initial Version |

---

**NetExec Master Academy**

*Learn. Practice. Validate. Document.*

**Authorized Lab Use Only.**