# 42. SMB Authentication Lab

**Part:** Part 05 — Practical Labs  
**Module:** SMB Authentication  
**Level:** Beginner to Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** SMB  
**Environment:** Authorized Windows Lab

---

## 1. Overview

In this lesson, we will practice authenticating to SMB services using NetExec.

SMB authentication allows a client to prove its identity to a remote Windows system. NetExec can use domain accounts or local accounts to test authentication against an SMB service.

This lab focuses on:

- Understanding SMB authentication.
- Connecting to an SMB service with a username and password.
- Authenticating with a domain account.
- Authenticating with a local Windows account.
- Understanding authentication results.
- Distinguishing authentication from authorization.
- Handling authentication failures safely.

All exercises must be performed against systems you own or have explicit authorization to assess.

**Important:** This lesson uses one known, approved lab credential. It does not cover password spraying, brute-force attacks, or password guessing.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain how SMB authentication works.
2. Perform a basic SMB authentication test.
3. Use `-u` and `-p` correctly.
4. Specify a domain using `-d`.
5. Use `--local-auth` for local Windows accounts.
6. Interpret successful and unsuccessful authentication results.
7. Understand the meaning of `(Pwn3d!)`.
8. Identify common SMB authentication errors.
9. Protect credentials during testing.

---

## 3. Lab Environment

Before starting, prepare an authorized Windows lab.

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux system with NetExec |
| Target machine | Windows VM |
| Network | Isolated host-only or internal network |
| SMB service | Enabled on the Windows target |
| Account | One approved lab account |
| Credentials | Known username and password |

### 3.2 Lab Placeholders

Throughout this lesson, we will use:

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target IP |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Windows domain name |
| `<authorized_hostname>` | Target computer hostname |

Example environment:

```text
Target IP:       192.168.56.20
Hostname:        WINLAB01
Domain:          LAB.LOCAL
Username:        labuser
Password:        <lab_password>
SMB Port:        445
```

The example values describe a fictional lab. Replace them with your actual environment.

### 3.3 Verify NetExec

Check that NetExec is installed:

```bash
nxc --version
```

Display SMB-specific help:

```bash
nxc smb --help
```

If these commands fail, resolve the installation or PATH issue before continuing.

---

## 4. Core Concepts

### 4.1 What Is SMB Authentication?

SMB authentication is the process of verifying the identity of a user or computer attempting to access an SMB service.

For example:

```text
Linux Assessment Machine
          |
          | SMB Authentication
          |
          v
Windows Target
          |
          v
Credential Validation
          |
     +----+----+
     |         |
  Success    Failure
```

The Windows system evaluates the supplied credentials and authentication context.

A successful authentication does not automatically mean that the account can access every shared folder or perform administrative operations.

### 4.2 Authentication vs. Authorization

These two concepts must not be confused.

**Authentication**

Answers:

> Who are you?

Example:

A user provides a valid username and password.

**Authorization**

Answers:

> What are you allowed to do?

Example:

The authenticated user may have permission to read a shared folder but not modify its contents.

Consider this scenario:

```text
Username: labuser
Password: Valid

Authentication: SUCCESS
Share Access:   READ ONLY
Administration: NOT AUTHORIZED
```

The credentials are valid, but the account does not have administrative privileges.

### 4.3 Domain Accounts vs. Local Accounts

Windows environments can contain two different account contexts.

**Domain account**

A domain account is managed by Active Directory.

Example:

```text
LAB\labuser
```

The account is validated through the domain authentication infrastructure.

**Local account**

A local account exists in the target computer's local Security Accounts Manager (SAM) database.

Example:

```text
WINLAB01\labuser
```

The account belongs to the individual Windows computer rather than the domain.

These identities can have the same username but different passwords and permissions.

### 4.4 Why Authentication Context Matters

Consider two accounts:

```text
LAB\Administrator
WINLAB01\Administrator
```

Although both usernames are `Administrator`, they represent different security identities.

Using the wrong authentication context can result in an authentication failure.

This is why domain and local authentication must be tested separately.

---

## 5. Practical Exercise 1 — Basic SMB Authentication

First, test the SMB service without credentials:

```bash
nxc smb <authorized_target>
```

This checks whether NetExec can communicate with the SMB service and may display information about the remote system.

A successful SMB connection does not mean that authentication has succeeded.

Now authenticate using the approved lab account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Explanation:

| Option | Purpose |
|---|---|
| `smb` | Selects the SMB protocol |
| `<authorized_target>` | Specifies the target |
| `-u` | Specifies the username |
| `-p` | Specifies the password |

### Expected Result

A successful authentication may produce output similar to:

```text
SMB  192.168.56.20  445  WINLAB01
[+] LAB\labuser:<redacted>
```

An unsuccessful authentication may produce:

```text
SMB  192.168.56.20  445  WINLAB01
[-] LAB\labuser:<redacted> STATUS_LOGON_FAILURE
```

The exact formatting and additional fields may vary by NetExec version.

**Security note:** Never publish real passwords in terminal screenshots, reports, Git repositories, or shared logs.

---

## 6. Practical Exercise 2 — Domain Authentication

When the account belongs to an Active Directory domain, specify the domain explicitly:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Example:

```bash
nxc smb 192.168.56.20 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL
```

The `-d` option specifies the domain context.

### Expected Result

A successful result may display:

```text
[+] LAB.LOCAL\labuser:<redacted>
```

The domain prefix helps identify which security identity was used.

### Important Considerations

- Verify the domain name.
- Verify that the account is a domain account.
- Confirm that the target is reachable.
- Do not assume that a domain account has local administrator privileges.
- If Kerberos is involved, hostname, DNS, time synchronization, and domain configuration may also matter.

This exercise uses ordinary credential-based authentication. Kerberos-specific authentication is covered in Lesson 25.

---

## 7. Practical Exercise 3 — Local Authentication

Now consider a Windows computer with a local account.

Instead of authenticating through a domain, use the `--local-auth` option:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Example:

```bash
nxc smb 192.168.56.20 \
  -u labuser \
  -p '<lab_password>' \
  --local-auth
```

### What Does `--local-auth` Do?

It tells NetExec to attempt authentication using the target's local account context.

This is useful when:

- The account exists only on the target computer.
- You are testing a local Windows administrator account.
- The supplied credentials are not domain credentials.
- You need to distinguish local authentication from domain authentication.

### Domain vs. Local Authentication

| Feature | Domain Authentication | Local Authentication |
|---|---|---|
| Identity source | Active Directory | Target computer |
| Account example | `LAB\user` | `WINLAB01\user` |
| Authentication context | Domain | Local machine |
| NetExec option | `-d` | `--local-auth` |

Do not use `--local-auth` simply because domain authentication failed. First determine which account actually exists and where it is managed.

---

## 8. Understanding NetExec Authentication Results

NetExec provides output that helps identify the result of an authentication attempt.

### 8.1 Successful Authentication — `[+]`

Example:

```text
[+] LAB\labuser:<redacted>
```

Meaning:

- The supplied credentials were accepted.
- The authentication attempt succeeded.

However, this does not prove that the account has administrative privileges.

### 8.2 Failed Authentication — `[-]`

Example:

```text
[-] LAB\labuser:<redacted> STATUS_LOGON_FAILURE
```

Meaning:

- The authentication attempt failed.
- The supplied credentials or authentication context may be incorrect.

Do not repeatedly retry credentials without investigating the cause.

### 8.3 Administrative Indicator — `(Pwn3d!)`

Example:

```text
[+] LAB\administrator:<redacted> (Pwn3d!)
```

This indicator means NetExec identified administrative or command-execution capability for the protocol.

For SMB, it commonly indicates that the account has local administrator-level access.

**Important distinctions:**

- `[+]` indicates successful authentication.
- `(Pwn3d!)` indicates an additional privilege or capability finding.
- Neither indicator means that every resource on the network is accessible.

An account can authenticate successfully without receiving `(Pwn3d!)`.

---

## 9. Common Authentication Problems

### 9.1 STATUS_LOGON_FAILURE

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain.
- Local account tested as a domain account.
- Domain account tested in the wrong context.
- Account restrictions or authentication policy.

Recommended response:

1. Stop repeated attempts.
2. Verify the account identity.
3. Confirm the domain or local context.
4. Check the credentials through an approved administrative method.
5. Perform one controlled retest if appropriate.

### 9.2 STATUS_ACCOUNT_LOCKED_OUT

This indicates that the account is locked.

Possible causes include an account lockout policy being triggered by previous failed authentication attempts.

**Required response:**

- Stop authentication attempts immediately.
- Do not try alternative passwords.
- Notify the lab administrator or account owner.
- Follow the approved account recovery process.
- Review the relevant Windows security events if authorized.

Never treat an account lockout as an invitation to continue testing.

### 9.3 Connection or Service Failure

An authentication attempt may never reach the credential-validation stage.

Possible causes:

- Target is offline.
- TCP port 445 is unreachable.
- SMB service is unavailable.
- Firewall blocks the connection.
- Network routing or DNS problems exist.

Check basic connectivity:

```bash
ping <authorized_target>
```

Check SMB port availability:

```bash
nc -zv <authorized_target> 445
```

A failed ping does not necessarily mean that the target is offline. ICMP may be blocked.

### 9.4 Authentication Succeeds but Access Is Denied

This is generally an authorization problem rather than a credential problem.

Possible causes:

- The account lacks permission to access a share.
- The account is not a local administrator.
- Remote UAC restrictions apply.
- The requested resource has additional access controls.

Do not assume that changing the password or repeating authentication will solve an authorization problem.

---

## 10. Credential Handling and Operational Security

Credentials are sensitive assessment data.

### 10.1 Avoid Exposing Passwords

Avoid placing real credentials in:

- Public screenshots.
- GitHub repositories.
- Shared terminal recordings.
- Unprotected shell history.
- Unencrypted assessment reports.

The examples in this lesson use placeholders intentionally.

### 10.2 Quote Special Characters

Shells may interpret certain characters as syntax.

For example, passwords containing `!`, `$`, or spaces may require appropriate quoting.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Single quotes are useful for preserving many special characters as literal text in common Linux shells.

### 10.3 Use Only Approved Credentials

This lab does not authorize:

- Password spraying.
- Brute-force authentication.
- Guessing employee passwords.
- Testing accounts outside the approved scope.
- Reusing credentials against unrelated systems.

Use a dedicated lab account with permissions appropriate to the exercise.

---

## 11. Practical Exercises

Complete the following exercises in your isolated Windows lab.

### Exercise 1 — SMB Connectivity

Run:

```bash
nxc smb <authorized_target>
```

Record:

- Target IP.
- Hostname.
- SMB port.
- Whether the SMB service responded.

### Exercise 2 — Password Authentication

Use the approved lab account:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Record:

- Authentication result.
- Reported username.
- Reported domain or hostname.
- Any error message.

### Exercise 3 — Domain Context

If your lab account is a domain account, perform:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Compare the result with Exercise 2.

### Exercise 4 — Local Account Context

If your lab contains an approved local account, perform:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Identify the authentication context used.

### Exercise 5 — Result Interpretation

For each result below, explain what it means:

```text
[+] LAB\labuser:<redacted>
```

```text
[-] LAB\labuser:<redacted> STATUS_LOGON_FAILURE
```

```text
[+] LAB\administrator:<redacted> (Pwn3d!)
```

Do not deliberately lock out an account to test the error condition.

---

## 12. Knowledge Check

**Question 1**

Which NetExec option specifies a username?

A. `-p`  
B. `-u`  
C. `-d`  
D. `-H`

**Question 2**

Which option selects local account authentication?

A. `--local-auth`  
B. `--domain-auth`  
C. `--smb-local`  
D. `--admin`

**Question 3**

What does `[+]` indicate in an SMB authentication result?

A. The target is offline.  
B. Authentication succeeded.  
C. The account is locked.  
D. The account is a domain administrator.

**Question 4**

Does successful authentication automatically mean that the account can access every SMB share?

A. Yes.  
B. No.

**Question 5**

What does `(Pwn3d!)` commonly indicate in an SMB result?

A. SMB is disabled.  
B. The password is expired.  
C. Administrative or command-execution capability was identified.  
D. The target is unreachable.

**Question 6**

What should you do when `STATUS_ACCOUNT_LOCKED_OUT` appears?

A. Continue trying different passwords.  
B. Switch to another username and keep guessing.  
C. Stop attempts and notify the account administrator.  
D. Increase the number of threads.

---

## 13. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | `-u` specifies the username. |
| 2 | A | `--local-auth` selects local authentication. |
| 3 | B | `[+]` indicates successful authentication. |
| 4 | B | Authentication and authorization are different. |
| 5 | C | It indicates an additional administrative or execution capability finding. |
| 6 | C | Stop attempts and follow the account recovery process. |

---

## 14. Key Takeaways

After completing this lesson, remember:

1. SMB connectivity and SMB authentication are different operations.
2. `-u` specifies the username.
3. `-p` specifies the password.
4. `-d` specifies the domain context.
5. `--local-auth` selects local account authentication.
6. `[+]` indicates successful authentication.
7. `[-]` indicates an unsuccessful authentication attempt.
8. `(Pwn3d!)` is an additional privilege or capability indicator.
9. Successful authentication does not automatically grant access to every resource.
10. Account lockouts must be handled immediately and responsibly.
11. Credentials must be protected throughout the assessment.

---

## 15. Next Lesson

**Lesson 43 — SMB Enumeration Lab**

In the next lesson, we will move beyond authentication and examine what information can be collected from an SMB service using an approved account.

Topics will include:

- SMB host information.
- Share enumeration.
- Share permissions.
- Accessible resources.
- Read and write access.
- Interpreting enumeration results.

---

## 16. References

1. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

2. NetExec Official Wiki — SMB Authentication  
   https://www.netexec.wiki/smb-protocol/authentication

3. NetExec Official Wiki — Checking Credentials (Local)  
   https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local

4. NetExec Official Wiki — Checking Credentials (Domain)  
   https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-domain

5. Kali Linux Tools — NetExec  
   https://www.kali.org/tools/netexec/

---

**NetExec Master Academy**  
*Learn the Protocol. Understand the Authentication. Assess Responsibly.*