# 16 - WinRM Protocol

> **NetExec Master Academy — Course 16**

---

## 1. Introduction

Windows Remote Management (WinRM) is a Microsoft implementation of the WS-Management protocol.

It provides a standardized way to manage Windows systems remotely through network-based communication.

WinRM is commonly used for:

- Remote Windows administration
- PowerShell Remoting
- Remote command execution
- System configuration
- Administrative automation
- Remote management operations

NetExec supports WinRM as one of its remote authentication and command execution protocols.

This lesson explains how WinRM works, its architecture, communication methods, ports, authentication mechanisms, and security considerations.

All commands in this lesson are intended for authorized environments and isolated training labs.

---

## 2. What Is WinRM?

WinRM is a remote management service that allows administrators and management applications to communicate with Windows systems.

It is based on the WS-Management protocol, which uses web service standards for remote system management.

WinRM enables clients to send management requests to remote computers and receive responses.

### 2.1 Main Characteristics

| Characteristic | Description |
|---|---|
| Protocol | WS-Management |
| Transport | HTTP or HTTPS |
| Default HTTP Port | 5985 |
| Default HTTPS Port | 5986 |
| Windows Integration | Native Windows management technology |
| Common Usage | Remote administration and PowerShell Remoting |

### 2.2 WinRM Communication

A simplified WinRM communication process:

```text
+----------------------+
|   Management Client  |
+----------------------+
           |
           | HTTP / HTTPS
           |
           v
+----------------------+
|     WinRM Service    |
+----------------------+
           |
           v
+----------------------+
|  Remote Management   |
|     Operations       |
+----------------------+
           |
           v
+----------------------+
|    Target System     |
+----------------------+
```

The client sends a request to the remote WinRM service.

The service processes the request and returns the appropriate response.

---

## 3. WinRM Architecture

WinRM consists of several components that work together to provide remote management functionality.

### 3.1 WinRM Service

The WinRM service runs on Windows systems and listens for incoming management requests.

Its responsibilities include:

- Receiving remote management requests
- Handling authentication
- Processing WS-Management messages
- Managing remote operations
- Returning responses to clients

The service runs under the Network Service account by default.

### 3.2 WS-Management

WS-Management defines how management information is exchanged between systems.

It provides a standardized communication model for remote management operations.

WinRM uses this protocol to process requests and responses.

### 3.3 PowerShell Remoting

PowerShell Remoting uses WinRM as its communication mechanism for remote PowerShell sessions.

It allows administrators to:

- Execute PowerShell commands remotely
- Create persistent remote sessions
- Manage remote Windows systems
- Automate administrative tasks

PowerShell Remoting and WinRM are closely related, but they are not identical.

WinRM provides the communication infrastructure, while PowerShell Remoting uses that infrastructure to execute PowerShell operations.

### 3.4 Component Relationship

```text
PowerShell Client
       |
       v
PowerShell Remoting
       |
       v
WS-Management
       |
       v
WinRM Service
       |
       v
Remote Windows System
```

---

## 4. WinRM Ports

WinRM commonly uses two default network ports.

| Port | Protocol | Description |
|---|---|---|
| 5985 | HTTP | Default WinRM HTTP listener |
| 5986 | HTTPS | Default WinRM HTTPS listener |

### 4.1 HTTP — Port 5985

Port 5985 is the default HTTP listener port for WinRM.

Example endpoint:

```text
http://<authorized_target>:5985/wsman
```

HTTP does not provide TLS encryption at the transport layer.

However, WinRM authentication and message protection mechanisms can provide additional security depending on the authentication method and configuration.

### 4.2 HTTPS — Port 5986

Port 5986 is the default HTTPS listener port.

Example endpoint:

```text
https://<authorized_target>:5986/wsman
```

HTTPS uses TLS to protect communication between the client and the remote system.

A properly configured HTTPS listener requires an appropriate server authentication certificate.

### 4.3 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Default Port | 5985 | 5986 |
| Transport Encryption | No TLS | TLS |
| Certificate Required | No | Yes |
| Default Endpoint | `http://host:5985/wsman` | `https://host:5986/wsman` |

The actual security of a WinRM connection depends on its configuration, authentication method, and transport protection.

---

## 5. WinRM Authentication

WinRM supports multiple authentication mechanisms.

The available methods depend on the client and server configuration.

### 5.1 Kerberos Authentication

Kerberos is commonly used for WinRM authentication in Active Directory environments.

It provides mutual authentication and uses tickets issued by the Kerberos Key Distribution Center.

Advantages include:

- Domain-integrated authentication
- Mutual authentication
- No need to send the user's password directly to the remote service
- Support for domain-based security policies

Kerberos generally requires correct domain configuration, DNS resolution, and time synchronization.

### 5.2 NTLM Authentication

NTLM is another Windows authentication mechanism.

It can be used in environments where Kerberos is unavailable or not configured.

NTLM uses a challenge-response authentication process.

Its security characteristics differ from Kerberos, and it does not provide the same mutual authentication properties.

### 5.3 Negotiate Authentication

Negotiate selects an appropriate authentication mechanism based on the environment.

In Windows environments, it commonly selects Kerberos when available and may fall back to NTLM.

### 5.4 Basic Authentication

Basic authentication sends credentials using a Base64-encoded representation.

Base64 is not encryption.

Basic authentication should only be used with properly protected transport, such as HTTPS, and when explicitly permitted by the environment's security policy.

### 5.5 CredSSP

Credential Security Support Provider (CredSSP) allows credentials to be delegated to a remote system.

It can be useful for scenarios involving multiple remote connections, sometimes called the second-hop problem.

Credential delegation introduces additional security risks and should be configured carefully.

### 5.6 Authentication Comparison

| Method | Description |
|---|---|
| Kerberos | Domain-based ticket authentication |
| NTLM | Challenge-response authentication |
| Negotiate | Selects an available authentication mechanism |
| Basic | Uses Base64-encoded credentials |
| CredSSP | Supports credential delegation |
| Certificate | Supports certificate-based client authentication |

Not every authentication method is enabled by default.

The server's WinRM configuration determines which methods are accepted.

---

## 6. WinRM and PowerShell Remoting

PowerShell Remoting allows administrators to run PowerShell commands on remote Windows systems.

WinRM provides the communication channel used by traditional Windows PowerShell Remoting.

### 6.1 Enter-PSSession

`Enter-PSSession` starts an interactive remote PowerShell session.

Example:

```powershell
Enter-PSSession -ComputerName <authorized_target> -Credential <domain\lab_username>
```

The command attempts to establish an interactive remote session.

### 6.2 Invoke-Command

`Invoke-Command` executes commands on remote systems.

Example:

```powershell
Invoke-Command -ComputerName <authorized_target> -ScriptBlock {
    Get-ComputerInfo
}
```

The command executes the specified PowerShell script block on the remote computer.

### 6.3 New-PSSession

`New-PSSession` creates a persistent PowerShell session.

Example:

```powershell
$Session = New-PSSession -ComputerName <authorized_target> -Credential <domain\lab_username>
```

The resulting session can be reused for additional remote operations.

### 6.4 PowerShell Remoting Workflow

```text
PowerShell Client
       |
       v
Authentication
       |
       v
WinRM Connection
       |
       v
Remote PowerShell Session
       |
       v
Command Execution
       |
       v
Response Returned
```

---

## 7. WinRM Configuration

WinRM must be configured and enabled on the target system before remote management connections can be established.

### 7.1 Checking WinRM Service Status

On an authorized Windows system, use:

```powershell
Get-Service WinRM
```

This command displays the WinRM service status.

### 7.2 Checking WinRM Configuration

Use:

```powershell
winrm get winrm/config
```

This displays the current WinRM configuration.

### 7.3 Checking WinRM Listeners

Use:

```powershell
winrm enumerate winrm/config/listener
```

This displays configured WinRM listeners.

Listener information can include:

- Transport protocol
- Listening address
- Port
- Certificate thumbprint
- Hostname

### 7.4 Enabling WinRM

On a system where you are authorized to configure remote management:

```powershell
Enable-PSRemoting -Force
```

This configures PowerShell Remoting and enables the required WinRM functionality.

Configuration changes may also modify Windows Firewall rules.

Only enable remote management where it is required and permitted by the environment's security policy.

---

## 8. WinRM Security

WinRM provides several security mechanisms, but its security depends heavily on configuration.

### 8.1 Transport Security

HTTPS protects the communication channel with TLS.

For environments that require HTTPS, administrators should:

- Use valid server certificates
- Verify certificate names
- Maintain certificate expiration policies
- Disable obsolete TLS configurations
- Restrict access to authorized networks

### 8.2 Authentication Security

Authentication settings determine how clients prove their identity.

Recommended practices include:

- Prefer Kerberos in domain environments.
- Avoid enabling unnecessary authentication methods.
- Restrict credential delegation.
- Use dedicated administrative accounts.
- Apply least-privilege permissions.

### 8.3 TrustedHosts

TrustedHosts is a WinRM client configuration used in certain scenarios where Kerberos mutual authentication is not available.

It is not a replacement for proper server authentication.

Avoid configuring broad TrustedHosts entries without understanding the security implications.

### 8.4 Firewall Restrictions

WinRM access should be limited to authorized management systems and networks.

Administrators should avoid exposing WinRM listeners directly to untrusted networks.

### 8.5 Logging and Monitoring

WinRM and PowerShell Remoting activity can generate Windows event logs.

Relevant logs include:

- Microsoft-Windows-WinRM/Operational
- Microsoft-Windows-PowerShell/Operational
- Windows PowerShell event logs
- Security event logs

Centralized logging helps administrators investigate remote management activity.

---

## 9. WinRM in NetExec

NetExec supports WinRM as a protocol for testing authentication and performing authorized remote operations.

The protocol is selected using:

```bash
nxc winrm
```

### 9.1 Basic WinRM Connection

General command structure:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

NetExec attempts to authenticate to the target's WinRM service.

### 9.2 Domain Authentication

For domain-based authentication, specify the domain.

Example:

```bash
nxc winrm 192.0.2.10 -u lab_user -p 'LabPassword123!' -d EXAMPLE
```

The `-d` option identifies the domain associated with the supplied credentials.

It can also be useful when SMB is unavailable and NetExec should not rely on SMB-based domain discovery.

### 9.3 Understanding Successful Authentication

A successful authentication result indicates that the supplied credentials were accepted by the WinRM service.

NetExec may display:

```text
WINRM       192.0.2.10  5985  SERVER01  [+] EXAMPLE\lab_user:LabPassword123! (Pwn3d!)
```

The `(Pwn3d!)` indicator on WinRM represents that the account has remote code execution capability through the protocol.

It should not be interpreted as proof that the account is a Domain Administrator.

### 9.4 Checking Protocol Options

NetExec protocol options can vary between versions.

To inspect the available WinRM options in the installed version:

```bash
nxc winrm --help
```

Always check the installed version's help output before using protocol-specific options.

---

## 10. WinRM vs Other Remote Management Protocols

Windows environments support multiple remote management technologies.

| Protocol | Common Port | Main Purpose |
|---|---:|---|
| WinRM | 5985 / 5986 | Windows remote management |
| SMB | 445 | File and resource sharing |
| RDP | 3389 | Remote graphical desktop |
| SSH | 22 | Secure remote shell |
| WMI | 135 + dynamic RPC | Windows management instrumentation |

### 10.1 WinRM vs SMB

SMB primarily provides file and resource sharing capabilities.

WinRM provides remote management functionality through WS-Management.

Both can be used in Windows administration and security assessments, but they operate differently.

### 10.2 WinRM vs RDP

RDP provides an interactive graphical desktop session.

WinRM provides command-line and management-oriented remote operations.

### 10.3 WinRM vs SSH

SSH is a general-purpose secure remote shell protocol.

WinRM is integrated into Windows management technologies and is commonly used with PowerShell Remoting.

---

## 11. Common Errors and Troubleshooting

WinRM connections can fail for several reasons.

| Error or Situation | Possible Explanation |
|---|---|
| Connection refused | WinRM listener is unavailable |
| Connection timeout | Firewall or network connectivity issue |
| Authentication failed | Invalid credentials or unsupported authentication method |
| Access denied | Account lacks required permissions |
| Certificate validation failed | HTTPS certificate is invalid or untrusted |
| WinRM service unavailable | Service is stopped or not configured |
| Kerberos error | Domain, DNS, SPN, or time configuration problem |

### 11.1 Connection Refused

Check whether the target is listening on the expected port.

Common ports:

```text
5985 - HTTP
5986 - HTTPS
```

### 11.2 Authentication Failure

Verify:

- Username
- Password
- Domain
- Authentication configuration
- Account restrictions

### 11.3 Access Denied

Successful authentication does not automatically guarantee that the account has permission to perform every remote operation.

Check the account's group memberships and the target's WinRM authorization configuration.

### 11.4 HTTPS Certificate Errors

Verify that:

- The certificate is valid.
- The certificate has not expired.
- The certificate matches the target hostname.
- The certificate chain is trusted.
- The HTTPS listener references the correct certificate.

---

## 12. Practical Exercises

Complete the following exercises in an authorized Windows lab.

### Exercise 1 — Identify WinRM Ports

Identify the default WinRM HTTP and HTTPS ports.

Explain the difference between the two transports.

### Exercise 2 — Check WinRM Service

On a lab Windows system, run:

```powershell
Get-Service WinRM
```

Record the service status.

### Exercise 3 — Inspect WinRM Configuration

Run:

```powershell
winrm get winrm/config
```

Identify the enabled authentication methods.

### Exercise 4 — Inspect WinRM Listeners

Run:

```powershell
winrm enumerate winrm/config/listener
```

Record the transport and port of each configured listener.

### Exercise 5 — Understand PowerShell Remoting

Compare the purpose of:

```powershell
Enter-PSSession
```

```powershell
Invoke-Command
```

```powershell
New-PSSession
```

Explain when each command is appropriate.

### Exercise 6 — Test NetExec WinRM Authentication

Use an authorized lab account:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Target address
- Detected WinRM port
- Authentication result
- Returned hostname

### Exercise 7 — Inspect NetExec Options

Run:

```bash
nxc winrm --help
```

Identify the available protocol-specific options in your installed version.

---

## 13. Knowledge Check

**1. What is WinRM primarily used for?**

A) File sharing  
B) Remote Windows management  
C) Database management  
D) Graphical desktop access  

**2. Which protocol is WinRM based on?**

A) FTP  
B) SMB  
C) WS-Management  
D) RDP  

**3. What is the default WinRM HTTP port?**

A) 445  
B) 3389  
C) 5985  
D) 5986  

**4. What is the default WinRM HTTPS port?**

A) 5986  
B) 5985  
C) 443  
D) 135  

**5. Which technology commonly uses WinRM for remote command execution?**

A) PowerShell Remoting  
B) FTP  
C) DNS  
D) SMB File Sharing  

**6. What does Kerberos provide?**

A) File compression  
B) Ticket-based authentication  
C) Database encryption  
D) Remote desktop streaming  

**7. What does `(Pwn3d!)` indicate in a successful NetExec WinRM result?**

A) The account is a Domain Administrator  
B) The target has no firewall  
C) Remote code execution capability through WinRM  
D) The password is stored in the database  

---

## 14. Key Takeaways

In this lesson, you learned:

- What Windows Remote Management is.
- How WinRM and WS-Management work together.
- The relationship between WinRM and PowerShell Remoting.
- The default WinRM HTTP and HTTPS ports.
- The differences between HTTP and HTTPS transport.
- Common WinRM authentication mechanisms.
- How to inspect and configure WinRM.
- How NetExec uses the WinRM protocol.
- How to interpret successful authentication results.
- Common WinRM errors and troubleshooting methods.

WinRM is an important remote management technology in Windows environments. Understanding its architecture, authentication, and security configuration is essential for Windows administration and authorized security assessments.

---

## 15. Next Lesson

In the next lesson, we will study **WinRM Execution**.

Topics will include:

- WinRM command execution
- NetExec execution options
- Remote PowerShell execution
- Command output handling
- Execution permissions
- Common execution errors
- Security considerations

---

## 16. References

- [NetExec — WinRM Protocol](https://www.netexec.wiki/winrm-protocol)
- [NetExec — WinRM Authentication](https://www.netexec.wiki/winrm-protocol/authentication)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [Microsoft Learn — WinRM Security Considerations](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/winrmsecurity)
- [Microsoft Learn — WinRM Installation and Configuration](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)
- [Microsoft Learn — Configure WinRM for HTTPS](https://learn.microsoft.com/en-us/troubleshoot/windows-client/system-management-components/configure-winrm-for-https)
- [Microsoft Learn — Enter-PSSession](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/enter-pssession)
- [Microsoft Learn — Invoke-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>