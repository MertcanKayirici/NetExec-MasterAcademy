# NetExec Protocol Reference

## 1. Overview

NetExec supports multiple network protocols used in infrastructure assessment, authentication testing, enumeration, and remote administration.

Each protocol provides access to a different type of network service. Protocol capabilities, authentication mechanisms, and available options vary.

This document covers:

- Supported protocols
- Default service ports
- Protocol purposes
- Authentication capabilities
- Enumeration capabilities
- Remote management capabilities
- Protocol-specific command examples
- Protocol selection guidelines

**General syntax:**

```bash
nxc <protocol> <target> [options]
```

---

## 2. Supported Protocols

NetExec supports the following protocols:

| Protocol | Command | Default Port | Primary Purpose |
|---|---|---:|---|
| Server Message Block | `smb` | 445 | Windows file sharing and administration |
| Lightweight Directory Access Protocol | `ldap` | 389 | Active Directory directory queries |
| Windows Remote Management | `winrm` | 5985 | Windows remote management |
| Microsoft SQL Server | `mssql` | 1433 | SQL Server authentication and assessment |
| Secure Shell | `ssh` | 22 | Secure remote administration |
| Remote Desktop Protocol | `rdp` | 3389 | Remote Windows desktop access |
| File Transfer Protocol | `ftp` | 21 | File transfer services |
| Windows Management Instrumentation | `wmi` | 135 | Windows system management |
| Virtual Network Computing | `vnc` | 5900 | Remote desktop access |
| Network File System | `nfs` | 2049* | Network file sharing |

*Actual NFS service ports vary by version and configuration. Port 111 is commonly used by rpcbind, while NFSv4 commonly uses TCP 2049.*

### List Available Protocols

```bash
nxc --help
```

### Display Protocol-Specific Options

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
nxc ftp --help
nxc wmi --help
nxc vnc --help
nxc nfs --help
```

---

## 3. SMB Protocol

### 3.1 Overview

**SMB (Server Message Block)** is a network protocol primarily used for file sharing, printer sharing, and remote Windows administration.

NetExec's SMB implementation provides extensive functionality for Windows and Active Directory environments.

### 3.2 Default Port

| Service | Port |
|---|---:|
| SMB over TCP | 445 |
| NetBIOS Session Service | 139 |

NetExec commonly communicates with SMB over TCP port 445.

### 3.3 Main Capabilities

- SMB connectivity checks
- Authentication testing
- Share enumeration
- User enumeration
- Group enumeration
- Session enumeration
- Password policy enumeration
- SMB signing checks
- Remote command execution in authorized contexts
- Module execution

### 3.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | Yes |
| Kerberos | Yes |
| Local account authentication | Yes |

### 3.5 Basic Commands

```bash
# Basic SMB connection
nxc smb <authorized_target>

# Password authentication
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Share enumeration
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares

# User enumeration
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users

# Group enumeration
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --groups
```

### 3.6 Important Options

| Option | Description |
|---|---|
| `--shares` | Enumerate SMB shares |
| `--users` | Enumerate users |
| `--groups` | Enumerate groups |
| `--loggedon-users` | Enumerate logged-on users |
| `--pass-pol` | Retrieve password policy |
| `--sessions` | Enumerate sessions, where supported by the installed version |
| `--disks` | Enumerate disks |
| `--computers` | Enumerate computer accounts |

### 3.7 When to Use SMB

Use SMB when assessing:

- Windows file-sharing services
- Share permissions
- Windows authentication
- Local and domain account access
- Windows administrative access

Official documentation: https://www.netexec.wiki/

---

## 4. LDAP Protocol

### 4.1 Overview

**LDAP (Lightweight Directory Access Protocol)** provides access to directory services.

In Windows environments, LDAP is commonly used to communicate with Active Directory Domain Services.

NetExec's LDAP implementation focuses on directory enumeration and domain information gathering.

### 4.2 Default Ports

| Service | Port |
|---|---:|
| LDAP | 389 |
| LDAPS | 636 |
| Global Catalog | 3268 |
| Global Catalog over SSL | 3269 |

### 4.3 Main Capabilities

- Domain information gathering
- User enumeration
- Group enumeration
- Computer enumeration
- Domain Controller discovery
- Domain SID retrieval
- LDAP query operations
- Delegation-related information gathering
- Kerberos-related Active Directory assessment
- gMSA-related enumeration

### 4.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | Supported in relevant authentication contexts |
| Kerberos | Yes |
| Anonymous access | Depends on server configuration |

### 4.5 Basic Commands

```bash
# Basic LDAP connection
nxc ldap <authorized_target>

# Authenticated connection
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Enumerate users
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users

# Enumerate groups
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --groups

# Enumerate computers
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --computers
```

### 4.6 Important Options

| Option | Description |
|---|---|
| `--users` | Enumerate domain users |
| `--groups` | Enumerate domain groups |
| `--computers` | Enumerate domain computers |
| `--dc-list` | List Domain Controllers |
| `--get-sid` | Retrieve domain SID |
| `--active-users` | Enumerate active users, where supported |
| `--gmsa` | Enumerate gMSA-related information |
| `--trusted-for-delegation` | Identify accounts trusted for delegation |
| `--find-delegation` | Find delegation-related configurations |
| `--admin-count` | Identify objects with AdminCount set |

### 4.7 When to Use LDAP

Use LDAP when assessing:

- Active Directory structure
- Domain users and groups
- Computer accounts
- Directory permissions
- Domain configuration
- Kerberos-related directory information

Official documentation: https://www.netexec.wiki/

---

## 5. WinRM Protocol

### 5.1 Overview

**WinRM (Windows Remote Management)** is Microsoft's implementation of the WS-Management protocol.

It enables remote management of Windows systems.

NetExec uses WinRM to test authentication and interact with authorized remote management sessions.

### 5.2 Default Ports

| Service | Port |
|---|---:|
| WinRM over HTTP | 5985 |
| WinRM over HTTPS | 5986 |

### 5.3 Main Capabilities

- WinRM connectivity checks
- Authentication testing
- Remote command execution
- PowerShell execution
- Windows remote management
- Supported credential collection modules

### 5.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | Supported |
| Kerberos | Depends on implementation and configuration |

### 5.5 Basic Commands

```bash
# Basic WinRM connection
nxc winrm <authorized_target>

# Password authentication
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 5.6 Important Options

```bash
nxc winrm --help
```

| Option | Description |
|---|---|
| `--local-auth` | Use local account authentication |
| `--sam` | SAM-related credential collection functionality |
| `--lsa` | LSA-related credential collection functionality |
| `--no-output` | Suppress command output in supported contexts |

### 5.7 When to Use WinRM

Use WinRM when assessing:

- Windows remote management exposure
- Remote administration permissions
- PowerShell remoting
- Windows management configurations

Official documentation: https://www.netexec.wiki/

---

## 6. MSSQL Protocol

### 6.1 Overview

**Microsoft SQL Server (MSSQL)** is a relational database management system.

NetExec's MSSQL protocol implementation supports SQL Server authentication checks and database-related assessment activities.

### 6.2 Default Port

| Service | Port |
|---|---:|
| Microsoft SQL Server | 1433 |

SQL Server can use dynamic ports or custom configured ports.

### 6.3 Main Capabilities

- SQL Server connectivity checks
- SQL authentication testing
- Windows authentication in supported contexts
- Database enumeration
- User and permission assessment
- RID-related enumeration
- SQL Server configuration assessment

### 6.4 Authentication Methods

| Method | Support |
|---|---|
| SQL username and password | Yes |
| Windows authentication | Supported |
| NTLM hash | Supported in relevant contexts |
| Kerberos | Supported in relevant contexts |

### 6.5 Basic Commands

```bash
# Basic MSSQL connection
nxc mssql <authorized_target>

# Authentication check
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Display protocol help
nxc mssql --help
```

### 6.6 Important Options

| Option | Description |
|---|---|
| `--local-auth` | Use local authentication where applicable |
| `--rid-brute` | Enumerate account identifiers using RID operations |
| `--no-output` | Suppress command output in supported contexts |

### 6.7 When to Use MSSQL

Use MSSQL when assessing:

- Database service exposure
- SQL Server authentication
- Database access permissions
- Database configuration
- Remote SQL Server administration

Official documentation: https://www.netexec.wiki/

---

## 7. SSH Protocol

### 7.1 Overview

**SSH (Secure Shell)** provides encrypted remote access to systems.

It is widely used for Linux and Unix administration, but can also be available on Windows.

### 7.2 Default Port

| Service | Port |
|---|---:|
| SSH | 22 |

### 7.3 Main Capabilities

- SSH connectivity checks
- Password authentication
- Private key authentication
- Remote shell access in authorized contexts
- SFTP-related file operations
- Privilege checks

### 7.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| Private key | Yes |
| NTLM hash | No standard SSH authentication support |

### 7.5 Basic Commands

```bash
# Basic SSH connection
nxc ssh <authorized_target>

# Password authentication
nxc ssh <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Protocol help
nxc ssh --help
```

### 7.6 Important Options

```bash
nxc ssh --help
```

Consult the installed version for available SSH-specific arguments, including private key and output-related options.

### 7.7 When to Use SSH

Use SSH when assessing:

- Linux remote access
- SSH authentication configuration
- Authorized shell access
- Private key authentication
- Remote system administration

Official documentation: https://www.netexec.wiki/

---

## 8. RDP Protocol

### 8.1 Overview

**RDP (Remote Desktop Protocol)** enables users to access and interact with remote Windows desktops.

NetExec supports RDP authentication testing and selected desktop-related operations.

### 8.2 Default Port

| Service | Port |
|---|---:|
| RDP | 3389 |

### 8.3 Main Capabilities

- RDP connectivity checks
- Authentication testing
- Network Level Authentication detection
- Screenshot functionality in supported contexts
- Remote desktop assessment

### 8.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | Supported |
| Kerberos | Supported in relevant contexts |

### 8.5 Basic Commands

```bash
# Basic RDP connection
nxc rdp <authorized_target>

# Authentication check
nxc rdp <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Protocol help
nxc rdp --help
```

### 8.6 Important Options

```bash
nxc rdp --help
```

| Option | Description |
|---|---|
| `--local-auth` | Use local account authentication |
| `--screenshot` | Capture a screenshot in supported contexts |
| `--nla-screenshot` | Screenshot functionality associated with NLA-related handling |

### 8.7 When to Use RDP

Use RDP when assessing:

- Remote desktop exposure
- NLA configuration
- Authentication behavior
- Remote desktop access permissions

Official documentation: https://www.netexec.wiki/

---

## 9. FTP Protocol

### 9.1 Overview

**FTP (File Transfer Protocol)** is a network protocol used to transfer files between systems.

NetExec provides basic FTP authentication and file-related assessment functionality.

### 9.2 Default Ports

| Service | Port |
|---|---:|
| FTP Control | 21 |
| FTP Data | 20 in traditional active-mode configurations |

Passive FTP commonly uses additional configured data ports.

### 9.3 Main Capabilities

- FTP connectivity checks
- Username and password authentication
- Directory listing
- File transfer functionality in supported contexts

### 9.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | No |
| Kerberos | No standard FTP authentication support |

### 9.5 Basic Commands

```bash
# Basic FTP connection
nxc ftp <authorized_target>

# Authentication check
nxc ftp <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Protocol help
nxc ftp --help
```

### 9.6 Important Options

```bash
nxc ftp --help
```

| Option | Description |
|---|---|
| `--ls` | List directory contents in supported contexts |

### 9.7 When to Use FTP

Use FTP when assessing:

- Legacy file transfer services
- Authentication configuration
- Directory exposure
- File access permissions

Official documentation: https://www.netexec.wiki/

---

## 10. WMI Protocol

### 10.1 Overview

**WMI (Windows Management Instrumentation)** is a Windows management infrastructure used to retrieve system information and perform administrative operations.

NetExec provides a dedicated WMI protocol implementation.

### 10.2 Common Ports

| Service | Port |
|---|---:|
| RPC Endpoint Mapper | 135 |
| Dynamic RPC ports | Configuration-dependent |

WMI remote management can require additional RPC connectivity beyond TCP 135.

### 10.3 Main Capabilities

- WMI connectivity checks
- Authentication testing
- WMI query functionality
- Remote management operations
- Command execution in authorized contexts

### 10.4 Authentication Methods

| Method | Support |
|---|---|
| Username and password | Yes |
| NTLM hash | Supported |
| Kerberos | Supported in relevant contexts |

### 10.5 Basic Commands

```bash
# Basic WMI connection
nxc wmi <authorized_target>

# Authentication check
nxc wmi <authorized_target> \
    -u <lab_username> \
    -p <lab_password>

# Protocol help
nxc wmi --help
```

### 10.6 Important Options

```bash
nxc wmi --help
```

| Option | Description |
|---|---|
| `--local-auth` | Use local account authentication |
| `--wmi-query` | Execute a WMI query where supported |
| `--no-output` | Suppress output in supported contexts |

### 10.7 When to Use WMI

Use WMI when assessing:

- Windows management interfaces
- RPC-based remote administration
- System information access
- WMI permissions
- Remote management configurations

Official documentation: https://www.netexec.wiki/

---

## 11. VNC Protocol

### 11.1 Overview

**VNC (Virtual Network Computing)** is a remote desktop technology based on the Remote Framebuffer protocol.

NetExec provides VNC authentication checks and screenshot-related functionality.

### 11.2 Default Port

| Service | Port |
|---|---:|
| VNC | 5900 |

VNC display numbers can map to different ports.

### 11.3 Main Capabilities

- VNC connectivity checks
- Password authentication
- Screenshot retrieval in supported contexts

### 11.4 Authentication Methods

| Method | Support |
|---|---|
| VNC password | Yes |
| Username and password | Not generally used by traditional VNC authentication |
| NTLM hash | No |

### 11.5 Basic Commands

```bash
# Basic VNC connection
nxc vnc <authorized_target>

# Authentication check
nxc vnc <authorized_target> \
    -p <lab_password>

# Protocol help
nxc vnc --help
```

### 11.6 Important Options

```bash
nxc vnc --help
```

| Option | Description |
|---|---|
| `--screenshot` | Retrieve a screenshot in supported contexts |

### 11.7 When to Use VNC

Use VNC when assessing:

- Remote desktop services
- VNC password configuration
- Exposed graphical sessions
- Remote desktop security

Official documentation: https://www.netexec.wiki/

---

## 12. NFS Protocol

### 12.1 Overview

**NFS (Network File System)** is a distributed file system protocol that allows systems to access remote directories over a network.

NetExec provides NFS enumeration and file-related functionality.

### 12.2 Common Ports

| Service | Port |
|---|---:|
| rpcbind / portmapper | 111 |
| NFS | 2049 |

NFSv3 may involve additional RPC services and dynamically assigned ports.

### 12.3 Main Capabilities

- NFS service enumeration
- Export enumeration
- Share discovery
- Directory listing
- File access operations in supported contexts

### 12.4 Authentication Model

NFS authentication and authorization are different from SMB or LDAP authentication.

Depending on the NFS version and configuration, access may be based on:

- UNIX UID and GID
- Export restrictions
- Host-based access rules
- Kerberos security flavors

Traditional AUTH_SYS relies on client-supplied UID and GID values rather than a conventional username/password login.

### 12.5 Basic Commands

```bash
# Basic NFS connection
nxc nfs <authorized_target>

# Protocol help
nxc nfs --help
```

### 12.6 Important Options

```bash
nxc nfs --help
```

Common NFS-related functionality includes:

| Option | Description |
|---|---|
| `--shares` | Display available shares |
| `--enum-shares` | Enumerate NFS exports |
| `--ls` | List directory contents in supported contexts |

### 12.7 When to Use NFS

Use NFS when assessing:

- Linux and Unix file-sharing services
- Export configurations
- Network file permissions
- Remote filesystem exposure

Official documentation: https://www.netexec.wiki/

---

## 13. Protocol Capability Comparison

The following table summarizes the general capabilities documented for NetExec protocol implementations.

| Protocol | Authentication | Enumeration | Remote Execution | File Operations |
|---|---|---|---|---|
| SMB | Password, hash, Kerberos | Extensive | Yes, supported methods | Yes |
| LDAP | Password, hash, Kerberos | Extensive directory enumeration | No general command execution | No general file operations |
| WinRM | Password, hash | Limited protocol-specific enumeration | Yes | Limited |
| MSSQL | SQL credentials, Windows authentication | Database-related | Supported methods | Supported methods |
| SSH | Password, private key | Limited | Yes | SFTP-related |
| RDP | Password, hash, Kerberos | Limited | UI-related capabilities | Limited |
| FTP | Password | Directory listing | No | Yes |
| WMI | Password, hash, Kerberos | WMI queries | Yes | No general file operations |
| VNC | VNC password | Limited | No general command execution | No general file operations |
| NFS | Export and filesystem access model | Export and directory enumeration | No general remote shell | Yes |

**Important:** This is a high-level comparison, not a guarantee that every capability is enabled in every installation. Server configuration, permissions, dependencies, and NetExec version affect actual behavior.

---

## 14. Protocol Selection Guide

| Assessment Objective | Recommended Protocol |
|---|---|
| Windows file-sharing assessment | SMB |
| Active Directory enumeration | LDAP |
| Windows remote administration | WinRM |
| SQL Server assessment | MSSQL |
| Linux remote access | SSH |
| Windows desktop access | RDP |
| File transfer assessment | FTP |
| Windows management and queries | WMI |
| Remote graphical access | VNC |
| Linux network file-sharing assessment | NFS |

### Example Decision Process

```text
What service are you assessing?
            |
            v
   Identify the exposed service
            |
            v
   Select the matching protocol
            |
            v
    Check protocol-specific help
            |
            v
     Verify connectivity
            |
            v
     Test authorized access
            |
            v
       Enumerate safely
            |
            v
      Record observations
```

---

## 15. Common Protocol Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Connection refused | Service is not listening | Verify service and port |
| Connection timeout | Firewall or routing issue | Check network path |
| Authentication failure | Incorrect credentials | Verify account and authentication method |
| Access denied | Insufficient permissions | Review server-side permissions |
| Protocol negotiation failure | Incompatible protocol settings | Review server configuration |
| DNS resolution failure | Incorrect hostname resolution | Check DNS configuration |
| Incomplete enumeration | Insufficient permissions | Review access rights |
| Unexpected option error | Version mismatch | Check protocol help |

### Diagnostic Commands

```bash
# Check NetExec version
nxc --version

# Check available protocols
nxc --help

# Check SMB options
nxc smb --help

# Check LDAP options
nxc ldap --help

# Check WinRM options
nxc winrm --help

# Enable debug output
nxc smb <authorized_target> --debug
```

---

## 16. Best Practices

1. Identify the target service before selecting a protocol.
2. Verify default ports but account for custom service configurations.
3. Use protocol-specific help to confirm available arguments.
4. Understand the authentication model of each protocol.
5. Distinguish successful authentication from administrative authorization.
6. Use dedicated lab credentials.
7. Avoid assuming that an option supported by SMB is also supported by LDAP or WinRM.
8. Document service exposure and access permissions separately.
9. Record the NetExec version used during an assessment.
10. Restrict testing to authorized systems.

---

## 17. References

### Official NetExec Documentation

- [Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Wiki Source — Protocol Documentation](https://github.com/Pennyw0rth/NetExec-Wiki)

### Additional References

- [Kali Linux NetExec Package](https://www.kali.org/tools/netexec/)
- [Microsoft SMB Documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Microsoft WinRM Documentation](https://learn.microsoft.com/en-us/windows/win32/winrm/portal)
- [Microsoft LDAP Documentation](https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-adsi-provider)

---

## 18. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 02 - NetExec Protocols |
| Document Type | Protocol Reference |
| Language | English |
| Tool | NetExec |
| Protocol Count | 10 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*