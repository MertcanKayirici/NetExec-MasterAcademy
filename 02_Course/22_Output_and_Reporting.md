# 22 - Output and Reporting

> **NetExec Master Academy — Course 22**

---

## 1. Introduction

NetExec produces output during authentication, enumeration, command execution, and other protocol operations.

Understanding this output is essential for interpreting assessment results and documenting findings accurately.

Output and reporting are important because they help users:

- Understand operation results.
- Identify successful and failed authentication attempts.
- Review discovered services and systems.
- Preserve assessment evidence.
- Export collected information.
- Prepare structured technical reports.
- Maintain an accurate record of performed operations.

NetExec provides several ways to manage output, including terminal messages, file logging, database storage, and database exports.

This lesson explains how to interpret NetExec output, configure logging, organize evidence, and prepare assessment reports.

All examples are intended for authorized security assessments and training environments.

---

## 2. Understanding NetExec Output

NetExec displays information in a structured format.

Output generally contains information about the protocol, target, port, hostname, and operation result.

### 2.1 General Output Structure

A simplified output format:

```text
PROTOCOL  TARGET  PORT  HOSTNAME  [STATUS] MESSAGE
```

Example:

```text
SMB  192.0.2.10  445  SERVER01  [+] LAB\lab_user:LabPassword123!
```

The fields represent:

| Field | Description |
|---|---|
| PROTOCOL | Protocol used for the operation |
| TARGET | Target IP address or hostname |
| PORT | Service port |
| HOSTNAME | Identified target hostname |
| STATUS | Result or operation indicator |
| MESSAGE | Additional information |

The exact output format can vary by protocol and operation.

### 2.2 Protocol Identification

The protocol prefix identifies the service being accessed.

Examples:

```text
SMB
LDAP
SSH
RDP
WINRM
MSSQL
```

This helps distinguish results when working with multiple protocols.

### 2.3 Target Identification

The target field identifies the system being assessed.

Example:

```text
192.0.2.10
```

Depending on the operation, NetExec may also display the hostname or domain information.

### 2.4 Port Identification

The port field identifies the service endpoint used for the connection.

Examples:

| Protocol | Common Port |
|---|---:|
| SMB | 445 |
| SSH | 22 |
| LDAP | 389 |
| WinRM | 5985 |
| RDP | 3389 |
| MSSQL | 1433 |

Custom service configurations may use different ports.

---

## 3. NetExec Status Indicators

NetExec uses status indicators to communicate operation results.

These indicators help users quickly identify important events.

### 3.1 Common Indicators

| Indicator | General Meaning |
|---|---|
| `[*]` | Informational message |
| `[+]` | Successful operation or positive result |
| `[-]` | Failed operation or negative result |
| `[!]` | Warning or important condition |
| `(Pwn3d!)` | Protocol-specific administrative or execution capability indicator |

The meaning of a message should always be interpreted in its protocol context.

### 3.2 Informational Messages

Example:

```text
SMB  192.0.2.10  445  SERVER01  [*] Windows Server
```

An informational message provides context about the target or operation.

It does not necessarily indicate successful authentication.

### 3.3 Successful Results

Example:

```text
SMB  192.0.2.10  445  SERVER01  [+] LAB\lab_user
```

A positive indicator generally means that the reported operation succeeded.

The exact meaning depends on the operation being performed.

### 3.4 Failed Results

Example:

```text
SMB  192.0.2.10  445  SERVER01  [-] LAB\lab_user: STATUS_LOGON_FAILURE
```

A negative indicator can represent an authentication failure, inaccessible resource, or another unsuccessful operation.

The accompanying message should be reviewed to understand the cause.

### 3.5 Warning Messages

Example:

```text
SMB  192.0.2.10  445  SERVER01  [!] Connection warning
```

Warnings indicate conditions that may affect the operation.

They should not automatically be interpreted as successful or failed authentication.

---

## 4. Understanding Authentication Results

Authentication testing is one of NetExec's primary functions.

It is important to distinguish between a successful login and administrative access.

### 4.1 Successful Authentication

Example:

```text
SMB  192.0.2.10  445  SERVER01  [+] LAB\lab_user:LabPassword123!
```

This indicates that the supplied credentials were accepted by the target service.

It does not automatically mean that the account has administrative privileges.

### 4.2 Failed Authentication

Example:

```text
SMB  192.0.2.10  445  SERVER01  [-] LAB\lab_user: STATUS_LOGON_FAILURE
```

This indicates that authentication was unsuccessful.

Possible explanations include:

- Incorrect credentials
- Account restrictions
- Authentication policy requirements
- Account lockout
- Domain or local authentication mismatch

### 4.3 Administrative Access Indicators

NetExec may display:

```text
(Pwn3d!)
```

This indicator is protocol-specific.

It can represent administrative or remote execution capability, depending on the protocol.

For example:

- SMB: Indicates administrative access recognized by the SMB implementation.
- WinRM: Indicates the supported remote command-execution capability.
- SSH: Indicates root access.
- RDP: Indicates the supported command-execution capability.

Do not assume that the indicator has identical meaning across every protocol.

### 4.4 Important Distinction

Consider the following results:

```text
[+] LAB\lab_user
```

And:

```text
[+] LAB\administrator (Pwn3d!)
```

The first indicates successful authentication.

The second indicates successful authentication with an additional protocol-specific privilege or capability result.

A valid credential is not automatically an administrative credential.

---

## 5. Enumeration Output

Enumeration operations collect information about the target environment.

The output depends on the protocol and the selected enumeration option.

### 5.1 SMB Enumeration

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

Possible output:

```text
SMB  192.0.2.10  445  SERVER01  [+] Share: Public
SMB  192.0.2.10  445  SERVER01  [+] Share: Documents
```

The output provides information about discovered shares.

### 5.2 LDAP Enumeration

Example:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --users
```

The output may contain:

- Usernames
- Distinguished Names
- Account information
- Domain-related attributes

### 5.3 SSH Authentication

Example:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

The output can include:

- SSH server identification
- Target information
- Authentication results

### 5.4 Interpreting Enumeration Results

When reviewing enumeration output, identify:

1. The protocol used.
2. The target system.
3. The operation performed.
4. The information collected.
5. Any access restrictions.
6. Whether the result requires additional verification.

Do not treat every discovered item as a confirmed security vulnerability.

---

## 6. Command Execution Output

NetExec supports remote command execution through several protocols.

The output normally contains the execution result and, when available, the returned command output.

### 6.1 Example

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Example output:

```text
SMB  192.0.2.10  445  SERVER01  [+] Executed command
LAB\administrator
```

The first line indicates that the command was executed.

The following line contains the command output.

### 6.2 Execution Result vs Authentication Result

These are different events.

| Result | Meaning |
|---|---|
| Successful authentication | Credentials were accepted |
| Successful command execution | The requested command ran |
| Command output | Information returned by the command |
| Administrative indicator | Additional privilege or capability information |

A successful authentication does not guarantee that every requested command will execute successfully.

### 6.3 Empty Command Output

A command can execute without returning visible output.

Possible explanations include:

- The command does not produce output.
- The operation completed without displaying information.
- Output redirection was used.
- The command encountered an execution problem.
- The protocol did not return the expected output.

Review the execution result and command behavior before concluding that the operation failed.

---

## 7. Output Verbosity

NetExec provides options for controlling the amount of output displayed.

These options are useful when troubleshooting or reviewing detailed behavior.

### 7.1 Normal Output

Normal execution displays the standard operational messages.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

### 7.2 Verbose Output

The `--verbose` option enables more detailed operational output.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Verbose output is useful when additional operational information is required.

### 7.3 Debug Output

The `--debug` option enables debug-level information.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Debug output is particularly useful for troubleshooting.

It may contain implementation details that are not normally displayed.

### 7.4 Verbosity Comparison

| Option | Purpose |
|---|---|
| Default | Standard output |
| `--verbose` | More detailed operational information |
| `--debug` | Debug-level information |

Use the lowest level of verbosity that provides enough information for the task.

---

## 8. Logging NetExec Results

Logging allows users to preserve NetExec output in files.

NetExec supports two documented logging approaches.

### 8.1 Command-Specific Logging

The `--log` option writes the output of the current command to a specified file.

General command structure:

```bash
nxc <protocol> <authorized_target> --log <log_file>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log smb_assessment.log
```

This method is useful when only one operation needs to be recorded.

### 8.2 Global Logging

NetExec also supports global logging through its configuration file.

The configuration file is commonly located at:

```text
~/.nxc/nxc.conf
```

The following setting enables global logging:

```ini
log_mode = True
```

When enabled, NetExec logs output according to its global logging configuration.

### 8.3 Global vs Command-Specific Logging

| Method | Configuration | Scope |
|---|---|---|
| Command-specific | `--log <file>` | Current command |
| Global | `log_mode = True` | All applicable operations |

Both methods can be used together.

If both are enabled, output can be recorded in separate files.

### 8.4 Logging Workflow

```text
+----------------------+
| Run NetExec Command  |
+----------------------+
           |
           v
+----------------------+
| Generate Output      |
+----------------------+
           |
           v
+----------------------+
| Logging Enabled?     |
+----------------------+
       /       \
     Yes        No
      |          |
      v          v
+-----------+  +-----------+
| Save Log  |  | Terminal  |
| File      |  | Only      |
+-----------+  +-----------+
      |
      v
+----------------------+
| Review Evidence      |
+----------------------+
```

---

## 9. Output Files and Evidence Organization

Assessment output should be organized so that results can be reviewed later.

A structured directory makes it easier to locate logs, exports, screenshots, and reports.

### 9.1 Recommended Directory Structure

```text
assessment/
│
├── logs/
│   ├── smb_assessment.log
│   ├── ldap_assessment.log
│   ├── ssh_assessment.log
│   └── rdp_assessment.log
│
├── exports/
│   ├── hosts.csv
│   ├── shares.csv
│   └── credentials.csv
│
├── screenshots/
│   ├── rdp/
│   └── evidence/
│
├── notes/
│   ├── scope.md
│   ├── observations.md
│   └── findings.md
│
└── reports/
    ├── technical_report.md
    └── executive_summary.md
```

This is an example organizational structure, not a directory created automatically by NetExec.

### 9.2 Evidence Naming

Use descriptive filenames.

Examples:

```text
2026-12-02_smb-enumeration.log
2026-12-02_ldap-enumeration.log
2026-12-02_rdp-authentication.log
```

A consistent naming convention helps associate evidence with the relevant assessment activity.

### 9.3 Evidence Metadata

For important results, record:

- Assessment identifier
- Date and time
- Target
- Protocol
- Command executed
- Result
- Evidence filename
- Relevant notes

This information helps reproduce and verify the assessment.

---

## 10. Database Exports and Reporting

NetExec stores supported assessment information in its database.

The `nxcdb` interface can export selected records for external analysis.

### 10.1 Starting the Database Interface

```bash
nxcdb
```

Select the appropriate workspace and protocol database:

```text
workspace lab
proto smb
```

### 10.2 Exporting Hosts

Example:

```text
export hosts detailed hosts.csv
```

This exports detailed host information.

### 10.3 Exporting Shares

Example:

```text
export shares detailed shares.csv
```

This exports stored share information.

### 10.4 Exporting Credentials

Example:

```text
export creds detailed credentials.csv
```

Credential exports contain sensitive information and must be protected.

### 10.5 Exporting SMB Signing Information

Example:

```text
export hosts signing signing_hosts.txt
```

This exports the IP addresses of hosts where SMB signing is enabled.

### 10.6 Export Format

The database export interface supports different output modes, including:

- `simple`
- `detailed`
- `*`

The exact available formats and arguments should be verified with:

```text
help export
```

### 10.7 Export vs Logging

These mechanisms serve different purposes.

| Mechanism | Purpose |
|---|---|
| `--log` | Preserve command output |
| `log_mode` | Enable global output logging |
| `nxcdb export` | Export structured database information |
| Workspace database | Preserve collected assessment records |

A log file records operational output.

A database export retrieves structured information stored by NetExec.

---

## 11. Preparing an Assessment Report

A technical report should explain what was assessed, how it was assessed, and what was discovered.

NetExec output is evidence that supports the report.

It should not replace analysis or verification.

### 11.1 Report Structure

A basic technical report can contain:

```text
1. Executive Summary
2. Assessment Scope
3. Methodology
4. Environment Overview
5. Tools and Protocols
6. Assessment Results
7. Findings
8. Evidence
9. Recommendations
10. Conclusion
```

### 11.2 Executive Summary

The executive summary explains the purpose and general outcome of the assessment.

It should be understandable to readers without detailed technical knowledge.

### 11.3 Assessment Scope

The scope defines:

- Authorized target systems
- Network ranges
- Included services
- Excluded systems
- Assessment limitations

Only systems included in the authorized scope should be assessed.

### 11.4 Methodology

Describe the general assessment process.

For example:

1. Identify available services.
2. Select appropriate protocols.
3. Perform authorized authentication checks.
4. Enumerate permitted information.
5. Review access and security configurations.
6. Preserve relevant evidence.
7. Document verified findings.

### 11.5 Findings

A finding should describe a verified security issue or relevant observation.

Recommended fields include:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Title | Short description |
| Severity | Risk classification |
| Affected Asset | Relevant system |
| Description | Explanation of the issue |
| Evidence | Supporting information |
| Impact | Potential consequences |
| Recommendation | Suggested remediation |

### 11.6 Recommendations

Recommendations should be specific and actionable.

Examples include:

- Restrict unnecessary remote access.
- Enforce appropriate authentication policies.
- Remove unnecessary administrative privileges.
- Review exposed network shares.
- Enable appropriate security controls.
- Protect stored credentials and assessment records.

---

## 12. Evidence Validation

Collected output should be reviewed before being included in a report.

### 12.1 Validate the Target

Confirm that the output belongs to the expected target.

Check:

- IP address
- Hostname
- Domain
- Protocol
- Port

### 12.2 Validate the Operation

Confirm what the command actually performed.

For example, successful authentication and successful command execution are different results.

### 12.3 Validate the Finding

A positive output indicator does not automatically prove a vulnerability.

A finding should be supported by sufficient evidence and interpreted in context.

### 12.4 Preserve Original Evidence

Keep the original output files when possible.

If information is redacted for reporting, retain the original evidence in a protected location according to the engagement's data-handling requirements.

### 12.5 Avoid Unsupported Conclusions

Do not claim:

- Administrative access without supporting evidence.
- A vulnerability based only on a service banner.
- Successful execution when only authentication succeeded.
- Complete enumeration when only a limited query was performed.

Reports should distinguish confirmed results from assumptions and limitations.

---

## 13. Security and Data Handling

NetExec output and database exports can contain sensitive information.

Logging and reporting must therefore be treated as part of the security process.

### 13.1 Sensitive Information

Assessment records may contain:

- Usernames
- Passwords
- Password hashes
- Domain information
- Hostnames
- IP addresses
- Share paths
- System configuration details
- Screenshots

### 13.2 Secure Storage

Recommended practices include:

- Store logs in protected directories.
- Restrict access to exported files.
- Avoid uploading sensitive evidence to public repositories.
- Encrypt sensitive backups.
- Use approved storage locations.
- Apply appropriate retention policies.

### 13.3 Credential Redaction

Credentials should not be unnecessarily exposed in reports.

Example:

```text
Username: LAB\administrator
Password: [REDACTED]
```

When a password or hash is not essential to explain a finding, do not include it.

### 13.4 Evidence Retention

Follow the engagement's data retention policy.

Remove temporary evidence when it is no longer required and when authorization permits its removal.

---

## 14. Common Errors and Troubleshooting

| Error or Situation | Possible Explanation |
|---|---|
| Empty log file | Logging configuration or command execution issue |
| Log file not created | Incorrect path or insufficient filesystem permissions |
| Incomplete output | Operation interrupted or connection failure |
| Missing database records | Wrong workspace or protocol database |
| Export failure | Incorrect export syntax or unsupported category |
| Excessive output | Verbose or debug mode enabled |
| Unclear status indicator | Result interpreted without protocol context |
| Inconsistent timestamps | Different system time zones or clock settings |

### 14.1 Logging Problems

Check the output path and filesystem permissions.

For command-specific logging, verify the `--log` argument.

For global logging, inspect:

```text
~/.nxc/nxc.conf
```

Confirm that:

```ini
log_mode = True
```

is configured when global logging is required.

### 14.2 Missing Database Information

Verify the active workspace:

```text
workspace list
```

Then verify the selected protocol database:

```text
proto smb
```

Use:

```text
hosts
```

or another appropriate database command to review the available records.

### 14.3 Unexpected Output

Use verbose mode:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

If more detailed troubleshooting information is needed:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Review debug output carefully because it can contain sensitive operational information.

---

## 15. Practical Exercises

Complete the following exercises in an authorized lab.

### Exercise 1 — Understand Output Structure

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Identify:

- Protocol
- Target
- Port
- Hostname
- Status indicator
- Result message

### Exercise 2 — Compare Status Indicators

Find examples of:

```text
[*]
[+]
[-]
[!]
```

Explain the general meaning of each indicator.

### Exercise 3 — Authentication vs Administrative Access

Compare two authentication results.

Explain why a successful login does not automatically indicate administrative privileges.

### Exercise 4 — Verbose Output

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Compare the output with normal execution.

### Exercise 5 — Debug Output

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Identify what additional information is displayed.

### Exercise 6 — Command-Specific Logging

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --log smb_lab.log
```

Verify that the log file was created.

### Exercise 7 — Global Logging

Inspect:

```text
~/.nxc/nxc.conf
```

Identify the `log_mode` setting.

Explain the difference between global logging and command-specific logging.

### Exercise 8 — Export Host Information

Open:

```bash
nxcdb
```

Select the appropriate workspace and protocol database.

Export host information:

```text
export hosts detailed hosts.csv
```

Inspect the exported file.

### Exercise 9 — Organize Evidence

Create an assessment directory containing:

- Logs
- Exports
- Screenshots
- Notes
- Reports

Explain how the directory structure helps with evidence management.

### Exercise 10 — Prepare a Finding

Using a verified lab observation, prepare a finding containing:

- Finding ID
- Title
- Description
- Affected asset
- Evidence
- Impact
- Recommendation

Do not classify an observation as a vulnerability without supporting evidence.

---

## 16. Knowledge Check

**1. Which output indicator commonly represents a positive result?**

A) `[*]`  
B) `[+]`  
C) `[-]`  
D) `[!]`

**2. What does `--verbose` do?**

A) Deletes database records  
B) Enables more detailed operational output  
C) Changes the target port  
D) Disables logging  

**3. Which option enables debug-level output?**

A) `--debug`  
B) `--shares`  
C) `--port`  
D) `--local-auth`

**4. Which option logs the current command to a specified file?**

A) `--export`  
B) `--log`  
C) `--database`  
D) `--output-format`

**5. Which configuration setting enables global logging?**

A) `database_mode = True`  
B) `verbose_mode = True`  
C) `log_mode = True`  
D) `export_mode = True`

**6. What is the main difference between logging and database exporting?**

A) They are identical operations  
B) Logging records command output, while exporting retrieves structured database information  
C) Exporting disables the database  
D) Logging only works with SMB  

**7. What does successful authentication prove?**

A) The account is always an administrator  
B) The supplied credentials were accepted  
C) All remote commands will execute  
D) The target has no security controls  

**8. Why should exported credential files be protected?**

A) They contain only public information  
B) They may contain sensitive authentication data  
C) They cannot be opened later  
D) They automatically delete themselves  

**9. What should be included in a technical finding?**

A) Only the target IP address  
B) Evidence, impact, and recommendation  
C) Only the command used  
D) Only the severity label  

**10. Why should assessment findings be validated?**

A) To increase report length  
B) To prevent unsupported conclusions  
C) To remove all logs  
D) To avoid documenting evidence  

---

## 17. Key Takeaways

In this lesson, you learned:

- How NetExec structures terminal output.
- How to interpret common status indicators.
- The difference between successful authentication and administrative access.
- How to interpret enumeration and command execution results.
- How to control output verbosity.
- How to use `--verbose` and `--debug`.
- How to save command output using `--log`.
- How to enable global logging through `log_mode`.
- How to export structured information through `nxcdb`.
- How to organize assessment evidence.
- How to prepare technical findings.
- How to validate collected information.
- How to protect sensitive logs and exports.

Accurate output interpretation and evidence management are essential parts of a professional security assessment. NetExec provides the technical results, but the assessor is responsible for validating, interpreting, and documenting them correctly.

---

## 18. Next Lesson

In the next lesson, we will study **Threads and Performance**.

Topics will include:

- Threading fundamentals
- Concurrent operations
- The `-t` option
- Timeout configuration
- Jitter
- Progress display
- Performance considerations
- Network and service limitations
- Responsible assessment speed
- Troubleshooting performance problems

---

## 19. References

- [NetExec — Logging](https://www.netexec.wiki/getting-started/log-your-results)
- [NetExec — Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [SQLite — Official Documentation](https://www.sqlite.org/docs.html)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
- [NIST SP 800-92 — Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>