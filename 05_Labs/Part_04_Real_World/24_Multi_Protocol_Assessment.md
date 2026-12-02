# Lab 24 — Multi-Protocol Assessment

## 1. Lab Overview

This lab demonstrates how to assess an authorized environment through multiple network protocols using NetExec.

Instead of examining each service independently, you will correlate findings from SMB, LDAP, WinRM, MSSQL, SSH, and RDP to build a consolidated view of the target environment.

The objective is to understand how protocol-level observations contribute to a broader infrastructure assessment.

**Scope:** Authorized lab systems only. Use accounts and credentials explicitly provided for the exercise.

### Learning Objectives

By completing this lab, you will be able to:

- Identify multiple services exposed by a target.
- Select the appropriate NetExec protocol for each service.
- Validate authorized credentials against relevant services.
- Perform protocol-specific enumeration.
- Compare authentication and access results.
- Identify inconsistencies between service configurations.
- Consolidate findings into a structured assessment report.
- Distinguish confirmed findings from assumptions.

### Protocol Coverage

| Protocol | Typical Port | Assessment Focus |
|---|---:|---|
| SMB | 445 | Host information, shares, domain context |
| LDAP | 389 / 636 | Directory information |
| WinRM | 5985 / 5986 | Remote management authentication |
| MSSQL | 1433 | Database service and permissions |
| SSH | 22 | Linux or Unix authentication |
| RDP | 3389 | Remote desktop authentication |

Ports are conventional defaults. Services may use custom ports.

---

## 2. Lab Environment

### 2.1 Example Network

The following is a fictional lab topology. Replace the values with those assigned to your environment.

| System | Address | Expected Services |
|---|---|---|
| Domain Controller | `<domain_controller_fqdn>` | SMB, LDAP |
| Windows Server | `<authorized_target>` | SMB, WinRM, RDP |
| Database Server | `<authorized_target>` | MSSQL |
| Linux Server | `<authorized_target>` | SSH |

A single host may expose multiple services. Multiple hosts may also share the same domain credentials.

### 2.2 Required Information

Before beginning, identify:

- Authorized target addresses.
- Authorized target ranges.
- Domain name.
- Domain controller hostname.
- Lab username.
- Lab password.
- Expected services.
- Permitted assessment activities.

### 2.3 Environment Variables

You can define frequently used values in your shell:

```bash
export TARGET="<authorized_target>"
export DC="<domain_controller_fqdn>"
export DOMAIN="<lab_domain>"
export USERNAME="<lab_username>"
export PASSWORD="<lab_password>"
```

Use these variables only in your authorized lab environment.

**Important:** Shell history, process inspection, terminal recordings, and logs may expose credentials. Avoid storing real passwords directly in scripts or command history.

For commands that support it, prefer an approved credential prompt or a protected credential source.

---

## 3. Assessment Workflow

A multi-protocol assessment should follow a consistent sequence.

```text
Scope Confirmation
       |
       v
Service Identification
       |
       v
SMB Enumeration
       |
       v
LDAP Enumeration
       |
       v
WinRM Assessment
       |
       v
MSSQL Assessment
       |
       v
SSH Assessment
       |
       v
RDP Assessment
       |
       v
Cross-Protocol Correlation
       |
       v
Final Reporting
```

### Phase 1 — Confirm Scope

Verify that the target is within the approved assessment scope.

```bash
nxc smb <authorized_target>
```

This is a basic SMB connection check, not a comprehensive port scan.

Do not assume that a host is in scope simply because it responds.

### Phase 2 — Identify Available Services

Use an approved service-discovery method to identify the services exposed by the target.

For example, with Nmap:

```bash
nmap -sV -p 22,445,389,636,1433,3389,5985,5986 <authorized_target>
```

This command checks common ports and attempts service identification.

Interpret the results carefully:

- An open port indicates that a service is accepting connections.
- A closed port indicates that the port is reachable but no service is listening.
- A filtered port may indicate firewall filtering or another network restriction.
- A service banner is an observation, not definitive proof of the software version.

NetExec should be used after identifying which protocols are relevant.

---

## 4. SMB Assessment

SMB is frequently useful for discovering Windows host information, domain context, and accessible shares.

### 4.1 Basic Connection

```bash
nxc smb <authorized_target>
```

Observe:

- Hostname.
- Operating system information, when available.
- Domain or workgroup.
- SMB signing information.
- SMB protocol behavior.
- Connection errors.

### 4.2 Authorized Authentication

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

For domain authentication:

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

For local account authentication:

```bash
nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

Use the authentication method appropriate to the account.

### 4.3 Share Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares
```

Record:

- Share names.
- Share descriptions, if available.
- Reported access permissions.
- Whether access was denied.
- Whether the share contains information relevant to the assessment.

Do not download or modify files unless the engagement explicitly authorizes that activity.

### 4.4 Interpretation

| Observation | Meaning |
|---|---|
| Authentication successful | Credentials were accepted by SMB |
| Share access: READ | The account has reported read access |
| Share access: WRITE | The account has reported write access |
| Access denied | The account could not access the tested resource |
| Signing enabled | SMB signing is enabled |
| Signing disabled | SMB signing is not enabled or required, depending on the reported field |

Do not interpret successful SMB authentication as proof of administrative access.

---

## 5. LDAP Assessment

LDAP provides access to directory information in Active Directory environments.

### 5.1 Basic LDAP Connection

```bash
nxc ldap <domain_controller_fqdn>
```

### 5.2 Domain Authentication

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 5.3 Domain Information

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --get-sid
```

The exact available enumeration options can vary between NetExec releases.

Inspect the installed version:

```bash
nxc ldap --help
```

### 5.4 User Enumeration

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --users
```

### 5.5 Group Enumeration

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups
```

### 5.6 Computer Enumeration

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --computers
```

### 5.7 Correlation Questions

Compare LDAP results with SMB observations:

- Does the SMB hostname match a computer object?
- Does the reported domain match the LDAP domain?
- Is the authenticated account present in the directory?
- Are there discrepancies between the target hostname and directory records?
- Are domain controllers identifiable from the collected information?

A mismatch should be documented and investigated rather than automatically classified as a vulnerability.

---

## 6. WinRM Assessment

WinRM is a Windows remote-management service.

Common ports:

- TCP 5985: HTTP.
- TCP 5986: HTTPS.

### 6.1 Basic Connection

```bash
nxc winrm <authorized_target>
```

### 6.2 Authorized Authentication

```bash
nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'
```

For domain authentication:

```bash
nxc winrm <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 6.3 Interpretation

Record:

- Whether the service is reachable.
- Whether authentication succeeds.
- Whether the account is permitted to use WinRM.
- Whether the connection fails due to authentication or transport errors.

Successful WinRM authentication indicates that the account can authenticate to the tested WinRM service. It does not automatically establish unrestricted administrative privileges.

### 6.4 SMB and WinRM Comparison

| SMB | WinRM | Possible Interpretation |
|---|---|---|
| Success | Success | Both services accept the tested account |
| Success | Failure | WinRM access may be restricted |
| Failure | Success | SMB and WinRM authentication policies may differ |
| Failure | Failure | Credentials, network access, or service configuration require investigation |

---

## 7. MSSQL Assessment

MSSQL assessment focuses on database connectivity, authentication, and the permissions exposed to the authorized account.

### 7.1 Basic Connection

```bash
nxc mssql <authorized_target>
```

### 7.2 Authentication

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'
```

For domain authentication:

```bash
nxc mssql <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

For local SQL authentication:

```bash
nxc mssql <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

Authentication modes must match the SQL Server configuration and the account type.

### 7.3 Database Enumeration

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database
```

### 7.4 Table Enumeration

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database <database_name>
```

Confirm the exact syntax with:

```bash
nxc mssql --help
```

### 7.5 Permission Interpretation

Record:

- Authentication result.
- SQL Server version information, if returned.
- Database enumeration results.
- Accessible database names.
- Reported server-role privileges.
- Encryption-related observations.

A `Pwn3d!` indicator in NetExec's MSSQL output is associated with SQL Server `sysadmin` membership. It should not be generalized to every protocol.

An encryption-related field is an observation about the connection or server configuration. It is not a complete TLS security assessment.

---

## 8. SSH Assessment

SSH is commonly used for remote administration of Linux and Unix systems.

### 8.1 Basic Connection

```bash
nxc ssh <authorized_target>
```

### 8.2 Authorized Authentication

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 8.3 Authentication Using an Authorized Private Key

If the lab explicitly provides a private key for this purpose, consult the installed protocol help for the supported key argument:

```bash
nxc ssh --help
```

Do not assume that every NetExec release exposes identical SSH arguments.

### 8.4 Interpretation

Record:

- SSH service availability.
- Authentication result.
- Server identification information, when available.
- Account context.
- Any explicit permission information returned by the tool.

Successful SSH authentication confirms access to the SSH service with the tested credentials. It does not prove that the account has root privileges.

---

## 9. RDP Assessment

RDP provides remote desktop access to Windows systems.

### 9.1 Basic Connection

```bash
nxc rdp <authorized_target>
```

### 9.2 Authorized Authentication

```bash
nxc rdp <authorized_target> -u <lab_username> -p '<lab_password>'
```

For domain authentication:

```bash
nxc rdp <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 9.3 Interpretation

Record:

- Whether the RDP service is reachable.
- Whether authentication succeeds.
- Whether the account is permitted to log on through RDP.
- Whether connection errors indicate transport, authentication, or policy restrictions.

A successful RDP authentication test is not necessarily proof of local administrator membership.

Check the installed version's protocol help:

```bash
nxc rdp --help
```

Do not assume that RDP supports the same modules or options as SMB or LDAP.

---

## 10. Cross-Protocol Correlation

The most important part of a multi-protocol assessment is correlating observations.

A successful authentication on one protocol does not guarantee success on another.

### 10.1 Credential Validation Matrix

Create a table for the tested account:

| Protocol | Target | Authentication | Notes |
|---|---|---|---|
| SMB | `<authorized_target>` | Not tested | |
| LDAP | `<domain_controller_fqdn>` | Not tested | |
| WinRM | `<authorized_target>` | Not tested | |
| MSSQL | `<authorized_target>` | Not tested | |
| SSH | `<authorized_target>` | Not tested | |
| RDP | `<authorized_target>` | Not tested | |

Use only the following status values:

- `SUCCESS`
- `FAILED`
- `NOT TESTED`
- `NOT AVAILABLE`
- `INCONCLUSIVE`

Do not classify a service as vulnerable solely because authentication succeeded.

### 10.2 Host and Domain Correlation

Compare these fields:

| Field | SMB | LDAP | Other Protocols |
|---|---|---|---|
| Hostname | Reported hostname | Computer object | Service-specific hostname |
| Domain | Domain/workgroup | Directory domain | Authentication domain |
| Account | Authenticated account | Directory identity | Authenticated account |
| Access | Share permissions | Directory access | Service-specific permissions |

### 10.3 Example Findings

The following are fictional examples of how to interpret observations.

**Finding A — SMB Authentication Succeeds, WinRM Fails**

Possible explanations:

- The account is permitted to authenticate through SMB but is not authorized for WinRM.
- WinRM is disabled or inaccessible.
- A firewall or network policy blocks the connection.
- The account is subject to a remote-management restriction.

Further verification is required before assigning a security severity.

**Finding B — LDAP Authentication Succeeds, MSSQL Fails**

Possible explanations:

- The account is valid in Active Directory but is not mapped to a SQL Server login.
- SQL Server is configured for a different authentication mode.
- The SQL Server is unreachable.
- A network or service configuration prevents authentication.

**Finding C — SSH Authentication Succeeds**

This confirms access to the tested SSH service. Additional authorized verification is needed to determine the account's effective permissions.

---

## 11. Consolidated Assessment Commands

This section provides a compact command reference for the complete workflow.

### SMB

```bash
nxc smb <authorized_target>
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares
```

### LDAP

```bash
nxc ldap <domain_controller_fqdn>
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --users
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups
```

### WinRM

```bash
nxc winrm <authorized_target>
nxc winrm <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### MSSQL

```bash
nxc mssql <authorized_target>
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database
```

### SSH

```bash
nxc ssh <authorized_target>
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

### RDP

```bash
nxc rdp <authorized_target>
nxc rdp <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### Help and Version Verification

```bash
nxc --version

nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

---

## 12. Troubleshooting

### 12.1 Connection Timeout

**Symptoms:**

- Connection timeout.
- No response from the service.
- Connection cannot be established.

**Possible causes:**

- Incorrect target address.
- Firewall filtering.
- Routing problems.
- Service unavailable.
- Incorrect port.

**Recommended checks:**

```bash
ping <authorized_target>
```

```bash
nmap -sV -p <service_port> <authorized_target>
```

Note that ICMP may be blocked even when the service itself is reachable.

### 12.2 Authentication Failure

**Symptoms:**

- Login failed.
- Access denied.
- Authentication rejected.

**Possible causes:**

- Incorrect username or password.
- Incorrect domain.
- Local account used where domain authentication is expected.
- Account restrictions.
- Protocol-specific authentication policy.

**Recommended checks:**

1. Confirm the authorized account details.
2. Confirm the correct authentication context.
3. Check the protocol-specific help.
4. Review server-side authentication logs where authorized.
5. Avoid repeated authentication attempts that could trigger account lockout.

### 12.3 SMB Works but LDAP Fails

Possible causes include:

- LDAP service unavailable.
- Incorrect domain controller.
- LDAP firewall restrictions.
- TLS or certificate configuration.
- Different authentication requirements.

Do not conclude that the account is invalid based on one failed protocol.

### 12.4 MSSQL Connection Failure

Check:

- SQL Server service availability.
- TCP port configuration.
- Firewall rules.
- Authentication mode.
- SQL Server login permissions.
- Whether the target uses a custom SQL Server port.

### 12.5 SSH Authentication Failure

Check:

- Whether password authentication is enabled.
- Whether the account is permitted to use SSH.
- Whether the server requires a private key.
- Whether the server uses a non-default port.
- Whether account restrictions apply.

### 12.6 RDP Authentication Failure

Check:

- RDP service availability.
- Network reachability.
- Account logon permissions.
- Domain or local authentication context.
- Remote Desktop policy restrictions.

---

## 13. Operational Security and Assessment Discipline

Multi-protocol assessment can generate a significant number of authentication and connection events.

Follow these practices:

- Test only explicitly authorized systems.
- Use designated lab credentials.
- Avoid password spraying and credential guessing.
- Avoid unnecessary repeated authentication attempts.
- Keep a record of the exact targets and services tested.
- Protect command output and assessment logs.
- Do not expose credentials in reports.
- Do not access, copy, or modify data outside the approved scope.
- Separate confirmed findings from hypotheses.
- Record timestamps and relevant tool versions.

### 13.1 Evidence Collection

For every important observation, record:

| Evidence Field | Description |
|---|---|
| Finding ID | Unique reference |
| Timestamp | Date and time |
| Target | Tested hostname or address |
| Protocol | SMB, LDAP, WinRM, MSSQL, SSH, or RDP |
| Command | Exact command with secrets redacted |
| Result | Tool output summary |
| Interpretation | What the result demonstrates |
| Limitation | What the result does not demonstrate |

### 13.2 Protecting Credentials

Avoid writing passwords directly into reusable automation scripts.

Do not include the following in shared reports:

- Plaintext passwords.
- Private keys.
- Access tokens.
- Session cookies.
- Sensitive database contents.

---

## 14. Practical Exercises

### Exercise 1 — Service Inventory

Identify the services exposed by an authorized lab target.

Tasks:

1. Confirm that the target is in scope.
2. Identify common protocol ports.
3. Record the services discovered.
4. Compare discovered services with the expected lab topology.

**Expected output:** A service inventory table.

### Exercise 2 — SMB and LDAP Comparison

Perform authorized SMB and LDAP enumeration.

Tasks:

1. Retrieve SMB host information.
2. Retrieve LDAP domain information.
3. Enumerate directory users and groups.
4. Compare the hostname and domain information.
5. Document any discrepancies.

**Expected output:** A domain and host correlation report.

### Exercise 3 — Windows Remote Access Comparison

Test SMB, WinRM, and RDP using the designated lab account.

Tasks:

1. Test SMB authentication.
2. Test WinRM authentication.
3. Test RDP authentication.
4. Record each result.
5. Explain why the results may differ.

**Expected output:** A Windows access matrix.

### Exercise 4 — Database Access Assessment

Test the designated MSSQL server.

Tasks:

1. Confirm service availability.
2. Perform authorized authentication.
3. Enumerate databases using supported options.
4. Record the permissions reported by NetExec.
5. Document encryption-related observations.

**Expected output:** An MSSQL assessment summary.

### Exercise 5 — Linux Service Assessment

Assess an authorized SSH endpoint.

Tasks:

1. Confirm SSH availability.
2. Test the designated credentials.
3. Record the authentication result.
4. Document any account-context information returned.

**Expected output:** An SSH assessment summary.

### Exercise 6 — Final Correlation

Combine all previous results.

Tasks:

1. Create a protocol authentication matrix.
2. Compare host and domain information.
3. Identify inaccessible services.
4. Separate confirmed observations from assumptions.
5. Write a short executive summary.

**Expected output:** A consolidated multi-protocol assessment report.

---

## 15. Assessment Report Template

Use this template to document your results.

```markdown
# Multi-Protocol Assessment Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Authorized Scope:
- NetExec Version:

## 2. Environment Overview

- Domain:
- Domain Controller:
- Windows Hosts:
- Linux Hosts:
- Database Servers:

## 3. Service Inventory

| Target | Port | Protocol | Service Status |
|---|---:|---|---|
| | | | |

## 4. Authentication Results

| Target | Protocol | Account | Result |
|---|---|---|---|
| | | | |

## 5. Enumeration Results

### SMB
- Host information:
- Shares:
- Access observations:

### LDAP
- Domain information:
- Users:
- Groups:
- Computer objects:

### WinRM
- Availability:
- Authentication:
- Access observations:

### MSSQL
- Server information:
- Databases:
- Permissions:
- Encryption observations:

### SSH
- Availability:
- Authentication:
- Account observations:

### RDP
- Availability:
- Authentication:
- Access observations:

## 6. Cross-Protocol Correlation

- Hostname consistency:
- Domain consistency:
- Authentication differences:
- Service configuration differences:

## 7. Findings

| ID | Finding | Evidence | Severity | Status |
|---|---|---|---|---|
| F-01 | | | | |

## 8. Limitations

- Services not tested:
- Inaccessible targets:
- Missing evidence:
- Scope restrictions:

## 9. Recommendations

- 
- 
- 

## 10. Conclusion
```

Never include plaintext credentials in the report.

---

## 16. Knowledge Check

Answer the following questions before completing the lab.

1. Why should SMB, LDAP, and WinRM authentication results be evaluated separately?
2. Does successful SMB authentication prove that an account has administrative privileges?
3. What information can LDAP provide in an Active Directory environment?
4. What is the difference between WinRM and RDP?
5. Why might an account authenticate through LDAP but fail against MSSQL?
6. What does a successful SSH authentication test establish?
7. Why should a service-discovery result be correlated with NetExec output?
8. What does an MSSQL `Pwn3d!` indicator represent?
9. Why is an encryption-related observation not equivalent to a complete TLS security assessment?
10. What information should be excluded from a shared assessment report?

### Suggested Answers

1. Each protocol has its own authentication and authorization mechanisms.
2. No. Authentication and administrative authorization are different concepts.
3. Directory users, groups, computers, domain information, and other directory attributes.
4. WinRM is a remote-management protocol; RDP provides remote desktop access.
5. SQL Server may use different authentication configuration or permissions.
6. That the tested credentials were accepted by the SSH service.
7. To connect service availability with protocol-specific authentication and enumeration evidence.
8. It indicates SQL Server `sysadmin` membership in the relevant NetExec MSSQL check.
9. A single field does not establish the complete TLS configuration, certificate validity, or cryptographic posture.
10. Plaintext passwords, private keys, tokens, session cookies, and sensitive data.

---

## 17. Completion Checklist

- [ ] Confirmed the authorized assessment scope.
- [ ] Identified relevant services.
- [ ] Performed SMB assessment.
- [ ] Performed LDAP assessment.
- [ ] Performed WinRM assessment.
- [ ] Performed MSSQL assessment.
- [ ] Performed SSH assessment.
- [ ] Performed RDP assessment.
- [ ] Recorded authentication results.
- [ ] Compared host and domain information.
- [ ] Documented service-specific limitations.
- [ ] Protected credentials and sensitive output.
- [ ] Prepared the consolidated report.
- [ ] Completed the knowledge check.

---

## 18. Quick Reference

| Goal | Command |
|---|---|
| SMB connection | `nxc smb <authorized_target>` |
| SMB shares | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares` |
| LDAP users | `nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --users` |
| LDAP groups | `nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --groups` |
| WinRM connection | `nxc winrm <authorized_target>` |
| MSSQL connection | `nxc mssql <authorized_target>` |
| MSSQL databases | `nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database` |
| SSH connection | `nxc ssh <authorized_target>` |
| RDP connection | `nxc rdp <authorized_target>` |
| Protocol help | `nxc <protocol> --help` |
| NetExec version | `nxc --version` |

---

## 19. References

- NetExec Documentation: https://www.netexec.wiki/
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- NetExec SMB Documentation: https://www.netexec.wiki/smb-protocol
- NetExec LDAP Documentation: https://www.netexec.wiki/ldap-protocol
- NetExec WinRM Documentation: https://www.netexec.wiki/winrm-protocol
- NetExec MSSQL Documentation: https://www.netexec.wiki/mssql-protocol
- NetExec SSH Documentation: https://www.netexec.wiki/ssh-protocol
- NetExec RDP Documentation: https://www.netexec.wiki/rdp-protocol
- Nmap Reference Guide: https://nmap.org/book/man.html

Always verify protocol-specific syntax against the installed NetExec version.

---

**Lab 24 Complete — Multi-Protocol Assessment**

You have completed a multi-protocol assessment workflow, correlated authentication and enumeration results, and prepared a consolidated report.

The next lab moves from individual protocol assessment to a complete network assessment workflow.