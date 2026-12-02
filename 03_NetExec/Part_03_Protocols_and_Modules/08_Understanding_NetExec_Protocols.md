# 08. Understanding NetExec Protocols

## 1. Overview

NetExec supports multiple network protocols through a unified command-line interface.

Each protocol provides a different way to communicate with network services. Some protocols are primarily used for Windows network environments, while others provide access to remote administration, directory services, file sharing, or database systems.

Although NetExec provides a consistent command structure, the underlying functionality differs between protocols.

For example:

- SMB provides access to Windows file-sharing services.
- LDAP enables interaction with directory services.
- WinRM provides Windows remote management capabilities.
- SSH provides secure remote access to systems.
- MSSQL enables interaction with Microsoft SQL Server.
- FTP provides file transfer functionality.

Understanding these differences is essential when selecting the appropriate protocol for an assessment.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what a network protocol is.
- Identify the protocols supported by NetExec.
- Describe the purpose of each supported protocol.
- Understand the differences between protocol capabilities.
- Identify common protocol ports.
- Select an appropriate protocol for a given assessment objective.
- Understand why protocol-specific options differ.
- Explore available protocol options through the NetExec CLI.

## 3. What Is a Network Protocol?

A network protocol is a set of rules that defines how devices communicate over a network.

Protocols specify how information is exchanged, how communication is established, and how systems interpret requests and responses.

Different network services use different protocols because they perform different tasks.

For example:

| Protocol | Primary Purpose |
|---|---|
| SMB | File sharing and Windows network communication |
| LDAP | Directory service communication |
| SSH | Secure remote access |
| WinRM | Windows remote management |
| MSSQL | Database communication |
| RDP | Remote desktop access |
| FTP | File transfer |
| VNC | Remote graphical access |
| WMI | Windows management |
| NFS | Network file sharing |

NetExec implements support for these protocols so that users can interact with multiple network services through one tool.

## 4. Protocols Supported by NetExec

The official NetExec documentation lists the following protocols:

| Protocol | Command | Primary Purpose |
|---|---|---|
| Server Message Block | `smb` | Windows file sharing and network enumeration |
| Secure Shell | `ssh` | Secure remote access |
| Lightweight Directory Access Protocol | `ldap` | Directory service interaction |
| File Transfer Protocol | `ftp` | File transfer |
| Windows Management Instrumentation | `wmi` | Windows system management |
| Windows Remote Management | `winrm` | Remote Windows administration |
| Remote Desktop Protocol | `rdp` | Remote graphical desktop access |
| Virtual Network Computing | `vnc` | Remote graphical access |
| Microsoft SQL Server | `mssql` | Database interaction |
| Network File System | `nfs` | Network file sharing |

The available protocol list can vary with the installed NetExec version.

To display the protocols available in your installation:

```bash
nxc --help
```

The output includes a section similar to:

```text
Available Protocols:

smb
ssh
ldap
ftp
wmi
winrm
rdp
vnc
mssql
nfs
```

## 5. SMB — Server Message Block

<image-placeholder>

SMB is a network protocol commonly used in Windows environments.

It allows systems to share files, directories, printers, and other network resources.

NetExec's SMB implementation provides extensive functionality for Windows network assessments.

### 5.1 Main Characteristics

- Commonly uses TCP port `445`.
- Supports file and printer sharing.
- Supports Windows authentication mechanisms.
- Can enumerate available shares.
- Can collect information about users and groups.
- Supports several authentication methods.
- Provides protocol-specific modules and operations.

### 5.2 Common Assessment Activities

SMB can be used to:

- Identify SMB services.
- Collect server information.
- Enumerate shared directories.
- Review share permissions.
- Enumerate users and groups.
- Examine session information.
- Validate authorized credentials.

### 5.3 Basic Command

```bash
nxc smb <authorized_target>
```

Example with authorized lab credentials:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

### 5.4 Display SMB Options

```bash
nxc smb --help
```

SMB is one of the most feature-rich protocol implementations in NetExec.

## 6. LDAP — Lightweight Directory Access Protocol

LDAP is a protocol used to access and manage directory information.

In Windows domain environments, LDAP is commonly associated with Active Directory.

A directory service stores information about objects such as:

- Users.
- Groups.
- Computers.
- Organizational units.
- Domain controllers.
- Directory permissions.

### 6.1 Main Characteristics

- Commonly uses TCP port `389`.
- LDAP over TLS commonly uses TCP port `636`.
- Provides access to directory information.
- Supports directory queries.
- Can be used to collect Active Directory information.
- Supports protocol-specific authentication methods.

### 6.2 Common Assessment Activities

LDAP can be used to:

- Enumerate domain users.
- Enumerate groups.
- Identify computers.
- Collect domain information.
- Identify domain controllers.
- Examine directory relationships.
- Review selected directory security configurations.

### 6.3 Basic Command

```bash
nxc ldap <authorized_domain_controller>
```

With authorized credentials:

```bash
nxc ldap <authorized_domain_controller> -u <lab_username> -p <lab_password>
```

### 6.4 Display LDAP Options

```bash
nxc ldap --help
```

LDAP is particularly important when assessing Active Directory environments.

## 7. SSH — Secure Shell

SSH is a protocol that provides secure remote access to systems.

It is widely used on Linux and Unix-like systems, although it is also available on other platforms.

### 7.1 Main Characteristics

- Commonly uses TCP port `22`.
- Provides encrypted remote communication.
- Supports password authentication.
- Supports public-key authentication.
- Provides remote shell access.
- Can support secure file transfer through SFTP.

### 7.2 Common Assessment Activities

SSH can be used to:

- Identify SSH services.
- Validate authorized credentials.
- Review remote access permissions.
- Inspect available system information.
- Evaluate account privileges.
- Perform authorized remote administration.

### 7.3 Basic Command

```bash
nxc ssh <authorized_target>
```

With authorized credentials:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

### 7.4 Display SSH Options

```bash
nxc ssh --help
```

SSH is particularly useful when assessing Linux-based infrastructure.

## 8. WinRM — Windows Remote Management

WinRM is Microsoft's implementation of the WS-Management protocol.

It provides remote management capabilities for Windows systems.

WinRM is commonly used by administrators to manage remote Windows machines.

### 8.1 Main Characteristics

- Commonly uses TCP port `5985` for HTTP.
- Commonly uses TCP port `5986` for HTTPS.
- Supports remote management operations.
- Provides command and PowerShell execution capabilities.
- Supports Windows authentication mechanisms.

### 8.2 Common Assessment Activities

WinRM can be used to:

- Identify remote management services.
- Validate authorized credentials.
- Evaluate remote access permissions.
- Perform authorized remote administration.
- Execute approved PowerShell operations.

### 8.3 Basic Command

```bash
nxc winrm <authorized_target>
```

With authorized credentials:

```bash
nxc winrm <authorized_target> -u <lab_username> -p <lab_password>
```

### 8.4 Display WinRM Options

```bash
nxc winrm --help
```

WinRM is particularly relevant when assessing Windows remote administration configurations.

## 9. MSSQL — Microsoft SQL Server

MSSQL refers to Microsoft's relational database management system, SQL Server.

NetExec provides functionality for interacting with SQL Server instances.

### 9.1 Main Characteristics

- Commonly uses TCP port `1433`.
- Supports database authentication mechanisms.
- Allows interaction with SQL Server.
- Provides database-related enumeration functionality.
- Supports protocol-specific operations.

### 9.2 Common Assessment Activities

MSSQL can be used to:

- Identify SQL Server instances.
- Validate authorized database credentials.
- Enumerate database information.
- Review accessible database objects.
- Evaluate database permissions.
- Examine selected server configuration settings.

### 9.3 Basic Command

```bash
nxc mssql <authorized_target>
```

With authorized credentials:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password>
```

### 9.4 Display MSSQL Options

```bash
nxc mssql --help
```

MSSQL is important when assessing database infrastructure and database access controls.

## 10. RDP — Remote Desktop Protocol

RDP is a Microsoft protocol that enables remote graphical access to Windows systems.

It allows a user to interact with a remote desktop environment.

### 10.1 Main Characteristics

- Commonly uses TCP port `3389`.
- Provides graphical remote access.
- Supports Windows authentication mechanisms.
- Can involve Network Level Authentication (NLA).
- Supports remote desktop sessions.

### 10.2 Common Assessment Activities

RDP can be used to:

- Identify remote desktop services.
- Validate authorized credentials.
- Examine authentication behavior.
- Review remote desktop access.
- Capture screenshots where supported.

### 10.3 Basic Command

```bash
nxc rdp <authorized_target>
```

With authorized credentials:

```bash
nxc rdp <authorized_target> -u <lab_username> -p <lab_password>
```

### 10.4 Display RDP Options

```bash
nxc rdp --help
```

RDP is particularly relevant when reviewing remote graphical access policies.

## 11. FTP — File Transfer Protocol

FTP is a protocol designed for transferring files between systems.

It is commonly used in older infrastructure and some specialized environments.

### 11.1 Main Characteristics

- Commonly uses TCP port `21` for control connections.
- Uses separate data connections.
- Supports directory listing and file transfer.
- May support anonymous access.
- Traditional FTP does not encrypt credentials or transferred data.

### 11.2 Common Assessment Activities

FTP can be used to:

- Identify FTP services.
- Validate authorized credentials.
- Review accessible directories.
- Examine file permissions.
- Identify anonymous access configurations.

### 11.3 Basic Command

```bash
nxc ftp <authorized_target>
```

With authorized credentials:

```bash
nxc ftp <authorized_target> -u <lab_username> -p <lab_password>
```

### 11.4 Display FTP Options

```bash
nxc ftp --help
```

FTP assessments should consider the security implications of unencrypted communication.

## 12. VNC — Virtual Network Computing

VNC is a technology that provides remote graphical access to another computer.

It allows users to view and interact with a remote desktop.

### 12.1 Main Characteristics

- Commonly uses TCP port `5900`.
- Provides graphical remote access.
- Supports remote screen interaction.
- Authentication behavior depends on the VNC implementation.
- Can expose remote desktop information.

### 12.2 Common Assessment Activities

VNC can be used to:

- Identify VNC services.
- Review authentication configuration.
- Validate authorized access.
- Capture screenshots where supported.
- Evaluate remote graphical access exposure.

### 12.3 Basic Command

```bash
nxc vnc <authorized_target>
```

With authorized credentials:

```bash
nxc vnc <authorized_target> -p <lab_password>
```

### 12.4 Display VNC Options

```bash
nxc vnc --help
```

VNC is relevant when assessing systems that provide remote graphical access outside traditional RDP environments.

## 13. WMI — Windows Management Instrumentation

WMI is a Windows management technology that provides access to system information and management functionality.

It enables administrators and management applications to query Windows system components.

### 13.1 Main Characteristics

- Uses Windows management infrastructure.
- Commonly relies on DCOM/RPC communication.
- Often involves TCP port `135` for RPC endpoint mapping.
- Can use additional dynamic RPC ports.
- Supports system information queries.
- Provides remote management functionality.

### 13.2 Common Assessment Activities

WMI can be used to:

- Collect Windows system information.
- Query system configuration.
- Validate authorized credentials.
- Evaluate remote management access.
- Perform authorized management operations.

### 13.3 Basic Command

```bash
nxc wmi <authorized_target>
```

With authorized credentials:

```bash
nxc wmi <authorized_target> -u <lab_username> -p <lab_password>
```

### 13.4 Display WMI Options

```bash
nxc wmi --help
```

WMI is particularly relevant when assessing Windows management and remote administration configurations.

## 14. NFS — Network File System

NFS is a network file-sharing protocol commonly used in Unix and Linux environments.

It allows systems to access remote directories as network-mounted file systems.

### 14.1 Main Characteristics

- Commonly uses TCP or UDP port `2049` for NFS.
- Provides remote file-system access.
- Supports exported directories.
- Uses export and permission configurations.
- Can involve RPC services such as `rpcbind`, commonly associated with port `111`.

### 14.2 Common Assessment Activities

NFS can be used to:

- Identify NFS services.
- Enumerate exported directories.
- Review export permissions.
- Examine accessible file systems.
- Evaluate file-sharing configurations.

### 14.3 Basic Command

```bash
nxc nfs <authorized_target>
```

### 14.4 Display NFS Options

```bash
nxc nfs --help
```

NFS is especially relevant when reviewing shared storage in Unix and Linux infrastructure.

## 15. Protocol Comparison

The following table provides a high-level comparison of NetExec's supported protocols.

| Protocol | Common Port | Typical Environment | Main Assessment Focus |
|---|---:|---|---|
| SMB | 445 | Windows | Shares and Windows network information |
| LDAP | 389 / 636 | Active Directory | Directory information |
| SSH | 22 | Linux / Unix | Remote access |
| WinRM | 5985 / 5986 | Windows | Remote management |
| MSSQL | 1433 | Database servers | SQL Server access |
| RDP | 3389 | Windows | Remote desktop |
| FTP | 21 | Mixed | File transfer |
| VNC | 5900 | Mixed | Remote graphical access |
| WMI | 135 + dynamic RPC | Windows | System management |
| NFS | 2049 | Linux / Unix | Network file sharing |

**Important:** These are common default ports, not guaranteed service ports. Services can be configured to use non-default ports. Always verify the actual service configuration.

## 16. Choosing the Appropriate Protocol

The correct protocol depends on the assessment objective and the services available on the target.

Consider these scenarios:

### Scenario 1 — Windows File Sharing

Objective:

Review available shared directories on a Windows server.

Recommended protocol:

```bash
nxc smb <authorized_target>
```

Reason:

SMB provides access to Windows file-sharing functionality.

### Scenario 2 — Active Directory Information

Objective:

Collect directory information from an authorized domain controller.

Recommended protocol:

```bash
nxc ldap <authorized_domain_controller>
```

Reason:

LDAP provides access to directory objects and attributes.

### Scenario 3 — Linux Remote Access

Objective:

Review SSH access to an authorized Linux server.

Recommended protocol:

```bash
nxc ssh <authorized_target>
```

Reason:

SSH provides secure remote access.

### Scenario 4 — Windows Remote Administration

Objective:

Review the remote management configuration of a Windows machine.

Recommended protocol:

```bash
nxc winrm <authorized_target>
```

Reason:

WinRM provides Windows remote management capabilities.

### Scenario 5 — Database Assessment

Objective:

Review access to a Microsoft SQL Server instance.

Recommended protocol:

```bash
nxc mssql <authorized_target>
```

Reason:

MSSQL provides SQL Server-specific interaction.

### Scenario 6 — Remote Desktop Exposure

Objective:

Review remote desktop access on a Windows machine.

Recommended protocol:

```bash
nxc rdp <authorized_target>
```

Reason:

RDP provides access to the remote desktop service.

## 17. Protocol Options and Command Structure

NetExec uses a common command structure:

```bash
nxc <protocol> <target> [options]
```

For example:

```bash
nxc smb <authorized_target> --help
```

```bash
nxc ldap <authorized_target> --help
```

```bash
nxc ssh <authorized_target> --help
```

Each protocol provides its own set of options.

This is important because protocol capabilities are not identical.

For example:

| Feature | SMB | LDAP | SSH |
|---|---|---|---|
| Host information | Yes | Directory-related information | Service-related information |
| User enumeration | Yes | Yes | Not a general directory enumeration feature |
| Share enumeration | Yes | No | No |
| Directory queries | No | Yes | No |
| Remote shell | Supported methods | No general shell functionality | Yes |
| Protocol-specific modules | Yes | Yes | Yes |

The table describes broad capability differences, not an exhaustive feature list.

### 17.1 Listing Protocols

```bash
nxc --help
```

### 17.2 Listing Protocol Options

```bash
nxc <protocol> --help
```

### 17.3 Listing Protocol Modules

```bash
nxc <protocol> -L
```

### 17.4 Inspecting Module Options

```bash
nxc <protocol> -M <module_name> --options
```

These commands help identify which features are available in the installed version.

## 18. Important Differences Between Protocols

Not all protocols provide the same capabilities.

### 18.1 Authentication Differences

Different protocols support different authentication mechanisms.

Examples:

- SMB supports password, NTLM hash, and Kerberos authentication.
- LDAP supports directory authentication mechanisms, including password-based and Kerberos-related workflows.
- SSH supports password and key-based authentication.
- VNC commonly uses its own password-based authentication mechanism.

The supported authentication methods depend on the implementation and configuration.

### 18.2 Enumeration Differences

The information available depends on the service.

For example:

- SMB can expose share and session information.
- LDAP can expose directory objects.
- MSSQL can expose database information.
- NFS can expose exported file systems.
- FTP can expose directory listings.

### 18.3 Remote Operation Differences

Remote operations are also protocol-dependent.

For example:

- SSH provides a remote shell.
- WinRM supports Windows remote management.
- WMI provides Windows management operations.
- LDAP focuses on directory operations rather than providing a general remote shell.

A successful connection to one protocol does not imply that the same operation is possible through another.

## 19. Practical Exercises

### Exercise 1 — Identify Available Protocols

Run:

```bash
nxc --help
```

Record all available protocols in your installation.

Answer:

1. How many protocols are listed?
2. Which protocols are associated with Windows?
3. Which protocols are commonly used in Linux environments?
4. Which protocols are associated with databases or file sharing?

### Exercise 2 — Compare Protocol Options

Run:

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

```bash
nxc ssh --help
```

Record:

- Authentication options.
- Enumeration options.
- Protocol-specific options.
- Module-related options.

Explain why these options differ.

### Exercise 3 — Identify Default Ports

Match each protocol with its commonly used port:

| Protocol | Your Answer |
|---|---|
| SMB | ? |
| LDAP | ? |
| SSH | ? |
| WinRM | ? |
| MSSQL | ? |
| RDP | ? |
| FTP | ? |
| VNC | ? |
| NFS | ? |

### Exercise 4 — Select the Protocol

Choose the most appropriate protocol for each objective.

1. Enumerate Active Directory users.
2. Review Windows shared directories.
3. Assess SSH access on a Linux machine.
4. Review a SQL Server instance.
5. Evaluate remote desktop exposure.
6. Review NFS exports.

Explain your choices.

### Exercise 5 — Create a Protocol Reference

Create a Markdown table containing:

- Protocol name.
- NetExec command.
- Common port.
- Main purpose.
- Typical assessment activities.

Save it as:

```text
protocol-reference.md
```

## 20. Knowledge Check

### Question 1

Which protocol is primarily used for Windows file sharing?

A. FTP  
B. SMB  
C. SSH  
D. NFS  

### Question 2

Which protocol is commonly used to interact with Active Directory directory information?

A. LDAP  
B. VNC  
C. FTP  
D. RDP  

### Question 3

Which protocol commonly uses TCP port 22?

A. SMB  
B. MSSQL  
C. SSH  
D. WinRM  

### Question 4

Which protocol provides Windows remote management functionality?

A. NFS  
B. FTP  
C. WinRM  
D. VNC  

### Question 5

Which protocol is used to interact with Microsoft SQL Server?

A. MSSQL  
B. LDAP  
C. SMB  
D. SSH  

### Question 6

Which protocol provides remote graphical access and commonly uses port 3389?

A. VNC  
B. RDP  
C. NFS  
D. FTP  

### Question 7

Which protocol is commonly associated with network file sharing on Unix and Linux systems?

A. LDAP  
B. NFS  
C. MSSQL  
D. WinRM  

### Question 8

Which command displays the available options for a selected protocol?

A. `nxc --install`  
B. `nxc <protocol> --help`  
C. `nxc --database`  
D. `nxc --remove`  

### Question 9

Why do protocol-specific options differ?

A. Every protocol performs exactly the same operation  
B. Each protocol has different capabilities and technical requirements  
C. NetExec does not support authentication  
D. All protocols use the same network port  

### Question 10

Which statement is correct?

A. Successful SMB authentication guarantees LDAP access.  
B. All protocols support identical authentication methods.  
C. Each protocol must be evaluated according to its own capabilities and configuration.  
D. Every network service uses its default port.

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | C |
| 4 | C |
| 5 | A |
| 6 | B |
| 7 | B |
| 8 | B |
| 9 | B |
| 10 | C |

## 21. Key Takeaways

- NetExec supports ten documented protocols.
- Each protocol provides access to a different type of network service.
- SMB is particularly important in Windows environments.
- LDAP is important for directory service and Active Directory assessments.
- SSH provides secure remote access.
- WinRM provides Windows remote management.
- MSSQL supports SQL Server interaction.
- RDP and VNC provide remote graphical access.
- FTP and NFS provide different types of file-sharing functionality.
- WMI provides Windows management functionality.
- Default ports are useful reference points but are not guaranteed.
- Protocol options and authentication capabilities differ.
- `nxc --help` displays available protocols.
- `nxc <protocol> --help` displays protocol-specific options.

## 22. Next Lesson

**Lesson 09 — SMB Protocol**

In the next lesson, we will examine SMB in greater technical detail.

Topics will include:

- SMB fundamentals.
- SMB versions.
- SMB communication.
- SMB authentication.
- Shares and permissions.
- SMB security considerations.
- NetExec's SMB implementation.

## 23. References

1. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

2. NetExec Official GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

3. NetExec Protocol Implementations  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/protocols

4. NetExec Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

5. Microsoft Learn — Server Message Block  
   https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview

6. Microsoft Learn — Windows Remote Management  
   https://learn.microsoft.com/en-us/windows/win32/winrm/portal

7. Microsoft Learn — Windows Management Instrumentation  
   https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page

8. OpenLDAP Documentation  
   https://www.openldap.org/doc/

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>