# Lesson 58 — Final Project

## NetExec Master Academy — Capstone Assessment

## 1. Project Overview

This is the final practical assessment of NetExec Master Academy.

Throughout the academy, you have studied NetExec architecture, protocols, authentication methods, enumeration techniques, modules, workspaces, databases, output management, and troubleshooting.

The final project combines these subjects into a single structured security assessment.

You will act as a security analyst conducting an authorized internal assessment of a fictional organization's Windows lab environment.

Your responsibility is not simply to execute commands. You must demonstrate that you can:

- Plan an assessment.
- Understand the environment.
- Select appropriate protocols.
- Validate authorized credentials.
- Collect and interpret technical information.
- Identify potential security weaknesses.
- Validate findings.
- Preserve evidence.
- Produce a professional technical report.

**Project principle:** Every conclusion must be supported by evidence. Every test must remain within the authorized scope.

---

# 2. Project Objectives

By completing this project, you should demonstrate competency in the following areas:

| Area | Expected competency |
|---|---|
| Installation | Verify and prepare NetExec |
| Architecture | Understand execution and protocol handling |
| Target discovery | Identify authorized SMB-accessible hosts |
| Authentication | Validate supplied credentials |
| SMB | Enumerate hosts, shares, users, groups, and policies |
| LDAP | Review directory information |
| WinRM | Check authorized remote management endpoints |
| MSSQL | Check authorized SQL Server endpoints |
| Modules | Inspect and select appropriate modules |
| Database | Manage workspaces and export records |
| Logging | Preserve command output |
| Troubleshooting | Diagnose common errors |
| Analysis | Separate observations from validated findings |
| Reporting | Produce a structured technical report |

---

# 3. Project Scenario

You are assigned to assess the internal Windows environment of a fictional organization named **Northstar Technologies**.

The organization has authorized an assessment of a dedicated lab environment.

The environment includes:

- One Active Directory domain controller.
- Two Windows workstation systems.
- One Windows member server.
- One SQL Server instance.
- SMB file-sharing services.
- LDAP directory services.
- A configured WinRM endpoint.

The organization wants to understand:

1. Which authorized systems expose relevant services?
2. Which supplied accounts can authenticate?
3. What information is accessible through SMB?
4. What directory information is available through LDAP?
5. Which remote management services accept the authorized test account?
6. Are there security configuration weaknesses?
7. What improvements should the organization prioritize?

## 3.1 Lab Parameters

Use the following placeholders:

| Parameter | Value |
|---|---|
| Organization | Northstar Technologies |
| Assessment ID | NTA-CAPSTONE-001 |
| Domain | `<lab_domain>` |
| Domain controller | `<domain_controller_fqdn>` |
| Target range | `<authorized_target_range>` |
| Test username | `<lab_username>` |
| Test password | `<lab_password>` |
| Individual target | `<authorized_target>` |
| Assessment date | `<assessment_date>` |

These are documentation placeholders, not real credentials or targets.

Replace them with values from your own authorized lab.

## 3.2 Rules of Engagement

The following activities are permitted within this project:

- Service discovery within the approved target range.
- Authentication validation using supplied test credentials.
- Read-only SMB enumeration.
- Read-only LDAP enumeration.
- Authorized WinRM connectivity checks.
- Authorized MSSQL connectivity checks.
- Database inspection and export.
- Log collection.
- Configuration analysis.
- Technical reporting.

The following activities are outside this project's scope:

- Password spraying or brute-force attempts.
- Credential theft or extraction.
- Hash dumping.
- Kerberos ticket theft.
- Unauthorized command execution.
- Persistence mechanisms.
- Lateral movement.
- Privilege escalation attempts.
- Destructive database operations.
- Unauthorized file modification or deletion.

If a finding suggests that a more intrusive test might be necessary, document the limitation and request separate authorization.

---

# 4. Project Deliverables

The final submission must contain the following:

| Deliverable | Description |
|---|---|
| 01 — Scope Document | Authorization and assessment boundaries |
| 02 — Environment Record | NetExec installation and configuration |
| 03 — Discovery Results | Identified authorized hosts |
| 04 — Authentication Results | Authorized credential validation |
| 05 — Enumeration Results | SMB and LDAP observations |
| 06 — Service Assessment | WinRM and MSSQL results where applicable |
| 07 — Database Exports | Structured NetExec records |
| 08 — Troubleshooting Record | Problems and corrective actions |
| 09 — Findings Register | Validated security observations |
| 10 — Technical Report | Final assessment document |
| 11 — Evidence Manifest | Integrity information for collected files |

All deliverables must reflect actual lab results. Do not fabricate output to make the project appear successful.

---

# 5. Project Directory Structure

Create the following directory:

```text
NTA-CAPSTONE-001/
│
├── 01_Scope/
│   ├── authorization.md
│   ├── rules-of-engagement.md
│   └── targets.txt
│
├── 02_Environment/
│   ├── netexec-version.txt
│   ├── installation-notes.md
│   └── environment-notes.md
│
├── 03_Discovery/
│   ├── smb-discovery.log
│   ├── discovered-hosts.csv
│   └── discovery-analysis.md
│
├── 04_Authentication/
│   ├── smb-authentication.log
│   ├── ldap-authentication.log
│   └── authentication-matrix.md
│
├── 05_Enumeration/
│   │
│   ├── SMB/
│   │   ├── host-information.log
│   │   ├── shares.log
│   │   ├── users.log
│   │   ├── groups.log
│   │   └── password-policy.log
│   │
│   ├── LDAP/
│   │   ├── domain-information.log
│   │   ├── users.log
│   │   └── groups.log
│   │
│   ├── WinRM/
│   │   └── connectivity.log
│   │
│   └── MSSQL/
│       └── connectivity.log
│
├── 06_Modules/
│   ├── module-inventory.md
│   └── module-observations.md
│
├── 07_Database/
│   ├── hosts.csv
│   ├── hosts-detailed.csv
│   └── shares.csv
│
├── 08_Troubleshooting/
│   └── troubleshooting-report.md
│
├── 09_Analysis/
│   ├── observations.md
│   ├── findings-register.md
│   └── limitations.md
│
├── 10_Report/
│   ├── executive-summary.md
│   ├── technical-report.md
│   └── sanitized-evidence/
│
└── 11_Integrity/
    └── evidence-sha256.txt
```

The directory structure is a recommended project organization. NetExec does not automatically generate this complete structure.

---

# 6. Phase 1 — Scope and Authorization

Before executing NetExec, prepare the scope document.

Create:

```text
01_Scope/authorization.md
```

Use the following template:

```markdown
# Assessment Authorization

## Assessment Information

- Assessment ID: NTA-CAPSTONE-001
- Organization: Northstar Technologies
- Assessment Date:
- Responsible Analyst:

## Authorization

- Authorization Confirmed:
- Approved By:
- Approved Environment:

## Target Scope

- Authorized Target Range:
- Domain Controller:
- Domain:
- Excluded Systems:

## Approved Activities

- SMB Enumeration
- LDAP Enumeration
- Authentication Validation
- WinRM Connectivity Checks
- MSSQL Connectivity Checks
- Evidence Collection

## Restrictions

- No brute-force testing.
- No credential extraction.
- No persistence.
- No destructive operations.
- No unauthorized command execution.

## Assessment Status

- Start:
- End:
- Completion Status:
```

### Phase 1 Acceptance Criteria

- [ ] Authorization documented.
- [ ] Target range documented.
- [ ] Excluded systems documented.
- [ ] Approved protocols documented.
- [ ] Testing restrictions documented.

Do not proceed until the scope is clear.

---

# 7. Phase 2 — Environment Preparation

Verify your NetExec installation.

```bash
nxc --version
```

Inspect available arguments:

```bash
nxc --help
```

Verify the database interface:

```bash
nxcdb
```

Inside the database interface:

```text
help
```

Record the environment:

```text
Operating System:
NetExec Version:
Installation Method:
Python Version:
Active User:
Assessment ID:
```

Create a version record:

```bash
nxc --version > NTA-CAPSTONE-001/02_Environment/netexec-version.txt
```

## 7.1 Create the Workspace

Start:

```bash
nxcdb
```

Create the project workspace:

```text
workspace create NTA-CAPSTONE-001
```

Select it:

```text
workspace NTA-CAPSTONE-001
```

Verify available workspaces:

```text
workspace list
```

Record the selected workspace in:

```text
02_Environment/environment-notes.md
```

### Phase 2 Acceptance Criteria

- [ ] NetExec starts correctly.
- [ ] Version recorded.
- [ ] Database interface works.
- [ ] Workspace created.
- [ ] Evidence directory prepared.

---

# 8. Phase 3 — Target Discovery

The discovery stage identifies systems that respond to the selected protocol.

For this project, begin with SMB discovery.

```bash
nxc smb <authorized_target_range> --log NTA-CAPSTONE-001/03_Discovery/smb-discovery.log
```

Review the output.

Look for:

- IP addresses.
- Hostnames.
- Operating system information.
- Domain information.
- SMB signing status.
- SMBv1 status.

## 8.1 Build the Host Inventory

Create:

```text
03_Discovery/discovered-hosts.csv
```

Use this structure:

```csv
IP Address,Hostname,Operating System,Domain,SMB Signing,SMBv1,Observation
```

Only include values actually returned by your assessment.

## 8.2 Analyze Discovery Results

Create:

```text
03_Discovery/discovery-analysis.md
```

Answer:

1. How many authorized hosts responded?
2. Which hosts appear to be domain controllers?
3. Which operating systems were identified?
4. Was SMB signing enabled on each observed host?
5. Was SMBv1 reported?
6. Which systems require additional investigation?
7. Which systems did not respond, and what are the possible explanations?

Remember: SMB discovery is not a complete network inventory.

### Phase 3 Acceptance Criteria

- [ ] Discovery command executed.
- [ ] Raw output preserved.
- [ ] Host inventory created.
- [ ] Host information reviewed.
- [ ] Discovery limitations documented.

---

# 9. Phase 4 — Authentication Validation

Use only credentials supplied for the assessment.

## 9.1 SMB Authentication

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p <lab_password> --log NTA-CAPSTONE-001/04_Authentication/smb-authentication.log
```

## 9.2 LDAP Authentication

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --log NTA-CAPSTONE-001/04_Authentication/ldap-authentication.log
```

## 9.3 Authentication Matrix

Create:

```text
04_Authentication/authentication-matrix.md
```

Template:

```markdown
# Authentication Matrix

| Target | Protocol | Account Context | Result |
|---|---|---|---|
| <authorized_target> | SMB | Domain | |
| <domain_controller_fqdn> | LDAP | Domain | |
| <authorized_target> | WinRM | Domain | |
| <authorized_target> | MSSQL | Test Account | |

## Observations

- Successful authentication:
- Failed authentication:
- Permission limitations:
- Additional validation required:
```

Do not include passwords, hashes, or authentication tokens in this document.

### Phase 4 Acceptance Criteria

- [ ] SMB authentication checked.
- [ ] LDAP authentication checked.
- [ ] Results recorded.
- [ ] Account context identified.
- [ ] Authentication results distinguished from privileges.
- [ ] Sensitive credentials excluded from documentation.

---

# 10. Phase 5 — SMB Enumeration

This phase evaluates the information accessible through SMB.

## 10.1 Host Information

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log NTA-CAPSTONE-001/05_Enumeration/SMB/host-information.log
```

Record the returned host information.

## 10.2 Share Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares --log NTA-CAPSTONE-001/05_Enumeration/SMB/shares.log
```

Review:

- Share names.
- Read access.
- Write access.
- Administrative shares.
- Access limitations.

## 10.3 User Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users --log NTA-CAPSTONE-001/05_Enumeration/SMB/users.log
```

## 10.4 Group Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups --log NTA-CAPSTONE-001/05_Enumeration/SMB/groups.log
```

## 10.5 Password Policy

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol --log NTA-CAPSTONE-001/05_Enumeration/SMB/password-policy.log
```

Review the available information and document any security-relevant configuration.

## 10.6 SMB Analysis Questions

Answer:

1. How many shares were returned?
2. Which shares were readable?
3. Which shares were writable?
4. Were unexpected permissions observed?
5. What user information was returned?
6. Which groups were identified?
7. What password policy information was available?
8. Was SMB signing enabled?
9. Was SMBv1 reported?
10. Which observations require validation?

### Phase 5 Acceptance Criteria

- [ ] Host information collected.
- [ ] Shares enumerated.
- [ ] User information reviewed.
- [ ] Group information reviewed.
- [ ] Password policy reviewed.
- [ ] SMB security configuration recorded.
- [ ] Results saved and analyzed.

---

# 11. Phase 6 — LDAP Enumeration

LDAP enumeration provides directory-related information.

Use the authorized domain controller.

## 11.1 Domain User Enumeration

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --users --log NTA-CAPSTONE-001/05_Enumeration/LDAP/users.log
```

## 11.2 Domain Group Enumeration

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --groups --log NTA-CAPSTONE-001/05_Enumeration/LDAP/groups.log
```

## 11.3 Domain Controller Information

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --dc-list --log NTA-CAPSTONE-001/05_Enumeration/LDAP/domain-information.log
```

Confirm the option against the installed version:

```bash
nxc ldap --help
```

## 11.4 LDAP Analysis Questions

1. Was the domain controller identified?
2. How many user records were returned?
3. How many group records were returned?
4. Which directory information was accessible?
5. Were there permission limitations?
6. Did LDAP provide information not present in the SMB results?
7. Which observations require additional validation?

### Phase 6 Acceptance Criteria

- [ ] LDAP authentication reviewed.
- [ ] Domain users enumerated where permitted.
- [ ] Domain groups enumerated where permitted.
- [ ] Domain controller information reviewed.
- [ ] Results preserved.
- [ ] Directory information analyzed.

---

# 12. Phase 7 — Service Assessment

Evaluate additional services only when they are included in the authorized scope.

## 12.1 WinRM

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> --log NTA-CAPSTONE-001/05_Enumeration/WinRM/connectivity.log
```

Document:

- Whether the service is reachable.
- Whether authentication succeeds.
- Whether the account has the expected permissions.
- Whether further investigation is required.

## 12.2 MSSQL

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --log NTA-CAPSTONE-001/05_Enumeration/MSSQL/connectivity.log
```

Document:

- Whether the service is reachable.
- Whether authentication succeeds.
- Whether server information is returned.
- Whether the result is consistent with the authorized configuration.

## 12.3 Service Assessment Matrix

| Target | Service | Reachability | Authentication | Notes |
|---|---|---|---|---|
| `<authorized_target>` | WinRM | | | |
| `<authorized_target>` | MSSQL | | | |

A service being reachable does not automatically mean it is vulnerable.

### Phase 7 Acceptance Criteria

- [ ] Relevant WinRM endpoint checked.
- [ ] Relevant MSSQL endpoint checked.
- [ ] Results recorded.
- [ ] Service availability distinguished from authorization.
- [ ] Scope limitations respected.

---

# 13. Phase 8 — Module Review

Modules provide additional functionality, but not all modules are appropriate for this assessment.

Inspect the SMB module list:

```bash
nxc smb -L
```

Inspect the options of an available module:

```bash
nxc smb -M <module_name> --options
```

## 13.1 Module Evaluation

Create:

```text
06_Modules/module-inventory.md
```

Template:

```markdown
# Module Inventory

| Module | Protocol | Purpose | Read-Only? | Approved? |
|---|---|---|---|---|
| <module_name> | SMB | <documented_purpose> | | |

## Evaluation

- Why was this module selected?
- What information does it collect?
- Does it make changes?
- Does it require elevated permissions?
- Is it within the approved scope?
```

Only select modules whose behavior is understood and explicitly permitted.

For this project, passive or read-only information gathering is preferred.

**Important:** Do not execute modules that extract credentials, execute remote commands, alter system configuration, or perform other out-of-scope actions.

### Phase 8 Acceptance Criteria

- [ ] Available modules inspected.
- [ ] Module purpose documented.
- [ ] Required options reviewed.
- [ ] Side effects considered.
- [ ] Only approved modules selected.

---

# 14. Phase 9 — Database Management

Use the NetExec database to organize collected records.

Open:

```bash
nxcdb
```

Review available commands:

```text
help
```

Select the SMB database:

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

## 14.1 Export Hosts

```text
export hosts simple NTA-CAPSTONE-001/07_Database/hosts.csv
```

## 14.2 Export Detailed Hosts

```text
export hosts detailed NTA-CAPSTONE-001/07_Database/hosts-detailed.csv
```

## 14.3 Export Shares

```text
proto smb
export shares detailed NTA-CAPSTONE-001/07_Database/shares.csv
```

The exact export categories and options should be verified using:

```text
help export
```

## 14.4 Database Analysis

Answer:

1. Which records were stored?
2. Which protocol databases contain information?
3. Are the expected hosts present?
4. Are share records available?
5. Do database exports match the relevant command output?
6. Are there differences that need explanation?
7. Is the correct workspace active?

### Phase 9 Acceptance Criteria

- [ ] Workspace verified.
- [ ] SMB database inspected.
- [ ] LDAP database inspected.
- [ ] Host records exported.
- [ ] Share records exported.
- [ ] Exported data reviewed.
- [ ] Database limitations documented.

---

# 15. Phase 10 — Troubleshooting

During the project, document any unexpected behavior.

Use this table:

| Problem | Investigation | Corrective Action | Final Result |
|---|---|---|---|
| NetExec not found | PATH and installation | | |
| DNS resolution failure | DNS configuration | | |
| Connection refused | Service and port | | |
| Authentication failure | Account and credentials | | |
| Database appears empty | Workspace and protocol context | | |
| Module unavailable | Module inventory and version | | |

Create:

```text
08_Troubleshooting/troubleshooting-report.md
```

Use this template:

```markdown
# Troubleshooting Report

## Problem ID

TRB-001

## Description

## Original Command

## Observed Error

## Investigation Steps

1.
2.
3.

## Root Cause

## Corrective Action

## Verification

## Final Status
```

A project without errors is also acceptable. Record that no issues were encountered rather than inventing troubleshooting events.

### Phase 10 Acceptance Criteria

- [ ] Unexpected behavior documented.
- [ ] Root causes identified where possible.
- [ ] Corrective actions recorded.
- [ ] Original errors preserved.
- [ ] Results verified.

---

# 16. Phase 11 — Findings Analysis

This phase converts collected technical information into meaningful security findings.

Not every observation represents a vulnerability.

## 16.1 Observation vs. Finding

Example observation:

```text
SMB signing was reported as disabled on a lab workstation.
```

This is a technical observation.

A potential finding might be:

```text
SMB signing is not required on a host where the surrounding
network conditions may expose the system to SMB relay-related risks.
```

This requires further validation before it can be reported as a confirmed vulnerability.

## 16.2 Finding Classification

Use the following categories:

| Severity | General meaning |
|---|---|
| Critical | Severe security impact requiring immediate attention |
| High | Significant security exposure |
| Medium | Meaningful security weakness |
| Low | Limited security impact |
| Informational | Technical observation without confirmed vulnerability |
| Not a finding | No security issue established |

Severity must be justified using evidence, impact, exposure, and relevant compensating controls.

## 16.3 Findings Register

Create:

```text
09_Analysis/findings-register.md
```

Use:

```markdown
# Findings Register

## Finding NTA-001

- Title:
- Affected Asset:
- Protocol:
- Observation:
- Evidence Reference:
- Validation Method:
- Security Impact:
- Severity:
- Recommendation:
- Status:

## Finding NTA-002

- Title:
- Affected Asset:
- Protocol:
- Observation:
- Evidence Reference:
- Validation Method:
- Security Impact:
- Severity:
- Recommendation:
- Status:
```

Add only findings supported by the actual assessment.

If no vulnerabilities are confirmed, the report should state that no confirmed findings were identified within the tested scope. This does not prove that the environment has no vulnerabilities.

## 16.4 Example Recommendations

| Observation | Example recommendation |
|---|---|
| SMB signing not required | Evaluate and enforce SMB signing according to organizational requirements |
| SMBv1 enabled | Evaluate compatibility and disable SMBv1 where no longer required |
| Excessive share permissions | Apply least-privilege access controls |
| Weak password policy | Review password and account security policies |
| Unnecessary remote management exposure | Restrict remote management to authorized systems |
| Unnecessary SQL Server exposure | Limit network access to approved application and administration systems |

Recommendations must be adapted to the actual environment.

---

# 17. Phase 12 — Evidence Integrity

Evidence must be preserved in its original form.

Generate SHA-256 hashes for collected files.

Example:

```bash
sha256sum NTA-CAPSTONE-001/03_Discovery/smb-discovery.log
```

Generate an evidence manifest:

```bash
find NTA-CAPSTONE-001 \
-type f \
! -path "*/11_Integrity/evidence-sha256.txt" \
-exec sha256sum {} \; \
> NTA-CAPSTONE-001/11_Integrity/evidence-sha256.txt
```

The manifest can help detect whether files have changed after collection.

It does not independently establish the identity of the collector or the original collection time.

## 17.1 Evidence Handling Rules

- Preserve original logs.
- Keep original database exports.
- Create separate sanitized copies.
- Restrict access to raw evidence.
- Do not publish authentication secrets.
- Document evidence filenames.
- Maintain an integrity manifest.
- Avoid overwriting original files.

---

# 18. Phase 13 — Final Technical Report

Create:

```text
10_Report/technical-report.md
```

The report must include the following sections.

## 18.1 Executive Summary

Describe:

- Why the assessment was performed.
- What systems were included.
- Which protocols were reviewed.
- The general assessment outcome.
- The most important validated findings.

Do not include excessive technical details in this section.

## 18.2 Assessment Scope

Include:

- Organization.
- Assessment ID.
- Assessment date.
- Authorized target range.
- Domain.
- Tested services.
- Excluded systems.
- Authorization limitations.

## 18.3 Methodology

Describe the actual process:

1. Scope validation.
2. Environment preparation.
3. Target discovery.
4. Authentication validation.
5. SMB enumeration.
6. LDAP enumeration.
7. Service assessment.
8. Database review.
9. Evidence preservation.
10. Findings validation.

Do not claim that an activity was performed if it was not.

## 18.4 Technical Results

Present the observed results in organized tables.

Example:

| Asset | Protocol | Result | Evidence |
|---|---|---|---|
| `<authorized_target>` | SMB | Observed result | `shares.log` |
| `<domain_controller_fqdn>` | LDAP | Observed result | `users.log` |
| `<authorized_target>` | WinRM | Observed result | `connectivity.log` |

## 18.5 Findings

Include:

- Finding ID.
- Title.
- Affected asset.
- Severity.
- Observation.
- Evidence.
- Impact.
- Recommendation.
- Status.

## 18.6 Limitations

Document:

- Systems not reachable.
- Services not included.
- Accounts not available.
- Permission restrictions.
- Tests not performed.
- Environmental limitations.

## 18.7 Conclusion

Summarize:

- What was successfully assessed.
- Which risks were validated.
- Which recommendations should be prioritized.
- What requires additional assessment.

---

# 19. Final Project Submission Checklist

## Scope and Preparation

- [ ] Authorization document completed.
- [ ] Rules of engagement documented.
- [ ] Target range recorded.
- [ ] NetExec version recorded.
- [ ] Workspace created.

## Discovery and Authentication

- [ ] SMB discovery completed.
- [ ] Host inventory prepared.
- [ ] SMB authentication checked.
- [ ] LDAP authentication checked.
- [ ] Authentication matrix completed.

## Enumeration

- [ ] SMB host information reviewed.
- [ ] SMB shares enumerated.
- [ ] User information reviewed.
- [ ] Group information reviewed.
- [ ] Password policy reviewed where permitted.
- [ ] LDAP enumeration completed where permitted.
- [ ] WinRM checked where applicable.
- [ ] MSSQL checked where applicable.

## Modules and Database

- [ ] Module inventory prepared.
- [ ] Module options inspected.
- [ ] Module scope and side effects reviewed.
- [ ] SMB database inspected.
- [ ] LDAP database inspected.
- [ ] Host exports created.
- [ ] Share exports created.

## Analysis and Reporting

- [ ] Troubleshooting report prepared.
- [ ] Observations documented.
- [ ] Findings validated.
- [ ] Severity justified.
- [ ] Recommendations written.
- [ ] Limitations documented.
- [ ] Evidence preserved.
- [ ] Sensitive information sanitized.
- [ ] SHA-256 manifest created.
- [ ] Final technical report completed.

---

# 20. Final Knowledge Assessment

Answer these questions after completing the practical project.

### Question 1

What must be established before starting an authorized enumeration assessment?

A. A list of every available module.  
B. Authorization and target scope.  
C. Administrative access to every host.  
D. A database export.

### Question 2

What is the primary purpose of a NetExec workspace?

A. To bypass authentication.  
B. To organize assessment information.  
C. To modify network configuration.  
D. To disable logging.

### Question 3

What can SMB discovery identify?

A. Every device on the network.  
B. SMB-accessible hosts that respond to the operation.  
C. Every user password.  
D. Every Active Directory group.

### Question 4

Does successful authentication automatically indicate administrative privileges?

A. Yes.  
B. No.

### Question 5

Which protocol is primarily used to query Active Directory directory information?

A. SMB.  
B. LDAP.  
C. SSH.  
D. VNC.

### Question 6

What is the purpose of `--log`?

A. Delete database records.  
B. Save output associated with the current command.  
C. Disable progress output.  
D. Create a new workspace.

### Question 7

Which utility provides an interactive interface for NetExec database operations?

A. `nxcdb`  
B. `nxc-log`  
C. `nxc-export`  
D. `nxc-report`

### Question 8

What should be checked before executing a module?

A. Only its name.  
B. Its purpose, options, permissions, and potential side effects.  
C. Whether it produces colorful output.  
D. Whether it runs against every host.

### Question 9

Why should observations be validated before being classified as vulnerabilities?

A. All observations are automatically vulnerabilities.  
B. A technical observation does not always establish security impact.  
C. Validation is unnecessary.  
D. Reports do not require evidence.

### Question 10

What is the purpose of a SHA-256 evidence manifest?

A. To encrypt all collected data.  
B. To help detect file changes.  
C. To authenticate users.  
D. To modify the database.

### Question 11

What should happen to original evidence when a sanitized report is prepared?

A. Delete the original evidence.  
B. Overwrite the original files.  
C. Preserve originals and create separate sanitized copies.  
D. Publish the original files.

### Question 12

What should a professional technical report contain?

A. Only command history.  
B. Only IP addresses.  
C. Scope, methodology, results, findings, recommendations, and limitations.  
D. Only screenshots.

---

# 21. Answer Key

| Question | Correct answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | C |
| 12 | C |

---

# 22. Final Project Evaluation Rubric

The project can be evaluated using the following 100-point rubric.

| Evaluation Area | Points |
|---|---:|
| Scope and authorization | 10 |
| Environment preparation | 5 |
| Target discovery | 10 |
| Authentication validation | 10 |
| SMB enumeration | 15 |
| LDAP enumeration | 10 |
| Service assessment | 5 |
| Module review | 5 |
| Database and evidence management | 10 |
| Troubleshooting | 5 |
| Findings analysis | 5 |
| Final technical report | 10 |
| **Total** | **100** |

### Suggested Performance Levels

| Score | Level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Developing |
| Below 60 | Requires Additional Practice |

The score evaluates documentation, technical accuracy, scope compliance, and evidence quality—not the number of vulnerabilities discovered.

A well-executed assessment can legitimately identify no confirmed vulnerabilities.

---

# 23. Academy Completion

<badge color="success">Final Lesson — 58 of 58</badge>

You have reached the end of the NetExec Master Academy curriculum.

The academy has covered five major parts:

| Part | Subject |
|---|---|
| Part 01 | Introduction |
| Part 02 | Architecture |
| Part 03 | Protocols and Modules |
| Part 04 | Advanced Usage |
| Part 05 | Practical Labs |

You have progressed from understanding what NetExec is to designing and documenting a complete authorized assessment.

## Skills Developed

After completing the lessons and practical project, you should be able to:

- Understand NetExec's architecture and execution workflow.
- Work with SMB, LDAP, WinRM, MSSQL, SSH, RDP, VNC, and NFS concepts.
- Handle authorized authentication methods.
- Perform structured enumeration.
- Review modules and their options.
- Manage workspaces and protocol databases.
- Collect and interpret output.
- Troubleshoot common problems.
- Preserve assessment evidence.
- Produce structured technical reports.

## Recommended Next Steps

1. Complete the final project in your own isolated lab.
2. Repeat the assessment using a different authorized lab environment.
3. Compare your results across different Windows configurations.
4. Improve your reporting and evidence management.
5. Study Active Directory security fundamentals.
6. Explore defensive monitoring and remediation.
7. Build a portfolio containing sanitized reports and lab documentation.

---

## 24. References

1. NetExec Official Documentation — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Official Documentation — Enumerate Hosts  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-hosts

3. NetExec Official Documentation — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

4. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

5. NetExec Official Documentation — Logging  
   https://www.netexec.wiki/getting-started/log-your-results

6. NetExec Official Documentation — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

7. NetExec Official Repository  
   https://github.com/Pennyw0rth/NetExec

8. NetExec Official Releases  
   https://github.com/Pennyw0rth/NetExec/releases

---

**NetExec Master Academy**  
*Learn. Enumerate. Analyze. Document. Improve.*

**Curriculum Complete — 58 / 58 Lessons**

**Final Project: NTA-CAPSTONE-001**