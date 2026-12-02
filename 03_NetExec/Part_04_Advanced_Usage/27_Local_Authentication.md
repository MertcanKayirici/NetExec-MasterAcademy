# 27. Local Authentication

## 1. Overview

Local authentication is an essential concept when assessing Windows systems.

Unlike domain authentication, which relies on Active Directory, local authentication validates an account against the local security database of an individual Windows computer.

NetExec supports local authentication through protocol-specific options. Understanding this distinction helps prevent authentication mistakes when working with standalone systems, workstations, and domain-joined computers.

This lesson covers:

- Windows local accounts.
- The Security Accounts Manager (SAM).
- Local Security Authority (LSA).
- Local authentication in NetExec.
- The `--local-auth` option.
- Local usernames and account context.
- Password and hash authentication.
- Local administrator privileges.
- Common authentication problems.

All practical examples are intended for authorized lab environments.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain how Windows local authentication works.
2. Understand the role of SAM and LSA.
3. Distinguish local accounts from domain accounts.
4. Use NetExec's `--local-auth` option.
5. Understand local authentication across supported protocols.
6. Recognize local administrator privileges.
7. Interpret NetExec authentication results.
8. Troubleshoot common local authentication failures.

---

## 3. Understanding Windows Local Accounts

### 3.1 What Is a Local Account?

A local account is an identity created and managed on an individual Windows computer.

For example:

```text
Computer: WORKSTATION01

Local Accounts:
    Administrator
    Guest
    student
    support
```

These accounts belong to the computer itself rather than an Active Directory domain.

A local account can authenticate to its own computer, and may also be used for remote authentication when the relevant service and security configuration permit it.

### 3.2 Local Account Identity

A local account is commonly represented using the computer name:

```text
COMPUTERNAME\username
```

Example:

```text
WORKSTATION01\administrator
```

The identity consists of:

- Computer: `WORKSTATION01`
- Username: `administrator`

The local computer name identifies the account authority.

### 3.3 Local Accounts on Domain-Joined Computers

A domain-joined computer can have both domain accounts and local accounts.

Example:

```text
Computer: WS01
Domain: CORP.LOCAL

Domain Accounts:
    CORP\alice
    CORP\bob

Local Accounts:
    WS01\administrator
    WS01\support
```

These identities are separate.

The existence of a domain account named `administrator` does not mean it is the same account as the local `administrator` account.

---

## 4. Windows Security Components

Two important Windows security components are SAM and LSA.

### 4.1 Security Accounts Manager (SAM)

The Security Accounts Manager is responsible for managing local user and group account information.

It contains information associated with local security accounts, including account identifiers and password-related authentication data.

Important concepts:

- Local users.
- Local groups.
- Security identifiers (SIDs).
- Local account information.
- Password verification data.

The SAM database is protected by Windows security mechanisms.

### 4.2 Local Security Authority (LSA)

The Local Security Authority is a Windows security subsystem responsible for enforcing local security policies and managing security-related operations.

Its responsibilities include:

- Enforcing local security policy.
- Supporting authentication processes.
- Managing security tokens.
- Handling security-related account operations.
- Supporting logon sessions.

### 4.3 SAM vs LSA

| Component | Primary Responsibility |
|---|---|
| SAM | Local account and group database |
| LSA | Local security policy and security authority |
| Active Directory | Centralized domain identity and directory management |

These components are related but perform different roles.

### 4.4 Simplified Local Authentication Flow

```text
+----------------------+
| NetExec Client       |
+----------------------+
           |
           | Authentication request
           v
+----------------------+
| Target Windows Host  |
+----------------------+
           |
           | Local authentication
           v
+----------------------+
| Local Security       |
| Subsystems           |
+----------------------+
           |
           | Account validation
           v
+----------------------+
| Authentication Result|
+----------------------+
           |
           v
+----------------------+
| NetExec Output       |
+----------------------+
```

The exact implementation depends on the protocol and Windows security configuration.

---

## 5. Local Authentication in NetExec

NetExec provides the `--local-auth` option for protocols that support local authentication.

General syntax:

```bash
nxc <protocol> <target> -u <username> -p <password> --local-auth
```

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

This instructs NetExec to attempt authentication using the target's local account context.

### 5.1 Why Use `--local-auth`?

Consider a domain-joined computer:

```text
Hostname: WS01
Domain: CORP.LOCAL
Local Account: administrator
```

Suppose you have authorized credentials for the local administrator account.

Without specifying the local authentication context, NetExec may attempt to authenticate using domain credentials or an automatically determined domain context.

Using `--local-auth` explicitly requests local authentication.

### 5.2 Expected Output

An illustrative successful result may look like:

```text
SMB  192.0.2.20  445  WS01
[+] WS01\administrator:<redacted> (Pwn3d!)
```

Notice that the hostname appears as the account authority.

This helps distinguish local account authentication from domain account authentication.

The exact output format may vary by protocol and NetExec version.

---

## 6. Local Authentication vs Domain Authentication

This distinction is fundamental.

### 6.1 Domain Authentication

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

The account is associated with an Active Directory domain.

### 6.2 Local Authentication

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

The account is validated in the target computer's local account context.

### 6.3 Comparison

| Feature | Domain Authentication | Local Authentication |
|---|---|---|
| Account authority | Active Directory | Individual computer |
| Account database | Domain directory | Local SAM |
| Identity example | `CORP\alice` | `WS01\alice` |
| Central management | Yes | No |
| NetExec context | Domain credentials | `--local-auth` where supported |
| Scope | Domain identity | Local machine identity |

### 6.4 Important Example: Same Username, Different Identity

Consider:

```text
CORP\administrator
WS01\administrator
```

Although both usernames are `administrator`, they represent different security principals.

They can have:

- Different passwords.
- Different SIDs.
- Different group memberships.
- Different permissions.
- Different account policies.

Never assume that matching usernames mean matching accounts.

---

## 7. Local Authentication Across Protocols

NetExec supports several protocols, but authentication behavior can differ between them.

Always consult the documentation for the protocol being used.

### 7.1 SMB

SMB supports local authentication using `--local-auth`.

Example:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

The NetExec SMB documentation explicitly describes this option for local account authentication.

### 7.2 MSSQL

NetExec's MSSQL documentation describes Windows authentication and local authentication modes.

Example:

```bash
nxc mssql <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

Local authentication behavior depends on the SQL Server environment and its authentication configuration.

### 7.3 WMI

NetExec's WMI documentation also describes Windows and local authentication modes.

Example:

```bash
nxc wmi <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

### 7.4 Protocol Support Reminder

Do not assume that every NetExec protocol supports `--local-auth` in exactly the same way.

Before using an option, check:

```bash
nxc <protocol> --help
```

For protocol-specific behavior, consult the corresponding NetExec Wiki section.

---

## 8. Local Authentication with Passwords

The most common local authentication method uses a username and password.

General syntax:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

### 8.1 Special Characters

Passwords may contain shell-sensitive characters.

For example:

```text
Example: Lab!Password2026
```

Use single quotes to prevent the shell from interpreting special characters unexpectedly:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p 'Lab!Password2026' \
    --local-auth
```

The example password is illustrative only. Use credentials created specifically for your lab.

### 8.2 Empty Credentials

NetExec documentation also demonstrates testing empty username and password values in authorized environments.

Example:

```bash
nxc smb <authorized_target> \
    -u '' \
    -p '' \
    --local-auth
```

This is useful when evaluating whether an environment permits an empty local credential.

Do not confuse an empty credential test with anonymous access; the server may handle these authentication mechanisms differently.

---

## 9. Local Authentication with NTLM Hashes

NetExec supports NTLM hash authentication for supported protocols.

This is commonly called Pass-the-Hash (PtH).

Instead of providing the account password, the operator supplies the relevant NTLM hash material.

### 9.1 Hash Authentication Syntax

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -H '<NT_HASH>' \
    --local-auth
```

### 9.2 LM:NT Format

NetExec also documents the combined LM:NT representation:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -H '<LM_HASH>:<NT_HASH>' \
    --local-auth
```

The exact hash format must match the authentication method expected by the protocol.

### 9.3 Important Considerations

- A hash is sensitive authentication material.
- Protect hashes as carefully as passwords.
- Hash authentication is protocol-dependent.
- A valid hash does not guarantee access to every service.
- Local account restrictions may affect remote authentication.

Use only hashes belonging to authorized lab accounts.

---

## 10. Local Administrator Accounts

A local administrator is a member of the target computer's local Administrators group.

Example:

```text
Computer: WS01

Local Administrators:
    WS01\Administrator
    WS01\support
```

A local administrator may have extensive control over that computer.

However, local administrator privileges do not automatically provide Domain Admin privileges.

### 10.1 Local Administrator vs Domain Administrator

| Role | Scope |
|---|---|
| Local Administrator | Individual Windows computer |
| Domain Administrator | Domain-level administrative scope |

For example:

```text
WS01\administrator
```

may be an administrator on `WS01` without having administrative privileges over the Active Directory domain.

### 10.2 Understanding `Pwn3d!`

NetExec may display:

```text
[+] WS01\administrator:<redacted> (Pwn3d!)
```

For SMB, this commonly indicates that NetExec's checks identify local administrative access on the target.

It does not automatically prove:

- Domain Admin membership.
- Administrative access to other computers.
- Unrestricted access across the network.
- Control over the entire Active Directory environment.

The meaning of the indicator is protocol-specific.

---

## 11. Local Account Security Considerations

Local accounts introduce several security considerations.

### 11.1 Password Reuse

If the same local administrator password is reused across multiple computers, compromising one account may expose other systems to similar risk.

Organizations should avoid shared local administrator passwords.

### 11.2 Windows LAPS

Windows Local Administrator Password Solution (Windows LAPS) helps organizations manage and rotate local administrator passwords.

It can reduce the risks associated with password reuse.

Windows LAPS supports centralized password management through compatible Windows infrastructure.

Official documentation:

https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview

### 11.3 Remote Authentication Restrictions

Windows security policies can restrict remote use of local accounts.

Examples include:

- User Account Control (UAC) remote restrictions.
- Network logon restrictions.
- Account lockout policies.
- Firewall rules.
- Service-specific authorization.
- Local security policy settings.

A valid local password does not guarantee successful remote authentication.

### 11.4 Windows Remote UAC

Remote UAC restrictions can affect how local administrator accounts access administrative resources remotely.

This is particularly relevant when using local accounts over network protocols.

The behavior depends on the Windows version, account type, and security configuration.

Do not modify security controls on production systems merely to make a test succeed.

---

## 12. Common Local Authentication Problems

| Problem | Possible Cause | What to Check |
|---|---|---|
| Authentication fails | Incorrect password | Verify lab credentials |
| Domain account used accidentally | Incorrect identity context | Use `--local-auth` where supported |
| Local account not recognized | Wrong target or username | Confirm the target hostname |
| Login succeeds without admin access | Insufficient group membership | Check local permissions |
| SMB authentication fails | SMB unavailable or restricted | Check port and service status |
| Hash authentication fails | Incorrect hash format | Verify the NTLM hash representation |
| Remote access denied | UAC or security policy | Review remote access restrictions |
| Account locked | Account lockout policy | Check account status |

### 12.1 Troubleshooting Checklist

Before concluding that a local account is invalid:

1. Verify the target hostname.
2. Verify the local username.
3. Confirm that the account exists on the target.
4. Confirm the password or hash.
5. Use `--local-auth` where supported.
6. Verify that the selected protocol is available.
7. Check remote authentication restrictions.
8. Distinguish authentication success from administrative authorization.

---

## 13. Practical Examples

All commands below are intended for an authorized lab.

### Example 1: Basic SMB Local Authentication

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

Purpose:

- Connect to the target through SMB.
- Supply a local username.
- Supply its password.
- Request local authentication.

### Example 2: Local Authentication with an NTLM Hash

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -H '<NT_HASH>' \
    --local-auth
```

Purpose:

- Use NTLM hash authentication.
- Request local account validation.

### Example 3: MSSQL Local Authentication

```bash
nxc mssql <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

Purpose:

- Attempt local authentication through MSSQL.
- Evaluate the result according to the SQL Server configuration.

### Example 4: WMI Local Authentication

```bash
nxc wmi <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

Purpose:

- Attempt local authentication through WMI.
- Evaluate whether the account is authorized for the requested access.

### Example 5: Check Protocol Options

```bash
nxc smb --help
```

```bash
nxc mssql --help
```

```bash
nxc wmi --help
```

Purpose:

- Review the options available in the installed NetExec version.
- Confirm protocol-specific support.
- Avoid relying on assumptions from another protocol.

---

## 14. Practical Exercises

### Exercise 1: Identify Account Types

Classify each account:

```text
CORP\alice
WS01\administrator
SERVER02\support
EUROPE\bob
```

Identify which are domain accounts and which are local accounts.

### Exercise 2: Build an SMB Command

Given:

```text
Target: <authorized_target>
Username: administrator
Password: <lab_password>
Account Type: Local
Protocol: SMB
```

Write the NetExec command.

### Exercise 3: Hash Authentication

Given:

```text
Target: <authorized_target>
Username: administrator
NT Hash: <NT_HASH>
Account Type: Local
```

Write the command using hash authentication.

### Exercise 4: Compare Authentication Contexts

Explain the difference between:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>'
```

and:

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

### Exercise 5: Interpret the Result

Consider:

```text
[+] WS01\support:<redacted>
```

Answer:

1. What does the hostname indicate?
2. Does this prove the account is a local administrator?
3. Does this prove Domain Admin privileges?

### Exercise 6: Protocol Support

Check the installed NetExec help output for SMB, MSSQL, and WMI.

Record whether `--local-auth` is available for each protocol.

Do not assume that the behavior is identical.

---

## 15. Knowledge Check

**Question 1**

Where are Windows local account records primarily maintained?

A. Active Directory  
B. SAM  
C. DNS  
D. Kerberos KDC  

**Question 2**

Which NetExec option requests local authentication where supported?

A. `-k`  
B. `-d`  
C. `--local-auth`  
D. `--kdcHost`  

**Question 3**

Which identity represents a local account on WS01?

A. `CORP\alice`  
B. `alice@corp.local`  
C. `WS01\alice`  
D. `corp.local/alice`  

**Question 4**

Does local administrator access automatically provide Domain Admin privileges?

A. Yes  
B. No  

**Question 5**

What does SAM primarily manage?

A. DNS records  
B. Local account information  
C. Kerberos service tickets  
D. Network routing  

**Question 6**

What is Pass-the-Hash?

A. Authenticating using an NTLM hash instead of the plaintext password  
B. Changing a local username  
C. Creating a domain controller  
D. Disabling account lockout  

**Question 7**

What does successful local authentication establish?

A. The account is Domain Admin  
B. The account was accepted in the local authentication context  
C. The account can access every network share  
D. The account has unrestricted remote execution privileges  

**Question 8**

What is one purpose of Windows LAPS?

A. Managing DNS records  
B. Managing and rotating local administrator passwords  
C. Replacing Active Directory  
D. Managing Kerberos service tickets  

---

## 16. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | B | SAM maintains local account information. |
| 2 | C | `--local-auth` requests local authentication where supported. |
| 3 | C | `WS01\alice` identifies an account belonging to WS01. |
| 4 | B | Local and domain administrative privileges have different scopes. |
| 5 | B | SAM manages local user and group account information. |
| 6 | A | Pass-the-Hash uses hash material for authentication. |
| 7 | B | Successful authentication does not establish unrestricted authorization. |
| 8 | B | Windows LAPS helps manage local administrator passwords. |

---

## 17. Key Takeaways

- Local accounts are managed by individual Windows computers.
- SAM maintains local account information.
- LSA provides important local security functions.
- Domain and local accounts are separate security identities.
- NetExec uses `--local-auth` for local authentication where supported.
- Local authentication behavior varies by protocol.
- NTLM hash authentication is available for supported workflows.
- Local administrator access does not automatically provide domain-level privileges.
- Windows security policies can restrict remote local authentication.
- Windows LAPS helps reduce the risks of shared local administrator passwords.

---

## 18. Next Lesson

**Lesson 28 — SMB Enumeration**

In the next lesson, we will explore:

- SMB enumeration fundamentals.
- Host and server information.
- SMB security configuration.
- Workgroup and domain identification.
- Operating system information.
- NetExec SMB enumeration options.
- Interpreting enumeration results.
- Practical SMB enumeration workflows.

---

## 19. References

1. NetExec Wiki — Checking Credentials (Local)  
   https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local

2. NetExec Wiki — SMB Authentication  
   https://www.netexec.wiki/smb-protocol/authentication

3. NetExec Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

4. NetExec Wiki — MSSQL Authentication  
   https://www.netexec.wiki/mssql-protocol/authentication

5. NetExec Wiki — WMI Authentication  
   https://www.netexec.wiki/wmi-protocol/authentication

6. Microsoft Learn — Windows Local Administrator Password Solution (Windows LAPS)  
   https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview

---

## NetExec Master Academy

**Part 04 — Advanced Usage**

Previous Lesson: 26 — Domain Authentication  
Current Lesson: 27 — Local Authentication  
Next Lesson: 28 — SMB Enumeration

*Learn systematically. Practice responsibly. Understand before executing.*