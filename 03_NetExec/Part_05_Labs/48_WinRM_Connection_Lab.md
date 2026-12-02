# 48. WinRM Connection Lab

**Part:** Part 05 — Practical Labs  
**Module:** WinRM Connection  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** Windows Remote Management (WinRM)  
**Environment:** Authorized Windows Lab

---

## 1. Overview

Windows Remote Management (WinRM) is Microsoft's implementation of the WS-Management protocol.

It provides a standardized mechanism for remotely managing Windows systems.

Administrators can use WinRM to perform remote management tasks, including PowerShell-based administration.

NetExec supports WinRM connectivity and authentication testing through its `winrm` protocol.

In this lesson, we will:

- Understand WinRM.
- Identify its default ports.
- Check WinRM connectivity.
- Test authorized credentials.
- Understand authentication results.
- Interpret the meaning of successful WinRM access.
- Troubleshoot common connection problems.

**Authorization requirement:** All practical exercises must be performed against systems you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of WinRM.
2. Understand the relationship between WinRM and PowerShell Remoting.
3. Identify the default WinRM ports.
4. Check WinRM service connectivity.
5. Perform an authenticated WinRM connection test with NetExec.
6. Understand domain and local authentication contexts.
7. Interpret NetExec WinRM output.
8. Distinguish successful authentication from administrative authorization.
9. Troubleshoot common WinRM connection failures.
10. Document WinRM assessment results.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Target machine | Windows Server or Windows workstation |
| WinRM service | Enabled and configured |
| Network | Isolated lab network |
| Credentials | Approved lab account |
| Firewall | Configured to allow the required connection |

### 3.2 Example Configuration

```text
Target:
IP: 192.168.56.20
Hostname: WIN-SERVER01
Domain: LAB.LOCAL

Lab Account:
Username: labuser
Password: <lab_password>

WinRM:
HTTP: 5985
HTTPS: 5986
```

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved account |
| `<lab_password>` | Approved password |
| `<lab_domain>` | Active Directory domain |

---

## 4. Understanding WinRM

### 4.1 What Is WinRM?

WinRM is a Windows remote-management service based on WS-Management.

It allows authorized management clients to communicate with Windows systems remotely.

Common administrative use cases include:

- Remote PowerShell management.
- Windows server administration.
- Configuration management.
- Remote system maintenance.
- Automation of administrative tasks.

### 4.2 WinRM Architecture

A simplified connection looks like this:

```text
Assessment Machine
        |
        |
        | WS-Management Request
        |
        v
Windows Target
        |
        v
WinRM Service
        |
        v
Authentication and Authorization
        |
        v
Remote Management Session
```

A successful connection requires more than an available network port.

The service must be configured correctly, credentials must be accepted, and the account must have the required permissions.

### 4.3 WinRM and PowerShell Remoting

WinRM provides the remote-management transport.

PowerShell Remoting uses WinRM to establish remote PowerShell sessions in common Windows configurations.

They are related, but they are not identical concepts.

| Component | Purpose |
|---|---|
| WinRM | Remote-management service |
| WS-Management | Management communication protocol |
| PowerShell Remoting | Remote PowerShell functionality |
| NetExec | Assessment and authentication-testing tool |

---

## 5. WinRM Ports

WinRM commonly uses these ports:

| Port | Transport | Description |
|---|---|---|
| 5985 | HTTP | Default WinRM HTTP listener |
| 5986 | HTTPS | Default WinRM HTTPS listener |

### 5.1 HTTP — Port 5985

The default HTTP listener uses TCP 5985.

HTTP does not mean that all WinRM communication is automatically unencrypted.

WinRM supports message-level protection depending on the authentication mechanism and configuration. However, HTTPS provides TLS protection for the transport connection.

### 5.2 HTTPS — Port 5986

The HTTPS listener uses TLS.

It requires an appropriately configured certificate and listener.

HTTPS is generally preferable when the management connection crosses networks that require transport-level TLS protection.

### 5.3 Important Distinction

The presence of port 5985 or 5986 does not prove that:

- WinRM authentication will succeed.
- The account can create a remote session.
- The account has administrator privileges.
- PowerShell Remoting is correctly configured.

Each condition must be assessed separately.

---

## 6. Practical Exercise 1 — Verify NetExec

Check the installed version:

```bash
nxc --version
```

Display WinRM-specific options:

```bash
nxc winrm --help
```

NetExec supports multiple protocols, and their options are not necessarily identical.

Always check the installed version's help output before relying on a particular option.

---

## 7. Practical Exercise 2 — Check Network Connectivity

Before testing credentials, check whether the WinRM ports are reachable.

### HTTP

```bash
nc -zv <authorized_target> 5985
```

### HTTPS

```bash
nc -zv <authorized_target> 5986
```

### Understanding the Results

A successful TCP connection indicates that the port is reachable.

A failed connection may indicate:

- Firewall restrictions.
- No listener on the target.
- Network routing problems.
- Incorrect target address.
- Service configuration problems.

Port connectivity alone does not establish a valid WinRM session.

### Record Your Findings

| Test | Result |
|---|---|
| Target address | |
| TCP 5985 | |
| TCP 5986 | |
| WinRM service status | |
| Network restrictions | |

---

## 8. Practical Exercise 3 — Test WinRM Authentication

NetExec uses the following command structure:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Example:

```bash
nxc winrm 192.168.56.20 \
  -u labuser \
  -p '<lab_password>'
```

For a domain account, specify the domain:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Example:

```bash
nxc winrm 192.168.56.20 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL
```

### Understanding the Output

An illustrative successful result may look like:

```text
WINRM  192.168.56.20  5985  WIN-SERVER01
[*] http://192.168.56.20:5985/wsman

WINRM  192.168.56.20  5985  WIN-SERVER01
[+] LAB\labuser:<redacted> (Pwn3d!)
```

The exact output depends on the NetExec version and target configuration.

### What Does `[+]` Mean?

It indicates that the authentication test succeeded.

### What Does `(Pwn3d!)` Mean?

In the WinRM context, NetExec uses this indicator to report that the account has remote command-execution access.

It should not be interpreted as proof that the account is a Domain Administrator.

A successful WinRM access result and an account's broader domain privileges are separate assessment findings.

---

## 9. Practical Exercise 4 — Domain Authentication Context

Windows environments may contain both domain accounts and local accounts.

A domain account belongs to Active Directory.

A local account exists on an individual Windows computer.

### Domain Account

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

### Local Account

The local account context can be tested using the appropriate local authentication option supported by the installed NetExec version.

First, verify the option:

```bash
nxc winrm --help
```

If `--local-auth` is supported:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

A local account is evaluated in the context of the target computer rather than the Active Directory domain.

### Important Considerations

- Confirm whether the account is local or domain-based.
- Avoid assuming that identical usernames represent identical accounts.
- Local account permissions can differ between machines.
- Authentication success does not automatically imply administrative access.

---

## 10. Practical Exercise 5 — Understanding Domain Specification

The `-d` option specifies the domain context.

Example:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

The NetExec documentation also describes using `-d DOMAIN` when the SMB port is closed, allowing the domain context to be specified without relying on an SMB connection for domain identification.

This is particularly relevant when assessing a target where SMB is unavailable but WinRM is reachable.

Do not interpret an unavailable SMB service as evidence that WinRM must also be unavailable.

---

## 11. Understanding WinRM Authentication Results

Common result categories include:

| Result | Interpretation |
|---|---|
| Authentication success | Credentials were accepted |
| `(Pwn3d!)` | NetExec identified remote command-execution access |
| Logon failure | Authentication was rejected |
| Connection timeout | The target did not respond within the expected period |
| Connection refused | The connection was rejected or no listener was available |
| TLS error | HTTPS certificate or TLS negotiation problem |
| Access denied | The requested operation was not authorized |

The exact error text can vary by environment.

### Authentication vs. Authorization

These concepts must be distinguished.

**Authentication:** Who are you?

**Authorization:** What are you allowed to do?

For example, a valid account may authenticate successfully but lack the permissions required to establish a remote management session.

---

## 12. Practical Exercise 6 — Understand WinRM Listener Configuration

On the Windows lab target, an authorized administrator can inspect the WinRM service.

Open PowerShell as an administrator.

Check the service:

```powershell
Get-Service WinRM
```

Inspect configured listeners:

```powershell
winrm enumerate winrm/config/listener
```

Inspect the WinRM configuration:

```powershell
winrm get winrm/config
```

Check the WinRM firewall rules:

```powershell
Get-NetFirewallRule -DisplayGroup "Windows Remote Management"
```

These commands are executed on the Windows target, not through the Linux NetExec command line.

### What to Observe

Record:

- Whether the WinRM service is running.
- Whether an HTTP listener exists.
- Whether an HTTPS listener exists.
- Which addresses the listener accepts.
- Whether firewall rules permit the connection.

Do not change listener or firewall settings on production systems without approval.

---

## 13. Practical Exercise 7 — Understand HTTPS Configuration

WinRM HTTPS uses TCP 5986 by default.

An HTTPS listener requires a valid certificate configuration.

On the Windows lab target, inspect listeners:

```powershell
winrm enumerate winrm/config/listener
```

Look for:

```text
Transport = HTTPS
Port = 5986
```

The certificate must be suitable for the target name and trusted by the connecting client according to the intended trust configuration.

### Common HTTPS Problems

- Missing certificate.
- Expired certificate.
- Incorrect certificate name.
- Untrusted certificate authority.
- TLS configuration mismatch.
- HTTPS listener not configured.

Do not disable certificate validation as a routine troubleshooting shortcut.

Investigate the certificate and trust configuration instead.

---

## 14. Troubleshooting

### 14.1 Port 5985 Is Closed

Possible causes:

- WinRM HTTP listener is not configured.
- Firewall blocks the port.
- WinRM service is stopped.
- Network routing is unavailable.

Check the service and listener configuration on the Windows target.

### 14.2 Port 5986 Is Closed

Possible causes:

- HTTPS listener is not configured.
- Certificate is missing.
- Firewall blocks TCP 5986.
- The target only provides an HTTP listener.

### 14.3 Authentication Failure

Possible causes:

- Incorrect username.
- Incorrect password.
- Incorrect domain context.
- Account restrictions.
- Authentication policy restrictions.

Verify the approved account and domain context with the lab administrator.

Do not repeatedly retry credentials.

### 14.4 Authentication Succeeds but Remote Access Fails

Possible causes:

- The account is not permitted to use WinRM.
- The account lacks the required group membership.
- Session configuration restricts access.
- Endpoint authorization rules deny the requested operation.

Investigate authorization separately from authentication.

### 14.5 HTTPS Certificate Errors

Possible causes:

- Untrusted certificate.
- Expired certificate.
- Incorrect certificate name.
- Missing certificate chain.

Validate the certificate configuration rather than assuming the network connection is the problem.

---

## 15. Security Considerations

WinRM provides powerful remote-management capabilities.

An account with remote management permissions may be able to perform significant operations on the target.

Recommended security practices:

1. Restrict WinRM access to approved administrative networks.
2. Use dedicated administrative accounts.
3. Apply least-privilege permissions.
4. Prefer appropriately configured HTTPS where required.
5. Monitor remote-management activity.
6. Protect administrative credentials.
7. Avoid exposing WinRM unnecessarily to untrusted networks.
8. Review local and domain group memberships.
9. Audit WinRM listener and firewall configuration.
10. Document all authorized assessment activity.

---

## 16. Practical Exercises

Complete the following tasks in your isolated Windows lab.

### Exercise 1 — Verify WinRM Ports

Check:

```bash
nc -zv <authorized_target> 5985
nc -zv <authorized_target> 5986
```

Record which ports are reachable.

### Exercise 2 — Inspect NetExec Options

Run:

```bash
nxc winrm --help
```

Identify the authentication and connection options available in your installed version.

### Exercise 3 — Test Authorized Authentication

Run:

```bash
nxc winrm <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Record the authentication result.

### Exercise 4 — Inspect the Windows Service

On the Windows target, run:

```powershell
Get-Service WinRM
```

Record the service state.

### Exercise 5 — Inspect Listeners

Run:

```powershell
winrm enumerate winrm/config/listener
```

Record the available transports and ports.

### Exercise 6 — Compare Authentication and Authorization

Using your lab documentation, identify:

- Whether the account authenticated.
- Whether it can establish a remote management session.
- Which permissions allow or deny remote access.

Do not attempt privilege escalation.

### Exercise 7 — Prepare a WinRM Assessment Report

Include:

- Target hostname and IP.
- Reachable WinRM ports.
- HTTP or HTTPS listener status.
- Authentication result.
- Remote management authorization result.
- Relevant configuration observations.
- Troubleshooting findings.
- Security recommendations.

Redact credentials and sensitive system information.

---

## 17. Knowledge Check

**Question 1**

What is WinRM primarily used for?

A. File compression.  
B. Remote Windows management.  
C. Database indexing.  
D. DNS resolution.

**Question 2**

Which port is commonly used for WinRM HTTP?

A. 445  
B. 3389  
C. 5985  
D. 636

**Question 3**

Which port is commonly used for WinRM HTTPS?

A. 5986  
B. 389  
C. 1433  
D. 22

**Question 4**

Which NetExec command selects the WinRM protocol?

A. `nxc smb`  
B. `nxc ldap`  
C. `nxc winrm`  
D. `nxc ssh`

**Question 5**

What does successful authentication prove?

A. The account is automatically a Domain Administrator.  
B. The credentials were accepted.  
C. The target has no firewall.  
D. The account can access every system.

**Question 6**

What does `(Pwn3d!)` indicate in a successful WinRM result?

A. The account has remote command-execution access.  
B. The account password has expired.  
C. The target is offline.  
D. LDAP is disabled.

**Question 7**

Which PowerShell command checks the WinRM service?

A. `Get-Service WinRM`  
B. `Get-Process LDAP`  
C. `Get-NetAdapter SMB`  
D. `Get-ComputerInfo DNS`

**Question 8**

What is the difference between authentication and authorization?

A. They are identical.  
B. Authentication verifies identity; authorization determines permitted actions.  
C. Authentication checks ports; authorization checks DNS.  
D. Neither is relevant to WinRM.

---

## 18. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | WinRM supports remote Windows management. |
| 2 | C | TCP 5985 is the default HTTP port. |
| 3 | A | TCP 5986 is the default HTTPS port. |
| 4 | C | `nxc winrm` selects the WinRM protocol. |
| 5 | B | Successful authentication means credentials were accepted. |
| 6 | A | It indicates remote command-execution access. |
| 7 | A | This command inspects the WinRM service. |
| 8 | B | Authentication verifies identity; authorization controls access. |

---

## 19. Key Takeaways

1. WinRM is Microsoft's remote-management service.
2. WinRM commonly uses TCP 5985 and 5986.
3. PowerShell Remoting commonly uses WinRM as its transport.
4. NetExec tests WinRM connectivity and authentication through `nxc winrm`.
5. A reachable port does not prove successful authentication.
6. Successful authentication does not automatically prove administrative privileges.
7. `(Pwn3d!)` indicates remote command-execution access in the WinRM context.
8. Domain and local account contexts must be distinguished.
9. Listener and firewall configuration affect connectivity.
10. HTTPS requires an appropriately configured certificate.
11. Authorization must be evaluated separately from authentication.

---

## 20. Next Lesson

**Lesson 49 — MSSQL Connection Lab**

In the next lesson, we will investigate Microsoft SQL Server connectivity and authentication.

Topics will include:

- MSSQL service overview.
- Default SQL Server port.
- SQL Server authentication.
- Windows-integrated authentication concepts.
- NetExec MSSQL connection testing.
- Authentication result interpretation.
- Common connection problems.
- Basic SQL Server security observations.

---

## 21. References

1. NetExec Official Wiki — WinRM Authentication  
   https://www.netexec.wiki/winrm-protocol/authentication

2. NetExec Official Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

3. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

4. Microsoft Learn — Windows Remote Management  
   https://learn.microsoft.com/en-us/windows/win32/winrm/portal

5. Microsoft Learn — Installation and Configuration for Windows Remote Management  
   https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management

6. Microsoft Learn — PowerShell Remoting  
   https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/

---

**NetExec Master Academy**  
*Understand Remote Management. Verify Access. Assess Responsibly.*