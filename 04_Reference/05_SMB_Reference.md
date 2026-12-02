# NetExec SMB Protocol Reference

## 1. Overview

SMB (Server Message Block) is one of the most important protocols supported by NetExec.

It is widely used in Windows environments for file sharing, authentication, remote administration, and communication between systems.

NetExec provides extensive SMB functionality for authorized security assessments.

This reference covers:

- SMB connectivity
- Authentication
- Domain and local accounts
- SMB signing
- Share enumeration
- Share permissions
- User and group enumeration
- Session enumeration
- Password policy
- File and directory operations
- Remote system information
- SMB modules
- Output and troubleshooting

**Protocol command:**

```bash
nxc smb <target> [options]
```

**Default port:** TCP 445

---

## 2. SMB Protocol Basics

### 2.1 Common SMB Ports

| Port | Service | Description |
|---|---|---|
| 445/TCP | SMB | Direct-hosted SMB |
| 139/TCP | NetBIOS Session Service | Legacy SMB transport |

NetExec primarily uses TCP port 445 for SMB communication.

### 2.2 SMB Versions

| Version | Description |
|---|---|
| SMB 1.0 | Legacy SMB protocol |
| SMB 2.0 | Introduced major protocol improvements |
| SMB 2.1 | Improved performance and leasing |
| SMB 3.0 | Introduced encryption and additional security features |
| SMB 3.1.1 | Added pre-authentication integrity and improved security negotiation |

### 2.3 Important SMB Security Features

| Feature | Purpose |
|---|---|
| SMB Signing | Protects message integrity |
| SMB Encryption | Protects SMB traffic confidentiality |
| NTLM | Authentication mechanism |
| Kerberos | Ticket-based authentication |
| Access Control Lists | Define resource permissions |
| SMB Dialect Negotiation | Determines the SMB version used |

---

## 3. Basic SMB Commands

### 3.1 Display SMB Help

```bash
nxc smb --help
```

### 3.2 Basic Connectivity Check

```bash
nxc smb <authorized_target>
```

### 3.3 Check Multiple Authorized Targets

```bash
nxc smb <authorized_target_range>
```

### 3.4 Read Targets from a File

```bash
nxc smb targets.txt
```

### 3.5 Verbose Output

```bash
nxc smb <authorized_target> --verbose
```

### 3.6 Debug Output

```bash
nxc smb <authorized_target> --debug
```

### 3.7 Disable Progress Output

```bash
nxc smb <authorized_target> --no-progress
```

---

## 4. SMB Authentication

NetExec supports multiple authentication methods for SMB.

### 4.1 Password Authentication

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.2 Domain Authentication

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.3 Local Account Authentication

```bash
nxc smb <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.4 NTLM Hash Authentication

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.5 Kerberos Authentication

```bash
nxc smb <authorized_hostname> \
    -u <lab_username> \
    -p '<lab_password>' \
    -k
```

### 4.6 Existing Kerberos Ticket

```bash
export KRB5CCNAME=<path_to_authorized_ccache>

nxc smb <authorized_hostname> \
    --use-kcache
```

### 4.7 Authentication Options

| Option | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `-k` | Use Kerberos authentication |
| `--use-kcache` | Use existing Kerberos credential cache |
| `--local-auth` | Use local account authentication |
| `-aesKey` | Kerberos AES key |
| `-id` | Credential ID from the database |

**Important:** Authentication success does not automatically indicate administrative privileges.

---

## 5. SMB Host Discovery

NetExec can identify SMB hosts and retrieve information exposed during SMB negotiation.

### 5.1 Basic Host Discovery

```bash
nxc smb <authorized_target_range>
```

### 5.2 Generate a Hosts File

```bash
nxc smb <authorized_target_range> \
    --generate-hosts-file discovered-hosts.txt
```

This functionality can generate a hosts file using discovered host information.

### 5.3 SMB Host Information

Depending on the target and its configuration, output may include:

| Field | Description |
|---|---|
| Host IP | Target IP address |
| Port | SMB service port |
| Hostname | Remote computer name |
| Operating System | Reported OS information |
| Domain | Domain or workgroup |
| Signing | SMB signing requirement indicator |
| SMBv1 | SMBv1 support indicator |
| Authentication Result | Authentication status, if credentials were supplied |

### 5.4 Example Output Interpretation

```text
SMB 192.0.2.10 445 SERVER01
[*] Windows Server
    (name:SERVER01)
    (domain:LAB)
    (signing:True)
    (SMBv1:False)
```

The example is illustrative. Actual output varies by NetExec version and target.

---

## 6. SMB Signing

### 6.1 Overview

SMB signing provides message integrity protection.

It helps prevent attackers from modifying SMB messages during communication.

### 6.2 Signing Status

NetExec reports SMB signing information during host discovery.

| Result | General Meaning |
|---|---|
| `signing:True` | SMB signing is required |
| `signing:False` | SMB signing is not required |

This field should be interpreted as a signing requirement indicator, not simply whether signing is technically supported.

### 6.3 Discover Hosts Without Required Signing

```bash
nxc smb <authorized_target_range> \
    --gen-relay-list relay_targets.txt
```

This generates a list of hosts that do not require SMB signing.

### 6.4 Security Considerations

SMB signing requirements are relevant to assessing NTLM relay exposure.

A host not requiring SMB signing may have increased exposure in certain relay scenarios, but this alone does not prove that a relay attack is possible.

Other controls and network conditions must also be evaluated.

---

## 7. Share Enumeration

### 7.1 Overview

SMB shares provide access to network resources.

Examples include:

- Administrative shares
- Department shares
- Public shares
- Application shares
- User directories

NetExec can enumerate available shares and test the current account's access.

### 7.2 Enumerate Shares

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares
```

### 7.3 Filter Readable Shares

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares READ
```

### 7.4 Filter Writable Shares

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares WRITE
```

### 7.5 Filter Readable and Writable Shares

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares READ,WRITE
```

### 7.6 Share Enumeration Results

| Share | Meaning |
|---|---|
| `ADMIN$` | Administrative Windows share |
| `C$` | Administrative drive share |
| `IPC$` | Interprocess communication share |
| `SYSVOL` | Active Directory domain policy and script share |
| `NETLOGON` | Domain logon script share |

The actual shares available depend on the target's configuration.

### 7.7 Permission Interpretation

| Permission | Meaning |
|---|---|
| READ | The current account can list or read accessible share contents |
| WRITE | A write-access check succeeded |
| UNKNOWN | The permission could not be reliably determined |

**Important:** A reported READ or WRITE permission is not a complete ACL analysis. Actual access may differ between individual files and directories.

---

## 8. SMB Directory and File Enumeration

### 8.1 List a Share Directory

The `--dir` option can list the contents of an SMB share.

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --share <share_name> \
    --dir
```

### 8.2 List a Specific Directory

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --share <share_name> \
    --dir <remote_directory>
```

### 8.3 Recursive Enumeration

The `--spider` option can recursively search an accessible SMB share.

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --share <share_name> \
    --spider <remote_directory>
```

### 8.4 Download a File

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --share <share_name> \
    --get-file <remote_file> <local_file>
```

### 8.5 Upload a File

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --share <share_name> \
    --put-file <local_file> <remote_file>
```

### 8.6 Important File Operation Options

| Option | Description |
|---|---|
| `--share` | Select an SMB share |
| `--dir` | List a directory |
| `--spider` | Recursively search a share |
| `--get-file` | Download a file |
| `--put-file` | Upload a file |
| `--get-file` and `--put-file` | Require the appropriate access permissions |

File transfer should only be performed on explicitly approved shares and files.

---

## 9. User Enumeration

### 9.1 Overview

NetExec supports SMB-related user enumeration through Windows remote management interfaces.

### 9.2 Enumerate Domain Users

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users
```

### 9.3 Export Enumerated Users

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --users-export users.txt
```

### 9.4 Important Note

In current NetExec versions, domain group and computer enumeration are primarily handled through LDAP.

For these operations, use:

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --groups
```

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --computers
```

Do not assume that older SMB examples for `--groups` and `--computers` remain supported.

---

## 10. Local Group Enumeration

SMB provides local group enumeration functionality.

### 10.1 Enumerate Local Groups

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --local-groups
```

### 10.2 Enumerate Members of a Specific Local Group

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --local-groups "<group_name>"
```

### 10.3 Important Notes

- Local groups belong to the target computer.
- Domain groups belong to Active Directory.
- Permissions required for enumeration depend on the target configuration.
- Do not confuse local group membership with domain group membership.

---

## 11. Logged-On User Enumeration

NetExec provides multiple ways to inspect user login information.

These options do not necessarily return the same information.

### 11.1 Workstation Service Enumeration

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --loggedon-users
```

Filter for a particular username:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --loggedon-users <username_to_find>
```

### 11.2 Remote Registry Session Enumeration

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --reg-sessions
```

Filter for a specific user:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --reg-sessions <username_to_find>
```

### 11.3 Interactive Session Enumeration

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --qwinsta
```

### 11.4 Differences Between Options

| Option | Information |
|---|---|
| `--loggedon-users` | Users reported by the Workstation service |
| `--reg-sessions` | Loaded user registry profiles |
| `--qwinsta` | Interactive Windows session information |

A loaded user profile does not necessarily mean the user has an active interactive desktop session.

---

## 12. Password Policy Enumeration

### 12.1 Overview

Password policy information helps assess domain authentication security.

NetExec can retrieve password policy information through SMB-related operations.

### 12.2 Basic Command

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --pass-pol
```

### 12.3 Typical Information

| Field | Description |
|---|---|
| Minimum Password Length | Minimum required password length |
| Password History | Number of previous passwords remembered |
| Maximum Password Age | Maximum password lifetime |
| Minimum Password Age | Minimum time before password changes |
| Lockout Threshold | Failed attempts before account lockout |
| Lockout Duration | Account lockout duration |
| Reset Counter | Time before failed-login counter resets |

### 12.4 Security Review

When reviewing password policy, consider:

- Password length requirements
- Password reuse prevention
- Account lockout policy
- Password expiration
- Fine-grained password policies
- Differences between domain and local policies

The SMB `--pass-pol` result should not be assumed to represent every fine-grained password policy in the domain.

---

## 13. Disk Enumeration

### 13.1 Overview

NetExec can enumerate available disks on a remote Windows system.

### 13.2 Basic Command

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --disks
```

### 13.3 Typical Results

The command may return drive identifiers such as:

```text
C:
D:
E:
```

The actual result depends on the target and account permissions.

---

## 14. Remote Process Enumeration

### 14.1 Overview

NetExec supports remote process enumeration through SMB-related administrative interfaces.

This functionality can help authorized administrators identify running processes.

### 14.2 List Processes

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --tasklist
```

### 14.3 Filter by Process Name

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --tasklist <process_name.exe>
```

### 14.4 Security Considerations

Process information may reveal:

- Installed software
- Running applications
- Administrative tools
- Security software
- Service-related processes

Process enumeration generally requires sufficient privileges.

---

## 15. Guest and Null Session Enumeration

### 15.1 Overview

SMB may permit limited access without normal user authentication.

Two concepts must be distinguished:

- Guest authentication
- Null session access

### 15.2 Guest Login Check

A manual guest login check can be performed with an empty password in an authorized lab:

```bash
nxc smb <authorized_target> \
    -u 'a' \
    -p ''
```

### 15.3 Guest Share Enumeration

```bash
nxc smb <authorized_target> \
    -u 'a' \
    -p '' \
    --shares
```

### 15.4 Automatic Guest Detection

NetExec versions with the relevant configuration support automatic guest-account checks.

The `check_guest_account` setting in the NetExec configuration file can enable this behavior.

Configuration location:

```text
~/.nxc/nxc.conf
```

Check the installed version's configuration template and documentation before changing settings.

### 15.5 Null Session

A null session is an SMB connection using an empty username and password.

It is not identical to guest authentication.

Whether anonymous or null-session operations are allowed depends on Windows security settings.

---

## 16. SMB Signing and Relay Assessment

### 16.1 Identify Hosts Without Required Signing

```bash
nxc smb <authorized_target_range> \
    --gen-relay-list relay_targets.txt
```

### 16.2 Review Generated Results

```bash
cat relay_targets.txt
```

The generated file contains target addresses identified as not requiring SMB signing.

### 16.3 Interpretation

| Result | Assessment |
|---|---|
| Signing required | SMB signing requirement is enforced |
| Signing not required | Potentially relevant to relay exposure |
| Target not discovered | SMB connection or discovery may have failed |

SMB signing is one factor in relay risk assessment. It is not a complete security assessment by itself.

---

## 17. SMB Modules

SMB supports a wide collection of NetExec modules.

### 17.1 List Available SMB Modules

```bash
nxc smb -L
```

### 17.2 Inspect a Module

```bash
nxc smb -M <module_name> --options
```

### 17.3 Execute a Module

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -M <module_name>
```

### 17.4 SMB Module Examples

| Module | General Purpose |
|---|---|
| `spider_plus` | Recursive SMB share content enumeration |
| `lsassy` | Credential-related security assessment |
| `zerologon` | Vulnerability assessment |
| `ms17-010` | SMB vulnerability assessment |

Module availability and behavior must be verified using the installed version.

Some modules perform sensitive or state-changing operations. Review their documentation and source before execution.

---

## 18. SMB Remote Administration

NetExec provides SMB-related remote administration capabilities.

These operations require appropriate privileges and must be restricted to authorized systems.

### 18.1 Command Execution

NetExec supports the `-x` option for Windows command execution in supported SMB contexts.

```bash
nxc smb <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "hostname"
```

### 18.2 PowerShell Execution

```bash
nxc smb <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X "Get-ComputerInfo"
```

### 18.3 Execution Method Selection

NetExec supports different SMB execution methods.

Inspect the installed version:

```bash
nxc smb --help
```

The available execution methods may include:

- `wmiexec`
- `atexec`
- `smbexec`
- `mmcexec`

### 18.4 Important Notes

- Remote execution is not available to every authenticated account.
- Administrative permissions are generally required.
- Execution methods have different dependencies and operational characteristics.
- Command execution can trigger security monitoring.
- Use harmless diagnostic commands in controlled labs.

---

## 19. SMB Output and Logging

### 19.1 Save Output to a Log

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares \
    --log smb-assessment.log
```

### 19.2 Shell Output Redirection

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares | tee smb-shares.txt
```

### 19.3 Append Results

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --shares | tee -a smb-shares.txt
```

### 19.4 Evidence Checklist

Record:

- Target IP
- Hostname
- Operating system
- Domain
- SMB signing status
- SMB dialect information, if available
- Authentication result
- Accessible shares
- Share permissions
- Enumeration timestamp
- NetExec version

---

## 20. SMB Command Quick Reference

| Task | Command |
|---|---|
| Help | `nxc smb --help` |
| Connectivity | `nxc smb <target>` |
| Password authentication | `-u <user> -p <password>` |
| Hash authentication | `-u <user> -H <hash>` |
| Domain authentication | `-d <domain>` |
| Local authentication | `--local-auth` |
| Kerberos | `-k` |
| Existing ticket | `--use-kcache` |
| Share enumeration | `--shares` |
| Readable shares | `--shares READ` |
| Writable shares | `--shares WRITE` |
| User enumeration | `--users` |
| User export | `--users-export <file>` |
| Local groups | `--local-groups` |
| Logged-on users | `--loggedon-users` |
| Registry sessions | `--reg-sessions` |
| Interactive sessions | `--qwinsta` |
| Password policy | `--pass-pol` |
| Disk enumeration | `--disks` |
| Process enumeration | `--tasklist` |
| SMB signing assessment | `--gen-relay-list <file>` |
| Module listing | `-L` |
| Module execution | `-M <module>` |
| Module options | `-M <module> --options` |
| Command execution | `-x "<command>"` |
| PowerShell execution | `-X "<command>"` |
| Log output | `--log <file>` |

---

## 21. SMB Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection timeout | Network or firewall issue | Verify connectivity to TCP 445 |
| Connection refused | SMB service unavailable | Verify SMB service status |
| Authentication failure | Incorrect credentials | Verify account and authentication context |
| Access denied | Insufficient permissions | Review account permissions |
| Share enumeration failure | Share enumeration restricted | Review server configuration |
| User enumeration failure | Insufficient RPC/SAMR permissions | Verify permissions and policy |
| Kerberos failure | DNS, time, or SPN issue | Verify hostname, KDC, and time |
| File access failure | Share or NTFS permissions | Review both permission layers |
| Remote execution failure | Missing administrative rights | Verify execution prerequisites |
| Module failure | Module unavailable or incompatible | Check `nxc smb -L` |

### Diagnostic Commands

```bash
# Check version
nxc --version

# Check SMB options
nxc smb --help

# List SMB modules
nxc smb -L

# Enable debug output
nxc smb <authorized_target> --debug

# Test basic connectivity
nxc smb <authorized_target>
```

---

## 22. Best Practices

1. Verify SMB connectivity before authentication testing.
2. Identify the target's domain and hostname.
3. Distinguish local accounts from domain accounts.
4. Verify SMB signing requirements.
5. Enumerate shares before attempting file operations.
6. Evaluate share permissions and NTFS permissions separately.
7. Avoid unnecessary recursive file enumeration.
8. Do not download or upload files outside the approved assessment scope.
9. Use dedicated lab credentials.
10. Record administrative access separately from ordinary authentication.
11. Review module behavior before execution.
12. Protect collected information and log files.
13. Use LDAP for domain group and computer enumeration in current NetExec workflows.
14. Verify command availability against the installed version.

---

## 23. References

### Official NetExec Documentation

- [SMB Protocol](https://www.netexec.wiki/smb-protocol)
- [SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [Enumerate Shares and Access](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access)
- [Enumerate Domain Users](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-domain-users)
- [Enumerate Logged-On Users](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-logged-on-users-wkssvc)
- [Enumerate SMB Signing](https://www.netexec.wiki/smb-protocol/enumeration/smb-signing-not-required)

### Source Code

- [NetExec SMB Protocol Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Additional Reference

- [Microsoft SMB Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)

---

## 24. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 05 - SMB Reference |
| Document Type | Protocol Command Reference |
| Language | English |
| Protocol | SMB |
| Default Port | TCP 445 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*