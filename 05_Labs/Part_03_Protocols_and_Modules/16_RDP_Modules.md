# Lab 16 — RDP Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** RDP  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand Remote Desktop Protocol assessment through NetExec, inspect RDP authentication, discover available modules, evaluate Network Level Authentication (NLA), and perform controlled remote desktop checks.

---

## 1. Lab Objectives

Remote Desktop Protocol (RDP) is a Microsoft protocol that allows users to connect to and interact with remote Windows desktops.

RDP is commonly used for:

- Remote Windows administration.
- Server management.
- Remote employee access.
- Desktop virtualization.
- Infrastructure maintenance.
- Technical support.

NetExec provides an RDP protocol implementation that can test authentication and interact with remote desktop sessions.

In this lab, you will learn how to:

- Understand RDP fundamentals.
- Identify common RDP ports.
- Check RDP service availability.
- Test authorized credentials.
- Understand Network Level Authentication.
- Discover available RDP modules.
- Inspect protocol-specific options.
- Understand RDP screenshot functionality.
- Interpret authentication and privilege results.
- Document RDP assessment findings.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| RDP fundamentals | Understand remote desktop architecture |
| Service discovery | Identify RDP endpoints |
| Authentication | Test authorized credentials |
| NLA | Understand Network Level Authentication |
| Module discovery | Check RDP module availability |
| Screenshot functionality | Understand visual assessment |
| Access analysis | Interpret authentication results |
| Reporting | Produce an RDP assessment report |

---

## 2. RDP Fundamentals

RDP allows a client to interact with a remote Windows desktop.

Unlike SSH or WinRM, which are primarily used for command-line management, RDP provides graphical desktop interaction.

### RDP Architecture

```text id="g2f7j2"
                  Assessment Machine
                         |
                         v
                      NetExec
                         |
                         v
                    RDP Client
                         |
                         v
                  Network Connection
                         |
                         v
                   Windows RDP Service
                         |
                         v
                Network Level Authentication
                         |
                         v
                   Authentication
                         |
                         v
                  Remote Desktop Session
```

### Common RDP Port

| Port | Protocol | Description |
|---:|---|---|
| 3389 | TCP | Default RDP listener |
| 3389 | UDP | Optional RDP transport |
| Custom | TCP/UDP | Administrator-configured port |

RDP commonly uses TCP port 3389. Modern configurations may also use UDP for transport performance.

The actual listener port can be changed by administrators.

### Important RDP Components

| Component | Description |
|---|---|
| RDP Client | Initiates the remote desktop connection |
| RDP Server | Accepts remote desktop connections |
| NLA | Performs authentication before session establishment |
| TLS | Protects the connection |
| Remote Desktop Services | Windows services supporting remote sessions |
| Session Host | Hosts remote desktop sessions |

---

## 3. RDP vs Other Remote Management Protocols

| Protocol | Common Port | Primary Purpose |
|---|---:|---|
| SMB | 445 | File sharing and Windows network operations |
| WinRM | 5985 / 5986 | Remote management and command execution |
| RDP | 3389 | Graphical remote desktop |
| SSH | 22 | Encrypted remote shell |
| WMI/DCOM | 135 + dynamic RPC | Windows management |

### Important Differences

**RDP**

Provides graphical desktop access.

**WinRM**

Provides remote management through WS-Management.

**SSH**

Provides encrypted shell access.

**SMB**

Provides network file-sharing functionality and other Windows network operations.

A successful authentication through one protocol does not guarantee access through another.

---

## 4. RDP Service Discovery

Before testing credentials, identify whether the target exposes an RDP service.

### 4.1 Check the Default RDP Port

```bash
nc -vz <authorized_target> 3389
```

### 4.2 Check a Custom RDP Port

```bash
nc -vz <authorized_target> <custom_rdp_port>
```

### 4.3 Inspect the RDP Service

```bash
nmap -sV -p 3389 <authorized_target>
```

### 4.4 Check RDP-Specific Information

For an authorized lab target:

```bash
nmap -p 3389 --script rdp-enum-encryption <authorized_target>
```

This can provide information about supported RDP security and encryption configurations.

### Discovery Checklist

```text
[ ] Target identified.
[ ] TCP 3389 checked.
[ ] Custom port checked if applicable.
[ ] RDP service response recorded.
[ ] RDP security configuration inspected.
[ ] Network accessibility confirmed.
```

---

## 5. Basic NetExec RDP Usage

NetExec uses the `rdp` protocol selector.

### 5.1 Check NetExec Version

```bash
nxc --version
```

### 5.2 Display RDP Help

```bash
nxc rdp --help
```

This is the primary reference for the installed version's RDP options.

### 5.3 Basic RDP Connection

```bash
nxc rdp <authorized_target>
```

This attempts to interact with the RDP endpoint.

### 5.4 Authenticated RDP Connection

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

### 5.5 Specify a Domain

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-d <lab_domain>
```

### 5.6 Local Authentication

For an explicitly authorized local Windows account:

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--local-auth
```

### 5.7 Specify a Custom Port

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--port <custom_rdp_port>
```

### 5.8 Configure Connection Timeout

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--rdp-timeout 10
```

Check the installed version's help output before using optional arguments.

---

## 6. Understanding RDP Authentication Results

A successful RDP authentication result indicates that the credentials were accepted by the remote desktop authentication mechanism.

It does not necessarily prove that the account can perform every administrative operation.

### Example Output

```text
RDP  192.0.2.40  3389  WIN-SERVER
[+] CORP\labuser:********
```

This is illustrative output.

### Understanding `Pwn3d!`

NetExec's RDP implementation can use `Pwn3d!` to indicate that the authentication check established the relevant RDP access capability.

The NetExec documentation associates RDP's `Pwn3d!` status with code-execution capability.

Interpret this as a protocol-specific result, not as proof that the account is a Windows local administrator.

### Result Interpretation

| Result | Interpretation |
|---|---|
| Connection failure | RDP endpoint could not be reached |
| Authentication failure | Credentials were rejected |
| Authentication successful | Credentials were accepted |
| `Pwn3d!` | NetExec identified the RDP capability associated with this status |
| User valid but cannot connect | Account or session conditions prevent connection |

### Important Distinction

Authentication, RDP logon permission, session establishment, and local administrative privileges are separate concepts.

Do not assume that an RDP login automatically provides unrestricted administrative access.

---

## 7. Network Level Authentication (NLA)

Network Level Authentication is a security feature that requires authentication before a full remote desktop session is established.

Without NLA, the remote desktop session may be initialized before the user completes authentication.

### NLA Connection Flow

```text
             RDP Client
                 |
                 v
           RDP Connection
                 |
                 v
          NLA Authentication
                 |
          +------+------+
          |             |
          v             v
      Accepted       Rejected
          |             |
          v             v
     RDP Session     Connection
     Established      Denied
```

### Why NLA Matters

NLA helps:

- Authenticate users before a full desktop session is established.
- Reduce unnecessary unauthenticated session initialization.
- Limit exposure to certain pre-authentication attack surfaces.
- Improve remote desktop security.

### NLA Assessment Questions

1. Is NLA enabled?
2. Is the target configured to require NLA?
3. Which authentication methods are supported?
4. Are remote desktop logon permissions restricted?
5. Are RDP connections limited to approved networks?

### Important Consideration

NLA is not a replacement for strong authentication, network restrictions, or appropriate account permissions.

---

## 8. RDP Module Discovery

NetExec provides a common module interface, but additional modules are not necessarily available for every protocol.

### 8.1 List Available RDP Modules

```bash
nxc rdp -L
```

### 8.2 Inspect a Candidate Module

Only if a module is listed:

```bash
nxc rdp -M <module_name> --options
```

### 8.3 Execute a Listed Module

For an explicitly authorized module:

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### Module Availability

RDP module availability depends on the installed NetExec release.

Some releases may not provide additional RDP-specific modules.

An empty module list does not mean RDP is unsupported.

The RDP protocol can still provide:

- Service interaction.
- Authentication checks.
- NLA-related checks.
- Desktop screenshot functionality.
- Other protocol-specific capabilities.

### Module Discovery Workflow

```text
Display RDP Help
       |
       v
List RDP Modules
       |
       v
Check Module Availability
       |
       v
Inspect Listed Module
       |
       v
Review Module Behavior
       |
       v
Document Results
```

### Module Discovery Report

```text
NetExec Version:
RDP Protocol Available:
Module Listing:
Available Modules:
Module Inspection:
Notes:
```

Do not invent RDP module names or assume modules from SMB, LDAP, or WinRM are compatible with RDP.

---

## 9. RDP Screenshot Functionality

NetExec's RDP implementation includes screenshot functionality.

This can help an authorized assessor inspect the remote desktop's visible state.

### 9.1 Capture a Screenshot

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--screenshot
```

### 9.2 Configure Screenshot Duration

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--screenshot \
--screentime 10
```

The duration controls how long the tool waits during the screenshot process.

### 9.3 Configure Resolution

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--screenshot \
--res 1920x1080
```

### 9.4 NLA Screenshot

NetExec also provides an NLA screenshot-related option in supported versions.

```bash
nxc rdp <authorized_target> \
--nla-screenshot
```

This is intended for the applicable NLA-disabled scenario.

Verify its exact behavior and requirements in the installed version's help output.

### Screenshot Safety

Remote screenshots may contain:

- Usernames.
- Internal hostnames.
- Application information.
- Open documents.
- Business data.
- Personal information.

Therefore:

1. Obtain explicit approval before capturing screenshots.
2. Avoid capturing sensitive production desktops.
3. Store screenshots securely.
4. Redact sensitive information before sharing.
5. Remove screenshots when retention is no longer required.

### Screenshot Checklist

```text
[ ] Screenshot collection approved.
[ ] Target is in scope.
[ ] Screenshot location recorded.
[ ] Sensitive information reviewed.
[ ] Evidence stored securely.
[ ] Retention requirements followed.
```

---

## 10. RDP Authentication and Access Requirements

An account may have valid Windows credentials but still be unable to establish an RDP session.

### Common Requirements

| Requirement | Description |
|---|---|
| Valid credentials | The account must authenticate |
| RDP service | The remote desktop service must be available |
| Network access | The RDP listener must be reachable |
| Remote logon permission | The account must be allowed to log on through RDP |
| Session availability | Session and system policies must permit access |
| NLA compatibility | Client and server must support compatible authentication |

### Common Windows Groups

| Group | General Purpose |
|---|---|
| Administrators | Administrative access |
| Remote Desktop Users | Commonly grants remote desktop logon permission |

Actual access depends on local policy, domain policy, and system configuration.

### Authentication vs Authorization

**Authentication:** Are the supplied credentials valid?

**Authorization:** Is the account permitted to log on through RDP?

**Privilege:** What can the account do after establishing a session?

These questions must be evaluated separately.

---

## 11. RDP Security Assessment

RDP should be assessed as both a network service and a remote access mechanism.

### Security Areas

| Area | Assessment Question |
|---|---|
| Network exposure | Is RDP accessible from unnecessary networks? |
| NLA | Is NLA enabled and required? |
| Authentication | Are strong authentication policies enforced? |
| Authorization | Are remote logon permissions restricted? |
| Encryption | Is the RDP connection adequately protected? |
| Session management | Are idle and disconnected sessions managed? |
| Monitoring | Are logon events monitored? |
| Network segmentation | Is RDP limited to management networks? |

### Recommended Practices

- Restrict RDP access through firewalls.
- Require NLA where supported.
- Use strong authentication.
- Limit remote desktop access to approved accounts.
- Avoid unnecessary direct internet exposure.
- Monitor successful and failed RDP logons.
- Apply security updates.
- Use VPN or approved remote access gateways where appropriate.
- Review session policies.
- Maintain an inventory of systems exposing RDP.

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | RDP service unavailable | Check the RDP service |
| Timeout | Firewall or routing issue | Verify network connectivity |
| Authentication failed | Incorrect credentials | Verify authorized lab credentials |
| User valid but cannot connect | RDP logon restrictions | Review account permissions |
| NLA negotiation failure | Authentication compatibility issue | Review NLA configuration |
| Custom port failure | Incorrect listener port | Verify RDP configuration |
| Screenshot unavailable | Session or screenshot restrictions | Review screenshot requirements |
| Screenshot appears blank | Desktop not ready or unavailable | Review timing and session state |
| Module unavailable | No RDP-compatible module listed | Check installed version |
| Command execution interrupted | RDP session interaction or disconnection | Review execution warnings |

### Diagnostic Commands

```bash
nxc rdp --help
```

```bash
nc -vz <authorized_target> 3389
```

```bash
nmap -sV -p 3389 <authorized_target>
```

### Troubleshooting Workflow

```text
Connection Failure
       |
       v
Check Target and Port
       |
       v
Check RDP Service
       |
       v
Check NLA Configuration
       |
       v
Check Authentication
       |
       v
Check RDP Logon Permissions
       |
       v
Document the Root Cause
```

---

## 13. Important Operational Warning: RDP Command Execution

NetExec's RDP implementation can provide command execution functionality through desktop interaction.

This behavior differs from direct remote shell execution through SSH or WinRM.

The implementation can simulate keyboard input and use clipboard functionality to retrieve command output.

### Operational Impact

Executing a remote command through RDP may interact with an existing desktop session.

NetExec's implementation includes a warning that command execution can disconnect a targeted user's RDP session without logging that user off.

This can affect active users.

### Assessment Rules

- Do not test command execution on an active user's desktop without approval.
- Do not assume RDP command execution behaves like SSH or WinRM.
- Review the tool's warning before continuing.
- Prefer read-only service and authentication checks in this lab.
- Obtain explicit authorization before testing interactive functionality.

For this lab, command execution is discussed as a capability and operational risk rather than a required exercise.

---

## 14. Practical Exercises

All exercises must be performed against an isolated Windows lab or explicitly authorized targets.

### Exercise 01 — Identify RDP Service

**Objective:** Check whether the default RDP port is reachable.

```bash
nc -vz <authorized_target> 3389
```

Record:

```text
Target:
Port:
Connection Status:
Notes:
```

### Exercise 02 — Inspect RDP Protocol Options

**Objective:** Understand the installed NetExec RDP options.

```bash
nxc rdp --help
```

Record:

- Authentication options.
- Port configuration.
- Timeout settings.
- Screenshot options.
- NLA-related options.
- Module-related options.

### Exercise 03 — Discover RDP Modules

**Objective:** Determine whether additional RDP modules are available.

```bash
nxc rdp -L
```

Record:

```text
NetExec Version:
Module Listing:
Available Modules:
Module Count:
Observations:
```

If no modules are listed, record that result.

### Exercise 04 — Test Authorized Authentication

**Objective:** Verify an authorized lab account.

```bash
nxc rdp <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

Record:

- Authentication result.
- Target hostname.
- Domain or local account context.
- RDP port.
- Additional status information.

### Exercise 05 — Review NLA Configuration

**Objective:** Understand whether NLA is required.

Use the information exposed by the RDP connection and an approved lab configuration.

Record:

```text
NLA Supported:
NLA Required:
Authentication Result:
Observed Restrictions:
```

### Exercise 06 — Inspect RDP Service Configuration

**Objective:** Collect service and security information.

```bash
nmap -sV -p 3389 <authorized_target>
```

If approved, inspect RDP encryption information:

```bash
nmap -p 3389 --script rdp-enum-encryption <authorized_target>
```

Record:

- Service status.
- Service identification.
- Security configuration.
- Encryption observations.

### Exercise 07 — Review Screenshot Functionality

**Objective:** Understand NetExec's screenshot feature without collecting unauthorized desktop data.

Inspect:

```bash
nxc rdp --help
```

Record:

- Screenshot option.
- Screenshot duration option.
- Resolution option.
- NLA screenshot option.
- Output location, if documented by the installed version.

Only perform an actual capture if the lab administrator explicitly approves it.

### Exercise 08 — Build an RDP Inventory

| Category | Result |
|---|---|
| Target | |
| Hostname | |
| RDP Port | |
| Service Status | |
| NLA Status | |
| Authentication | |
| Account Context | |
| RDP Logon Permission | |
| Module Availability | |
| Screenshot Capability | |
| Access Limitations | |

---

## 15. RDP Assessment Report

Use this template to document your findings.

```markdown
# RDP Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target:
- Scope:
- Assessor:

## Service Discovery

- RDP Port:
- Service Status:
- Service Identification:
- Custom Port:

## Authentication

- Username:
- Domain or Local Account:
- Authentication Result:
- Privilege Indicator:
- RDP Logon Permission:

## NLA Assessment

- NLA Supported:
- NLA Required:
- Authentication Behavior:
- Configuration Notes:

## Module Discovery

- Module Listing:
- Available Modules:
- Module Inspected:
- Module Options:
- Notes:

## Screenshot Assessment

- Screenshot Capability:
- Screenshot Approved:
- Resolution:
- Capture Duration:
- Evidence Location:

## Security Assessment

- Network Exposure:
- NLA Configuration:
- Authentication Policy:
- Remote Logon Restrictions:
- Session Management:
- Monitoring:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Operational Limitations

- Network Restrictions:
- Authentication Restrictions:
- Session Restrictions:
- Module Limitations:
- Screenshot Restrictions:

## Conclusion

Summarize RDP availability, authentication, NLA configuration,
remote desktop permissions, and security observations.
```

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Check version | `nxc --version` |
| RDP help | `nxc rdp --help` |
| Basic connection | `nxc rdp <target>` |
| Authentication | `nxc rdp <target> -u <user> -p '<pass>'` |
| Specify domain | `nxc rdp <target> -u <user> -p '<pass>' -d <domain>` |
| Local authentication | `nxc rdp <target> -u <user> -p '<pass>' --local-auth` |
| Custom port | `nxc rdp <target> -u <user> -p '<pass>' --port <port>` |
| RDP timeout | `nxc rdp <target> -u <user> -p '<pass>' --rdp-timeout 10` |
| List modules | `nxc rdp -L` |
| Inspect module | `nxc rdp -M <module> --options` |
| Screenshot | `nxc rdp <target> -u <user> -p '<pass>' --screenshot` |
| Screenshot duration | `--screentime 10` |
| Screenshot resolution | `--res 1920x1080` |
| NLA screenshot | `nxc rdp <target> --nla-screenshot` |
| Check TCP port | `nc -vz <target> 3389` |
| Inspect service | `nmap -sV -p 3389 <target>` |

---

## 17. Lab Completion Checklist

```text
[ ] Understand RDP fundamentals.
[ ] Understand the RDP client-server architecture.
[ ] Identify the default RDP port.
[ ] Check RDP service availability.
[ ] Display RDP protocol help.
[ ] Test authorized RDP authentication.
[ ] Understand authentication vs authorization.
[ ] Understand Network Level Authentication.
[ ] Discover available RDP modules.
[ ] Understand module availability limitations.
[ ] Understand screenshot functionality.
[ ] Understand screenshot data-handling risks.
[ ] Understand RDP command execution implications.
[ ] Review remote desktop security controls.
[ ] Document assessment results.
[ ] Complete the knowledge check.
```

---

## 18. Knowledge Check

1. What is Remote Desktop Protocol?
2. Which port is commonly used by RDP?
3. What is the difference between RDP and WinRM?
4. Which NetExec protocol selector is used for RDP?
5. How do you display RDP protocol help?
6. How do you list available RDP modules?
7. Does an empty module list mean RDP is unsupported?
8. What is Network Level Authentication?
9. Why is NLA useful?
10. Does successful RDP authentication prove local administrator access?
11. What does `Pwn3d!` indicate in NetExec's RDP output?
12. What is the purpose of the screenshot option?
13. Why must screenshots be handled carefully?
14. How can an RDP port be changed?
15. Why might a valid user be unable to establish an RDP session?
16. How does RDP command execution differ from SSH command execution?
17. Why can RDP command execution affect active desktop users?
18. What security controls should protect RDP?
19. Why should RDP access be restricted to approved networks?
20. What information belongs in an RDP assessment report?

---

## 19. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec RDP Protocol Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/rdp.py)
- [Microsoft Learn — Remote Desktop Services](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/)
- [Microsoft Learn — Network Level Authentication](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-allow-access)
- [Microsoft Learn — Remote Desktop Security](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-security)

---

**Lab 16 Complete — RDP Modules**

**Next Lab:** `17_Module_Arguments.md`

The next lab focuses on NetExec module arguments, including module option discovery, parameter formats, execution workflows, and safe module configuration.