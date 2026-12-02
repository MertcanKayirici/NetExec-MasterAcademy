# 18. WinRM Modules

## 1. Overview

Windows Remote Management (WinRM) is a Microsoft technology that enables remote management of Windows systems.

NetExec supports WinRM as one of its remote protocol implementations. It can authenticate against WinRM services and perform authorized remote management operations.

Unlike SMB, LDAP, and some other protocols, WinRM does not necessarily expose a dedicated collection of NetExec modules.

This distinction is important: NetExec's module framework is protocol-aware, and module availability depends on the installed version and the protocol implementation.

This lesson explores:

- The relationship between WinRM and NetExec.
- WinRM module availability.
- How to inspect protocol capabilities.
- Built-in WinRM operations.
- Remote management permissions.
- Output interpretation and troubleshooting.
- How to determine whether a task requires a module or a built-in protocol option.

> **Lab restriction:** Perform all exercises only against systems you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain how NetExec integrates with WinRM.
- Understand the difference between protocol functionality and modules.
- Check whether WinRM modules are available.
- Inspect WinRM protocol options.
- Explain the relationship between authentication and remote execution.
- Identify common WinRM permissions and connectivity requirements.
- Troubleshoot common WinRM problems.
- Decide when a built-in option is more appropriate than a module.

---

## 3. Understanding WinRM in NetExec

### 3.1 What Is WinRM?

Windows Remote Management is Microsoft's implementation of the WS-Management protocol.

It provides a standardized mechanism for remote system management.

WinRM is commonly used for:

- Remote administration.
- PowerShell remoting.
- System management.
- Remote command execution.
- Automated administrative tasks.

Common WinRM ports:

| Port | Transport |
|---|---|
| 5985 | HTTP |
| 5986 | HTTPS |

These are the conventional default ports, although environments can use custom configurations.

### 3.2 WinRM in NetExec

NetExec provides a dedicated WinRM protocol implementation.

The general command structure is:

```bash
nxc winrm <target> [options]
```

For example, an authorized lab connection uses:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password>
```

NetExec attempts to establish a WinRM connection and authenticate using the supplied credentials.

### 3.3 Protocol Features vs. Modules

A protocol feature is implemented directly in the protocol handler.

A module is an additional component loaded through NetExec's module framework.

These concepts should not be confused.

| Feature | Description |
|---|---|
| WinRM authentication | Built-in protocol functionality |
| WinRM command execution | Built-in protocol functionality |
| WinRM module | An extension loaded through the module framework |
| WinRM protocol options | Arguments supported directly by the protocol implementation |

A feature does not become a module simply because it performs a specialized operation.

---

## 4. Checking WinRM Module Availability

### 4.1 List Available Modules

Use:

```bash
nxc winrm -L
```

This requests the available module list for the WinRM protocol.

The result depends on the installed NetExec version.

Do not assume that a module available under SMB or LDAP is also available under WinRM.

### 4.2 Inspect the Installed Version

Check your installed version:

```bash
nxc --version
```

Then inspect the WinRM protocol help:

```bash
nxc winrm --help
```

These commands help establish which functionality is supported by your local installation.

### 4.3 Understanding an Empty Module List

An empty module list does not mean that WinRM is unsupported.

It means that no modules are currently available for that protocol in the installed environment.

WinRM can still provide useful functionality through its built-in protocol operations.

This is an important distinction when designing an assessment workflow.

---

## 5. Built-in WinRM Functionality

### 5.1 Authentication

NetExec can test credentials against an authorized WinRM endpoint.

General structure:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password>
```

Authentication results help determine whether the supplied credentials are accepted by the service.

However, successful authentication does not automatically guarantee every remote management operation is permitted.

### 5.2 Remote Command Execution

WinRM supports remote command execution through NetExec's built-in functionality.

Example:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-x "whoami"
```

This executes a basic identity command in the authorized environment.

PowerShell execution can also be requested:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-X '$PSVersionTable'
```

The distinction:

| Argument | Purpose |
|---|---|
| `-x` | Execute a command |
| `-X` | Execute a PowerShell command |

These are protocol capabilities, not module selections.

### 5.3 Local Authentication

When the target uses a local account rather than a domain account, NetExec provides the `--local-auth` option.

General example:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password> \
--local-auth
```

Use this only when the account is intentionally configured as a local account on the target.

### 5.4 Output Handling

NetExec provides output-related options for supported protocols.

For WinRM, inspect the installed help before relying on an option:

```bash
nxc winrm --help
```

For example, `--no-output` can suppress command output in supported execution workflows.

Always distinguish between a command that executed successfully and a command whose output was successfully retrieved.

---

## 6. WinRM Permissions

### 6.1 Authentication vs. Authorization

A successful authentication result indicates that the credentials were accepted.

It does not prove that the account has all necessary permissions for remote administration.

WinRM access depends on the server configuration and account authorization.

### 6.2 Remote Management Groups

Windows environments can use groups such as:

- Remote Management Users.
- Administrators.

Membership and policy configuration affect the operations available to an account.

The exact requirements depend on the server's configuration and the requested operation.

### 6.3 PowerShell Remoting Configuration

WinRM relies on Windows remote management configuration.

Potential requirements include:

- WinRM service availability.
- Configured listeners.
- Firewall rules.
- Appropriate authentication settings.
- Account authorization.
- PowerShell remoting configuration.

A reachable port alone does not prove that remote management is fully operational.

---

## 7. Understanding WinRM Output

Consider this hypothetical output:

```text
WINRM 10.10.10.20 5985 SERVER01 [*] Connecting
WINRM 10.10.10.20 5985 SERVER01 [+] Authentication successful
```

This indicates that the authentication attempt succeeded.

Now consider:

```text
WINRM 10.10.10.20 5985 SERVER01 [+] Authentication successful
WINRM 10.10.10.20 5985 SERVER01 [-] Command execution failed
```

This illustrates an important point:

Authentication success and command execution success are separate outcomes.

When analyzing results, record:

1. Target address.
2. WinRM port.
3. Authentication status.
4. Account context.
5. Requested operation.
6. Execution status.
7. Error details.

---

## 8. Troubleshooting WinRM

### 8.1 Connection Refused

Possible causes:

- WinRM service is not running.
- Incorrect target port.
- Firewall restrictions.
- No listener configured.

Recommended checks:

- Confirm the target address.
- Verify the expected WinRM port.
- Check whether the service is available.
- Review firewall and listener configuration.

### 8.2 Authentication Failure

Possible causes:

- Incorrect credentials.
- Incorrect domain context.
- Local and domain authentication mismatch.
- Server authentication policy restrictions.

Recommended checks:

- Verify the account credentials.
- Confirm the account type.
- Check the domain configuration.
- Review server-side authentication requirements.

### 8.3 Authentication Succeeds but Execution Fails

Possible causes:

- Insufficient permissions.
- Remote management authorization restrictions.
- PowerShell remoting configuration problems.
- Execution policy or application restrictions.

Do not assume that successful authentication grants administrative privileges.

### 8.4 HTTPS or Certificate Errors

WinRM over HTTPS commonly uses TCP port 5986.

Potential issues include:

- Untrusted certificates.
- Certificate name mismatch.
- Expired certificates.
- TLS configuration incompatibility.

Review certificate and trust configuration rather than disabling security controls.

### 8.5 Module Not Found

If a requested WinRM module cannot be found:

1. Run `nxc winrm -L`.
2. Confirm the installed NetExec version.
3. Verify that the module supports WinRM.
4. Check the module documentation.
5. Consider whether the required operation is already available as a built-in WinRM option.

---

## 9. Practical Exercises

All exercises must be performed in an authorized lab.

### Exercise 1: Inspect WinRM Capabilities

Run:

```bash
nxc winrm --help
```

Tasks:

1. Identify the available protocol options.
2. Find the authentication-related arguments.
3. Identify the remote execution arguments.
4. Record the supported port configuration options.

### Exercise 2: Check Module Availability

Run:

```bash
nxc winrm -L
```

Tasks:

1. Record the output.
2. Determine whether modules are available.
3. Compare the result with the SMB module list.
4. Explain why protocol-specific module availability matters.

### Exercise 3: Perform an Authorized Authentication Check

Use a designated lab account:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password>
```

Tasks:

1. Record the authentication result.
2. Identify the endpoint port.
3. Explain whether the account was accepted.
4. Do not assume administrative privileges from authentication alone.

### Exercise 4: Understand Remote Execution

In a controlled lab, run:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-x "whoami"
```

Tasks:

1. Record the command output.
2. Identify the account context.
3. Explain the difference between authentication and execution.
4. Compare the `-x` and `-X` options.

### Exercise 5: Diagnose a Failed Connection

Assume the following hypothetical situation:

```text
WINRM connection failed
```

Write a troubleshooting checklist covering:

- Network connectivity.
- Port availability.
- WinRM service state.
- Listener configuration.
- Firewall settings.
- Authentication requirements.

---

## 10. Knowledge Check

**Question 1:** Which command selects the WinRM protocol?

A. `nxc smb`  
B. `nxc winrm`  
C. `nxc ldap`  
D. `nxc mssql`

**Question 2:** Which port is commonly used by WinRM over HTTP?

A. 445  
B. 389  
C. 5985  
D. 3389

**Question 3:** Which port is commonly used by WinRM over HTTPS?

A. 5986  
B. 1433  
C. 636  
D. 22

**Question 4:** What does `-x` do in a WinRM command?

A. Lists modules  
B. Executes a command  
C. Changes the target  
D. Lists credentials

**Question 5:** Does successful WinRM authentication guarantee permission to execute every command?

A. Yes  
B. No

**Question 6:** What does an empty WinRM module list indicate?

A. WinRM is unsupported  
B. No modules are available for that protocol in the current environment  
C. Authentication is disabled  
D. The target is offline

**Question 7:** Which command displays WinRM protocol help?

A. `nxc winrm --help`  
B. `nxc --database`  
C. `nxc smb -L`  
D. `nxc ldap --users`

---

## 11. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |

---

## 12. Key Takeaways

- WinRM is a remote management protocol for Windows systems.
- NetExec supports WinRM through its dedicated protocol implementation.
- WinRM functionality includes authentication and remote command execution.
- `nxc winrm -L` checks module availability.
- Module availability is protocol-specific.
- Built-in protocol features are not the same as modules.
- `-x` executes commands, while `-X` executes PowerShell commands.
- Common WinRM ports are 5985 for HTTP and 5986 for HTTPS.
- Authentication success does not guarantee remote execution authorization.
- Always inspect the installed version and protocol help before relying on specific functionality.

---

## 13. Next Lesson

**Lesson 19 — MSSQL Modules**

In the next lesson, we will explore:

- MSSQL module architecture.
- Discovering available MSSQL modules.
- Inspecting module options.
- Executing authorized MSSQL modules.
- Understanding database permissions.
- SQL Server security considerations.
- Module output and troubleshooting.

---

## 14. References

1. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

3. NetExec Official Documentation — WinRM Authentication  
   https://www.netexec.wiki/winrm-protocol/authentication

4. Microsoft Learn — Windows Remote Management  
   https://learn.microsoft.com/en-us/windows/win32/winrm/portal

5. Microsoft Learn — About Remote Management  
   https://learn.microsoft.com/en-us/powershell/scripting/security/remoting/

---

**NetExec Master Academy**  
*Understand the protocol. Master the tool. Practice responsibly.*