# NetExec WinRM Protocol Reference

## 1. Overview

Windows Remote Management (WinRM) is Microsoft's implementation of the WS-Management protocol.

It allows administrators to manage Windows systems remotely through a network connection.

WinRM is commonly used for:

- Remote PowerShell sessions
- Remote command execution
- Windows administration
- Server management
- Automation
- Remote system configuration

NetExec provides WinRM functionality for authorized Windows security assessments.

**Protocol command:**

```bash
nxc winrm <target> [options]
```

### Default Ports

| Port | Protocol | Description |
|---|---|---|
| 5985/TCP | HTTP | Standard WinRM HTTP listener |
| 5986/TCP | HTTPS | WinRM over TLS |

**Important:** WinRM being enabled does not automatically mean every user can access it. Authentication and authorization are separate requirements.

---

## 2. WinRM Protocol Basics

### 2.1 How WinRM Works

WinRM uses WS-Management to exchange management requests between systems.

A typical connection involves:

1. Client identifies the remote WinRM endpoint.
2. Client establishes an HTTP or HTTPS connection.
3. Authentication is performed.
4. The server evaluates the user's permissions.
5. Authorized management operations are executed.

### 2.2 WinRM Endpoint

A typical WinRM endpoint is:

```text
http://<authorized_hostname>:5985/wsman
```

HTTPS endpoint:

```text
https://<authorized_hostname>:5986/wsman
```

### 2.3 Important Components

| Component | Description |
|---|---|
| WinRM Service | Windows remote management service |
| WS-Management | Management communication protocol |
| HTTP Listener | Receives HTTP-based WinRM requests |
| HTTPS Listener | Receives TLS-protected WinRM requests |
| PowerShell Remoting | Remote PowerShell functionality |
| Authentication | Validates user identity |
| Authorization | Determines permitted operations |

---

## 3. Basic WinRM Commands

### 3.1 Display WinRM Help

```bash
nxc winrm --help
```

### 3.2 Basic Connectivity Check

```bash
nxc winrm <authorized_target>
```

### 3.3 Check Multiple Authorized Targets

```bash
nxc winrm <authorized_target_range>
```

### 3.4 Read Targets from a File

```bash
nxc winrm targets.txt
```

### 3.5 Verbose Output

```bash
nxc winrm <authorized_target> --verbose
```

### 3.6 Debug Output

```bash
nxc winrm <authorized_target> --debug
```

### 3.7 Disable Progress Output

```bash
nxc winrm <authorized_target> --no-progress
```

---

## 4. WinRM Authentication

### 4.1 Password Authentication

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.2 Domain Authentication

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain>
```

Using `-d` specifies the domain context and can avoid NetExec needing an initial SMB connection to determine domain information.

### 4.3 Local Account Authentication

```bash
nxc winrm <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.4 NTLM Hash Authentication

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.5 LAPS Authentication

NetExec supports LAPS-related authentication functionality.

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --laps
```

LAPS manages local administrator passwords on Windows computers. Access to the managed password depends on the relevant Active Directory permissions and LAPS configuration.

### 4.6 Authentication Options

| Option | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--local-auth` | Authenticate using a local account |
| `--laps` | Use LAPS-related authentication functionality |
| `-id` | Use credentials stored in the NetExec database |

### 4.7 Important Authentication Notes

- A valid account does not necessarily have WinRM access.
- WinRM authorization depends on the account's group membership and endpoint configuration.
- Local and domain accounts must be distinguished.
- Passwords containing special characters should be quoted.
- Use only approved credentials in authorized environments.

---

## 5. WinRM Connection Configuration

### 5.1 HTTP and HTTPS

WinRM commonly uses:

- HTTP on TCP 5985
- HTTPS on TCP 5986

The actual listener configuration depends on the Windows system.

### 5.2 Specify a Port

NetExec supports a protocol-specific port setting.

```bash
nxc winrm <authorized_target> \
    --port <port_number>
```

Example for the default HTTP port:

```bash
nxc winrm <authorized_target> \
    --port 5985
```

Example for the default HTTPS port:

```bash
nxc winrm <authorized_target> \
    --port 5986
```

### 5.3 Connection Considerations

| Condition | Recommended Check |
|---|---|
| TCP 5985 unavailable | Check HTTP listener and firewall |
| TCP 5986 unavailable | Check HTTPS listener and certificate configuration |
| Authentication rejected | Verify credentials and authentication configuration |
| Access denied | Review WinRM authorization |
| Connection timeout | Check network path and target availability |

Do not assume that changing the port alone enables HTTPS. The target must have a correctly configured HTTPS listener.

---

## 6. WinRM Authentication Results

### 6.1 Successful Authentication

Example output:

```text
WINRM 192.0.2.10 5985 SERVER01
[*] http://192.0.2.10:5985/wsman
[+] LAB\administrator:******** (Pwn3d!)
```

The example is illustrative.

### 6.2 Understanding Pwn3d!

NetExec may append `(Pwn3d!)` to a successful WinRM authentication result.

For WinRM, this indicates that the account has remote command execution capability through the protocol.

It should not be interpreted as proof that the account is a Domain Admin.

### 6.3 Authentication vs. Authorization

| Result | Meaning |
|---|---|
| Authentication successful | Credentials were accepted |
| WinRM access permitted | Account can access the WinRM endpoint |
| `(Pwn3d!)` | NetExec identifies remote command execution capability |
| Access denied | Account lacks the required access or permission |

---

## 7. Remote Command Execution

### 7.1 Overview

NetExec supports remote Windows command execution through WinRM.

The `-x` option executes a Windows command.

### 7.2 Basic Command Execution

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "hostname"
```

### 7.3 Identify the Current User

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "whoami"
```

### 7.4 Display Network Configuration

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "ipconfig /all"
```

### 7.5 Display Operating System Information

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "systeminfo"
```

### 7.6 Important Notes

- Command execution requires sufficient remote management permissions.
- The target must have an accessible WinRM listener.
- Commands execute in the security context of the authenticated account.
- Remote execution may be monitored by Windows security controls.

---

## 8. PowerShell Command Execution

### 8.1 Overview

NetExec provides the `-X` option for PowerShell command execution.

### 8.2 Display PowerShell Version Information

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X '$PSVersionTable'
```

### 8.3 Identify the Current User

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X 'whoami'
```

### 8.4 Display Computer Information

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X 'Get-ComputerInfo'
```

### 8.5 List Running Services

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X 'Get-Service'
```

### 8.6 List Running Processes

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X 'Get-Process'
```

### 8.7 Command Execution Options

| Option | Description |
|---|---|
| `-x` | Execute a Windows command |
| `-X` | Execute a PowerShell command |
| `--no-output` | Suppress command output |

---

## 9. SAM Database Assessment

### 9.1 Overview

The Security Account Manager (SAM) stores local Windows account information.

NetExec provides a SAM-related option for authorized security assessments.

### 9.2 SAM Option

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    --sam
```

### 9.3 Security Considerations

SAM data is sensitive.

When performing an authorized assessment:

- Verify the scope before accessing account data.
- Protect generated credential material.
- Avoid sharing collected hashes.
- Store assessment output securely.
- Follow the organization's evidence-handling policy.

---

## 10. LSA Secret Assessment

### 10.1 Overview

The Local Security Authority (LSA) manages Windows security-related information.

LSA-related secrets may contain sensitive authentication material.

### 10.2 LSA Option

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    --lsa
```

### 10.3 Security Considerations

- LSA-related information is highly sensitive.
- Access generally requires elevated permissions.
- Collected material must be protected.
- Use this functionality only when explicitly included in the assessment scope.

---

## 11. Credential Dump Method Configuration

NetExec versions supporting WinRM credential collection may expose a dump-method setting.

Inspect the installed version:

```bash
nxc winrm --help
```

### 11.1 Dump Method

Where supported, the `--dump-method` option selects the method used for credential-related operations.

Example syntax:

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    --dump-method <method>
```

Possible method names and availability depend on the installed NetExec version.

Do not assume a method is supported without checking the local help output.

---

## 12. WinRM Modules

### 12.1 Overview

NetExec has a protocol-specific module architecture.

However, module availability differs between protocols.

Do not assume that modules available for SMB or LDAP are also available for WinRM.

### 12.2 Check Available Modules

```bash
nxc winrm -L
```

### 12.3 Inspect a Module

If a WinRM-compatible module is available:

```bash
nxc winrm -M <module_name> --options
```

### 12.4 Execute a Module

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -M <module_name>
```

### 12.5 Module Compatibility

Always verify:

- Whether the module supports WinRM
- Required permissions
- Required options
- Whether it changes target state
- Whether it generates sensitive output

The module list is version-dependent.

---

## 13. Output and Logging

### 13.1 Save Results to a Log

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --log winrm-assessment.log
```

### 13.2 Save Command Output

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "hostname" | tee winrm-output.txt
```

### 13.3 Append Results

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "whoami" | tee -a winrm-output.txt
```

### 13.4 Evidence Checklist

Record:

- Target IP
- Hostname
- WinRM port
- HTTP or HTTPS
- Authentication method
- Account used
- Authentication result
- Remote execution capability
- Command execution results
- Security-related findings
- Assessment timestamp
- NetExec version

---

## 14. Common WinRM Workflows

### Workflow 1: Check WinRM Availability

```bash
nxc winrm <authorized_target>
```

Purpose:

- Identify an accessible WinRM endpoint.
- Confirm whether the target responds to WinRM requests.

### Workflow 2: Verify Authorized Credentials

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain>
```

Purpose:

- Verify credentials.
- Specify the authentication domain.
- Avoid relying on an initial SMB connection for domain discovery.

### Workflow 3: Verify Remote Execution Capability

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "whoami"
```

Purpose:

- Confirm remote command execution.
- Identify the security context.

### Workflow 4: Collect Basic System Information

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X 'Get-ComputerInfo'
```

Purpose:

- Collect system information.
- Record the operating system environment.

### Workflow 5: Review Local Account Security

```bash
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    --sam
```

Purpose:

- Perform an authorized local account security assessment.

---

## 15. WinRM Command Quick Reference

| Task | Command |
|---|---|
| Help | `nxc winrm --help` |
| Basic connectivity | `nxc winrm <target>` |
| Password authentication | `-u <user> -p <password>` |
| Domain authentication | `-d <domain>` |
| Local authentication | `--local-auth` |
| NTLM hash | `-u <user> -H <hash>` |
| LAPS authentication | `--laps` |
| Specify port | `--port <port>` |
| Windows command | `-x "<command>"` |
| PowerShell command | `-X "<command>"` |
| Suppress output | `--no-output` |
| SAM assessment | `--sam` |
| LSA assessment | `--lsa` |
| Dump method | `--dump-method <method>` |
| List modules | `-L` |
| Module options | `-M <module> --options` |
| Module execution | `-M <module>` |
| Save log | `--log <file>` |
| Verbose output | `--verbose` |
| Debug output | `--debug` |

---

## 16. WinRM Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection timeout | Network or firewall issue | Check TCP 5985/5986 |
| Connection refused | WinRM listener unavailable | Verify WinRM service and listener |
| Authentication failure | Incorrect credentials | Verify account and domain |
| Access denied | Insufficient WinRM permissions | Review account group membership |
| HTTP connection failure | HTTP listener unavailable | Verify port 5985 |
| HTTPS connection failure | TLS listener or certificate issue | Review port 5986 and certificate configuration |
| Command execution failure | Insufficient permissions | Verify remote execution authorization |
| PowerShell execution failure | PowerShell or endpoint configuration | Review PowerShell remoting configuration |
| LAPS authentication failure | Missing permission or incorrect password | Verify LAPS access rights and current password |
| SAM/LSA operation failure | Insufficient privileges | Verify administrative permissions |
| Module unavailable | No compatible module installed | Inspect `nxc winrm -L` |

### Diagnostic Commands

```bash
# Check NetExec version
nxc --version

# Display WinRM options
nxc winrm --help

# Test WinRM connectivity
nxc winrm <authorized_target>

# Test authorized authentication
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain>

# Test remote command execution
nxc winrm <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "hostname"

# Enable debug output
nxc winrm <authorized_target> --debug
```

---

## 17. Best Practices

1. Verify WinRM availability before authentication testing.
2. Distinguish HTTP from HTTPS listeners.
3. Use the correct port and hostname.
4. Specify the domain when necessary.
5. Distinguish local accounts from domain accounts.
6. Verify remote execution permissions separately from authentication.
7. Use harmless diagnostic commands for initial validation.
8. Avoid unnecessary remote command execution.
9. Treat SAM and LSA output as sensitive information.
10. Verify module compatibility before execution.
11. Protect all logs and collected evidence.
12. Avoid exposing credentials in shell history or shared documentation.
13. Check the installed NetExec version before using less common options.
14. Include WinRM authorization and configuration in the final security assessment.

---

## 18. References

### Official NetExec Documentation

- [WinRM Protocol](https://www.netexec.wiki/winrm-protocol)
- [WinRM Authentication](https://www.netexec.wiki/winrm-protocol/authentication)
- [WinRM Command Execution](https://www.netexec.wiki/winrm-protocol/command-execution)

### NetExec Source Code

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Wiki](https://www.netexec.wiki/)

### Microsoft Documentation

- [Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/portal)
- [Installation and Configuration for Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)
- [PowerShell Remoting](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/)

---

## 19. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 07 - WinRM Reference |
| Document Type | Protocol Command Reference |
| Language | English |
| Protocol | WinRM |
| Default Ports | TCP 5985 / 5986 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*