# Lab 28 — TryHackMe NetExec

## 1. Lab Overview

TryHackMe provides interactive cybersecurity training environments where learners can investigate intentionally vulnerable systems and practice security assessment techniques.

In this lab, you will use NetExec (`nxc`) to perform structured service discovery and enumeration against authorized TryHackMe targets.

The exercises focus on:

- Understanding the TryHackMe lab environment.
- Identifying available network services.
- Using NetExec to inspect SMB services.
- Enumerating SMB shares.
- Identifying domain and host information.
- Performing introductory LDAP enumeration where applicable.
- Comparing NetExec results with Nmap findings.
- Organizing evidence and writing a technical report.

This is an enumeration-focused lab. Password spraying, brute-force authentication, credential dumping, coercion attacks, and exploitation are outside its scope.

### Learning Objectives

By completing this lab, you should be able to:

1. Prepare a TryHackMe environment for an assessment.
2. Identify the target IP address and network connectivity.
3. Discover services using Nmap.
4. Select the appropriate NetExec protocol.
5. Identify SMB host information.
6. Enumerate shares using authorized credentials.
7. Interpret domain and workgroup information.
8. Perform basic LDAP enumeration when supported.
9. Document findings and limitations.
10. Produce a structured TryHackMe assessment report.

### Required Tools

| Tool | Purpose |
|---|---|
| TryHackMe AttackBox or Kali Linux | Assessment environment |
| NetExec | Protocol enumeration |
| Nmap | Network and service discovery |
| smbclient | Optional SMB share inspection |
| dig | DNS investigation |
| Terminal | Command execution |

---

## 2. Understanding the TryHackMe Environment

### 2.1 Room Preparation

Before beginning:

1. Sign in to TryHackMe.
2. Open an appropriate network services or Active Directory training room.
3. Read the room instructions.
4. Start the target machine.
5. Wait until the machine reports that it is ready.
6. Connect through the required VPN or AttackBox environment.
7. Record the assigned target IP address.

A deployed machine may take several minutes to become available.

### 2.2 Define Target Variables

Use the target IP address provided by the active room.

```bash
export TARGET="<authorized_target>"
```

For a domain-based environment:

```bash
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASS="<lab_password>"
```

Verify the target:

```bash
echo "$TARGET"
```

Do not use a target address from an unrelated room or an expired deployment.

### 2.3 Verify Network Configuration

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

If ICMP is blocked, continue with authorized service checks rather than assuming the target is offline.

### 2.4 Verify Tool Availability

```bash
nxc --version
```

```bash
nmap --version
```

```bash
smbclient --version
```

If a tool is missing, use the installation method appropriate for your operating system and environment.

---

## 3. Phase 1 — Initial Network Discovery

The first task is to identify which services are exposed by the TryHackMe target.

### 3.1 Basic Nmap Scan

```bash
nmap "$TARGET"
```

This checks the default set of commonly scanned TCP ports.

### 3.2 Service Version Detection

```bash
nmap -sV "$TARGET"
```

The `-sV` option attempts to identify service versions.

### 3.3 Scan All TCP Ports

A service may operate on a non-standard port.

```bash
nmap -p- --open "$TARGET"
```

This checks all TCP ports and displays open ports.

Use this only when the room scope and rules permit the scan.

### 3.4 Investigate Discovered Ports

After identifying open ports, perform a focused scan.

Example:

```bash
nmap -sV -p 22,80,139,445 "$TARGET"
```

Replace the example ports with those actually discovered.

### 3.5 Service Inventory

| Port | Service | State | Version | Notes |
|---:|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

### 3.6 Interpretation

Pay attention to:

- SMB availability.
- SSH availability.
- HTTP or HTTPS services.
- LDAP availability.
- Database services.
- Unexpected services on non-standard ports.

An open port identifies an accessible service endpoint, not necessarily a vulnerability.

---

## 4. Phase 2 — Identify the SMB Service

SMB is frequently used in Windows environments and is a useful starting point for enumeration.

### 4.1 Basic NetExec SMB Check

```bash
nxc smb "$TARGET"
```

This attempts to establish an SMB connection and identify available host information.

Possible output fields include:

| Field | Meaning |
|---|---|
| Hostname | Remote machine name |
| Domain | Domain or workgroup context |
| OS | Operating system information |
| SMB Signing | SMB signing configuration indicator |
| Service status | Whether the connection succeeded |

Actual output depends on the target configuration and NetExec version.

### 4.2 Identify SMB Ports

SMB commonly operates on:

- TCP 445.
- TCP 139 for NetBIOS-based SMB environments.

Check the ports:

```bash
nmap -sV -p 139,445 "$TARGET"
```

### 4.3 SMB Signing

SMB signing helps protect SMB communication against certain message-tampering attacks.

NetExec may display an SMB signing indicator during host identification.

Record the result:

| Property | Result |
|---|---|
| SMB Available | |
| SMB Signing Required | |
| Hostname | |
| Domain/Workgroup | |
| Operating System | |

Do not treat signing configuration as a complete security assessment.

---

## 5. Phase 3 — Enumerate SMB Shares

SMB shares expose named resources hosted by the target.

Examples include:

- Shared folders.
- Administrative shares.
- IPC communication resources.
- Application directories.
- Departmental file shares.

### 5.1 Enumerate Shares with Authorized Credentials

```bash
nxc smb "$TARGET" -u "$USER" -p "$PASS" --shares
```

If the room supplies a domain account:

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares
```

### 5.2 Understand Share Permissions

NetExec may report access information associated with the authenticated account.

| Permission | Meaning |
|---|---|
| READ | The account can read the share |
| WRITE | The account can write to the share |
| READ,WRITE | Both capabilities are available |
| No access | The account cannot access the share |

Actual permissions may depend on both share-level and filesystem-level permissions.

### 5.3 Filter Share Results

Depending on the installed version, NetExec supports share filtering.

For readable shares:

```bash
nxc smb "$TARGET" -u "$USER" -p "$PASS" --shares READ
```

For writable shares:

```bash
nxc smb "$TARGET" -u "$USER" -p "$PASS" --shares WRITE
```

Verify the exact syntax:

```bash
nxc smb --help
```

### 5.4 Share Inventory

| Share | Access | Purpose | Notes |
|---|---|---|---|
| ADMIN$ | | | |
| C$ | | | |
| IPC$ | | | |
| Other | | | |

Do not assume that a share is accessible merely because it appears in the enumeration output.

### 5.5 Optional SMB Client Inspection

If the room authorizes access to a particular share, you can inspect it with `smbclient`.

```bash
smbclient "//$TARGET/<share_name>" -U "$USER"
```

If prompted, enter the supplied lab password.

Inside the SMB client:

```text
ls
pwd
exit
```

Only inspect resources within the room's permitted scope.

---

## 6. Phase 4 — Anonymous and Guest Access Concepts

Some training environments intentionally demonstrate anonymous or guest SMB access.

These are distinct authentication contexts.

| Context | Description |
|---|---|
| Anonymous | Connection without a conventional user identity |
| Guest | Connection using a guest identity |
| Authenticated | Connection using a valid account |

### 6.1 Understand the Difference

A successful connection does not necessarily mean that all shares are readable.

For example:

- SMB may accept a guest connection.
- The guest account may have access to IPC$.
- Other shares may remain inaccessible.
- Directory enumeration may be restricted.

### 6.2 Lab Verification

Only test anonymous or guest access when the room explicitly permits it.

Review the available NetExec options:

```bash
nxc smb --help
```

Document:

- Whether anonymous access was accepted.
- Whether guest access was accepted.
- Which resources were visible.
- Which operations were denied.

Do not expand these checks into credential guessing or repeated authentication attempts.

---

## 7. Phase 5 — Domain and Workgroup Identification

SMB output may expose domain or workgroup information.

### 7.1 Basic Host Identification

```bash
nxc smb "$TARGET"
```

Inspect:

- Hostname.
- Domain name.
- Operating system.
- SMB signing information.

### 7.2 Domain Authentication

If the room provides domain credentials:

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

A successful authentication confirms that the supplied credentials were accepted by the tested service.

It does not automatically prove administrative access.

### 7.3 Local Versus Domain Authentication

NetExec supports a local authentication option for relevant protocols.

Example:

```bash
nxc smb "$TARGET" --local-auth -u "$USER" -p "$PASS"
```

Use the option only when the lab credentials are explicitly identified as local account credentials.

### 7.4 Domain Information Record

| Field | Result |
|---|---|
| Hostname | |
| Domain | |
| Workgroup | |
| Authentication Type | |
| Authentication Result | |
| Operating System | |

---

## 8. Phase 6 — Basic User and Group Enumeration

Some TryHackMe rooms provide Windows domain environments with authorized enumeration credentials.

### 8.1 SMB User Enumeration

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

### 8.2 SMB Group Enumeration

```bash
nxc smb "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 8.3 LDAP User Enumeration

If LDAP is available and authorized credentials are provided:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

### 8.4 LDAP Group Enumeration

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 8.5 LDAP Computer Enumeration

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --computers
```

### 8.6 Compare the Results

| Enumeration Type | SMB | LDAP |
|---|---|---|
| Users | | |
| Groups | | |
| Computers | | |
| Available attributes | | |
| Access limitations | | |

The results may differ because the protocols use different query mechanisms and access permissions.

---

## 9. Phase 7 — LDAP Service Discovery

LDAP is used to access directory information in Active Directory environments.

### 9.1 Identify LDAP Availability

```bash
nmap -sV -p 389,636,3268,3269 "$TARGET"
```

### 9.2 Basic NetExec LDAP Connection

```bash
nxc ldap "$TARGET"
```

If the service is reachable, NetExec may identify domain-related information.

### 9.3 Retrieve Domain SID

With authorized credentials:

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --get-sid
```

### 9.4 Identify Domain Controllers

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --dc-list
```

### 9.5 LDAP Record

| Field | Result |
|---|---|
| LDAP Available | |
| LDAPS Available | |
| Domain Name | |
| Domain SID | |
| Domain Controller | |
| Authentication Result | |

### 9.6 Important Notes

- LDAP availability does not guarantee anonymous directory access.
- LDAPS availability does not prove that TLS is configured securely.
- Authentication success does not mean unrestricted directory access.
- Enumeration options may differ between NetExec releases.

---

## 10. Phase 8 — TryHackMe Room Workflow

The following workflow can be reused for network services and Active Directory rooms.

### Step 1 — Read the Room Instructions

Record:

- Room name.
- Task number.
- Target address.
- Provided credentials.
- Explicit scope restrictions.
- Required answer format.

### Step 2 — Verify Connectivity

```bash
ip route
ping -c 4 "$TARGET"
```

### Step 3 — Discover Services

```bash
nmap -sV "$TARGET"
```

### Step 4 — Investigate Relevant Ports

For SMB:

```bash
nmap -sV -p 139,445 "$TARGET"
```

For LDAP:

```bash
nmap -sV -p 389,636,3268,3269 "$TARGET"
```

For Kerberos:

```bash
nmap -sV -p 88 "$TARGET"
```

### Step 5 — Select NetExec Protocol

```bash
nxc smb "$TARGET"
```

Or:

```bash
nxc ldap "$TARGET"
```

Choose the protocol according to the discovered service.

### Step 6 — Perform Authorized Enumeration

Use only the credentials and permissions provided by the room.

### Step 7 — Record Evidence

Save relevant outputs and record the command that generated each result.

### Step 8 — Answer Room Questions

Use observed evidence rather than assumptions.

### Step 9 — Prepare the Assessment Report

Summarize discovered services, host information, authentication results, and enumeration limitations.

---

## 11. Phase 9 — Practical Lab: SMB Enumeration

### Scenario

You have deployed a TryHackMe machine that exposes SMB.

Your objective is to identify the SMB service and determine what information is available through authorized enumeration.

### Task 1 — Identify SMB

```bash
nmap -sV -p 139,445 "$TARGET"
```

Record:

- Open ports.
- Service names.
- Service versions.

### Task 2 — Identify the Host

```bash
nxc smb "$TARGET"
```

Record:

- Hostname.
- Domain or workgroup.
- Operating system.
- SMB signing status.

### Task 3 — Enumerate Shares

Use the supplied room credentials:

```bash
nxc smb "$TARGET" -u "$USER" -p "$PASS" --shares
```

Record:

- Share names.
- Available permissions.
- Access failures.

### Task 4 — Inspect an Authorized Share

```bash
smbclient "//$TARGET/<share_name>" -U "$USER"
```

Use only the resources permitted by the room.

### Task 5 — Prepare a Summary

Answer:

1. Is SMB available?
2. Which ports expose SMB?
3. What hostname was identified?
4. Is the host associated with a domain or workgroup?
5. Which shares were discovered?
6. Which shares were accessible?
7. What access limitations were observed?

---

## 12. Phase 10 — Practical Lab: Active Directory Enumeration

### Scenario

You have deployed a TryHackMe Active Directory environment.

The room provides a target address, a domain name, and authorized credentials.

Your objective is to collect basic domain information without performing credential attacks or modifying the environment.

### Task 1 — Discover Active Directory Services

```bash
nmap -sV -p 53,88,135,389,445,464,636,3268,3269 "$TARGET"
```

### Task 2 — Identify LDAP

```bash
nxc ldap "$TARGET"
```

### Task 3 — Retrieve Domain Information

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --get-sid
```

### Task 4 — Enumerate Domain Users

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --users
```

### Task 5 — Enumerate Domain Groups

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### Task 6 — Enumerate Computer Accounts

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --computers
```

### Task 7 — Identify Domain Controllers

```bash
nxc ldap "$TARGET" -d "$DOMAIN" -u "$USER" -p "$PASS" --dc-list
```

### Task 8 — Document the Environment

Prepare:

- Domain information.
- Domain Controller information.
- User inventory.
- Group inventory.
- Computer inventory.
- Service inventory.

---

## 13. Phase 11 — Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Target does not respond | Machine not deployed or network issue | Verify room deployment and VPN |
| Ping fails | ICMP filtering | Check relevant TCP services |
| Nmap reports filtered ports | Firewall filtering | Record the result and continue with permitted checks |
| SMB connection fails | SMB unavailable or blocked | Verify TCP 445 and 139 |
| LDAP connection fails | LDAP unavailable or filtered | Check TCP 389 and 636 |
| Authentication fails | Incorrect credentials or account context | Verify the room-provided username and domain |
| Share enumeration fails | Insufficient permissions | Record the access restriction |
| No domain information appears | Standalone host or restricted service | Compare SMB and LDAP evidence |
| NetExec option is unknown | Version differences | Inspect protocol-specific help |
| DNS lookup fails | Resolver configuration issue | Verify the room's network instructions |

### 13.1 Check NetExec Version

```bash
nxc --version
```

### 13.2 Check Protocol Options

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

### 13.3 Check Target Availability

```bash
nmap -Pn -p 445 "$TARGET"
```

Use `-Pn` when host discovery is affected by ICMP filtering.

### 13.4 Check DNS

```bash
cat /etc/resolv.conf
```

```bash
getent hosts "$DOMAIN"
```

---

## 14. Phase 12 — Evidence Collection

A repeatable assessment requires consistent evidence collection.

### 14.1 Suggested Directory Structure

```text
tryhackme-netexec/
├── discovery/
│   ├── nmap-initial.txt
│   └── nmap-services.txt
├── smb/
│   ├── host-identification.txt
│   └── shares.txt
├── ldap/
│   ├── domain-information.txt
│   ├── users.txt
│   ├── groups.txt
│   └── computers.txt
├── notes.md
└── report.md
```

Create the directories:

```bash
mkdir -p tryhackme-netexec/{discovery,smb,ldap}
```

### 14.2 Save Nmap Output

```bash
nmap -sV -oN tryhackme-netexec/discovery/nmap-initial.txt "$TARGET"
```

### 14.3 Capture Terminal Output

For commands that do not provide a dedicated output option, shell redirection can be used.

Example:

```bash
nxc smb "$TARGET" 2>&1 | tee tryhackme-netexec/smb/host-identification.txt
```

For a command containing credentials, avoid saving the command line or password in the report. Prefer an appropriately secured credential-handling method.

### 14.4 Evidence Metadata

Every important finding should include:

| Field | Description |
|---|---|
| Evidence ID | Unique identifier |
| Date | Assessment date |
| Target | Target IP or hostname |
| Protocol | SMB, LDAP, or another service |
| Command | Executed command |
| Result | Observed output |
| Interpretation | What the result means |
| Limitation | What could not be verified |

---

## 15. Phase 13 — Security Observations

Enumeration results can reveal configuration weaknesses, but observations must be interpreted carefully.

### 15.1 SMB Signing

Record whether SMB signing is required.

Do not automatically classify a host as vulnerable solely because signing is not required. Evaluate the actual environment and relevant security requirements.

### 15.2 Share Permissions

Review:

- Unnecessary access.
- Unexpected write permissions.
- Sensitive business data exposure.
- Overly broad access groups.

Do not download or redistribute sensitive information unless the room explicitly authorizes it.

### 15.3 Anonymous Access

Document whether anonymous or guest access is available.

Determine what information is exposed without authentication, if the room permits this test.

### 15.4 LDAP Exposure

Review:

- LDAP availability.
- Anonymous query behavior, if explicitly permitted.
- Directory information visible to the supplied account.
- LDAPS availability.

### 15.5 Authentication Context

Record whether authentication was performed with:

- A local account.
- A domain account.
- A guest account.

Do not interpret a successful login as proof of administrator privileges.

---

## 16. Final Assessment Report Template

```markdown
# TryHackMe NetExec Assessment Report

## 1. Room Information

- Room Name:
- Task:
- Target IP:
- Assessment Date:
- Assessment Environment:
- NetExec Version:

## 2. Scope

- Authorized Target:
- Permitted Services:
- Scope Restrictions:

## 3. Network Discovery

| Port | Service | State | Version |
|---|---|---|---|
| | | | |

## 4. SMB Assessment

- SMB Available:
- Hostname:
- Operating System:
- Domain/Workgroup:
- SMB Signing:
- Authentication Result:

### Share Inventory

| Share | Permission | Notes |
|---|---|---|
| | | |

## 5. LDAP Assessment

- LDAP Available:
- LDAPS Available:
- Domain:
- Domain SID:
- Domain Controller:

### User Enumeration

| Username | Description | Notes |
|---|---|---|
| | | |

### Group Enumeration

| Group | Member Count | Notes |
|---|---:|---|
| | | |

### Computer Enumeration

| Computer | Hostname | Notes |
|---|---|---|
| | | |

## 6. Security Observations

1.
2.
3.

## 7. Evidence

- Nmap output:
- SMB output:
- LDAP output:
- Additional notes:

## 8. Limitations

- Restricted services:
- Authentication limitations:
- Unavailable information:

## 9. Conclusion

Summarize the discovered services, host information,
available directory information, and security observations.
```

---

## 17. Knowledge Check

1. What is the primary purpose of NetExec?
2. Which command performs a basic SMB host identification?
3. Which TCP port is commonly associated with SMB?
4. What is the difference between a domain and a workgroup?
5. What does the `--shares` option do?
6. What does READ access indicate?
7. Why should share-level permissions and filesystem permissions be considered separately?
8. What is LDAP used for?
9. Which port is commonly associated with LDAP?
10. What is the purpose of the `--get-sid` LDAP option?
11. Does successful authentication prove that a user is an administrator?
12. Why should Nmap and NetExec results be compared?
13. Why might a target fail to respond to ping while its SMB service remains accessible?
14. Why should assessment evidence include the exact command and target?

### Suggested Answers

1. It is a network service enumeration and assessment tool supporting multiple protocols.
2. `nxc smb <authorized_target>`.
3. TCP 445.
4. A domain uses centralized directory-based administration; a workgroup is a decentralized peer-based grouping.
5. It enumerates available SMB shares and their access information.
6. The account can read accessible resources in the reported share context.
7. Effective access can depend on both layers of permissions.
8. LDAP provides access to directory information.
9. TCP 389.
10. It retrieves the domain SID.
11. No. Authentication and authorization are different.
12. They provide complementary information about services and host behavior.
13. ICMP may be blocked while TCP services remain available.
14. It makes findings reproducible and verifiable.

---

## 18. Completion Checklist

### Environment Preparation

- [ ] TryHackMe room deployed.
- [ ] Target IP recorded.
- [ ] VPN or AttackBox connectivity verified.
- [ ] Tool versions checked.
- [ ] Scope restrictions reviewed.

### Network Discovery

- [ ] Initial Nmap scan completed.
- [ ] Service versions investigated.
- [ ] Relevant ports identified.
- [ ] Service inventory prepared.

### SMB

- [ ] SMB availability verified.
- [ ] Host information recorded.
- [ ] Domain or workgroup identified.
- [ ] SMB signing observed.
- [ ] Shares enumerated with authorized credentials.
- [ ] Share permissions documented.

### LDAP

- [ ] LDAP availability checked.
- [ ] Domain information recorded.
- [ ] Domain SID retrieved where permitted.
- [ ] Users enumerated where permitted.
- [ ] Groups enumerated where permitted.
- [ ] Computers enumerated where permitted.
- [ ] Domain Controller information recorded.

### Reporting

- [ ] Evidence saved.
- [ ] Commands documented.
- [ ] Findings interpreted.
- [ ] Limitations recorded.
- [ ] Final report completed.
- [ ] Knowledge check completed.

---

## 19. Quick Reference

| Goal | Command |
|---|---|
| NetExec version | `nxc --version` |
| SMB identification | `nxc smb <authorized_target>` |
| LDAP identification | `nxc ldap <authorized_target>` |
| SMB port scan | `nmap -sV -p 139,445 <authorized_target>` |
| LDAP port scan | `nmap -sV -p 389,636 <authorized_target>` |
| SMB share enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --shares` |
| SMB user enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --users` |
| SMB group enumeration | `nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --groups` |
| LDAP user enumeration | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --users` |
| LDAP group enumeration | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --groups` |
| LDAP computer enumeration | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --computers` |
| LDAP Domain SID | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --get-sid` |
| Domain Controller list | `nxc ldap <authorized_target> -u <lab_username> -p '<lab_password>' --dc-list` |
| SMB help | `nxc smb --help` |
| LDAP help | `nxc ldap --help` |

---

## 20. References

- TryHackMe: https://tryhackme.com/
- TryHackMe — Network Services: https://tryhackme.com/room/networkservices
- TryHackMe — Intro to AD Breaching: https://tryhackme.com/room/introductiontoactivedirectorybreaching
- NetExec Documentation: https://www.netexec.wiki/
- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — SMB Enumeration: https://www.netexec.wiki/smb-protocol/enumeration
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- Kali Linux NetExec Documentation: https://www.kali.org/tools/netexec/
- Nmap Reference Guide: https://nmap.org/book/man.html

Command availability and syntax may vary between NetExec versions. Always verify protocol-specific help before running commands.

---

**Lab 28 Complete — TryHackMe NetExec**

You have completed a structured NetExec workflow for TryHackMe environments.

You can now prepare a lab environment, identify network services, investigate SMB and LDAP, enumerate authorized information, and document your findings.

The next lab combines network discovery and service enumeration in a general CTF environment.