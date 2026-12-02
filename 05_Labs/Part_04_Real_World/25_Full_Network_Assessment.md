# Lab 25 — Full Network Assessment

## 1. Lab Overview

This lab brings together the techniques covered throughout the Real-World Assessment section.

You will perform a structured network assessment using NetExec and supporting network tools. The objective is to move beyond individual service checks and develop a consolidated understanding of an authorized environment.

The assessment follows a controlled workflow:

1. Define the assessment scope.
2. Identify reachable hosts.
3. Discover exposed services.
4. Perform protocol-specific enumeration.
5. Validate authorized credentials.
6. Review access permissions.
7. Correlate observations.
8. Document findings.
9. Produce a final assessment report.

**Scope:** Only systems, accounts, and activities explicitly authorized for this lab.

### Learning Objectives

By completing this lab, you will be able to:

- Plan a network assessment.
- Organize targets into an inventory.
- Identify network services.
- Use NetExec across multiple protocols.
- Separate authentication from authorization.
- Correlate findings across hosts and services.
- Maintain evidence and assessment records.
- Prioritize confirmed security findings.
- Prepare a professional network assessment report.

### Tools

| Tool | Purpose |
|---|---|
| NetExec | Protocol enumeration and authorized authentication testing |
| Nmap | Host and service discovery |
| Ping | Basic connectivity checks |
| DNS utilities | Name resolution |
| nxcdb | NetExec database and workspace management |
| Text editor | Assessment notes and reporting |

---

## 2. Assessment Scenario

You are performing an authorized internal network assessment for a fictional organization.

The organization has the following infrastructure:

| Asset | Example Name | Expected Role |
|---|---|---|
| Domain Controller | `DC01` | Active Directory |
| Windows Server | `WIN-SRV01` | Windows infrastructure |
| Database Server | `SQL01` | Microsoft SQL Server |
| Linux Server | `LINUX01` | Linux infrastructure |
| Workstation | `CLIENT01` | Domain workstation |

The actual addresses and services must be provided by your lab environment.

### Example Target Inventory

| Asset | Target | Expected Protocols |
|---|---|---|
| Domain Controller | `<authorized_target>` | SMB, LDAP |
| Windows Server | `<authorized_target>` | SMB, WinRM, RDP |
| Database Server | `<authorized_target>` | MSSQL |
| Linux Server | `<authorized_target>` | SSH |
| Workstation | `<authorized_target>` | SMB, RDP |

Do not assume that every expected service is available. Verify the actual environment.

---

## 3. Phase 1 — Define the Scope

Before sending network requests, establish exactly what you are permitted to assess.

### 3.1 Scope Definition

Record:

- Authorized IP addresses.
- Authorized network ranges.
- Excluded systems.
- Approved protocols.
- Approved authentication accounts.
- Permitted enumeration activities.
- Testing schedule.
- Reporting requirements.
- Emergency contact or stop-work procedure.

### 3.2 Scope Variables

For an individual target:

```bash
export TARGET="<authorized_target>"
```

For an authorized network range:

```bash
export TARGET_RANGE="<authorized_target_range>"
```

For domain information:

```bash
export DOMAIN="<lab_domain>"
export DC="<domain_controller_fqdn>"
```

For the designated lab account:

```bash
export USERNAME="<lab_username>"
```

Avoid placing real passwords in shell variables or reusable scripts. Use an approved protected credential mechanism or an interactive prompt where supported.

### 3.3 Scope Checklist

- [ ] Target addresses confirmed.
- [ ] Network range confirmed.
- [ ] Excluded systems identified.
- [ ] Credentials approved.
- [ ] Testing activities approved.
- [ ] Assessment time window confirmed.
- [ ] Stop-work procedure understood.

---

## 4. Phase 2 — Prepare the Assessment Environment

### 4.1 Verify NetExec

```bash
nxc --version
```

Display general help:

```bash
nxc --help
```

Check the installed protocol support:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

Not all protocols expose identical options. Always use the installed version's help output as the authoritative reference for local syntax.

### 4.2 Verify Supporting Tools

```bash
nmap --version
```

```bash
ping -c 2 <authorized_target>
```

A failed ping does not necessarily mean that the target is unavailable. ICMP may be filtered while TCP services remain reachable.

### 4.3 Organize Assessment Files

Create a dedicated directory:

```bash
mkdir -p NetworkAssessment/{discovery,enumeration,evidence,reports,notes}
```

Suggested structure:

```text
NetworkAssessment/
├── discovery/
│   ├── hosts.txt
│   └── services.txt
├── enumeration/
│   ├── smb.txt
│   ├── ldap.txt
│   ├── winrm.txt
│   ├── mssql.txt
│   ├── ssh.txt
│   └── rdp.txt
├── evidence/
│   └── screenshots/
├── reports/
│   └── final-report.md
└── notes/
    └── assessment-notes.md
```

Keep sensitive output protected. Do not place credentials, private keys, or confidential data in a publicly accessible directory.

---

## 5. Phase 3 — Host and Service Discovery

The purpose of this phase is to establish which authorized systems are reachable and which services they expose.

### 5.1 Host Discovery

Use an approved discovery method within the defined scope.

Example with Nmap:

```bash
nmap -sn <authorized_target_range>
```

This performs host discovery without a conventional port scan.

Record the discovered hosts:

```text
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

### 5.2 Service Discovery

Check the common NetExec-related service ports:

```bash
nmap -sV -p 22,389,445,636,1433,3389,5985,5986 <authorized_target>
```

For an authorized network range:

```bash
nmap -sV -p 22,389,445,636,1433,3389,5985,5986 <authorized_target_range>
```

The results can help identify:

- SMB services.
- LDAP and LDAPS services.
- MSSQL services.
- SSH services.
- RDP services.
- WinRM services.

### 5.3 Service Inventory

Record the results:

| Target | Port | Service | State | Notes |
|---|---:|---|---|---|
| | 22 | SSH | | |
| | 389 | LDAP | | |
| | 445 | SMB | | |
| | 636 | LDAPS | | |
| | 1433 | MSSQL | | |
| | 3389 | RDP | | |
| | 5985 | WinRM | | |
| | 5986 | WinRM over HTTPS | | |

### 5.4 Important Distinction

A port scan and a NetExec assessment serve different purposes.

| Activity | Main Question |
|---|---|
| Host discovery | Which hosts appear reachable? |
| Port discovery | Which ports are accessible? |
| Service identification | Which services appear to be running? |
| NetExec connection | Can NetExec communicate with the selected protocol? |
| Authentication testing | Are the supplied credentials accepted? |
| Enumeration | What information does the account or service expose? |

Do not treat one successful stage as proof that every later stage will succeed.

---

## 6. Phase 4 — Build the Asset Inventory

Create a structured list of all confirmed in-scope assets.

Example:

| Asset ID | Hostname | IP Address | Operating System | Role |
|---|---|---|---|---|
| A-01 | DC01 | | Windows Server | Domain Controller |
| A-02 | WIN-SRV01 | | Windows Server | Application Server |
| A-03 | SQL01 | | Windows Server | Database Server |
| A-04 | LINUX01 | | Linux | Linux Server |
| A-05 | CLIENT01 | | Windows | Workstation |

Only record operating system information when it has been observed or reliably verified.

### 6.1 Asset Classification

Classify each asset by role:

- Domain infrastructure.
- Application infrastructure.
- Database infrastructure.
- Linux infrastructure.
- User workstation.
- Other infrastructure.

### 6.2 Assessment Priority

Use the following factors to determine which assets should be reviewed first:

- Criticality of the system.
- Exposure of administrative services.
- Business importance.
- Number of reachable services.
- Authentication configuration.
- Confirmed security weaknesses.

Do not assign severity based only on the number of open ports.

---

## 7. Phase 5 — SMB Assessment

SMB is commonly used to assess Windows systems and identify accessible network shares.

### 7.1 Basic Enumeration

```bash
nxc smb <authorized_target>
```

Record:

- Hostname.
- Domain or workgroup.
- Operating system information, if returned.
- SMB signing information.
- Connection status.

### 7.2 Authorized Authentication

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

For a designated local account:

```bash
nxc smb <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

### 7.3 Share Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares
```

Record:

| Share | Reported Access | Assessment Notes |
|---|---|---|
| IPC$ | | |
| ADMIN$ | | |
| C$ | | |
| Other | | |

The presence of a share does not prove that the account can access it.

### 7.4 User and Group Enumeration

Where permitted:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users
```

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --groups
```

Compare SMB observations with the directory information collected later.

---

## 8. Phase 6 — LDAP and Active Directory Assessment

LDAP provides directory information that can help establish the organization's domain structure.

### 8.1 LDAP Connection

```bash
nxc ldap <domain_controller_fqdn>
```

### 8.2 Authorized Authentication

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 8.3 Domain SID

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --get-sid
```

### 8.4 Users

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --users
```

### 8.5 Groups

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups
```

### 8.6 Computers

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p '<lab_password>' --computers
```

Check the installed version before using any additional LDAP enumeration options:

```bash
nxc ldap --help
```

### 8.7 Directory Assessment Notes

Record:

- Domain name.
- Domain SID.
- Domain controller.
- User count, if established.
- Group information.
- Computer objects.
- Relevant directory configuration observations.

Do not automatically classify the presence of a domain account or group as a vulnerability.

---

## 9. Phase 7 — Windows Remote Access Assessment

Assess WinRM and RDP independently.

### 9.1 WinRM

Basic connection:

```bash
nxc winrm <authorized_target>
```

Authorized authentication:

```bash
nxc winrm <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

Record:

- Service availability.
- Authentication result.
- Account context.
- Whether remote-management access is permitted.

### 9.2 RDP

Basic connection:

```bash
nxc rdp <authorized_target>
```

Authorized authentication:

```bash
nxc rdp <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

Record:

- Service availability.
- Authentication result.
- Relevant connection restrictions.
- Remote logon permissions, where verified.

### 9.3 Windows Access Matrix

| Target | SMB | WinRM | RDP |
|---|---|---|---|
| DC01 | | | |
| WIN-SRV01 | | | |
| SQL01 | | | |
| CLIENT01 | | | |

Use consistent values:

- `SUCCESS`
- `FAILED`
- `NOT TESTED`
- `NOT AVAILABLE`
- `INCONCLUSIVE`

Successful authentication is not equivalent to unrestricted administrative access.

---

## 10. Phase 8 — MSSQL Assessment

Database services should be assessed independently from the Windows host that runs them.

### 10.1 Basic Connection

```bash
nxc mssql <authorized_target>
```

### 10.2 Authorized Authentication

```bash
nxc mssql <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

For a designated SQL account:

```bash
nxc mssql <authorized_target> --local-auth -u <lab_username> -p '<lab_password>'
```

### 10.3 Database Enumeration

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database
```

### 10.4 Table Enumeration

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>' --database <database_name>
```

Confirm the exact syntax using:

```bash
nxc mssql --help
```

### 10.5 Database Assessment Notes

Record:

- SQL Server availability.
- Authentication mode used.
- Authentication result.
- Database names returned.
- Reported privileges.
- Encryption-related observations.
- Any limitations.

An MSSQL `Pwn3d!` result indicates `sysadmin` membership in the relevant NetExec check. Do not interpret it as a generic result for other protocols.

---

## 11. Phase 9 — SSH Assessment

Assess Linux or Unix systems through SSH.

### 11.1 Basic Connection

```bash
nxc ssh <authorized_target>
```

### 11.2 Authorized Authentication

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

If the lab supplies an authorized private key, consult the installed SSH protocol help for the supported key-file argument:

```bash
nxc ssh --help
```

### 11.3 SSH Assessment Notes

Record:

- Host availability.
- SSH service identification.
- Authentication result.
- Account context.
- Permission information explicitly returned by the tool.

Successful SSH authentication does not automatically mean that the account has root privileges.

---

## 12. Phase 10 — Cross-Protocol Correlation

This phase combines findings from the previous assessments.

### 12.1 Authentication Matrix

Create a consolidated matrix:

| Target | SMB | LDAP | WinRM | MSSQL | SSH | RDP |
|---|---|---|---|---|---|---|
| DC01 | | | N/A | N/A | N/A | |
| WIN-SRV01 | | N/A | | N/A | N/A | |
| SQL01 | | N/A | | | N/A | |
| LINUX01 | N/A | N/A | N/A | N/A | | N/A |
| CLIENT01 | | N/A | | N/A | N/A | |

The example `N/A` values describe the fictional topology, not a requirement. Update them based on actual service discovery.

### 12.2 Questions to Investigate

**Identity and Domain**

- Do SMB and LDAP report consistent domain information?
- Do hostnames match directory computer objects?
- Are there unexpected workgroup or domain differences?

**Authentication**

- Which services accept the designated account?
- Are authentication results different between services?
- Are there signs of local versus domain account confusion?

**Authorization**

- Which shares are accessible?
- Which directory information is visible?
- Which remote-management services permit the account?
- What database privileges are reported?
- What account permissions are explicitly verified?

**Exposure**

- Are administrative services reachable from unexpected network segments?
- Are services exposed that are not required for the host's role?
- Are there differences between expected and observed services?

### 12.3 Evidence-Based Interpretation

Use this distinction:

| Category | Meaning |
|---|---|
| Confirmed | Directly supported by collected evidence |
| Probable | Supported by multiple observations but not fully verified |
| Unknown | Insufficient evidence |
| Not applicable | Not relevant to the asset or assessment |
| Not tested | Outside the executed test plan |

Never convert an unknown result into a confirmed vulnerability.

---

## 13. Phase 11 — Review Security Configuration

Review configuration observations collected during the assessment.

### 13.1 SMB

Consider:

- SMB signing configuration.
- Accessible shares.
- Share permissions.
- Unexpected SMB exposure.
- Guest or anonymous access, if explicitly tested and authorized.

### 13.2 LDAP

Consider:

- LDAP and LDAPS availability.
- LDAP signing configuration.
- Channel binding observations.
- Directory information exposure.
- Domain configuration.

### 13.3 WinRM and RDP

Consider:

- Network exposure.
- Remote-management access restrictions.
- Account authorization.
- Whether remote access is required for the host's role.

### 13.4 MSSQL

Consider:

- Database exposure.
- Authentication configuration.
- Account privileges.
- Encryption configuration.
- Whether database access is restricted to approved systems.

### 13.5 SSH

Consider:

- Network exposure.
- Authentication configuration.
- Account restrictions.
- Administrative access boundaries.

### 13.6 Risk Classification

Use the organization's approved severity model. If none is provided, use the following as a simple educational classification:

| Severity | General Description |
|---|---|
| Critical | Confirmed issue with severe potential impact on essential systems |
| High | Significant security weakness with substantial potential impact |
| Medium | Meaningful weakness with limited or conditional impact |
| Low | Minor security weakness or hardening opportunity |
| Informational | Observation that does not independently establish a vulnerability |

Severity must consider impact, likelihood, exposure, and available evidence.

---

## 14. Phase 12 — Evidence Collection

Evidence makes an assessment reproducible and defensible.

### 14.1 Evidence Record

For every important observation, capture:

| Field | Description |
|---|---|
| Evidence ID | Unique identifier |
| Date and time | When the observation was collected |
| Target | Hostname or address |
| Protocol | SMB, LDAP, WinRM, MSSQL, SSH, or RDP |
| Command | Exact command with secrets redacted |
| Result | Relevant output |
| Interpretation | What the result establishes |
| Limitations | What remains unverified |

### 14.2 Example Evidence Record

```markdown
### Evidence E-001

- Target: <authorized_target>
- Protocol: SMB
- Date: <assessment_date>
- Command: nxc smb <authorized_target>
- Result: SMB connection successful
- Interpretation: The SMB service accepted the connection.
- Limitation: No authentication or authorization conclusion is established by this observation.
```

### 14.3 Evidence Integrity

Recommended practices:

- Preserve original output.
- Record tool versions.
- Record command parameters.
- Redact secrets.
- Avoid modifying collected evidence.
- Restrict access to assessment files.
- Maintain a clear relationship between findings and evidence IDs.

---

## 15. Phase 13 — NetExec Logging and Workspaces

NetExec provides output and database features that can help organize an assessment.

### 15.1 Custom Output Logging

The general `--log` option can be used to save command output:

```bash
nxc smb <authorized_target> --log NetworkAssessment/enumeration/smb.txt
```

Check the installed version's help for logging behavior and supported options.

### 15.2 Database Workspace

Start the database interface:

```bash
nxcdb
```

Inspect available commands:

```text
help
```

Create or select a workspace using the commands shown by the installed `nxcdb` version.

For example, some versions support:

```text
workspace create <workspace_name>
workspace <workspace_name>
```

Do not assume that workspace subcommands are identical across releases. Use the local help output.

### 15.3 Workspace Recommendations

Use a separate workspace for each engagement or lab environment.

Suggested naming:

```text
lab-network-assessment
internal-network-review
domain-enumeration-lab
```

Do not mix results from unrelated assessments.

---

## 16. Phase 14 — Final Reporting

The final report should explain what was assessed, what was observed, and what actions are recommended.

### 16.1 Report Structure

A professional report should include:

1. Executive summary.
2. Assessment scope.
3. Methodology.
4. Asset inventory.
5. Service inventory.
6. Authentication results.
7. Enumeration findings.
8. Security observations.
9. Confirmed vulnerabilities.
10. Risk classification.
11. Recommendations.
12. Limitations.
13. Evidence references.

### 16.2 Finding Format

Each finding should contain:

- Finding ID.
- Title.
- Severity.
- Affected asset.
- Description.
- Evidence.
- Impact.
- Recommendation.
- Validation status.

### 16.3 Example Finding

```markdown
## F-001 — Unnecessary Remote Management Exposure

Severity: Medium
Status: Confirmed observation

### Affected Asset
<authorized_target>

### Description
The assessment identified a remote-management service reachable
from the tested assessment network.

### Evidence
E-012

### Impact
Unnecessary service exposure may increase the attack surface.

### Recommendation
Restrict access to approved management systems and review
the service's authentication and authorization configuration.

### Validation
The service's reachability was confirmed.
Further configuration review is required before determining
whether the exposure represents a security vulnerability.
```

This is an example of reporting discipline, not a claim that every reachable remote-management service is vulnerable.

---

## 17. Practical Exercises

### Exercise 1 — Scope and Asset Inventory

Tasks:

1. Define the authorized network scope.
2. Identify excluded systems.
3. Discover reachable hosts.
4. Build an asset inventory.
5. Classify each asset by role.

**Expected Output:** An asset inventory and scope document.

### Exercise 2 — Service Discovery

Tasks:

1. Identify common service ports.
2. Perform service identification.
3. Record service states.
4. Compare expected and discovered services.
5. Document unknown services.

**Expected Output:** A service inventory.

### Exercise 3 — Windows Infrastructure

Tasks:

1. Assess SMB.
2. Enumerate accessible shares.
3. Assess WinRM.
4. Assess RDP.
5. Record authentication results.
6. Correlate the results with host information.

**Expected Output:** A Windows infrastructure assessment.

### Exercise 4 — Active Directory

Tasks:

1. Connect to the authorized domain controller.
2. Retrieve domain information.
3. Enumerate users.
4. Enumerate groups.
5. Enumerate computer objects.
6. Compare directory information with SMB observations.

**Expected Output:** An Active Directory enumeration summary.

### Exercise 5 — Database Infrastructure

Tasks:

1. Identify the MSSQL service.
2. Perform authorized authentication.
3. Enumerate databases.
4. Record reported privileges.
5. Review encryption-related observations.

**Expected Output:** A database assessment report.

### Exercise 6 — Linux Infrastructure

Tasks:

1. Identify the SSH service.
2. Perform authorized authentication.
3. Record account context.
4. Document access limitations.

**Expected Output:** An SSH assessment summary.

### Exercise 7 — Consolidated Reporting

Tasks:

1. Combine all asset inventories.
2. Build the authentication matrix.
3. Correlate host and domain information.
4. Identify confirmed findings.
5. Classify findings using the supplied severity model.
6. Write recommendations.
7. Prepare the executive summary.

**Expected Output:** A complete network assessment report.

---

## 18. Final Assessment Report Template

```markdown
# Full Network Assessment Report

## 1. Executive Summary

- Assessment Name:
- Assessment Date:
- Assessor:
- Overall Assessment Result:
- Main Observations:

## 2. Scope

- Authorized IP Addresses:
- Authorized Network Ranges:
- Excluded Assets:
- Approved Protocols:
- Assessment Limitations:

## 3. Methodology

- Host Discovery:
- Service Discovery:
- Protocol Enumeration:
- Authentication Testing:
- Evidence Collection:
- Reporting:

## 4. Asset Inventory

| Asset ID | Hostname | IP Address | Role | Status |
|---|---|---|---|---|
| | | | | |

## 5. Service Inventory

| Target | Port | Protocol | State | Notes |
|---|---:|---|---|---|
| | | | | |

## 6. Authentication Matrix

| Target | SMB | LDAP | WinRM | MSSQL | SSH | RDP |
|---|---|---|---|---|---|---|
| | | | | | | |

## 7. Enumeration Results

### SMB
- Host information:
- Shares:
- Access observations:

### LDAP
- Domain information:
- Users:
- Groups:
- Computers:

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
- Account context:

### RDP
- Availability:
- Authentication:
- Access observations:

## 8. Findings

| ID | Title | Asset | Severity | Evidence |
|---|---|---|---|---|
| | | | | |

## 9. Recommendations

1.
2.
3.

## 10. Limitations

- Untested services:
- Inaccessible systems:
- Missing evidence:
- Scope restrictions:

## 11. Conclusion

## 12. Evidence Index

| Evidence ID | Target | Protocol | Description |
|---|---|---|---|
| | | | |
```

Do not include plaintext passwords, private keys, access tokens, or confidential database contents.

---

## 19. Common Mistakes

| Mistake | Why It Matters | Recommended Practice |
|---|---|---|
| Scanning outside scope | Unauthorized activity | Verify the scope first |
| Treating open ports as vulnerabilities | Exposure alone does not establish a weakness | Verify configuration and impact |
| Reusing credentials without checking context | Local and domain authentication differ | Identify the account type |
| Assuming authentication means administration | Authentication and authorization are separate | Verify effective permissions |
| Ignoring protocol differences | Services use different security models | Assess each protocol independently |
| Recording unsupported conclusions | Weakens report reliability | Link claims to evidence |
| Mixing different engagements | Can produce misleading results | Use separate workspaces |
| Saving passwords in reports | Exposes sensitive information | Redact secrets |
| Repeated authentication attempts | May trigger lockouts or alerts | Follow the approved testing plan |

---

## 20. Final Knowledge Check

1. What is the difference between host discovery and service discovery?
2. Why should the assessment scope be defined before testing?
3. What is the difference between a reachable service and a vulnerable service?
4. Why should SMB and LDAP findings be correlated?
5. Does successful WinRM authentication prove local administrator membership?
6. What does an MSSQL `Pwn3d!` result indicate?
7. Why should SSH and RDP authentication results be recorded separately?
8. What is the purpose of a consolidated authentication matrix?
9. Why should every important finding have supporting evidence?
10. What information should never appear in a shared assessment report?
11. Why should each engagement use separate assessment records?
12. What is the difference between a confirmed finding and an unverified observation?

### Suggested Answers

1. Host discovery identifies reachable systems; service discovery identifies accessible network services.
2. To prevent unauthorized testing and establish clear operational boundaries.
3. A reachable service accepts network connections; a vulnerability requires evidence of a security weakness.
4. To identify consistent host and domain information and investigate discrepancies.
5. No. Authentication does not establish administrative authorization.
6. It indicates SQL Server `sysadmin` membership in the relevant NetExec check.
7. They use different services, authentication mechanisms, and authorization rules.
8. It provides a consolidated view of authentication results across targets and protocols.
9. Evidence makes findings verifiable and reproducible.
10. Plaintext passwords, private keys, tokens, session cookies, and confidential data.
11. To prevent data mixing and preserve assessment accuracy.
12. A confirmed finding is supported by evidence; an unverified observation requires further investigation.

---

## 21. Completion Checklist

### Planning
- [ ] Assessment scope documented.
- [ ] Authorized targets identified.
- [ ] Excluded assets identified.
- [ ] Testing constraints understood.

### Discovery
- [ ] Host discovery completed.
- [ ] Service discovery completed.
- [ ] Asset inventory created.
- [ ] Service inventory created.

### Enumeration
- [ ] SMB assessment completed.
- [ ] LDAP assessment completed.
- [ ] WinRM assessment completed.
- [ ] MSSQL assessment completed.
- [ ] SSH assessment completed.
- [ ] RDP assessment completed.

### Analysis
- [ ] Authentication matrix completed.
- [ ] Host and domain information correlated.
- [ ] Permissions reviewed.
- [ ] Security observations documented.
- [ ] Findings separated from assumptions.

### Reporting
- [ ] Evidence indexed.
- [ ] Sensitive information redacted.
- [ ] Findings classified.
- [ ] Recommendations documented.
- [ ] Limitations documented.
- [ ] Executive summary completed.

---

## 22. Quick Reference

| Assessment Task | Command |
|---|---|
| NetExec version | `nxc --version` |
| General help | `nxc --help` |
| Host discovery | `nmap -sn <authorized_target_range>` |
| Service discovery | `nmap -sV -p 22,389,445,636,1433,3389,5985,5986 <authorized_target>` |
| SMB | `nxc smb <authorized_target>` |
| SMB shares | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares` |
| LDAP | `nxc ldap <domain_controller_fqdn>` |
| LDAP users | `nxc ldap <domain_controller_fqdn> -u <lab_username> -p '<lab_password>' --users` |
| WinRM | `nxc winrm <authorized_target>` |
| MSSQL | `nxc mssql <authorized_target>` |
| SSH | `nxc ssh <authorized_target>` |
| RDP | `nxc rdp <authorized_target>` |
| Database interface | `nxcdb` |

---

## 23. References

- NetExec Documentation: https://www.netexec.wiki/
- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- Nmap Reference Guide: https://nmap.org/book/man.html

Always verify protocol-specific commands and options against the installed NetExec version.

---

**Lab 25 Complete — Full Network Assessment**

You have completed the Real-World Assessment sequence. You have practiced scope definition, host and service discovery, multi-protocol enumeration, credential validation, evidence collection, cross-protocol correlation, and final reporting.

The next section moves into practical CTF and Hack The Box environments, where you will apply these techniques to intentionally vulnerable training systems.