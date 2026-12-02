# 28. SMB Enumeration

## 1. Overview

Server Message Block (SMB) is a network protocol commonly used by Windows systems for file sharing, printer sharing, and other network services.

SMB enumeration is the process of collecting information from systems that expose SMB services.

NetExec provides several SMB enumeration capabilities that help identify:

- Live SMB hosts.
- Hostnames and operating system information.
- Active Directory domain information.
- SMB signing configuration.
- SMBv1 support.
- Anonymous and guest authentication behavior.
- Available network shares.
- Users, groups, and logged-on sessions.

This lesson introduces the SMB enumeration workflow and explains how to interpret its results.

Detailed share, user, group, and session enumeration will be covered in later lessons.

All commands are intended for authorized lab environments.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of SMB enumeration.
2. Identify systems exposing SMB services.
3. Understand NetExec SMB discovery output.
4. Interpret hostname, domain, and operating system information.
5. Understand SMB signing and SMBv1 indicators.
6. Test anonymous and guest authentication in an authorized lab.
7. Identify the purpose of SMB share enumeration.
8. Build a basic SMB enumeration workflow.
9. Recognize common SMB enumeration limitations.

---

## 3. Understanding SMB Enumeration

### 3.1 What Is SMB?

SMB is a network file-sharing protocol used primarily in Windows environments.

It allows systems to:

- Access shared folders.
- Transfer files.
- Communicate with shared printers.
- Access named pipes.
- Perform certain remote management operations.

SMB commonly uses TCP port 445.

Older environments may also use NetBIOS over TCP/IP, which traditionally involves ports 137, 138, and 139.

### 3.2 Why Is SMB Enumeration Important?

SMB can expose useful information about a Windows environment.

For example, an SMB service may reveal:

```text
Hostname: WS01
Operating System: Windows 10
Domain: CORP
SMB Signing: Required
SMBv1: Disabled
```

This information helps build an understanding of the target environment.

SMB enumeration can help answer questions such as:

- Which hosts expose SMB?
- Which systems appear to be domain controllers?
- Which operating systems are present?
- Is SMB signing enabled?
- Is SMBv1 supported?
- Are anonymous connections permitted?
- Which shares are accessible?

### 3.3 Enumeration vs Authentication

These concepts are related but different.

| Concept | Meaning |
|---|---|
| Discovery | Identifying systems that expose SMB |
| Enumeration | Collecting information from those systems |
| Authentication | Verifying an identity |
| Authorization | Determining what that identity can access |

Some SMB information can be collected without valid credentials. Other information requires authentication or elevated privileges.

---

## 4. SMB Enumeration Architecture

A simplified workflow:

```text
+----------------------+
| NetExec Client       |
+----------------------+
           |
           | SMB connection
           v
+----------------------+
| Target TCP Port 445  |
+----------------------+
           |
           | SMB negotiation
           v
+----------------------+
| SMB Server           |
+----------------------+
           |
           | Server information
           v
+----------------------+
| Enumeration Results  |
+----------------------+
           |
           v
+----------------------+
| Analysis and Report  |
+----------------------+
```

The information returned depends on the SMB server, protocol negotiation, authentication context, and access permissions.

---

## 5. Basic SMB Host Discovery

One of the simplest NetExec SMB commands is:

```bash
nxc smb <authorized_target>
```

For an authorized lab subnet:

```bash
nxc smb <authorized_lab_subnet>
```

Example:

```bash
nxc smb 192.0.2.0/24
```

The address range above is an example documentation network. Replace it with a subnet you are authorized to assess.

### 5.1 What Does This Command Do?

NetExec attempts to connect to SMB services on the specified targets and collect available host information.

The results may include:

- Target IP address.
- SMB port.
- Hostname.
- Operating system information.
- Domain or workgroup.
- SMB signing status.
- SMBv1 support.

### 5.2 Example Output

```text
SMB  192.0.2.10  445  DC01
[*] Windows Server
    (name:DC01)
    (domain:CORP)
    (signing:True)
    (SMBv1:False)
```

This is illustrative output. Actual operating system details and formatting depend on the target and NetExec version.

### 5.3 Understanding the Output

| Field | Meaning |
|---|---|
| SMB | Protocol being used |
| 192.0.2.10 | Target IP address |
| 445 | SMB TCP port |
| DC01 | Target hostname |
| Windows Server | Reported operating system information |
| name:DC01 | Server name |
| domain:CORP | Reported domain or workgroup context |
| signing:True | SMB signing is indicated as enabled or required by the reported result |
| SMBv1:False | SMBv1 is not reported as supported |

Do not assume that every field will always be available.

---

## 6. Understanding SMB Signing

SMB signing is a security mechanism that helps protect SMB communications against certain message-tampering and relay-related attacks.

### 6.1 What Is SMB Signing?

SMB signing uses cryptographic signatures to help verify the integrity and authenticity of SMB messages.

It helps prevent an intermediary from silently modifying SMB messages during communication.

### 6.2 Why Is It Important?

SMB signing configuration is relevant when evaluating the security posture of Windows environments.

A system that does not require SMB signing may be exposed to certain relay attack scenarios, depending on other network and authentication protections.

However, the absence of required signing alone does not prove that an attack is possible.

### 6.3 Interpreting the Signing Indicator

NetExec may display:

```text
(signing:True)
```

or:

```text
(signing:False)
```

Interpretation:

| Result | General Meaning |
|---|---|
| `True` | Signing is reported as enabled or required |
| `False` | Signing is not reported as required |

The exact distinction between signing being supported, enabled, and required depends on the SMB negotiation and the information exposed by the implementation.

### 6.4 Security Assessment

When documenting SMB signing:

1. Record the target.
2. Record the reported signing status.
3. Confirm the result with an appropriate independent assessment.
4. Consider other protections, such as Extended Protection and authentication configuration.
5. Avoid declaring a host vulnerable based only on one indicator.

---

## 7. Understanding SMBv1

SMBv1 is an older version of the SMB protocol.

Modern Windows environments should generally avoid SMBv1 because it is obsolete and has a history of serious security weaknesses.

### 7.1 Why SMBv1 Matters

SMBv1 has several security and compatibility limitations compared with modern SMB versions.

Its presence can indicate legacy configuration that deserves further investigation.

### 7.2 NetExec Indicator

Example:

```text
(SMBv1:True)
```

This indicates that SMBv1 support was reported during the SMB assessment.

Example:

```text
(SMBv1:False)
```

This indicates that SMBv1 was not reported as supported.

### 7.3 SMBv1 Assessment

| Result | Assessment |
|---|---|
| SMBv1:True | Investigate why legacy SMB support is enabled |
| SMBv1:False | SMBv1 was not reported as supported |

Do not confuse SMBv1 support with the SMB version actually selected for a particular connection.

---

## 8. Anonymous and Null Session Enumeration

A null session is an SMB connection attempt that uses empty username and password values.

Some Windows environments restrict anonymous access. Others may expose limited information through unauthenticated connections.

### 8.1 Testing a Null Session

For an authorized lab target:

```bash
nxc smb <authorized_target> -u '' -p ''
```

This attempts an SMB connection using empty credentials.

### 8.2 Testing Anonymous Share Enumeration

```bash
nxc smb <authorized_target> \
    -u '' \
    -p '' \
    --shares
```

This attempts to enumerate shares using the anonymous authentication context.

### 8.3 Other Enumeration Options

The NetExec SMB documentation also demonstrates these options with empty credentials:

```bash
nxc smb <authorized_target> -u '' -p '' --users
```

```bash
nxc smb <authorized_target> -u '' -p '' --groups
```

```bash
nxc smb <authorized_target> -u '' -p '' --pass-pol
```

The returned information depends on the target's anonymous access configuration.

These options are introduced here; detailed user, group, and password-policy enumeration will be covered in later lessons.

### 8.4 Null Session vs Guest Authentication

These are not interchangeable concepts.

| Feature | Null Session | Guest Authentication |
|---|---|---|
| Credentials | Empty username and password | Guest account context |
| Identity | Anonymous or null session | Guest identity |
| Permissions | Server-dependent | Server-dependent |
| Security configuration | Anonymous access policies | Guest account and access policies |

A failed null session does not prove that guest authentication is unavailable.

---

## 9. Guest Authentication

Some SMB environments permit guest access.

Guest authentication may provide limited access to shared resources without a normal user account.

### 9.1 Why Test Guest Access?

Guest access may expose:

- Public shares.
- Readable files.
- Organization information.
- Unintended shared resources.

The exact information available depends on the server configuration.

### 9.2 Security Considerations

Guest access should be restricted unless there is a clear operational requirement.

During an authorized assessment, document:

- Whether guest authentication succeeds.
- Which resources are exposed.
- Whether access is read-only or writable.
- Whether sensitive information is accessible.

Do not assume that successful guest authentication grants access to all shares.

---

## 10. SMB Share Enumeration

SMB servers can expose shared directories and resources.

Examples include:

```text
ADMIN$
C$
IPC$
Public
Shared
Documents
Backups
```

NetExec provides the `--shares` option.

### 10.1 Basic Share Enumeration

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

### 10.2 Filter Readable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ
```

### 10.3 Filter Writable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares WRITE
```

### 10.4 Filter Readable and Writable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares READ,WRITE
```

The `--shares` option and its access filters are documented by NetExec.

A dedicated explanation of share permissions and access analysis is provided in Lesson 29.

---

## 11. Authentication Context During Enumeration

SMB enumeration can be performed with different authentication contexts.

### 11.1 Authenticated Enumeration

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>'
```

This attempts to authenticate using the supplied credentials.

### 11.2 Domain Authentication

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    -d '<lab_domain>'
```

This supplies the domain context.

### 11.3 Local Authentication

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --local-auth
```

This requests local authentication.

### 11.4 Authentication Context Matters

The same username and password can produce different results depending on whether the account is:

- A domain account.
- A local account.
- A guest account.
- An anonymous identity.

Always document the authentication context used during enumeration.

---

## 12. SMB Enumeration Workflow

A structured workflow makes results easier to interpret.

### Step 1: Discover SMB Hosts

```bash
nxc smb <authorized_lab_subnet>
```

Record the systems that respond.

### Step 2: Identify Host Information

Review:

- IP address.
- Hostname.
- Operating system.
- Domain.
- SMB signing.
- SMBv1.

### Step 3: Test Anonymous Access

```bash
nxc smb <authorized_target> -u '' -p ''
```

Record whether the connection is accepted.

### Step 4: Test Authorized Credentials

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>'
```

### Step 5: Enumerate Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

### Step 6: Record Findings

Create a structured assessment record.

Example:

| Field | Result |
|---|---|
| Target | 192.0.2.10 |
| Hostname | DC01 |
| Domain | CORP |
| Operating System | Windows Server |
| SMB Port | 445 |
| Signing | True |
| SMBv1 | False |
| Anonymous Access | Not tested |
| Authenticated Access | Successful |
| Shares | Enumerated |

Do not record passwords or hashes in reports.

---

## 13. Common SMB Enumeration Problems

| Problem | Possible Cause | What to Check |
|---|---|---|
| No hosts returned | No SMB service available | Target range and TCP 445 |
| Connection timeout | Firewall or network filtering | Network reachability |
| Connection refused | SMB service unavailable | Target service configuration |
| Authentication failure | Incorrect credentials | Account and password |
| Access denied | Insufficient permissions | Account authorization |
| No share information | Enumeration restricted | SMB access policy |
| Missing OS details | Limited server information | Target configuration |
| Null session rejected | Anonymous access disabled | Server security policy |
| Inconsistent results | Different authentication contexts | Credential and domain settings |

### 13.1 Basic Troubleshooting

Check whether the target is reachable:

```bash
ping <authorized_target>
```

Check whether TCP port 445 is reachable:

```bash
nc -zv <authorized_target> 445
```

Review the protocol options:

```bash
nxc smb --help
```

Remember that a failed ping does not necessarily mean the target is offline. ICMP traffic may be blocked.

---

## 14. Practical Examples

All examples use authorized lab placeholders.

### Example 1: Discover SMB Hosts

```bash
nxc smb <authorized_lab_subnet>
```

Objective:

- Identify systems exposing SMB.
- Collect basic server information.
- Record the returned host details.

### Example 2: Inspect a Single Host

```bash
nxc smb <authorized_target>
```

Objective:

- Identify the hostname.
- Observe the domain.
- Inspect SMB signing and SMBv1 indicators.

### Example 3: Test Null Session

```bash
nxc smb <authorized_target> \
    -u '' \
    -p ''
```

Objective:

- Test whether anonymous SMB authentication is accepted.
- Record the result.

### Example 4: Enumerate Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares
```

Objective:

- Identify available shares.
- Observe access information.
- Record readable and writable permissions where reported.

### Example 5: Filter Writable Shares

```bash
nxc smb <authorized_target> \
    -u '<lab_username>' \
    -p '<lab_password>' \
    --shares WRITE
```

Objective:

- Identify shares reported as writable for the supplied account.
- Document the result without modifying any files.

---

## 15. Practical Exercises

### Exercise 1: SMB Host Discovery

Given:

```text
Authorized subnet: <authorized_lab_subnet>
```

Write a command that discovers SMB hosts within the subnet.

### Exercise 2: Interpret SMB Output

Analyze:

```text
SMB  192.0.2.10  445  DC01
[*] Windows Server
    (name:DC01)
    (domain:CORP)
    (signing:True)
    (SMBv1:False)
```

Answer:

1. What is the hostname?
2. Which port is being used?
3. What domain is reported?
4. What does `signing:True` indicate?
5. Is SMBv1 reported as supported?

### Exercise 3: Null Session

Write a NetExec command that attempts a null session against an authorized target.

Explain why a successful null session does not automatically mean unrestricted access.

### Exercise 4: Share Enumeration

Write a command that enumerates SMB shares using authorized credentials.

### Exercise 5: Writable Share Filtering

Modify your previous command to display only shares reported as writable.

### Exercise 6: Security Assessment

Given:

```text
Hostname: WS01
SMB Signing: False
SMBv1: True
```

Write a short security assessment explaining why these findings deserve investigation.

Do not automatically classify the host as exploitable.

### Exercise 7: Build an Enumeration Report

Create a report containing:

- Target IP.
- Hostname.
- Operating system.
- Domain.
- SMB port.
- Signing status.
- SMBv1 status.
- Authentication result.
- Share enumeration result.

Do not include sensitive credentials.

---

## 16. Knowledge Check

**Question 1**

Which TCP port is commonly used by modern SMB?

A. 21  
B. 22  
C. 445  
D. 3389  

**Question 2**

Which NetExec command performs basic SMB host discovery?

A. `nxc smb <target>`  
B. `nxc ldap <target>`  
C. `nxc ssh <target>`  
D. `nxc rdp <target>`  

**Question 3**

What does the `--shares` option do?

A. Creates a new share  
B. Enumerates SMB shares and access information  
C. Deletes shared folders  
D. Changes user passwords  

**Question 4**

What is the purpose of SMB signing?

A. Improving screen resolution  
B. Protecting SMB message integrity  
C. Assigning IP addresses  
D. Managing domain users  

**Question 5**

What does `SMBv1:True` indicate?

A. SMBv1 is reported as supported  
B. SMBv1 is disabled  
C. SMB signing is required  
D. The host is a domain controller  

**Question 6**

What is a null session?

A. A connection using an empty username and password  
B. A connection using a Domain Admin account  
C. A Kerberos service ticket  
D. A local administrator session  

**Question 7**

Does a successful null session guarantee access to every SMB share?

A. Yes  
B. No  

**Question 8**

Does SMB signing being reported as disabled automatically prove that a relay attack is possible?

A. Yes  
B. No  

---

## 17. Answer Key

| Question | Answer | Explanation |
|---|---|---|
| 1 | C | TCP 445 is the common SMB port. |
| 2 | A | Basic SMB discovery uses `nxc smb <target>`. |
| 3 | B | `--shares` enumerates shares and access information. |
| 4 | B | SMB signing helps protect message integrity. |
| 5 | A | The indicator reports SMBv1 support. |
| 6 | A | A null session uses empty credentials. |
| 7 | B | Access depends on server permissions and security configuration. |
| 8 | B | Other conditions and protections affect relay attack feasibility. |

---

## 18. Key Takeaways

- SMB is commonly used for Windows file and resource sharing.
- TCP port 445 is the primary modern SMB port.
- NetExec can discover SMB hosts and collect server information.
- Hostname, domain, operating system, signing, and SMBv1 indicators help characterize targets.
- SMB signing helps protect message integrity.
- SMBv1 is a legacy protocol that should generally be disabled.
- Null sessions use empty credentials.
- Guest authentication and anonymous access are different concepts.
- The `--shares` option enumerates SMB shares and access information.
- Authentication success does not guarantee access to every resource.
- Enumeration findings must be interpreted in their security context.

---

## 19. Next Lesson

**Lesson 29 — Share Enumeration**

In the next lesson, we will examine SMB shares in greater detail:

- What SMB shares are.
- Administrative and standard shares.
- Share permissions.
- Read and write access.
- NetExec's `--shares` option.
- Filtering readable and writable shares.
- Understanding share enumeration output.
- Practical share assessment workflows.

---

## 20. References

1. NetExec Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Wiki — Enumerate Hosts  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-hosts

3. NetExec Wiki — Enumerate Null Sessions  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-null-sessions

4. NetExec Wiki — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

5. NetExec Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

6. Microsoft Learn — Server Message Block (SMB)  
   https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview

---

## NetExec Master Academy

**Part 04 — Advanced Usage**

Previous Lesson: 27 — Local Authentication  
Current Lesson: 28 — SMB Enumeration  
Next Lesson: 29 — Share Enumeration

*Learn systematically. Practice responsibly. Understand before executing.*