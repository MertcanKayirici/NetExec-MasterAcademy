# NetExec Master Academy

## NetExec Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** NetExec 1.x (verify options against your installed version)

---

### Description

This cheat sheet provides a concise reference to the most commonly used NetExec commands, protocols, authentication methods, modules, enumeration techniques, and best practices.

It is designed for cybersecurity students, penetration testers, system administrators, and security professionals who need a fast and reliable reference during authorized security assessments or while learning NetExec.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

NetExec uses a consistent command structure across multiple network protocols. The selected protocol determines which authentication methods, enumeration options, and modules are available.

### General Syntax

```bash
nxc <protocol> <target(s)> [options]
```

### Command Structure

```text
nxc
  [PROTOCOL]
  [TARGET SPECIFICATION]
  [AUTHENTICATION OPTIONS]
  [ENUMERATION OPTIONS]
  [MODULE OPTIONS]
  [OUTPUT OPTIONS]
```

### Common Commands

| Command | Description |
|----------|-------------|
| `nxc --help` | Display general help information. |
| `nxc --version` | Display the installed version. |
| `nxc smb --help` | Display SMB-specific options. |
| `nxc ldap --help` | Display LDAP-specific options. |
| `nxc winrm --help` | Display WinRM-specific options. |
| `nxc mssql --help` | Display MSSQL-specific options. |
| `nxc ssh --help` | Display SSH-specific options. |

### Example Commands

```bash
# Display general help
nxc --help

# Check installed version
nxc --version

# Display SMB options
nxc smb --help

# Display LDAP options
nxc ldap --help

# Display WinRM options
nxc winrm --help

# Display MSSQL options
nxc mssql --help
```

### Notes

- `nxc` is the standard NetExec command-line executable.
- Every command starts by selecting a protocol.
- Different protocols support different options.
- Authentication is optional for operations that support anonymous access.
- Always inspect protocol-specific help before using unfamiliar options.

---

# 2. Target Specification

Target specification determines which systems NetExec will communicate with.

NetExec supports individual IP addresses, hostnames, network ranges, target lists, and other target formats depending on the selected protocol.

### Single Target

| Command | Description |
|----------|-------------|
| `nxc smb 192.168.1.10` | Connect to a single SMB target. |
| `nxc ssh 192.168.1.10` | Connect to a single SSH target. |
| `nxc ldap dc01.example.local` | Connect to an LDAP hostname. |

### Multiple Targets

```bash
nxc smb 192.168.1.10 192.168.1.20
```

### Network Range

```bash
nxc smb 192.168.1.0/24
```

### Target File

```bash
nxc smb targets.txt
```

### Domain Controller Target

```bash
nxc ldap dc01.example.local
```

### Target Specification Summary

| Target Type | Example |
|--------------|---------|
| Single IPv4 | `192.168.1.10` |
| Hostname | `server01.example.local` |
| Multiple Targets | `192.168.1.10 192.168.1.20` |
| CIDR | `192.168.1.0/24` |
| Domain Controller | `dc01.example.local` |
| Target File | `targets.txt` |

### Best Practices

- Verify target addresses before starting an assessment.
- Use dedicated target lists for larger environments.
- Separate internal and external assessment targets.
- Avoid including systems outside the authorized scope.
- Confirm the supported target formats using protocol-specific help.

### Notes

- Target interpretation may differ between protocols and versions.
- NetExec is not a replacement for a dedicated network port scanner.
- Use a discovery tool such as Nmap when you need to identify network hosts and exposed ports before selecting NetExec protocols.

---

# 3. Protocol Selection

NetExec supports multiple protocols through a unified command-line interface.

### Available Protocols

| Protocol | Command | Default Port | Purpose |
|----------|----------|--------------|---------|
| SMB | `smb` | 445 | Windows file sharing and domain enumeration. |
| SSH | `ssh` | 22 | Secure remote access. |
| LDAP | `ldap` | 389 | Directory services and Active Directory enumeration. |
| FTP | `ftp` | 21 | File Transfer Protocol assessment. |
| WMI | `wmi` | 135 | Windows Management Instrumentation. |
| WinRM | `winrm` | 5985 | Windows Remote Management. |
| RDP | `rdp` | 3389 | Remote Desktop Protocol. |
| VNC | `vnc` | 5900 | Remote desktop access. |
| MSSQL | `mssql` | 1433 | Microsoft SQL Server assessment. |
| NFS | `nfs` | 2049 | Network File System assessment. |

*Default ports are common defaults and may be changed by administrators.*

### Display General Help

```bash
nxc --help
```

### Display Protocol Help

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc ftp --help
nxc wmi --help
nxc rdp --help
nxc vnc --help
nxc nfs --help
```

### Protocol Selection Examples

```bash
# SMB
nxc smb 192.168.1.10

# LDAP
nxc ldap 192.168.1.10

# WinRM
nxc winrm 192.168.1.10

# MSSQL
nxc mssql 192.168.1.10

# SSH
nxc ssh 192.168.1.20

# FTP
nxc ftp 192.168.1.30
```

### Best Practices

- Select the protocol based on the exposed service.
- Verify the target port before troubleshooting authentication.
- Read protocol-specific help.
- Avoid assuming that every protocol supports identical functionality.

### Notes

- Protocols share a common command structure.
- Authentication and enumeration capabilities vary.
- Custom ports may be specified using protocol-specific options.

---

# 4. Authentication Methods

NetExec supports different authentication methods depending on the selected protocol.

Authentication is one of the most important parts of NetExec because it determines what information and resources can be accessed.

### Common Authentication Options

| Option | Description |
|----------|-------------|
| `-u` | Specify a username. |
| `-p` | Specify a password. |
| `-H` | Specify an NTLM hash where supported. |
| `-d` | Specify a domain. |
| `--local-auth` | Attempt local account authentication where supported. |
| `-k` | Use Kerberos authentication where supported. |

### Username and Password

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!'
```

### Domain Authentication

```bash
nxc smb 192.168.1.10 -d CORP -u administrator -p 'Password123!'
```

### Local Authentication

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!' --local-auth
```

### NTLM Hash Authentication

```bash
nxc smb 192.168.1.10 -u administrator -H '<NTLM_HASH>'
```

### Authentication Examples Across Protocols

```bash
# SMB
nxc smb 192.168.1.10 -u user -p 'Password123!'

# LDAP
nxc ldap 192.168.1.10 -u user -p 'Password123!'

# WinRM
nxc winrm 192.168.1.10 -u user -p 'Password123!'

# MSSQL
nxc mssql 192.168.1.10 -u user -p 'Password123!'

# SSH
nxc ssh 192.168.1.20 -u user -p 'Password123!'
```

### Credential Files

```bash
# Username list
nxc smb 192.168.1.10 -u users.txt -p 'Password123!'

# Password list
nxc smb 192.168.1.10 -u administrator -p passwords.txt
```

### Important Notes

- Not every authentication method works with every protocol.
- Quote passwords containing special shell characters.
- Avoid placing real passwords directly in shell history.
- Do not perform password spraying or authentication testing outside an explicitly authorized scope.
- Use controlled lab accounts when learning authentication behavior.
- Authentication success does not automatically imply administrative privileges.

---

# 5. SMB Protocol

SMB (Server Message Block) is one of the most important protocols in NetExec.

It is widely used in Windows environments for file sharing, authentication, and domain-related operations.

### Basic SMB Connection

```bash
nxc smb 192.168.1.10
```

### Authenticated Connection

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!'
```

### Common SMB Options

| Option | Description |
|----------|-------------|
| `--shares` | Enumerate available shares. |
| `--users` | Enumerate users where supported. |
| `--groups` | Enumerate groups where supported. |
| `--loggedon-users` | Enumerate logged-on users where supported. |
| `--pass-pol` | Retrieve password policy information. |
| `--local-auth` | Use local account authentication. |
| `--computers` | Enumerate domain computers where supported. |
| `--rid-brute` | Enumerate domain SIDs through RID enumeration. |
| `--disks` | Enumerate available disks where supported. |

### Share Enumeration

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --shares
```

### User Enumeration

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --users
```

### Group Enumeration

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --groups
```

### Password Policy

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --pass-pol
```

### Logged-on Users

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!' --loggedon-users
```

### Local Authentication

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!' --local-auth
```

### Remote Command Execution

Where explicitly authorized and supported:

```bash
# Windows command
nxc smb 192.168.1.10 -u administrator -p 'Password123!' -x "whoami"

# PowerShell command
nxc smb 192.168.1.10 -u administrator -p 'Password123!' -X '$env:COMPUTERNAME'
```

### SMB Best Practices

- Start with basic host information.
- Check SMB signing and authentication behavior.
- Enumerate shares using authorized accounts.
- Document accessible resources.
- Distinguish domain accounts from local accounts.
- Avoid modifying remote systems during read-only assessments.

### Notes

- SMB is commonly exposed on TCP port 445.
- Enumeration results depend on account privileges.
- Some operations require administrative permissions.
- `Pwn3d!` is an indicator of significant access in supported protocol checks, not a universal privilege guarantee.

---

# 6. LDAP Protocol

LDAP (Lightweight Directory Access Protocol) is commonly used to access directory information.

In Active Directory environments, LDAP provides access to users, groups, computers, organizational units, and other directory objects.

### Basic LDAP Connection

```bash
nxc ldap 192.168.1.10
```

### Authenticated LDAP Connection

```bash
nxc ldap 192.168.1.10 -u administrator -p 'Password123!'
```

### Common LDAP Options

| Option | Description |
|----------|-------------|
| `--users` | Enumerate domain users. |
| `--groups` | Enumerate domain groups. |
| `--computers` | Enumerate domain computers. |
| `--dc-list` | List domain controllers. |
| `--get-sid` | Retrieve the domain SID. |
| `--active-users` | Enumerate active users where supported. |
| `--trusted-for-delegation` | Identify accounts trusted for delegation. |
| `--find-delegation` | Find delegation-related accounts. |
| `--gmsa` | Enumerate group Managed Service Accounts where permitted. |
| `--bloodhound` | Collect supported BloodHound data. |

### User Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --users
```

### Group Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --groups
```

### Computer Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --computers
```

### Domain Controller Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --dc-list
```

### Domain SID

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --get-sid
```

### Delegation Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --find-delegation
```

### BloodHound Collection

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --bloodhound
```

Consult the installed version's help for collection methods and additional arguments.

### LDAP Best Practices

- Identify the domain before performing detailed enumeration.
- Record domain controllers.
- Understand user and group relationships.
- Review delegation configurations.
- Protect exported directory information.
- Avoid collecting unnecessary sensitive information.

### Notes

- LDAP commonly uses TCP port 389.
- LDAPS commonly uses TCP port 636.
- LDAP enumeration depends on directory permissions.
- Active Directory configurations can affect returned information.

---

# 7. WinRM Protocol

WinRM (Windows Remote Management) is Microsoft's remote management protocol.

NetExec can use WinRM to authenticate to Windows systems and perform supported remote management operations.

### Basic Connection

```bash
nxc winrm 192.168.1.10
```

### Authenticated Connection

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!'
```

### Common WinRM Options

| Option | Description |
|----------|-------------|
| `-u` | Username. |
| `-p` | Password. |
| `-H` | NTLM hash where supported. |
| `-d` | Domain. |
| `--local-auth` | Local account authentication. |
| `-x` | Execute a supported Windows command. |
| `-X` | Execute a supported PowerShell command. |

### Authentication Test

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!'
```

### Command Execution

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!' -x "whoami"
```

### PowerShell Execution

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!' -X '$env:COMPUTERNAME'
```

### Local Authentication

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!' --local-auth
```

### Best Practices

- Verify that WinRM is enabled.
- Check account permissions.
- Prefer non-invasive commands during initial validation.
- Document remote execution activity.
- Avoid executing untrusted scripts.

### Notes

- HTTP WinRM commonly uses TCP port 5985.
- HTTPS WinRM commonly uses TCP port 5986.
- Authentication success does not guarantee access to every remote management operation.

---

# 8. MSSQL Protocol

MSSQL (Microsoft SQL Server) is a relational database management system.

NetExec provides functionality for assessing SQL Server authentication and supported database operations.

### Basic Connection

```bash
nxc mssql 192.168.1.10
```

### Authenticated Connection

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!'
```

### Common MSSQL Options

| Option | Description |
|----------|-------------|
| `-u` | Username. |
| `-p` | Password. |
| `-H` | NTLM hash where supported. |
| `-d` | Domain. |
| `--local-auth` | Local authentication where supported. |
| `-q` | Execute a SQL query. |
| `-x` | Execute a supported operating system command. |
| `-X` | Execute a supported PowerShell command. |

### Authentication Test

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!'
```

### SQL Query

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!' -q "SELECT @@VERSION"
```

### Database Enumeration

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!' -q "SELECT name FROM sys.databases"
```

### Server Information

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!' -q "SELECT @@SERVERNAME"
```

### Best Practices

- Verify SQL Server exposure.
- Use dedicated assessment accounts.
- Start with read-only queries.
- Avoid modifying database records.
- Document database permissions and security configuration.

### Notes

- MSSQL commonly uses TCP port 1433.
- Named instances may use different ports.
- Some features require elevated database privileges.
- SQL execution and operating system execution are separate capabilities.

---

# 9. SSH Protocol

SSH (Secure Shell) provides encrypted remote access to Linux and Unix-like systems.

NetExec supports SSH authentication and related assessment operations.

### Basic Connection

```bash
nxc ssh 192.168.1.20
```

### Username and Password

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!'
```

### SSH Key Authentication

Use the SSH key option supported by the installed NetExec version.

```bash
nxc ssh --help
```

### Common SSH Options

| Option | Description |
|----------|-------------|
| `-u` | Username. |
| `-p` | Password. |
| `--key-file` | Specify an SSH private key file where supported. |
| `-x` | Execute a supported remote command. |
| `--sudo-check` | Check sudo-related permissions where supported. |
| `--no-output` | Suppress command output where supported. |

### Authentication Test

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!'
```

### Remote Command

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!' -x "whoami"
```

### System Information

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!' -x "hostname"
```

### Sudo Check

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!' --sudo-check
```

### Best Practices

- Prefer SSH keys where appropriate.
- Verify host identity.
- Avoid exposing private keys.
- Use least-privileged accounts.
- Document remote access permissions.

### Notes

- SSH commonly uses TCP port 22.
- SSH authentication methods depend on server configuration.
- SSH command execution requires appropriate account permissions.

---

# 10. FTP, WMI, RDP, VNC and NFS

NetExec provides additional protocol support for different network services.

Each protocol has its own capabilities and limitations.

## FTP

FTP is used for transferring files between systems.

Basic Connection

```bash
nxc ftp 192.168.1.30
```

Authenticated Connection

```bash
nxc ftp 192.168.1.30 -u user -p 'Password123!'
```

Directory Listing

```bash
nxc ftp 192.168.1.30 -u user -p 'Password123!' --ls
```

## WMI

WMI provides access to Windows Management Instrumentation.

Basic Connection

```bash
nxc wmi 192.168.1.10
```

Authenticated Connection

```bash
nxc wmi 192.168.1.10 -u administrator -p 'Password123!'
```

WMI Query

```bash
nxc wmi 192.168.1.10 -u administrator -p 'Password123!' --wmi-query "SELECT Caption FROM Win32_OperatingSystem"
```

## RDP

RDP provides remote desktop access to Windows systems.

Basic Connection

```bash
nxc rdp 192.168.1.10
```

Authenticated Connection

```bash
nxc rdp 192.168.1.10 -u administrator -p 'Password123!'
```

Screenshot Options

```bash
nxc rdp --help
```

The RDP protocol supports screenshot-related options in compatible versions.

## VNC

VNC provides remote desktop functionality.

Basic Connection

```bash
nxc vnc 192.168.1.20
```

Password Authentication

```bash
nxc vnc 192.168.1.20 -p 'Password123!'
```

## NFS

NFS provides network file sharing, commonly in Linux and Unix environments.

Basic Connection

```bash
nxc nfs 192.168.1.30
```

Share Enumeration

```bash
nxc nfs 192.168.1.30 --shares
```

Export Enumeration

```bash
nxc nfs 192.168.1.30 --enum-shares
```

### Protocol Comparison

| Protocol | Primary Function | Authentication |
|----------|------------------|----------------|
| FTP | File transfer | Username / Password |
| WMI | Windows management | Windows credentials |
| RDP | Remote desktop | Windows credentials |
| VNC | Remote desktop | VNC password |
| NFS | Network file sharing | Export and filesystem permissions |

### Best Practices

- Confirm the service is available before testing.
- Use protocol-specific help.
- Check permissions before accessing remote resources.
- Avoid retrieving unnecessary files.
- Protect collected screenshots and directory listings.

---

# 11. NetExec Modules

Modules extend NetExec functionality by providing additional protocol-specific operations.

They allow users to perform specialized enumeration and security assessment tasks.

### Module Options

| Option | Description |
|----------|-------------|
| `-L` | List available modules for a protocol. |
| `-M` | Select a module. |
| `--options` | Display module options. |
| `-o` | Supply module arguments. |

### List SMB Modules

```bash
nxc smb -L
```

### List LDAP Modules

```bash
nxc ldap -L
```

### List WinRM Modules

```bash
nxc winrm -L
```

### Display Module Options

```bash
nxc smb -M <module_name> --options
```

### Run a Module

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' -M <module_name>
```

### Module Arguments

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' -M <module_name> -o KEY=value
```

### Multiple Modules

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' -M module_one -M module_two
```

### Module Workflow

```text
Select Protocol

       ↓

List Available Modules

       ↓

Choose Module

       ↓

Inspect Module Options

       ↓

Provide Required Arguments

       ↓

Execute in Authorized Lab

       ↓

Review Results
```

### Best Practices

- Inspect module descriptions before execution.
- Read all required module options.
- Verify module compatibility with the selected protocol.
- Prefer read-only modules during initial assessment.
- Check the installed version for module availability.

### Notes

- Not every module supports every protocol.
- Module names and functionality can change between releases.
- Module arguments are generally supplied as `KEY=value` pairs.
- Consult protocol-specific documentation for detailed module behavior.

---

# 12. Kerberos Authentication

Kerberos is a network authentication protocol commonly used in Active Directory environments.

NetExec supports Kerberos-related functionality for compatible protocols.

### Common Kerberos Concepts

| Term | Description |
|------|-------------|
| KDC | Key Distribution Center. |
| TGT | Ticket Granting Ticket. |
| TGS | Ticket Granting Service ticket. |
| SPN | Service Principal Name. |
| Realm | Kerberos authentication domain. |
| Ticket Cache | Stores Kerberos tickets. |

### Kerberos Authentication

```bash
nxc smb dc01.example.local -u administrator -p 'Password123!' -k
```

### Kerberos Help

```bash
nxc smb --help
```

### Common Kerberos-Related Options

| Option | Purpose |
|----------|---------|
| `-k` | Enable Kerberos authentication where supported. |
| `--use-kcache` | Use an existing Kerberos credential cache where supported. |
| `--aesKey` | Provide an AES key where supported. |
| `--kdcHost` | Specify a KDC hostname where supported. |

### Kerberos Workflow

```text
Identify Domain

      ↓

Identify Domain Controller

      ↓

Verify DNS Resolution

      ↓

Prepare Kerberos Credentials

      ↓

Authenticate Using Supported Options

      ↓

Review Authentication Result
```

### Best Practices

- Verify system time synchronization.
- Confirm DNS resolution.
- Use the correct domain and realm.
- Protect Kerberos ticket caches.
- Avoid exposing ticket material in public repositories.

### Notes

- Kerberos authentication is sensitive to DNS and time configuration.
- Supported Kerberos options vary by protocol.
- Always verify option names using local protocol help.

---

# 13. Active Directory Enumeration

Active Directory is a directory service used to manage users, computers, groups, and other resources in Windows domain environments.

NetExec provides several methods for collecting directory-related information.

### Basic Domain Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --users
```

### Domain Users

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --users
```

### Domain Groups

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --groups
```

### Domain Computers

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --computers
```

### Domain Controller List

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --dc-list
```

### Domain SID

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --get-sid
```

### Delegation Information

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --find-delegation
```

### gMSA Enumeration

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --gmsa
```

### BloodHound Collection

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --bloodhound
```

### Enumeration Workflow

```text
Identify Domain

      ↓

Identify Domain Controllers

      ↓

Enumerate Users

      ↓

Enumerate Groups

      ↓

Enumerate Computers

      ↓

Review Relationships

      ↓

Document Findings
```

### Best Practices

- Begin with basic directory information.
- Document domain structure.
- Identify privileged groups.
- Review delegation configurations.
- Protect exported directory data.
- Avoid collecting information beyond the engagement scope.

### Notes

- Enumeration results depend on account privileges.
- LDAP is a primary source of directory information.
- SMB can also provide domain-related information.
- BloodHound collection requires compatible collection options and tooling.

---

# 14. Credential Management

Credential management is an important part of NetExec operations.

NetExec stores information in its backend database, allowing previously collected credentials and other assessment data to be reused within workspaces.

### Credential Options

| Option | Description |
|----------|-------------|
| `-u` | Specify username or username file. |
| `-p` | Specify password or password file. |
| `-H` | Specify NTLM hash where supported. |
| `-d` | Specify domain. |
| `-id` | Use stored credential IDs where supported. |
| `--local-auth` | Use local account authentication. |

### Single Credential

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!'
```

### Username File

```bash
nxc smb 192.168.1.10 -u users.txt -p 'Password123!'
```

### Password File

```bash
nxc smb 192.168.1.10 -u administrator -p passwords.txt
```

### Hash Authentication

```bash
nxc smb 192.168.1.10 -u administrator -H '<NTLM_HASH>'
```

### Stored Credential Usage

```bash
nxc smb 192.168.1.10 -id <credential_id>
```

### Credential Security

- Never store real credentials in public Git repositories.
- Use dedicated lab accounts.
- Protect database files.
- Restrict access to collected credential material.
- Remove temporary credential files after use.
- Do not test credentials against accounts outside the authorized scope.

### Important Notes

- Authentication behavior varies by protocol.
- Credential reuse can expose sensitive information.
- Stored credentials may persist between sessions.
- Use separate workspaces for separate engagements.

---

# 15. Workspace and Database Management

NetExec automatically stores collected information in its backend database.

The workspace system helps organize information from different security assessments.

### Database Components

| Component | Purpose |
|-----------|---------|
| Credentials | Store authentication information. |
| Hosts | Store discovered host information. |
| Shares | Store discovered SMB shares. |
| Groups | Store group information. |
| Workspaces | Separate assessment data. |
| Protocol Databases | Organize protocol-specific information. |

### Launch Database Interface

```bash
nxcdb
```

### Workspace Commands

```text
# Create a workspace
workspace create assessment01

# List workspaces
workspace list

# Switch workspace
workspace assessment01

# Return to default workspace
workspace default
```

### Access Protocol Database

```text
proto smb
```

### Return to Workspace

```text
back
```

### Display Database Help

```text
help
```

### Export Information

The database interface supports exporting different types of assessment information.

```text
help export
```

Example:

```text
export shares detailed shares.csv
```

### Database Workflow

```text
Start NetExec

      ↓

Create Workspace

      ↓

Run Enumeration

      ↓

Store Results

      ↓

Review Database

      ↓

Export Information

      ↓

Archive Assessment
```

### Best Practices

- Create a separate workspace for each engagement.
- Use descriptive workspace names.
- Export important findings.
- Protect database files containing credentials.
- Back up assessment data securely.

### Notes

- Workspaces are stored under the NetExec configuration directory.
- The default workspace is named `default`.
- Each protocol has its own database context.
- Database commands can vary between releases.

---

# 16. Output and Reporting

NetExec provides several ways to display, save, and review assessment results.

### Common Output Options

| Option | Description |
|----------|-------------|
| `--log` | Export results to a specified log file. |
| `--no-progress` | Disable the progress bar. |
| `--verbose` | Display more detailed information. |
| `--debug` | Display debug-level information. |

### Save Output

```bash
nxc smb 192.168.1.10 --log smb-assessment.log
```

### Disable Progress Bar

```bash
nxc smb 192.168.1.10 --no-progress
```

### Verbose Output

```bash
nxc smb 192.168.1.10 --verbose
```

### Debug Output

```bash
nxc smb 192.168.1.10 --debug
```

### Output Naming

Good Examples

```text
internal-smb-assessment.log

domain-enumeration.log

ldap-results.log

winrm-validation.log

assessment-2026-12-02.log
```

Avoid

```text
test.txt

scan1.log

temp.txt

newfile.log
```

### Reporting Workflow

```text
Run Assessment

      ↓

Capture Output

      ↓

Review Findings

      ↓

Organize Evidence

      ↓

Validate Results

      ↓

Generate Report

      ↓

Archive Results
```

### Best Practices

- Use descriptive filenames.
- Separate output by protocol.
- Include assessment dates.
- Protect logs containing sensitive information.
- Keep evidence organized.
- Remove secrets before sharing reports.

### Notes

- `--log` is a logging option, not a structured XML reporting format.
- NetExec output can be combined with external reporting workflows.
- Database exports and terminal logs serve different purposes.

---

# 17. Performance and Thread Management

NetExec supports concurrency controls that affect how many targets or authentication operations can be processed simultaneously.

### Common Performance Options

| Option | Description |
|----------|-------------|
| `-t` | Set the number of threads. |
| `--threads` | Set the number of threads using the long option. |
| `--timeout` | Set the maximum timeout for each thread. |
| `--jitter` | Introduce a randomized delay between authentication operations. |

### Thread Configuration

```bash
nxc smb 192.168.1.0/24 -t 5
```

### Lower Concurrency

```bash
nxc smb 192.168.1.0/24 -t 2
```

### Timeout

```bash
nxc smb 192.168.1.10 --timeout 10
```

### Jitter

```bash
nxc smb 192.168.1.10 --jitter 2
```

### Performance Comparison

| Configuration | Behavior |
|----------------|----------|
| Low Threads | Lower concurrency. |
| Medium Threads | Balanced concurrency. |
| High Threads | More concurrent operations. |
| Short Timeout | Faster failure detection. |
| Long Timeout | More time for slow responses. |
| Jitter | Introduces randomized delays. |

### Best Practices

- Start with conservative thread counts.
- Increase concurrency only when necessary.
- Consider network latency.
- Use reasonable timeouts.
- Avoid overwhelming production systems.
- Respect authentication rate limits.

### Notes

- High concurrency does not always mean better performance.
- Network conditions influence results.
- Authentication throttling and lockout policies must be considered.
- Jitter is not a guarantee of stealth or detection avoidance.

---

# 18. DNS and IPv6 Reference

NetExec supports DNS-related configuration and IPv6 functionality.

DNS configuration is especially important in Active Directory environments where hostnames and domain controllers must resolve correctly.

### Common DNS Options

| Option | Description |
|----------|-------------|
| `-6` | Enable forced IPv6. |
| `--dns-server` | Specify a DNS server. |
| `--dns-tcp` | Use TCP instead of UDP for DNS queries. |
| `--dns-timeout` | Configure DNS query timeout. |

### Specify DNS Server

```bash
nxc smb dc01.example.local --dns-server 192.168.1.1
```

### DNS over TCP

```bash
nxc smb dc01.example.local --dns-tcp
```

### DNS Timeout

```bash
nxc smb dc01.example.local --dns-timeout 5
```

### IPv6

```bash
nxc smb -6 <IPv6_TARGET>
```

### IPv6 with DNS Configuration

```bash
nxc smb -6 <IPv6_TARGET> --dns-server <DNS_SERVER>
```

### DNS Troubleshooting

```bash
# Check DNS resolution
nslookup dc01.example.local

# Check network connectivity
ping 192.168.1.10

# Check local DNS configuration
cat /etc/resolv.conf
```

### Best Practices

- Verify domain DNS resolution.
- Use the correct DNS server.
- Confirm IPv6 connectivity before using IPv6 mode.
- Check hostname resolution when Kerberos authentication fails.
- Verify that domain controllers resolve correctly.

### Notes

- DNS problems can cause authentication failures.
- IPv6 availability depends on the target network.
- DNS behavior may differ between environments.

---

# 19. Common Network Services and Ports

Understanding network ports is important when selecting the correct NetExec protocol.

### Common Ports

| Port | Protocol | Service |
|------|----------|---------|
| 21 | TCP | FTP |
| 22 | TCP | SSH |
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 111 | TCP/UDP | RPC / Portmapper |
| 135 | TCP | MSRPC / WMI-related communication |
| 139 | TCP | NetBIOS Session Service |
| 389 | TCP/UDP | LDAP |
| 445 | TCP | SMB |
| 443 | TCP | HTTPS |
| 636 | TCP | LDAPS |
| 1433 | TCP | MSSQL |
| 2049 | TCP/UDP | NFS |
| 3389 | TCP | RDP |
| 5900 | TCP | VNC |
| 5985 | TCP | WinRM HTTP |
| 5986 | TCP | WinRM HTTPS |

### Protocol-to-Port Mapping

| NetExec Protocol | Common Port |
|------------------|-------------|
| `nxc smb` | 445 |
| `nxc ssh` | 22 |
| `nxc ldap` | 389 |
| `nxc ftp` | 21 |
| `nxc wmi` | 135 |
| `nxc winrm` | 5985 |
| `nxc rdp` | 3389 |
| `nxc vnc` | 5900 |
| `nxc mssql` | 1433 |
| `nxc nfs` | 2049 |

### Best Practices

- Verify service availability before connecting.
- Check for custom service ports.
- Do not assume that every service uses its default port.
- Use Nmap or another dedicated scanner for network discovery.

### Notes

- Ports can be customized.
- Some protocols depend on additional services and dynamic ports.
- A reachable port does not guarantee successful authentication.

---

# 20. Authentication Result Interpretation

Understanding NetExec output is essential for interpreting assessment results.

### Common Result Indicators

| Indicator | Meaning |
|-----------|---------|
| `[+]` | Successful operation or authentication result. |
| `[-]` | Failed operation or authentication. |
| `[*]` | Informational message. |
| `[!]` | Warning or notable condition. |
| `(Pwn3d!)` | Indicates a significant privilege or execution capability in supported checks. |

*Exact output formatting may vary between versions and protocols.*

### Successful Authentication

Example

```text
SMB  192.168.1.10  445  SERVER01  [+] CORP\administrator:********
```

Interpretation

- The target responded.
- SMB communication succeeded.
- Authentication was accepted.

### Failed Authentication

Example

```text
SMB  192.168.1.10  445  SERVER01  [-] CORP\administrator:********
```

Possible reasons

- Incorrect password.
- Incorrect username.
- Invalid domain.
- Account restrictions.
- Authentication policy.

### Privilege Indicator

Example

```text
SMB  192.168.1.10  445  SERVER01  [+] CORP\administrator (Pwn3d!)
```

Interpretation

- The authentication succeeded.
- NetExec identified a significant access capability for the protocol.

### Important Distinctions

| Result | Interpretation |
|--------|----------------|
| Connection Successful | Service is reachable. |
| Authentication Successful | Credentials were accepted. |
| Administrative Access | Account has relevant elevated privileges. |
| Command Execution | Remote execution capability is available. |
| Enumeration Successful | Requested information was accessible. |

### Best Practices

- Do not confuse connectivity with authentication.
- Do not confuse authentication with administrative access.
- Verify privileges separately.
- Investigate unexpected failures.
- Preserve evidence for important findings.

### Notes

- Output indicators can vary by protocol.
- `(Pwn3d!)` does not have identical meaning across every protocol.
- A successful login does not automatically grant access to all resources.

---

# 21. Exit Codes and Troubleshooting

Exit codes allow shell scripts and automation tools to determine whether a command completed successfully.

### Checking Exit Codes

```bash
echo $?
```

This displays the exit status of the previously executed command in common Linux shells.

### Basic Troubleshooting

| Problem | Possible Cause | Suggested Check |
|---------|----------------|-----------------|
| Connection refused | Service unavailable | Verify service and port. |
| Connection timeout | Firewall or network issue | Check connectivity and routing. |
| Authentication failed | Invalid credentials | Verify username and password. |
| DNS resolution failed | DNS configuration | Check DNS records. |
| Kerberos failure | Domain or time issue | Verify realm, DNS, and time. |
| Permission denied | Insufficient privileges | Review account permissions. |
| Module unavailable | Unsupported module | Check module list. |
| Invalid option | Version mismatch | Review protocol help. |

### Verify NetExec Installation

```bash
nxc --version
```

### Verify Protocol Options

```bash
nxc smb --help
```

### Verify Module Availability

```bash
nxc smb -L
```

### Verify DNS

```bash
nslookup dc01.example.local
```

### Verify Network Connectivity

```bash
ping 192.168.1.10
```

### Check Local Configuration

```bash
cat /etc/resolv.conf
```

### Troubleshooting Checklist

- Verify the target IP address.
- Confirm that the required service is running.
- Verify DNS resolution.
- Check authentication credentials.
- Confirm account permissions.
- Review firewall configuration.
- Check protocol-specific options.
- Verify NetExec version compatibility.

### Notes

- Do not assume all failures are authentication failures.
- Network connectivity and application authentication are separate layers.
- Exit codes may differ depending on the command and runtime condition.
- Always inspect the actual error message.

---

# 22. Security Assessment Workflow

NetExec is most effective when used as part of a structured and authorized assessment process.

### General Workflow

```text
Define Assessment Scope

        ↓

Identify Network Targets

        ↓

Discover Available Services

        ↓

Select NetExec Protocol

        ↓

Validate Authorized Credentials

        ↓

Collect Basic Information

        ↓

Perform Enumeration

        ↓

Review Permissions

        ↓

Document Findings

        ↓

Prepare Security Report
```

### Internal Network Assessment

```text
Identify Windows Hosts

        ↓

Identify SMB Services

        ↓

Validate Authorized Accounts

        ↓

Enumerate Shares

        ↓

Review Domain Information

        ↓

Inspect Relevant Permissions

        ↓

Document Findings
```

### Active Directory Assessment

```text
Identify Domain Controller

        ↓

Connect Through LDAP

        ↓

Enumerate Users

        ↓

Enumerate Groups

        ↓

Enumerate Computers

        ↓

Review Delegation

        ↓

Collect Directory Relationships

        ↓

Prepare Findings
```

### Multi-Protocol Assessment

```text
Identify Available Services

        ↓

Select Relevant Protocols

        ↓

SMB / LDAP / WinRM / SSH / MSSQL

        ↓

Validate Access

        ↓

Collect Relevant Information

        ↓

Compare Results

        ↓

Generate Report
```

### Best Practices

- Establish a clear scope.
- Use authorized test accounts.
- Start with non-invasive checks.
- Avoid unnecessary remote execution.
- Record all assessment activity.
- Protect collected evidence.
- Follow the organization's rules of engagement.

---

# 23. NetExec One-Liners Cheat Sheet

This section provides practical NetExec commands for common assessment tasks.

All examples use documentation addresses and placeholder credentials. Replace them only with targets and accounts explicitly authorized for your assessment.

---

## Basic Commands

Display help

```bash
nxc --help
```

Check version

```bash
nxc --version
```

SMB connection

```bash
nxc smb 192.168.1.10
```

LDAP connection

```bash
nxc ldap 192.168.1.10
```

WinRM connection

```bash
nxc winrm 192.168.1.10
```

---

## Authentication

SMB authentication

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!'
```

Domain authentication

```bash
nxc smb 192.168.1.10 -d CORP -u user -p 'Password123!'
```

Local authentication

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!' --local-auth
```

NTLM hash authentication

```bash
nxc smb 192.168.1.10 -u administrator -H '<NTLM_HASH>'
```

---

## SMB Enumeration

List shares

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --shares
```

Enumerate users

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --users
```

Enumerate groups

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --groups
```

Password policy

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' --pass-pol
```

Logged-on users

```bash
nxc smb 192.168.1.10 -u administrator -p 'Password123!' --loggedon-users
```

---

## LDAP Enumeration

Users

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --users
```

Groups

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --groups
```

Computers

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --computers
```

Domain controllers

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --dc-list
```

Domain SID

```bash
nxc ldap 192.168.1.10 -u user -p 'Password123!' --get-sid
```

---

## WinRM

Authentication

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!'
```

Command execution

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!' -x "whoami"
```

PowerShell execution

```bash
nxc winrm 192.168.1.10 -u administrator -p 'Password123!' -X '$env:COMPUTERNAME'
```

---

## MSSQL

Authentication

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!'
```

SQL Server version

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!' -q "SELECT @@VERSION"
```

List databases

```bash
nxc mssql 192.168.1.10 -u sa -p 'Password123!' -q "SELECT name FROM sys.databases"
```

---

## SSH

Authentication

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!'
```

System user

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!' -x "whoami"
```

Hostname

```bash
nxc ssh 192.168.1.20 -u user -p 'Password123!' -x "hostname"
```

---

## Modules

List modules

```bash
nxc smb -L
```

Inspect module options

```bash
nxc smb -M <module_name> --options
```

Run module

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' -M <module_name>
```

Provide module arguments

```bash
nxc smb 192.168.1.10 -u user -p 'Password123!' -M <module_name> -o KEY=value
```

---

## Database

Start database interface

```bash
nxcdb
```

Create workspace

```text
workspace create assessment01
```

List workspaces

```text
workspace list
```

Access SMB database

```text
proto smb
```

Display database help

```text
help
```

---

## Performance

Set threads

```bash
nxc smb 192.168.1.10 -t 5
```

Set timeout

```bash
nxc smb 192.168.1.10 --timeout 10
```

Set jitter

```bash
nxc smb 192.168.1.10 --jitter 2
```

---

## Output

Save log

```bash
nxc smb 192.168.1.10 --log assessment.log
```

Verbose

```bash
nxc smb 192.168.1.10 --verbose
```

Debug

```bash
nxc smb 192.168.1.10 --debug
```

Disable progress

```bash
nxc smb 192.168.1.10 --no-progress
```

---

## DNS and IPv6

Specify DNS server

```bash
nxc smb dc01.example.local --dns-server 192.168.1.1
```

DNS over TCP

```bash
nxc smb dc01.example.local --dns-tcp
```

IPv6

```bash
nxc smb -6 <IPv6_TARGET>
```

---

# 24. Protocol Comparison Matrix

NetExec supports several network protocols. Understanding their capabilities helps determine which protocol is appropriate for a specific assessment.

### Protocol Overview

| Protocol | Command | Primary Purpose |
|----------|----------|-----------------|
| SMB | `nxc smb` | Windows network and share enumeration. |
| LDAP | `nxc ldap` | Active Directory enumeration. |
| WinRM | `nxc winrm` | Windows remote management. |
| MSSQL | `nxc mssql` | SQL Server assessment. |
| SSH | `nxc ssh` | Linux and Unix remote access. |
| FTP | `nxc ftp` | File transfer assessment. |
| WMI | `nxc wmi` | Windows system management. |
| RDP | `nxc rdp` | Remote desktop assessment. |
| VNC | `nxc vnc` | Remote desktop authentication. |
| NFS | `nxc nfs` | Network file share assessment. |

### Authentication Comparison

| Protocol | Password | NTLM Hash | Kerberos | Other |
|----------|:--------:|:---------:|:--------:|-------|
| SMB | Yes | Yes | Yes | Local authentication |
| LDAP | Yes | Yes | Yes | Directory authentication |
| WinRM | Yes | Yes | Supported options vary | Local authentication |
| MSSQL | Yes | Yes | Supported options vary | SQL authentication |
| SSH | Yes | No | Protocol/version dependent | SSH keys |
| FTP | Yes | No | No | Anonymous access where enabled |
| WMI | Yes | Supported options vary | Supported options vary | Windows credentials |
| RDP | Yes | Supported options vary | Supported options vary | Windows credentials |
| VNC | Yes | No | No | VNC password |
| NFS | Not applicable in the same way | No | No | Export and filesystem permissions |

*Authentication support is version- and protocol-dependent. Verify the installed protocol help.*

### Protocol Selection Guide

| Scenario | Recommended Protocol |
|----------|----------------------|
| Windows file sharing | SMB |
| Active Directory enumeration | LDAP |
| Windows remote management | WinRM |
| SQL Server assessment | MSSQL |
| Linux remote access | SSH |
| FTP service assessment | FTP |
| Windows management interfaces | WMI |
| Remote desktop validation | RDP |
| VNC access assessment | VNC |
| Network file exports | NFS |

### Feature Comparison

| Feature | SMB | LDAP | WinRM | MSSQL | SSH |
|---------|:---:|:---:|:-----:|:-----:|:---:|
| Authentication | Yes | Yes | Yes | Yes | Yes |
| Enumeration | Yes | Yes | Limited | Yes | Limited |
| Modules | Yes | Yes | Yes | Yes | Yes |
| Remote Execution | Supported | No | Supported | Supported | Supported |
| Domain Information | Yes | Yes | Limited | Limited | No |

*Feature availability depends on the protocol, account permissions, module support, and NetExec release.*

### Decision Guide

```text
Need Windows File Share Information?

          |
          v

       Use SMB

──────────────────────────

Need Active Directory Information?

          |
          v

       Use LDAP

──────────────────────────

Need Windows Remote Management?

          |
          v

       Use WinRM

──────────────────────────

Need SQL Server Information?

          |
          v

       Use MSSQL

──────────────────────────

Need Linux Remote Access?

          |
          v

       Use SSH

──────────────────────────

Need Network File Share Information?

          |
          v

       Use NFS
```

---

# Best Practices

- Always define the assessment scope before using NetExec.
- Verify target availability before selecting a protocol.
- Use the correct authentication method for each service.
- Prefer read-only enumeration during initial assessments.
- Check protocol-specific help before using unfamiliar options.
- Use separate workspaces for different engagements.
- Keep logs and database exports organized.
- Protect credentials and collected information.
- Use conservative thread counts in production environments.
- Verify findings before including them in reports.
- Keep NetExec updated and review changes between releases.

---

# Notes

- NetExec is a multi-protocol network service enumeration and assessment framework.
- The `nxc` command is the primary interface.
- Protocol-specific functionality varies.
- Modules extend the framework's capabilities.
- The backend database stores collected assessment information.
- Workspaces help separate engagements.
- NetExec is not a replacement for every specialized security tool.
- Command-line options may change between releases.
- Always check `nxc --help` and protocol-specific help for the installed version.
- Use NetExec only against systems and accounts within an explicitly authorized scope.

---

**NetExec Master Academy**

*Learn • Enumerate • Analyze • Assess*

