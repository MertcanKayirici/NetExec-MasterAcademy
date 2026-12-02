# Lab 06 — SMB Enumeration

> **NetExec Master Academy**  
> **Part:** 02 — Enumeration  
> **Protocol:** SMB  
> **Level:** Beginner → Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Identify SMB hosts, inspect exposed information, and understand the security configuration of authorized Windows systems.

---

## 1. Lab Objectives

In this lab, you will learn how to use NetExec to enumerate SMB services.

By the end of this lab, you should understand:

- How SMB enumeration works.
- How to identify accessible SMB hosts.
- How to inspect SMB server information.
- How to identify SMB signing configuration.
- How to test anonymous and guest access.
- How to inspect SMB shares.
- How to interpret enumeration results.
- How to document findings.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| SMB host discovery | Identify responding SMB hosts |
| Server identification | Obtain hostname, domain, and OS information when exposed |
| SMB configuration | Understand signing information |
| Anonymous access | Determine whether anonymous authentication is permitted |
| Guest access | Determine whether guest access is permitted |
| Share enumeration | Identify available shares and access levels |
| Result analysis | Document relevant security observations |

---

## 2. SMB Fundamentals

**Server Message Block (SMB)** is a network protocol commonly used by Windows systems for file sharing, printer sharing, and other network services.

SMB is frequently used in Windows networks and Active Directory environments.

### Common SMB Ports

| Port | Protocol | Description |
|---|---|---|
| TCP 445 | SMB over TCP | Modern direct-hosted SMB |
| TCP 139 | NetBIOS Session Service | Legacy SMB transport |
| UDP 137 | NetBIOS Name Service | NetBIOS name resolution |
| UDP 138 | NetBIOS Datagram Service | NetBIOS datagrams |

For modern Windows environments, TCP 445 is the primary SMB port to investigate.

### SMB Enumeration Workflow

```text
Target Identification
        |
        v
SMB Connectivity Check
        |
        v
Server Information
        |
        v
SMB Signing Inspection
        |
        v
Anonymous / Guest Access
        |
        v
Share Enumeration
        |
        v
Access Permission Analysis
        |
        v
Documentation
```

---

## 3. Command Structure

NetExec uses the following general structure:

```bash
nxc smb <target> [authentication options] [enumeration options]
```

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `smb` | Select SMB protocol |
| `<target>` | Authorized target address or range |
| `-u` | Username |
| `-p` | Password |
| `-d` | Domain |
| `--shares` | Enumerate SMB shares |
| `--help` | Display available options |

Always check the options supported by your installed version:

```bash
nxc smb --help
```

---

## 4. SMB Host Discovery

The first step is to identify systems responding to SMB requests.

### 4.1 Single Target

```bash
nxc smb <authorized_target>
```

Example using a documentation-only address:

```bash
nxc smb 192.0.2.10
```

### 4.2 Multiple Targets

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### 4.3 CIDR Range

```bash
nxc smb <authorized_target_range>
```

Example:

```bash
nxc smb 192.0.2.0/28
```

Only use ranges explicitly assigned to your lab.

### 4.4 Target File

Create a file containing authorized target addresses:

```text
192.0.2.10
192.0.2.11
192.0.2.12
```

Run:

```bash
nxc smb targets.txt
```

### What to Observe

- Which hosts respond?
- Which hosts expose SMB?
- What hostname is returned?
- Is domain information available?
- Is operating system information available?
- Is SMB signing reported?

### Important Distinction

A host responding to an SMB connection test does not automatically mean that you have authenticated access to that host.

---

## 5. Server Information Enumeration

A basic SMB connection can reveal information about the remote server.

```bash
nxc smb <authorized_target>
```

Depending on the target configuration and NetExec version, output may include:

| Information | Description |
|---|---|
| IP address | Target address |
| Hostname | Remote computer name |
| Domain | Workgroup or domain context |
| Operating system | Detected OS information |
| SMB dialect | Negotiated SMB protocol version, when reported |
| Signing | SMB signing configuration |
| Authentication result | Whether supplied credentials were accepted |

### Analysis Questions

1. Does the target belong to a domain or workgroup?
2. Is the operating system information available?
3. Is SMB signing required?
4. Does the output indicate a successful connection?
5. Which details are missing?

Do not assume that missing information indicates a vulnerability. It may simply be unavailable to the current connection.

---

## 6. SMB Signing Inspection

SMB signing provides message integrity protection by using cryptographic signatures.

It helps protect SMB communication against certain message tampering and relay scenarios.

### Why SMB Signing Matters

SMB signing requirements are important when evaluating Windows network security.

| Configuration | General Meaning |
|---|---|
| Signing required | SMB messages must be signed |
| Signing enabled but not required | Signing is supported but not necessarily mandatory |
| Signing not supported | The server does not advertise signing support |

### Basic Inspection

```bash
nxc smb <authorized_target>
```

Inspect the SMB signing information in the output.

### Example Interpretation

```text
SMB 192.0.2.10 445 LAB-DC01 Windows Server
signing:True
```

This is an illustrative output format. Interpret the actual output produced by your NetExec version.

**Important:** A signing configuration that is not required can increase exposure to certain SMB relay scenarios, but it does not independently prove that an attack is possible. Other environmental conditions and protections matter.

---

## 7. Anonymous / Null Session Enumeration

A null session is an SMB connection that attempts to authenticate without providing a username or password.

Some Windows configurations restrict anonymous access. Others may expose limited information.

### 7.1 Test Null Authentication

Only perform this test against an authorized lab target:

```bash
nxc smb <authorized_target> -u '' -p ''
```

### 7.2 Interpret the Result

| Result | Interpretation |
|---|---|
| Authentication successful | The target accepted the supplied empty credentials |
| Authentication failed | The target rejected the attempt |
| Connection error | The SMB service could not be reached or negotiated |
| Access denied | Authentication or connection succeeded far enough to encounter an authorization restriction |

A successful null authentication does not mean every SMB resource is accessible.

### 7.3 Null Session Share Enumeration

If the lab explicitly permits anonymous share inspection:

```bash
nxc smb <authorized_target> -u '' -p '' --shares
```

Record:

- Share names
- Share descriptions
- Reported access levels
- Whether anonymous access is restricted

### Security Note

Do not interpret null authentication as an invitation to access sensitive files. Keep testing within the defined exercise scope.

---

## 8. Guest Access Enumeration

Guest access is different from null authentication.

A guest account is an account context that may be used when a server permits guest access.

### Test Guest Authentication

Use the dedicated lab configuration and the credentials provided for the exercise:

```bash
nxc smb <authorized_target> -u '<lab_username>' -p '<lab_password>'
```

If your lab administrator has explicitly configured a guest account, use those lab-provided credentials.

### Null vs Guest

| Feature | Null Session | Guest Access |
|---|---|---|
| Username | Empty | Guest account context |
| Password | Empty | Depends on configuration |
| Authentication context | Anonymous | Guest |
| Permissions | Server-dependent | Guest account permissions |
| Security concern | Unintended anonymous exposure | Excessive guest permissions |

Do not assume that a successful null session and successful guest authentication are equivalent.

---

## 9. SMB Share Enumeration

SMB shares expose network resources such as folders, administrative resources, and shared application data.

Share enumeration helps determine which resources exist and what access the authenticated account has.

### 9.1 Enumerate Shares with Credentials

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 9.2 Domain Authentication

```bash
nxc smb <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### 9.3 Local Account Authentication

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--local-auth \
--shares
```

Use `--local-auth` when the account belongs to the target machine rather than the domain.

### 9.4 Filter Share Results

Readable shares:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ
```

Writable shares:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares WRITE
```

Readable and writable shares:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ,WRITE
```

The exact filtering syntax should be verified using your installed version's help output.

### 9.5 Common Share Names

| Share | Typical Purpose |
|---|---|
| `ADMIN$` | Remote administrative resource |
| `C$` | Administrative access to the C: drive |
| `IPC$` | Inter-process communication |
| `NETLOGON` | Domain logon scripts and related resources |
| `SYSVOL` | Domain policies and scripts |

The presence of a share does not mean that the current account can access it.

### 9.6 Access Level Interpretation

| Access | Meaning |
|---|---|
| READ | The account can read the share |
| WRITE | The account can write to the share |
| READ,WRITE | Both read and write access are reported |
| NO ACCESS | The account cannot access the share |

**Assessment note:** A writable share deserves investigation because inappropriate write permissions may create integrity or security risks. Do not modify files during this lab.

---

## 10. SMB Enumeration Without Credentials vs With Credentials

The amount of information available depends on server configuration and account permissions.

| Enumeration | Without Credentials | With Authorized Credentials |
|---|---|---|
| SMB connectivity | Often possible | Possible |
| Basic server information | May be available | May be available |
| Signing information | Often reported | Often reported |
| Anonymous access | Can be tested | Not applicable to the same authentication context |
| Share listing | Configuration-dependent | Permission-dependent |
| Share access levels | Limited | More complete |
| Domain information | May be limited | Depends on account permissions |

### Practical Comparison

First, perform a basic connection check:

```bash
nxc smb <authorized_target>
```

Then test with authorized credentials:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

Finally, enumerate shares:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

Compare the information returned by each command.

---

## 11. Practical Exercises

All exercises must use your isolated lab environment.

### Exercise 01 — SMB Connectivity

**Objective:** Identify an SMB-enabled target.

```bash
nxc smb <authorized_target>
```

Record:

- Target IP
- Hostname
- Operating system information
- SMB signing information
- Connection result

### Exercise 02 — Network Enumeration

**Objective:** Identify SMB hosts in your assigned lab range.

```bash
nxc smb <authorized_target_range>
```

Record:

- Number of responding hosts
- Hostnames
- Available SMB information
- Hosts that did not respond

### Exercise 03 — Signing Analysis

**Objective:** Inspect SMB signing configuration.

```bash
nxc smb <authorized_target>
```

Answer:

1. Is signing reported?
2. Is it required?
3. What does the configuration mean?
4. What additional information would be needed before assessing relay exposure?

### Exercise 04 — Null Session Test

**Objective:** Understand anonymous SMB authentication.

```bash
nxc smb <authorized_target> -u '' -p ''
```

Record:

- Authentication result
- Error message, if any
- Whether anonymous share enumeration is permitted

### Exercise 05 — Share Enumeration

**Objective:** Identify accessible SMB shares.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

Record:

- Share name
- Access level
- Description
- Security observations

### Exercise 06 — Share Permission Analysis

**Objective:** Compare reported read and write permissions.

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares READ
```

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares WRITE
```

Answer:

1. Which shares are readable?
2. Which shares are writable?
3. Are any permissions broader than expected?
4. What remediation would you recommend?

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Connection timeout | Network path unavailable | Verify lab network and target address |
| Connection refused | SMB service not listening | Check TCP 445 on the target |
| Authentication failed | Incorrect credentials or account context | Verify credentials and domain |
| No share information | Insufficient permissions | Verify account access |
| Null session rejected | Anonymous access disabled | Record the result |
| Guest access denied | Guest access disabled | Verify target configuration |
| Inconsistent output | Version or environment differences | Check `nxc smb --help` |
| Hostname missing | Name resolution or server configuration | Verify DNS and target configuration |

### Basic Connectivity Check

```bash
ping <authorized_target>
```

Check TCP 445:

```bash
nc -vz <authorized_target> 445
```

Check NetExec options:

```bash
nxc smb --help
```

A failed ping does not necessarily mean that the SMB service is unavailable. ICMP may be filtered independently of TCP 445.

---

## 13. Recommended Enumeration Workflow

Use this workflow when performing a basic SMB assessment.

```text
1. Confirm assessment scope
          |
          v
2. Identify authorized SMB targets
          |
          v
3. Check basic SMB connectivity
          |
          v
4. Record server information
          |
          v
5. Inspect signing configuration
          |
          v
6. Test anonymous access if authorized
          |
          v
7. Authenticate using lab credentials
          |
          v
8. Enumerate SMB shares
          |
          v
9. Analyze access permissions
          |
          v
10. Document findings
```

### Suggested Evidence Structure

```text
evidence/
└── lab-06-smb-enumeration/
    ├── 01-connectivity.txt
    ├── 02-server-information.txt
    ├── 03-signing-analysis.txt
    ├── 04-anonymous-access.txt
    ├── 05-share-enumeration.txt
    └── findings.md
```

Do not store reusable credentials or authentication secrets in evidence files.

---

## 14. Security Recommendations

| Finding | Recommended Action |
|---|---|
| Unnecessary SMB exposure | Restrict SMB access through network controls |
| SMB signing not required | Enforce signing according to environment compatibility requirements |
| Anonymous access enabled unnecessarily | Disable unnecessary anonymous access |
| Guest access enabled unnecessarily | Disable guest access |
| Excessive share permissions | Apply least-privilege access controls |
| Broad write permissions | Restrict write access to authorized groups |
| Administrative shares exposed beyond intended scope | Restrict network access and administrative privileges |

Recommendations should be based on verified configuration and organizational requirements.

---

## 15. Knowledge Check

Answer the following questions.

1. What is SMB?
2. Which TCP port is primarily used by modern SMB?
3. What information can a basic NetExec SMB connection reveal?
4. What is SMB signing?
5. What is the difference between signing being enabled and required?
6. What is a null session?
7. How does guest authentication differ from null authentication?
8. What does the `--shares` option do?
9. What is the difference between READ and WRITE access?
10. Why does the presence of `ADMIN$` not automatically indicate a vulnerability?
11. Why should share permissions be reviewed?
12. What is the difference between connectivity and authentication?

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Basic SMB check | `nxc smb <target>` |
| Multiple targets | `nxc smb <target1> <target2>` |
| CIDR range | `nxc smb <range>` |
| Target file | `nxc smb targets.txt` |
| SMB help | `nxc smb --help` |
| Null authentication test | `nxc smb <target> -u '' -p ''` |
| Share enumeration | `nxc smb <target> -u <user> -p '<pass>' --shares` |
| Domain share enumeration | `nxc smb <target> -d <domain> -u <user> -p '<pass>' --shares` |
| Local authentication | `nxc smb <target> -u <user> -p '<pass>' --local-auth --shares` |
| Readable shares | `nxc smb <target> -u <user> -p '<pass>' --shares READ` |
| Writable shares | `nxc smb <target> -u <user> -p '<pass>' --shares WRITE` |

---

## 17. Lab Completion Checklist

```text
[ ] Understand SMB fundamentals.
[ ] Identify SMB-related ports.
[ ] Perform a basic SMB connection test.
[ ] Enumerate multiple authorized targets.
[ ] Interpret server information.
[ ] Inspect SMB signing information.
[ ] Understand null session authentication.
[ ] Understand guest authentication.
[ ] Enumerate SMB shares.
[ ] Identify reported READ permissions.
[ ] Identify reported WRITE permissions.
[ ] Compare anonymous and authenticated results.
[ ] Document findings.
[ ] Complete the knowledge check.
```

### Lab Report

| Field | Value |
|---|---|
| Lab | 06 — SMB Enumeration |
| Target | |
| Protocol | SMB |
| Connection Result | |
| Hostname | |
| Operating System | |
| Signing Configuration | |
| Anonymous Access | |
| Guest Access | |
| Discovered Shares | |
| Readable Shares | |
| Writable Shares | |
| Security Observations | |
| Recommended Actions | |

---

## 18. References

- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec Wiki — SMB Protocol](https://www.netexec.wiki/smb-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Kali Linux — NetExec](https://www.kali.org/tools/netexec/)

---

**Lab 06 Complete — SMB Enumeration**

**Next Lab:** `07_Share_Enumeration.md`

The next lab focuses specifically on SMB shares, their permissions, and how to analyze accessible resources in greater detail.