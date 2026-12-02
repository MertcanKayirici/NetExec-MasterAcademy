# 11. WinRM Protocol

## 1. Overview

Windows Remote Management (WinRM) is Microsoft's implementation of the WS-Management protocol.

It provides a standardized mechanism for remotely managing Windows computers and accessing management information over a network.

WinRM is commonly used for:

- Remote PowerShell sessions.
- Remote command execution.
- System administration.
- Remote service management.
- Accessing management information.
- Automating Windows administration tasks.

WinRM is particularly important in enterprise environments because administrators can manage multiple Windows systems without physically accessing each machine.

From a security assessment perspective, WinRM is also important because authorized users with sufficient permissions may be able to execute commands remotely.

NetExec includes a WinRM implementation that can test authentication and interact with remote Windows management services.

This lesson covers WinRM fundamentals, WS-Management architecture, network communication, authentication, security considerations, and NetExec integration.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what WinRM is.
- Understand the relationship between WinRM and WS-Management.
- Identify common WinRM ports.
- Understand the WinRM client-server architecture.
- Explain WinRM listeners and endpoints.
- Understand authentication mechanisms.
- Distinguish HTTP transport from HTTPS transport.
- Understand PowerShell Remoting over WinRM.
- Identify common WinRM security considerations.
- Use NetExec to assess WinRM connectivity and authentication.

## 3. What Is WinRM?

WinRM stands for **Windows Remote Management**.

It is a Windows service that implements Microsoft's WS-Management protocol.

WS-Management is a protocol for accessing and managing system resources remotely.

WinRM allows management applications to communicate with Windows systems over HTTP or HTTPS.

A simplified communication model:

```text
              ADMINISTRATOR
                    |
                    v
              MANAGEMENT TOOL
                    |
                    v
                 WINRM
                    |
                    v
              NETWORK REQUEST
                    |
                    v
               REMOTE SYSTEM
                    |
                    v
              WINRM SERVICE
                    |
                    v
            MANAGEMENT OPERATION
                    |
                    v
                 RESPONSE
```

WinRM is not limited to PowerShell. Other management applications can also use WS-Management.

### 3.1 Common WinRM Use Cases

| Use Case | Description |
|---|---|
| Remote PowerShell | Execute PowerShell commands remotely |
| System Administration | Manage remote Windows systems |
| Automation | Execute administrative workflows |
| Monitoring | Retrieve system management information |
| Configuration Management | Manage system configuration |
| Remote Operations | Perform authorized management operations |

## 4. WinRM and WS-Management

WinRM and WS-Management are related concepts, but they are not identical.

- **WS-Management:** A protocol for remote management communication.
- **WinRM:** Microsoft's implementation of WS-Management for Windows.

A simplified relationship:

```text
             MANAGEMENT APPLICATION
                       |
                       v
                 WS-MANAGEMENT
                       |
                       v
                     WINRM
                       |
                       v
                WINDOWS SERVICES
                       |
                       v
               MANAGEMENT PROVIDERS
```

WinRM provides the Windows-side infrastructure required to process WS-Management requests.

### 4.1 Why HTTP and HTTPS?

WinRM uses HTTP-based transport to exchange WS-Management messages.

This allows management clients to communicate with remote systems using widely supported network infrastructure.

WinRM can use:

- HTTP.
- HTTPS.

The transport configuration affects how the initial connection is protected.

## 5. WinRM Network Ports

WinRM commonly uses two TCP ports.

| Port | Transport | Purpose |
|---|---|---|
| TCP 5985 | HTTP | Default WinRM HTTP listener |
| TCP 5986 | HTTPS | Default WinRM HTTPS listener |

These are the standard default ports for WinRM 2.0 and later configurations.

Older WinRM configurations may use TCP 80 and TCP 443.

### 5.1 HTTP — Port 5985

HTTP is the default transport for many WinRM configurations.

Example endpoint:

```text
http://<authorized_target>:5985/wsman
```

The `/wsman` path is the default URL prefix for WS-Management requests.

An important distinction:

Using HTTP does not automatically mean that all PowerShell Remoting communication is transmitted without encryption.

PowerShell Remoting uses message-level protection after authentication with supported authentication mechanisms. However, initial authentication and transport configuration must still be evaluated carefully.

### 5.2 HTTPS — Port 5986

HTTPS protects communication using TLS.

Example endpoint:

```text
https://<authorized_target>:5986/wsman
```

HTTPS requires an appropriately configured server certificate.

Important certificate considerations include:

- The certificate must be valid.
- The certificate must be suitable for server authentication.
- The certificate name must match the server identity.
- The certificate must be trusted by the client.

### 5.3 HTTP vs. HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Default Port | 5985 | 5986 |
| Transport | HTTP | HTTP over TLS |
| TLS Protection | Not at transport layer | Yes |
| Server Certificate | Not required for HTTP transport | Required |
| Common Use | Internal management networks | Secure remote management |

The actual security of a WinRM connection depends on the authentication mechanism, transport configuration, and message protection.

## 6. WinRM Architecture

WinRM follows a client-server architecture.

There are two main components:

1. Requesting client.
2. Responding server.

### 6.1 Requesting Client

The requesting client initiates management operations.

It may contain:

- A PowerShell application.
- The WinRM command-line utility.
- A management script.
- A custom WS-Management application.

The client constructs requests and sends them to the remote WinRM endpoint.

### 6.2 Responding Server

The responding server receives and processes requests.

Important components include:

- WinRM service.
- HTTP API.
- WS-Management components.
- Management providers.
- WMI-related plugins.

The WinRM service processes incoming requests and interacts with the appropriate management components.

### 6.3 Architecture Diagram

```text
                 CLIENT SYSTEM
                       |
              +--------+--------+
              |                 |
          PowerShell        WinRM Tool
              |                 |
              +--------+--------+
                       |
                       v
                WS-MANAGEMENT
                       |
                       v
                 HTTP / HTTPS
                       |
================ NETWORK =================
                       |
                       v
                HTTP / HTTPS API
                       |
                       v
                 WINRM SERVICE
                       |
              +--------+--------+
              |                 |
        Management          WMI Plugin
         Providers              |
              |                 |
              +--------+--------+
                       |
                       v
                WINDOWS SYSTEM
```

The exact components involved depend on the requested operation.

## 7. WinRM Listeners

A WinRM listener is a configuration that allows a system to receive WS-Management requests.

A listener defines how the service accepts incoming connections.

Important listener properties include:

- Address.
- Transport.
- Port.
- Hostname.
- URL prefix.
- Certificate information.
- Enabled state.

A system may have multiple listeners.

### 7.1 Inspecting Listeners

On an authorized Windows lab machine, run:

```powershell
winrm enumerate winrm/config/listener
```

This displays configured WinRM listeners.

### 7.2 Inspecting WinRM Configuration

```powershell
winrm get winrm/config
```

This displays WinRM configuration information.

### 7.3 Enabling WinRM

The following command configures default remote management settings:

```powershell
winrm quickconfig
```

This operation can:

- Start the WinRM service.
- Configure a listener.
- Configure firewall exceptions.
- Enable the default remote management configuration.

It should only be performed on systems where you have administrative authorization.

### 7.4 HTTPS Listener Configuration

```powershell
winrm quickconfig -transport:https
```

This attempts to configure an HTTPS listener.

A suitable certificate must be available for the configuration.

Do not assume that an HTTPS listener exists simply because the WinRM service is running.

## 8. WinRM Authentication

WinRM supports multiple authentication mechanisms.

The available mechanisms depend on client and server configuration.

Common mechanisms include:

- Kerberos.
- NTLM through Negotiate.
- Basic authentication.
- Certificate-based authentication.
- CredSSP.
- Digest authentication in supported configurations.

### 8.1 Kerberos

Kerberos is commonly used for domain-based WinRM authentication.

It provides ticket-based authentication.

Important characteristics:

- Uses a Key Distribution Center.
- Supports mutual authentication.
- Commonly used in Active Directory environments.
- Depends on correct domain and service configuration.

Kerberos is generally preferred for domain-based remote management when available and properly configured.

### 8.2 NTLM

NTLM may be used through the Negotiate authentication mechanism when Kerberos cannot be selected.

For example, connecting to a server by IP address or working in a workgroup may prevent normal Kerberos authentication.

NTLM uses a challenge-response authentication mechanism.

It does not provide all the security properties of Kerberos.

### 8.3 Basic Authentication

Basic authentication sends a username and password using HTTP Basic authentication encoding.

This encoding is not encryption.

Therefore, Basic authentication should only be used with an appropriately protected transport such as HTTPS.

### 8.4 Certificate-Based Authentication

Certificate authentication uses an X.509 client certificate to authenticate a client.

The server validates the certificate and its associated identity mapping.

This mechanism can be useful in environments that require certificate-based authentication.

### 8.5 CredSSP

Credential Security Support Provider (CredSSP) supports credential delegation.

It allows credentials to be delegated to a remote system for operations that require access to additional network resources.

This can be useful for certain multi-hop administrative scenarios.

However, credential delegation increases security considerations because credentials become available to the remote system.

### 8.6 Authentication Comparison

| Mechanism | Main Characteristic |
|---|---|
| Kerberos | Ticket-based domain authentication |
| NTLM | Challenge-response authentication |
| Basic | Username and password authentication |
| Certificate | X.509 certificate-based authentication |
| CredSSP | Credential delegation |
| Digest | Challenge-response authentication |

Authentication support and defaults should always be checked against the actual WinRM configuration.

## 9. PowerShell Remoting

PowerShell Remoting allows administrators to execute PowerShell commands and manage remote systems.

It commonly uses WinRM as its transport mechanism.

### 9.1 Local PowerShell vs. Remote PowerShell

Local PowerShell:

```powershell
Get-ComputerInfo
```

This executes on the local machine.

Remote PowerShell:

```powershell
Invoke-Command -ComputerName <authorized_target> -ScriptBlock {
    Get-ComputerInfo
}
```

This requests execution on a remote computer.

The remote system must be configured to accept the connection, and the user must have appropriate permissions.

### 9.2 Interactive Remote Sessions

PowerShell supports interactive remote sessions.

Example:

```powershell
Enter-PSSession -ComputerName <authorized_target>
```

This attempts to establish an interactive remote PowerShell session.

To close the session:

```powershell
Exit-PSSession
```

### 9.3 Remote Command Execution

PowerShell can also execute commands remotely without maintaining an interactive session.

Example:

```powershell
Invoke-Command -ComputerName <authorized_target> -ScriptBlock {
    hostname
}
```

The remote system executes the requested command and returns the result.

## 10. WinRM and Remote Access Permissions

A successful WinRM connection does not mean that every user has unlimited access to the system.

Access depends on:

- Authentication success.
- WinRM configuration.
- User permissions.
- PowerShell session configuration.
- Local and domain security policies.

By default, PowerShell Remoting commonly restricts access to members of the Administrators group, although configuration can differ.

### 10.1 Authentication vs. Authorization

| Concept | Meaning |
|---|---|
| Authentication | Verifies the user's identity |
| Authorization | Determines which operations the user can perform |
| WinRM Access | Determines whether the user can establish the remote management session |
| Command Permissions | Determines which operations can be executed |

A valid username and password are not sufficient by themselves to guarantee remote command execution.

### 10.2 The NetExec Pwn3d! Indicator

NetExec may display:

```text
(Pwn3d!)
```

after a successful WinRM authentication result.

For WinRM, this indicates that the account has at least the capability associated with remote code execution through the protocol.

It should not be interpreted as proof that the account has unrestricted administrative privileges across the entire Windows system.

## 11. How NetExec Interacts with WinRM

NetExec supports WinRM as one of its available protocols.

Its implementation is located in:

```text
nxc/
└── protocols/
    └── winrm.py
```

The WinRM implementation provides protocol-specific functionality such as:

- Connecting to WinRM endpoints.
- Authentication testing.
- Remote command execution.
- Handling WinRM responses.
- Integrating with NetExec's common command structure.

The standard command structure is:

```bash
nxc winrm <authorized_target> [options]
```

### 11.1 View WinRM Options

```bash
nxc winrm --help
```

This displays the available WinRM-specific options.

### 11.2 Basic WinRM Connection

```bash
nxc winrm <authorized_target>
```

This attempts to communicate with the WinRM service.

### 11.3 Test Authentication

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

This attempts authentication using the supplied lab credentials.

### 11.4 Specify a Domain

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

This specifies the domain associated with the supplied account.

The domain option is particularly useful when the target cannot be identified through an SMB connection.

### 11.5 Specify a Non-Default Port

If the WinRM service uses a custom port, NetExec provides the `-p` option for port selection.

Because `-p` is also commonly used for passwords in NetExec commands, use the long-form password option when specifying a custom port.

Example:

```bash
nxc winrm <authorized_target> -u <lab_username> --password <lab_password> -p 5986
```

Always check the installed version's help output to confirm available options and their exact behavior.

### 11.6 Remote Command Execution

In an authorized lab, NetExec can execute a command through WinRM when the account has sufficient permissions.

Example:

```bash
nxc winrm <authorized_target> -u <lab_username> --password <lab_password> -x "hostname"
```

The `-x` option is used for command execution.

Another example:

```bash
nxc winrm <authorized_target> -u <lab_username> --password <lab_password> -x "whoami"
```

These examples are intended only for systems where remote command execution is explicitly authorized.

## 12. WinRM Assessment Workflow

A structured WinRM assessment can follow these stages:

```text
               TARGET SYSTEM
                     |
                     v
              CHECK CONNECTIVITY
                     |
                     v
             IDENTIFY WINRM PORT
                     |
                     v
             INSPECT SERVICE ACCESS
                     |
                     v
              TEST AUTHENTICATION
                     |
                     v
            REVIEW ACCESS PERMISSIONS
                     |
                     v
          AUTHORIZED COMMAND VALIDATION
                     |
                     v
              DOCUMENT RESULTS
```

Each stage answers a different question.

| Stage | Assessment Question |
|---|---|
| Connectivity | Is the service reachable? |
| Port Identification | Which WinRM listener is available? |
| Service Access | Does the endpoint respond? |
| Authentication | Can the supplied account authenticate? |
| Authorization | Can the account perform remote operations? |
| Validation | Does the authorized command execute? |
| Reporting | What are the security implications? |

## 13. WinRM Security Considerations

WinRM provides powerful remote management functionality.

Improper configuration can expose systems to unauthorized remote access.

### 13.1 Exposed WinRM Ports

Exposing WinRM to untrusted networks increases the attack surface.

Recommendation:

- Restrict access to trusted management networks.
- Apply firewall rules.
- Avoid unnecessary public exposure.
- Monitor incoming WinRM connections.

### 13.2 Weak Authentication Configuration

Weak authentication policies can increase the risk of credential compromise.

Recommendation:

- Prefer Kerberos where appropriate.
- Avoid Basic authentication over unprotected transport.
- Restrict legacy authentication methods.
- Enforce strong credential policies.

### 13.3 Excessive Remote Permissions

Accounts with unnecessary remote management permissions may be able to execute unwanted operations.

Recommendation:

- Apply least privilege.
- Review local Administrators membership.
- Review PowerShell session configurations.
- Restrict remote management access.

### 13.4 Untrusted Hosts

The TrustedHosts configuration may be used in certain workgroup or non-Kerberos scenarios.

However, adding a host to TrustedHosts does not authenticate that host.

Recommendation:

- Avoid broad wildcard configurations.
- Add only necessary hosts.
- Prefer stronger mutual authentication mechanisms.
- Review the risks before transmitting credentials.

### 13.5 Credential Delegation

CredSSP and other credential delegation configurations require special attention.

Recommendation:

- Avoid unnecessary credential delegation.
- Restrict delegation to trusted systems.
- Use appropriate protections for administrative credentials.

### 13.6 Insecure HTTP Configuration

HTTP transport alone does not provide TLS protection.

Although PowerShell Remoting provides message-level encryption after authentication with supported mechanisms, the initial authentication and overall configuration must still be evaluated.

Recommendation:

- Prefer Kerberos in domain environments.
- Use HTTPS when appropriate, especially for non-Kerberos scenarios.
- Avoid Basic authentication over unprotected connections.
- Verify the server identity and certificate configuration.

## 14. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify WinRM

Run:

```bash
nxc winrm <authorized_target>
```

Record:

1. Whether the service is reachable.
2. Which port is responding.
3. Whether the WinRM endpoint is available.
4. Any returned system information.

### Exercise 2 — Test Authentication

Run:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Whether authentication succeeds.
- The account identity.
- Whether remote command execution capability is indicated.
- Any authentication errors.

### Exercise 3 — Inspect WinRM Configuration

On the Windows lab server, run:

```powershell
winrm get winrm/config
```

Then:

```powershell
winrm enumerate winrm/config/listener
```

Document:

- Listener address.
- Transport type.
- Port.
- Authentication settings.
- Whether HTTPS is configured.

### Exercise 4 — Validate Remote Execution

Using an authorized lab account:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Then:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Compare the returned results.

Explain why successful authentication does not automatically imply unrestricted access.

### Exercise 5 — Compare HTTP and HTTPS

Inspect two lab configurations:

- WinRM using HTTP.
- WinRM using HTTPS.

Document:

1. The listening ports.
2. The certificate requirements.
3. The transport security differences.
4. The authentication methods available.
5. The security implications.

### Exercise 6 — Create a WinRM Security Report

Prepare a short report containing:

- Service exposure.
- Listener configuration.
- Authentication configuration.
- Remote management permissions.
- Credential delegation settings.
- Security recommendations.

## 15. Knowledge Check

### Question 1

What does WinRM stand for?

A. Windows Remote Management  
B. Windows Resource Monitor  
C. Web Remote Module  
D. Windows Routing Manager  

### Question 2

Which protocol does WinRM implement?

A. SMB  
B. WS-Management  
C. FTP  
D. RDP  

### Question 3

Which TCP port is the default WinRM HTTP port?

A. 445  
B. 3389  
C. 5985  
D. 5986  

### Question 4

Which TCP port is the default WinRM HTTPS port?

A. 5986  
B. 389  
C. 1433  
D. 22  

### Question 5

What is a WinRM listener?

A. A Windows user account  
B. A configuration that accepts incoming WS-Management requests  
C. A firewall monitoring application  
D. A PowerShell script  

### Question 6

Which authentication mechanism is commonly used for domain-based WinRM connections?

A. Kerberos  
B. FTP Anonymous  
C. DNS  
D. SNMP  

### Question 7

What is the primary purpose of HTTPS in WinRM?

A. Compressing PowerShell commands  
B. Providing TLS transport protection  
C. Creating domain accounts  
D. Managing Windows services locally  

### Question 8

What does CredSSP support?

A. Credential delegation  
B. DNS resolution  
C. File compression  
D. SMB share enumeration  

### Question 9

Which PowerShell command establishes an interactive remote session?

A. `Get-ComputerInfo`  
B. `Enter-PSSession`  
C. `Get-Service`  
D. `Exit-PSSession`  

### Question 10

Which NetExec command uses WinRM to execute a command in an authorized lab?

A. `nxc smb <authorized_target> --shares`  
B. `nxc ldap <authorized_target> --users`  
C. `nxc winrm <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"`  
D. `nxc ftp <authorized_target>`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | C |

## 16. Key Takeaways

- WinRM is Microsoft's implementation of WS-Management.
- It provides remote management capabilities for Windows systems.
- WinRM commonly uses TCP 5985 for HTTP and TCP 5986 for HTTPS.
- A listener determines how a system accepts WS-Management requests.
- WinRM supports authentication mechanisms such as Kerberos, NTLM through Negotiate, Basic, and certificate-based authentication.
- PowerShell Remoting commonly uses WinRM.
- Authentication and authorization are separate processes.
- A successful login does not automatically guarantee unrestricted administrative access.
- NetExec can test WinRM authentication and perform authorized remote command execution.
- WinRM should be restricted to trusted management networks and appropriately configured accounts.

## 17. Next Lesson

**Lesson 12 — MSSQL Protocol**

In the next lesson, we will explore Microsoft SQL Server and its network protocol.

Topics will include:

- MSSQL fundamentals.
- SQL Server architecture.
- TDS protocol.
- Default network ports.
- SQL authentication.
- Windows integrated authentication.
- SQL Server permissions.
- NetExec's MSSQL implementation.

## 18. References

1. NetExec Official Documentation — WinRM Protocol  
   https://www.netexec.wiki/winrm-protocol

2. NetExec Official Documentation — WinRM Authentication  
   https://www.netexec.wiki/winrm-protocol/authentication

3. NetExec Official Documentation — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

4. NetExec Official GitHub Repository — WinRM Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/winrm.py

5. Microsoft Learn — Installation and Configuration for Windows Remote Management  
   https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management

6. Microsoft Learn — Windows Remote Management Architecture  
   https://learn.microsoft.com/en-us/windows/win32/winrm/windows-remote-management-architecture

7. Microsoft Learn — Security Considerations for PowerShell Remoting Using WinRM  
   https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/winrmsecurity

8. Microsoft Learn — Configure WinRM for HTTPS  
   https://learn.microsoft.com/en-us/troubleshoot/windows-client/system-management-components/configure-winrm-for-https

9. Microsoft Learn — Service Overview and Network Port Requirements  
   https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-port-requirements

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>