# Lab 30 — Final CTF Lab

## 1. Lab Overview

This is the final practical exercise in the CTF and Hack The Box section.

You will conduct a structured network assessment against an authorized CTF environment using Nmap and NetExec. The objective is to combine the skills developed throughout the academy into a single, repeatable workflow.

The lab focuses on:

- Network discovery and service identification.
- Protocol selection and target validation.
- SMB, LDAP, WinRM, SSH, MSSQL, and RDP enumeration.
- Authorized credential validation.
- Cross-protocol result correlation.
- Evidence collection.
- Assessment reporting.
- Operational discipline and scope control.

> **Authorization requirement:** Perform this lab only against a local lab, an explicitly authorized CTF target, or a platform-provided machine assigned to your account. Do not scan unrelated infrastructure or reuse discovered credentials outside the authorized scope.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Build an assessment plan from a defined target scope.
2. Identify exposed services using network discovery tools.
3. Select the appropriate NetExec protocol.
4. Perform structured enumeration without unnecessary requests.
5. Interpret authentication and permission results.
6. Correlate findings across multiple services.
7. Record evidence in a consistent format.
8. Produce a concise technical assessment report.

---

## 3. Lab Environment

### 3.1 Requirements

| Component | Requirement |
|---|---|
| Operating system | Linux or Windows with a supported environment |
| NetExec | Installed and operational |
| Nmap | Installed |
| Network | Authorized isolated lab or CTF VPN |
| Target | Assigned CTF machine |
| Credentials | Only credentials explicitly provided or authorized for the lab |
| Documentation | Text editor or Markdown editor |

### 3.2 Verify the Tools

```bash
nxc --version
nxc --help
nmap --version
```

Inspect protocol-specific options:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

NetExec options and available modules can differ between releases. Treat the installed help output as the authoritative reference for your environment.

### 3.3 Define the Lab Scope

Use the following placeholders throughout the exercise:

```text
Target:              <authorized_target>
Target range:        <authorized_target_range>
Hostname:            <authorized_hostname>
Domain:              <lab_domain>
Domain Controller:   <domain_controller_fqdn>
Username:            <lab_username>
Password:            <lab_password>
```

Record the scope before running any commands.

| Scope item | Value |
|---|---|
| Assigned target | `<authorized_target>` |
| Authorized range | `<authorized_target_range>` |
| Assessment start | `<date_time>` |
| Assessment end | `<date_time>` |
| Permitted protocols | `<protocols>` |
| Restrictions | `<lab_restrictions>` |

---

## 4. Phase 1 — Initial Network Discovery

### 4.1 Identify Reachable Services

Start with a limited TCP port scan:

```bash
nmap -sV -sC -oN nmap-initial.txt <authorized_target>
```

For a target range explicitly included in the lab scope:

```bash
nmap -sV -oN nmap-range.txt <authorized_target_range>
```

The purpose of this phase is to identify reachable services and determine which protocol-specific enumeration steps are relevant.

### 4.2 Common Service Reference

| Port | Service | NetExec protocol |
|---:|---|---|
| 22 | SSH | `ssh` |
| 80 | HTTP | Not directly covered by NetExec protocol commands |
| 135 | MSRPC | Not a direct NetExec protocol selection |
| 139 | NetBIOS/SMB | `smb` |
| 445 | SMB | `smb` |
| 1433 | Microsoft SQL Server | `mssql` |
| 389 | LDAP | `ldap` |
| 636 | LDAPS | `ldap` |
| 5985 | WinRM HTTP | `winrm` |
| 5986 | WinRM HTTPS | `winrm` |
| 3389 | RDP | `rdp` |

A port being open does not automatically prove that the corresponding service is correctly configured or accessible.

### 4.3 Build a Service Inventory

Create a table from the Nmap results:

| Port | Service | Version | Status | Next action |
|---:|---|---|---|---|
| 22 | SSH | `<version>` | Open | SSH assessment |
| 445 | SMB | `<version>` | Open | SMB enumeration |
| 389 | LDAP | `<version>` | Open | LDAP enumeration |
| 5985 | WinRM | `<version>` | Open | WinRM validation |
| 1433 | MSSQL | `<version>` | Open | Database assessment |

Only include services actually observed during the scan.

---

## 5. Phase 2 — NetExec Service Validation

Use the service inventory to select relevant NetExec protocols.

### 5.1 SMB Validation

```bash
nxc smb <authorized_target>
```

Observe:

- Hostname.
- Operating system information, when available.
- SMB signing information.
- SMB dialect or protocol information, when displayed.
- Domain or workgroup information.
- Authentication status.

### 5.2 LDAP Validation

```bash
nxc ldap <authorized_target>
```

If the LDAP service requires a specific domain controller or domain context, use the information discovered during the initial assessment.

### 5.3 SSH Validation

```bash
nxc ssh <authorized_target>
```

Check whether the SSH service is reachable and whether the protocol handshake succeeds.

### 5.4 WinRM Validation

```bash
nxc winrm <authorized_target>
```

Check whether the service is reachable and whether the response provides useful host information.

### 5.5 MSSQL Validation

```bash
nxc mssql <authorized_target>
```

Record whether the database service is reachable and whether the server provides identifying information.

### 5.6 RDP Validation

```bash
nxc rdp <authorized_target>
```

Record the service response and any available host information.

**Important:** A successful protocol connection is not equivalent to successful authentication. Keep these observations separate in your notes.

---

## 6. Phase 3 — SMB Enumeration

SMB is commonly used to expose Windows host information, shared resources, and domain-related metadata.

### 6.1 Basic SMB Enumeration

```bash
nxc smb <authorized_target>
```

Record:

- Hostname.
- Domain or workgroup.
- Operating system information.
- SMB signing status.
- Authentication requirements.

### 6.2 Share Enumeration

When anonymous or guest enumeration is permitted by the lab:

```bash
nxc smb <authorized_target> -u '' -p ''
```

With an explicitly provided lab account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares
```

Record the following:

| Share | Access level | Notes |
|---|---|---|
| `<share_name>` | Read | `<observation>` |
| `<share_name>` | Read/Write | `<observation>` |
| `<share_name>` | Denied | `<observation>` |

Do not assume that a share is accessible merely because it appears in the enumeration output.

### 6.3 SMB User and Group Enumeration

Use only enumeration options supported by the installed version:

```bash
nxc smb --help
```

If the relevant options are available, use them with the authorized lab account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --groups
```

Record the source of each discovered account or group. Distinguish between enumerated identities and identities whose credentials have been validated.

---

## 7. Phase 4 — Active Directory Enumeration

Perform this phase only when the target is part of an authorized Active Directory lab.

### 7.1 Identify the Domain

Use the domain information discovered from SMB or LDAP.

Record:

```text
Domain: <lab_domain>
Domain Controller: <domain_controller_fqdn>
Target: <authorized_target>
```

### 7.2 LDAP Connection

```bash
nxc ldap <authorized_target>
```

### 7.3 Enumerate Domain Users

Check the installed LDAP help for the relevant options:

```bash
nxc ldap --help
```

When supported:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

### 7.4 Enumerate Domain Groups

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups
```

### 7.5 Enumerate Domain Computers

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --computers
```

### 7.6 Record Domain Findings

| Finding | Value |
|---|---|
| Domain name | `<lab_domain>` |
| Domain controller | `<domain_controller_fqdn>` |
| User count observed | `<count>` |
| Group count observed | `<count>` |
| Computer count observed | `<count>` |
| Enumeration account | `<lab_username>` |

Do not interpret the number of returned objects as a complete inventory unless the enumeration method and account permissions support that conclusion.

---

## 8. Phase 5 — Authentication Validation

This phase uses only credentials supplied by the lab or otherwise explicitly authorized for testing.

### 8.1 SMB Authentication

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 8.2 LDAP Authentication

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 8.3 WinRM Authentication

```bash
nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 8.4 SSH Authentication

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 8.5 MSSQL Authentication

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'
```

Use `-d <lab_domain>` when the environment requires explicit domain context. For local SQL authentication, consult the installed MSSQL help and use `--local-auth` only when appropriate.

### 8.6 Authentication Result Interpretation

| Result | Meaning | Recommended action |
|---|---|---|
| Authentication successful | The supplied credential was accepted | Record the protocol and account |
| Authentication failed | The supplied credential was rejected | Verify the account context and lab instructions |
| Connection refused | The service rejected or did not accept the connection | Recheck service availability |
| Timeout | No response was received within the allowed period | Check connectivity and lab VPN |
| Access denied | Authentication may have succeeded, but the requested operation was not permitted | Record the permission boundary |
| Protocol error | The client could not complete the expected exchange | Check service compatibility and configuration |

Never treat a successful login as proof of administrator privileges.

---

## 9. Phase 6 — Protocol-Specific Assessment

Only assess protocols that were discovered and are within scope.

### 9.1 WinRM

Use the authorized account to validate access:

```bash
nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'
```

Record:

- Authentication result.
- Host information.
- Whether the account has an authorized remote-management capability.
- Any access-denied responses.

### 9.2 SSH

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

Record:

- SSH service identification.
- Authentication result.
- Account context.
- Any host or platform information returned.

### 9.3 MSSQL

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'
```

If the installed version supports database enumeration, inspect its help before using database-related options.

Record:

- SQL Server identification.
- Authentication result.
- Database access level.
- Whether the account has the SQL Server `sysadmin` role, if the tool explicitly reports this.

Do not infer SQL Server administrative privileges from successful authentication alone.

### 9.4 RDP

```bash
nxc rdp <authorized_target> -u <lab_username> -p '<lab_password>'
```

Record the authentication result and any reported remote access capability.

A `Pwn3d!` result in an RDP context should not be interpreted as proof of local administrator membership. Interpret it according to the installed version's implementation and documentation.

---

## 10. Phase 7 — Module Discovery

NetExec modules provide additional protocol-specific functionality.

### 10.1 List Available Modules

```bash
nxc smb -L
nxc ldap -L
nxc winrm -L
nxc mssql -L
nxc ssh -L
nxc rdp -L
```

Module availability depends on the installed version and protocol implementation.

### 10.2 Inspect Module Options

```bash
nxc smb -M <module_name> --options
```

### 10.3 Execute an Authorized Module

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -M <module_name>
```

When module-specific options are required:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -M <module_name> -o KEY=value
```

Before executing a module:

1. Confirm the target is within scope.
2. Read the module description.
3. Inspect its options.
4. Understand its expected network impact.
5. Confirm that the operation is permitted.
6. Record its output.

Do not assume that a module available for one protocol is available for another.

---

## 11. Phase 8 — Cross-Protocol Correlation

The purpose of this phase is to combine findings rather than treating each protocol independently.

### 11.1 Correlation Table

| Observation | Source | Related finding |
|---|---|---|
| Hostname | SMB | Compare with LDAP computer records |
| Domain name | SMB / LDAP | Establish domain context |
| User identity | SMB / LDAP | Compare account names |
| Authentication success | Protocol-specific test | Record accepted protocol |
| Share permissions | SMB | Record accessible resources |
| SQL permissions | MSSQL | Record database access |
| Remote management access | WinRM | Record management capability |
| Remote desktop access | RDP | Record interactive access capability |
| Linux account access | SSH | Record account and host context |

### 11.2 Build an Evidence Matrix

| ID | Host | Protocol | Observation | Evidence file |
|---|---|---|---|---|
| F-001 | `<authorized_target>` | SMB | `<finding>` | `evidence/smb.txt` |
| F-002 | `<authorized_target>` | LDAP | `<finding>` | `evidence/ldap.txt` |
| F-003 | `<authorized_target>` | WinRM | `<finding>` | `evidence/winrm.txt` |
| F-004 | `<authorized_target>` | MSSQL | `<finding>` | `evidence/mssql.txt` |
| F-005 | `<authorized_target>` | SSH | `<finding>` | `evidence/ssh.txt` |
| F-006 | `<authorized_target>` | RDP | `<finding>` | `evidence/rdp.txt` |

Use only findings actually observed during the lab.

### 11.3 Avoid Unsupported Conclusions

For every finding, ask:

- What did the tool actually report?
- Which protocol produced the result?
- Was authentication successful?
- Was the requested operation permitted?
- Is the conclusion supported by evidence?
- Could the result have another explanation?

For example:

**Observation:** An account authenticated successfully over SMB.

**Supported conclusion:** The supplied credentials were accepted by the SMB service.

**Unsupported conclusion:** The account is a domain administrator.

The second statement requires separate evidence.

---

## 12. Phase 9 — Evidence Collection

A structured evidence directory makes the assessment reproducible.

### 12.1 Suggested Directory Layout

```text
final-ctf-assessment/
├── README.md
├── scope.md
├── notes.md
├── nmap/
│   ├── initial-scan.txt
│   └── service-inventory.txt
├── evidence/
│   ├── smb.txt
│   ├── ldap.txt
│   ├── winrm.txt
│   ├── mssql.txt
│   ├── ssh.txt
│   └── rdp.txt
└── report/
    └── final-report.md
```

### 12.2 Save Command Output

For example:

```bash
nxc smb <authorized_target> --shares -u <lab_username> -p '<lab_password>' | tee evidence/smb.txt
```

Use only options supported by the installed command.

Be aware that shell history, terminal logs, and output files may contain sensitive information. Do not place real passwords in scripts or shared evidence. Use lab-only credentials and handle secrets according to the environment's instructions.

### 12.3 Evidence Metadata

Each evidence item should contain:

```text
Evidence ID:
Timestamp:
Target:
Protocol:
Command:
Observed result:
Interpretation:
Limitations:
```

A screenshot or command output is useful only when its origin and context are clear.

---

## 13. Phase 10 — Troubleshooting

| Problem | Possible cause | Recommended check |
|---|---|---|
| Target is unreachable | VPN or routing issue | Verify lab connectivity |
| Nmap reports filtered ports | Firewall filtering | Record the filtering result |
| SMB connection fails | SMB unavailable or blocked | Recheck port 445 |
| LDAP connection fails | LDAP unavailable or blocked | Recheck ports 389 and 636 |
| Authentication fails | Incorrect credentials or account context | Verify the supplied lab credentials |
| WinRM authentication fails | Service configuration or authorization | Review lab configuration |
| SSH authentication fails | Account or authentication method mismatch | Inspect SSH service configuration |
| MSSQL connection fails | SQL service unavailable or connection requirements | Check port 1433 and protocol help |
| RDP authentication fails | RDP restrictions or account permissions | Review the lab's RDP configuration |
| Module is not found | Module unavailable in this version | Run `nxc <protocol> -L` |
| Module option is rejected | Incorrect or unsupported option | Inspect `--options` |
| Output is incomplete | Permission or enumeration limitation | Record the limitation |

### 13.1 Diagnostic Checklist

```text
[ ] Target address verified
[ ] Lab VPN connected
[ ] Target within authorized scope
[ ] Relevant service reachable
[ ] Correct NetExec protocol selected
[ ] Installed command syntax checked
[ ] Account context verified
[ ] Operation permitted by lab scope
[ ] Output captured
```

---

## 14. Phase 11 — Final Assessment Report

A professional assessment report should distinguish observed facts, interpretations, and recommendations.

### 14.1 Executive Summary

```text
Assessment Name: Final CTF Lab
Target: <authorized_target>
Assessment Period: <start_time> - <end_time>
Assessed Protocols: <protocol_list>

Summary:
<Brief description of the assessment and its main findings.>
```

### 14.2 Scope and Methodology

Document:

- Authorized target and network range.
- Assessment window.
- Permitted protocols.
- Tools and versions.
- Enumeration methods.
- Explicitly excluded activities.

### 14.3 Findings

| Finding ID | Title | Severity | Protocol | Evidence |
|---|---|---|---|---|
| F-001 | `<finding_title>` | `<severity>` | SMB | `smb.txt` |
| F-002 | `<finding_title>` | `<severity>` | LDAP | `ldap.txt` |
| F-003 | `<finding_title>` | `<severity>` | WinRM | `winrm.txt` |

Use severity levels only when supported by the evidence and assessment criteria. Do not assign a high severity simply because a service is exposed.

### 14.4 Finding Template

```markdown
## F-001 — <Finding Title>

**Severity:** <Informational/Low/Medium/High/Critical>
**Affected Host:** <authorized_target>
**Protocol:** <protocol>

### Observation
<What was observed?>

### Evidence
<Command output or evidence reference>

### Impact
<What is the realistic security impact?>

### Recommendation
<What should be changed or reviewed?>

### Limitations
<What could not be verified?>
```

### 14.5 Final Summary

```text
Targets assessed:
Services identified:
Protocols enumerated:
Authentication tests:
Successful authentications:
Permission boundaries identified:
Evidence files collected:
Unresolved questions:
```

Do not include passwords or other secrets in the final report.

---

## 15. Practical Exercises

Complete the following exercises using the authorized lab target.

### Exercise 1 — Service Discovery

- Run an initial Nmap scan.
- Identify all relevant open ports.
- Create a service inventory.
- Select the corresponding NetExec protocols.

**Expected output:** A documented service inventory.

### Exercise 2 — SMB Assessment

- Identify the SMB host.
- Record domain and hostname information.
- Enumerate shares using permitted access.
- Document permission boundaries.

**Expected output:** An SMB evidence file and findings table.

### Exercise 3 — Active Directory Assessment

- Confirm whether the target belongs to a domain.
- Perform authorized LDAP enumeration.
- Record users, groups, and computers when available.
- Correlate the results with SMB information.

**Expected output:** A domain enumeration summary.

### Exercise 4 — Protocol Validation

- Test the protocols discovered during the initial scan.
- Use only authorized credentials.
- Separate connection status from authentication status.
- Document successful and unsuccessful tests.

**Expected output:** A protocol validation matrix.

### Exercise 5 — Module Exploration

- List available modules.
- Select a non-destructive module permitted by the lab.
- Inspect its options.
- Execute it only after understanding its behavior.

**Expected output:** A module execution record.

### Exercise 6 — Final Reporting

- Consolidate all evidence.
- Identify supported findings.
- Document limitations.
- Write an executive summary.
- Produce the final Markdown report.

**Expected output:** `final-report.md`.

---

## 16. Knowledge Check

Answer these questions before marking the lab complete.

1. What is the purpose of the initial Nmap scan?
2. Why should the service inventory be created before protocol enumeration?
3. What is the difference between a successful connection and successful authentication?
4. Does successful SMB authentication prove that an account is a domain administrator?
5. Why should SMB and LDAP findings be correlated?
6. What is the purpose of `nxc <protocol> -L`?
7. What is the purpose of `--options` when inspecting a module?
8. Why should module behavior be reviewed before execution?
9. Why is evidence metadata important?
10. What should a report contain when a result cannot be verified?
11. Why should passwords be excluded from assessment reports?
12. What is the difference between an observation and an interpretation?

### Suggested Answers

1. To identify reachable ports and services.
2. To select relevant protocols and avoid unnecessary requests.
3. A connection establishes communication; authentication verifies an identity.
4. No. Privilege must be established independently.
5. To identify relationships and inconsistencies between service results.
6. To list available modules for the selected protocol.
7. To inspect module-specific configuration options.
8. To understand its behavior, requirements, and potential impact.
9. To make findings traceable and reproducible.
10. It should explicitly document the limitation and avoid unsupported conclusions.
11. To prevent unnecessary disclosure of sensitive information.
12. An observation is what the evidence shows; an interpretation explains its meaning.

---

## 17. Final Completion Checklist

### Environment

- [ ] NetExec installed and verified.
- [ ] Nmap installed and verified.
- [ ] Authorized lab environment available.
- [ ] Target scope documented.

### Discovery

- [ ] Initial scan completed.
- [ ] Service inventory created.
- [ ] Relevant protocols identified.

### Enumeration

- [ ] SMB assessment completed where applicable.
- [ ] LDAP assessment completed where applicable.
- [ ] WinRM assessment completed where applicable.
- [ ] SSH assessment completed where applicable.
- [ ] MSSQL assessment completed where applicable.
- [ ] RDP assessment completed where applicable.

### Analysis

- [ ] Authentication results interpreted correctly.
- [ ] Permission boundaries documented.
- [ ] Cross-protocol findings correlated.
- [ ] Unsupported conclusions removed.

### Reporting

- [ ] Evidence collected.
- [ ] Findings documented.
- [ ] Limitations recorded.
- [ ] Recommendations included.
- [ ] Final report completed.
- [ ] Secrets excluded from report.

---

## 18. Final Quick Reference

| Task | Command |
|---|---|
| Check version | `nxc --version` |
| Show general help | `nxc --help` |
| SMB validation | `nxc smb <authorized_target>` |
| SMB share enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares` |
| LDAP validation | `nxc ldap <authorized_target>` |
| LDAP user enumeration | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users` |
| LDAP group enumeration | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups` |
| WinRM validation | `nxc winrm <authorized_target>` |
| SSH validation | `nxc ssh <authorized_target>` |
| MSSQL validation | `nxc mssql <authorized_target>` |
| RDP validation | `nxc rdp <authorized_target>` |
| List modules | `nxc <protocol> -L` |
| Inspect module options | `nxc <protocol> -M <module_name> --options` |
| Inspect protocol help | `nxc <protocol> --help` |

---

## 19. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Hack The Box](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

## 20. Lab Completion

You have completed the final CTF lab when you can independently:

- Identify services within an authorized scope.
- Select appropriate NetExec protocols.
- Perform structured enumeration.
- Validate authorized credentials.
- Interpret results without overstating privileges.
- Correlate findings across protocols.
- Collect reproducible evidence.
- Produce a professional assessment report.

**Final objective:** Demonstrate a complete, evidence-driven NetExec assessment workflow while maintaining authorization, scope discipline, and operational safety.

This concludes the CTF and Hack The Box lab section.