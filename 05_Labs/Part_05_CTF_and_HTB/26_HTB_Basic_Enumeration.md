# Lab 26 — HTB Basic Enumeration

## 1. Lab Overview

Hack The Box (HTB) provides intentionally vulnerable systems and controlled environments for practicing cybersecurity skills.

This lab introduces a structured enumeration workflow using NetExec against an authorized HTB machine.

The objective is to understand how to move from initial service discovery to protocol identification, basic enumeration, and evidence collection.

This lab does not focus on exploitation. It establishes the information-gathering process required before making further assessment decisions.

**Target Environment:** An active HTB machine or an equivalent authorized training environment.

### Learning Objectives

By completing this lab, you will be able to:

- Prepare an HTB assessment environment.
- Identify the assigned target address.
- Verify network connectivity.
- Discover exposed services.
- Identify SMB and other common protocols.
- Perform basic NetExec enumeration.
- Interpret authentication and service results.
- Organize findings for later CTF stages.

### Required Tools

| Tool | Purpose |
|---|---|
| NetExec | Network protocol enumeration |
| Nmap | Host and service discovery |
| Ping | Basic connectivity testing |
| SMB client | Optional SMB share inspection |
| Terminal | Command execution and evidence collection |

---

## 2. HTB Environment Preparation

### 2.1 Connect to the HTB Environment

Before starting:

1. Sign in to your Hack The Box account.
2. Select an appropriate active machine or lab.
3. Start the target machine if required.
4. Connect using the VPN or supported connection method.
5. Confirm that the assigned target IP is available.
6. Verify that the machine is within the authorized training scope.

HTB machines may use different connection methods depending on the platform and exercise.

### 2.2 Define the Target

Use the assigned machine address:

```bash
export TARGET="<authorized_target>"
```

Verify the value:

```bash
echo "$TARGET"
```

Do not replace the placeholder with an arbitrary public IP address.

### 2.3 Verify Connectivity

```bash
ping -c 4 "$TARGET"
```

Interpretation:

| Result | Meaning |
|---|---|
| Replies received | ICMP connectivity is available |
| Request timeout | ICMP may be filtered or the host may be unreachable |
| Destination unreachable | A routing or network issue may exist |
| Name resolution failure | Verify the target identifier and DNS configuration |

A failed ping does not prove that the machine is offline.

### 2.4 Verify the Network Route

```bash
ip route
```

Inspect network interfaces:

```bash
ip addr
```

These commands help verify that your machine has the expected network configuration.

---

## 3. Phase 1 — Initial Host Discovery

The first stage is to determine which services are exposed by the target.

### 3.1 Basic Nmap Scan

```bash
nmap "$TARGET"
```

This performs a default TCP port scan.

### 3.2 Service Version Detection

```bash
nmap -sV "$TARGET"
```

The `-sV` option attempts to identify services and versions.

### 3.3 Scan Common HTB Services

```bash
nmap -sV -p 21,22,25,53,80,110,139,143,443,445,1433,3306,3389,5985,5986 "$TARGET"
```

Common services include:

| Port | Service | Typical Purpose |
|---:|---|---|
| 21 | FTP | File transfer |
| 22 | SSH | Secure remote access |
| 25 | SMTP | Email transfer |
| 53 | DNS | Name resolution |
| 80 | HTTP | Web service |
| 110 | POP3 | Email retrieval |
| 139 | NetBIOS | Legacy Windows networking |
| 143 | IMAP | Email retrieval |
| 443 | HTTPS | Encrypted web service |
| 445 | SMB | Windows file sharing |
| 1433 | MSSQL | Microsoft SQL Server |
| 3306 | MySQL | MySQL database |
| 3389 | RDP | Remote desktop |
| 5985 | WinRM | Windows remote management |
| 5986 | WinRM HTTPS | Encrypted Windows remote management |

These are common defaults, not a complete list of possible services.

### 3.4 Save the Scan Results

```bash
mkdir -p htb-lab-26
```

```bash
nmap -sV -oN htb-lab-26/nmap-services.txt "$TARGET"
```

For XML output:

```bash
nmap -sV -oX htb-lab-26/nmap-services.xml "$TARGET"
```

The XML file can be useful when another tool supports Nmap XML input.

### 3.5 Create a Service Inventory

Record the discovered services:

| Port | Protocol | Service | Version | Status |
|---:|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Do not assume that a service is vulnerable merely because its version is identified.

---

## 4. Phase 2 — Select the Appropriate NetExec Protocol

NetExec supports multiple network protocols.

The general command structure is:

```bash
nxc <protocol> <target> [options]
```

Examples:

```bash
nxc smb "$TARGET"
```

```bash
nxc ssh "$TARGET"
```

```bash
nxc ldap "$TARGET"
```

### 4.1 Protocol Selection

| Discovered Service | NetExec Protocol |
|---|---|
| SMB | `smb` |
| LDAP | `ldap` |
| WinRM | `winrm` |
| MSSQL | `mssql` |
| SSH | `ssh` |
| RDP | `rdp` |

Only use the protocol corresponding to a service identified on the target.

### 4.2 Verify Protocol Availability

```bash
nxc --help
```

Inspect the protocol-specific options:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

NetExec options can change between versions. The installed version's help output should guide command selection.

---

## 5. Phase 3 — Basic SMB Enumeration

SMB is a common starting point when an HTB machine exposes TCP port 445.

### 5.1 Basic SMB Connection

```bash
nxc smb "$TARGET"
```

The output may provide:

- Target address.
- Hostname.
- Operating system information.
- Domain or workgroup.
- SMB signing information.
- Connection status.

### 5.2 Understanding SMB Output

Example structure:

```text
SMB  10.10.10.10  445  TARGET  Windows Server ... 
```

The actual output depends on the target and NetExec version.

| Field | Description |
|---|---|
| Protocol | SMB |
| Address | Target IP |
| Port | SMB service port |
| Hostname | Reported machine name |
| OS | Reported operating system information |
| Signing | SMB signing observation |
| Result | Connection or authentication status |

### 5.3 SMB Signing

SMB signing helps protect SMB communication against certain forms of message tampering.

Record whether signing is:

- Required.
- Enabled but not required.
- Not enabled.
- Unknown.

Do not treat signing configuration alone as proof of exploitability.

### 5.4 Anonymous or Guest Access

If the lab explicitly permits anonymous or guest-access testing, use a controlled check:

```bash
nxc smb "$TARGET" -u '' -p ''
```

An empty username and password test should not be confused with a successful authenticated user session.

If the result indicates guest access, document the observation and its limitations.

For further guest-login details, consult the official NetExec documentation.

---

## 6. Phase 4 — SMB Share Enumeration

If SMB is available, the next step is to determine which shares are exposed.

### 6.1 Share Enumeration Without Credentials

```bash
nxc smb "$TARGET" -u '' -p '' --shares
```

This tests whether share enumeration is permitted under the supplied anonymous authentication context.

### 6.2 Share Enumeration With Authorized Credentials

If the HTB exercise explicitly provides credentials:

```bash
nxc smb "$TARGET" -u <lab_username> -p '<lab_password>' --shares
```

### 6.3 Share Access Interpretation

| Access | Meaning |
|---|---|
| READ | The account has reported read access |
| WRITE | The account has reported write access |
| READ, WRITE | Both access types are reported |
| NO ACCESS | Access was not granted |
| UNKNOWN | Access could not be established |

### 6.4 Example Share Inventory

| Share | Access | Notes |
|---|---|---|
| IPC$ | | |
| ADMIN$ | | |
| C$ | | |
| Other | | |

### 6.5 Optional SMB Client Verification

If an accessible share is identified and the exercise permits browsing:

```bash
smbclient -L "//$TARGET" -N
```

Connect to a specifically authorized share:

```bash
smbclient "//$TARGET/<share_name>" -N
```

The `-N` option suppresses the password prompt.

Do not automatically download all files or access unrelated data. Review only what the exercise authorizes.

---

## 7. Phase 5 — Basic Authentication Testing

Some HTB machines provide credentials as part of the exercise.

Use only credentials supplied by the challenge or obtained through an explicitly authorized exercise step.

### 7.1 SMB Authentication

```bash
nxc smb "$TARGET" -u <lab_username> -p '<lab_password>'
```

### 7.2 Domain Authentication

For a domain-based exercise:

```bash
nxc smb "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 7.3 Local Authentication

For a local account:

```bash
nxc smb "$TARGET" --local-auth -u <lab_username> -p '<lab_password>'
```

### 7.4 Authentication Results

| Result | Interpretation |
|---|---|
| Success | Credentials were accepted |
| Failure | Authentication was rejected |
| Timeout | Connection did not complete within the expected period |
| Connection error | The protocol connection could not be established |
| Access denied | The requested operation was not permitted |

A valid account does not necessarily have administrative privileges.

### 7.5 Authentication Context

Keep these concepts separate:

- **Domain account:** An identity managed by a domain.
- **Local account:** An identity managed by the individual machine.
- **Guest account:** A restricted guest identity.
- **Anonymous session:** A connection without normal user authentication.

The correct context depends on the target's configuration.

---

## 8. Phase 6 — LDAP Enumeration

If the HTB target exposes LDAP, identify whether it is part of an Active Directory environment.

### 8.1 Basic LDAP Connection

```bash
nxc ldap "$TARGET"
```

### 8.2 LDAP Authentication

If the exercise provides authorized domain credentials:

```bash
nxc ldap "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

### 8.3 Domain Information

```bash
nxc ldap "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>' --get-sid
```

### 8.4 User Enumeration

```bash
nxc ldap "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>' --users
```

### 8.5 Group Enumeration

```bash
nxc ldap "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>' --groups
```

### 8.6 Computer Enumeration

```bash
nxc ldap "$TARGET" -d <lab_domain> -u <lab_username> -p '<lab_password>' --computers
```

The availability of these operations depends on the target, permissions, and installed NetExec version.

### 8.7 LDAP Assessment Notes

Record:

- Domain name.
- Domain SID.
- Directory users.
- Directory groups.
- Computer objects.
- Authentication result.
- Enumeration limitations.

Do not assume that every HTB machine is an Active Directory domain controller.

---

## 9. Phase 7 — Other Protocol Checks

Not every HTB machine exposes SMB or LDAP.

Use the service inventory to decide which additional protocol checks are relevant.

### 9.1 SSH

If TCP port 22 is open:

```bash
nxc ssh "$TARGET"
```

With credentials supplied by the exercise:

```bash
nxc ssh "$TARGET" -u <lab_username> -p '<lab_password>'
```

Record:

- Service availability.
- Authentication result.
- Server identification information, if returned.
- Account context.

### 9.2 WinRM

If TCP port 5985 or 5986 is open:

```bash
nxc winrm "$TARGET"
```

With authorized credentials:

```bash
nxc winrm "$TARGET" -u <lab_username> -p '<lab_password>'
```

Record whether the service accepts the account.

### 9.3 MSSQL

If the target exposes SQL Server:

```bash
nxc mssql "$TARGET"
```

With authorized credentials:

```bash
nxc mssql "$TARGET" -u <lab_username> -p '<lab_password>'
```

For database enumeration:

```bash
nxc mssql "$TARGET" -u <lab_username> -p '<lab_password>' --database
```

### 9.4 RDP

If TCP port 3389 is open:

```bash
nxc rdp "$TARGET"
```

With authorized credentials:

```bash
nxc rdp "$TARGET" -u <lab_username> -p '<lab_password>'
```

Successful authentication does not independently establish local administrator privileges.

---

## 10. Phase 8 — Organize Enumeration Results

An HTB assessment becomes easier to understand when results are organized immediately.

### 10.1 Assessment Directory

```text
htb-lab-26/
├── nmap-services.txt
├── nmap-services.xml
├── smb-enumeration.txt
├── ldap-enumeration.txt
├── winrm-enumeration.txt
├── mssql-enumeration.txt
├── ssh-enumeration.txt
├── rdp-enumeration.txt
├── notes.md
└── report.md
```

Only create files for protocols relevant to the target.

### 10.2 Save NetExec Output

Example:

```bash
nxc smb "$TARGET" --log htb-lab-26/smb-enumeration.txt
```

Check the installed NetExec help for logging options and behavior.

### 10.3 Create an Enumeration Table

| Target | Protocol | Port | Available | Authentication | Notes |
|---|---|---:|---|---|---|
| | SMB | 445 | | | |
| | LDAP | 389 | | | |
| | SSH | 22 | | | |
| | WinRM | 5985 | | | |
| | MSSQL | 1433 | | | |
| | RDP | 3389 | | | |

---

## 11. Phase 9 — Interpret the Results

Enumeration results should be evaluated as evidence, not assumptions.

### Example A — SMB Is Open

Observation:

- TCP 445 is open.
- NetExec identifies an SMB service.

Interpretation:

- The target exposes SMB.
- Additional authorized checks may identify host information and share access.

This does not establish that the machine is vulnerable.

### Example B — Anonymous Share Enumeration Works

Observation:

- An anonymous-context request returns share information.

Interpretation:

- The target permits some form of unauthenticated or guest-context SMB enumeration.

Further verification is required to determine the actual access permissions.

### Example C — Credentials Are Accepted

Observation:

- NetExec reports successful authentication.

Interpretation:

- The tested credentials were accepted by the selected protocol.

This does not prove that the account is an administrator.

### Example D — SMB Is Unavailable

Observation:

- TCP 445 is closed or filtered.

Interpretation:

- SMB enumeration cannot currently proceed through that endpoint.

Other exposed protocols may still be available.

### Example E — LDAP Is Open

Observation:

- TCP 389 is reachable.

Interpretation:

- An LDAP service is exposed.

This does not prove that the service is an Active Directory domain controller. Additional identification is necessary.

---

## 12. Common HTB Enumeration Mistakes

| Mistake | Consequence | Better Practice |
|---|---|---|
| Starting with random commands | Unstructured assessment | Follow a repeatable workflow |
| Ignoring service discovery | Missing important services | Review Nmap results first |
| Assuming every machine is Windows | Incorrect protocol selection | Identify the actual services |
| Treating a timeout as authentication failure | Incorrect diagnosis | Separate connection and authentication errors |
| Assuming valid credentials mean administrator access | Incorrect privilege assessment | Verify permissions separately |
| Ignoring SMB share permissions | Incomplete enumeration | Record access levels |
| Forgetting to save output | Lost evidence | Maintain an assessment directory |
| Using commands from outdated cheat sheets | Syntax errors | Check installed NetExec help |
| Testing unrelated public targets | Scope violation | Use the assigned HTB machine only |

---

## 13. Practical Exercises

### Exercise 1 — Environment Verification

Tasks:

1. Connect to the HTB environment.
2. Identify the assigned target address.
3. Inspect local network configuration.
4. Test basic connectivity.
5. Record the environment details.

**Expected Output:** An environment verification note.

### Exercise 2 — Service Discovery

Tasks:

1. Perform a default Nmap scan.
2. Identify open ports.
3. Identify service names.
4. Attempt service version detection.
5. Create a service inventory.

**Expected Output:** A service inventory table.

### Exercise 3 — NetExec Protocol Selection

Tasks:

1. Review the discovered services.
2. Identify the appropriate NetExec protocols.
3. Check protocol-specific help.
4. Perform basic connection checks.
5. Record the results.

**Expected Output:** A protocol assessment matrix.

### Exercise 4 — SMB Enumeration

If SMB is available:

1. Perform basic SMB enumeration.
2. Record hostname and domain information.
3. Review SMB signing information.
4. Test anonymous or guest access only when permitted.
5. Enumerate available shares.
6. Record access permissions.

**Expected Output:** An SMB enumeration report.

### Exercise 5 — Credential Validation

If the exercise provides credentials:

1. Identify whether the account is local or domain-based.
2. Select the appropriate authentication context.
3. Test the credentials against the relevant service.
4. Record the result.
5. Separate authentication success from authorization.

**Expected Output:** An authentication result table.

### Exercise 6 — Final Enumeration Summary

Tasks:

1. Combine Nmap and NetExec observations.
2. Identify all relevant services.
3. Record successful and unsuccessful checks.
4. Document limitations.
5. Write a short technical summary.

**Expected Output:** A complete basic enumeration report.

---

## 14. HTB Lab Report Template

```markdown
# HTB Basic Enumeration Report

## 1. Machine Information

- Machine Name:
- Target IP:
- Date:
- HTB Environment:
- NetExec Version:
- Nmap Version:

## 2. Environment Verification

- VPN Connected:
- Target Reachable:
- Network Configuration:
- Notes:

## 3. Service Discovery

| Port | Service | Version | State |
|---|---|---|---|
| | | | |

## 4. NetExec Enumeration

### SMB
- Connection:
- Hostname:
- Domain:
- Signing:
- Shares:
- Access:

### LDAP
- Connection:
- Domain:
- SID:
- Users:
- Groups:
- Computers:

### WinRM
- Availability:
- Authentication:
- Notes:

### MSSQL
- Availability:
- Authentication:
- Databases:
- Permissions:

### SSH
- Availability:
- Authentication:
- Notes:

### RDP
- Availability:
- Authentication:
- Notes:

## 5. Authentication Results

| Protocol | Account | Result | Notes |
|---|---|---|---|
| | | | |

## 6. Important Observations

1.
2.
3.

## 7. Limitations

- Services not available:
- Checks not performed:
- Missing evidence:

## 8. Conclusion

Summarize the discovered services and the most important
enumeration results.
```

Never include plaintext passwords or sensitive access material in the report.

---

## 15. Knowledge Check

1. What is the purpose of initial service discovery?
2. Why should Nmap results be reviewed before selecting a NetExec protocol?
3. Which NetExec protocol is used for SMB?
4. What does a successful SMB connection establish?
5. What is the difference between anonymous access and authenticated access?
6. Does a successful authentication result prove administrative access?
7. What information can LDAP provide?
8. Why should SMB share permissions be documented?
9. What does an open port 5985 commonly indicate?
10. Why should enumeration output be saved?

### Suggested Answers

1. To identify reachable services and guide further assessment.
2. To select the correct protocol and avoid unnecessary connection attempts.
3. `smb`.
4. That NetExec can communicate with the SMB service.
5. Anonymous access does not use normal user authentication; authenticated access uses an account identity.
6. No. Authentication and authorization are separate.
7. Directory information such as users, groups, computers, and domain attributes.
8. To understand what the tested account can access.
9. A service commonly associated with WinRM over HTTP.
10. To preserve evidence and support accurate reporting.

---

## 16. Completion Checklist

### Preparation
- [ ] HTB environment connected.
- [ ] Assigned target identified.
- [ ] Network configuration checked.
- [ ] Target scope verified.

### Discovery
- [ ] Initial Nmap scan completed.
- [ ] Service identification performed.
- [ ] Service inventory created.
- [ ] Relevant protocols selected.

### NetExec
- [ ] Protocol help reviewed.
- [ ] Basic connection checks performed.
- [ ] SMB enumeration completed if available.
- [ ] LDAP enumeration completed if available.
- [ ] Other relevant protocol checks completed.
- [ ] Authentication results documented where authorized.

### Documentation
- [ ] Output saved.
- [ ] Important observations recorded.
- [ ] Limitations documented.
- [ ] Final report prepared.
- [ ] Knowledge check completed.

---

## 17. Quick Reference

| Goal | Command |
|---|---|
| Target variable | `export TARGET="<authorized_target>"` |
| Connectivity check | `ping -c 4 "$TARGET"` |
| Basic Nmap scan | `nmap "$TARGET"` |
| Service identification | `nmap -sV "$TARGET"` |
| Save Nmap output | `nmap -sV -oN scan.txt "$TARGET"` |
| NetExec help | `nxc --help` |
| SMB connection | `nxc smb "$TARGET"` |
| SMB shares | `nxc smb "$TARGET" -u '' -p '' --shares` |
| LDAP connection | `nxc ldap "$TARGET"` |
| WinRM connection | `nxc winrm "$TARGET"` |
| MSSQL connection | `nxc mssql "$TARGET"` |
| SSH connection | `nxc ssh "$TARGET"` |
| RDP connection | `nxc rdp "$TARGET"` |
| SMB protocol help | `nxc smb --help` |

---

## 18. References

- Hack The Box: https://www.hackthebox.com/
- Hack The Box Academy: https://academy.hackthebox.com/
- NetExec Documentation: https://www.netexec.wiki/
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- NetExec SMB Enumeration: https://www.netexec.wiki/smb-protocol/enumeration
- NetExec Guest Logon Enumeration: https://www.netexec.wiki/smb-protocol/enumeration/enumerate-guest-logon
- Nmap Reference Guide: https://nmap.org/book/man.html

Always verify commands against the installed NetExec version and the current exercise instructions.

---

**Lab 26 Complete — HTB Basic Enumeration**

You have completed the introductory HTB enumeration workflow.

You can now identify exposed services, select appropriate NetExec protocols, perform basic enumeration, interpret authentication results, and document your observations.

The next lab focuses on Active Directory environments in Hack The Box.