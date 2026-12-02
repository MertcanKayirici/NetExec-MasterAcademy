# Lesson 56 — Troubleshooting Lab

## 1. Overview

Troubleshooting is an essential skill when working with NetExec. A failed command does not always indicate an authentication problem. The cause may be related to installation, Python dependencies, DNS resolution, network connectivity, protocol configuration, credentials, database state, or module compatibility.

A systematic troubleshooting process helps identify the actual cause instead of repeatedly changing commands without understanding the problem.

This lesson focuses on:

- Diagnosing installation and execution problems.
- Checking NetExec dependencies and environment configuration.
- Identifying DNS and network connectivity failures.
- Understanding authentication and protocol errors.
- Troubleshooting workspace and database problems.
- Diagnosing module loading issues.
- Collecting useful diagnostic information.
- Following a structured troubleshooting workflow.

**Lab scope:** All practical exercises must use systems you own or are explicitly authorized to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Identify common NetExec installation problems.
2. Verify the active NetExec installation.
3. Recognize Python environment and dependency conflicts.
4. Diagnose DNS resolution and connectivity failures.
5. Distinguish authentication failures from connection failures.
6. Investigate protocol-specific problems.
7. Troubleshoot database and workspace issues.
8. Identify module loading and compatibility errors.
9. Use verbose and debug output effectively.
10. Document troubleshooting results.

---

## 3. A Systematic Troubleshooting Method

Avoid changing several settings simultaneously. Doing so makes it difficult to identify which change resolved the problem.

Use the following process:

<CodeBlock language="mermaid" editable={false}>
flowchart TD
    A["Problem detected"] --> B["Reproduce the problem"]
    B --> C["Collect error output"]
    C --> D["Check installation and environment"]
    D --> E["Check DNS and connectivity"]
    E --> F["Check protocol and authentication"]
    F --> G["Check database or module"]
    G --> H{"Root cause identified?"}
    H -->|No| I["Enable diagnostic output"]
    I --> C
    H -->|Yes| J["Apply one corrective action"]
    J --> K["Repeat the original test"]
    K --> L["Document the result"]
</CodeBlock>

### 3.1 Reproduce the Problem

First, identify:

- Which command produced the error?
- Which protocol was involved?
- Which target was used?
- Did the problem occur consistently?
- Did the command work previously?
- Was NetExec recently updated?
- Did the environment or configuration change?

### 3.2 Collect Evidence

Record the original command and error message.

For example:

```text
Problem:
NetExec cannot establish an SMB connection.

Protocol:
SMB

Target:
<authorized_target>

Observed error:
Connection refused

First occurrence:
<assessment_date>

Recent changes:
Unknown
```

Avoid immediately reinstalling NetExec. The problem may be unrelated to the installation.

---

## 4. Installation and Execution Problems

Installation problems can prevent NetExec from starting or cause unexpected runtime behavior.

### 4.1 Command Not Found

Example:

```text
nxc: command not found
```

Possible causes:

- NetExec is not installed.
- The executable directory is not included in `PATH`.
- The shell has not reloaded its environment.
- NetExec was installed in a different Python environment.

Check whether the command is available:

```bash
which nxc
which NetExec
which nxcdb
```

Check the current PATH:

```bash
echo "$PATH"
```

For a pipx installation, inspect installed applications:

```bash
pipx list
```

If the pipx executable directory is missing from PATH:

```bash
pipx ensurepath
```

Restart the terminal or reload the shell configuration.

### 4.2 Multiple NetExec Installations

A common source of confusion is having multiple installations.

For example:

- An operating-system package.
- A pipx installation.
- A manually installed development version.

Check the executable paths:

```bash
which -a nxc
which -a NetExec
```

If different installations exist, determine which executable is being used.

Do not uninstall packages until you understand which installation is active and what depends on it.

### 4.3 Python Module Not Found

Example:

```text
ModuleNotFoundError: No module named 'nxc'
```

Possible explanations:

- The executable points to an incorrect Python environment.
- The installation is incomplete.
- A package was installed under a different user.
- Multiple installations conflict.

For pipx installations:

```bash
pipx list
```

Inspect the installed package and its environment before making changes.

If the pipx installation is confirmed to be broken, a normal-user reinstall may be appropriate:

```bash
pipx uninstall netexec
pipx install git+https://github.com/Pennyw0rth/NetExec
```

Do not install NetExec with `sudo pipx` merely to make a command available system-wide. The official installation guidance recommends using pipx as the normal user.

### 4.4 Missing Python Headers

An installation may fail while building a dependency.

Example:

```text
fatal error: Python.h: No such file or directory
```

This generally indicates that the Python development headers are missing.

On Debian-based systems, the relevant development package is commonly:

```bash
sudo apt install python3-dev
```

The exact package may depend on the Python version used by the installation environment.

### 4.5 Rust-Related Build Errors

Some dependencies require Rust during installation.

A possible error may mention a failed wheel build.

Check Rust availability:

```bash
rustc --version
cargo --version
```

If Rust is missing, follow the official Rust installation instructions and restart the shell before retrying.

**Important:** Do not repeatedly reinstall dependencies without first identifying the missing build component.

---

## 5. Environment and Dependency Troubleshooting

Python-based tools depend on compatible packages and runtime environments.

### 5.1 Check the Active Python Version

```bash
python3 --version
```

Check pip:

```bash
python3 -m pip --version
```

Check pipx:

```bash
pipx --version
```

The active Python version is not necessarily the Python interpreter used inside a pipx-managed application environment.

### 5.2 Avoid Mixing Installation Methods

Avoid installing the same application through several package managers without a clear reason.

For example:

```text
System package manager
        |
        +---- NetExec installation A

pipx
        |
        +---- NetExec installation B

Manual Python environment
        |
        +---- NetExec installation C
```

These installations may have different dependency versions and executable locations.

Choose one installation method for normal use and maintain it consistently.

### 5.3 Updating NetExec

For a pipx installation:

```bash
pipx upgrade netexec
```

If you need to reinstall the latest repository version:

```bash
pipx reinstall netexec
```

Before updating:

1. Record the current version.
2. Preserve relevant configuration and database files.
3. Review release notes.
4. Update the application.
5. Run basic verification commands.
6. Confirm that the expected functionality still works.

Do not assume that every release supports identical behavior.

---

## 6. DNS and Network Connectivity Problems

A NetExec command may fail before authentication is attempted.

This often happens when the target cannot be resolved or reached.

### 6.1 DNS Resolution Failure

Example:

```text
The DNS query name does not exist
```

Possible causes:

- Incorrect hostname.
- DNS server unavailable.
- Missing DNS record.
- Incorrect DNS configuration.
- Lab domain not configured correctly.

Check hostname resolution:

```bash
getent hosts <authorized_hostname>
```

You can also use:

```bash
nslookup <authorized_hostname>
```

If the hostname does not resolve, investigate DNS before troubleshooting authentication.

### 6.2 Connection Refused

Example:

```text
Connection refused
```

This usually means the target actively rejected the connection.

Possible explanations:

- The service is not running.
- The service is listening on another port.
- A firewall or network device rejected the connection.
- The service is configured to reject the connection.

Check connectivity to the expected service port:

```bash
nc -vz <authorized_target> 445
```

For SMB, TCP port 445 is commonly used.

For other protocols, check the relevant service port.

### 6.3 Connection Timeout

Example:

```text
Connection timed out
```

Possible explanations:

- The target is unreachable.
- Network routing is incorrect.
- A firewall silently drops traffic.
- The service is unavailable.
- The target address is incorrect.

Check basic network connectivity:

```bash
ping <authorized_target>
```

A failed ping does not prove that a host is offline. ICMP may be blocked while the target's services remain accessible.

### 6.4 DNS and Connectivity Are Different

| Problem | What it indicates | First investigation |
|---|---|---|
| DNS failure | Hostname cannot be resolved | DNS configuration |
| Connection refused | Connection actively rejected | Service and port |
| Connection timeout | No response within the timeout | Routing, filtering, service |
| Authentication failure | Connection may exist, but credentials were rejected | Credentials and account configuration |

Do not treat these conditions as interchangeable.

---

## 7. Authentication Problems

Authentication errors can have several causes.

### 7.1 Incorrect Credentials

Example:

```text
STATUS_LOGON_FAILURE
```

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain.
- Account restrictions.
- Password expiration.
- Authentication policy restrictions.

Verify the credentials through an approved administrative process.

Do not respond to authentication failures by attempting password spraying or unauthorized credential guessing.

### 7.2 Special Characters in Credentials

Shell interpretation can change the value of a password containing special characters.

For example:

```bash
nxc smb <authorized_target> -u <lab_username> -p 'Example!Password'
```

Quoting helps prevent the shell from interpreting special characters.

For credentials beginning with a dash, the official documentation recommends using the long argument format with an equals sign:

```bash
nxc smb <authorized_target> -u='-lab_username' -p='-lab_password'
```

Use placeholders in shared documentation and never expose real credentials in command histories or public logs.

### 7.3 Domain and Local Account Confusion

An account may exist locally on a machine or within an Active Directory domain.

These are not necessarily interchangeable.

When authentication fails, verify:

- Whether the account is local or domain-based.
- Whether the correct domain was supplied.
- Whether the target expects local authentication.
- Whether the account is enabled.
- Whether the account is permitted to authenticate through the selected service.

### 7.4 Authentication Success Without Expected Privileges

Successful authentication does not necessarily mean the account has administrative access.

Check the protocol-specific privilege information and validate the account's actual permissions through authorized methods.

---

## 8. Protocol-Specific Troubleshooting

Different protocols have different requirements.

### 8.1 SMB

Common issues:

- TCP port 445 unavailable.
- SMB service disabled.
- Incorrect credentials.
- SMB signing or security configuration differences.
- Domain and local account confusion.
- Network filtering.

Basic diagnostic command:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Investigate the service and authentication result separately.

### 8.2 LDAP

Common issues:

- Incorrect domain controller hostname.
- DNS configuration problems.
- LDAP service unavailable.
- Incorrect domain information.
- TLS or certificate configuration problems.
- Insufficient permissions for the requested operation.

Basic diagnostic command:

```bash
nxc ldap <domain_controller_fqdn> -u <lab_username> -p <lab_password> --verbose
```

Verify that the domain controller resolves correctly and that the relevant LDAP service is reachable.

### 8.3 WinRM

Common issues:

- WinRM service not configured.
- TCP port 5985 or 5986 unavailable.
- Account lacks remote-management permissions.
- Authentication policy restrictions.
- HTTPS certificate problems.

Basic diagnostic command:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

A successful SMB connection does not prove that WinRM is available.

### 8.4 MSSQL

Common issues:

- SQL Server service unavailable.
- Incorrect instance name.
- SQL authentication disabled or restricted.
- Incorrect SQL credentials.
- Firewall restrictions.
- Encryption or certificate negotiation problems.

Basic diagnostic command:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Verify the SQL Server configuration and authentication mode independently.

### 8.5 SSH

Common issues:

- SSH service unavailable.
- Incorrect port.
- Incorrect username or password.
- Private-key configuration problems.
- Host-key verification issues.
- Account restrictions.

Basic diagnostic command:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Remember that SSH authentication and SMB authentication are independent.

### 8.6 RDP

Common issues:

- Remote Desktop disabled.
- TCP port 3389 unavailable.
- Account not permitted to log in remotely.
- Network-level authentication requirements.
- Account restrictions.

Basic diagnostic command:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

A successful RDP connection check does not automatically establish that every remote desktop operation is permitted.

---

## 9. Database and Workspace Troubleshooting

NetExec maintains data and configuration in its application directory.

The default location is:

```text
~/.nxc/
```

The location can be changed through the `NXC_PATH` environment variable.

### 9.1 Workspace Not Found

Possible causes:

- Incorrect workspace name.
- Workspace was not created.
- Different NetExec data directories are being used.
- A different user is running NetExec.

Open the database interface:

```bash
nxcdb
```

Inspect available commands:

```text
help
```

List workspaces:

```text
workspace list
```

Select the intended workspace:

```text
workspace <workspace_name>
```

### 9.2 Database Appears Empty

Possible causes:

- No relevant records were collected.
- The wrong workspace is active.
- The wrong protocol context is selected.
- The current user has a different NetExec data directory.
- The database contains no records for the selected category.

Verify the workspace and protocol context before concluding that data has been lost.

### 9.3 Database Permission Problems

If NetExec cannot access its database files:

1. Identify the active user.
2. Check ownership of the NetExec data directory.
3. Check file permissions.
4. Identify whether different installation methods created files under different users.
5. Correct ownership only after confirming the intended data directory.

Avoid deleting database files as an initial troubleshooting step.

### 9.4 Database Integrity

Before performing maintenance:

- Preserve a backup.
- Confirm the active workspace.
- Confirm the protocol database.
- Document the reason for maintenance.
- Avoid destructive database operations unless explicitly required.

---

## 10. Module Troubleshooting

NetExec modules may fail because of incorrect names, missing dependencies, invalid options, or compatibility problems.

### 10.1 Module Not Found

Example:

```text
Module not found: <module_name>
```

Possible causes:

- Incorrect module name.
- Module unavailable in the installed version.
- Module belongs to a different protocol.
- Installation is outdated or incomplete.

Inspect the available module list:

```bash
nxc smb -L
```

For protocol-specific module information, consult the corresponding NetExec documentation and installed version.

### 10.2 Invalid Module Options

Example:

```text
ModuleOptionsError
```

Possible causes:

- Required option missing.
- Incorrect option name.
- Invalid option value.
- Option not supported by the module.

Inspect module options:

```bash
nxc smb -M <module_name> --options
```

Use the correct protocol and module name.

### 10.3 Module Dependency Problems

A module may depend on an external Python package or another component.

When this occurs:

1. Read the complete error message.
2. Identify the missing dependency.
3. Check the official installation documentation.
4. Confirm the active NetExec environment.
5. Install dependencies using the supported installation method.
6. Retest in the authorized lab.

Do not install random packages from untrusted sources.

### 10.4 Module Compatibility

A module may behave differently across NetExec versions.

Record:

- NetExec version.
- Protocol.
- Module name.
- Module options.
- Error output.
- Relevant dependency versions.

This information is useful when investigating whether a problem is caused by the module, environment, or version.

---

## 11. Using Diagnostic Output Effectively

When normal output does not explain a problem, increase the diagnostic detail.

### 11.1 Verbose Mode

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Use this to obtain additional operational information.

### 11.2 Debug Mode

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug
```

Use this when you need deeper diagnostic information.

Debug output may reveal:

- Connection initialization.
- DNS resolution details.
- Protocol execution stages.
- Module loading behavior.
- Exceptions and stack-related information.

### 11.3 Save Diagnostic Output

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug --log troubleshooting.log
```

Preserve the output securely.

Before sharing it, remove or mask authentication secrets and sensitive internal information.

### 11.4 Do Not Confuse Error Categories

A useful troubleshooting report should identify the failure category.

| Category | Example |
|---|---|
| Installation | Executable not found |
| Runtime | Python module missing |
| DNS | Hostname cannot be resolved |
| Network | Connection timeout |
| Service | Connection refused |
| Authentication | Logon failure |
| Authorization | Insufficient permissions |
| Database | Workspace or database access problem |
| Module | Module not found |
| Compatibility | Unsupported option or dependency |

Correct classification reduces unnecessary troubleshooting steps.

---

## 12. Practical Lab

### Lab Environment

Use an authorized Windows lab machine and a Linux system running NetExec.

Required placeholders:

```text
Target: <authorized_target>
Hostname: <authorized_hostname>
Domain controller: <domain_controller_fqdn>
Username: <lab_username>
Password: <lab_password>
```

### Exercise 1 — Verify the Installation

Run:

```bash
nxc --version
nxc --help
nxcdb
```

Tasks:

1. Verify that NetExec starts.
2. Identify the installed version.
3. Confirm that help information is displayed.
4. Verify that the database interface opens.
5. Record the executable locations.

### Exercise 2 — Check the Environment

Run:

```bash
which -a nxc
which -a nxcdb
python3 --version
pipx list
echo "$PATH"
```

Tasks:

1. Identify the active executable.
2. Determine whether multiple installations exist.
3. Identify the Python environment used for your general shell.
4. Explain why it may differ from NetExec's pipx environment.

### Exercise 3 — Diagnose DNS

Run:

```bash
getent hosts <authorized_hostname>
```

Then:

```bash
nslookup <authorized_hostname>
```

Tasks:

1. Record the resolution result.
2. Identify the returned address.
3. Determine whether the hostname resolves.
4. Explain what you would investigate if resolution failed.

### Exercise 4 — Check Service Connectivity

For an authorized SMB lab host:

```bash
nc -vz <authorized_target> 445
```

Tasks:

1. Record the connection result.
2. Distinguish a successful connection from a refused connection.
3. Explain what a timeout could indicate.
4. Avoid assuming that a failed ping means the host is unavailable.

### Exercise 5 — Diagnose SMB Authentication

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --verbose
```

Tasks:

1. Identify whether the connection reaches the SMB service.
2. Identify the authentication result.
3. Distinguish a connection problem from a credential problem.
4. Record any privilege information reported.

### Exercise 6 — Collect Debug Evidence

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --debug --log troubleshooting.log
```

Tasks:

1. Preserve the output.
2. Identify diagnostic messages.
3. Locate the relevant error, if present.
4. Explain why debug output may contain sensitive information.

### Exercise 7 — Inspect the Database

Run:

```bash
nxcdb
```

Then:

```text
help
workspace list
```

Tasks:

1. Identify the active workspace.
2. Inspect the available protocol contexts.
3. Check whether expected records exist.
4. Explain what you would investigate if the database appeared empty.

### Exercise 8 — Inspect Module Availability

Run:

```bash
nxc smb -L
```

Choose an available module and inspect its options:

```bash
nxc smb -M <module_name> --options
```

Tasks:

1. Verify that the module exists.
2. Review its required options.
3. Identify any dependencies mentioned in its documentation.
4. Explain how you would investigate a module loading error.

### Exercise 9 — Write a Troubleshooting Report

Create:

```text
NetExec_Assessment/06_Report/troubleshooting-report.md
```

Use this structure:

```markdown
# NetExec Troubleshooting Report

## Environment

- Operating System:
- NetExec Version:
- Installation Method:
- Python Version:

## Problem Description

- Protocol:
- Target:
- Original Command:
- Observed Error:

## Investigation

- Installation Check:
- DNS Check:
- Connectivity Check:
- Authentication Check:
- Database Check:
- Module Check:

## Root Cause

## Corrective Action

## Verification

## Final Result
```

Only document checks you actually performed.

---

## 13. Troubleshooting Decision Table

Use this table as a quick reference.

| Symptom | First check | Next investigation |
|---|---|---|
| `nxc: command not found` | `which nxc` | PATH and installation |
| `ModuleNotFoundError` | `pipx list` | Environment and package installation |
| `Python.h` missing | Python development headers | Install matching development package |
| Rust build failure | `rustc --version` | Rust installation and build requirements |
| DNS error | `getent hosts` | DNS configuration |
| Connection refused | `nc -vz` | Service status and port |
| Connection timeout | Network route and filtering | Firewall and service availability |
| Logon failure | Credential and account validation | Domain and account restrictions |
| Workspace missing | `workspace list` | Active data directory |
| Empty database | Workspace and protocol context | Collection history |
| Module not found | `nxc <protocol> -L` | Module availability and version |
| Invalid module options | `--options` | Required option names and values |

---

## 14. Knowledge Check

**Question 1:** Which command can identify the executable path used by the shell?

A. `nxc --debug`  
B. `which nxc`  
C. `nxcdb`  
D. `ping nxc`

**Question 2:** What is a common cause of `ModuleNotFoundError`?

A. The target is offline.  
B. An incorrect or incomplete Python environment.  
C. SMB signing is enabled.  
D. The target has a firewall.

**Question 3:** What does `Connection refused` generally indicate?

A. The supplied password is incorrect.  
B. The connection was actively rejected.  
C. DNS is always broken.  
D. The database is empty.

**Question 4:** Does a failed ping prove that the target is offline?

A. Yes.  
B. No.

**Question 5:** Which command lists NetExec SMB modules?

A. `nxc smb -L`  
B. `nxc smb --database`  
C. `nxc smb --workspace`  
D. `nxc smb --install`

**Question 6:** What should you do before performing potentially destructive database maintenance?

A. Delete the active workspace.  
B. Preserve a backup and verify the target database.  
C. Reinstall NetExec immediately.  
D. Remove the entire `~/.nxc` directory.

**Question 7:** What is the main purpose of debug mode?

A. Improve authentication success.  
B. Hide errors.  
C. Provide detailed diagnostic information.  
D. Delete previous logs.

**Question 8:** Which is the best troubleshooting approach?

A. Change multiple settings simultaneously.  
B. Reinstall everything after every error.  
C. Reproduce, classify, investigate, correct, and verify.  
D. Ignore error messages.

---

## 15. Answer Key

| Question | Correct answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | C |
| 8 | C |

---

## 16. Key Takeaways

- Troubleshooting should follow a structured process.
- Installation and environment problems are different from network problems.
- DNS resolution should be checked before investigating hostname-based connections.
- Connection failures and authentication failures are different categories.
- Protocols have different service requirements.
- Python environment conflicts can cause execution problems.
- Database issues should be investigated before performing maintenance.
- Module availability and compatibility depend on the installed version.
- Verbose and debug modes help collect additional diagnostic information.
- Preserve logs and document corrective actions.
- Always verify that the original problem has been resolved.

---

## 17. Next Lesson

**Lesson 57 — Complete Enumeration Workflow**

The next lesson brings together the concepts covered throughout the academy.

You will build a structured, authorized enumeration workflow that includes:

- Scope validation.
- Target discovery.
- Protocol selection.
- Authentication checks.
- SMB and LDAP enumeration.
- Service-specific assessment.
- Database organization.
- Evidence collection.
- Reporting and validation.

---

## 18. References

1. NetExec Official Wiki — Installation on Unix  
   https://www.netexec.wiki/getting-started/installation/installation-on-unix

2. NetExec Official Wiki — Installation on Windows  
   https://www.netexec.wiki/getting-started/installation/installation-on-windows

3. NetExec Official Wiki — Post Installation Setup  
   https://www.netexec.wiki/getting-started/installation/setting-up-tab-completion

4. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

5. NetExec Official Repository — Connection Handling  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py

6. NetExec Official Repository — Main Execution Logic  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

7. NetExec Official Repository — Releases  
   https://github.com/Pennyw0rth/NetExec/releases

---

**NetExec Master Academy**  
*Learn. Enumerate. Analyze. Troubleshoot.*

**Part 05 — Practical Labs**  
**Lesson 56 of 58**