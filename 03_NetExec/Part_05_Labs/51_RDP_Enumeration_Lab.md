# 51. RDP Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** RDP Enumeration  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** Remote Desktop Protocol (RDP)  
**Environment:** Authorized Windows Lab

---

## 1. Overview

Remote Desktop Protocol (RDP) is a Microsoft protocol that allows users to interact with a remote Windows desktop over a network connection.

RDP is commonly used for:

- Remote Windows administration.
- Server management.
- Remote employee access.
- Technical support.
- Access to graphical Windows environments.

NetExec supports RDP connectivity testing, authentication testing, and selected remote desktop operations.

In this lesson, we will explore:

- RDP fundamentals.
- Default RDP ports.
- RDP service discovery.
- Network Level Authentication.
- Password authentication.
- NTLM hash authentication.
- Local account authentication.
- NetExec RDP output.
- RDP security configuration.
- Common connection problems.

**Authorization requirement:** Perform all exercises only against systems you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of RDP.
2. Identify the default RDP port.
3. Understand the basic RDP connection workflow.
4. Explain Network Level Authentication.
5. Check RDP network connectivity.
6. Identify RDP service information.
7. Test authorized credentials using NetExec.
8. Understand domain and local authentication contexts.
9. Understand NTLM hash authentication.
10. Interpret successful and unsuccessful RDP results.
11. Understand the security implications of remote desktop access.
12. Troubleshoot common RDP connection problems.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Target machine | Windows workstation or server |
| RDP service | Enabled and configured |
| Network | Isolated lab network |
| Credentials | Approved lab account |
| Firewall | Configured for the lab connection |

### 3.2 Example Configuration

```text
Target:
IP: 192.168.56.50
Hostname: WIN-RDP01
Domain: LAB.LOCAL

RDP:
Default Port: 3389

Lab Account:
Username: labuser
Password: <lab_password>

Local Account:
Username: localuser
Password: <lab_password>
```

These values are fictional examples.

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved username |
| `<lab_password>` | Approved password |
| `<lab_domain>` | Active Directory domain |
| `<NT_HASH>` | Authorized NTLM hash |
| `<rdp_port>` | RDP TCP port |

---

## 4. Understanding RDP

### 4.1 What Is RDP?

RDP stands for Remote Desktop Protocol.

It allows a client to connect to a remote Windows system and interact with its graphical desktop.

A simplified connection looks like this:

```text
Assessment Machine
        |
        | RDP Connection
        |
        v
Windows RDP Service
        |
        v
Network Level Authentication
        |
        v
User Authentication
        |
        v
Remote Desktop Session
```

The remote system controls which users are permitted to establish RDP sessions.

### 4.2 RDP Port

The default RDP TCP port is:

```text
3389/TCP
```

RDP can also use UDP 3389 for supported transport functionality.

Administrators may configure a custom port.

A reachable RDP port does not prove that authentication will succeed.

### 4.3 RDP vs. WinRM

Both protocols support remote Windows access, but they serve different purposes.

| Feature | RDP | WinRM |
|---|---|---|
| Main purpose | Remote graphical desktop | Remote management |
| Default port | 3389 | 5985 / 5986 |
| Typical interaction | Desktop session | Management session |
| Common environment | Windows workstation/server | Windows administration |
| NetExec command | `nxc rdp` | `nxc winrm` |

RDP provides a graphical desktop session, while WinRM is commonly used for remote management and automation.

---

## 5. Understanding Network Level Authentication (NLA)

### 5.1 What Is NLA?

Network Level Authentication (NLA) is a security feature used by Remote Desktop Services.

It requires users to authenticate before a full remote desktop session is established.

Without NLA, the system may establish more of the RDP session before completing user authentication.

### 5.2 Why Is NLA Important?

NLA helps:

- Authenticate users earlier in the connection process.
- Reduce exposure to unauthenticated remote desktop sessions.
- Reduce unnecessary resource consumption.
- Improve the security of remote desktop services.

### 5.3 NLA Connection Flow

```text
RDP Client
    |
    v
RDP Server
    |
    v
NLA Negotiation
    |
    v
Credential Authentication
    |
    v
Session Authorization
    |
    v
Desktop Session
```

NLA commonly uses CredSSP to provide authentication before the full remote desktop session is established.

### 5.4 NLA and NetExec

NetExec can detect whether NLA is enabled.

An illustrative host information result may include:

```text
RDP  192.168.56.50  3389  WIN-RDP01
[*] Windows Server 2022 Build 20348
[*] (name:WIN-RDP01) (domain:LAB.LOCAL) (nla:True)
```

The exact output depends on the target and NetExec version.

`nla:True` indicates that NLA is detected as enabled.

---

## 6. Practical Exercise 1 — Verify NetExec

Check the installed version:

```bash
nxc --version
```

Display RDP-specific options:

```bash
nxc rdp --help
```

Identify the following options:

- `--port`
- `--local-auth`
- `--rdp-timeout`
- `--screenshot`
- `--nla-screenshot`
- `--res`

Available options can change between releases.

Use the help output from your installed version as the authoritative reference for your lab.

---

## 7. Practical Exercise 2 — Check RDP Connectivity

Check the default RDP TCP port:

```bash
nc -zv <authorized_target> 3389
```

A successful connection indicates that the TCP port is reachable.

It does not establish:

- Successful authentication.
- RDP session authorization.
- Administrator privileges.
- Access to the Windows desktop.

### Check RDP Service Information

NetExec can inspect an RDP service:

```bash
nxc rdp <authorized_target>
```

Illustrative output:

```text
RDP  192.168.56.50  3389  WIN-RDP01
[*] Windows Server 2022 Build 20348
[*] (name:WIN-RDP01) (domain:LAB.LOCAL) (nla:True)
```

### Record Your Findings

| Field | Result |
|---|---|
| Target IP | |
| Target hostname | |
| RDP port | |
| TCP connectivity | |
| Operating system information | |
| NLA enabled | |

---

## 8. Practical Exercise 3 — Password Authentication

NetExec supports RDP authentication testing using a username and password.

Basic command:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

For a domain account:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Example:

```bash
nxc rdp 192.168.56.50 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL
```

### Illustrative Successful Result

```text
RDP  192.168.56.50  3389  WIN-RDP01
[+] LAB\labuser:<redacted> (Pwn3d!)
```

The exact result depends on the NetExec version and target configuration.

### Understanding `(Pwn3d!)`

For RDP, NetExec uses this indicator to identify successful remote command-execution access.

It should not be interpreted as proof that the account is a Domain Administrator.

Remote desktop authorization and domain-wide privileges are separate concepts.

---

## 9. Practical Exercise 4 — Local Account Authentication

A Windows system can contain local accounts as well as domain accounts.

A local account is managed by the target computer.

Use `--local-auth` to select the local authentication context:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Example:

```bash
nxc rdp 192.168.56.50 \
  -u localuser \
  -p '<lab_password>' \
  --local-auth
```

### Domain vs. Local Account

| Feature | Domain Account | Local Account |
|---|---|---|
| Identity source | Active Directory | Target computer |
| Management | Domain administrators | Local administrators |
| Authentication context | Domain | Target hostname |
| NetExec option | `-d <lab_domain>` | `--local-auth` |

A local account and a domain account may have the same username but represent different identities.

---

## 10. Practical Exercise 5 — NTLM Hash Authentication

NetExec supports NTLM hash authentication for RDP.

A hash can be supplied using `-H`.

Command:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -H <NT_HASH>
```

For a domain context:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -H <NT_HASH> \
  -d <lab_domain>
```

This exercise is limited to validating an explicitly authorized test credential in an isolated lab.

### Understanding NTLM Hash Authentication

NTLM authentication can use challenge-response mechanisms.

The hash is authentication material and must be protected like a credential.

It should not be treated as harmless information simply because it is not the plaintext password.

### Security Considerations

- Never publish hashes.
- Do not store them in public repositories.
- Do not use hashes outside the authorized scope.
- Avoid unnecessary authentication attempts.
- Record only the minimum information required for the assessment.

---

## 11. Practical Exercise 6 — Custom RDP Port

Administrators can configure RDP to listen on a custom port.

NetExec supports a custom port through `--port`.

Example:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --port <rdp_port>
```

Example:

```bash
nxc rdp 192.168.56.50 \
  -u labuser \
  -p '<lab_password>' \
  --port 3390
```

This example assumes the target is configured to accept RDP over TCP 3390.

A custom port does not replace the need for strong authentication or network restrictions.

---

## 12. Practical Exercise 7 — RDP Timeout

NetExec supports the `--rdp-timeout` option.

Example:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --rdp-timeout 15
```

This controls the RDP connection timeout.

It can help when a lab target responds slowly.

It does not correct invalid credentials or missing RDP permissions.

---

## 13. Practical Exercise 8 — Understand RDP Screenshots

NetExec includes screenshot functionality for RDP sessions.

The basic option is:

```bash
--screenshot
```

Example:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --screenshot
```

The `--res` option controls the requested resolution.

Example:

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --screenshot \
  --res 1920x1080
```

NetExec also provides `--nla-screenshot` for applicable environments where NLA is disabled.

Check the installed version's help output for screenshot-related timing options.

### Important Security Considerations

Screenshots can expose:

- Usernames.
- Internal applications.
- Open documents.
- System configuration.
- Business information.
- Personal information.

Only collect screenshots when explicitly authorized and necessary.

Store them securely and redact sensitive information before including them in reports.

---

## 14. Understanding RDP Authentication Results

NetExec may display different authentication results.

| Result | Interpretation |
|---|---|
| Successful authentication | Credentials were accepted |
| `(Pwn3d!)` | NetExec identified remote command-execution access |
| `STATUS_LOGON_FAILURE` | Authentication failed |
| `STATUS_WRONG_PASSWORD` | Password was rejected |
| `STATUS_ACCOUNT_DISABLED` | Account is disabled |
| `STATUS_ACCOUNT_LOCKED_OUT` | Account is locked |
| `STATUS_PASSWORD_EXPIRED` | Password has expired |
| `STATUS_INVALID_LOGON_HOURS` | Logon time restriction applies |
| `STATUS_LOGON_TYPE_NOT_GRANTED` | Required logon type is not permitted |
| `STATUS_ACCESS_DENIED` | Access was denied |

The exact output can vary depending on the Windows environment and NetExec version.

### Authentication vs. RDP Authorization

Successful authentication does not guarantee that an account can establish a desktop session.

RDP access can depend on:

- Remote Desktop Users group membership.
- Local Administrators group membership.
- User Rights Assignment.
- Group Policy.
- Session restrictions.
- Account status.

---

## 15. RDP Security Configuration

### 15.1 Windows RDP Service

An authorized Windows administrator can inspect the Remote Desktop service:

```powershell
Get-Service TermService
```

### 15.2 Check RDP Configuration

Inspect the RDP connection setting:

```powershell
Get-ItemProperty `
  -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' `
  -Name fDenyTSConnections
```

A value of `0` indicates that Remote Desktop connections are enabled through this setting.

A value of `1` indicates that they are denied through this setting.

Firewall and policy configuration can still affect actual connectivity.

### 15.3 Inspect Firewall Rules

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop"
```

This helps identify the relevant firewall rule configuration.

### 15.4 Inspect Remote Desktop Users

An administrator can inspect the local Remote Desktop Users group:

```powershell
Get-LocalGroupMember -Group "Remote Desktop Users"
```

The exact permitted users also depend on other security settings and group memberships.

---

## 16. Common RDP Problems

### 16.1 RDP Port Is Closed

Possible causes:

- Remote Desktop is disabled.
- TermService is stopped.
- Firewall blocks TCP 3389.
- Custom port is configured.
- Network routing is unavailable.

### 16.2 Authentication Failure

Possible causes:

- Incorrect credentials.
- Incorrect domain.
- Disabled account.
- Expired password.
- Account restrictions.

### 16.3 Authentication Succeeds but RDP Access Fails

Possible causes:

- Missing Remote Desktop logon permission.
- Group Policy restrictions.
- Session restrictions.
- User Rights Assignment configuration.

### 16.4 NLA Negotiation Failure

Possible causes:

- Client and server compatibility problems.
- CredSSP configuration problems.
- Authentication restrictions.
- TLS or security negotiation issues.

Investigate the client and server configuration rather than disabling NLA as a default troubleshooting measure.

### 16.5 Account Lockout

Repeated unsuccessful authentication attempts can trigger account lockout policies.

Use only known, approved lab credentials and avoid repeated retries.

---

## 17. Security Considerations

RDP provides interactive access to Windows systems and should be protected carefully.

Recommended practices:

1. Enable NLA where supported.
2. Restrict RDP access to trusted networks.
3. Use strong authentication.
4. Apply least-privilege permissions.
5. Limit membership of Remote Desktop Users.
6. Monitor RDP logon events.
7. Apply security updates.
8. Avoid exposing RDP directly to untrusted networks.
9. Use appropriate network-level access controls.
10. Protect screenshots and assessment reports.
11. Monitor unsuccessful authentication attempts.
12. Review RDP configuration regularly.

---

## 18. Practical Exercises

Complete the following exercises in your isolated Windows lab.

### Exercise 1 — Verify RDP Connectivity

```bash
nc -zv <authorized_target> 3389
```

Record the result.

### Exercise 2 — Identify RDP Service Information

```bash
nxc rdp <authorized_target>
```

Record:

- Hostname.
- Operating system information.
- Domain.
- NLA status.

### Exercise 3 — Test Domain Authentication

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Record the result.

### Exercise 4 — Test Local Authentication

```bash
nxc rdp <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Record the result.

### Exercise 5 — Inspect RDP Configuration

On the Windows target:

```powershell
Get-Service TermService
```

Record the service state.

### Exercise 6 — Inspect NLA

Compare the NLA status reported by NetExec with the Windows target's configuration.

Explain why NLA matters.

### Exercise 7 — Prepare an RDP Assessment Report

Include:

- Target IP and hostname.
- RDP port.
- Service information.
- NLA status.
- Authentication context.
- Authentication result.
- Access restrictions.
- Configuration observations.
- Security recommendations.

Do not include plaintext passwords or NTLM hashes.

---

## 19. Knowledge Check

**Question 1**

What is RDP primarily used for?

A. Database management.  
B. Remote graphical desktop access.  
C. File compression.  
D. DNS resolution.

**Question 2**

Which TCP port is the default RDP port?

A. 22  
B. 445  
C. 3389  
D. 5985

**Question 3**

What does NLA stand for?

A. Network Level Authentication.  
B. Network Local Administration.  
C. New Login Authorization.  
D. Network Link Access.

**Question 4**

Which NetExec command selects the RDP protocol?

A. `nxc smb`  
B. `nxc ldap`  
C. `nxc rdp`  
D. `nxc ssh`

**Question 5**

Which option selects local account authentication?

A. `--local-auth`  
B. `--port`  
C. `--screenshot`  
D. `--rdp-timeout`

**Question 6**

Which option supplies an NTLM hash?

A. `-p`  
B. `-H`  
C. `-d`  
D. `-u`

**Question 7**

What does `nla:True` indicate in NetExec's RDP host information?

A. The server has no firewall.  
B. NLA is detected as enabled.  
C. The account is a Domain Administrator.  
D. The RDP service is disabled.

**Question 8**

Does successful RDP authentication automatically prove that the account is a Domain Administrator?

A. Yes.  
B. No.

---

## 20. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | RDP provides remote graphical desktop access. |
| 2 | C | TCP 3389 is the default RDP port. |
| 3 | A | NLA means Network Level Authentication. |
| 4 | C | `nxc rdp` selects RDP. |
| 5 | A | `--local-auth` selects local authentication context. |
| 6 | B | `-H` supplies an NTLM hash. |
| 7 | B | NLA is detected as enabled. |
| 8 | B | RDP access does not establish domain-wide administrator privileges. |

---

## 21. Key Takeaways

1. RDP provides remote graphical access to Windows systems.
2. TCP 3389 is the default RDP port.
3. NetExec uses `nxc rdp`.
4. NLA requires authentication before a full remote desktop session is established.
5. NetExec can identify NLA status.
6. RDP supports password and NTLM hash authentication testing.
7. `--local-auth` selects local authentication context.
8. `--port` supports custom RDP ports.
9. `--rdp-timeout` controls connection timeout behavior.
10. NetExec supports RDP screenshot functionality.
11. Successful authentication does not automatically prove administrative privileges.
12. RDP authorization depends on Windows permissions and policy configuration.

---

## 22. Next Lesson

**Lesson 52 — Module Usage Lab**

In the next lesson, we will investigate how NetExec modules extend protocol functionality.

Topics will include:

- What NetExec modules are.
- Module discovery.
- Module help.
- Module options.
- Protocol and module compatibility.
- Safe module execution.
- Understanding module output.
- Module troubleshooting.

---

## 23. References

1. NetExec Official Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

2. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

3. NetExec GitHub — RDP Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/rdp.py

4. NetExec GitHub — Main Repository  
   https://github.com/Pennyw0rth/NetExec

5. Microsoft Learn — Remote Desktop Services  
   https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-overview

6. Microsoft Learn — Network Level Authentication  
   https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-overview

7. Microsoft Learn — Remote Desktop Security  
   https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access

---

**NetExec Master Academy**  
*Understand Remote Access. Evaluate Authentication. Assess Responsibly.*