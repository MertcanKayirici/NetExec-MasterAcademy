# 20 - RDP and Other Protocols

> **NetExec Master Academy — Course 20**

---

## 1. Introduction

Remote Desktop Protocol (RDP) is a Microsoft protocol that provides remote graphical access to Windows systems.

Unlike command-line remote administration protocols such as SSH and WinRM, RDP allows users to interact with a remote desktop environment through a graphical interface.

RDP is commonly used for:

- Remote desktop administration
- Accessing Windows workstations
- Managing Windows servers
- Running graphical applications remotely
- Remote technical support

NetExec supports RDP as one of its remote authentication and assessment protocols.

In addition to RDP, NetExec supports several other protocols, including FTP, VNC, WMI, and NFS.

This lesson explains RDP fundamentals, authentication, Network Level Authentication, NetExec RDP functionality, and the purpose of other supported protocols.

All examples are intended for authorized systems and isolated training environments.

---

## 2. What Is RDP?

RDP is a remote display and interaction protocol developed by Microsoft.

It allows a client to connect to a remote Windows system and interact with its desktop.

RDP transmits information such as:

- Display updates
- Keyboard input
- Mouse input
- Clipboard data
- Audio and other virtual-channel data

RDP uses a client-server architecture.

### 2.1 Main Characteristics

| Characteristic | Description |
|---|---|
| Protocol | Remote Desktop Protocol |
| Default Port | TCP 3389 |
| Architecture | Client-server |
| Main Purpose | Remote graphical access |
| Platform | Primarily Windows environments |
| Authentication | Windows authentication mechanisms |
| Security | Supports TLS and Network Level Authentication |

### 2.2 RDP Communication

```text
+----------------------+
|     RDP Client       |
+----------------------+
           |
           | TCP Connection
           |
           v
+----------------------+
|     RDP Server       |
+----------------------+
           |
           v
+----------------------+
| Authentication      |
+----------------------+
           |
           v
+----------------------+
| Remote Desktop       |
+----------------------+
           |
           v
+----------------------+
| Graphical Interaction|
+----------------------+
```

The client establishes a connection to the remote system.

After the required negotiation and authentication steps, the user can interact with the remote desktop.

---

## 3. RDP Architecture

RDP uses multiple communication channels to support remote desktop functionality.

### 3.1 Client

The client initiates the connection to the remote system.

Examples include:

- Windows Remote Desktop Connection
- Microsoft Remote Desktop clients
- Compatible third-party RDP clients

### 3.2 Server

The server accepts incoming RDP connections.

On Windows systems, Remote Desktop Services provides the underlying functionality.

The server configuration determines:

- Whether remote desktop connections are permitted
- Which users can connect
- Which authentication mechanisms are required
- Which security policies apply

### 3.3 Virtual Channels

RDP supports virtual channels for transferring additional information.

Examples include:

- Clipboard redirection
- Audio redirection
- Printer redirection
- Device redirection

These capabilities depend on client and server configuration.

### 3.4 Simplified Architecture

```text
+-----------------------------+
|          RDP Client         |
+-----------------------------+
| Display | Keyboard | Mouse  |
+-----------------------------+
              |
              |
              v
+-----------------------------+
|       RDP Communication     |
+-----------------------------+
|       Virtual Channels      |
+-----------------------------+
              |
              v
+-----------------------------+
|          RDP Server         |
+-----------------------------+
|    Remote Desktop Services  |
+-----------------------------+
              |
              v
+-----------------------------+
|       Windows Session       |
+-----------------------------+
```

---

## 4. RDP Network Communication

RDP commonly uses TCP port 3389.

### 4.1 Default Port

```text
3389/TCP
```

RDP can also use UDP for supported transport functionality.

The actual network behavior depends on the Windows configuration and RDP implementation.

### 4.2 Custom Ports

Administrators can configure RDP to listen on a different port.

Example:

```text
Default:
192.0.2.20:3389

Custom:
192.0.2.20:3390
```

A custom port does not replace authentication or other security controls.

### 4.3 RDP Service Availability

An open RDP port does not necessarily mean that a user can authenticate.

The service may be reachable while:

- Remote Desktop is disabled.
- Network Level Authentication is required.
- Firewall rules restrict access.
- The supplied account is not permitted to log in.
- The server rejects the authentication attempt.

Network reachability and successful authentication are separate conditions.

---

## 5. RDP Authentication

RDP uses Windows authentication mechanisms to verify user identities.

The exact authentication flow depends on the server configuration and negotiated security protocol.

### 5.1 Username and Password

A user can authenticate using a Windows account and its password.

Example account formats:

```text
LAB\lab_user
```

Or:

```text
lab_user@lab.example
```

The account may be:

- A local Windows account
- A domain account

### 5.2 Local Authentication

Local authentication uses an account defined on the target Windows system.

The account is not necessarily part of an Active Directory domain.

### 5.3 Domain Authentication

Domain authentication uses an account managed by Active Directory.

The account's access depends on domain policies and the target system's permissions.

### 5.4 Authentication Failure Conditions

Authentication can fail because of:

- Incorrect username or password
- Disabled account
- Expired password
- Account lockout
- Restricted logon hours
- Missing Remote Desktop logon rights
- Network Level Authentication requirements

A successful authentication test does not automatically establish administrative privileges.

---

## 6. Network Level Authentication (NLA)

Network Level Authentication is an additional security mechanism used by RDP.

It requires the client to authenticate before a full remote desktop session is established.

### 6.1 Purpose of NLA

Without NLA, a remote desktop session may begin its connection process before the user is authenticated.

NLA moves authentication earlier in the connection process.

Benefits include:

- Reducing unauthenticated session exposure
- Requiring authentication before a full desktop session
- Improving protection against certain denial-of-service conditions
- Supporting centralized Windows authentication

### 6.2 CredSSP

NLA commonly uses Credential Security Support Provider (CredSSP).

CredSSP provides authentication integration for the RDP connection process.

It helps authenticate the user before the full remote desktop session is established.

### 6.3 NLA Comparison

| Feature | NLA Enabled | NLA Disabled |
|---|---|---|
| Authentication timing | Before full session establishment | During the traditional session connection process |
| Initial exposure | Reduced | Greater |
| CredSSP | Commonly involved | Not required for the traditional non-NLA flow |
| Security posture | Generally preferred | Requires additional security consideration |

### 6.4 Security Recommendation

NLA should generally remain enabled.

Disabling NLA should only be considered when there is a documented compatibility requirement and appropriate compensating controls.

---

## 7. RDP Security

RDP is a sensitive remote administration service.

Incorrect configuration can expose Windows systems to unauthorized access.

### 7.1 TLS Protection

RDP supports TLS-based security negotiation.

TLS helps protect communication confidentiality and integrity.

### 7.2 Account Restrictions

Administrators should restrict RDP access to users who require it.

Membership in the Remote Desktop Users group and applicable user-right assignments can affect access.

### 7.3 Firewall Restrictions

RDP should be accessible only from authorized networks and management systems.

### 7.4 Account Lockout Policies

Repeated authentication failures can trigger account lockout policies.

Assessment activities must respect the organization's authentication policies.

### 7.5 Monitoring

RDP activity should be monitored through Windows security and Remote Desktop Services logs.

Relevant events can help identify:

- Successful logons
- Failed authentication attempts
- Session connections
- Session disconnections
- Account-related security events

---

## 8. RDP in NetExec

NetExec supports RDP authentication testing and additional RDP-specific operations.

The protocol is selected with:

```bash
nxc rdp
```

NetExec RDP functionality includes:

- Testing Windows credentials
- Identifying RDP service information
- Checking Network Level Authentication
- Capturing remote desktop screenshots
- Capturing screenshots through an NLA-related workflow
- Supported remote command execution functionality

Some functionality depends on the installed NetExec version and target configuration.

### 8.1 Checking RDP Options

To inspect available options:

```bash
nxc rdp --help
```

Use the installed version's help output as the authoritative reference for available arguments.

### 8.2 General Command Structure

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc rdp 192.0.2.20 -u lab_user -p 'LabPassword123!'
```

NetExec attempts to connect to the RDP service and authenticate using the supplied credentials.

### 8.3 Custom RDP Port

The `--port` option specifies a custom RDP port.

Example:

```bash
nxc rdp 192.0.2.20 --port 3390 -u lab_user -p 'LabPassword123!'
```

Use the port configured on the authorized target.

### 8.4 Local Authentication

The `--local-auth` option can be used when testing a local Windows account.

Example:

```bash
nxc rdp 192.0.2.20 --local-auth -u lab_user -p 'LabPassword123!'
```

This changes the authentication context to local authentication.

### 8.5 Understanding RDP Output

Example:

```text
RDP  192.0.2.20  3389  SERVER01  [*] Windows Server ...
RDP  192.0.2.20  3389  SERVER01  [+] LAB\lab_user:LabPassword123!
```

The first line contains information collected from the RDP service.

The second line indicates successful authentication.

A successful login does not automatically mean that the account has administrative rights.

### 8.6 Pwn3d Indicator

NetExec may display a `(Pwn3d!)` indicator for RDP.

For RDP, this indicates that the account has at least the supported command-execution capability.

It should not be interpreted as proof that the account is a domain administrator.

---

## 9. RDP Screenshot Functionality

NetExec provides screenshot-related options for RDP.

Screenshots can help assess the visible state of a remote desktop during an authorized assessment.

### 9.1 Connected Screenshot

The `--screenshot` option captures a screenshot through an authenticated RDP connection.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> --screenshot
```

### 9.2 NLA Screenshot

The `--nla-screenshot` option provides an NLA-related screenshot workflow.

Example:

```bash
nxc rdp <authorized_target> --nla-screenshot
```

The exact behavior and requirements should be checked against the installed NetExec version.

### 9.3 Screenshot Considerations

Screenshots may contain sensitive information.

During authorized assessments:

- Obtain permission before collecting screenshots.
- Avoid capturing unrelated personal information.
- Store collected screenshots securely.
- Remove assessment artifacts according to the engagement requirements.

---

## 10. RDP Command Execution

NetExec includes RDP command-execution functionality.

This feature is documented as beta functionality and its behavior may change between releases.

### 10.1 Basic Command Execution

The `-x` option specifies a command.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

This example requests the identity of the account executing the command.

### 10.2 Command Execution Delays

RDP command execution can depend on desktop interaction and clipboard operations.

NetExec provides delay-related options:

| Option | Purpose |
|---|---|
| `--cmd-delay` | Adjusts command execution delay |
| `--clipboard-delay` | Adjusts clipboard-related delay |

Inspect the installed version's help output for the expected values and syntax.

### 10.3 Important Session Behavior

The NetExec RDP command-execution documentation warns that using `-x` can disconnect an already connected target user.

This is not the same as logging off the user or closing their applications.

Command execution should therefore be coordinated with system owners.

### 10.4 Execution Limitations

RDP command execution is not identical to SSH or WinRM command execution.

It relies on RDP session interaction and may be affected by:

- Desktop session state
- Clipboard behavior
- Command execution delays
- Windows session policies
- Target performance

---

## 11. Other NetExec Protocols

NetExec supports multiple protocols.

Each protocol has its own authentication methods, available operations, and limitations.

To view the protocols supported by the installed version:

```bash
nxc --help
```

To inspect a specific protocol:

```bash
nxc <protocol> --help
```

### 11.1 Supported Protocol Overview

| Protocol | Default Port | Main Purpose |
|---|---:|---|
| SMB | 445 | Windows file and resource sharing |
| SSH | 22 | Secure remote shell |
| LDAP | 389 | Directory services |
| FTP | 21 | File transfer |
| WMI | 135 | Windows management |
| WinRM | 5985 / 5986 | Windows remote management |
| RDP | 3389 | Remote graphical desktop |
| VNC | 5900 | Remote graphical access |
| MSSQL | 1433 | Microsoft SQL Server |
| NFS | 2049 commonly | Network file sharing |

Ports shown are common defaults. Actual service ports can vary by configuration.

---

## 12. FTP Protocol

File Transfer Protocol (FTP) is used to transfer files between systems.

FTP commonly operates using:

```text
21/TCP
```

### 12.1 Main Characteristics

FTP supports:

- File listing
- File downloads
- File uploads
- User authentication

Traditional FTP does not encrypt credentials or data by default.

Secure alternatives include FTPS and SFTP, which are different technologies.

### 12.2 FTP in NetExec

NetExec provides an FTP protocol implementation.

Example:

```bash
nxc ftp <authorized_target> -u <lab_username> -p <lab_password>
```

The `--ls` option can be used to list accessible directory contents.

Example:

```bash
nxc ftp <authorized_target> -u <lab_username> -p <lab_password> --ls
```

FTP access permissions determine which files and directories can be accessed.

---

## 13. VNC Protocol

Virtual Network Computing (VNC) provides remote graphical access.

It allows users to view and interact with another computer's desktop.

VNC commonly uses:

```text
5900/TCP
```

The actual port can vary depending on the display number and server configuration.

### 13.1 Main Characteristics

VNC can provide:

- Remote screen viewing
- Keyboard input
- Mouse input
- Remote desktop interaction

Security depends on the VNC implementation and configuration.

Some VNC deployments require additional encryption or secure tunneling.

### 13.2 VNC in NetExec

NetExec supports VNC authentication testing and screenshot functionality.

Example:

```bash
nxc vnc <authorized_target> -p <lab_password>
```

For an authorized lab screenshot:

```bash
nxc vnc <authorized_target> -p <lab_password> --screenshot
```

VNC authentication does not necessarily imply unrestricted access to the operating system.

---

## 14. WMI Protocol

Windows Management Instrumentation (WMI) is a Windows management technology.

It provides access to system information and management functionality.

WMI can be used for:

- System information queries
- Process information
- Service information
- Hardware information
- Administrative operations

### 14.1 WMI Communication

WMI commonly uses Windows management infrastructure based on RPC.

The default RPC endpoint mapper port is:

```text
135/TCP
```

Additional dynamic RPC ports may be involved.

Therefore, successful communication may require more than access to port 135.

### 14.2 WMI in NetExec

NetExec provides a dedicated WMI protocol.

Example:

```bash
nxc wmi <authorized_target> -u <lab_username> -p <lab_password>
```

WMI also supports remote command execution.

Example:

```bash
nxc wmi <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

The required permissions depend on the requested operation and target configuration.

---

## 15. NFS Protocol

Network File System (NFS) is a distributed file system protocol commonly used in Unix and Linux environments.

It allows systems to access remote directories over a network.

NFS is commonly associated with:

```text
2049/TCP
2049/UDP
```

Additional RPC-related services and ports can be involved depending on the NFS version and configuration.

### 15.1 Main Characteristics

NFS supports:

- Remote directory sharing
- File access
- File creation and modification
- Shared storage across systems

Access is influenced by server export configuration and client identity mapping.

### 15.2 NFS in NetExec

NetExec includes an NFS protocol implementation.

Available functionality can include:

- Discovering exports
- Enumerating shares
- Listing accessible directories
- Downloading and uploading files

Example:

```bash
nxc nfs <authorized_target> --shares
```

Additional protocol options can be inspected with:

```bash
nxc nfs --help
```

NFS access should be evaluated in the context of export permissions and filesystem ownership.

---

## 16. Choosing the Correct Protocol

Selecting the correct protocol is an important part of a structured assessment.

The protocol should match the service and the authorized objective.

### 16.1 Protocol Selection Examples

| Assessment Objective | Protocol |
|---|---|
| Enumerate Windows shares | SMB |
| Test Linux remote access | SSH |
| Examine Active Directory | LDAP |
| Access a Windows desktop | RDP |
| Manage Windows remotely | WinRM |
| Query Windows management information | WMI |
| Test SQL Server access | MSSQL |
| Inspect FTP access | FTP |
| Inspect remote graphical access | VNC |
| Examine network file exports | NFS |

### 16.2 Protocol Selection Workflow

```text
+----------------------+
| Identify Target      |
+----------------------+
           |
           v
+----------------------+
| Identify Service     |
+----------------------+
           |
           v
+----------------------+
| Select Protocol      |
+----------------------+
           |
           v
+----------------------+
| Inspect Protocol     |
| Options              |
+----------------------+
           |
           v
+----------------------+
| Test Authorized      |
| Authentication      |
+----------------------+
           |
           v
+----------------------+
| Review Results       |
+----------------------+
```

### 16.3 Important Consideration

Not every protocol supports the same features.

For example:

- SMB supports extensive share and account enumeration.
- LDAP focuses on directory information.
- SSH provides remote shell functionality.
- RDP focuses on graphical remote access.
- FTP focuses on file transfer.
- VNC provides remote graphical interaction.
- NFS focuses on network file access.

Always inspect the protocol-specific help output before planning an assessment.

---

## 17. Common Errors and Troubleshooting

| Error or Situation | Possible Explanation |
|---|---|
| Connection refused | Service is unavailable or port is incorrect |
| Connection timeout | Firewall or network issue |
| Authentication failure | Invalid credentials |
| NLA negotiation failure | Client and server security requirements are incompatible |
| RDP logon denied | Account lacks the required logon rights |
| Screenshot failure | Session or display interaction problem |
| Clipboard timeout | Clipboard interaction is delayed or unavailable |
| WMI access denied | Insufficient permissions |
| FTP login failure | Invalid credentials or account restrictions |
| NFS export unavailable | Export configuration or network access issue |

### 17.1 RDP Connection Problems

Verify:

- Remote Desktop is enabled.
- The RDP service is available.
- The target port is correct.
- Firewall rules permit access.
- The account has permission to connect.

### 17.2 NLA Problems

Check whether the target requires NLA.

Verify that the client supports the required authentication mechanisms.

### 17.3 WMI Problems

Check:

- RPC connectivity
- Firewall rules
- Account permissions
- Remote management configuration

### 17.4 FTP Problems

Check:

- FTP service availability
- Account credentials
- Directory permissions
- Passive or active transfer configuration where relevant

### 17.5 NFS Problems

Check:

- Export configuration
- NFS version
- Client access restrictions
- UID and GID mapping
- Network connectivity

---

## 18. Practical Exercises

Complete these exercises in an authorized lab.

### Exercise 1 — Identify RDP

Identify the default RDP port.

Explain why an open RDP port does not guarantee successful authentication.

### Exercise 2 — Inspect RDP Options

Run:

```bash
nxc rdp --help
```

Record the available options related to:

- Authentication
- Custom ports
- Screenshots
- Command execution

### Exercise 3 — Test RDP Authentication

Use an authorized lab account:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password>
```

Record the service information and authentication result.

### Exercise 4 — Test Custom RDP Port

Use the configured lab port:

```bash
nxc rdp <authorized_target> --port <lab_rdp_port> -u <lab_username> -p <lab_password>
```

Compare the result with the default-port connection.

### Exercise 5 — Understand NLA

Explain:

- What NLA does
- Why authentication happens before full session establishment
- Why NLA is generally recommended

### Exercise 6 — RDP Screenshot

In an authorized lab, inspect the screenshot-related options:

```bash
nxc rdp --help
```

Explain the difference between `--screenshot` and `--nla-screenshot`.

### Exercise 7 — Inspect FTP

Check the FTP protocol options:

```bash
nxc ftp --help
```

Explain the purpose of the `--ls` option.

### Exercise 8 — Inspect WMI

Check the WMI protocol options:

```bash
nxc wmi --help
```

Explain why WMI communication may require dynamic RPC ports in addition to port 135.

### Exercise 9 — Inspect NFS

Check the NFS protocol options:

```bash
nxc nfs --help
```

Identify the options related to share enumeration and file access.

### Exercise 10 — Protocol Comparison

Choose three NetExec protocols and compare:

- Default port
- Main purpose
- Authentication requirements
- Supported operations

---

## 19. Knowledge Check

**1. What is RDP primarily used for?**

A) Database queries  
B) Remote graphical access  
C) Directory enumeration  
D) File compression  

**2. What is the default RDP TCP port?**

A) 22  
B) 445  
C) 3389  
D) 5985  

**3. What does NLA provide?**

A) Authentication before full session establishment  
B) Automatic password generation  
C) File encryption for FTP  
D) Database authentication  

**4. Which technology is commonly involved in NLA?**

A) CredSSP  
B) SMB Signing  
C) DNSSEC  
D) Kerberos delegation only  

**5. Which NetExec option specifies a custom RDP port?**

A) `--shares`  
B) `--port`  
C) `--users`  
D) `--module`  

**6. Which option captures an RDP screenshot through an authenticated connection?**

A) `--screenshot`  
B) `--shares`  
C) `--ls`  
D) `--local-auth`  

**7. Which protocol is primarily used for remote file transfer?**

A) LDAP  
B) FTP  
C) RDP  
D) WMI  

**8. Which protocol provides remote graphical access and is commonly associated with port 5900?**

A) VNC  
B) SSH  
C) MSSQL  
D) LDAP  

**9. Which technology provides Windows management information?**

A) FTP  
B) WMI  
C) NFS  
D) VNC  

**10. Which protocol is commonly used for network file sharing in Unix and Linux environments?**

A) RDP  
B) NFS  
C) WinRM  
D) LDAP  

---

## 20. Key Takeaways

In this lesson, you learned:

- What Remote Desktop Protocol is.
- How RDP client-server communication works.
- The default RDP port.
- Windows account authentication concepts.
- The purpose of Network Level Authentication.
- The role of CredSSP.
- How NetExec interacts with RDP.
- How to inspect RDP authentication results.
- RDP screenshot functionality.
- RDP command execution and its limitations.
- The purpose of FTP, VNC, WMI, and NFS.
- How to inspect protocol-specific NetExec options.
- How to select the appropriate protocol for an assessment.

NetExec is not limited to a single network protocol. Understanding the capabilities and limitations of each supported protocol is essential for selecting the correct assessment approach.

---

## 21. Next Lesson

In the next lesson, we will study **Workspaces and Database**.

Topics will include:

- NetExec workspace concepts
- Workspace selection
- Database fundamentals
- Host records
- Credential records
- Service information
- Stored assessment results
- Database organization
- Managing assessment data
- Operational security considerations

---

## 22. References

- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — RDP Protocol](https://www.netexec.wiki/rdp-protocol)
- [NetExec — RDP Authentication](https://www.netexec.wiki/rdp-protocol/authentication)
- [NetExec — RDP Screenshot](https://www.netexec.wiki/rdp-protocol/screenshot)
- [NetExec — RDP Command Execution](https://www.netexec.wiki/rdp-protocol/command-execution)
- [Microsoft Learn — Remote Desktop Protocol](https://learn.microsoft.com/en-us/windows/win32/termserv/remote-desktop-protocol)
- [Microsoft Learn — Remote Desktop Services](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services)
- [Microsoft Learn — Network Level Authentication](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-overview)
- [Microsoft Learn — Windows Management Instrumentation](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page)
- [RFC 959 — File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 7530 — Network File System Version 4](https://www.rfc-editor.org/rfc/rfc7530)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>