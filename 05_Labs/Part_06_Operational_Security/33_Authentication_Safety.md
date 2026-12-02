# Lab 33 — Authentication Safety

## 1. Lab Overview

Authentication is one of the most sensitive parts of a network security assessment.

NetExec supports authentication across multiple protocols, including SMB, LDAP, WinRM, MSSQL, SSH, and RDP. Although authentication validation is useful during authorized assessments, careless credential handling can expose sensitive information, trigger account lockouts, or disrupt business operations.

This lab focuses on the safe handling of authentication during security assessments.

Topics include:

- Authentication fundamentals.
- Credential handling.
- Authentication versus authorization.
- Local and domain account contexts.
- Secure password management.
- Authentication failure analysis.
- Account lockout considerations.
- Credential exposure risks.
- Safe assessment procedures.

> **Authorization requirement:** Use only credentials explicitly provided for the lab or approved by the system owner. This lab does not authorize password spraying, brute-force attempts, credential theft, or testing against unrelated accounts.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Explain authentication and authorization.
2. Understand how NetExec handles protocol authentication.
3. Distinguish local and domain authentication contexts.
4. Handle credentials without unnecessary exposure.
5. Recognize common authentication failure conditions.
6. Understand account lockout risks.
7. Identify sensitive information in command output.
8. Apply safe authentication validation procedures.
9. Document authentication results accurately.

---

## 3. Authentication Fundamentals

### 3.1 What Is Authentication?

Authentication is the process of verifying an identity.

A system may authenticate an identity using:

- Something the user knows, such as a password.
- Something the user has, such as a hardware security key.
- Something the user is, such as a biometric characteristic.

In NetExec assessments, authentication commonly involves validating an explicitly authorized account against a remote service.

### 3.2 What Is Authorization?

Authorization determines what an authenticated identity is permitted to do.

For example:

```text
Authentication:
The account successfully logs in.

Authorization:
The account is permitted to read a particular network share.
```

Successful authentication does not automatically grant administrative privileges.

### 3.3 Authentication vs. Authorization

| Concept | Question | Example |
|---|---|---|
| Authentication | Who are you? | Account credentials are accepted |
| Authorization | What can you do? | Account can read a share |
| Privilege | What level of access do you have? | Account has a specific administrative role |
| Accounting | What did you do? | Activity is recorded in security logs |

These concepts should remain separate during assessment and reporting.

---

## 4. Authentication Contexts

The same username and password may behave differently depending on the account context.

### 4.1 Local Authentication

Local authentication uses an account managed by the target machine or service.

For example:

```text
SERVER01\student
```

The account belongs to the local system named `SERVER01`.

### 4.2 Domain Authentication

Domain authentication uses an account managed by an Active Directory domain.

For example:

```text
LAB\student
```

The account belongs to the `LAB` domain.

### 4.3 UPN Format

A domain account may also use User Principal Name format:

```text
student@lab.example
```

The exact accepted format depends on the protocol and environment.

### 4.4 Local vs. Domain Context

| Context | Account Authority | Example |
|---|---|---|
| Local | Target machine | `SERVER01\student` |
| Domain | Active Directory | `LAB\student` |
| UPN | Active Directory identity format | `student@lab.example` |
| SQL login | SQL Server authentication system | `sql_student` |

Do not assume that a local Windows account and a domain account with the same username are identical.

---

## 5. NetExec Authentication Basics

NetExec uses protocol-specific commands for authentication validation.

General structure:

```bash
nxc <protocol> <target> -u <username> -p '<password>'
```

Example using an authorized lab account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

The command attempts to authenticate against the selected protocol.

### 5.1 Protocol Examples

**SMB**

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

**LDAP**

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>'
```

**WinRM**

```bash
nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'
```

**SSH**

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

**MSSQL**

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'
```

**RDP**

```bash
nxc rdp <authorized_target> -u <lab_username> -p '<lab_password>'
```

The examples are protocol authentication demonstrations, not instructions to test arbitrary credentials.

### 5.2 Check Protocol Help

Options differ between protocols and NetExec releases.

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

For example, the MSSQL protocol supports authentication-specific behavior that differs from SMB. Do not transfer an option from one protocol to another without checking its help.

---

## 6. Secure Credential Handling

Credentials are sensitive information and must be handled carefully.

### 6.1 Risks of Command-Line Passwords

A command such as:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

may expose the password through:

- Shell history.
- Process argument listings.
- Terminal recordings.
- Command transcripts.
- Automation logs.
- Shared screenshots.

The use of single quotes protects certain shell characters from interpretation, but it does not protect the password from being recorded or exposed.

### 6.2 Credential Handling Recommendations

- Use dedicated lab accounts.
- Never reuse personal or production passwords in a lab.
- Avoid putting real passwords into scripts.
- Do not commit credentials to Git repositories.
- Do not include passwords in reports.
- Restrict access to assessment logs.
- Use approved secret-management mechanisms.
- Remove temporary credentials according to the engagement policy.

### 6.3 Password Files

Some NetExec versions and protocol commands support password-file options.

Before using them, inspect the installed protocol help.

Password files introduce their own risks:

- File permissions may be too broad.
- Backups may retain secrets.
- Files may be accidentally committed to source control.
- Temporary files may remain after an assessment.

A password file is not automatically a secure secret store.

Use only the minimum credential material required for an authorized exercise.

### 6.4 Environment Variables

Environment variables may reduce the need to place a password directly in a command string, but they are not a complete secret-management solution.

Their visibility and persistence depend on the operating system, shell, process environment, and logging configuration.

Do not assume that storing a password in an environment variable makes it safe.

---

## 7. Authentication Results

NetExec output can indicate whether authentication succeeded or failed.

The exact wording depends on the protocol and installed version.

### 7.1 Successful Authentication

An illustrative result:

```text
SMB  192.0.2.10  445  SERVER01  [+] LAB\student
```

Interpretation:

- The selected protocol accepted the supplied credentials.
- The account context was recognized.
- Additional permissions still need to be assessed independently.

### 7.2 Failed Authentication

An illustrative result:

```text
SMB  192.0.2.10  445  SERVER01  [-] LAB\student
```

Possible explanations:

- Incorrect password.
- Incorrect username.
- Wrong domain context.
- Disabled account.
- Expired password.
- Account restrictions.
- Authentication policy restrictions.

A failed authentication does not identify the exact cause by itself.

### 7.3 Connection Failure

An illustrative result:

```text
Connection timeout
```

Possible explanations:

- Target unavailable.
- Firewall filtering.
- Network routing issue.
- VPN disconnected.
- Service unavailable.
- Network timeout.

A connection failure should not automatically be interpreted as an invalid password.

### 7.4 Result Interpretation Table

| Result | Interpretation | Next Step |
|---|---|---|
| Authentication successful | Credentials accepted | Record the account and protocol |
| Authentication failed | Credentials rejected | Verify the authorized account context |
| Connection timeout | No timely response | Check network connectivity |
| Connection refused | Service rejected or did not accept the connection | Verify service availability |
| Access denied | Requested operation not permitted | Record the permission boundary |
| Protocol error | Protocol exchange failed | Check service compatibility and configuration |

---

## 8. Account Lockout Risks

Repeated failed authentication attempts may trigger account lockout policies.

This can interrupt legitimate users and affect business operations.

### 8.1 What Is Account Lockout?

Account lockout is a security control that temporarily or administratively prevents an account from authenticating after a defined failure condition.

Policies may consider:

- Failed attempt count.
- Time window.
- Lockout duration.
- Account type.
- Domain policy.
- Authentication source.

### 8.2 Why Lockout Matters

Uncontrolled authentication testing may:

- Lock out a lab account.
- Disrupt a service account.
- Interrupt administrative access.
- Trigger security alerts.
- Cause operational incidents.

### 8.3 Safe Procedure

Before validating credentials:

1. Confirm the account is authorized for testing.
2. Understand the lab's lockout policy.
3. Confirm the approved test window.
4. Verify the correct account context.
5. Perform only the explicitly authorized validation.
6. Stop if unexpected failures occur.
7. Record the result.

Do not respond to an authentication failure by repeatedly retrying credentials.

---

## 9. Local Authentication and Domain Context

NetExec protocols may offer different ways to specify local or domain authentication.

### 9.1 Domain Context

For a domain account, a command may use:

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

The exact behavior depends on the selected protocol.

### 9.2 Local Authentication

Some protocols support a `--local-auth` option.

For SMB, an example is:

```bash
nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

This tells the protocol client to use the local account context rather than domain authentication.

Check the installed help before using this option with another protocol.

### 9.3 Important Distinction

| Setting | Purpose |
|---|---|
| `-d <lab_domain>` | Specifies a domain context where supported |
| `--local-auth` | Requests local authentication where supported |
| `-u <lab_username>` | Specifies the account |
| `-p '<lab_password>'` | Supplies the password |

Do not combine domain and local authentication assumptions without understanding the target's account configuration.

---

## 10. Protocol-Specific Authentication Considerations

Different protocols have different authentication requirements and security properties.

### 10.1 SMB

SMB authentication may involve:

- Local Windows accounts.
- Domain accounts.
- NTLM authentication.
- Kerberos authentication, where supported and configured.

Consider:

- Domain context.
- SMB signing.
- Account restrictions.
- Share permissions.
- Authentication policy.

### 10.2 LDAP

LDAP authentication may involve:

- Domain credentials.
- LDAP or LDAPS connectivity.
- Directory account restrictions.
- Bind permissions.
- Domain controller selection.

Do not assume that a successful LDAP bind grants permission to enumerate every directory object.

### 10.3 WinRM

WinRM is a Windows remote management service.

Authentication success and remote management authorization are separate considerations.

An account may be valid but lack the permissions required for remote management.

### 10.4 SSH

SSH authentication may support:

- Password authentication.
- Public-key authentication.
- Other configured authentication mechanisms.

The server's SSH configuration determines which methods are accepted.

### 10.5 MSSQL

SQL Server can support different authentication contexts.

Important distinctions:

- Windows authentication.
- Domain-based Windows authentication.
- SQL Server authentication.

NetExec MSSQL behavior includes protocol-specific options. Consult:

```bash
nxc mssql --help
```

For environments where SQL Server authentication is explicitly authorized, `--local-auth` may be relevant to the SQL authentication context. Verify the installed implementation before use.

### 10.6 RDP

RDP authentication depends on:

- Account validity.
- Remote Desktop access permissions.
- Network Level Authentication configuration.
- Local or domain account context.
- Remote access policies.

Successful credential validation does not automatically establish local administrator membership.

---

## 11. Authentication Monitoring

Authentication activity should be documented and monitored.

### 11.1 Relevant Windows Events

| Event ID | Description |
|---:|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned |
| 4776 | NTLM credential validation |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |

Event availability depends on audit policy and system configuration.

### 11.2 What to Record

For each authentication validation:

```text
Target:
Protocol:
Account:
Authentication context:
Timestamp:
Result:
Source address:
Relevant event IDs:
Additional observations:
```

### 11.3 Security Questions

- Was the authentication expected?
- Was the account approved for the test?
- Was the target within scope?
- Did the account have additional permissions?
- Were there unexpected failed attempts?
- Was the activity logged?
- Were credentials exposed in any output?

---

## 12. Credential Exposure Scenarios

Credential exposure can occur even when the authentication test itself is authorized.

### 12.1 Shell History

Shell history may preserve commands containing passwords.

### 12.2 Process Listings

Command-line arguments may be visible to users with sufficient access to inspect running processes.

### 12.3 Terminal Recording

Recorded terminal sessions may contain authentication material.

### 12.4 Shared Evidence

Reports and screenshots may accidentally expose credentials.

### 12.5 Source Control

A password placed in a script or configuration file may be committed to a Git repository.

### 12.6 Safe Handling Checklist

- [ ] Use dedicated lab credentials.
- [ ] Avoid embedding secrets in scripts.
- [ ] Check terminal recordings before sharing.
- [ ] Review shell history according to organizational policy.
- [ ] Exclude secrets from Git.
- [ ] Restrict access to raw evidence.
- [ ] Redact credentials in reports.
- [ ] Follow credential retention requirements.

---

## 13. Practical Exercises

All exercises must use an explicitly authorized lab account.

### Exercise 1 — Authentication Fundamentals

Tasks:

1. Explain authentication.
2. Explain authorization.
3. Provide one example of each.
4. Explain why successful authentication does not prove administrative access.

**Expected Output:** A short authentication fundamentals note.

### Exercise 2 — Domain and Local Context

Using a lab environment:

1. Identify the domain name, if present.
2. Identify whether the supplied account is local or domain-based.
3. Document the correct account format.
4. Explain how the context affects authentication.

**Expected Output:** An account context table.

### Exercise 3 — Protocol Authentication Validation

Use the explicitly supplied lab credentials to validate one approved protocol.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Tasks:

- Record the protocol.
- Record the account context.
- Record the result.
- Distinguish connection status from authentication status.
- Avoid unnecessary retries.

**Expected Output:** An authentication validation record.

### Exercise 4 — Authentication Failure Analysis

Use pre-generated lab logs or an authorized test environment.

Tasks:

- Identify a failed authentication event.
- Review its timestamp.
- Identify the account and source address where available.
- List possible explanations.
- Avoid assuming the password was incorrect without sufficient evidence.

**Expected Output:** An authentication failure analysis.

### Exercise 5 — Credential Exposure Review

Review an assessment transcript or sample command log.

Tasks:

- Identify any exposed credential material.
- Determine where it may have been stored.
- Create a redacted copy.
- Document preventive measures.

**Expected Output:** A credential exposure review.

### Exercise 6 — Account Lockout Awareness

Review the lab's account lockout policy or a supplied configuration.

Tasks:

- Identify the lockout threshold.
- Identify the lockout duration.
- Explain the operational impact.
- Define a safe authentication validation procedure.

Do not deliberately trigger account lockout.

**Expected Output:** An account lockout risk assessment.

---

## 14. Authentication Validation Report Template

```markdown
# Authentication Safety Assessment

## Assessment Information

- Assessment ID:
- Target:
- Date:
- Operator:
- NetExec Version:

## Account Context

- Username:
- Account Type: Local / Domain / SQL
- Domain:
- Authorized Scope:

## Protocol Validation

| Protocol | Connection | Authentication | Notes |
|---|---|---|---|
| SMB | | | |
| LDAP | | | |
| WinRM | | | |
| SSH | | | |
| MSSQL | | | |
| RDP | | | |

## Credential Handling

- [ ] Dedicated lab credentials used.
- [ ] Secrets excluded from shared reports.
- [ ] Shell and terminal exposure considered.
- [ ] Evidence access restricted.
- [ ] Retention requirements followed.

## Account Lockout Considerations

- Lockout policy reviewed:
- Authorized attempt scope:
- Unexpected failures:
- Operational risks:

## Findings

### Observation
<What was observed?>

### Interpretation
<What does the evidence support?>

### Limitations
<What could not be verified?>

## Recommendations

<Recommended improvements.>
```

---

## 15. Best Practices

### Credential Management

- Use dedicated assessment accounts.
- Apply least privilege.
- Avoid credential reuse.
- Protect passwords and authentication material.
- Use approved secret-management tools.
- Remove temporary access when the engagement ends.

### Authentication Testing

- Confirm account context before testing.
- Use only approved credentials.
- Understand account lockout policies.
- Avoid unnecessary retries.
- Stop when unexpected authentication failures occur.
- Record the exact protocol and result.

### Reporting

- Distinguish authentication from authorization.
- Never claim administrator access without evidence.
- Redact secrets.
- Record limitations.
- Preserve the relationship between each finding and its evidence.

---

## 16. Knowledge Check

1. What is authentication?
2. What is authorization?
3. Why are local and domain accounts different?
4. What does `--local-auth` indicate where supported?
5. Why can command-line passwords be exposed?
6. What is an account lockout?
7. Does successful SMB authentication prove administrative access?
8. What does Event 4625 record?
9. Why should failed authentication attempts not be repeated unnecessarily?
10. What is the difference between SQL Server authentication and Windows authentication?
11. Why should credentials be excluded from reports?
12. What should an analyst do after an unexpected authentication failure?

### Suggested Answers

1. Verification of an identity.
2. Determination of permitted actions.
3. They are managed by different account authorities.
4. It requests local authentication rather than domain authentication.
5. They may appear in shell history, process arguments, or recordings.
6. A control that prevents authentication after a defined failure condition.
7. No.
8. A failed logon.
9. They may trigger lockout policies and operational disruption.
10. They use different authentication authorities and mechanisms.
11. To prevent unnecessary disclosure of sensitive information.
12. Stop, verify the authorized context, investigate the cause, and document the result.

---

## 17. Completion Checklist

### Fundamentals

- [ ] Understand authentication.
- [ ] Understand authorization.
- [ ] Distinguish local and domain accounts.
- [ ] Understand protocol-specific authentication contexts.

### Credential Safety

- [ ] Understand command-line exposure risks.
- [ ] Use dedicated lab credentials.
- [ ] Protect shell and terminal records.
- [ ] Review logs for secrets.
- [ ] Apply redaction.
- [ ] Understand account lockout risks.

### NetExec

- [ ] Understand the general authentication syntax.
- [ ] Inspect protocol-specific help.
- [ ] Validate only authorized credentials.
- [ ] Interpret results accurately.
- [ ] Document authentication outcomes.

### Reporting

- [ ] Complete the authentication report.
- [ ] Record limitations.
- [ ] Exclude secrets.
- [ ] Provide evidence-based conclusions.

---

## 18. Quick Reference

| Task | Command |
|---|---|
| General SMB authentication | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'` |
| Domain-context SMB authentication | `nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'` |
| Local SMB authentication | `nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'` |
| LDAP authentication | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>'` |
| WinRM authentication | `nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'` |
| SSH authentication | `nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'` |
| MSSQL authentication | `nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'` |
| RDP authentication | `nxc rdp <authorized_target> -u <lab_username> -p '<lab_password>'` |
| Check SMB options | `nxc smb --help` |
| Check MSSQL options | `nxc mssql --help` |

All commands must be adapted to the installed version and authorized lab configuration.

---

## 19. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [Microsoft — Windows Authentication](https://learn.microsoft.com/en-us/windows-server/security/windows-authentication/)
- [Microsoft — Account Lockout Policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-policy)
- [Microsoft — Audit Logon Events](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## 20. Lab Completion

You have completed this lab when you can safely validate authorized credentials, distinguish authentication from authorization, recognize account lockout risks, and protect sensitive authentication material.

**Key takeaway:** Authentication testing is not just about whether a password works. It is about validating identity responsibly, understanding the resulting permissions, and protecting the credentials used during the assessment.