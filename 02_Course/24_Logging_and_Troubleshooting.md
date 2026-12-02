# 24 - Logging and Troubleshooting

> **NetExec Master Academy — Course 24**

---

## 1. Introduction

Logging and troubleshooting are essential parts of every network assessment.

NetExec performs operations across multiple protocols and target systems. During these operations, users may encounter connection failures, authentication errors, service problems, or unexpected results.

Logging helps preserve execution information, while troubleshooting helps identify the cause of problems.

In this lesson, we will examine:

- NetExec logging mechanisms
- The `--log` option
- Global logging through `nxc.conf`
- Verbose output
- Debug output
- Common connection problems
- Authentication troubleshooting
- Protocol-specific errors
- Database and configuration problems
- A systematic troubleshooting workflow

The goal is to understand how to diagnose problems without making assumptions about their causes.

---

## 2. Understanding Logging

Logging is the process of recording application activity and execution results.

In NetExec, logging can help preserve:

- Commands executed
- Target information
- Authentication results
- Enumeration output
- Errors and warnings
- Operational messages

Logs are useful when reviewing an assessment after execution.

### 2.1 Why Logging Matters

Logging provides several advantages:

| Advantage | Description |
|---|---|
| Traceability | Preserves information about executed operations |
| Troubleshooting | Helps identify errors and failures |
| Evidence collection | Supports assessment documentation |
| Reproducibility | Helps reconstruct the execution process |
| Review | Allows results to be examined later |

### 2.2 Logging and Terminal Output

Terminal output is useful for observing an operation while it runs.

However, terminal output may disappear when the terminal is closed or the screen is cleared.

A log file provides a persistent record.

```text
NetExec Execution
       |
       v
Console Output
       |
       v
Log File
       |
       v
Review and Analysis
```

---

## 3. Logging with the --log Option

NetExec provides the `--log` option to export the results of the current command into a custom file.

### 3.1 General Command Structure

```bash
nxc <protocol> <authorized_target> --log <filename>
```

### 3.2 Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log smb-assessment.log
```

This configures NetExec to write the current command's log output to the specified file.

### 3.3 Choosing a Log Filename

Use filenames that describe the operation.

Examples:

```text
smb-enumeration.log
ldap-assessment.log
winrm-check.log
mssql-assessment.log
```

Descriptive filenames make it easier to identify the source of collected information.

### 3.4 Logging Different Protocols

Example for SMB:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log smb.log
```

Example for LDAP:

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log ldap.log
```

Example for WinRM:

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log winrm.log
```

Each command can use a different log filename.

### 3.5 Important Behavior

The `--log` option logs the current command.

It should not be confused with global logging through the NetExec configuration file.

---

## 4. Global Logging with nxc.conf

NetExec also supports logging through its configuration file.

The `nxc.conf` file contains settings that control NetExec behavior.

One of these settings is:

```ini
log_mode = True
```

### 4.1 Enabling Global Logging

Locate the NetExec configuration file and enable:

```ini
log_mode = True
```

When enabled, NetExec logs all output and commands.

### 4.2 Global Logging Behavior

Global logging records activity across NetExec commands.

This is useful when an assessment involves multiple operations and the user wants a persistent record.

### 4.3 Comparing Logging Methods

| Method | Behavior |
|---|---|
| `--log <file>` | Logs the current command |
| `log_mode = True` | Enables logging for all commands |

Both methods can be used simultaneously.

They can write to separate files.

### 4.4 When to Use Each Method

Use `--log` when:

- You want to record one specific operation.
- You need a custom filename.
- You want separate logs for individual commands.

Use global logging when:

- You want to preserve activity across multiple commands.
- You are performing a longer assessment.
- You need a broader execution history.

---

## 5. Verbose Output

NetExec provides the `--verbose` option to display additional operational information.

### 5.1 General Command Structure

```bash
nxc <protocol> <authorized_target> --verbose
```

### 5.2 Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --verbose
```

### 5.3 Purpose of Verbose Output

Verbose output provides additional information that may not appear during normal execution.

It can help users understand:

- Additional operational messages
- Intermediate processing information
- Protocol activity
- Reasons behind certain results

### 5.4 When to Use It

Use verbose output when:

- Normal output does not provide enough information.
- You want to understand an operation in more detail.
- You are investigating unexpected behavior.

Verbose output is generally a useful first step before enabling full debug information.

---

## 6. Debug Output

NetExec provides the `--debug` option to enable debug-level information.

Debug output is more detailed than normal or verbose output.

### 6.1 General Command Structure

```bash
nxc <protocol> <authorized_target> --debug
```

### 6.2 Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --debug
```

### 6.3 Purpose of Debug Output

Debug output can help investigate:

- Unexpected exceptions
- Connection failures
- Internal processing problems
- Protocol implementation issues
- Module execution problems

### 6.4 Verbose vs Debug

| Option | Purpose |
|---|---|
| Normal output | Standard command results |
| `--verbose` | Additional operational information |
| `--debug` | Detailed debug-level information |

### 6.5 Important Considerations

Debug output may contain sensitive operational details.

Review debug logs before sharing them.

Remove credentials, hashes, tokens, internal hostnames, and other sensitive information when necessary.

---

## 7. Understanding NetExec Output

Understanding output messages is important when diagnosing problems.

NetExec uses different message styles to communicate operational status.

Common message indicators include:

| Indicator | General Meaning |
|---|---|
| `[*]` | General information |
| `[+]` | Successful operation |
| `[-]` | Failed operation |
| `[!]` | Warning or important notice |

The exact meaning of a message depends on the operation and protocol.

### 7.1 General Information

Example:

```text
[*] Starting operation
```

This indicates an informational message.

It does not necessarily indicate success or failure.

### 7.2 Successful Operation

Example:

```text
[+] Operation completed
```

This indicates a successful operation.

### 7.3 Failed Operation

Example:

```text
[-] Operation failed
```

This indicates that an operation failed.

The message should be examined to understand the reason.

### 7.4 Warning Messages

Example:

```text
[!] Warning: Additional configuration may be required
```

A warning indicates that the user should review the associated information.

It does not always mean that the entire command failed.

---

## 8. Connection Troubleshooting

Connection problems occur when NetExec cannot establish communication with a target service.

### 8.1 Common Causes

Possible causes include:

- Incorrect target address
- Incorrect port
- Service unavailable
- Firewall restrictions
- Routing problems
- DNS resolution problems
- Network connectivity issues

### 8.2 Verify Target Reachability

For a basic connectivity check:

```bash
ping <authorized_target>
```

A failed ping does not necessarily mean that the target is unavailable.

ICMP traffic may be blocked.

### 8.3 Verify the Service Port

For an authorized target, check the expected service port.

Examples:

| Protocol | Common Port |
|---|---:|
| SMB | 445 |
| LDAP | 389 |
| LDAPS | 636 |
| WinRM HTTP | 5985 |
| WinRM HTTPS | 5986 |
| MSSQL | 1433 |
| SSH | 22 |
| RDP | 3389 |

Example using Nmap:

```bash
nmap -p 445 <authorized_target>
```

This checks the SMB TCP port.

### 8.4 Check DNS Resolution

If a hostname is used instead of an IP address, verify that it resolves correctly.

```bash
nslookup <authorized_hostname>
```

Incorrect DNS resolution can cause connection failures.

### 8.5 Troubleshooting Workflow

```text
Connection Failure
        |
        v
Verify Target Address
        |
        v
Check Network Reachability
        |
        v
Verify DNS Resolution
        |
        v
Check Service Port
        |
        v
Inspect Firewall Rules
        |
        v
Review NetExec Output
```

---

## 9. Authentication Troubleshooting

Authentication errors occur when NetExec cannot successfully authenticate to a target.

### 9.1 Common Causes

| Problem | Possible Explanation |
|---|---|
| Login failure | Incorrect username or password |
| Domain authentication failure | Incorrect domain information |
| Local authentication failure | Incorrect local account context |
| NTLM authentication failure | Incorrect hash or unsupported authentication path |
| Kerberos failure | Ticket, time, DNS, or SPN problem |
| Account lockout | Authentication policy restriction |
| Access denied | Account lacks required permissions |

### 9.2 Verify Credentials

Check:

- Username spelling
- Password accuracy
- Domain name
- Local account context
- Credential format

Do not repeatedly retry credentials without understanding the authentication policy.

### 9.3 Verify Local Authentication

For a local account, NetExec provides the `--local-auth` option on supported protocols.

Example:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --local-auth
```

This instructs NetExec to use local authentication rather than domain authentication.

### 9.4 Verify Kerberos Configuration

Kerberos authentication may fail because of:

- Missing or expired tickets
- Incorrect DNS configuration
- Time synchronization problems
- Incorrect service principal names
- Realm configuration problems

Check the available Kerberos tickets:

```bash
klist
```

If a ticket cache is being used, verify that the relevant environment configuration is correct.

### 9.5 Avoid Unnecessary Authentication Attempts

Repeated failed authentication attempts can trigger account lockout policies.

Follow the authorized assessment rules and stop when the configured testing limit is reached.

---

## 10. Protocol-Specific Troubleshooting

Different protocols have different failure conditions.

A troubleshooting approach should account for the protocol being used.

### 10.1 SMB Troubleshooting

Common SMB problems include:

- TCP port 445 unavailable
- SMB service disabled
- Incorrect credentials
- Share permission restrictions
- SMB signing or policy requirements
- Remote execution permission problems

Basic diagnostic command:

```bash
nxc smb <authorized_target> --verbose
```

For additional information:

```bash
nxc smb <authorized_target> --debug
```

### 10.2 LDAP Troubleshooting

Common LDAP problems include:

- LDAP service unavailable
- Incorrect domain information
- Invalid credentials
- Incorrect search base
- TLS certificate problems
- Directory access restrictions

Basic diagnostic command:

```bash
nxc ldap <authorized_target> --verbose
```

For additional information:

```bash
nxc ldap <authorized_target> --debug
```

### 10.3 WinRM Troubleshooting

Common WinRM problems include:

- WinRM service unavailable
- Incorrect port
- HTTPS certificate problems
- Authentication configuration issues
- Insufficient remote management permissions

Basic diagnostic command:

```bash
nxc winrm <authorized_target> --verbose
```

### 10.4 MSSQL Troubleshooting

Common MSSQL problems include:

- SQL Server service unavailable
- Incorrect instance or port
- SQL Server authentication disabled
- Incorrect credentials
- Insufficient database permissions
- Firewall restrictions

Basic diagnostic command:

```bash
nxc mssql <authorized_target> --verbose
```

### 10.5 SSH Troubleshooting

Common SSH problems include:

- SSH service unavailable
- Incorrect username
- Invalid password or private key
- Incorrect key permissions
- Authentication method restrictions
- Host key verification problems

Basic diagnostic command:

```bash
nxc ssh <authorized_target> --verbose
```

---

## 11. Database and Workspace Troubleshooting

NetExec uses a database to store information collected during assessments.

Database problems can affect the storage and retrieval of assessment results.

### 11.1 Common Problems

| Problem | Possible Explanation |
|---|---|
| Missing results | Different workspace selected |
| Database error | Database file or access problem |
| Unexpected records | Previous assessment data |
| Workspace confusion | Incorrect active workspace |
| Export problem | Incorrect export command or destination |

### 11.2 Verify the Active Workspace

Open the database interface:

```bash
nxcdb
```

Use the workspace commands:

```text
workspace list
```

Switch to the intended workspace:

```text
workspace <workspace_name>
```

### 11.3 Review Database Records

Use the database help system:

```text
help
```

Inspect available database commands before performing operations.

### 11.4 Avoid Unnecessary Database Changes

Do not clear or modify assessment records simply because expected results are not visible.

First verify:

1. The active workspace.
2. The selected protocol.
3. The target address.
4. The database command.
5. The stored records.

---

## 12. Configuration Troubleshooting

NetExec configuration problems may affect command behavior.

### 12.1 Check the Installed Version

Run:

```bash
nxc --version
```

Different versions may have different options or behavior.

### 12.2 Review Global Help

Run:

```bash
nxc --help
```

This displays available global options.

### 12.3 Review Protocol Help

Example:

```bash
nxc smb --help
```

Protocol-specific help displays options supported by that protocol.

### 12.4 Check Configuration File

Review the relevant `nxc.conf` settings.

Pay attention to:

- Configuration syntax
- Logging settings
- Database-related settings
- Paths
- User-specific configuration

### 12.5 Verify the Execution Environment

Check whether NetExec is running from the intended environment.

For example, Python virtual environments and system-wide installations may use different package versions and configuration locations.

---

## 13. A Systematic Troubleshooting Workflow

A systematic approach prevents unnecessary changes and repeated failed attempts.

### 13.1 Step 1 — Identify the Problem

Determine what failed.

Examples:

- Connection failure
- Authentication failure
- Enumeration failure
- Command execution failure
- Database error

### 13.2 Step 2 — Reproduce the Problem

Use a minimal command against an authorized laboratory target.

Avoid combining many unrelated options while investigating a problem.

### 13.3 Step 3 — Enable Verbose Output

Start with:

```bash
nxc smb <authorized_target> --verbose
```

Review the additional operational information.

### 13.4 Step 4 — Enable Debug Output

If verbose output does not provide enough information:

```bash
nxc smb <authorized_target> --debug
```

Inspect the debug messages and identify the failure point.

### 13.5 Step 5 — Verify External Dependencies

Check:

- Network connectivity
- DNS resolution
- Service availability
- Authentication configuration
- Target permissions
- Local environment

### 13.6 Step 6 — Change One Variable at a Time

Avoid changing multiple settings simultaneously.

For example, do not change the target, credentials, timeout, and authentication method in one attempt.

Changing one variable at a time makes it easier to identify the actual cause.

### 13.7 Step 7 — Document the Result

Record:

- Original command
- Error message
- NetExec version
- Protocol
- Target
- Troubleshooting steps
- Final result

### 13.8 Complete Workflow

```text
+-----------------------+
| Identify the Problem  |
+-----------------------+
            |
            v
+-----------------------+
| Reproduce with a      |
| Minimal Command       |
+-----------------------+
            |
            v
+-----------------------+
| Enable Verbose Output |
+-----------------------+
            |
            v
+-----------------------+
| Enable Debug Output   |
| if Necessary          |
+-----------------------+
            |
            v
+-----------------------+
| Verify Dependencies   |
+-----------------------+
            |
            v
+-----------------------+
| Change One Variable   |
| at a Time             |
+-----------------------+
            |
            v
+-----------------------+
| Document the Result   |
+-----------------------+
```

---

## 14. Security Considerations

Logs may contain sensitive information.

They should be handled with the same care as other assessment evidence.

### 14.1 Protect Log Files

Restrict access to log files containing:

- Usernames
- Passwords
- NTLM hashes
- Internal IP addresses
- Hostnames
- Domain information
- Authentication results

### 14.2 Avoid Publicly Sharing Debug Output

Debug output may reveal internal environment details.

Review the content before sharing it.

### 14.3 Store Evidence Securely

Use an approved storage location.

Avoid storing assessment logs in public repositories or unsecured directories.

### 14.4 Remove Sensitive Information Before Reporting

Reports should include the information required to support findings.

Do not unnecessarily expose credentials or other sensitive operational data.

### 14.5 Maintain Assessment Integrity

Preserve original logs when they are required as evidence.

If redacted copies are created, keep the original evidence protected and document the redaction process.

---

## 15. Practical Exercises

Complete the following exercises in an authorized laboratory.

### Exercise 1 — Create a Command Log

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log smb-assessment.log
```

Verify that the log file is created and inspect its contents.

### Exercise 2 — Enable Global Logging

Locate the NetExec configuration file.

Set:

```ini
log_mode = True
```

Run an authorized laboratory command and identify the resulting log.

### Exercise 3 — Compare Logging Methods

Compare:

```bash
--log smb-assessment.log
```

with:

```ini
log_mode = True
```

Explain the difference between command-specific and global logging.

### Exercise 4 — Enable Verbose Output

Run:

```bash
nxc smb <authorized_target> --verbose
```

Identify the additional information displayed.

### Exercise 5 — Enable Debug Output

Run:

```bash
nxc smb <authorized_target> --debug
```

Compare the output with the verbose execution.

### Exercise 6 — Diagnose a Connection Problem

Use an authorized laboratory target.

Check its network reachability and SMB port availability.

Explain why a failed ping does not always indicate that a service is unavailable.

### Exercise 7 — Diagnose an Authentication Problem

Use an intentionally incorrect credential in a controlled lab.

Observe the result and explain the difference between an authentication failure and a connection failure.

Do not repeat attempts against accounts subject to real lockout policies.

### Exercise 8 — Inspect Database Workspace

Open:

```bash
nxcdb
```

List the available workspaces and switch to the intended laboratory workspace.

Explain how an incorrect workspace can make assessment results appear missing.

### Exercise 9 — Build a Troubleshooting Record

Create a short record containing:

- NetExec version
- Protocol
- Authorized target
- Original command
- Error message
- Verbose output
- Debug output
- Identified cause
- Resolution

### Exercise 10 — Create a Troubleshooting Checklist

Prepare a checklist that can be reused when investigating NetExec connection and authentication problems.

---

## 16. Knowledge Check

**1. Which option writes the current command's output to a custom file?**

A) `--debug`  
B) `--log`  
C) `--verbose`  
D) `--timeout`

**2. Which configuration setting enables global logging?**

A) `debug_mode = True`  
B) `verbose_mode = True`  
C) `log_mode = True`  
D) `output_mode = True`

**3. What is the difference between `--log` and global logging?**

A) They perform exactly the same operation  
B) `--log` records the current command, while global logging records activity across commands  
C) Global logging disables terminal output  
D) `--log` changes authentication behavior  

**4. Which option enables additional operational information?**

A) `--verbose`  
B) `--no-progress`  
C) `--local-auth`  
D) `--shares`

**5. Which option enables debug-level information?**

A) `--log`  
B) `--debug`  
C) `--timeout`  
D) `--threads`

**6. Does a failed ping always mean the target is unavailable?**

A) Yes  
B) No

**7. What should be checked when a hostname cannot be reached?**

A) DNS resolution  
B) Progress bar  
C) Workspace name only  
D) Log filename  

**8. What should be done when authentication fails repeatedly?**

A) Continue trying passwords without limits  
B) Ignore account lockout policies  
C) Verify credentials and authentication context  
D) Increase the thread count  

**9. Why should debug logs be protected?**

A) They may contain sensitive operational information  
B) They cannot be opened later  
C) They automatically delete credentials  
D) They disable network communication  

**10. What is a good troubleshooting practice?**

A) Change all settings simultaneously  
B) Change one variable at a time  
C) Ignore the error message  
D) Delete the database immediately  

---

## 17. Key Takeaways

In this lesson, you learned:

- Why logging is important.
- How to record command output with `--log`.
- How to enable global logging through `nxc.conf`.
- The difference between command-specific and global logging.
- How to use `--verbose`.
- How to use `--debug`.
- How to interpret common output indicators.
- How to investigate connection failures.
- How to troubleshoot authentication problems.
- How to investigate protocol-specific errors.
- How to verify database workspaces.
- How to diagnose configuration problems.
- How to follow a systematic troubleshooting workflow.
- How to protect sensitive log information.

Effective troubleshooting requires a structured process. Identify the failure, collect relevant information, verify external dependencies, change one variable at a time, and document the final result.

---

## 18. Next Lesson

In the next lesson, we will study **Best Practices**.

Topics will include:

- Authorized assessment scope
- Credential handling
- Target management
- Responsible enumeration
- Safe execution practices
- Logging and evidence management
- Database organization
- Operational consistency
- Assessment documentation
- Common mistakes to avoid

---

## 19. References

- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [NetExec — Logging](https://www.netexec.wiki/getting-started/log-your-results)
- [NetExec — Database General Usage](https://www.netexec.wiki/getting-started/database)
- [NetExec — Authentication](https://www.netexec.wiki/getting-started/using-credentials)
- [Kali Linux — NetExec Package Documentation](https://www.kali.org/tools/netexec/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>