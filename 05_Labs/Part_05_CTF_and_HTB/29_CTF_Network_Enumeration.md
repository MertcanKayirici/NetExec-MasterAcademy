# Lab 29 — CTF Network Enumeration

## 1. Lab Overview

Network enumeration is one of the first and most important stages of a Capture The Flag (CTF) assessment.

Before investigating an application, authentication mechanism, or operating system, you need to understand which services are exposed by the target.

In this lab, you will combine Nmap and NetExec to build a structured view of an authorized CTF target.

The workflow covers:

- Initial network discovery.
- TCP port enumeration.
- Service identification.
- SMB enumeration.
- LDAP enumeration where applicable.
- SSH and WinRM service identification.
- MSSQL and RDP service identification.
- Cross-protocol result correlation.
- Evidence collection and reporting.

This lab focuses on reconnaissance and enumeration. It does not cover exploitation, credential attacks, or unauthorized access.

### Learning Objectives

By completing this lab, you will be able to:

1. Establish a repeatable CTF enumeration workflow.
2. Identify exposed TCP services.
3. Understand common network service ports.
4. Select the correct NetExec protocol.
5. Perform basic SMB enumeration.
6. Identify LDAP and Active Directory services.
7. Recognize SSH, WinRM, MSSQL, and RDP services.
8. Correlate findings from multiple tools.
9. Identify enumeration limitations.
10. Produce a structured network assessment report.

### Required Tools

| Tool | Purpose |
|---|---|
| Nmap | Network and service discovery |
| NetExec | Multi-protocol enumeration |
| smbclient | Optional SMB inspection |
| dig | DNS investigation |
| nc | Basic TCP connectivity checks |
| Terminal | Command execution |

---

## 2. CTF Environment Preparation

### 2.1 Define the Target

Use only the IP address provided by the active CTF challenge.

```bash
export TARGET="<authorized_target>"
```

For environments that provide domain credentials:

```bash
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASS="<lab_password>"
```

For environments with a known hostname:

```bash
export HOST="<authorized_hostname>"
```

Verify the target:

```bash
echo "$TARGET"
```

### 2.2 Verify Network Configuration

```bash
ip addr
```

```bash
ip route
```

Check connectivity:

```bash
ping -c 4 "$TARGET"
```

A failed ping does not necessarily indicate that the target is offline. ICMP may be filtered.

### 2.3 Verify Tool Versions

```bash
nmap --version
```

```bash
nxc --version
```

Check available NetExec protocols:

```bash
nxc --help
```

### 2.4 Verify Protocol-Specific Options

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

```bash
nxc winrm --help
```

```bash
nxc mssql --help
```

```bash
nxc ssh --help
```

```bash
nxc rdp --help
```

NetExec options may change between releases. Use the installed version's help output as the authoritative reference for available arguments.

---

## 3. Phase 1 — Initial Network Discovery

The first objective is to understand which TCP services are exposed.

### 3.1 Basic Nmap Scan

```bash
nmap "$TARGET"
```

This performs a scan of commonly used TCP ports.

### 3.2 Service Version Detection

```bash
nmap -sV "$TARGET"
```

The `-sV` option attempts to identify the services and versions running on discovered ports.

### 3.3 All TCP Ports

```bash
nmap -p- --open "$TARGET"
```

This scans all TCP ports and displays open ports.

Only perform this scan when the challenge scope permits it.

### 3.4 Focused Service Scan

After discovering open ports, investigate them individually.

Example:

```bash
nmap -sV -p 22,80,135,139,445 "$TARGET"
```

Replace the example ports with the actual discovered ports.

### 3.5 Save the Results

```bash
mkdir -p ctf-network-enum/{discovery,protocols,evidence}
```

```bash
nmap -sV -oN ctf-network-enum/discovery/services.txt "$TARGET"
```

For a full TCP scan:

```bash
nmap -p- --open -oN ctf-network-enum/discovery/all-tcp-ports.txt "$TARGET"
```

### 3.6 Initial Service Inventory

| Port | Service | State | Version | Notes |
|---:|---|---|---|---|
| 22 | SSH | | | |
| 80 | HTTP | | | |
| 135 | RPC | | | |
| 139 | NetBIOS | | | |
| 445 | SMB | | | |
| 389 | LDAP | | | |
| 1433 | MSSQL | | | |
| 3389 | RDP | | | |
| 5985 | WinRM HTTP | | | |
| 5986 | WinRM HTTPS | | | |

These are common service associations, not a complete list of possible ports.

---

## 4. Phase 2 — Understand the Discovered Services

Different services require different enumeration approaches.

### 4.1 Common Network Services

| Service | Common Port | NetExec Protocol |
|---|---:|---|
| SMB | 445 | `smb` |
| LDAP | 389 | `ldap` |
| LDAPS | 636 | `ldap` |
| WinRM | 5985 | `winrm` |
| WinRM HTTPS | 5986 | `winrm` |
| MSSQL | 1433 | `mssql` |
| SSH | 22 | `ssh` |
| RDP | 3389 | `rdp` |

### 4.2 Service Selection

The general NetExec syntax is:

```bash
nxc <protocol> <target>
```

Examples:

```bash
nxc smb "$TARGET"
```

```bash
nxc ldap "$TARGET"
```

```bash
nxc winrm "$TARGET"
```

```bash
nxc mssql "$TARGET"
```

```bash
nxc ssh "$TARGET"
```

```bash
nxc rdp "$TARGET"
```

A service being reachable does not guarantee that NetExec can authenticate or enumerate it.

### 4.3 Service Selection Workflow

```text
Target
  |
  v
Nmap Discovery
  |
  v
Identify Open Ports
  |
  +---- 445 ------> SMB
  |
  +---- 389/636 --> LDAP
  |
  +---- 5985/5986 -> WinRM
  |
  +---- 1433 -----> MSSQL
  |
  +---- 22 -------> SSH
  |
  +---- 3389 -----> RDP
  |
  v
Protocol Enumeration
  |
  v
Evidence Collection
```

---

## 5. Phase 3 — SMB Enumeration

SMB is commonly exposed by Windows systems and is one of the most useful protocols for initial Windows host enumeration.

### 5.1 Identify the SMB Host

```bash
nxc smb "$TARGET"
```

Possible information includes:

- Hostname.
- Operating system.
- Domain or workgroup.
- SMB signing status.
- Connection result.

### 5.2 Inspect SMB Ports

```bash
nmap -sV -p 139,445 "$TARGET"
```

### 5.3 Enumerate Shares

If the challenge provides authorized credentials:

```bash
nxc smb "$TARGET" -u "$USER" -p "$PASS" --shares
```

For domain authentication:

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares
```

### 5.4 Enumerate Users

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

### 5.5 Enumerate Groups

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 5.6 Record SMB Results

| Property | Result |
|---|---|
| SMB Available | |
| Hostname | |
| Operating System | |
| Domain/Workgroup | |
| SMB Signing | |
| Authentication Result | |
| Shares Discovered | |

### 5.7 Share Inventory

| Share | Access | Notes |
|---|---|---|
| ADMIN$ | | |
| C$ | | |
| IPC$ | | |
| Other | | |

Do not assume that administrative shares are accessible simply because they are listed.

---

## 6. Phase 4 — LDAP Enumeration

LDAP is particularly relevant when the CTF target belongs to an Active Directory environment.

### 6.1 Identify LDAP Availability

```bash
nmap -sV -p 389,636,3268,3269 "$TARGET"
```

### 6.2 Basic LDAP Identification

```bash
nxc ldap "$TARGET"
```

### 6.3 Domain SID

With authorized domain credentials:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --get-sid
```

### 6.4 Domain Controller List

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --dc-list
```

### 6.5 Domain Users

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

### 6.6 Domain Groups

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 6.7 Domain Computers

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --computers
```

### 6.8 LDAP Inventory

| Property | Result |
|---|---|
| LDAP Available | |
| LDAPS Available | |
| Domain | |
| Domain SID | |
| Domain Controller | |
| User Enumeration | |
| Group Enumeration | |
| Computer Enumeration | |

LDAP enumeration options depend on the installed NetExec version and the permissions of the supplied account.

---

## 7. Phase 5 — SSH Enumeration

SSH is commonly used for remote administration of Linux and Unix systems.

### 7.1 Identify SSH

```bash
nmap -sV -p 22 "$TARGET"
```

### 7.2 Basic NetExec SSH Check

```bash
nxc ssh "$TARGET"
```

### 7.3 Authorized Authentication

If the challenge provides a username and password:

```bash
nxc ssh "$TARGET" -u "$USER" -p "$PASS"
```

### 7.4 Record SSH Information

| Property | Result |
|---|---|
| SSH Available | |
| SSH Version | |
| Authentication Attempt | |
| Authentication Result | |
| Notes | |

### 7.5 Important Considerations

- An open SSH port does not prove that password authentication is enabled.
- A valid username does not prove that the account can log in remotely.
- Authentication success does not establish root access.
- Do not attempt password guessing or brute-force authentication.

---

## 8. Phase 6 — WinRM Enumeration

Windows Remote Management is commonly used for remote administration.

### 8.1 Identify WinRM

```bash
nmap -sV -p 5985,5986 "$TARGET"
```

### 8.2 Basic NetExec Check

```bash
nxc winrm "$TARGET"
```

### 8.3 Authorized Authentication

```bash
nxc winrm "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

For a local account, use the appropriate authentication context documented by the installed version.

### 8.4 Interpret the Result

| Result | Meaning |
|---|---|
| Port open | WinRM endpoint is reachable |
| Authentication successful | Supplied credentials were accepted |
| Authentication failed | Authentication was not accepted |
| Access denied | Requested access was not authorized |

A successful authentication does not automatically prove that the account has local administrator privileges.

### 8.5 WinRM Inventory

| Property | Result |
|---|---|
| WinRM HTTP | |
| WinRM HTTPS | |
| Authentication Result | |
| Domain Context | |
| Access Limitations | |

---

## 9. Phase 7 — MSSQL Enumeration

Microsoft SQL Server is commonly used in enterprise Windows environments.

### 9.1 Identify MSSQL

```bash
nmap -sV -p 1433 "$TARGET"
```

### 9.2 Basic NetExec Check

```bash
nxc mssql "$TARGET"
```

### 9.3 Authorized Authentication

```bash
nxc mssql "$TARGET" -u "$USER" -p "$PASS"
```

For domain authentication:

```bash
nxc mssql "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

For local SQL authentication, use the relevant local-authentication option documented by your installed NetExec version:

```bash
nxc mssql --help
```

### 9.4 Database Enumeration

When authorized credentials and permissions are available, inspect the installed MSSQL protocol help for database enumeration options.

A common syntax is:

```bash
nxc mssql "$TARGET" -u "$USER" -p "$PASS" --database
```

The exact behavior and available options should be verified against the installed release.

### 9.5 MSSQL Inventory

| Property | Result |
|---|---|
| MSSQL Available | |
| SQL Server Version | |
| Authentication Result | |
| Authentication Context | |
| Database Information | |
| Encryption Requirement Indicator | |

A server encryption requirement indicator is not a complete TLS security assessment.

---

## 10. Phase 8 — RDP Enumeration

Remote Desktop Protocol provides graphical remote access to Windows systems.

### 10.1 Identify RDP

```bash
nmap -sV -p 3389 "$TARGET"
```

### 10.2 Basic NetExec RDP Check

```bash
nxc rdp "$TARGET"
```

### 10.3 Authorized Authentication

```bash
nxc rdp "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

### 10.4 Interpret the Result

Record:

- Whether RDP is available.
- Whether the endpoint is reachable.
- Whether authentication succeeds.
- Whether access is denied.
- Any version-specific capability indicators.

Do not interpret a successful login as proof of unrestricted administrative access.

### 10.5 RDP Inventory

| Property | Result |
|---|---|
| RDP Available | |
| RDP Version | |
| Authentication Result | |
| Domain Context | |
| Notes | |

---

## 11. Phase 9 — Multi-Protocol Correlation

A CTF target may expose multiple services.

Investigating each service independently is useful, but combining their results provides a better understanding of the environment.

### 11.1 Example Service Inventory

| Service | Port | Tool | Result |
|---|---:|---|---|
| SSH | 22 | Nmap / NetExec | |
| SMB | 445 | Nmap / NetExec | |
| LDAP | 389 | Nmap / NetExec | |
| MSSQL | 1433 | Nmap / NetExec | |
| RDP | 3389 | Nmap / NetExec | |
| WinRM | 5985 | Nmap / NetExec | |

### 11.2 Correlation Questions

Ask the following:

1. Does SMB identify a domain?
2. Does LDAP identify the same domain?
3. Does the target expose Kerberos?
4. Are there multiple Windows services?
5. Does the target appear to be a standalone host or domain member?
6. Are multiple protocols available with the supplied credentials?
7. Are any services filtered or inaccessible?
8. Which results need further verification?

### 11.3 Correlation Example

```text
Target: <authorized_target>
       |
       +---- SMB
       |      |
       |      +---- Hostname
       |      +---- Domain
       |      +---- Shares
       |
       +---- LDAP
       |      |
       |      +---- Domain SID
       |      +---- Users
       |      +---- Groups
       |      +---- Computers
       |
       +---- WinRM
       |      |
       |      +---- Service Availability
       |      +---- Authentication Result
       |
       +---- MSSQL
              |
              +---- SQL Service
              +---- Authentication Context
```

This diagram represents possible information sources, not a guarantee that every target exposes every service.

---

## 12. Phase 10 — Automated Enumeration Notes

Automation can help organize repetitive enumeration tasks.

However, automation should not blindly run every protocol against every target.

### 12.1 Build a Service Checklist

```text
[ ] Nmap initial scan
[ ] Nmap service detection
[ ] SMB identification
[ ] SMB share enumeration
[ ] LDAP identification
[ ] LDAP domain enumeration
[ ] SSH identification
[ ] WinRM identification
[ ] MSSQL identification
[ ] RDP identification
[ ] Evidence collection
[ ] Final report
```

### 12.2 Use a Protocol Decision Table

| Discovered Service | Next Action |
|---|---|
| TCP 445 | SMB identification |
| TCP 389 | LDAP identification |
| TCP 636 | LDAPS investigation |
| TCP 22 | SSH identification |
| TCP 5985 | WinRM identification |
| TCP 5986 | WinRM HTTPS investigation |
| TCP 1433 | MSSQL identification |
| TCP 3389 | RDP identification |

### 12.3 Avoid Unnecessary Requests

Only investigate services that are:

- Within the authorized scope.
- Actually exposed.
- Relevant to the challenge.
- Permitted by the room rules.

Do not use automation to perform credential guessing or indiscriminate authentication attempts.

---

## 13. Phase 11 — Evidence Collection

### 13.1 Suggested Directory Structure

```text
ctf-network-enum/
├── discovery/
│   ├── initial-scan.txt
│   ├── all-tcp-ports.txt
│   └── service-versions.txt
├── protocols/
│   ├── smb/
│   ├── ldap/
│   ├── ssh/
│   ├── winrm/
│   ├── mssql/
│   └── rdp/
├── evidence/
│   ├── screenshots/
│   └── notes.md
└── report.md
```

### 13.2 Create the Structure

```bash
mkdir -p ctf-network-enum/protocols/{smb,ldap,ssh,winrm,mssql,rdp}
mkdir -p ctf-network-enum/evidence/screenshots
```

### 13.3 Save Nmap Results

```bash
nmap -sV -oN ctf-network-enum/discovery/service-versions.txt "$TARGET"
```

### 13.4 Capture NetExec Output

Example:

```bash
nxc smb "$TARGET" 2>&1 | tee ctf-network-enum/protocols/smb/host-identification.txt
```

For other protocols, use their corresponding commands and output paths.

### 13.5 Protect Sensitive Information

Do not include:

- Plaintext passwords.
- Private keys.
- Session tokens.
- Unrelated personal information.
- Sensitive challenge data outside the permitted reporting scope.

---

## 14. Phase 12 — Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| No response from target | Network or deployment issue | Verify target and route |
| Ping fails | ICMP filtering | Check TCP services |
| Nmap reports filtered | Firewall filtering | Record the limitation |
| SMB connection fails | SMB unavailable or restricted | Check TCP 445 |
| LDAP connection fails | LDAP unavailable or restricted | Check TCP 389/636 |
| SSH authentication fails | Credentials or account context incorrect | Verify room instructions |
| WinRM authentication fails | Invalid credentials or access restrictions | Review domain context |
| MSSQL authentication fails | Incorrect authentication mode | Inspect protocol help |
| RDP connection fails | RDP unavailable or restricted | Check TCP 3389 |
| NetExec rejects an option | Version differences | Use protocol-specific help |
| Results differ across tools | Different detection methods | Compare the raw evidence |

### 14.1 Verify NetExec Version

```bash
nxc --version
```

### 14.2 Review Protocol Help

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

```bash
nxc ssh --help
```

```bash
nxc winrm --help
```

```bash
nxc mssql --help
```

```bash
nxc rdp --help
```

### 14.3 Verify a Specific Port

```bash
nmap -Pn -p 445 "$TARGET"
```

Replace `445` with the relevant service port.

---

## 15. Practical Exercises

### Exercise 1 — Initial CTF Discovery

Scenario:

You receive an authorized CTF target address.

Tasks:

1. Verify the network route.
2. Perform an initial Nmap scan.
3. Identify open TCP ports.
4. Perform service version detection.
5. Build a service inventory.

Expected output:

- Target information.
- Open port list.
- Service version table.

### Exercise 2 — Windows Service Investigation

Scenario:

The target exposes SMB.

Tasks:

1. Identify the SMB host.
2. Record the hostname.
3. Record the domain or workgroup.
4. Inspect SMB signing.
5. Enumerate shares with supplied credentials.
6. Record access limitations.

Expected output:

- SMB host information.
- Share inventory.
- Authentication observations.

### Exercise 3 — Active Directory Investigation

Scenario:

The target exposes LDAP and SMB.

Tasks:

1. Identify both services.
2. Compare domain information.
3. Retrieve the Domain SID where authorized.
4. Enumerate users.
5. Enumerate groups.
6. Enumerate computers.
7. Document the Domain Controller information.

Expected output:

- Domain information.
- User inventory.
- Group inventory.
- Computer inventory.

### Exercise 4 — Linux Service Investigation

Scenario:

The target exposes SSH.

Tasks:

1. Identify the SSH service version.
2. Verify service availability.
3. Use only credentials supplied by the challenge.
4. Record the authentication result.
5. Document access limitations.

Expected output:

- SSH service information.
- Authentication observations.

### Exercise 5 — Multi-Protocol Investigation

Scenario:

The target exposes multiple services.

Tasks:

1. Identify all relevant open ports.
2. Select the appropriate NetExec protocol for each service.
3. Perform basic service identification.
4. Use authorized credentials where supplied.
5. Correlate results.
6. Prepare a complete inventory.

Expected output:

- Multi-protocol service inventory.
- Cross-protocol observations.
- Assessment report.

### Exercise 6 — Final CTF Enumeration Challenge

Tasks:

1. Start an authorized CTF target.
2. Complete the initial network discovery.
3. Identify relevant services.
4. Perform SMB enumeration where applicable.
5. Perform LDAP enumeration where applicable.
6. Identify other exposed services.
7. Save evidence.
8. Complete the report template.

Expected output:

A complete network enumeration report supported by collected evidence.

---

## 16. CTF Assessment Report Template

```markdown
# CTF Network Enumeration Report

## 1. Challenge Information

- Challenge Name:
- Platform:
- Target:
- Date:
- NetExec Version:
- Nmap Version:

## 2. Scope

- Authorized Target:
- Permitted Services:
- Scope Restrictions:

## 3. Network Discovery

| Port | Service | Version | State |
|---|---|---|---|
| | | | |

## 4. SMB Results

- Hostname:
- Operating System:
- Domain/Workgroup:
- SMB Signing:
- Shares:
- Authentication Result:

## 5. LDAP Results

- LDAP Availability:
- Domain:
- Domain SID:
- Domain Controller:
- Users:
- Groups:
- Computers:

## 6. Other Services

### SSH
- Port:
- Version:
- Authentication Result:

### WinRM
- Port:
- Authentication Result:

### MSSQL
- Port:
- Version:
- Authentication Result:

### RDP
- Port:
- Authentication Result:

## 7. Cross-Protocol Correlation

- Common Host Information:
- Domain Information:
- Service Relationships:
- Inconsistencies:

## 8. Security Observations

1.
2.
3.

## 9. Evidence

- Nmap output:
- SMB output:
- LDAP output:
- Other protocol output:

## 10. Limitations

- Filtered ports:
- Unavailable services:
- Authentication restrictions:
- Missing information:

## 11. Conclusion

Summarize the discovered network services,
host information, and enumeration results.
```

---

## 17. Knowledge Check

1. What is the purpose of network enumeration?
2. What does Nmap's `-sV` option do?
3. Which NetExec protocol is used for SMB?
4. Which NetExec protocol is used for LDAP?
5. Which port is commonly associated with WinRM HTTP?
6. Which port is commonly associated with MSSQL?
7. Which port is commonly associated with RDP?
8. Why should all TCP ports sometimes be investigated?
9. What is the difference between service availability and successful authentication?
10. Why should SMB and LDAP findings be correlated?
11. Does an open SSH port guarantee password authentication?
12. Does successful MSSQL authentication automatically grant administrative database privileges?
13. Why should CTF evidence be saved?
14. Why should protocol-specific NetExec help be checked?
15. What is the difference between an observation and an assumption?

### Suggested Answers

1. To identify accessible services and understand the target's exposed network surface.
2. It attempts to identify service versions.
3. `smb`.
4. `ldap`.
5. TCP 5985.
6. TCP 1433.
7. TCP 3389.
8. Services may operate on non-standard ports.
9. Availability means a service is reachable; authentication means credentials were accepted.
10. The protocols provide complementary information.
11. No.
12. No.
13. To support reproducibility and reporting.
14. NetExec syntax and options can change between releases.
15. An observation is supported by evidence; an assumption is not yet verified.

---

## 18. Completion Checklist

### Environment
- [ ] Authorized target confirmed.
- [ ] CTF scope reviewed.
- [ ] Network connectivity checked.
- [ ] Tool versions recorded.

### Network Discovery
- [ ] Initial Nmap scan completed.
- [ ] Service version detection completed.
- [ ] Relevant TCP ports identified.
- [ ] Service inventory prepared.

### Protocol Enumeration
- [ ] SMB investigated where available.
- [ ] LDAP investigated where available.
- [ ] SSH investigated where available.
- [ ] WinRM investigated where available.
- [ ] MSSQL investigated where available.
- [ ] RDP investigated where available.

### Analysis
- [ ] Service results correlated.
- [ ] Domain information recorded.
- [ ] Authentication results documented.
- [ ] Access limitations recorded.
- [ ] Assumptions separated from verified findings.

### Reporting
- [ ] Nmap output saved.
- [ ] NetExec output saved.
- [ ] Evidence organized.
- [ ] Report completed.
- [ ] Knowledge check completed.

---

## 19. Quick Reference

| Goal | Command |
|---|---|
| Basic scan | `nmap <authorized_target>` |
| Service detection | `nmap -sV <authorized_target>` |
| All TCP ports | `nmap -p- --open <authorized_target>` |
| SMB identification | `nxc smb <authorized_target>` |
| SMB share enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares` |
| SMB user enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users` |
| LDAP identification | `nxc ldap <authorized_target>` |
| LDAP users | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users` |
| LDAP groups | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups` |
| SSH identification | `nxc ssh <authorized_target>` |
| WinRM identification | `nxc winrm <authorized_target>` |
| MSSQL identification | `nxc mssql <authorized_target>` |
| RDP identification | `nxc rdp <authorized_target>` |
| SMB help | `nxc smb --help` |
| LDAP help | `nxc ldap --help` |
| SSH help | `nxc ssh --help` |
| WinRM help | `nxc winrm --help` |
| MSSQL help | `nxc mssql --help` |
| RDP help | `nxc rdp --help` |

---

## 20. References

- CTFtime: https://ctftime.org/
- Hack The Box: https://www.hackthebox.com/
- TryHackMe: https://tryhackme.com/
- NetExec Documentation: https://www.netexec.wiki/
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- Nmap Reference Guide: https://nmap.org/book/man.html
- Microsoft Active Directory Documentation: https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/
- Microsoft SMB Documentation: https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview

Always verify command syntax against the installed NetExec version and follow the CTF platform's rules of engagement.

---

**Lab 29 Complete — CTF Network Enumeration**

You have completed a structured network enumeration workflow using Nmap and NetExec.

You can now identify exposed services, select appropriate protocols, collect information from multiple services, correlate findings, and prepare a technical assessment report.

The next lab combines the concepts from the previous CTF exercises into a final practical challenge.