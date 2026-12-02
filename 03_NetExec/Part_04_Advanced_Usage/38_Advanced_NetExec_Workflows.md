# Lesson 38 — Advanced NetExec Workflows

**Part:** 04 — Advanced Usage  
**Level:** Advanced  
**Tool:** NetExec (NXC)  
**Focus:** Workflow Design, Multi-Protocol Assessment, Result Correlation, Evidence Management

---

## 1. Overview

NetExec becomes significantly more useful when individual commands are organized into structured workflows.

A workflow is a repeatable sequence of assessment activities. Instead of executing unrelated commands, an operator follows a defined process:

1. Validate the assessment scope.
2. Identify the target systems.
3. Verify network connectivity.
4. Select the appropriate protocol.
5. Validate authorized credentials.
6. Perform controlled enumeration.
7. Correlate information from different protocols.
8. Store and export results.
9. Review findings and prepare evidence.

This lesson combines the concepts covered throughout Part 04 into practical assessment workflows.

The objective is not to execute as many commands as possible. It is to collect accurate, relevant, and reproducible information while respecting the defined scope.

### Important distinction

A successful authentication does not automatically mean that every operation is authorized or available.

For example:

- Successful SMB authentication does not guarantee administrative privileges.
- Successful LDAP authentication does not guarantee permission to read every directory attribute.
- Successful WinRM authentication does not guarantee remote command execution.
- Successful MSSQL authentication does not guarantee access to every database.

Always distinguish authentication, authorization, enumeration, and execution.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Design repeatable NetExec assessment workflows.
- Combine multiple protocol checks in a logical sequence.
- Select protocols according to the assessment objective.
- Validate credentials without unnecessary authentication attempts.
- Correlate SMB and LDAP enumeration results.
- Organize assessments using NetExec workspaces.
- Preserve command output and assessment evidence.
- Recognize and troubleshoot workflow failures.
- Produce a structured assessment report.

---

## 3. Understanding Workflow Design

A professional assessment should follow a predictable process.

### 3.1 The workflow lifecycle

A general NetExec assessment can be represented as:

```text
              Assessment Scope
                     |
                     v
              Target Validation
                     |
                     v
              Connectivity Check
                     |
                     v
               Protocol Selection
                     |
                     v
             Authentication Check
                     |
                     v
                 Enumeration
                     |
                     v
             Result Correlation
                     |
                     v
             Database / Workspace
                     |
                     v
              Evidence Collection
                     |
                     v
                 Reporting
```

Each stage depends on the results of the previous stage.

For example, performing LDAP enumeration against a system that is not reachable through the expected LDAP service is unlikely to produce useful results.

### 3.2 Define the assessment scope

Before executing any NetExec command, document:

- Authorized IP addresses and ranges.
- Authorized hostnames.
- Approved protocols.
- Approved credentials.
- Permitted enumeration activities.
- Assessment time window.
- Excluded systems.
- Reporting requirements.

Example scope:

| Property | Example |
|---|---|
| Assessment type | Internal network assessment |
| Target | `<authorized_target>` |
| Target range | `<authorized_target_range>` |
| Domain | `<lab_domain>` |
| Domain Controller | `<domain_controller_fqdn>` |
| Username | `<lab_username>` |
| Credential | `<lab_password>` |
| Permitted protocols | SMB, LDAP, WinRM |
| Environment | Isolated laboratory |

These values are placeholders. Replace them only with information explicitly authorized for your lab.

### 3.3 Identify the assessment objective

Different objectives require different workflows.

| Objective | Relevant protocol |
|---|---|
| Windows network enumeration | SMB |
| Active Directory information | LDAP |
| Windows remote management | WinRM |
| Database connectivity | MSSQL |
| Linux remote access | SSH |
| Remote desktop assessment | RDP |
| Network file exports | NFS |

Do not select a protocol simply because it is available. Select it because it answers a specific assessment question.

---

## 4. Workflow 1 — Initial Target Assessment

The first workflow establishes which authorized targets are available for further assessment.

### Step 1: Validate the target list

Prepare a target file containing only approved systems.

Example:

```text
<authorized_target>
<authorized_hostname>
```

Keep the target list separate from credential files and assessment notes.

### Step 2: Review available protocols

Check the installed NetExec version and available commands:

```bash
nxc --version
nxc --help
```

NetExec supports multiple protocols, including SMB, SSH, LDAP, FTP, WMI, WinRM, RDP, VNC, MSSQL, and NFS. Available functionality differs between protocols.

### Step 3: Review protocol-specific options

For example:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
```

This step is important because a general option does not necessarily exist for every protocol.

### Step 4: Perform an authorized SMB connectivity check

```bash
nxc smb <authorized_target>
```

Observe:

- Whether the target responds.
- Whether the SMB service is reachable.
- Whether the hostname is identified.
- Whether domain information is returned.
- Whether the connection fails or times out.

At this stage, the objective is basic service identification, not privilege assessment.

### Step 5: Record the result

Create a simple assessment record:

| Target | Protocol | Result | Next action |
|---|---|---|---|
| `<authorized_target>` | SMB | Reachable | Authentication check |
| `<authorized_hostname>` | SMB | Not tested | Verify DNS and connectivity |

**Expected outcome:** You have an initial understanding of which authorized targets can be assessed.

---

## 5. Workflow 2 — Controlled Authentication Assessment

Authentication is a separate stage from enumeration.

The objective is to verify whether an approved credential can authenticate to a specific service.

### Step 1: Select the protocol

For a Windows file-sharing service:

```bash
nxc smb <authorized_target>
```

For an Active Directory LDAP service:

```bash
nxc ldap <domain_controller_fqdn>
```

For Windows Remote Management:

```bash
nxc winrm <authorized_target>
```

### Step 2: Validate an approved username and password

SMB example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

LDAP example:

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

WinRM example:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

These examples perform individual credential checks. They are not instructions to test credentials against systems outside the approved scope.

### Step 3: Interpret authentication results

Record the result carefully.

| Result | Interpretation |
|---|---|
| Authentication successful | The service accepted the credentials |
| Authentication failed | The service rejected the credentials |
| Timeout | The connection did not complete within the expected time |
| Connection refused | The service is not accepting the connection |
| Access denied | The requested operation was not authorized |
| Name resolution failure | The target name could not be resolved |

A successful login should not be confused with administrative access.

### Step 4: Record the authentication context

Document:

- Target.
- Protocol.
- Account identifier.
- Authentication method.
- Timestamp.
- Authentication result.
- Any relevant error message.

Do not include plaintext passwords or reusable secret material in assessment reports.

---

## 6. Workflow 3 — SMB Enumeration

SMB is particularly useful for examining Windows file-sharing and domain-related information.

### Step 1: Identify the SMB environment

```bash
nxc smb <authorized_target>
```

Review the returned information.

Depending on the environment and available permissions, it may include:

- Hostname.
- Operating system information.
- Domain or workgroup.
- SMB signing information.
- SMB service details.

### Step 2: Enumerate shares

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

Review:

- Share names.
- Available access information.
- Administrative shares.
- Shared folders.
- Permission-related results.

Share visibility does not automatically mean that every file is accessible.

### Step 3: Examine domain users

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users
```

### Step 4: Examine domain groups

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --groups
```

### Step 5: Compare the results

Build a small inventory:

| Information | Result |
|---|---|
| Target hostname | `<authorized_hostname>` |
| Domain | `<lab_domain>` |
| Shares | Recorded |
| Users | Recorded |
| Groups | Recorded |
| Access limitations | Recorded |

**Expected outcome:** You have a structured overview of the SMB information available to the authorized account.

---

## 7. Workflow 4 — LDAP and Active Directory Context

LDAP provides directory-level information that complements SMB enumeration.

The purpose of this workflow is to understand the directory structure and compare information from different sources.

### Step 1: Connect to the Domain Controller

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

### Step 2: Enumerate users

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --users
```

### Step 3: Enumerate groups

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --groups
```

### Step 4: Enumerate computers

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --computers
```

### Step 5: Correlate SMB and LDAP results

Suppose SMB and LDAP both provide information about a domain account.

You can compare:

- Account names.
- Group membership information.
- Computer names.
- Domain naming information.
- Differences between the information returned by each protocol.

Example correlation table:

| Data source | Information | Purpose |
|---|---|---|
| SMB | Domain users | Windows network context |
| SMB | Domain groups | Group enumeration |
| LDAP | Directory users | Directory account information |
| LDAP | Directory groups | Directory group information |
| LDAP | Computers | Domain computer inventory |

### Why correlation matters

Different protocols expose different views of the same environment.

One source may provide information that another source does not.

Correlating results helps identify:

- Duplicate records.
- Inconsistent hostnames.
- Missing information.
- Differences in access permissions.
- Information that requires additional verification.

Do not assume that two records represent the same object simply because their names look similar. Use additional identifiers where available.

---

## 8. Workflow 5 — Multi-Protocol Assessment

A multi-protocol workflow combines several services while keeping each assessment activity separate.

Consider an authorized Windows laboratory containing:

- A Domain Controller.
- A Windows member server.
- A database server.
- A Linux server.

### Example assessment plan

| System | Protocol | Assessment objective |
|---|---|---|
| Domain Controller | SMB | Host and share information |
| Domain Controller | LDAP | Directory information |
| Windows Server | WinRM | Authentication and service availability |
| Database Server | MSSQL | Database connectivity |
| Linux Server | SSH | Authentication and remote service availability |

### SMB assessment

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

### LDAP assessment

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --users
```

### WinRM assessment

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

### MSSQL assessment

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

### SSH assessment

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Each command should be evaluated independently.

For example, an unsuccessful WinRM connection does not prove that SMB is unavailable. Different services have different ports, authentication requirements, and access controls.

### Multi-protocol result matrix

| Target | SMB | LDAP | WinRM | MSSQL | SSH |
|---|---|---|---|---|---|
| Domain Controller | Planned | Planned | N/A | N/A | N/A |
| Windows Server | Planned | N/A | Planned | N/A | N/A |
| Database Server | N/A | N/A | N/A | Planned | N/A |
| Linux Server | N/A | N/A | N/A | N/A | Planned |

Replace `Planned` with the actual assessment result after execution.

---

## 9. Workflow 6 — Workspace and Database Management

NetExec stores assessment information in its database.

Workspaces help separate different engagements or laboratory exercises.

This is important when working with multiple environments.

### Step 1: Open the database interface

```bash
nxcdb
```

### Step 2: Create a workspace

Inside the `nxcdb` interface:

```text
workspace create netexec_lab
```

### Step 3: List workspaces

```text
workspace list
```

### Step 4: Select the workspace

```text
workspace netexec_lab
```

### Step 5: Select a protocol database

```text
proto smb
```

### Step 6: Review available commands

```text
help
```

The database interface provides commands for reviewing stored information. Available commands can depend on the selected protocol database and installed version.

### Step 7: Return to the workspace level

```text
back
```

### Step 8: Export information

For example, an SMB share export can be performed from the relevant database context:

```text
export shares detailed shares.csv
```

Check the export help for the exact supported categories and formats:

```text
help export
```

### Workspace management principles

- Use separate workspaces for separate assessments.
- Avoid mixing unrelated laboratory environments.
- Verify the active workspace before executing commands.
- Export only the information required for the assessment.
- Protect database files and exported results.
- Treat stored credentials and authentication material as sensitive data.

---

## 10. Workflow 7 — Logging and Evidence Collection

A technically correct assessment should also be reproducible.

NetExec supports command-specific logging through `--log`.

### Step 1: Save command output

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares \
  --log smb_shares.log
```

The `--log` option writes the current command's output to the specified file.

### Step 2: Review general logging options

```bash
nxc --help
```

Relevant output options include:

| Option | Purpose |
|---|---|
| `--log` | Save the current command output |
| `--no-progress` | Disable the progress display |
| `--verbose` | Enable more detailed output |
| `--debug` | Enable debug-level information |

### Step 3: Organize evidence

A simple evidence directory might look like this:

```text
Assessment/
│
├── 01_Scope/
│   └── assessment_scope.md
│
├── 02_Authentication/
│   └── authentication_results.md
│
├── 03_SMB/
│   ├── smb_shares.log
│   └── smb_enumeration.md
│
├── 04_LDAP/
│   ├── ldap_users.log
│   └── ldap_groups.log
│
├── 05_Other_Protocols/
│   └── protocol_results.md
│
├── 06_Exports/
│   └── shares.csv
│
└── 07_Report/
    └── final_report.md
```

### Step 4: Protect assessment evidence

Assessment outputs can contain sensitive information.

Follow these practices:

- Do not commit credentials to Git repositories.
- Do not publish sensitive enumeration results.
- Restrict access to assessment folders.
- Remove unnecessary secrets from reports.
- Preserve original evidence when required.
- Follow the organization's retention policy.

---

## 11. Workflow 8 — Performance and Connection Management

Large assessments require careful resource management.

Before increasing concurrency, understand the target environment and the permitted assessment rate.

### General options

```bash
nxc --help
```

Important options include:

| Option | Description |
|---|---|
| `-t` | Number of concurrent threads |
| `--timeout` | Maximum timeout for each thread |
| `--jitter` | Random delay between authentication requests |

### Example

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -t 2 \
  --timeout 10
```

This example uses a small concurrency value and a bounded timeout.

### Performance considerations

High concurrency can cause:

- Increased resource consumption.
- More simultaneous network connections.
- Increased load on the target.
- Less predictable results.
- More connection failures in constrained environments.

A sensible assessment begins conservatively.

### Important: Jitter behavior

NetExec's jitter option controls delays between authentication requests. Its throttling behavior is applied per target, so it should not be interpreted as a single global delay across an entire target list.

Always review the current help output and credential documentation before using this option.

---

## 12. Workflow 9 — Troubleshooting and Failure Handling

A failed command should be treated as a diagnostic result, not automatically as evidence of a security weakness.

### Common situations

| Problem | Possible explanation | Suggested verification |
|---|---|---|
| Connection timeout | Network delay or filtering | Check routing and service reachability |
| Connection refused | Service unavailable | Verify service status |
| Authentication failure | Incorrect or unsupported credentials | Validate the approved account |
| Access denied | Insufficient permissions | Review the account's authorized access |
| DNS failure | Name resolution problem | Verify DNS configuration |
| LDAP failure | Directory service or configuration issue | Check the Domain Controller and LDAP connectivity |
| SMB failure | SMB service or protocol issue | Verify SMB availability |
| Unexpected output | Version or protocol differences | Check the installed version and help output |

### Troubleshooting sequence

```text
Command Failure
      |
      v
Check Command Syntax
      |
      v
Check Target Address
      |
      v
Check Name Resolution
      |
      v
Check Network Connectivity
      |
      v
Check Service Availability
      |
      v
Check Authentication
      |
      v
Check Authorization
      |
      v
Review Logs and Debug Output
```

### Enable verbose output

```bash
nxc --verbose smb <authorized_target>
```

### Enable debug output

```bash
nxc --debug smb <authorized_target>
```

Use detailed diagnostic output when needed. Avoid sharing logs publicly without reviewing them for sensitive information.

---

## 13. Complete Workflow — Putting Everything Together

The following example demonstrates how the earlier concepts fit into one assessment.

### Scenario

You have permission to assess a small Windows laboratory.

The environment contains:

- One Domain Controller.
- One Windows member server.
- One approved laboratory account.
- SMB and LDAP services within the assessment scope.

### Phase 1: Preparation

Record the scope and validate the target identifiers.

```bash
nxc --version
nxc --help
```

### Phase 2: SMB service identification

```bash
nxc smb <authorized_target>
```

Record the hostname, domain information, and connection result.

### Phase 3: SMB authentication

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Record the authentication result.

### Phase 4: SMB enumeration

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares \
  --log smb_shares.log
```

### Phase 5: LDAP authentication

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

### Phase 6: LDAP enumeration

```bash
nxc ldap <domain_controller_fqdn> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --users \
  --log ldap_users.log
```

### Phase 7: Result correlation

Compare:

- SMB host information.
- SMB share information.
- LDAP user information.
- Domain information.
- Authentication results.

Record any differences and identify information that requires further validation.

### Phase 8: Database review

```bash
nxcdb
```

Select the assessment workspace and review the relevant protocol database.

### Phase 9: Reporting

Prepare a report containing:

1. Assessment scope.
2. Target inventory.
3. Protocols examined.
4. Authentication results.
5. Enumeration results.
6. Limitations and failed checks.
7. Evidence references.
8. Recommendations.

### Expected result

At the end of the workflow, you should have a reproducible assessment record rather than a collection of unrelated terminal commands.

---

## 14. Practical Exercises

Complete these exercises in an isolated laboratory or another explicitly authorized environment.

### Exercise 1 — Workflow Planning

Create an assessment plan containing:

- One authorized target.
- One protocol.
- One assessment objective.
- One approved account.
- One evidence destination.

Explain why you selected the protocol.

### Exercise 2 — SMB Assessment

Perform the following activities:

1. Identify the SMB service.
2. Validate the approved account.
3. Enumerate available shares.
4. Save the command output.
5. Record any access limitations.

### Exercise 3 — LDAP Assessment

Perform the following activities:

1. Connect to the laboratory Domain Controller.
2. Validate the approved account.
3. Enumerate users.
4. Enumerate groups.
5. Compare the results with available SMB information.

### Exercise 4 — Workspace Management

1. Open `nxcdb`.
2. Create a workspace named `academy_assessment`.
3. Select the SMB database.
4. Review available database commands.
5. Export an appropriate result.
6. Return to the workspace level.

### Exercise 5 — Troubleshooting

Using a deliberately unavailable laboratory service:

1. Observe the connection result.
2. Identify the error category.
3. Enable verbose output.
4. Explain the likely cause.
5. Document what you verified.

Do not intentionally disrupt systems or test outside your authorized scope.

### Exercise 6 — Final Assessment Report

Create a Markdown report containing:

- Scope.
- Target inventory.
- Protocol results.
- Authentication results.
- Enumeration findings.
- Evidence files.
- Limitations.
- Conclusion.

---

## 15. Knowledge Check

**Question 1:** Why should an assessment begin with scope validation?

A. To increase thread count.  
B. To ensure only authorized systems and activities are included.  
C. To bypass authentication.  
D. To disable logging.

**Question 2:** Does successful SMB authentication automatically guarantee administrative privileges?

A. Yes.  
B. No.

**Question 3:** Which NetExec interface is used to interact with its backend database?

A. `nxcdb`  
B. `nxcsql`  
C. `nxcadmin`  
D. `nxcworkspace`

**Question 4:** Which option saves the current command output to a custom file?

A. `--debug`  
B. `--timeout`  
C. `--log`  
D. `--jitter`

**Question 5:** Why should SMB and LDAP results be correlated?

A. They always return identical information.  
B. They provide different views of the environment that can complement one another.  
C. LDAP replaces SMB.  
D. It automatically grants additional privileges.

**Question 6:** What should you investigate first when a connection times out?

A. Immediately change the credentials.  
B. Check connectivity, service availability, and timeout conditions.  
C. Delete the workspace.  
D. Increase every thread setting.

**Question 7:** What is the primary purpose of a NetExec workspace?

A. To separate assessment data.  
B. To change the target operating system.  
C. To bypass network filtering.  
D. To modify user permissions.

---

## 16. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A |

---

## 17. Key Takeaways

- A structured workflow is more reliable than executing unrelated commands.
- Assessment scope must be established before testing.
- Protocol selection should follow the assessment objective.
- Authentication and authorization are different concepts.
- SMB and LDAP provide complementary information.
- Multi-protocol results should be correlated carefully.
- Workspaces help separate assessment environments.
- Logging and evidence management support reproducibility.
- Concurrency and timeout settings should be adjusted conservatively.
- Failed connections require investigation rather than assumptions.
- Every finding should be supported by recorded evidence.

---

## 18. Part 04 Completion

You have now completed **Part 04 — Advanced Usage**.

This part covered:

- Target specification.
- Credential handling.
- Password authentication.
- Hash authentication.
- Kerberos authentication.
- Domain and local authentication.
- SMB enumeration.
- Share enumeration.
- User and group enumeration.
- Session enumeration.
- Password policy enumeration.
- LDAP enumeration workflows.
- Domain information gathering.
- Workspaces and databases.
- Output formatting.
- Threads and connection management.
- Advanced NetExec workflows.

The next part moves from theoretical understanding into practical laboratory exercises.

---

## 19. Next Lesson

**Lesson 39 — Setting Up NetExec Lab**

You will prepare an isolated laboratory environment, review its components, install and verify NetExec, and establish the foundation for the practical exercises in Part 05.

---

## 20. References

1. NetExec Official Documentation — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
2. NetExec Official Documentation — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
3. NetExec Official Documentation — Database General Usage: https://www.netexec.wiki/getting-started/database-general-usage
4. NetExec Official Documentation — Logging: https://www.netexec.wiki/getting-started/log-your-results
5. NetExec Official Documentation — Using Modules: https://www.netexec.wiki/getting-started/using-modules
6. Kali Linux Tools — NetExec: https://www.kali.org/tools/netexec/
7. NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec

---

**NetExec Master Academy**  
**Part 04 — Advanced Usage**  
**Lesson 38 — Advanced NetExec Workflows**

*Learn the workflow. Understand the evidence. Validate every result.*