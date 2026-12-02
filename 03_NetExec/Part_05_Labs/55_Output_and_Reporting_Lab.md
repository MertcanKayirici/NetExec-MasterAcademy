# Lesson 55 — Output and Reporting Lab

## 1. Overview

NetExec produces information during authentication checks, protocol enumeration, module execution, and other authorized security assessment activities.

Understanding this output is only the first step. A professional assessment also requires collecting evidence, preserving relevant details, organizing results, and preparing a report that another technical professional can understand and verify.

This lesson focuses on:

- Understanding NetExec console output.
- Using verbose and debug modes.
- Controlling progress display.
- Saving command output to log files.
- Distinguishing command logs from database exports.
- Organizing and sanitizing assessment evidence.
- Preparing a structured technical report.

**Lab scope:** All exercises must be performed against systems you own or are explicitly authorized to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Interpret common NetExec output indicators.
2. Understand the difference between normal, verbose, and debug output.
3. Use `--no-progress` when progress visualization is unnecessary.
4. Save command output using `--log`.
5. Explain the difference between NetExec logging and `nxcdb` exports.
6. Organize assessment evidence.
7. Protect sensitive information in logs and reports.
8. Produce a concise technical findings report.

---

## 3. Understanding NetExec Console Output

NetExec uses structured console output to communicate information about targets, protocols, authentication attempts, and execution results.

A typical output line may contain:

- Timestamp.
- Severity or status indicator.
- Protocol information.
- Target address.
- Port.
- Hostname.
- Authentication or enumeration result.

The exact layout depends on the protocol, operation, and NetExec version.

### 3.1 Common Output Indicators

NetExec's logging interface includes methods such as `display`, `success`, `fail`, `highlight`, `info`, `debug`, and `error`.

The following table explains their general meaning:

| Indicator | General meaning |
|---|---|
| `[*]` | Informational or operational message |
| `[+]` | Successful operation |
| `[-]` | Failed operation or unsuccessful check |
| `[!]` | Important warning or highlighted information |
| `ERROR` | Critical error information |
| `INFO` | Additional operational information |
| `DEBUG` | Detailed diagnostic information |

**Important:** These indicators are not a universal status system for every protocol. Interpret each line in its context rather than assuming that one symbol represents the same result in every situation.

### 3.2 Authentication Results

A successful authentication result indicates that the supplied credentials were accepted by the target service.

It does not automatically mean that the account has administrative privileges.

For example, an SMB result may indicate a successful login and provide additional information about the account's access level.

The `Pwn3d!` indicator is associated with particular privilege or execution-capability checks. Its meaning depends on the protocol and should not be interpreted as a universal indicator of complete system compromise.

### 3.3 Host and Service Information

Depending on the protocol, NetExec may display information such as:

- Target IP address.
- Hostname.
- Domain information.
- Operating system information.
- Service and port information.
- Signing or security configuration.
- Authentication results.

When analyzing output, distinguish between:

1. **Observed facts:** Directly reported by NetExec.
2. **Interpretations:** Conclusions drawn from those facts.
3. **Unverified assumptions:** Information that requires additional validation.

A professional report should never present an assumption as a confirmed finding.

---

## 4. Verbose and Debug Modes

NetExec provides options for increasing the amount of information displayed during execution.

### 4.1 Normal Output

A normal execution uses the default output configuration.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Use normal output when:

- Performing routine checks.
- Reviewing authentication results.
- Running a known workflow.
- Collecting concise operational evidence.

### 4.2 Verbose Mode

The `--verbose` option enables additional informational messages.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Verbose mode is useful when you need more context about the operation without enabling the most detailed diagnostic output.

Use it when:

- Investigating unexpected behavior.
- Understanding additional connection information.
- Reviewing operational steps.
- Comparing results between attempts.

### 4.3 Debug Mode

The `--debug` option enables detailed diagnostic information.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Debug output can contain information about:

- Internal execution steps.
- Protocol initialization.
- Connection handling.
- Module loading.
- Exceptions and diagnostic details.
- Runtime configuration.

Use debug mode when investigating technical problems that cannot be explained by normal or verbose output.

**Security consideration:** Debug logs may expose internal paths, host information, configuration details, or other sensitive information. Protect them accordingly.

### 4.4 Comparing Output Modes

| Mode | Option | Purpose |
|---|---|---|
| Normal | No additional flag | Routine results |
| Verbose | `--verbose` | Additional informational output |
| Debug | `--debug` | Detailed diagnostics |

These options increase the amount of information available. They do not guarantee that a connection or operation will succeed.

---

## 5. Controlling Progress Display

NetExec can display progress information when processing multiple targets.

The `--no-progress` option disables the progress visualization.

Example:

```bash
nxc smb <authorized_target_range> -u <lab_username> -p <lab_password> --no-progress
```

This can be useful when:

- Running commands in environments where progress visualization is unnecessary.
- Capturing output for automated processing.
- Working with terminal environments that do not display interactive progress cleanly.
- Reviewing output without a progress bar.

**Important:** `--no-progress` does not disable logging, suppress all output, or change the authentication result. It controls progress visualization.

---

## 6. Saving Output to Log Files

NetExec supports two approaches to logging.

### 6.1 Command-Specific Logging

Use `--log` to save the output associated with the current command to a specified file.

Syntax:

```bash
nxc <protocol> <target(s)> --log <output_file>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log smb-assessment.log
```

This approach is useful when you want to preserve the output of a particular operation.

You can choose a dedicated file for each assessment activity:

```text
evidence/
├── smb-authentication.log
├── smb-enumeration.log
├── ldap-enumeration.log
└── winrm-connection.log
```

The output path is controlled by the file argument supplied to `--log`.

### 6.2 Global Logging Through Configuration

NetExec also supports logging through its configuration file.

The relevant setting is:

```ini
log_mode = True
```

When enabled, NetExec logs its output globally rather than requiring a separate `--log` argument for each command.

The configuration file is normally located at:

```text
~/.nxc/nxc.conf
```

The default NetExec data directory is:

```text
~/.nxc/
```

Global logging is useful when you want to maintain a broader record of NetExec activity.

### 6.3 Using Both Logging Methods

The two logging approaches can be enabled together.

For example:

- Global logging records general NetExec activity.
- `--log` records the current command in a dedicated file.

This provides separate logging destinations for different purposes.

### 6.4 Logging Best Practices

Follow these practices:

1. Use descriptive filenames.
2. Separate evidence by assessment activity.
3. Include assessment identifiers in directory names.
4. Avoid placing sensitive logs in public repositories.
5. Restrict access to raw evidence.
6. Preserve original evidence before sanitizing copies.
7. Record the command, time, target, and assessment scope.
8. Avoid modifying original evidence after collection.

---

## 7. Command Logging vs. Database Export

NetExec has two different mechanisms for retaining and retrieving information.

They serve different purposes and should not be confused.

### 7.1 Command Logging

Command logging records output associated with NetExec execution.

Examples include:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log smb-results.log
```

The primary purpose is to preserve execution output.

### 7.2 Database Export

NetExec also stores information in its protocol-specific databases.

The `nxcdb` utility provides an interface for interacting with this stored information.

For example:

```bash
nxcdb
```

Within the database interface, you can inspect available commands:

```text
help
```

You can select a protocol context:

```text
proto smb
```

You can return from that context:

```text
back
```

Previously collected information can be exported using database commands.

Examples:

```text
export hosts simple hosts.csv
export hosts detailed hosts-detailed.csv
export shares detailed shares.csv
export hosts signing signing-hosts.txt
```

The exact available export types depend on the current NetExec database implementation.

### 7.3 Comparison

| Feature | Command logging | Database export |
|---|---|---|
| Primary purpose | Preserve command output | Retrieve stored assessment data |
| Interface | `nxc` command | `nxcdb` |
| Typical result | Log file | CSV or text export |
| Data source | Current command execution | NetExec database |
| Useful for | Execution evidence | Structured analysis and reporting |

A database export is not necessarily a complete transcript of the original command execution.

Likewise, a command log is not a replacement for structured database records.

For a complete assessment record, both can be useful.

---

## 8. Evidence Organization

A professional assessment should have a predictable evidence structure.

A recommended structure is:

```text
NetExec_Assessment/
│
├── 01_Scope/
│   ├── authorized-targets.txt
│   └── assessment-notes.md
│
├── 02_Raw_Logs/
│   ├── smb/
│   │   ├── authentication.log
│   │   └── enumeration.log
│   │
│   ├── ldap/
│   │   └── enumeration.log
│   │
│   └── winrm/
│       └── connection.log
│
├── 03_Database_Exports/
│   ├── hosts.csv
│   ├── shares.csv
│   └── signing-hosts.txt
│
├── 04_Analysis/
│   ├── observations.md
│   └── validated-findings.md
│
├── 05_Sanitized_Evidence/
│   └── sanitized-results.md
│
└── 06_Report/
    └── technical-report.md
```

### 8.1 Raw Evidence

Raw evidence is the original information collected during the assessment.

Examples:

- Original NetExec logs.
- Database exports.
- Relevant command records.
- Timestamps.
- Target information.

Keep raw evidence separate from edited or sanitized material.

### 8.2 Analysis Notes

Analysis notes should explain what the collected evidence means.

For example:

```text
Observation:
SMB signing was reported as disabled on an authorized lab host.

Evidence:
The SMB enumeration output recorded the signing status.

Interpretation:
The host may be exposed to certain network-level security risks,
depending on the network environment and other controls.

Validation:
Additional assessment is required before assigning a final risk rating.
```

This structure separates an observation from its interpretation.

### 8.3 Sanitized Evidence

Assessment logs can contain sensitive information.

Before sharing evidence, review it for:

- Passwords.
- NTLM hashes.
- Kerberos tickets.
- Authentication tokens.
- Private keys.
- Internal hostnames.
- Internal IP addresses.
- Usernames and other identifying information.

Do not publish raw authentication material in public reports, Git repositories, screenshots, or discussion forums.

Maintain the original evidence in a restricted location and create a separate sanitized copy for distribution.

---

## 9. Building a Technical Report

A technical report should be understandable to both technical reviewers and assessment stakeholders.

A useful structure is:

### 9.1 Executive Summary

Describe the assessment objective, scope, and overall result.

Example:

```text
The assessment evaluated selected services on authorized lab systems.

The work focused on SMB and LDAP enumeration, authentication behavior,
and the organization of collected evidence.

The results are documented in the technical findings section.
```

### 9.2 Assessment Scope

Document:

- Assessment identifier.
- Authorized target range.
- Assessment date.
- Protocols evaluated.
- Testing limitations.
- Authorization reference, where appropriate.

### 9.3 Methodology

Explain the general process used.

Example:

1. Confirm the authorized target scope.
2. Perform protocol connectivity checks.
3. Review authentication behavior.
4. Perform permitted enumeration.
5. Preserve command output.
6. Review database records.
7. Validate observations.
8. Prepare sanitized evidence.

### 9.4 Findings

Each finding should contain:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short description |
| Affected asset | Relevant target |
| Severity | Risk rating |
| Observation | What was directly observed |
| Evidence | Supporting log or export |
| Impact | Potential consequence |
| Recommendation | Suggested remediation |
| Status | Open, resolved, or accepted |

Do not assign a high severity rating simply because a command returned a successful result. Risk must be evaluated using the actual security implications.

### 9.5 Recommendations

Recommendations should be practical and connected to the observed issue.

For example:

| Observation | Example recommendation |
|---|---|
| SMB signing is disabled | Evaluate and enforce SMB signing where appropriate |
| Excessive share permissions | Apply least-privilege access controls |
| Weak account security configuration | Review password and authentication policies |
| Unnecessary remote management exposure | Restrict access to authorized management systems |

### 9.6 Evidence References

Use evidence identifiers instead of embedding large raw logs directly into the report.

Example:

```text
Finding: NETEXEC-001
Evidence ID: EVD-SMB-001
Source: 02_Raw_Logs/smb/enumeration.log
Target: <authorized_target>
Collection date: <assessment_date>
```

This makes findings easier to verify and maintain.

---

## 10. Practical Lab

### Lab Environment

Use an authorized lab machine with NetExec installed.

Required placeholders:

```text
Target: <authorized_target>
Username: <lab_username>
Password: <lab_password>
```

Create an evidence directory:

```bash
mkdir -p NetExec_Assessment/02_Raw_Logs
mkdir -p NetExec_Assessment/03_Database_Exports
mkdir -p NetExec_Assessment/04_Analysis
mkdir -p NetExec_Assessment/05_Sanitized_Evidence
mkdir -p NetExec_Assessment/06_Report
```

### Exercise 1 — Normal Output

Run a basic SMB authentication check:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Tasks:

1. Identify the target address.
2. Identify the protocol.
3. Identify the authentication result.
4. Determine whether the output reports additional privilege information.
5. Record the observation.

### Exercise 2 — Verbose Output

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Tasks:

1. Compare the result with normal output.
2. Identify additional informational messages.
3. Record whether the extra information helps explain the operation.

### Exercise 3 — Debug Output

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Tasks:

1. Identify diagnostic messages.
2. Look for protocol initialization information.
3. Identify any errors or exceptions, if present.
4. Explain why debug output should be protected.

### Exercise 4 — Disable Progress Visualization

Use:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --no-progress
```

Tasks:

1. Observe the terminal output.
2. Compare the progress visualization with the previous execution.
3. Explain what `--no-progress` changes.
4. Explain what it does not change.

### Exercise 5 — Save Command Output

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log NetExec_Assessment/02_Raw_Logs/smb-authentication.log
```

Tasks:

1. Locate the generated log file.
2. Inspect its contents.
3. Record the command used.
4. Preserve the original file.

### Exercise 6 — Export Database Information

Start the database interface:

```bash
nxcdb
```

Inspect the available commands:

```text
help
```

Select the SMB context:

```text
proto smb
```

Where records are available, perform the following exports:

```text
export hosts simple NetExec_Assessment/03_Database_Exports/hosts.csv
export shares detailed NetExec_Assessment/03_Database_Exports/shares.csv
```

Tasks:

1. Identify the exported files.
2. Inspect their structure.
3. Compare the exported records with the command log.
4. Explain why the two sources may contain different information.

### Exercise 7 — Write an Assessment Observation

Create:

```text
NetExec_Assessment/04_Analysis/observations.md
```

Use the following structure:

```markdown
# Assessment Observations

## Observation 001

- Target: <authorized_target>
- Protocol: SMB
- Collection Method: NetExec
- Evidence File: authentication.log
- Observation:
- Interpretation:
- Validation Required:
- Recommendation:
```

Only include information that was actually observed in your lab.

### Exercise 8 — Prepare a Sanitized Report

Create a copy of the relevant evidence.

Review it for sensitive information before sharing.

Create:

```text
NetExec_Assessment/06_Report/technical-report.md
```

Include:

1. Executive summary.
2. Assessment scope.
3. Methodology.
4. Findings.
5. Recommendations.
6. Evidence references.

Do not include passwords, hashes, tickets, or other authentication secrets in the report.

---

## 11. Troubleshooting

| Problem | Possible explanation | Suggested action |
|---|---|---|
| No log file appears | Incorrect path or insufficient write permissions | Verify the destination directory and permissions |
| Output is too detailed | Debug mode is enabled | Review the command options |
| Progress visualization is distracting | Progress display is enabled | Use `--no-progress` |
| Database export is empty | No matching records are stored in the selected workspace or protocol database | Verify the workspace and database context |
| Log contains sensitive information | Raw output includes authentication or internal data | Restrict access and create a sanitized copy |
| Output differs between executions | Target state, network conditions, or tool version changed | Record execution context and compare evidence |

---

## 12. Knowledge Check

**Question 1:** Which option enables additional informational output?

A. `--debug`  
B. `--verbose`  
C. `--no-progress`  
D. `--log`

**Question 2:** Which option enables detailed diagnostic output?

A. `--debug`  
B. `--verbose`  
C. `--log`  
D. `--version`

**Question 3:** What does `--no-progress` do?

A. Disables all output.  
B. Disables database storage.  
C. Disables progress visualization.  
D. Disables authentication.

**Question 4:** What is the purpose of `--log`?

A. Delete previous logs.  
B. Save output associated with the current command to a file.  
C. Export every database record.  
D. Change the active workspace.

**Question 5:** Which tool provides an interactive interface for NetExec database records?

A. `nxc-log`  
B. `nxc-export`  
C. `nxcdb`  
D. `nxc-report`

**Question 6:** Why should raw evidence be preserved separately from sanitized evidence?

A. To make logs larger.  
B. To maintain the original evidence while allowing safe sharing of a reviewed copy.  
C. To avoid documenting the assessment.  
D. To remove all historical information.

**Question 7:** Does successful authentication automatically prove administrative privileges?

A. Yes.  
B. No.

**Question 8:** What should a technical finding contain?

A. Only a command.  
B. Only an IP address.  
C. Observation, evidence, impact, and recommendation.  
D. Only a screenshot.

---

## 13. Answer Key

| Question | Correct answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | C |

---

## 14. Key Takeaways

- NetExec output contains operational and diagnostic information.
- `--verbose` provides additional informational messages.
- `--debug` provides more detailed diagnostic information.
- `--no-progress` disables progress visualization.
- `--log` saves the current command's output to a specified file.
- Global logging can be enabled through `log_mode = True`.
- `nxcdb` provides access to structured database records and exports.
- Command logs and database exports serve different purposes.
- Raw evidence should be preserved separately from sanitized copies.
- Reports must distinguish observed facts from interpretations.
- Sensitive authentication material must be protected.

---

## 15. Next Lesson

**Lesson 56 — Troubleshooting Lab**

The next lesson will focus on diagnosing common NetExec problems, including:

- Installation and dependency issues.
- Network connectivity failures.
- Authentication errors.
- Protocol-specific connection problems.
- Database and workspace issues.
- Module loading problems.
- Debugging methodology.

---

## 16. References

1. NetExec Official Wiki — Logging  
   https://www.netexec.wiki/getting-started/log-your-results

2. NetExec Official Repository — Main Execution Logic  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

3. NetExec Official Repository — Example Module and Logging Methods  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/example_module.py

4. NetExec Official Wiki — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

5. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

---

**NetExec Master Academy**  
*Learn. Enumerate. Analyze. Document.*

**Part 05 — Practical Labs**  
**Lesson 55 of 58**