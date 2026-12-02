# 12 - SMB Execution

> **NetExec Master Academy — Course 12**

---

## 1. Introduction

SMB execution is the process of running commands on a remote Windows system through the SMB protocol and its associated Windows services.

NetExec provides command execution capabilities that allow authorized users to perform remote administrative operations.

These capabilities are useful for:

- Verifying administrative access.
- Running basic system information commands.
- Performing authorized remote administration.
- Validating security configurations.
- Understanding remote execution mechanisms.

NetExec supports multiple execution methods, including WMI, Windows Task Scheduler, and Windows services.

General command structure:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "<command>"
```

**Lesson objective:** Understand SMB remote execution, learn the available execution methods, and interpret command execution results in an authorized lab environment.

---

## 2. Understanding SMB Remote Execution

Authentication establishes the identity of a user. Execution uses the authenticated session and the required permissions to perform an operation on the remote system.

A simplified workflow:

```text
NetExec Client
      |
      v
SMB Connection
      |
      v
Authentication
      |
      v
Permission Verification
      |
      v
Execution Method Selection
      |
      v
Remote Command Execution
      |
      v
Command Output
```

### Authentication vs Execution

| Concept | Description |
|---|---|
| Authentication | Verifies the supplied credentials |
| Authorization | Determines whether the account has permission |
| Execution | Runs a command on the remote system |
| Output | Returns information produced by the command |

Successful authentication does not automatically guarantee command execution.

Executing commands on Windows systems generally requires administrative privileges.

NetExec indicates recognized administrative access by appending `(Pwn3d!)` to successful authentication output.

---

## 3. NetExec Execution Options

NetExec provides two primary command execution options.

| Option | Description |
|---|---|
| `-x` | Executes a Windows command |
| `-X` | Executes a PowerShell command |

### Windows Command Execution

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "<command>"
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

The `whoami` command displays the account identity under which the command is running.

### Additional Examples

Display the computer name:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Display network configuration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "ipconfig"
```

Display operating system information:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "systeminfo"
```

These examples are intended for controlled lab systems.

---

## 4. PowerShell Execution

NetExec supports direct PowerShell command execution through the `-X` option.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "<powershell_command>"
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "$PSVersionTable"
```

The `$PSVersionTable` variable displays information about the installed PowerShell environment.

### Additional Examples

Display the current identity:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "whoami"
```

Display the computer name:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "hostname"
```

Display the current date:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "Get-Date"
```

### Windows Command vs PowerShell

| Feature | Windows Command | PowerShell |
|---|---|---|
| NetExec option | `-x` | `-X` |
| Execution environment | Windows command interpreter | PowerShell |
| Typical commands | `whoami`, `hostname` | `Get-Date`, `$PSVersionTable` |
| Main purpose | Basic Windows commands | PowerShell operations and system administration |

### Important Considerations

- PowerShell commands may require quotation marks.
- Special characters can be interpreted by the local shell.
- PowerShell availability and configuration depend on the target system.
- Execution permissions still apply.

---

## 5. SMB Execution Methods

NetExec uses different mechanisms to execute commands remotely.

The documented execution methods include:

1. `wmiexec`
2. `atexec`
3. `smbexec`

The methods use different Windows components and may behave differently depending on the target configuration.

### 5.1 WMIExec

WMIExec uses Windows Management Instrumentation (WMI) for remote command execution.

WMI is a Windows management infrastructure that provides access to system information and management operations.

Characteristics:

- Uses WMI and DCOM-related functionality.
- Requires appropriate remote management permissions.
- Depends on the target's WMI and firewall configuration.
- May fail when required RPC communication is blocked.

### 5.2 ATExec

ATExec uses the Windows Task Scheduler mechanism to execute commands.

Characteristics:

- Uses scheduled task functionality.
- Depends on the availability and permissions of the Task Scheduler service.
- Requires appropriate administrative access.
- May be affected by task scheduling restrictions and system policies.

### 5.3 SMBExec

SMBExec uses Windows service functionality to execute commands remotely.

Characteristics:

- Creates and runs a temporary service.
- Depends on Windows service management permissions.
- Requires access to the relevant administrative functionality.
- May be affected by service restrictions and endpoint security controls.

### Execution Method Comparison

| Method | Windows Component | Main Requirement |
|---|---|---|
| WMIExec | WMI / DCOM | Remote WMI access |
| ATExec | Task Scheduler | Permission to create and run scheduled tasks |
| SMBExec | Windows Services | Permission to manage services |

---

## 6. Execution Method Selection

NetExec can automatically try different execution methods when one fails.

The documented fallback order is:

```text
WMIExec
   |
   v
ATExec
   |
   v
SMBExec
```

This means NetExec attempts the available methods in sequence until an execution method succeeds or the available methods are exhausted.

### Selecting a Specific Method

The `--exec-method` option allows the user to select an execution method explicitly.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --exec-method <method>
```

Example using WMIExec:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --exec-method wmiexec
```

Example using ATExec:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --exec-method atexec
```

Example using SMBExec:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --exec-method smbexec
```

### Why Select a Specific Method?

Execution methods depend on different Windows components.

For example:

- WMIExec may fail because remote WMI communication is blocked.
- ATExec may fail because task scheduling permissions are restricted.
- SMBExec may fail because service creation is not permitted.

Selecting a method can help administrators identify which component is responsible for an execution failure.

---

## 7. Administrative Permissions

Remote command execution requires sufficient permissions on the target system.

A user may successfully authenticate through SMB but still lack the permissions required for remote execution.

### Example Authentication Result

```text
[+] EXAMPLE\user01
```

This indicates successful authentication.

However, it does not confirm that the account can execute remote commands.

### Example Administrative Result

```text
[+] EXAMPLE\administrator (Pwn3d!)
```

This indicates that NetExec identified administrative privileges relevant to its SMB operations.

### Permission Comparison

| Account Status | SMB Authentication | Remote Command Execution |
|---|---|---|
| Valid standard user | May succeed | Generally restricted |
| Valid local administrator | May succeed | Depends on remote permissions and policies |
| Valid domain administrator | May succeed | Depends on target configuration |
| Disabled account | Fails | Not available |

### Important Considerations

- Administrative privileges are required for the documented remote execution methods.
- Local security policies may affect remote administrative access.
- Remote UAC restrictions can influence local account behavior.
- Firewall and service configuration may prevent execution even when credentials are valid.

---

## 8. Command Output

After executing a command, NetExec attempts to display the command output.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Simplified output:

```text
SMB 192.0.2.10 445 SERVER01 [+] EXAMPLE\administrator (Pwn3d!)
SMB 192.0.2.10 445 SERVER01 [+] Executed command
SMB 192.0.2.10 445 SERVER01 SERVER01
```

The output contains several important pieces of information.

| Output | Meaning |
|---|---|
| `SMB` | Selected protocol |
| Target address | Remote system address |
| `445` | SMB service port |
| `SERVER01` | Remote computer name |
| `[+]` | Successful operation |
| `Executed command` | Command execution completed |
| Final output | Result returned by the command |

### Successful Execution

A successful execution result indicates that NetExec ran the requested command through the selected execution method.

### Failed Execution

A failed execution may result from:

- Insufficient permissions.
- Blocked WMI or DCOM communication.
- Task Scheduler restrictions.
- Service creation restrictions.
- Firewall rules.
- Endpoint security controls.
- Command syntax errors.

Successful authentication and successful execution must be evaluated separately.

---

## 9. Execution Output and Troubleshooting Options

NetExec provides additional options that can help control command execution behavior.

| Option | Description |
|---|---|
| `--exec-method` | Selects the execution method |
| `--no-output` | Disables command output retrieval |
| `--codec` | Specifies the codec used for output decoding |
| `--get-output-tries` | Controls the number of attempts to retrieve command output |

### Disabling Output Retrieval

The `--no-output` option disables command output retrieval.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --no-output
```

This can be useful when output retrieval is not required.

### Specifying an Output Codec

The `--codec` option controls how returned command output is decoded.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --codec <codec_name>
```

The correct codec depends on the target's output encoding.

### Important Considerations

- Disabling output retrieval does not mean the command was not executed.
- Output decoding problems do not necessarily indicate execution failure.
- Use the default settings unless troubleshooting requires a specific adjustment.
- Review the actual execution result rather than relying on a single output line.

---

## 10. Common SMB Execution Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Access denied | Insufficient privileges | Verify administrative permissions |
| WMI connection failed | WMI or DCOM communication problem | Review firewall and WMI configuration |
| Task Scheduler error | Task scheduling restrictions | Review service availability and permissions |
| Service creation failed | Insufficient service management permissions | Review service permissions |
| Command execution failed | Execution method could not complete | Review the selected method and error output |
| No command output | Output retrieval or decoding problem | Check output settings and codec |
| Command not found | Incorrect command or missing executable | Verify the command on the target |
| Connection timeout | Network or firewall restriction | Verify SMB and related management connectivity |

### Troubleshooting Workflow

```text
Command Execution Failure
          |
          v
Verify SMB Authentication
          |
          v
Check Administrative Privileges
          |
          v
Review Execution Method
          |
          v
Check Required Windows Component
          |
          v
Review Firewall and Security Policies
          |
          v
Check Command and Output Settings
          |
          v
Document the Result
```

---

## 11. Security Considerations

Remote command execution is a sensitive administrative capability.

It should only be used in systems and environments where explicit authorization exists.

### 11.1 Administrative Access

Use dedicated lab accounts with permissions appropriate to the exercise.

Avoid using unnecessary high-privilege accounts.

### 11.2 Execution Logging

Remote execution can generate Windows security and operational events.

Administrators should review relevant logs when investigating remote administrative activity.

### 11.3 Service and Task Management

Some execution methods interact with Windows services or scheduled tasks.

Temporary resources should be handled correctly, and unexpected services or tasks should be investigated.

### 11.4 Endpoint Security

Endpoint security products may detect or restrict remote command execution.

Do not disable security controls to force an execution method to work.

### 11.5 Authorized Scope

Only execute commands against approved lab systems or explicitly authorized assessment targets.

---

## 12. Practical Exercises

Perform these exercises only in your own authorized Windows lab environment.

### Exercise 1 — Basic Command Execution

Execute the `hostname` command.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Questions:

- Which option enables command execution?
- What information does `hostname` return?
- How can you identify successful execution?

### Exercise 2 — Identify the Execution Identity

Execute:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Questions:

- What does the output represent?
- Why is the execution identity important?
- Is the execution identity necessarily the same as the account running NetExec locally?

### Exercise 3 — PowerShell Execution

Display the PowerShell version table.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -X "$PSVersionTable"
```

Questions:

- What is the difference between `-x` and `-X`?
- What information does `$PSVersionTable` provide?

### Exercise 4 — Select an Execution Method

Use WMIExec:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --exec-method wmiexec
```

Questions:

- What does `--exec-method` control?
- Which Windows component does WMIExec use?

### Exercise 5 — Compare Execution Methods

In your authorized lab, compare the documented methods:

```text
wmiexec
atexec
smbexec
```

Record:

- Whether authentication succeeds.
- Whether the method completes execution.
- Whether output is returned.
- Any error messages.

Do not attempt to bypass security restrictions. Record and explain the restrictions instead.

### Exercise 6 — Output Handling

Execute a basic command with output retrieval disabled.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --no-output
```

Questions:

- What does `--no-output` change?
- Does disabling output retrieval necessarily mean execution failed?

---

## 13. Knowledge Check

1. What is SMB remote execution?
2. What is the difference between authentication and execution?
3. Which option executes a Windows command?
4. Which option executes a PowerShell command?
5. What does WMIExec use?
6. What is the purpose of ATExec?
7. How does SMBExec interact with Windows services?
8. What does `--exec-method` control?
9. Which execution methods are documented in the NetExec Wiki?
10. Why does remote execution generally require administrative privileges?
11. What does `(Pwn3d!)` indicate?
12. What does `--no-output` do?
13. What is the purpose of `--codec`?
14. Why can successful SMB authentication still result in execution failure?
15. Why should remote execution be limited to authorized environments?

---

## 14. Key Takeaways

After completing this lesson, you should be able to:

- Understand SMB remote command execution.
- Distinguish authentication, authorization, and execution.
- Use `-x` for Windows command execution.
- Use `-X` for PowerShell execution.
- Understand WMIExec, ATExec, and SMBExec.
- Select an execution method using `--exec-method`.
- Recognize the importance of administrative permissions.
- Interpret command execution output.
- Understand output retrieval and decoding options.
- Troubleshoot common execution errors.
- Apply responsible remote administration practices.

---

## 15. Next Lesson

We have learned how NetExec performs remote command execution through SMB.

Next, we will examine SMB modules and understand how NetExec extends its functionality through specialized operations.

**Next:** `13_SMB_Modules.md`

---

## References

- [NetExec Wiki — Executing Remote Commands](https://www.netexec.wiki/smb-protocol/command-execution/execute-remote-command)
- [NetExec Wiki — SMB Command Execution](https://www.netexec.wiki/smb-protocol/command-execution)
- [NetExec GitHub — SMB Protocol Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py)
- [Microsoft Learn — Windows Management Instrumentation](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page)
- [Microsoft Learn — Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)
- [Microsoft Learn — Windows Services](https://learn.microsoft.com/en-us/windows/win32/services/services)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>