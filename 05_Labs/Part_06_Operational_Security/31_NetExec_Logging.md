# Lab 31 — NetExec Logging

## 1. Lab Overview

Logging is an essential part of security assessments. It provides a record of executed commands, observed responses, authentication results, and assessment activities.

NetExec can produce terminal output and maintain its own database and workspace-related records. Understanding how these records are stored and managed helps make assessments reproducible, auditable, and easier to troubleshoot.

This lab focuses on:

- Understanding NetExec output.
- Saving command results.
- Managing assessment evidence.
- Understanding NetExec workspace and database records.
- Protecting sensitive information in logs.
- Building a consistent logging workflow.
- Preparing evidence for technical reports.

> **Scope:** Perform all exercises in an authorized lab environment. Do not collect, retain, or distribute credentials or sensitive data beyond what is necessary and permitted by the assessment.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Understand the difference between terminal output and persistent records.
2. Save NetExec command output to files.
3. Organize logs by target, protocol, and assessment phase.
4. Understand the purpose of NetExec's database.
5. Identify sensitive information in assessment output.
6. Apply secure evidence-handling practices.
7. Maintain reproducible assessment records.
8. Use logs to support troubleshooting and reporting.

---

## 3. Understanding NetExec Output

NetExec provides structured terminal output during protocol enumeration and authentication validation.

A typical output line may contain information such as:

- Target address.
- Target hostname.
- Protocol information.
- Domain or workgroup.
- Operating system information.
- Authentication result.
- Additional service-specific details.

The exact output format depends on the protocol, NetExec version, and operation.

### 3.1 Example SMB Output

The following is an illustrative example, not output from a real target:

```text
SMB  192.0.2.10  445  LAB-SERVER  [*] Windows Server
SMB  192.0.2.10  445  LAB-SERVER  [+] LAB\student
```

Interpretation:

| Element | Meaning |
|---|---|
| `SMB` | Protocol |
| `192.0.2.10` | Target address |
| `445` | Service port |
| `LAB-SERVER` | Hostname |
| `[*]` | Informational message indicator |
| `[+]` | Positive result indicator |
| `LAB\student` | Account context |

Output markers and wording can vary by version and protocol.

### 3.2 Common Output Categories

| Category | Purpose |
|---|---|
| Informational | General service or host information |
| Successful result | A requested operation completed or authentication succeeded |
| Error | An operation failed |
| Warning | A condition requires attention |
| Authentication result | Indicates whether credentials were accepted |
| Permission result | Indicates whether an operation was allowed |

Do not interpret a successful authentication result as proof of administrative privileges.

---

## 4. Saving Terminal Output

The simplest way to preserve command output is to redirect it to a file.

### 4.1 Standard Output Redirection

```bash
nxc smb <authorized_target> > smb-output.txt
```

This creates or overwrites the output file.

To append output instead:

```bash
nxc smb <authorized_target> >> smb-output.txt
```

### 4.2 Using `tee`

The `tee` command displays output in the terminal while saving it to a file.

```bash
nxc smb <authorized_target> | tee smb-output.txt
```

Append to an existing file:

```bash
nxc smb <authorized_target> | tee -a smb-output.txt
```

### 4.3 Preserve Standard Error

Some command output may be written to standard error rather than standard output.

To capture both streams:

```bash
nxc smb <authorized_target> 2>&1 | tee smb-complete-output.txt
```

This is useful when troubleshooting command execution.

### 4.4 Important Difference

| Operator | Behavior |
|---|---|
| `>` | Redirect standard output and overwrite the destination |
| `>>` | Redirect standard output and append |
| `2>` | Redirect standard error |
| `2>&1` | Redirect standard error to the current standard output destination |
| `tee` | Display output and write it to a file |

Be careful when using `>` because existing evidence may be overwritten.

---

## 5. Organizing Assessment Logs

A structured directory makes it easier to locate evidence and compare results.

### 5.1 Recommended Directory Structure

```text
assessment/
├── README.md
├── scope.md
├── notes.md
├── logs/
│   ├── nmap/
│   │   └── initial-scan.txt
│   ├── smb/
│   │   ├── host-info.txt
│   │   └── shares.txt
│   ├── ldap/
│   │   ├── domain-info.txt
│   │   └── enumeration.txt
│   ├── winrm/
│   │   └── validation.txt
│   ├── mssql/
│   │   └── validation.txt
│   ├── ssh/
│   │   └── validation.txt
│   └── rdp/
│       └── validation.txt
├── evidence/
└── report/
    └── final-report.md
```

The directory structure is a recommended organizational approach. It is not a required NetExec directory layout.

### 5.2 Naming Convention

Use filenames that identify the target, protocol, and assessment phase.

Example:

```text
<target>_<protocol>_<phase>_<date>.txt
```

For example:

```text
server01_smb_enumeration_2026-12-02.txt
server01_ldap_validation_2026-12-02.txt
```

Avoid putting passwords, tokens, or other secrets in filenames.

### 5.3 Record Assessment Metadata

Each assessment should have a basic metadata record.

```text
Assessment ID:
Target:
Target scope:
Assessment date:
Operator:
NetExec version:
Operating system:
Protocols tested:
Output directory:
```

This makes it easier to understand where an output file originated.

---

## 6. NetExec Database and Workspace

NetExec maintains database-backed information for supported protocol activities.

The database can help preserve information across commands and assessment sessions.

### 6.1 Database Purpose

Depending on the protocol and operation, NetExec may store information such as:

- Hosts.
- Domains.
- Users.
- Groups.
- Credentials or credential-related records.
- Shares.
- Service-related information.
- Enumeration results.

The exact stored data depends on the NetExec version and the operations performed.

### 6.2 Workspace Concept

Workspaces help separate assessment data.

For example, separate workspaces can be used for:

```text
HTB-Lab
TryHackMe-Lab
Internal-Lab
Final-CTF
```

This reduces the risk of confusing records from unrelated environments.

### 6.3 Inspect Database Options

Start by checking the installed help:

```bash
nxc --help
```

Look for database-related commands and options supported by your version.

Where the installed version supports workspace management, inspect its available commands before changing or deleting any records.

### 6.4 Database Safety

- Do not assume the database contains only non-sensitive information.
- Treat stored credential-related records as sensitive.
- Keep lab data separate from real assessment data.
- Avoid sharing database files publicly.
- Back up records only when permitted.
- Understand the consequences before clearing or deleting a database.

---

## 7. Logging Different Protocols

A consistent logging approach should be used across protocols.

### 7.1 SMB Logging

```bash
nxc smb <authorized_target> | tee logs/smb/host-info.txt
```

For authorized share enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares | tee logs/smb/shares.txt
```

The output may contain account and resource information. Protect it accordingly.

### 7.2 LDAP Logging

```bash
nxc ldap <authorized_target> | tee logs/ldap/domain-info.txt
```

For authorized user enumeration:

```bash
nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users | tee logs/ldap/users.txt
```

LDAP output can expose domain structure and identity information. Restrict access to these records.

### 7.3 WinRM Logging

```bash
nxc winrm <authorized_target> | tee logs/winrm/validation.txt
```

### 7.4 SSH Logging

```bash
nxc ssh <authorized_target> | tee logs/ssh/validation.txt
```

### 7.5 MSSQL Logging

```bash
nxc mssql <authorized_target> | tee logs/mssql/validation.txt
```

### 7.6 RDP Logging

```bash
nxc rdp <authorized_target> | tee logs/rdp/validation.txt
```

These examples demonstrate output collection. Authentication and enumeration options should be added only when required by the authorized exercise and supported by the installed version.

---

## 8. Protecting Sensitive Log Data

Assessment logs may contain information that should not be disclosed.

### 8.1 Sensitive Information Examples

| Information | Handling |
|---|---|
| Usernames | Restrict access when they identify real users |
| Passwords | Never include in shared reports |
| Password hashes | Treat as highly sensitive |
| Authentication results | Restrict according to assessment policy |
| Internal hostnames | Protect if they reveal infrastructure details |
| IP addresses | Handle according to scope and disclosure requirements |
| Domain structure | Avoid public disclosure without authorization |
| Database records | Store only what is necessary and permitted |

### 8.2 Avoid Exposing Credentials

Avoid placing real passwords directly into commands when possible.

Command-line arguments may be visible in:

- Shell history.
- Process listings.
- Terminal recordings.
- Automation logs.
- Shared command transcripts.

For lab exercises, use dedicated test credentials and follow the platform's credential-handling instructions.

### 8.3 Redaction

Before sharing evidence, review it for sensitive information.

Example:

Original:

```text
Username: student
Password: ExamplePassword123!
Target: 192.0.2.10
```

Redacted:

```text
Username: <REDACTED_USER>
Password: <REDACTED>
Target: <AUTHORIZED_TARGET>
```

Redaction should preserve the information needed to understand the finding without exposing secrets.

### 8.4 Access Control

Recommended practices:

- Store evidence in access-controlled directories.
- Avoid public repositories for raw assessment logs.
- Encrypt sensitive evidence when required.
- Share only the files needed by authorized recipients.
- Follow the engagement's retention and deletion policy.

---

## 9. Timestamping and Reproducibility

Timestamps help reconstruct the sequence of assessment activities.

### 9.1 Add a Timestamp to Output

```bash
date -Is | tee -a logs/activity.log
```

A simple command record can include:

```bash
{
    date -Is
    echo "Action: SMB host validation"
    nxc smb <authorized_target>
} 2>&1 | tee -a logs/activity.log
```

### 9.2 Document Tool Versions

```bash
nxc --version
nmap --version
```

Record the versions in the assessment notes.

Different versions may produce different output or support different options.

### 9.3 Record the Exact Command

For reproducibility, document:

- Command executed.
- Date and time.
- Target.
- Tool version.
- Relevant options.
- Observed result.
- Any limitations.

Do not store actual passwords in the command record.

---

## 10. Troubleshooting with Logs

Logs are useful for understanding failed operations.

### 10.1 Common Problems

| Problem | Possible explanation |
|---|---|
| Empty output file | Command produced no standard output or failed before output |
| Missing error messages | Standard error was not captured |
| Old output remains | Append redirection was used |
| Previous evidence disappeared | Output file was overwritten |
| Results appear incomplete | Permission or connection limitations |
| Logs contain unexpected data | Different target, workspace, or command context |
| Output differs between runs | Target state or tool version changed |

### 10.2 Diagnostic Workflow

1. Confirm the target and scope.
2. Check the command syntax.
3. Check the installed NetExec version.
4. Capture both standard output and standard error.
5. Review the complete output.
6. Record any limitations.
7. Repeat only when permitted and necessary.

Example:

```bash
nxc smb --help
```

Then run the relevant command with output capture:

```bash
nxc smb <authorized_target> 2>&1 | tee logs/smb/diagnostic.txt
```

---

## 11. Practical Exercises

### Exercise 1 — Save Basic Output

Run an SMB host validation command and save its output.

```bash
nxc smb <authorized_target> | tee smb-basic.txt
```

Tasks:

- Confirm the file exists.
- Review the saved output.
- Identify the target and protocol.
- Record the result.

**Expected output:** `smb-basic.txt`.

### Exercise 2 — Compare Redirection Methods

Execute a permitted lab command using:

```bash
nxc smb <authorized_target> > output-overwrite.txt
```

Then:

```bash
nxc smb <authorized_target> >> output-append.txt
```

Tasks:

- Explain the difference.
- Identify which method overwrites existing data.
- Explain when appending is useful.

**Expected output:** A short comparison in your notes.

### Exercise 3 — Capture Errors

```bash
nxc smb <authorized_target> 2>&1 | tee complete-output.txt
```

Tasks:

- Review the complete output.
- Identify whether errors were captured.
- Explain why standard error matters.

**Expected output:** `complete-output.txt`.

### Exercise 4 — Organize Protocol Logs

Create the recommended assessment directory structure.

Tasks:

- Create separate folders for relevant protocols.
- Save one authorized command result per protocol.
- Use descriptive filenames.
- Add assessment metadata.

**Expected output:** An organized assessment directory.

### Exercise 5 — Sensitive Data Review

Review the collected logs.

Tasks:

- Identify potentially sensitive information.
- Redact any unnecessary secrets.
- Restrict access to original evidence.
- Prepare a safe copy for reporting.

**Expected output:** A reviewed and redacted evidence set.

### Exercise 6 — Build an Activity Log

Record a sequence of permitted assessment commands.

Tasks:

- Add timestamps.
- Record the target.
- Record the protocol.
- Record the command purpose.
- Record the result.

**Expected output:** `activity.log`.

---

## 12. Reporting Template

Use the following template to document a logging-related assessment.

```markdown
# Logging Assessment Record

## Assessment Information

- Assessment ID:
- Target:
- Date:
- NetExec Version:
- Operating System:

## Logging Configuration

- Output method:
- Evidence directory:
- Timestamp method:
- Database/workspace context:

## Commands Executed

| Time | Protocol | Purpose | Output File |
|---|---|---|---|
| | SMB | Host validation | |
| | LDAP | Domain enumeration | |
| | SSH | Service validation | |

## Observations

- 
- 
- 

## Sensitive Data Review

- [ ] Credentials excluded from shared evidence.
- [ ] Sensitive information reviewed.
- [ ] Redaction completed where required.
- [ ] Access restrictions applied.

## Limitations

- 

## Conclusion

<Summary of logging and evidence-handling results.>
```

---

## 13. Best Practices

### Logging

- Use a consistent naming convention.
- Separate evidence by target and protocol.
- Capture standard output and standard error when needed.
- Record timestamps.
- Document the tool version.
- Preserve original evidence when required.

### Evidence Handling

- Keep sensitive files private.
- Avoid committing raw logs to public repositories.
- Redact secrets before sharing.
- Maintain a clear chain between findings and evidence.
- Follow retention requirements.

### Operational Discipline

- Avoid unnecessary repeated commands.
- Do not collect more information than the assessment requires.
- Keep lab and real assessment records separate.
- Document failures and limitations.
- Do not modify or delete existing records without understanding the consequences.

---

## 14. Knowledge Check

1. What is the difference between `>` and `>>`?
2. What does `tee` do?
3. Why might standard error need to be captured?
4. Why should logs be organized by protocol?
5. What is the purpose of timestamps?
6. Why should NetExec database records be treated as sensitive?
7. Does a successful authentication result prove administrative access?
8. Why should tool versions be documented?
9. What information should be redacted before sharing evidence?
10. Why is preserving original evidence useful?

### Suggested Answers

1. `>` overwrites a file; `>>` appends to it.
2. It displays output and writes it to a file.
3. Errors may otherwise be missing from the saved record.
4. It improves traceability and makes evidence easier to review.
5. They help establish the sequence and timing of assessment activities.
6. They may contain credential-related and infrastructure information.
7. No. Authentication and authorization are separate.
8. Output and functionality can change between versions.
9. Passwords, hashes, tokens, and unnecessary sensitive information.
10. It preserves the original observation and supports verification.

---

## 15. Completion Checklist

- [ ] Understand NetExec terminal output.
- [ ] Save command output to files.
- [ ] Understand output redirection.
- [ ] Use `tee` for simultaneous display and logging.
- [ ] Capture standard error when required.
- [ ] Organize evidence by protocol.
- [ ] Understand NetExec database and workspace concepts.
- [ ] Record timestamps and tool versions.
- [ ] Identify sensitive information.
- [ ] Apply redaction and access controls.
- [ ] Complete the logging exercises.
- [ ] Produce a logging assessment record.

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Save output | `nxc smb <authorized_target> > output.txt` |
| Append output | `nxc smb <authorized_target> >> output.txt` |
| Display and save | `nxc smb <authorized_target> \| tee output.txt` |
| Capture errors | `nxc smb <authorized_target> 2>&1 \| tee output.txt` |
| Add timestamp | `date -Is` |
| Check NetExec version | `nxc --version` |
| Check protocol help | `nxc smb --help` |
| Check general help | `nxc --help` |

---

## 17. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

## 18. Lab Completion

You have completed this lab when you can preserve NetExec output, organize assessment records, protect sensitive information, and use logs to support reproducible security assessments.

**Key takeaway:** Good logging is not simply saving command output. It is maintaining reliable, traceable, and securely managed evidence throughout the assessment process.