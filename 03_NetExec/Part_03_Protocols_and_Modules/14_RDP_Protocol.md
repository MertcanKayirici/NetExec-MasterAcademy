# 14. RDP Protocol

## 1. Overview

Remote Desktop Protocol (RDP) is a Microsoft protocol that enables users to connect to and interact with another computer through a graphical remote desktop session.

RDP is commonly used for:

- Remote Windows administration.
- Accessing Windows Server systems.
- Remote technical support.
- Managing virtual machines.
- Accessing enterprise workstations.
- Centralized IT administration.

Unlike protocols that primarily provide command-line access, RDP provides a graphical desktop environment.

From a security assessment perspective, RDP is important because successful authentication may provide interactive access to a remote Windows system.

NetExec includes an RDP implementation that supports authentication testing, Network Level Authentication (NLA) detection, screenshot collection, and remote command execution.

This lesson explains RDP architecture, connection establishment, authentication, security mechanisms, and NetExec integration.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what RDP is and why it is used.
- Understand the RDP client-server architecture.
- Identify the default RDP network ports.
- Understand the basic RDP connection lifecycle.
- Explain Network Level Authentication.
- Understand CredSSP and its relationship with TLS.
- Distinguish authentication from authorization.
- Understand RDP session management.
- Identify common RDP security risks.
- Use NetExec to assess RDP services in an authorized lab.
- Understand NetExec's RDP screenshot and command execution capabilities.

## 3. What Is RDP?

RDP stands for **Remote Desktop Protocol**.

It is a proprietary Microsoft protocol designed to provide remote graphical access to Windows computers and servers.

RDP allows a client to interact with a remote system as if the user were physically sitting in front of it.

The remote desktop experience can include:

- Keyboard input.
- Mouse input.
- Screen updates.
- Audio redirection.
- Clipboard integration.
- Printer redirection.
- Device redirection.
- Remote application interaction.

RDP is commonly used in enterprise environments where administrators need to manage multiple Windows systems remotely.

### 3.1 RDP Characteristics

| Characteristic | Description |
|---|---|
| Protocol | Remote Desktop Protocol |
| Architecture | Client-server |
| Default TCP Port | 3389 |
| Default UDP Port | 3389 |
| Primary Platform | Windows |
| Main Purpose | Remote graphical access |
| Authentication | Windows-supported authentication mechanisms |
| Security | TLS, CredSSP, and RDP security mechanisms |

The actual ports and supported security mechanisms depend on the server configuration.

## 4. RDP Client-Server Architecture

RDP follows a client-server architecture.

The client initiates a connection to a remote desktop service.

The server accepts the connection and establishes a remote session after the required connection and authentication stages.

```text
                  RDP CLIENT
                       |
                       |
                  TCP / UDP
                       |
                       v
                RDP SERVER
                       |
                       |
              PROTOCOL NEGOTIATION
                       |
                       v
               SECURITY NEGOTIATION
                       |
                       v
              USER AUTHENTICATION
                       |
                       v
                SESSION CREATION
                       |
                       v
              GRAPHICAL DESKTOP
                       |
                       v
             REMOTE INTERACTION
```

### 4.1 RDP Client

The RDP client initiates the remote desktop connection.

Common clients include:

- Windows Remote Desktop Connection (`mstsc.exe`).
- Windows App.
- Microsoft Remote Desktop clients.
- FreeRDP.
- Other compatible RDP clients.

Example:

```powershell
mstsc.exe
```

This opens the Windows Remote Desktop Connection application.

### 4.2 RDP Server

The server accepts incoming RDP connections.

On Windows systems, Remote Desktop Services provides the infrastructure required for remote desktop connectivity.

The server is responsible for:

- Accepting incoming connections.
- Negotiating protocol capabilities.
- Applying security requirements.
- Authenticating users.
- Creating or connecting sessions.
- Processing remote input.
- Sending graphical updates.

### 4.3 RDP Network Ports

RDP commonly uses TCP and UDP port 3389.

| Port | Protocol | Purpose |
|---|---|---|
| 3389 | TCP | Standard RDP connection |
| 3389 | UDP | RDP UDP transport |

TCP provides reliable transport.

UDP can improve responsiveness and performance for supported RDP communication.

Administrators can configure a different listening port.

For example:

```text
RDP Server: 192.0.2.20
TCP Port: 3390
UDP Port: 3390
```

A custom port must also be reflected in firewall and client configuration.

## 5. RDP Connection Establishment

An RDP connection involves several stages.

A simplified connection lifecycle:

```text
                   RDP CLIENT
                        |
                        v
                 TCP CONNECTION
                        |
                        v
                RDP NEGOTIATION
                        |
                        v
              SECURITY PROTOCOL
                 NEGOTIATION
                        |
                        v
              TLS / CREDSSP SETUP
                        |
                        v
              USER AUTHENTICATION
                        |
                        v
              SESSION ESTABLISHMENT
                        |
                        v
                 GRAPHICAL DESKTOP
                        |
                        v
                 REMOTE INTERACTION
```

The exact sequence depends on the negotiated security protocol and server configuration.

### 5.1 TCP Connection

The client establishes a TCP connection to the RDP server.

The default destination port is 3389.

### 5.2 RDP Negotiation

The client and server negotiate supported RDP capabilities and security protocols.

The negotiation determines which connection and security mechanisms can be used.

### 5.3 Security Protocol Negotiation

RDP supports multiple security approaches.

These include:

- Standard RDP Security.
- TLS-based Enhanced RDP Security.
- CredSSP-based security.

Modern Windows environments commonly use Enhanced RDP Security.

### 5.4 Authentication

The user must authenticate before receiving the requested level of remote access.

Depending on the configuration, authentication may involve:

- NTLM.
- Kerberos.
- CredSSP.
- Network Level Authentication.

### 5.5 Session Establishment

After successful authentication and authorization, the server establishes or connects the user to a remote desktop session.

The user can then interact with the remote environment.

## 6. RDP Security Architecture

RDP provides security mechanisms to protect remote desktop communication.

Two important concepts are:

1. TLS-based Enhanced RDP Security.
2. Network Level Authentication.

### 6.1 Standard RDP Security

Traditional RDP Security uses security mechanisms defined by the RDP protocol itself.

It is an older security approach.

Modern deployments generally prefer Enhanced RDP Security.

### 6.2 Enhanced RDP Security

Enhanced RDP Security delegates important security operations to external security protocols.

Supported mechanisms include:

- TLS.
- CredSSP.
- RDSTLS.
- RDS-specific authentication mechanisms.

These mechanisms provide security capabilities such as encryption, integrity protection, and server authentication.

### 6.3 TLS

Transport Layer Security (TLS) protects network communication.

In RDP, TLS can provide:

- Encryption.
- Integrity protection.
- Server authentication through certificates.
- Secure communication channels.

TLS protects data transmitted between the RDP client and server.

### 6.4 CredSSP

CredSSP stands for Credential Security Support Provider.

It is used by RDP to support authentication and credential delegation.

CredSSP combines TLS with authentication mechanisms such as Kerberos and NTLM.

At a high level:

1. A TLS channel is established.
2. Authentication takes place within the protected channel.
3. The server and user identities are verified according to the selected mechanism.
4. Credentials may be delegated to the remote system.
5. RDP communication continues through the protected connection.

Credential delegation is an important security consideration.

## 7. Network Level Authentication (NLA)

Network Level Authentication is an RDP security feature that requires authentication before a full remote desktop session is established.

Without NLA, a server may allocate more session resources before the user has authenticated.

With NLA, authentication takes place earlier in the connection process.

### 7.1 How NLA Works

A simplified NLA workflow:

```text
                  RDP CLIENT
                       |
                       v
                INITIAL CONNECTION
                       |
                       v
                 NLA / CREDSSP
                       |
                       v
               AUTHENTICATION
                       |
                 +-----+-----+
                 |           |
                 v           v
              SUCCESS      FAILURE
                 |           |
                 v           v
           RDP SESSION     REJECT
             REQUEST
                 |
                 v
           DESKTOP SESSION
```

### 7.2 Benefits of NLA

NLA provides several security advantages:

- Authentication occurs before full session creation.
- Unauthenticated clients consume fewer session resources.
- It reduces exposure to certain pre-authentication attack surfaces.
- It integrates with Windows authentication mechanisms.

### 7.3 NLA and CredSSP

NLA uses CredSSP in the context of an RDP connection.

CredSSP supports authentication before the full RDP session is established.

NLA is therefore closely connected to the RDP security negotiation process.

### 7.4 NLA Enabled vs. Disabled

| Feature | NLA Enabled | NLA Disabled |
|---|---|---|
| Early Authentication | Required | Not required in the same way |
| Full Session Before Authentication | No | May be possible |
| CredSSP | Used for NLA | Not required for non-NLA connection |
| Security Posture | Generally stronger | Generally weaker |
| Compatibility | Requires compatible clients | Supports older connection methods |

NLA should generally remain enabled unless a documented compatibility requirement prevents its use.

## 8. RDP Authentication

RDP authentication verifies the identity of a user requesting remote desktop access.

Authentication and authorization are different.

- Authentication answers: Who are you?
- Authorization answers: What are you allowed to access?

A successful authentication does not automatically guarantee that a user can establish an interactive desktop session.

### 8.1 Local Account Authentication

A local account belongs to the target Windows computer.

Example:

```text
Computer: LAB-WIN01
Username: labuser
```

The account is managed locally by the target system.

### 8.2 Domain Account Authentication

A domain account belongs to an Active Directory domain.

Example:

```text
Domain: LAB.LOCAL
Username: labuser
```

The account is authenticated through the domain infrastructure, depending on the configured authentication mechanism.

### 8.3 NTLM Authentication

NTLM is a Windows authentication protocol.

It can be used in RDP-related authentication flows.

### 8.4 Kerberos Authentication

Kerberos is a ticket-based authentication protocol commonly used in Active Directory environments.

It can provide mutual authentication and support domain-based authentication workflows.

### 8.5 Authentication vs. Interactive Logon Permission

A user may have valid credentials but still be unable to establish a remote desktop session.

Windows permissions and policies determine whether the user is allowed to log on through Remote Desktop Services.

Relevant controls include:

- Allow log on through Remote Desktop Services.
- Deny log on through Remote Desktop Services.
- Remote Desktop Users group membership.
- Administrators group membership.
- Domain Group Policy.

This distinction is important when interpreting NetExec results.

## 9. RDP Sessions

An RDP session represents the remote desktop environment associated with a user.

A session may contain:

- User profile.
- Desktop environment.
- Running applications.
- Processes.
- Clipboard state.
- Session-specific settings.

### 9.1 Interactive Sessions

An interactive session provides a graphical desktop.

The client receives screen updates and sends user input.

### 9.2 Session Disconnection

Disconnecting an RDP client does not necessarily terminate the remote session.

Depending on system policy, the session may remain active or disconnected.

### 9.3 Session Logoff

Logging off terminates the user session.

Applications and processes associated with the session may be closed.

### 9.4 Session Security

Session management should be configured carefully.

Recommendations include:

- Apply idle session timeouts.
- Restrict concurrent sessions where appropriate.
- Monitor disconnected sessions.
- Require appropriate authentication.
- Apply least-privilege access controls.

## 10. RDP Security Risks

RDP is a powerful remote administration mechanism.

However, exposing it unnecessarily or configuring it insecurely can create significant security risks.

### 10.1 Exposed RDP Services

Internet-accessible RDP services are frequently targeted by automated scanning and unauthorized login attempts.

Recommendations:

- Avoid exposing RDP directly to the public internet.
- Use VPN or Remote Desktop Gateway where appropriate.
- Restrict access through firewalls.
- Monitor connection attempts.

### 10.2 Weak Passwords

Weak passwords increase the risk of unauthorized access.

Recommendations:

- Enforce strong passwords.
- Use unique credentials.
- Apply account lockout policies carefully.
- Monitor failed authentication attempts.
- Use MFA where supported by the deployment.

### 10.3 Disabled NLA

Disabling NLA may increase the pre-authentication attack surface.

Recommendations:

- Enable NLA where compatible.
- Keep Windows systems updated.
- Review legacy client requirements.
- Monitor RDP security configuration.

### 10.4 Excessive Privileges

Granting unnecessary remote desktop access to privileged accounts increases risk.

Recommendations:

- Apply least privilege.
- Restrict Remote Desktop Users membership.
- Avoid unnecessary administrative access.
- Review user rights assignments.

### 10.5 Credential Delegation

CredSSP can delegate credentials to a remote system.

If the remote system is compromised, delegated credentials may be exposed depending on the authentication configuration and security controls.

Recommendations:

- Apply appropriate credential delegation policies.
- Use protected administrative workstations.
- Restrict privileged remote access.
- Review Credential Guard and related protections where applicable.

### 10.6 Unpatched Systems

Outdated Windows systems and RDP components may contain known vulnerabilities.

Recommendations:

- Apply security updates.
- Maintain supported operating system versions.
- Review Microsoft security advisories.
- Monitor exposed services.

## 11. How NetExec Interacts with RDP

NetExec provides an RDP-specific implementation.

The implementation is located in:

```text
nxc/
└── protocols/
    └── rdp.py
```

The implementation uses the `aardwolf` library for RDP communication.

NetExec RDP functionality includes:

- RDP service identification.
- Authentication testing.
- NLA detection.
- Domain and system information collection.
- Screenshot collection.
- Remote command execution.
- PowerShell command execution.

The standard command structure is:

```bash
nxc rdp <authorized_target> [options]
```

### 11.1 View RDP Options

```bash
nxc rdp --help
```

Always check the installed NetExec version for the exact available options.

### 11.2 Basic RDP Connection

```bash
nxc rdp <authorized_target>
```

This attempts to communicate with the RDP service and collect available connection information.

### 11.3 Test Password Authentication

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password>
```

This attempts to authenticate using the supplied credentials.

### 11.4 Domain Authentication

```bash
nxc rdp <authorized_target> -d <lab_domain> -u <lab_username> -p <lab_password>
```

The `-d` option specifies the domain.

Use the domain configuration appropriate to the authorized lab environment.

### 11.5 Local Authentication

```bash
nxc rdp <authorized_target> --local-auth -u <lab_username> -p <lab_password>
```

The `--local-auth` option indicates that the supplied credentials should be treated as local account credentials.

### 11.6 Specify a Custom Port

```bash
nxc rdp <authorized_target> --port 3390 -u <lab_username> -p <lab_password>
```

Use this option when the authorized RDP server listens on a non-default port.

### 11.7 Detect NLA

NetExec performs NLA detection as part of its RDP connection workflow.

A normal connection attempt:

```bash
nxc rdp <authorized_target>
```

Review the output for available RDP security information.

The implementation distinguishes between NLA-enabled and non-NLA connection paths.

### 11.8 Capture an Authenticated Desktop Screenshot

NetExec supports screenshot collection from an authenticated RDP session.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> --screenshot
```

The screenshot is saved in NetExec's screenshot directory.

The exact location depends on the NetExec installation and configuration.

The authenticated screenshot operation requires credentials and an established desktop session.

### 11.9 Capture a Login Screen Without NLA

NetExec also provides an NLA screenshot option.

Example:

```bash
nxc rdp <authorized_target> --nla-screenshot
```

This option is intended to capture the login screen when the server permits a connection without NLA.

Important:

- It does not bypass authentication.
- It is not a method for obtaining an authenticated desktop.
- It depends on the server allowing the relevant non-NLA connection.
- It may not work when NLA is required.

### 11.10 Execute a Remote Command

NetExec supports remote command execution through an authenticated RDP session.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Another example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

The implementation interacts with the remote graphical session to submit commands and can retrieve command output through clipboard functionality.

This is different from a native Windows remote execution service.

### 11.11 Execute PowerShell

NetExec supports PowerShell command execution through the RDP implementation.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -X "Get-ComputerInfo"
```

The `-X` option is used for PowerShell command execution.

### 11.12 Command Execution Without Output Retrieval

NetExec provides a `--no-output` option for execution workflows.

Example:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "hostname" --no-output
```

This requests command execution without retrieving its output.

The command execution feature requires credentials and an interactive RDP session.

Valid credentials alone do not guarantee that the account has permission to establish the required session.

## 12. NetExec RDP Assessment Workflow

A structured RDP assessment can follow these stages:

```text
                 TARGET SYSTEM
                       |
                       v
                IDENTIFY RDP
                       |
                       v
                CHECK PORT
                       |
                       v
                DETECT NLA
                       |
                       v
             REVIEW AUTHENTICATION
                       |
                       v
             TEST AUTHORIZED ACCESS
                       |
                       v
              VALIDATE SESSION
                       |
                       v
             COLLECT SCREENSHOT
                       |
                       v
            EXECUTE SAFE COMMAND
                       |
                       v
              DOCUMENT RESULTS
```

| Stage | Objective |
|---|---|
| Service Identification | Identify the RDP service |
| Port Check | Verify the listening port |
| NLA Detection | Determine the NLA configuration |
| Authentication | Validate supplied credentials |
| Session Validation | Determine whether an interactive session is permitted |
| Screenshot | Collect authorized desktop evidence |
| Command Execution | Validate permitted remote command execution |
| Reporting | Document findings and recommendations |

## 13. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify an RDP Service

Run:

```bash
nxc rdp <authorized_target>
```

Record:

1. Whether the RDP service is reachable.
2. The listening port.
3. Available system information.
4. Any connection errors.

### Exercise 2 — Test RDP Authentication

Run:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Whether authentication succeeds.
- Whether the user is allowed to establish a session.
- Whether NLA is enabled.
- Any returned system information.

### Exercise 3 — Test Local Account Authentication

Run:

```bash
nxc rdp <authorized_target> --local-auth -u <lab_username> -p <lab_password>
```

Compare the result with domain authentication.

Explain the difference between a local Windows account and a domain account.

### Exercise 4 — Inspect NLA Configuration

On the authorized Windows lab machine:

1. Open System Properties.
2. Navigate to Remote Desktop settings.
3. Review the Network Level Authentication requirement.
4. Record whether NLA is enabled.
5. Compare the configuration with NetExec's detection output.

Do not disable NLA on production systems as part of this exercise.

### Exercise 5 — Capture an Authenticated Screenshot

Run:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> --screenshot
```

Verify:

- Whether a desktop session is available.
- Whether a screenshot was generated.
- Where the screenshot was saved.
- Whether the screenshot contains the expected lab desktop.

Only capture systems and sessions included in the exercise authorization.

### Exercise 6 — Execute a Remote Command

Run:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Then:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Record the results.

Explain why authentication success and command execution success are separate observations.

### Exercise 7 — Execute a PowerShell Command

Run:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password> -X "Get-Date"
```

Record the returned output.

Explain the difference between `-x` and `-X`.

### Exercise 8 — Prepare an RDP Security Report

Create a report containing:

- Target system.
- RDP listening port.
- NLA status.
- Authentication method.
- Account type.
- Interactive session status.
- Screenshot result.
- Command execution result.
- Security recommendations.

## 14. Knowledge Check

### Question 1

What does RDP stand for?

A. Remote Desktop Protocol  
B. Remote Data Processing  
C. Reliable Desktop Platform  
D. Remote Device Protection  

### Question 2

Which port is commonly used by RDP?

A. 22  
B. 445  
C. 3389  
D. 5985  

### Question 3

What is the primary purpose of RDP?

A. Database administration  
B. Remote graphical desktop access  
C. File compression  
D. DNS resolution  

### Question 4

What does NLA stand for?

A. Network Login Application  
B. Network Level Authentication  
C. Native Login Authorization  
D. Network Layer Administration  

### Question 5

When does NLA perform authentication?

A. Before the full remote desktop session is established  
B. Only after the user logs off  
C. During file transfer  
D. After the desktop is disconnected  

### Question 6

Which protocol is used by NLA in the RDP security context?

A. FTP  
B. CredSSP  
C. SMB  
D. DNS  

### Question 7

What is the primary purpose of TLS in RDP?

A. User account creation  
B. Network communication protection  
C. Desktop customization  
D. Process management  

### Question 8

Which NetExec option captures an authenticated RDP desktop screenshot?

A. `--shares`  
B. `--screenshot`  
C. `--users`  
D. `--local-groups`  

### Question 9

Which NetExec option is intended to capture a login screen when NLA is not enabled?

A. `--nla-screenshot`  
B. `--sam`  
C. `--rid-brute`  
D. `--sessions`  

### Question 10

Which NetExec option is used for PowerShell command execution over RDP?

A. `-q`  
B. `-X`  
C. `--port`  
D. `-M`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | B |

## 15. Key Takeaways

- RDP is a Microsoft protocol for remote graphical desktop access.
- RDP commonly uses TCP and UDP port 3389.
- RDP follows a client-server architecture.
- RDP negotiates connection capabilities and security mechanisms.
- TLS can protect RDP communication.
- CredSSP supports authentication and credential delegation.
- NLA requires authentication before a full desktop session is established.
- Authentication and authorization are different processes.
- Valid credentials do not automatically guarantee interactive desktop access.
- NetExec supports RDP authentication testing and NLA detection.
- NetExec can collect authenticated screenshots and execute authorized commands through RDP sessions.
- RDP should be protected with strong authentication, network restrictions, security updates, and least-privilege access.

## 16. Next Lesson

**Lesson 15 — VNC and NFS Protocols**

In the next lesson, we will examine two additional network protocols supported by NetExec.

Topics will include:

- VNC fundamentals.
- VNC client-server architecture.
- VNC authentication.
- VNC remote desktop access.
- NFS fundamentals.
- NFS client-server architecture.
- NFS exports and permissions.
- Common security considerations.
- NetExec VNC and NFS functionality.

## 17. References

1. NetExec Official Documentation — RDP Protocol  
   https://www.netexec.wiki/rdp-protocol

2. NetExec Official Documentation — RDP Command Execution  
   https://www.netexec.wiki/rdp-protocol/command-execution

3. NetExec Official Documentation — RDP Screenshots  
   https://www.netexec.wiki/rdp-protocol/screenshot-connected

4. NetExec Official GitHub Repository — RDP Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/rdp.py

5. Microsoft — Remote Desktop Protocol: Enhanced RDP Security  
   https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/592a0337-dc91-4de3-a901-e1829665291d

6. Microsoft — Remote Desktop Protocol: CredSSP  
   https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/8e11581d-094f-461a-9fde-ba51af90cf8b

7. Microsoft — Remote Desktop Protocol: UDP Transport  
   https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpeudp/efaf7c9a-31af-43d8-a830-4b80044797d8

8. Microsoft — Change the Remote Desktop Listening Port  
   https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/change-listening-port

9. Microsoft — Troubleshoot Remote Desktop Connections  
   https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/remote-desktop-cannot-connect-remote-computer

10. Microsoft — CredSSP Protocol  
    https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-cssp/

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>