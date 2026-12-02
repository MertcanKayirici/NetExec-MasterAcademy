# 17 - WinRM Execution

> **NetExec Master Academy — Course 17**

---

## 1. Introduction

WinRM provides remote management and command execution capabilities on Windows systems.

NetExec uses the WinRM protocol to authenticate to remote systems and execute commands when the authenticated account has the required permissions.

WinRM execution is commonly used for:

- Remote command execution
- PowerShell command execution
- Remote system administration
- Configuration inspection
- Authorized security assessments
- Automated Windows management

This lesson explains how NetExec executes commands through WinRM, how to interpret execution results, and how to troubleshoot common problems.

All commands in this lesson are intended for authorized environments and isolated training labs.

---

## 2. WinRM Execution Fundamentals

WinRM execution allows a client to send commands to a remote Windows system through the WinRM service.

The execution process can be simplified into the following stages:

```text
+----------------------+
|    NetExec Client    |
+----------------------+
           |
           v
+----------------------+
|   WinRM Connection   |
+----------------------+
           |
           v
+----------------------+
|    Authentication    |
+----------------------+
           |
           v
+----------------------+
|  Permission Check    |
+----------------------+
           |
           v
+----------------------+
|   Command Execution  |
+----------------------+
           |
           v
+----------------------+
|    Output Returned   |
+----------------------+
```

The process requires:

1. A reachable WinRM service.
2. Valid authentication credentials.
3. Sufficient permissions for remote execution.
4. A valid command.
5. A functioning execution and output channel.

Successful authentication alone does not guarantee that every remote operation is permitted.

---

## 3. Command Execution with NetExec

NetExec provides two primary command execution options for WinRM.

| Option | Description |
|---|---|
| `-x` | Executes a Windows command |
| `-X` | Executes a PowerShell command |

The options are similar in purpose but use different command execution contexts.

### 3.1 General Command Structure

Windows command execution:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "<command>"
```

PowerShell command execution:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -X "<powershell_command>"
```

### 3.2 Executing a Windows Command

The `-x` option executes a command through the Windows command execution interface.

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -x "whoami"
```

The `whoami` command displays the identity associated with the execution context.

Example output:

```text
WINRM       192.0.2.10  5985  SERVER01  [*] http://192.0.2.10:5985/wsman
WINRM       192.0.2.10  5985  SERVER01  [+] EXAMPLE\lab_user:LabPassword123! (Pwn3d!)
WINRM       192.0.2.10  5985  SERVER01  [+] Executed command
WINRM       192.0.2.10  5985  SERVER01  example\lab_user
```

The returned identity helps verify which account context executed the command.

### 3.3 Executing a PowerShell Command

The `-X` option is used for PowerShell commands.

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X '$PSVersionTable'
```

This displays information about the PowerShell environment.

The `$PSVersionTable` variable contains information such as:

- PowerShell version
- Edition
- Compatible versions
- Operating system information

PowerShell commands can also retrieve system information.

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X 'Get-ComputerInfo'
```

### 3.4 Difference Between `-x` and `-X`

| Feature | `-x` | `-X` |
|---|---|---|
| Execution Context | Windows command | PowerShell |
| Typical Commands | `whoami`, `hostname`, `ipconfig` | `Get-Process`, `Get-Service` |
| Shell Environment | CMD-oriented | PowerShell-oriented |
| Main Purpose | Windows command execution | PowerShell command execution |

Choose the execution option according to the command being executed.

---

## 4. Authentication and Execution Permissions

WinRM authentication and command execution permissions are separate concepts.

An account may successfully authenticate to WinRM without having sufficient privileges for every requested operation.

### 4.1 Successful Authentication

A successful authentication result indicates that the target accepted the supplied credentials.

Example:

```text
[+] EXAMPLE\lab_user:LabPassword123!
```

This confirms that authentication succeeded.

It does not independently prove that the account can execute remote commands.

### 4.2 The Pwn3d Indicator

NetExec uses the `(Pwn3d!)` indicator to identify accounts that have the relevant remote execution capability.

Example:

```text
[+] EXAMPLE\lab_user:LabPassword123! (Pwn3d!)
```

For WinRM, this indicates that the account has code execution capability through the protocol.

It should not automatically be interpreted as Domain Administrator membership.

### 4.3 Permission Requirements

Remote execution depends on the permissions assigned to the account and the target's WinRM configuration.

Relevant factors include:

- WinRM endpoint authorization
- Local group memberships
- Remote management permissions
- PowerShell session configuration
- Target security policies

An account that can connect to a WinRM endpoint may still encounter access restrictions when attempting particular operations.

---

## 5. Executing System Information Commands

System information commands are useful for understanding the remote execution environment.

They can help verify the target hostname, operating system, user context, and network configuration.

### 5.1 Current User

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -x "whoami"
```

Purpose:

- Identify the execution identity.
- Verify the remote command execution context.

### 5.2 Hostname

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -x "hostname"
```

Purpose:

- Identify the remote computer name.
- Compare the hostname with the expected target.

### 5.3 Operating System Information

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X 'Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber'
```

Purpose:

- Retrieve operating system information.
- Identify the Windows version and build number.

### 5.4 Network Configuration

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -x "ipconfig /all"
```

Purpose:

- Inspect network interfaces.
- Identify configured IP addresses.
- Review DNS and network settings.

Only collect network information that is relevant to the authorized assessment.

---

## 6. PowerShell Execution Examples

PowerShell provides a more advanced environment for Windows administration and system inspection.

### 6.1 Listing Running Processes

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X 'Get-Process | Select-Object -First 10 ProcessName, Id'
```

This retrieves a limited list of running processes.

### 6.2 Listing Windows Services

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X 'Get-Service | Select-Object -First 10 Name, Status'
```

This displays selected Windows services and their status.

### 6.3 Checking Disk Information

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X 'Get-Volume'
```

This retrieves information about available storage volumes.

### 6.4 Checking the PowerShell Environment

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X '$PSVersionTable'
```

This displays the PowerShell environment and version information.

---

## 7. Command Output Handling

NetExec displays execution results through its logging system.

A typical execution result contains several parts.

Example:

```text
WINRM       192.0.2.10  5985  SERVER01  [+] Executed command
WINRM       192.0.2.10  5985  SERVER01  example\lab_user
```

### 7.1 Understanding the Output

| Output | Meaning |
|---|---|
| Target IP | Remote system address |
| Port | WinRM listener port |
| Hostname | Remote computer name |
| Authentication Result | Credential validation result |
| Executed command | Indicates command execution |
| Returned Data | Output produced by the command |

### 7.2 Successful Execution

A successful execution message indicates that NetExec completed the command execution operation.

The returned output should still be checked to confirm that the command produced the expected result.

### 7.3 Empty Output

An empty output does not always mean that execution failed.

Possible explanations include:

- The command does not produce standard output.
- The command produced output through another stream.
- The command completed without returning data.
- The remote operation encountered an output handling issue.

Use a simple command such as `whoami` to verify the execution path.

### 7.4 Output Interpretation

When analyzing command results, distinguish between:

1. Authentication success
2. Execution success
3. Command exit status
4. Returned command output

These are related but different indicators.

---

## 8. Executing Commands Against Multiple Targets

NetExec supports target specifications that allow commands to be executed against multiple authorized systems.

Targets can be supplied through supported target formats.

Example:

```bash
nxc winrm <authorized_target_1> <authorized_target_2> -u <lab_username> -p <lab_password> -x "hostname"
```

A target file can also be used.

Example:

```bash
nxc winrm targets.txt -u lab_user -p 'LabPassword123!' -x "hostname"
```

The target file should contain one authorized target per line.

Example file:

```text
192.0.2.10
192.0.2.11
192.0.2.12
```

NetExec processes the specified targets and displays the results separately.

For controlled assessments, use a clearly defined target list and avoid executing commands outside the approved scope.

---

## 9. Common Execution Problems

WinRM execution may fail even when the target is reachable.

| Error or Situation | Possible Explanation |
|---|---|
| Authentication failed | Credentials are invalid |
| Access denied | Account lacks required permissions |
| Connection refused | WinRM listener is unavailable |
| Connection timeout | Firewall or network issue |
| Command execution failed | Remote execution operation failed |
| Empty output | Command returned no visible output |
| PowerShell parsing error | Incorrect PowerShell syntax or quoting |
| Unexpected command arguments | Shell quoting or argument parsing problem |

### 9.1 Authentication Failure

Verify the username, password, and domain.

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

### 9.2 Access Denied

Authentication does not automatically provide permission to execute every operation.

Check the account's remote management permissions and the target's WinRM endpoint configuration.

### 9.3 Connection Problems

Verify the target's WinRM listener and network connectivity.

Default ports:

```text
5985 - HTTP
5986 - HTTPS
```

### 9.4 Command Quoting Problems

Commands containing spaces, quotation marks, variables, or special shell characters may require careful quoting.

For example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -X '$PSVersionTable'
```

The outer shell may interpret special characters before NetExec receives the command.

Use quoting that preserves the intended command.

---

## 10. Security Considerations

Remote command execution is a powerful administrative capability.

It should be used carefully and only within approved environments.

### 10.1 Least Privilege

Use accounts with only the permissions required for the task.

Avoid using highly privileged accounts when a lower-privileged account is sufficient.

### 10.2 Command Scope

Before execution:

- Confirm the target address.
- Confirm the approved assessment scope.
- Understand the command's expected behavior.
- Avoid unnecessary changes to the remote system.

### 10.3 Audit Logging

Remote execution can generate Windows event logs.

Administrators should monitor:

- WinRM operational events
- PowerShell operational events
- Security audit events
- Process creation events, when configured

### 10.4 Sensitive Information

Command output may contain usernames, network information, configuration details, or other sensitive data.

Store assessment results securely and avoid exposing credentials in reports or shared logs.

### 10.5 Avoid Unnecessary System Changes

Prefer read-only commands when inspecting systems.

If a command changes configuration or system state, obtain the required authorization and document the operation.

---

## 11. Practical Exercises

Complete the following exercises in an authorized Windows lab.

### Exercise 1 — Execute a Basic Windows Command

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Record the returned identity.

### Exercise 2 — Identify the Remote Host

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Compare the returned hostname with the expected target.

### Exercise 3 — Execute a PowerShell Command

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -X '$PSVersionTable'
```

Identify the PowerShell version.

### Exercise 4 — Retrieve Operating System Information

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -X 'Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version'
```

Record the operating system name and version.

### Exercise 5 — Inspect Running Services

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -X 'Get-Service | Select-Object -First 10 Name, Status'
```

Identify the returned service names and statuses.

### Exercise 6 — Compare Execution Options

Execute the following commands:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -X 'Get-Date'
```

Explain the difference between the execution contexts.

### Exercise 7 — Analyze Execution Results

For each command, identify:

- Authentication result
- Execution status
- Returned output
- Any reported error

Explain why authentication success and execution success should be evaluated separately.

---

## 12. Knowledge Check

**1. Which NetExec option executes a Windows command through WinRM?**

A) `-M`  
B) `-x`  
C) `--shares`  
D) `--users`  

**2. Which option is used for PowerShell command execution?**

A) `-X`  
B) `-x`  
C) `-d`  
D) `-k`  

**3. What does the `(Pwn3d!)` indicator represent for WinRM?**

A) Domain Administrator membership  
B) Successful file transfer  
C) Remote code execution capability through WinRM  
D) Disabled Windows Firewall  

**4. Which command displays the current execution identity?**

A) `hostname`  
B) `whoami`  
C) `ipconfig`  
D) `Get-Service`  

**5. Does successful authentication always guarantee permission to execute every command?**

A) Yes  
B) No  

**6. Which PowerShell variable provides information about the PowerShell environment?**

A) `$PSVersionTable`  
B) `$ComputerName`  
C) `$NetworkTable`  
D) `$ServiceList`  

**7. What should be checked when command execution returns no visible output?**

A) Assume the command succeeded  
B) Assume authentication failed  
C) Check the command, execution status, and output handling  
D) Disable the WinRM service  

---

## 13. Key Takeaways

In this lesson, you learned:

- How NetExec executes commands through WinRM.
- The difference between `-x` and `-X`.
- How to execute Windows and PowerShell commands.
- How to inspect the remote execution identity.
- How to retrieve basic system information.
- How to interpret authentication and execution results.
- How to execute commands against authorized target lists.
- How to troubleshoot common WinRM execution problems.
- Why remote execution permissions must be evaluated separately from authentication.

WinRM execution is an important capability for Windows remote administration and authorized security assessments. Understanding command execution, permissions, and output handling is essential for using NetExec effectively.

---

## 14. Next Lesson

In the next lesson, we will study **MSSQL Protocol**.

Topics will include:

- Introduction to Microsoft SQL Server
- MSSQL architecture
- Default MSSQL ports
- SQL Server authentication
- Windows authentication
- SQL Server permissions
- NetExec MSSQL protocol basics
- Security considerations

---

## 15. References

- [NetExec — WinRM Command Execution](https://www.netexec.wiki/winrm-protocol/command-execution)
- [NetExec — WinRM Protocol](https://www.netexec.wiki/winrm-protocol)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Learn — PowerShell Remoting](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/overview)
- [Microsoft Learn — Invoke-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command)
- [Microsoft Learn — Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance)
- [Microsoft Learn — Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>