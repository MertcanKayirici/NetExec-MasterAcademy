# Lab 13 — WinRM Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** WinRM  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand Windows Remote Management, inspect NetExec's WinRM functionality, discover available modules, and perform controlled remote management assessments.

---

## 1. Lab Objectives

Windows Remote Management (WinRM) is a Microsoft implementation of the WS-Management protocol. It allows remote management of Windows systems through a standardized management interface.

NetExec supports WinRM authentication and remote command execution.

In this lab, you will learn how to:

- Understand WinRM fundamentals.
- Identify common WinRM ports.
- Check WinRM service availability.
- Authenticate to an authorized Windows target.
- Understand NetExec's WinRM protocol options.
- Discover whether WinRM modules are available.
- Distinguish built-in WinRM functionality from modules.
- Perform basic, controlled command execution.
- Interpret WinRM authentication results.
- Document remote management assessment findings.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| WinRM fundamentals | Understand the protocol |
| Service discovery | Identify WinRM endpoints |
| Authentication | Test authorized credentials |
| Protocol inspection | Review WinRM options |
| Module discovery | Check available modules |
| Command execution | Run a harmless test command |
| Output analysis | Interpret authentication and execution results |
| Documentation | Produce a WinRM assessment report |

---

## 2. WinRM Fundamentals

WinRM provides remote management capabilities for Windows systems.

It allows administrators and management tools to communicate with remote Windows machines.

### Common Uses

- Remote command execution.
- PowerShell remoting.
- Windows system administration.
- Remote configuration management.
- Automation and infrastructure management.

### WinRM Architecture

```text
              Linux Assessment Machine
                         |
                         v
                    NetExec
                         |
                         v
                    WinRM Client
                         |
                         v
                  Network Connection
                         |
                         v
                  Windows WinRM
                         |
             +-----------+-----------+
             |                       |
             v                       v
        Authentication         Remote Session
                                     |
                                     v
                              Command Execution
                                     |
                                     v
                                  Output
```

### Common WinRM Ports

| Port | Protocol | Description |
|---:|---|---|
| 5985 | HTTP | Default WinRM HTTP listener |
| 5986 | HTTPS | Default WinRM HTTPS listener |

These are default ports. Administrators can configure different listener ports.

### Important Components

| Component | Description |
|---|---|
| WinRM Service | Windows remote management service |
| WS-Management | Management protocol used by WinRM |
| PowerShell Remoting | Remote PowerShell functionality |
| HTTP Listener | WinRM endpoint using HTTP |
| HTTPS Listener | WinRM endpoint using HTTPS |
| Authentication | Mechanism used to verify remote identity |

---

## 3. WinRM vs Other Windows Remote Management Protocols

WinRM is not the only mechanism used to administer Windows systems.

| Protocol | Common Port | Primary Purpose |
|---|---:|---|
| SMB | 445 | File sharing and Windows network operations |
| WinRM | 5985 | HTTP-based remote management |
| WinRM over HTTPS | 5986 | Encrypted remote management |
| RDP | 3389 | Remote graphical desktop |
| WMI/DCOM | 135 + dynamic RPC | Windows management operations |

### Important Differences

**SMB**

Primarily provides network file sharing and other Windows network functionality.

**WinRM**

Provides remote management and command execution capabilities.

**RDP**

Provides interactive graphical access to a Windows desktop.

**WMI**

Provides access to Windows management information and operations.

NetExec implements these as separate protocol interfaces. Their authentication results and access requirements should not be treated as interchangeable.

---

## 4. WinRM Service Discovery

Before attempting authentication, determine whether the target exposes a WinRM endpoint.

### 4.1 Check HTTP WinRM

```bash
nc -vz <authorized_target> 5985
```

### 4.2 Check HTTPS WinRM

```bash
nc -vz <authorized_target> 5986
```

### 4.3 Check HTTP Endpoint

```bash
curl -i http://<authorized_target>:5985/wsman
```

An HTTP response from the endpoint may indicate that the WinRM listener is reachable.

A response does not prove that authentication will succeed.

### 4.4 Check HTTPS Endpoint

```bash
curl -ik https://<authorized_target>:5986/wsman
```

The `-k` option disables certificate verification. Use it only for controlled diagnostic checks in a lab, not as a general production security practice.

### Service Discovery Checklist

```text
[ ] Target IP identified.
[ ] Port 5985 checked.
[ ] Port 5986 checked.
[ ] WinRM endpoint inspected.
[ ] HTTP/HTTPS configuration recorded.
[ ] Network access confirmed.
```

---

## 5. Basic NetExec WinRM Usage

NetExec uses the `winrm` protocol selector.

### 5.1 Check NetExec Version

```bash
nxc --version
```

### 5.2 Display WinRM Help

```bash
nxc winrm --help
```

### 5.3 Basic WinRM Connection

```bash
nxc winrm <authorized_target>
```

This checks the target using NetExec's WinRM protocol implementation.

### 5.4 Authenticated Connection

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

### 5.5 Specify the Domain

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-d <lab_domain>
```

The domain parameter can be particularly useful when SMB is unavailable and NetExec needs explicit domain context.

### 5.6 Local Account Authentication

For an explicitly authorized local Windows account:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--local-auth
```

Verify the availability of this option in the installed version:

```bash
nxc winrm --help
```

---

## 6. Understanding WinRM Authentication Results

A successful authentication result indicates that the supplied credentials were accepted through the WinRM authentication mechanism.

NetExec may display additional status information.

### Example Output

```text
WINRM  192.0.2.10  5985  WIN-SERVER
[*] http://192.0.2.10:5985/wsman

WINRM  192.0.2.10  5985  WIN-SERVER
[+] CORP\labuser:******** (Pwn3d!)
```

This is illustrative output.

### Understanding `Pwn3d!`

In NetExec's WinRM output, `Pwn3d!` indicates that the authenticated identity has command execution capability through the protocol.

This is different from a simple successful authentication result.

| Result | Interpretation |
|---|---|
| Connection failed | WinRM endpoint could not be reached or used |
| Authentication failed | Credentials were rejected |
| Authentication successful | Credentials were accepted |
| `Pwn3d!` | NetExec identified command execution capability |

### Important Considerations

- Successful SMB authentication does not guarantee WinRM access.
- Successful LDAP authentication does not guarantee WinRM access.
- A valid Windows account may not be permitted to use remote management.
- WinRM authorization can depend on local group membership and system configuration.

---

## 7. WinRM Module Discovery

This lab is titled WinRM Modules, but there is an important distinction between protocol functionality and module availability.

NetExec supports a common module interface across protocols, but not every protocol necessarily has additional modules.

### 7.1 List Available WinRM Modules

```bash
nxc winrm -L
```

### 7.2 Inspect a Candidate Module

If a module is listed:

```bash
nxc winrm -M <module_name> --options
```

### 7.3 Important Version Consideration

The availability of WinRM-specific modules depends on the installed NetExec release.

Some releases may return no additional WinRM modules.

If the list is empty:

- It does not mean WinRM is unsupported.
- It does not mean the WinRM protocol is unavailable.
- It means no additional modules are listed for that protocol in the installed environment.

The protocol may still provide authentication and remote command execution functionality.

### Module Discovery Results

| Check | Command | Purpose |
|---|---|---|
| WinRM help | `nxc winrm --help` | Display protocol functionality |
| Module listing | `nxc winrm -L` | Check available modules |
| Module inspection | `nxc winrm -M <module> --options` | Inspect a listed module |
| Version | `nxc --version` | Identify installed release |

### Module Availability Report

```text
NetExec Version:
WinRM Protocol Available:
WinRM Module Listing:
Available Modules:
Module Inspection:
Notes:
```

Do not invent module names or assume that SMB modules can be executed through WinRM.

---

## 8. Built-in WinRM Functionality

Even when no additional WinRM modules are available, NetExec provides built-in protocol functionality.

One important capability is remote command execution.

### Built-in Features

| Feature | Description |
|---|---|
| Authentication | Test authorized Windows credentials |
| CMD execution | Execute a Windows command |
| PowerShell execution | Execute a PowerShell command |
| Output handling | Retrieve command output |
| Protocol inspection | Check WinRM connection options |

These features are protocol functionality, not additional modules.

---

## 9. Controlled Remote Command Execution

Only perform command execution on systems explicitly included in your authorized assessment scope.

### 9.1 Execute a Basic CMD Command

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami"
```

The `-x` option is used for Windows command execution.

### 9.2 Check the Hostname

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "hostname"
```

### 9.3 Inspect the Current User

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami /all"
```

This displays information about the current security context.

### 9.4 Execute a PowerShell Command

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-X '$PSVersionTable'
```

The `-X` option is used for PowerShell execution.

### 9.5 Inspect the Operating System

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-X 'Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version'
```

### Command Comparison

| Option | Execution Environment | Example |
|---|---|---|
| `-x` | CMD | `-x "hostname"` |
| `-X` | PowerShell | `-X '$PSVersionTable'` |

Check the installed protocol help for exact option availability.

---

## 10. WinRM Authentication and Access Requirements

A Windows account may have valid credentials but still lack remote management permissions.

### Common Access Requirements

| Requirement | Description |
|---|---|
| Valid credentials | The account must authenticate successfully |
| WinRM service | The target must provide the service |
| Network access | Required WinRM port must be reachable |
| Authorization | Account must be permitted to access the endpoint |
| Remote management configuration | WinRM must be configured correctly |

### Common Group Context

Windows environments commonly use the following groups for remote management access:

- Administrators
- Remote Management Users

Actual access depends on local policy, endpoint configuration, and authorization rules.

### Authentication vs Authorization

These concepts must be distinguished.

**Authentication:** Who are you?

**Authorization:** What are you allowed to do?

A successful authentication does not automatically grant administrative privileges.

---

## 11. HTTP and HTTPS WinRM

WinRM can operate through HTTP or HTTPS listeners.

### HTTP

Default port:

```text
5985
```

### HTTPS

Default port:

```text
5986
```

### Comparison

| Property | HTTP | HTTPS |
|---|---|---|
| Default Port | 5985 | 5986 |
| Transport Encryption | Depends on configuration and protocol security | TLS |
| Certificate | Not required for the HTTP listener | Required |
| Endpoint | `/wsman` | `/wsman` |

WinRM's authentication and message protection mechanisms should be evaluated separately from the transport listener.

### Assessment Questions

1. Is the HTTP listener enabled?
2. Is the HTTPS listener enabled?
3. Is a valid certificate configured?
4. Are unnecessary listeners exposed?
5. Are network access controls applied?
6. Is remote management restricted to authorized systems?

---

## 12. WinRM Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | Listener unavailable | Check WinRM service |
| Timeout | Network filtering or routing problem | Verify connectivity |
| Authentication failed | Incorrect credentials | Verify lab credentials |
| Authentication succeeds but command fails | Authorization or execution restriction | Review account permissions |
| HTTPS certificate error | Certificate trust issue | Inspect certificate configuration |
| Domain authentication issue | Incorrect domain or DNS context | Verify domain and DNS |
| `Pwn3d!` not displayed | Command execution capability not established | Review access configuration |
| Module list is empty | No additional modules available | Check installed version |
| PowerShell command fails | Incorrect quoting or syntax | Review shell quoting |

### Connectivity Checks

```bash
nc -vz <authorized_target> 5985
```

```bash
nc -vz <authorized_target> 5986
```

### NetExec Diagnostics

```bash
nxc winrm --help
```

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--verbose
```

Use verbose output when investigating an authorized lab connection failure.

---

## 13. Practical Exercises

All exercises must be performed against an isolated Windows lab or explicitly authorized targets.

### Exercise 01 — Identify WinRM Ports

**Objective:** Check WinRM service availability.

```bash
nc -vz <authorized_target> 5985
```

```bash
nc -vz <authorized_target> 5986
```

Record:

| Port | Status | Notes |
|---|---|---|
| 5985 | | |
| 5986 | | |

### Exercise 02 — Inspect WinRM Help

**Objective:** Understand the installed protocol options.

```bash
nxc winrm --help
```

Record:

- Available options.
- Authentication-related arguments.
- Command execution arguments.
- Connection settings.

### Exercise 03 — Check WinRM Module Availability

**Objective:** Determine whether the installed version provides additional WinRM modules.

```bash
nxc winrm -L
```

Record:

```text
NetExec Version:
Module Listing:
Number of Available Modules:
Module Names:
Observations:
```

If no modules are listed, record that result rather than assuming a missing installation.

### Exercise 04 — Test Authorized Authentication

**Objective:** Verify an authorized lab account.

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

Record:

- Authentication result.
- Target hostname.
- Domain or local account context.
- WinRM endpoint.
- Additional status information.

### Exercise 05 — Verify the Remote Identity

**Objective:** Execute a harmless identity command.

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami"
```

Record:

- Returned identity.
- Authentication status.
- Command execution status.

### Exercise 06 — Inspect the Remote Operating System

**Objective:** Collect basic system information.

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-X 'Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version'
```

Record:

- Operating system.
- Version.
- Execution result.

### Exercise 07 — Compare CMD and PowerShell

**Objective:** Understand the difference between `-x` and `-X`.

Run:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "hostname"
```

Then:

```bash
nxc winrm <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-X '$PSVersionTable'
```

Explain the differences between the two execution methods.

### Exercise 08 — Build a WinRM Inventory

**Objective:** Consolidate your assessment results.

| Category | Result |
|---|---|
| Target | |
| Hostname | |
| WinRM HTTP | |
| WinRM HTTPS | |
| Authentication | |
| Command Execution | |
| Available Modules | |
| Account Context | |
| OS Version | |
| Access Limitations | |

---

## 14. Security Recommendations

| Observation | Recommended Action |
|---|---|
| WinRM exposed to unnecessary networks | Restrict access using firewall rules |
| Unnecessary HTTP listener | Review whether HTTPS is required |
| Weak remote management access controls | Apply least privilege |
| Excessive administrative accounts | Review privileged group membership |
| Unmanaged remote management endpoints | Maintain an accurate asset inventory |
| Unprotected credentials | Use approved secret management |
| Excessive command execution permissions | Review authorization policies |
| Untrusted HTTPS certificates | Deploy and maintain trusted certificates |

### Assessment Principles

1. Do not assume WinRM availability means administrative access.
2. Do not assume a valid account has command execution permissions.
3. Prefer HTTPS where appropriate for the environment.
4. Restrict WinRM to authorized management networks.
5. Avoid unnecessary remote commands.
6. Record the exact authentication and execution results.
7. Do not modify remote configuration during discovery without approval.

---

## 15. WinRM Assessment Report

Use this template to document your findings.

```markdown
# WinRM Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target:
- Assessment Scope:

## Service Discovery

- HTTP Listener:
- HTTPS Listener:
- HTTP Port:
- HTTPS Port:

## Authentication

- Username:
- Domain or Local Account:
- Authentication Result:
- Execution Capability:

## Module Discovery

- Module Listing:
- Available Modules:
- Module Inspection:
- Notes:

## Remote Command Execution

| Command | Execution Method | Result |
|---|---|---|
| whoami | CMD | |
| hostname | CMD | |
| $PSVersionTable | PowerShell | |

## System Information

- Hostname:
- Operating System:
- Version:
- Current Identity:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

- Network Restrictions:
- Authentication Restrictions:
- Execution Restrictions:
- Module Availability:

## Conclusion

Summarize WinRM availability, access permissions, and security observations.
```

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Check version | `nxc --version` |
| WinRM help | `nxc winrm --help` |
| Basic connection | `nxc winrm <target>` |
| Authentication | `nxc winrm <target> -u <user> -p '<pass>'` |
| Specify domain | `nxc winrm <target> -u <user> -p '<pass>' -d <domain>` |
| Local authentication | `nxc winrm <target> -u <user> -p '<pass>' --local-auth` |
| List modules | `nxc winrm -L` |
| Inspect module | `nxc winrm -M <module> --options` |
| Execute CMD | `nxc winrm <target> -u <user> -p '<pass>' -x "whoami"` |
| Execute PowerShell | `nxc winrm <target> -u <user> -p '<pass>' -X '$PSVersionTable'` |
| Check HTTP port | `nc -vz <target> 5985` |
| Check HTTPS port | `nc -vz <target> 5986` |

---

## 17. Lab Completion Checklist

```text
[ ] Understand WinRM fundamentals.
[ ] Understand WS-Management.
[ ] Identify common WinRM ports.
[ ] Understand HTTP and HTTPS listeners.
[ ] Check WinRM service availability.
[ ] Display WinRM protocol help.
[ ] Understand WinRM authentication.
[ ] Distinguish authentication from authorization.
[ ] Check available WinRM modules.
[ ] Understand built-in protocol functionality.
[ ] Execute a harmless CMD command.
[ ] Execute a harmless PowerShell command.
[ ] Interpret Pwn3d! output.
[ ] Document remote system information.
[ ] Complete the assessment report.
[ ] Complete the knowledge check.
```

---

## 18. Knowledge Check

1. What is Windows Remote Management?
2. What is WS-Management?
3. Which ports are commonly used by WinRM?
4. What is the difference between HTTP and HTTPS WinRM?
5. Which NetExec protocol selector is used for WinRM?
6. How do you display WinRM help?
7. How do you check available WinRM modules?
8. Does an empty module list mean WinRM is unsupported?
9. What is the difference between authentication and authorization?
10. What does `Pwn3d!` indicate in WinRM output?
11. What is the difference between `-x` and `-X`?
12. Why might a valid Windows account fail to access WinRM?
13. Why should remote command execution be restricted?
14. What security considerations apply to WinRM listeners?
15. What information should be included in a WinRM assessment report?

---

## 19. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec — WinRM Authentication](https://www.netexec.wiki/winrm-protocol/authentication)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Learn — Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/portal)
- [Microsoft Learn — Installation and Configuration for Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)

---

**Lab 13 Complete — WinRM Modules**

**Next Lab:** `14_MSSQL_Modules.md`

The next lab introduces Microsoft SQL Server through NetExec's MSSQL protocol implementation, including connection discovery, authentication, module discovery, and database assessment fundamentals.