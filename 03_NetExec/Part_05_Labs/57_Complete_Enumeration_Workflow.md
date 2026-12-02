# Lesson 57 — Complete Enumeration Workflow

## 1. Overview

A professional security assessment is not a collection of unrelated commands. It is a structured process in which every action has a purpose, every result is recorded, and every conclusion is supported by evidence.

NetExec provides functionality for discovering services, checking authentication, enumerating network information, interacting with protocol-specific modules, and storing assessment results.

This lesson combines the concepts covered throughout NetExec Master Academy into one practical workflow.

The assessment will follow these stages:

1. Define the authorized assessment scope.
2. Prepare the NetExec environment.
3. Discover available services.
4. Identify target systems.
5. Validate authorized credentials.
6. Perform protocol-specific enumeration.
7. Organize collected information.
8. Validate observations.
9. Preserve evidence.
10. Prepare a technical report.

**Lab scope:** This workflow is designed for an isolated lab or an explicitly authorized assessment. It excludes credential theft, password spraying, exploitation, persistence, and unauthorized access.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Design a structured NetExec assessment workflow.
- Define and document an authorized target scope.
- Discover SMB-accessible systems.
- Identify relevant protocols and services.
- Validate supplied credentials against authorized systems.
- Perform SMB and LDAP enumeration.
- Understand when WinRM and MSSQL checks are relevant.
- Organize information through NetExec workspaces and databases.
- Preserve command output and structured exports.
- Validate observations before assigning risk.
- Produce a complete technical assessment report.

---

## 3. Assessment Scenario

For this lab, assume you are conducting an internal security assessment in a fictional organization.

The environment contains:

- One Windows domain controller.
- Two Windows workstation systems.
- One Windows member server.
- An Active Directory domain.
- SMB services.
- LDAP services.
- A configured WinRM endpoint.
- A test MSSQL server.

### 3.1 Lab Configuration

Use the following placeholders:

| Item | Placeholder |
|---|---|
| Authorized target range | `<authorized_target_range>` |
| Domain controller | `<domain_controller_fqdn>` |
| Domain | `<lab_domain>` |
| Username | `<lab_username>` |
| Password | `<lab_password>` |
| Individual target | `<authorized_target>` |
| Assessment date | `<assessment_date>` |

Example documentation values:

```text
Assessment ID: NXC-LAB-001
Domain: lab.example
Domain Controller: dc01.lab.example
Target Range: <authorized_target_range>
Assessment Type: Internal Enumeration
Authorization: Approved Lab Environment
```

These values are illustrative. Replace them with the actual configuration of your authorized lab.

### 3.2 Assessment Boundaries

Before executing any commands, document:

- Which systems are included.
- Which systems are excluded.
- Which protocols are permitted.
- Which credentials are authorized.
- Which operations are prohibited.
- When the assessment begins and ends.

Do not assume that access to one machine authorizes testing every system on the network.

---

## 4. Stage 1 — Prepare the Environment

Start by verifying the NetExec installation.

```bash
nxc --version
```

Inspect the main help output:

```bash
nxc --help
```

Verify the database interface:

```bash
nxcdb
```

Within the database interface:

```text
help
```

### 4.1 Check the Environment

Record:

- Operating system.
- NetExec version.
- Installation method.
- Active workspace.
- Assessment date.
- Authorized target scope.

Example:

```text
Operating System: Kali Linux
Tool: NetExec
Version: <installed_version>
Workspace: NXC-LAB-001
Assessment ID: NXC-LAB-001
```

### 4.2 Create an Evidence Directory

Create a dedicated directory for the assessment:

```bash
mkdir -p NXC-LAB-001/01_Scope
mkdir -p NXC-LAB-001/02_Discovery
mkdir -p NXC-LAB-001/03_Authentication
mkdir -p NXC-LAB-001/04_Enumeration/SMB
mkdir -p NXC-LAB-001/04_Enumeration/LDAP
mkdir -p NXC-LAB-001/04_Enumeration/WinRM
mkdir -p NXC-LAB-001/04_Enumeration/MSSQL
mkdir -p NXC-LAB-001/05_Database_Exports
mkdir -p NXC-LAB-001/06_Analysis
mkdir -p NXC-LAB-001/07_Report
```

This directory separates discovery, authentication, enumeration, and reporting evidence.

---

## 5. Stage 2 — Create a NetExec Workspace

A workspace helps organize information collected during an assessment.

Start:

```bash
nxcdb
```

Inspect the available commands:

```text
help
```

Create the assessment workspace:

```text
workspace create NXC-LAB-001
```

List available workspaces:

```text
workspace list
```

Select the workspace:

```text
workspace NXC-LAB-001
```

The exact command availability and behavior should be checked against the installed NetExec version.

### 5.1 Why Use a Dedicated Workspace?

Without workspace organization, information from different assessments may become difficult to distinguish.

A dedicated workspace helps separate:

- Lab assessments.
- Development environments.
- Different client engagements.
- Different testing sessions.

**Important:** Workspace separation does not replace access controls or evidence backups.

---

## 6. Stage 3 — Target Discovery

The first technical stage is identifying systems that are within the authorized scope.

### 6.1 SMB Host Discovery

NetExec can identify systems exposing SMB.

Example:

```bash
nxc smb <authorized_target_range>
```

This can return information such as:

- IP address.
- Port.
- Hostname.
- Operating system information.
- Domain information.
- SMB signing status.
- SMBv1 status.

An illustrative result might contain:

```text
SMB  <authorized_target>  445  DC01  [*]
Windows Server
(name:DC01)
(domain:LAB)
(signing:True)
```

This information helps build an initial inventory.

### 6.2 Save Discovery Output

```bash
nxc smb <authorized_target_range> --log NXC-LAB-001/02_Discovery/smb-discovery.log
```

### 6.3 Discovery Record

Create:

```text
NXC-LAB-001/02_Discovery/discovery-notes.md
```

Use:

```markdown
# Discovery Results

## Identified Hosts

| IP Address | Hostname | Operating System | Protocol |
|---|---|---|---|
| <authorized_target> | <authorized_hostname> | <observed_os> | SMB |

## Observations

- Number of observed hosts:
- SMB availability:
- Domain information:
- Additional investigation required:
```

Only record systems actually observed.

### 6.4 Discovery Limitations

SMB discovery does not identify every system on a network.

A machine may:

- Not expose SMB.
- Block SMB connections.
- Be offline.
- Use another service.
- Be outside the selected discovery scope.

Therefore, SMB discovery should not be treated as a complete network inventory.

---

## 7. Stage 4 — Authentication Validation

After identifying authorized targets, validate the credentials supplied for the assessment.

### 7.1 SMB Authentication

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

A successful authentication result confirms that the credentials were accepted by the SMB service.

It does not automatically establish administrative privileges.

### 7.2 Domain Authentication

For domain-based authentication:

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p <lab_password>
```

Verify that:

- The domain is correct.
- The username is correct.
- The account is enabled.
- The credentials are valid.
- The account is authorized for the requested operation.

### 7.3 Authentication Evidence

Save the result:

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p <lab_password> --log NXC-LAB-001/03_Authentication/smb-authentication.log
```

### 7.4 Authentication Matrix

Create an authentication record:

| Target | Protocol | Account Type | Result |
|---|---|---|---|
| `<authorized_target>` | SMB | Domain | Observed result |
| `<authorized_target>` | LDAP | Domain | Observed result |
| `<authorized_target>` | WinRM | Domain | Observed result |

Do not record plaintext passwords in this matrix.

---

## 8. Stage 5 — SMB Enumeration

SMB enumeration is one of the central parts of this workflow.

The objective is to understand the accessible information and security configuration exposed through SMB.

### 8.1 Host Information

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Review:

- Hostname.
- Operating system.
- Domain.
- SMB signing.
- SMB version information.

### 8.2 Share Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

This can identify:

- Share names.
- Share permissions.
- Read access.
- Write access.

Share visibility does not necessarily mean that every file inside the share is accessible.

### 8.3 Filter Share Results

To display readable shares:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares READ
```

To display writable shares:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares WRITE
```

Only perform these checks against authorized systems.

### 8.4 User Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Review the returned account information.

Do not assume that every account is active or usable.

### 8.5 Group Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Use the result to understand group membership and access relationships where the protocol and permissions allow it.

### 8.6 Password Policy Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol
```

Review the policy information returned by the target.

Possible observations include:

- Minimum password length.
- Password history settings.
- Account lockout policy.
- Password expiration behavior.

The exact information depends on the environment and the permissions of the supplied account.

### 8.7 Save SMB Enumeration Evidence

Use separate log files:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares --log NXC-LAB-001/04_Enumeration/SMB/shares.log
```

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users --log NXC-LAB-001/04_Enumeration/SMB/users.log
```

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups --log NXC-LAB-001/04_Enumeration/SMB/groups.log
```

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol --log NXC-LAB-001/04_Enumeration/SMB/password-policy.log
```

### 8.8 SMB Enumeration Summary

Document:

| Category | Information |
|---|---|
| Host | Hostname and operating system |
| Shares | Available shares |
| Permissions | Observed read/write access |
| Users | Returned user information |
| Groups | Returned group information |
| Password policy | Observed domain policy |
| Signing | SMB signing configuration |

---

## 9. Stage 6 — LDAP Enumeration

LDAP provides access to directory information in Active Directory environments.

It complements SMB enumeration by exposing directory-related information.

### 9.1 LDAP Authentication

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password>
```

For domain-based authentication:

```bash
nxc ldap <domain_controller_fqdn> -d <lab_domain> -u <lab_username> -p <lab_password>
```

### 9.2 Domain User Enumeration

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --users
```

This can provide directory user information, subject to permissions.

### 9.3 Domain Group Enumeration

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --groups
```

Review the returned group information.

### 9.4 Domain Information

LDAP can also be used to collect domain-related information.

For example:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --dc-list
```

The available options depend on the installed version.

Inspect the protocol help before using additional LDAP options:

```bash
nxc ldap --help
```

### 9.5 Save LDAP Evidence

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --users --log NXC-LAB-001/04_Enumeration/LDAP/users.log
```

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --groups --log NXC-LAB-001/04_Enumeration/LDAP/groups.log
```

### 9.6 LDAP Enumeration Summary

Document:

- Domain information.
- Domain controller information.
- User records.
- Group records.
- Relevant directory configuration.
- Permission limitations.
- Observations requiring validation.

Do not confuse directory visibility with permission to modify directory objects.

---

## 10. Stage 7 — Service-Specific Checks

Not every service needs to be assessed on every target.

Select the protocol based on the authorized scope and observed service availability.

### 10.1 WinRM

WinRM is a Windows remote management service.

Check an authorized endpoint:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

The result can help establish whether the supplied account can authenticate through WinRM.

A successful connection does not imply that the account should be granted broader permissions.

Save the result:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> --log NXC-LAB-001/04_Enumeration/WinRM/connection.log
```

### 10.2 MSSQL

MSSQL checks are relevant when a SQL Server service is included in the authorized scope.

Example:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password>
```

Review:

- Connection status.
- Authentication result.
- Server information.
- Relevant configuration observations.

Save the result:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --log NXC-LAB-001/04_Enumeration/MSSQL/connection.log
```

### 10.3 Protocol Selection Matrix

| Protocol | Main assessment purpose |
|---|---|
| SMB | Windows file sharing and host enumeration |
| LDAP | Active Directory directory information |
| WinRM | Windows remote management authentication |
| MSSQL | SQL Server connectivity and authentication |
| SSH | Secure remote administration |
| RDP | Remote desktop service availability |
| NFS | Network file system information |
| VNC | Remote desktop service information |

Only use protocols relevant to the approved assessment scope.

---

## 11. Stage 8 — Review Modules

Modules provide additional protocol-specific functionality.

Before using a module, identify its purpose and understand what information it collects.

### 11.1 List Available SMB Modules

```bash
nxc smb -L
```

### 11.2 Inspect Module Options

```bash
nxc smb -M <module_name> --options
```

### 11.3 Module Selection Criteria

Before using a module, verify:

1. The module is relevant to the assessment.
2. Its purpose is understood.
3. Its permissions are appropriate.
4. Its expected output is known.
5. Its side effects are understood.
6. Its use is explicitly authorized.

For this workflow, prioritize read-only enumeration modules.

Do not automatically execute every available module.

A module may perform actions beyond passive information collection, including credential extraction, remote execution, or configuration changes.

---

## 12. Stage 9 — Organize Results in the Database

NetExec stores information in protocol-specific databases.

Open:

```bash
nxcdb
```

Inspect commands:

```text
help
```

Select SMB:

```text
proto smb
```

Return to the main interface:

```text
back
```

Select LDAP:

```text
proto ldap
```

### 12.1 Export Host Information

```text
export hosts simple NXC-LAB-001/05_Database_Exports/hosts.csv
```

### 12.2 Export Detailed Host Information

```text
export hosts detailed NXC-LAB-001/05_Database_Exports/hosts-detailed.csv
```

### 12.3 Export Share Information

```text
export shares detailed NXC-LAB-001/05_Database_Exports/shares.csv
```

The available export categories depend on the active protocol database and NetExec version.

### 12.4 Why Database Exports Matter

Structured exports make it easier to:

- Compare hosts.
- Review collected information.
- Identify missing records.
- Organize findings.
- Prepare reports.
- Maintain assessment history.

Database exports complement command logs rather than replacing them.

---

## 13. Stage 10 — Validate Observations

Not every interesting output represents a security vulnerability.

A professional assessment distinguishes between an observation and a validated finding.

### 13.1 Observation

Example:

```text
SMB signing was reported as disabled on an authorized host.
```

This is a direct observation.

### 13.2 Interpretation

```text
The host may be exposed to certain SMB relay-related risks,
depending on the surrounding network configuration and security controls.
```

This is an interpretation.

### 13.3 Validation

Additional checks are necessary to determine:

- Whether the configuration is actually vulnerable.
- Whether relevant protections exist elsewhere.
- Whether the affected host is exposed to the relevant network conditions.
- Whether the observation has a meaningful security impact.

### 13.4 Finding Classification

Use a consistent classification:

| Classification | Meaning |
|---|---|
| Informational | Useful technical information |
| Low | Limited security impact |
| Medium | Meaningful security concern |
| High | Significant security exposure |
| Critical | Severe impact requiring urgent attention |
| Not a finding | No confirmed security issue |

Severity should be based on evidence and impact, not simply on the presence of a particular output indicator.

---

## 14. Stage 11 — Evidence Collection and Reporting

A final assessment should contain enough information for another reviewer to reproduce or verify the conclusions.

### 14.1 Evidence Directory

The final structure should resemble:

```text
NXC-LAB-001/
│
├── 01_Scope/
│   ├── authorization.md
│   └── targets.txt
│
├── 02_Discovery/
│   ├── smb-discovery.log
│   └── discovery-notes.md
│
├── 03_Authentication/
│   └── smb-authentication.log
│
├── 04_Enumeration/
│   ├── SMB/
│   │   ├── shares.log
│   │   ├── users.log
│   │   ├── groups.log
│   │   └── password-policy.log
│   │
│   ├── LDAP/
│   │   ├── users.log
│   │   └── groups.log
│   │
│   ├── WinRM/
│   │   └── connection.log
│   │
│   └── MSSQL/
│       └── connection.log
│
├── 05_Database_Exports/
│   ├── hosts.csv
│   ├── hosts-detailed.csv
│   └── shares.csv
│
├── 06_Analysis/
│   ├── observations.md
│   ├── validated-findings.md
│   └── limitations.md
│
└── 07_Report/
    ├── technical-report.md
    └── sanitized-evidence/
```

### 14.2 Preserve Original Evidence

Keep original logs and exports in a restricted location.

Create separate copies for:

- Redaction.
- Report attachments.
- Screenshots.
- External distribution.

Never silently modify original evidence.

### 14.3 Protect Sensitive Data

Review all evidence for:

- Passwords.
- NTLM hashes.
- Kerberos tickets.
- Authentication tokens.
- Private keys.
- Personal information.
- Sensitive hostnames.
- Internal network details.

Do not publish raw credentials or authentication material.

### 14.4 Evidence Integrity

For stronger evidence management, calculate SHA-256 hashes of collected files.

Example:

```bash
sha256sum NXC-LAB-001/02_Discovery/smb-discovery.log
```

Save the results in an integrity manifest:

```bash
sha256sum NXC-LAB-001/02_Discovery/smb-discovery.log \
NXC-LAB-001/03_Authentication/smb-authentication.log \
> NXC-LAB-001/evidence-sha256.txt
```

A hash can help identify whether a file has changed after collection. It does not independently prove when or by whom the file was created.

---

## 15. Complete Workflow Checklist

Use this checklist during the assessment.

### Scope and Preparation

- [ ] Authorization confirmed.
- [ ] Target range documented.
- [ ] Excluded systems documented.
- [ ] Allowed protocols identified.
- [ ] NetExec version recorded.
- [ ] Workspace created.
- [ ] Evidence directory created.

### Discovery

- [ ] Authorized targets reviewed.
- [ ] SMB discovery performed where applicable.
- [ ] Hostnames recorded.
- [ ] Domain information recorded.
- [ ] Discovery output preserved.

### Authentication

- [ ] Authorized credentials validated.
- [ ] Domain or local account context verified.
- [ ] Authentication results recorded.
- [ ] Privilege information interpreted correctly.

### Enumeration

- [ ] SMB host information reviewed.
- [ ] SMB shares enumerated.
- [ ] User information reviewed.
- [ ] Group information reviewed.
- [ ] Password policy reviewed where authorized.
- [ ] LDAP information reviewed.
- [ ] Relevant WinRM endpoints checked.
- [ ] Relevant MSSQL endpoints checked.
- [ ] Module usage reviewed and authorized.

### Evidence and Reporting

- [ ] Command logs preserved.
- [ ] Database exports created.
- [ ] Findings validated.
- [ ] Observations separated from conclusions.
- [ ] Sensitive information reviewed.
- [ ] Evidence integrity recorded.
- [ ] Technical report completed.
- [ ] Assessment limitations documented.

---

## 16. Practical Lab — Complete Enumeration Assessment

This exercise combines the previous lessons into one assessment.

### Exercise 1 — Prepare the Assessment

Create:

```text
NXC-LAB-001/
```

Document:

- Assessment scope.
- Authorized target range.
- Domain.
- Test account.
- Allowed protocols.

### Exercise 2 — Verify NetExec

Run:

```bash
nxc --version
nxc --help
```

Record the installed version.

### Exercise 3 — Create the Workspace

```bash
nxcdb
```

Inside the database interface:

```text
workspace create NXC-LAB-001
workspace NXC-LAB-001
```

Verify the active workspace.

### Exercise 4 — Discover SMB Hosts

```bash
nxc smb <authorized_target_range> --log NXC-LAB-001/02_Discovery/discovery.log
```

Record the hosts that respond.

### Exercise 5 — Validate Authentication

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p <lab_password> --log NXC-LAB-001/03_Authentication/authentication.log
```

Document the result without including the password in the report.

### Exercise 6 — Enumerate SMB

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares --log NXC-LAB-001/04_Enumeration/SMB/shares.log
```

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users --log NXC-LAB-001/04_Enumeration/SMB/users.log
```

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups --log NXC-LAB-001/04_Enumeration/SMB/groups.log
```

Review the output and record actual observations.

### Exercise 7 — Enumerate LDAP

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --users --log NXC-LAB-001/04_Enumeration/LDAP/users.log
```

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --groups --log NXC-LAB-001/04_Enumeration/LDAP/groups.log
```

Compare the directory information with the SMB results.

### Exercise 8 — Check Relevant Services

Where the lab includes these services:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password>
```

Record which services are available and which checks were completed.

### Exercise 9 — Export Database Records

```bash
nxcdb
```

Use the available export commands:

```text
export hosts simple NXC-LAB-001/05_Database_Exports/hosts.csv
export shares detailed NXC-LAB-001/05_Database_Exports/shares.csv
```

Inspect the exported files.

### Exercise 10 — Validate Findings

Create:

```text
NXC-LAB-001/06_Analysis/validated-findings.md
```

Use:

```markdown
# Validated Findings

## Finding 001

- Title:
- Affected Asset:
- Protocol:
- Observation:
- Evidence:
- Validation:
- Impact:
- Severity:
- Recommendation:
- Status:
```

Do not invent findings. If no security issue is confirmed, record that result.

### Exercise 11 — Produce the Final Report

Create:

```text
NXC-LAB-001/07_Report/technical-report.md
```

Include:

1. Executive summary.
2. Assessment scope.
3. Environment.
4. Methodology.
5. Discovery results.
6. Authentication results.
7. Enumeration results.
8. Validated findings.
9. Recommendations.
10. Limitations.
11. Evidence references.

### Exercise 12 — Review the Assessment

Before completing the lab, verify:

- Every tested target was authorized.
- Every finding has supporting evidence.
- No passwords or authentication secrets appear in the report.
- Raw evidence remains preserved.
- The report distinguishes observations from interpretations.
- All limitations are documented.

---

## 17. Knowledge Check

**Question 1:** What should happen before the first NetExec command is executed?

A. Export the database.  
B. Confirm the authorized assessment scope.  
C. Execute every available module.  
D. Delete previous logs.

**Question 2:** What is the primary purpose of an assessment workspace?

A. Increase network speed.  
B. Organize collected information.  
C. Change target permissions.  
D. Disable protocol checks.

**Question 3:** What can SMB host discovery reveal?

A. Every system on the network.  
B. Only user passwords.  
C. Information about systems responding to the SMB discovery operation.  
D. All domain security policies.

**Question 4:** Does successful authentication prove that a user is an administrator?

A. Yes.  
B. No.

**Question 5:** What is the main difference between SMB and LDAP enumeration?

A. They are identical.  
B. SMB focuses on SMB-accessible host and share information, while LDAP provides directory information.  
C. LDAP only checks SSH.  
D. SMB only retrieves database records.

**Question 6:** Should every available module be executed during an assessment?

A. Yes.  
B. No. Modules must be selected based on scope, purpose, permissions, and side effects.

**Question 7:** Why are database exports useful?

A. They replace authorization.  
B. They provide structured information for analysis and reporting.  
C. They automatically validate every finding.  
D. They remove sensitive information automatically.

**Question 8:** What is the correct way to handle raw evidence?

A. Modify the original files before sharing.  
B. Delete all original logs after reporting.  
C. Preserve originals and create separate sanitized copies.  
D. Publish all raw logs publicly.

**Question 9:** What should support a security finding?

A. An assumption.  
B. A successful login alone.  
C. Evidence and a validated security impact.  
D. An unexplained command output.

**Question 10:** What should a complete assessment report contain?

A. Only commands.  
B. Only screenshots.  
C. Scope, methodology, results, findings, recommendations, and evidence references.  
D. Only a list of IP addresses.

---

## 18. Answer Key

| Question | Correct answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |
| 8 | C |
| 9 | C |
| 10 | C |

---

## 19. Key Takeaways

- A professional enumeration assessment follows a defined workflow.
- Authorization and scope validation come before technical testing.
- NetExec workspaces help organize collected information.
- SMB discovery provides an initial view of SMB-accessible systems.
- Authentication results must be interpreted separately from privileges.
- SMB and LDAP provide complementary information.
- WinRM and MSSQL checks should be based on the authorized service scope.
- Modules must be evaluated before execution.
- Database exports complement command logs.
- Observations must be validated before being reported as vulnerabilities.
- Evidence must be preserved and sensitive information protected.
- A technical report should be reproducible, structured, and evidence-based.

---

## 20. Next Lesson

**Lesson 58 — Final Project**

The final project will be the capstone assessment for NetExec Master Academy.

You will complete a structured assessment from initial scope definition through discovery, authentication validation, enumeration, evidence management, and final reporting.

The project will evaluate your ability to:

- Plan an assessment.
- Select appropriate NetExec protocols.
- Interpret technical results.
- Organize collected data.
- Identify and validate security findings.
- Produce a professional technical report.

---

## 21. References

1. NetExec Official Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Official Wiki — Enumerate Hosts  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-hosts

3. NetExec Official Wiki — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

4. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

5. NetExec Official Wiki — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

6. NetExec Official Wiki — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

7. NetExec Official Repository  
   https://github.com/Pennyw0rth/NetExec

---

**NetExec Master Academy**  
*Learn. Enumerate. Analyze. Report.*

**Part 05 — Practical Labs**  
**Lesson 57 of 58**