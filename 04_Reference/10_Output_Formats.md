# NetExec Output Formats Reference

## 1. Overview

NetExec generates output during network enumeration, authentication testing, module execution and security assessments.

Understanding how NetExec stores and presents results is important for:

- Evidence collection
- Assessment documentation
- Credential management
- Host inventory
- Share enumeration
- Troubleshooting
- Reporting
- Reproducibility

NetExec provides several ways to retain assessment results:

1. Terminal output
2. Command-specific log files
3. Global logging through `nxc.conf`
4. SQLite databases
5. Workspaces
6. Database exports through `nxcdb`
7. Shell redirection and text-processing utilities

**Important:** NetExec's built-in `--log` option is a logging mechanism. Do not assume it automatically produces structured JSON or CSV output.

---

## 2. Terminal Output

### 2.1 Overview

Terminal output is the default way to view NetExec results.

NetExec uses formatted messages to distinguish successful authentication, failures, informational messages and errors.

### 2.2 Common Output Indicators

| Indicator | Meaning |
|---|---|
| `[+]` | Successful result |
| `[-]` | Failed result |
| `[*]` | Informational message |
| `[!]` | Warning or notable condition |
| `[ERROR]` | Error message |
| `(Pwn3d!)` | Protocol-specific administrative or elevated access indicator |

The exact output and meaning of individual messages depend on the protocol and operation.

### 2.3 Example

```text
SMB 192.0.2.10 445 SERVER01
[+] LAB\administrator:******** (Pwn3d!)
[*] Enumerating shares
[+] Share: Public
```

The output above is illustrative.

### 2.4 Disable the Progress Bar

```bash
nxc smb <authorized_target_range> \
    --no-progress
```

This can make terminal output easier to capture in automated workflows.

---

## 3. Logging with --log

### 3.1 Overview

The `--log` option writes the current command's output to a specified file.

It is useful when an assessment requires a separate evidence file for each command.

### 3.2 Basic Syntax

```bash
nxc <protocol> <authorized_target> \
    --log <output_file>
```

### 3.3 SMB Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares \
    --log smb-enumeration.log
```

### 3.4 LDAP Example

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users \
    --log ldap-users.log
```

### 3.5 MSSQL Example

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT @@VERSION;' \
    --log mssql-version.log
```

### 3.6 Important Notes

- `--log` applies to the current command.
- Use a different filename for each assessment stage.
- Protect log files because they may contain sensitive information.
- Verify that the output file was created and contains the expected results.

---

## 4. Global Logging

### 4.1 Overview

NetExec also supports persistent logging through its configuration file.

The `log_mode` setting enables logging beyond an individual command.

### 4.2 Configuration

Locate the NetExec configuration file:

```text
~/.nxc/nxc.conf
```

Configure:

```ini
[logging]
log_mode = True
```

The exact configuration section and file location should be checked against the installed NetExec version and existing configuration.

### 4.3 Global vs Command-Specific Logging

| Feature | `--log` | `log_mode` |
|---|---|---|
| Scope | Current command | Global logging |
| Configuration | Command-line option | Configuration file |
| Output | User-selected file | NetExec-managed logs |
| Best use | Individual evidence files | Persistent assessment logging |

Both mechanisms can be used when separate evidence files and persistent logs are required.

---

## 5. Verbose and Debug Output

### 5.1 Verbose Mode

The `--verbose` option provides additional operational information.

```bash
nxc smb <authorized_target> \
    --verbose
```

Use it when normal output does not provide enough context.

### 5.2 Debug Mode

The `--debug` option enables more detailed diagnostic information.

```bash
nxc smb <authorized_target> \
    --debug
```

### 5.3 When to Use Each Mode

| Mode | Purpose |
|---|---|
| Default | Normal command output |
| `--verbose` | Additional operational information |
| `--debug` | Detailed diagnostic information |

### 5.4 Troubleshooting Example

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --debug
```

Debug logs may expose usernames, host information, authentication details or other sensitive data. Handle them accordingly.

---

## 6. NetExec Database

### 6.1 Overview

NetExec automatically stores assessment information in a local database.

The database can retain information such as:

- Credentials
- Hosts
- Shares
- Groups
- Other protocol-specific information

Each protocol has its own database.

### 6.2 Default Storage Location

```text
~/.nxc/workspaces/
```

Workspace databases are stored under this directory.

### 6.3 Database CLI

NetExec provides a separate command-line utility:

```bash
nxcdb
```

This opens an interactive database shell.

### 6.4 Database Help

Inside the `nxcdb` shell:

```text
help
```

### 6.5 Common Database Commands

| Command | Purpose |
|---|---|
| `help` | Display available commands |
| `workspace list` | List workspaces |
| `workspace create <name>` | Create a workspace |
| `workspace <name>` | Switch workspace |
| `proto <protocol>` | Select a protocol database |
| `back` | Return to workspace context |
| `creds` | Review stored credentials |
| `hosts` | Review stored hosts |
| `shares` | Review stored shares |
| `groups` | Review stored groups |
| `export` | Export supported database information |
| `exit` | Exit the database shell |

Command availability may vary by version and database context.

---

## 7. Workspaces

### 7.1 Overview

Workspaces separate information from different assessments.

This helps prevent results from unrelated environments from being mixed together.

### 7.2 Start Database Shell

```bash
nxcdb
```

### 7.3 Create a Workspace

Inside `nxcdb`:

```text
workspace create lab-assessment
```

### 7.4 List Workspaces

```text
workspace list
```

### 7.5 Switch Workspace

```text
workspace lab-assessment
```

### 7.6 Select Protocol Database

```text
proto smb
```

### 7.7 Return to Workspace Context

```text
back
```

### 7.8 Example Workflow

```text
nxcdb
nxcdb (default) > workspace create lab-assessment
nxcdb (lab-assessment) > proto smb
nxcdb (lab-assessment)(smb) > hosts
```

The example demonstrates the interactive workflow. Actual prompts and command availability depend on the installed release.

---

## 8. Exporting Database Results

### 8.1 Overview

NetExec's database shell supports exporting selected information.

The export command can produce files suitable for further analysis and reporting.

### 8.2 Export Syntax

```text
export <data_type> <format> <filename>
```

Consult the current database help for supported arguments:

```text
help export
```

### 8.3 Common Export Categories

| Category | Description |
|---|---|
| `creds` | Stored credentials |
| `hosts` | Host inventory |
| `local_admins` | Local administrator information |
| `shares` | Enumerated shares |
| `signing` | SMB signing-related host information |
| `keys` | Stored key information |

### 8.4 Export Shares

```text
export shares detailed shares.csv
```

### 8.5 Export Hosts

```text
export hosts detailed hosts.csv
```

### 8.6 Export Credentials

```text
export creds detailed credentials.csv
```

**Security warning:** Credential exports may contain highly sensitive information. Store them only in approved, access-controlled locations.

### 8.7 Export Formats

The database export interface documents `simple` and `detailed` output modes for supported categories.

Some categories provide additional specialized modes.

Do not assume every export category supports every format.

---

## 9. Shell Redirection

### 9.1 Overview

Shell utilities can capture terminal output independently of NetExec's own logging.

This is useful for building reproducible assessment workflows.

### 9.2 Redirect Output to a File

```bash
nxc smb <authorized_target> \
    --shares \
    > smb-output.txt
```

### 9.3 Append Output

```bash
nxc smb <authorized_target> \
    --shares \
    >> smb-output.txt
```

### 9.4 Capture Output with tee

```bash
nxc smb <authorized_target> \
    --shares \
    | tee smb-output.txt
```

### 9.5 Append with tee

```bash
nxc smb <authorized_target> \
    --shares \
    | tee -a smb-output.txt
```

### 9.6 Capture Standard Error

To capture both standard output and standard error:

```bash
nxc smb <authorized_target> \
    --debug \
    > smb-debug.log 2>&1
```

### 9.7 Difference Between Redirection and --log

| Method | Description |
|---|---|
| `>` | Redirect standard output and overwrite the file |
| `>>` | Append standard output |
| `tee` | Display output and write it to a file |
| `2>&1` | Redirect standard error to standard output |
| `--log` | Use NetExec's built-in command logging |

Shell redirection and NetExec logging are separate mechanisms.

---

## 10. Organizing Assessment Evidence

### 10.1 Recommended Directory Structure

```text
assessment/
├── 01_scope/
│   ├── targets.txt
│   └── scope-notes.md
│
├── 02_discovery/
│   ├── smb-discovery.log
│   ├── ldap-discovery.log
│   └── service-inventory.txt
│
├── 03_authentication/
│   ├── smb-auth.log
│   ├── ldap-auth.log
│   └── winrm-auth.log
│
├── 04_enumeration/
│   ├── smb-shares.log
│   ├── ldap-users.log
│   ├── ldap-groups.log
│   └── mssql-databases.log
│
├── 05_database_exports/
│   ├── hosts.csv
│   └── shares.csv
│
├── 06_debug/
│   └── troubleshooting.log
│
└── 07_report/
    └── assessment-report.md
```

### 10.2 Evidence Naming Convention

Recommended format:

```text
<date>_<protocol>_<operation>_<target>.<extension>
```

Example:

```text
2026-12-02_smb_share-enumeration_lab01.log
2026-12-02_ldap_user-enumeration_dc01.log
2026-12-02_mssql_version-check_sql01.log
```

### 10.3 Evidence Metadata

Each assessment file should be associated with:

- Assessment identifier
- Date and time
- Target
- Protocol
- Command executed
- NetExec version
- Operator or assessment team
- Authorization reference
- Relevant findings

---

## 11. Reporting Results

### 11.1 Overview

Raw NetExec output should not be treated as a complete security assessment report.

Results should be reviewed, validated and organized into meaningful findings.

### 11.2 Recommended Report Sections

| Section | Description |
|---|---|
| Executive Summary | High-level assessment results |
| Scope | Authorized systems and boundaries |
| Methodology | Tools and procedures used |
| Host Inventory | Discovered systems |
| Authentication Results | Authentication findings |
| Access Review | Permissions and privileges |
| Enumeration Results | Collected system information |
| Security Findings | Identified weaknesses |
| Evidence | Supporting output and logs |
| Recommendations | Remediation guidance |
| Appendix | Commands and technical details |

### 11.3 Finding Example

```text
Finding ID: NXC-001
Title: Excessive SQL Server Privileges
Affected Host: <authorized_hostname>
Protocol: MSSQL
Evidence: mssql-privileges.log

Description:
The assessed account has membership in the SQL Server
sysadmin fixed server role.

Impact:
The account has extensive administrative privileges
within the SQL Server instance.

Recommendation:
Review the account's business requirements and remove
unnecessary administrative role membership.
```

The example is a report template, not a claim about a real target.

---

## 12. Sensitive Data Handling

### 12.1 Overview

NetExec output can contain sensitive information.

Examples include:

- Passwords
- NTLM hashes
- AES keys
- Kerberos tickets
- Usernames
- Hostnames
- Internal IP addresses
- Database information
- Domain structure
- File paths

### 12.2 Security Recommendations

1. Restrict access to assessment directories.
2. Encrypt sensitive evidence at rest.
3. Do not commit credentials or hashes to Git repositories.
4. Remove secrets from screenshots and reports.
5. Use sanitized examples in documentation.
6. Follow the organization's retention policy.
7. Securely remove temporary credential files.
8. Separate evidence from public project documentation.

### 12.3 Git Ignore Example

```gitignore
# NetExec logs
*.log

# Credential exports
credentials.csv
*credentials*.txt
*hashes*.txt

# Kerberos tickets
*.ccache
*.kirbi

# Sensitive assessment output
evidence/private/
assessment/secrets/
```

Adjust these patterns to the repository's actual evidence-management requirements.

---

## 13. Common Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Log file not created | Invalid path or permissions | Verify directory and write permissions |
| Empty output file | Command produced no captured output | Check command and redirection |
| Missing terminal messages | Output redirected | Inspect the destination file |
| Debug output too large | Excessive diagnostic detail | Use normal or verbose mode |
| Database appears empty | Wrong workspace or protocol | Verify workspace and protocol selection |
| Export fails | Invalid export syntax | Run `help export` |
| Results mixed between assessments | Shared workspace | Create separate workspaces |
| Sensitive values exposed | Unprotected evidence | Restrict file access and sanitize results |
| Unexpected output format | Version differences | Check `nxc --version` and local help |

### Diagnostic Commands

```bash
# Check NetExec version
nxc --version

# Check global options
nxc --help

# Check database help
nxcdb
```

Inside `nxcdb`:

```text
help
help export
workspace list
```

---

## 14. Common Output Workflows

### Workflow 1: Save an SMB Assessment Log

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares \
    --log smb-assessment.log
```

### Workflow 2: Save LDAP Enumeration

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users \
    --log ldap-users.log
```

### Workflow 3: Create a Dedicated Workspace

```text
nxcdb
workspace create lab-assessment
workspace lab-assessment
```

### Workflow 4: Export Host Inventory

```text
proto smb
export hosts detailed hosts.csv
```

### Workflow 5: Capture Debug Output

```bash
nxc smb <authorized_target> \
    --debug \
    > debug-output.log 2>&1
```

### Workflow 6: Maintain a Human-Readable Record

```bash
nxc smb <authorized_target> \
    --shares \
    | tee -a assessment-notes.txt
```

---

## 15. Output and Logging Quick Reference

| Task | Command |
|---|---|
| Save current command output | `--log <file>` |
| Enable verbose mode | `--verbose` |
| Enable debug mode | `--debug` |
| Disable progress bar | `--no-progress` |
| Redirect output | `> output.txt` |
| Append output | `>> output.txt` |
| Display and save output | `tee output.txt` |
| Capture errors | `2>&1` |
| Start database shell | `nxcdb` |
| Database help | `help` |
| List workspaces | `workspace list` |
| Create workspace | `workspace create <name>` |
| Switch workspace | `workspace <name>` |
| Select protocol database | `proto <protocol>` |
| Export help | `help export` |
| Export shares | `export shares detailed <file>` |
| Export hosts | `export hosts detailed <file>` |
| Export credentials | `export creds detailed <file>` |

---

## 16. Best Practices

1. Use a separate workspace for each assessment.
2. Use `--log` for command-specific evidence.
3. Enable global logging when persistent records are required.
4. Use verbose mode before enabling debug mode.
5. Keep a record of the exact commands executed.
6. Export database results only when required.
7. Validate exported information before reporting it.
8. Separate raw output from interpreted findings.
9. Protect credentials and authentication artifacts.
10. Avoid committing sensitive assessment evidence to Git.
11. Use consistent filenames and directory structures.
12. Record the NetExec version with every assessment.
13. Verify the current `nxcdb` export syntax through `help export`.
14. Preserve evidence according to authorization and retention requirements.

---

## 17. References

### Official NetExec Documentation

- [Logging Results](https://www.netexec.wiki/getting-started/log-your-results)
- [Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Implementation and Package References

- [NetExec Source Code](https://github.com/Pennyw0rth/NetExec)
- [Kali Linux NetExec Package Documentation](https://www.kali.org/tools/netexec/)

---

## 18. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 10 - Output Formats |
| Document Type | Output and Evidence Reference |
| Language | English |
| Tool | NetExec |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*