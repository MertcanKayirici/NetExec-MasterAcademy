# Lesson 40 — First NetExec Connection

**Part:** 05 — Practical Labs  
**Level:** Beginner  
**Tool:** NetExec (NXC)  
**Focus:** First Connection, SMB, Target Identification, Output Interpretation

---

## 1. Overview

In this lesson, we will establish our first connection using NetExec.

In the previous lesson, we prepared the laboratory environment and installed NetExec. Now we will use that environment to communicate with an authorized Windows target.

Our first protocol will be SMB (Server Message Block).

SMB is commonly used for Windows file sharing, printer sharing, and communication with Windows network services.

We will examine:

1. NetExec command structure.
2. Target identification.
3. Basic SMB connection.
4. NetExec output.
5. Connection failures.
6. Authentication versus connectivity.
7. Saving connection results.

The objective is to understand what happens when NetExec communicates with a target.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Construct a basic NetExec command.
- Select the SMB protocol.
- Specify an authorized target.
- Establish a basic SMB connection.
- Interpret common NetExec output markers.
- Identify hostname and operating system information when available.
- Distinguish connection failures from authentication failures.
- Save command output for later analysis.

---

## 3. Understanding the NetExec Command Structure

NetExec commands follow a general structure:

```bash
nxc <protocol> <target> [options]
```

Let's examine each component.

| Component | Meaning |
|---|---|
| `nxc` | NetExec executable |
| `<protocol>` | Protocol to use |
| `<target>` | Destination host or target list |
| `[options]` | Additional configuration |

### Example

```bash
nxc smb <authorized_target>
```

This command instructs NetExec to:

1. Start the NetExec application.
2. Select the SMB protocol.
3. Connect to the specified target.
4. Display the information obtained from the connection.

No username or password is supplied in this example.

### Understanding protocol selection

The protocol determines how NetExec communicates with the target.

Examples:

```bash
nxc smb <authorized_target>
```

```bash
nxc ldap <authorized_target>
```

```bash
nxc winrm <authorized_target>
```

```bash
nxc ssh <authorized_target>
```

Each protocol has different connection requirements and available operations.

---

## 4. Preparing the First Target

Before executing the command, we need an authorized target.

For this exercise, use the Windows machine prepared in Lesson 39.

### 4.1 Identify the target IP address

On the Windows target, open PowerShell:

```powershell
ipconfig
```

Find the IPv4 address belonging to the isolated laboratory network.

Example:

```text
IPv4 Address: 192.168.56.20
```

This is an illustrative address. Use your actual laboratory IP.

### 4.2 Check the operator IP address

On the Linux operator machine:

```bash
ip addr
```

Example:

```text
192.168.56.10
```

### 4.3 Test basic connectivity

From Linux:

```bash
ping <authorized_target>
```

Example:

```bash
ping 192.168.56.20
```

If ICMP communication succeeds, the two machines can exchange ping packets.

However, remember:

**Ping success does not guarantee SMB availability.**

ICMP and SMB are different network services.

### 4.4 Check SMB service availability

SMB commonly uses TCP port 445.

You can check the port using Netcat:

```bash
nc -vz <authorized_target> 445
```

Example:

```bash
nc -vz 192.168.56.20 445
```

A successful TCP connection indicates that the port is reachable.

It does not prove that authentication or enumeration will succeed.

---

## 5. First NetExec SMB Connection

Now we can execute our first NetExec command.

### Step 1: Open the Linux terminal

Verify that NetExec is available:

```bash
nxc --version
```

### Step 2: Run the SMB connection command

```bash
nxc smb <authorized_target>
```

Example:

```bash
nxc smb 192.168.56.20
```

### Step 3: Observe the output

The exact output depends on the target configuration, NetExec version, and available services.

A simplified illustrative result might look like this:

```text
SMB    192.168.56.20    445    WINLAB01    [*] Windows Server ...
```

This example is explanatory, not a guaranteed output.

### Step 4: Identify the returned information

Depending on the target and permissions, NetExec may display:

- Protocol name.
- Target IP address.
- Service port.
- Hostname.
- Operating system information.
- Domain or workgroup information.
- SMB-related security information.

Not every field is guaranteed to be available.

---

## 6. Understanding NetExec Output

NetExec uses recognizable output markers to distinguish different types of messages.

### 6.1 Informational marker

```text
[*]
```

This generally represents informational output.

Examples include:

- Host information.
- Service information.
- Protocol details.
- Enumeration information.

### 6.2 Success marker

```text
[+]
```

This generally indicates a successful operation.

For example, successful authentication may be reported with this marker.

### 6.3 Failure marker

```text
[-]
```

This generally indicates an unsuccessful operation.

Examples include:

- Authentication failure.
- Connection failure.
- Access denial.
- An unsuccessful enumeration operation.

The exact message following the marker determines what failed.

### 6.4 Understanding `Pwn3d!`

You may encounter:

```text
(Pwn3d!)
```

This marker has a specific meaning.

It indicates that NetExec identified a level of access associated with code execution for the relevant protocol.

For SMB, it generally indicates that the account has local administrative privileges on the target.

It does not simply mean that the password was correct.

### Important distinction

| Result | Meaning |
|---|---|
| Successful connection | The service connection succeeded |
| Successful authentication | The service accepted the credentials |
| Administrative access | The account has elevated privileges on the target |
| `(Pwn3d!)` | NetExec identified the relevant administrative or execution capability for that protocol |

Do not treat these results as interchangeable.

---

## 7. Understanding the SMB Connection Process

When NetExec executes:

```bash
nxc smb <authorized_target>
```

The general process can be represented as follows:

```text
        NetExec Command
               |
               v
        Select SMB Protocol
               |
               v
        Resolve Target Address
               |
               v
        Connect to TCP 445
               |
               v
        Establish SMB Session
               |
               v
        Collect Available Host Info
               |
               v
        Display Results
```

The actual internal implementation includes additional protocol operations and error handling.

### 7.1 Target resolution

If you specify an IP address, NetExec connects using that address.

If you specify a hostname, name resolution must work correctly.

For example:

```bash
nxc smb <authorized_hostname>
```

If the hostname cannot be resolved, the connection may fail before SMB communication begins.

### 7.2 TCP connection

SMB commonly uses TCP port 445.

If the port is blocked or unavailable, NetExec may report a connection error.

### 7.3 SMB negotiation

The client and server establish the SMB communication parameters.

The exact SMB dialect and security behavior depend on both systems.

### 7.4 Information collection

NetExec may collect available information about the remote system.

The returned information depends on:

- Server configuration.
- SMB implementation.
- Anonymous or guest access behavior.
- Permissions.
- Network restrictions.

---

## 8. Connecting Using a Hostname

An IP address is not the only way to identify a target.

NetExec can also use a hostname.

Example:

```bash
nxc smb <authorized_hostname>
```

Before using a hostname, verify that it resolves correctly.

On Linux:

```bash
getent hosts <authorized_hostname>
```

You can also inspect DNS resolution:

```bash
nslookup <authorized_hostname>
```

### IP address versus hostname

| Target format | Example | Requirement |
|---|---|---|
| IP address | `192.168.56.20` | Correct network routing |
| Hostname | `WINLAB01` | Working hostname resolution |
| FQDN | `winlab01.lab.example` | Working DNS or equivalent name resolution |

In Active Directory environments, using the correct fully qualified domain name is particularly important for some authentication workflows.

---

## 9. Saving the First Connection Result

A professional assessment should preserve its results.

NetExec supports the `--log` option.

### Example

```bash
nxc smb <authorized_target> \
  --log first_connection.log
```

This saves the current command output to the specified log file.

### Verify the file

```bash
ls -l first_connection.log
```

### Read the file

```bash
cat first_connection.log
```

### Search for a specific term

```bash
grep -i "SMB" first_connection.log
```

### Why logging matters

Logging helps you:

- Compare results between assessments.
- Review connection failures.
- Preserve evidence.
- Document laboratory progress.
- Prepare the final assessment report.

Before sharing a log, inspect it for sensitive information.

---

## 10. Troubleshooting the First Connection

A failed connection can have several causes.

We should identify the failure category before changing configuration.

### 10.1 Connection timeout

Example:

```text
Connection timed out
```

Possible causes:

- Target is offline.
- Network routing is incorrect.
- Firewall blocks traffic.
- SMB service is unavailable.
- Target address is incorrect.

Verification:

```bash
ping <authorized_target>
```

```bash
nc -vz <authorized_target> 445
```

### 10.2 Connection refused

Example:

```text
Connection refused
```

This generally means that the destination actively rejected the TCP connection.

Possible causes:

- SMB service is not listening.
- Port 445 is closed.
- A firewall or network device rejected the connection.

### 10.3 Host unreachable

Example:

```text
Host is unreachable
```

Possible causes:

- Incorrect network interface.
- Missing route.
- Virtual network misconfiguration.
- Target machine is disconnected.

Check:

```bash
ip route
```

### 10.4 Name resolution failure

Example:

```text
Name or service not known
```

Possible causes:

- Incorrect hostname.
- DNS misconfiguration.
- Missing DNS record.
- Incorrect search domain.

Check:

```bash
getent hosts <authorized_hostname>
```

### 10.5 SMB service unavailable

If TCP port 445 cannot be reached, investigate the Windows target.

On Windows PowerShell:

```powershell
Get-Service LanmanServer
```

This displays the Server service status.

You can also inspect the listening port:

```powershell
Get-NetTCPConnection -LocalPort 445 -State Listen
```

The command requires the appropriate permissions to inspect the target system.

### Troubleshooting decision tree

```text
             NetExec Connection
                     |
                     v
              Did it connect?
                 /       \
               Yes        No
                |          |
                v          v
          Review Output  Check Target IP
                |          |
                v          v
        Identify Hostname Check Routing
                |          |
                v          v
        Record Information Check TCP 445
                |          |
                v          v
             Complete    Check SMB Service
```

---

## 11. Practical Exercise — First Connection

Now perform the first exercise independently.

### Scenario

You have:

- A Linux operator machine.
- A Windows laboratory target.
- An isolated virtual network.
- Permission to test the Windows target.

### Task 1: Identify the target

Find the Windows machine's IP address.

### Task 2: Verify connectivity

```bash
ping <authorized_target>
```

Record whether ICMP communication succeeds.

### Task 3: Verify SMB port availability

```bash
nc -vz <authorized_target> 445
```

Record the result.

### Task 4: Execute NetExec

```bash
nxc smb <authorized_target>
```

### Task 5: Interpret the output

Identify:

- Protocol.
- Target address.
- Port.
- Hostname, if available.
- Operating system information, if available.
- Domain information, if available.

### Task 6: Save the result

```bash
nxc smb <authorized_target> \
  --log first_connection.log
```

### Task 7: Prepare a result record

Use the following table:

| Field | Your Result |
|---|---|
| Target IP | |
| Hostname | |
| Protocol | |
| Port | |
| TCP Connection | |
| NetExec Result | |
| Operating System | |
| Domain / Workgroup | |
| Log File | |

---

## 12. Practical Exercise — Compare Connection Results

Perform the following checks against the same authorized laboratory target.

### Test A — IP address

```bash
nxc smb <authorized_target>
```

### Test B — Hostname

```bash
nxc smb <authorized_hostname>
```

### Test C — Verbose output

```bash
nxc --verbose smb <authorized_target>
```

### Test D — Debug output

```bash
nxc --debug smb <authorized_target>
```

Compare the results.

Questions:

1. Did the IP address and hostname produce equivalent results?
2. Did the verbose output contain additional information?
3. Did debug output reveal additional diagnostic details?
4. Were there any differences in connection behavior?

Remember that verbose and debug output may contain sensitive details. Review the results before sharing them.

---

## 13. Knowledge Check

**Question 1:** What is the general NetExec command structure?

A. `nxc <target> <protocol>`  
B. `nxc <protocol> <target> [options]`  
C. `nxc <username> <target>`  
D. `nxc <port> <protocol>`

**Question 2:** Which protocol is used for the first connection in this lesson?

A. LDAP  
B. SSH  
C. SMB  
D. MSSQL

**Question 3:** What is the default SMB TCP port?

A. 22  
B. 389  
C. 445  
D. 3389

**Question 4:** What does `[+]` generally represent?

A. Successful operation  
B. Network timeout  
C. Invalid syntax  
D. DNS failure

**Question 5:** Does successful ping prove that SMB is available?

A. Yes  
B. No

**Question 6:** What does `--log` do?

A. Changes the target address  
B. Saves command output  
C. Disables SMB  
D. Changes authentication method

**Question 7:** What does `(Pwn3d!)` generally indicate in SMB output?

A. The target is offline.  
B. The account has no password.  
C. NetExec identified administrative access associated with code execution.  
D. DNS resolution failed.

---

## 14. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | C |

---

## 15. Key Takeaways

- NetExec commands follow the `nxc <protocol> <target> [options]` structure.
- SMB is our first practical protocol.
- TCP port 445 is the default SMB port.
- IP addresses and hostnames can both identify targets.
- Basic connectivity does not guarantee successful authentication.
- Successful authentication does not automatically mean administrative access.
- `[+]`, `[-]`, and `[*]` help interpret command output.
- `(Pwn3d!)` has a specific administrative or execution-related meaning.
- The `--log` option helps preserve command output.
- Connection failures should be diagnosed systematically.

---

## 16. Next Lesson

**Lesson 41 — Target Discovery**

In the next lesson, we will learn how to identify and organize authorized targets before running protocol-specific assessments.

Topics:

- Single target identification.
- Multiple target specifications.
- IP address ranges.
- CIDR notation.
- Target files.
- Hostname-based targets.
- Target validation.
- Scope management.

---

## 17. References

1. NetExec Official Documentation — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
2. NetExec Official Documentation: https://www.netexec.wiki/
3. NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
4. Kali Linux Tools — NetExec: https://www.kali.org/tools/netexec/
5. Microsoft Learn — SMB overview: https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-overview

---

**NetExec Master Academy**  
**Part 05 — Practical Labs**  
**Lesson 40 — First NetExec Connection**

*Your first connection is the beginning of practical understanding.*