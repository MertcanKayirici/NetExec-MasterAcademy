# NetExec Command Reference

## 1. Overview

This document provides a practical command reference for NetExec (NXC).

It is designed as a quick-access technical resource covering:

- General command syntax
- Global command-line options
- Protocol selection
- Target specification
- Authentication arguments
- Enumeration commands
- Module management
- Output and logging
- Database and workspace commands
- Troubleshooting and command discovery

**Primary command:** `nxc`

**Alternative executable:** `netexec`

> **Version Notice:** NetExec options may change between releases. Always verify commands against the locally installed version using `nxc --help` and `nxc <protocol> --help`.

---

## 2. General Command Syntax

The general NetExec command structure is:

```bash
nxc <protocol> <target> [options]
```

A more detailed structure:

```bash
nxc <protocol> <target> \
    -u <lab_username> \
    -p <lab_password> \
    [protocol_options] \
    [-M <module>] \
    [-o KEY=VALUE]
```

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `<protocol>` | Protocol to use |
| `<target>` | Target host, range, or target file |
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `-M` | Module selection |
| `-o` | Module-specific option |

### Basic Examples

```bash
# Display general help
nxc --help

# Display installed version
nxc --version

# Display SMB-specific help
nxc smb --help

# Test SMB connectivity
nxc smb <authorized_target>

# Test LDAP connectivity
nxc ldap <authorized_target>

# Test WinRM connectivity
nxc winrm <authorized_target>
```

---

## 3. General Command-Line Options

Global options control NetExec's execution behavior.

| Option | Description |
|---|---|
| `-h`, `--help` | Display general help |
| `--version` | Display NetExec version |
| `-t`, `--threads` | Set concurrent worker threads |
| `--timeout` | Set connection timeout |
| `--jitter` | Add randomized delay between authentication attempts |
| `--no-progress` | Disable progress-bar output |
| `--log` | Export command results to a specified log file |
| `--verbose` | Enable verbose output |
| `--debug` | Enable debug-level output |
| `-6` | Force IPv6 |
| `--dns-server` | Specify DNS server |
| `--dns-tcp` | Use TCP for DNS queries |
| `--dns-timeout` | Set DNS query timeout |

### 3.1 Version and Help

```bash
# Version
nxc --version

# General help
nxc --help

# Protocol-specific help
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
```

### 3.2 Thread Management

```bash
# Use a custom thread count
nxc smb <authorized_target_range> -t 5

# Use a lower concurrency level
nxc smb <authorized_target_range> --threads 2
```

Threads control concurrent operations. Higher values do not necessarily improve results and may increase network load.

### 3.3 Timeout Management

```bash
# Set connection timeout
nxc smb <authorized_target> --timeout 10
```

Use a timeout appropriate for the network environment.

### 3.4 Jitter

```bash
# Set a randomized delay interval
nxc smb <authorized_target> --jitter 2-5
```

Jitter introduces randomized delays between authentication attempts. Its availability and behavior should be checked against the installed version.

### 3.5 Verbose and Debug Output

```bash
# Verbose output
nxc smb <authorized_target> --verbose

# Debug output
nxc smb <authorized_target> --debug
```

| Mode | Purpose |
|---|---|
| Normal | Standard execution information |
| Verbose | Additional operational details |
| Debug | Detailed diagnostic information |

### 3.6 DNS Options

```bash
# Specify a DNS server
nxc smb <authorized_hostname> --dns-server <authorized_target>

# Use DNS over TCP
nxc smb <authorized_hostname> --dns-tcp

# Set DNS timeout
nxc smb <authorized_hostname> --dns-timeout 5

# Force IPv6
nxc smb <authorized_target> -6
```

---

## 4. Protocol Selection

NetExec uses protocol-specific subcommands.

```bash
nxc <protocol> <target> [options]
```

### 4.1 Available Protocols

| Protocol | Description | Common Port |
|---|---|---:|
| `smb` | Server Message Block | 445 |
| `ldap` | Lightweight Directory Access Protocol | 389 |
| `winrm` | Windows Remote Management | 5985 |
| `mssql` | Microsoft SQL Server | 1433 |
| `ssh` | Secure Shell | 22 |
| `rdp` | Remote Desktop Protocol | 3389 |
| `ftp` | File Transfer Protocol | 21 |
| `wmi` | Windows Management Instrumentation | 135 |
| `vnc` | Virtual Network Computing | 5900 |
| `nfs` | Network File System | 2049* |

*The NFS service may also use additional ports, depending on its configuration and version.*

### 4.2 Protocol Help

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

### 4.3 Basic Protocol Commands

```bash
# SMB
nxc smb <authorized_target>

# LDAP
nxc ldap <authorized_target>

# WinRM
nxc winrm <authorized_target>

# MSSQL
nxc mssql <authorized_target>

# SSH
nxc ssh <authorized_target>

# RDP
nxc rdp <authorized_target>

# FTP
nxc ftp <authorized_target>

# WMI
nxc wmi <authorized_target>

# VNC
nxc vnc <authorized_target>

# NFS
nxc nfs <authorized_target>
```

> Not every protocol supports the same authentication methods, enumeration options, or modules.

---

## 5. Target Specification

NetExec accepts different target formats.

### 5.1 Single IP Address

```bash
nxc smb <authorized_target>
```

### 5.2 Hostname

```bash
nxc smb <authorized_hostname>
```

### 5.3 CIDR Range

```bash
nxc smb <authorized_target_range>
```

Example format:

```bash
nxc smb 192.0.2.0/24
```

The example network is reserved for documentation and should be replaced only with an authorized lab scope.

### 5.4 Target File

Create a target file:

```text
192.0.2.10
192.0.2.11
192.0.2.12
```

Execute:

```bash
nxc smb targets.txt
```

### 5.5 Target Specification Summary

| Target Type | Example |
|---|---|
| Single IP | `<authorized_target>` |
| Hostname | `<authorized_hostname>` |
| Network range | `<authorized_target_range>` |
| Target file | `targets.txt` |

---

## 6. Authentication Arguments

Authentication arguments are shared conceptually across several NetExec protocols, although exact support varies by protocol.

### 6.1 Username and Password

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 6.2 Domain Authentication

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p <lab_password>
```

### 6.3 NTLM Hash Authentication

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 6.4 Local Authentication

```bash
nxc smb <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -p <lab_password>
```

### 6.5 Authentication Argument Table

| Argument | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--local-auth` | Use local account authentication where supported |
| `-id` | Use credential ID stored in the NetExec database |

### Important Notes

- Authentication success does not automatically mean administrative access.
- Authentication and authorization must be evaluated separately.
- `Pwn3d!` is an indicator associated with elevated execution or administrative capability in supported protocol contexts. Its exact meaning depends on the protocol.
- Do not expose real credentials or hashes in documentation, screenshots, or reports.
- Avoid account lockouts and follow the approved authentication-testing policy.

---

## 7. Enumeration Commands

Enumeration options are protocol-specific.

### 7.1 SMB Enumeration

```bash
# Basic SMB connection
nxc smb <authorized_target>

# Enumerate shares
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares

# Enumerate users
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users

# Enumerate groups
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --groups

# Enumerate logged-on users
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --loggedon-users

# Retrieve password policy
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --pass-pol
```

### 7.2 LDAP Enumeration

```bash
# Basic LDAP connection
nxc ldap <authorized_target>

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

### 7.3 Protocol-Specific Help

When an option is not listed in this document, use the corresponding protocol help:

```bash
nxc smb --help
nxc ldap --help
```

---

## 8. Module Management

NetExec modules extend protocol functionality.

### 8.1 List Available Modules

```bash
nxc smb -L
```

### 8.2 Select a Module

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name>
```

### 8.3 Display Module Options

```bash
nxc smb -M <module_name> --options
```

### 8.4 Configure Module Options

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name> \
    -o KEY=VALUE
```

### 8.5 Module Argument Summary

| Argument | Description |
|---|---|
| `-L` | List available modules |
| `-M` | Select a module |
| `--options` | Display selected module options |
| `-o` | Pass module-specific configuration |

> Modules are not universally available across all protocols. Check the protocol's module list before execution.

---

## 9. Output and Logging

NetExec provides options for recording command output.

### 9.1 Built-in Logging

```bash
nxc smb <authorized_target> \
    --log smb-results.log
```

### 9.2 Disable Progress Output

```bash
nxc smb <authorized_target> --no-progress
```

### 9.3 Shell-Based Output Redirection

On Linux:

```bash
nxc smb <authorized_target> | tee netexec-output.txt
```

Append output:

```bash
nxc smb <authorized_target> | tee -a netexec-output.txt
```

### 9.4 Output Options Summary

| Option | Description |
|---|---|
| `--log` | NetExec logging option |
| `--no-progress` | Disable progress display |
| `--verbose` | Increase output detail |
| `--debug` | Enable diagnostic output |
| `tee` | Shell utility for displaying and saving output |

**Important:** `--log` and shell redirection are different mechanisms. Use the appropriate method for the reporting requirements of your assessment.

---

## 10. Database and Workspace Commands

NetExec stores information in its local database.

The `nxcdb` utility provides database and workspace management.

### 10.1 Start Database Interface

```bash
nxcdb
```

### 10.2 Create a Workspace

```bash
nxcdb -cw <workspace_name>
```

### 10.3 Switch Workspace

```bash
nxcdb -sw <workspace_name>
```

### 10.4 Workspace Management Summary

| Command | Description |
|---|---|
| `nxcdb` | Start the database interface |
| `nxcdb -cw` | Create a workspace |
| `nxcdb -sw` | Switch workspace |

Additional database commands should be checked through the database interface's help system and the official database documentation.

---

## 11. Common Command Patterns

This section collects frequently used command structures.

### 11.1 Connectivity Check

```bash
nxc smb <authorized_target>
```

### 11.2 Authenticated SMB Check

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 11.3 Domain Authentication

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p <lab_password>
```

### 11.4 Share Enumeration

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares
```

### 11.5 LDAP User Enumeration

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users
```

### 11.6 WinRM Authentication Check

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 11.7 MSSQL Authentication Check

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 11.8 Save Results

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log assessment.log
```

---

## 12. Common Errors and Troubleshooting

| Error / Situation | Possible Cause | Recommended Check |
|---|---|---|
| Command not found | NetExec is not installed or executable is not in PATH | Check installation and `which nxc` |
| Connection timeout | Target unreachable or service unavailable | Check network connectivity and service port |
| Authentication failure | Incorrect credentials or domain context | Verify credentials and authentication method |
| Access denied | Account lacks required permissions | Review account authorization |
| Unknown option | Option is unavailable in installed version | Run `nxc <protocol> --help` |
| DNS resolution failure | Incorrect hostname or DNS configuration | Verify DNS server and hostname |
| Module not found | Module unavailable for selected protocol | Run `nxc <protocol> -L` |
| Account lockout | Authentication policy triggered | Stop testing and follow the approved procedure |

### Troubleshooting Commands

```bash
# Check executable
which nxc

# Check version
nxc --version

# Check general options
nxc --help

# Check protocol options
nxc smb --help

# Check module list
nxc smb -L

# Enable diagnostic output
nxc smb <authorized_target> --debug
```

---

## 13. Command Selection Workflow

Use this workflow when deciding which command to execute.

```text
             START
               |
               v
       Check NetExec Version
               |
               v
        Select Protocol
               |
               v
        Specify Target
               |
               v
      Check Connectivity
               |
               v
       Authentication
               |
               v
      Protocol Enumeration
               |
               v
       Module Selection
               |
               v
        Save Evidence
               |
               v
       Analyze Results
               |
               v
              END
```

---

## 14. Quick Command Index

| Task | Command |
|---|---|
| Version | `nxc --version` |
| General help | `nxc --help` |
| SMB help | `nxc smb --help` |
| LDAP help | `nxc ldap --help` |
| WinRM help | `nxc winrm --help` |
| MSSQL help | `nxc mssql --help` |
| SSH help | `nxc ssh --help` |
| Basic SMB | `nxc smb <authorized_target>` |
| Basic LDAP | `nxc ldap <authorized_target>` |
| Basic WinRM | `nxc winrm <authorized_target>` |
| Basic MSSQL | `nxc mssql <authorized_target>` |
| Password authentication | `-u <lab_username> -p <lab_password>` |
| Hash authentication | `-u <lab_username> -H <NT_HASH>` |
| Domain | `-d <lab_domain>` |
| Local authentication | `--local-auth` |
| Thread count | `-t <number>` |
| Timeout | `--timeout <seconds>` |
| Logging | `--log <filename>` |
| List modules | `nxc smb -L` |
| Select module | `-M <module_name>` |
| Module options | `-M <module_name> --options` |
| Database | `nxcdb` |

---

## 15. Best Practices

1. Verify the installed NetExec version before using commands.
2. Check protocol-specific help instead of assuming all protocols share identical options.
3. Keep targets within the explicitly authorized assessment scope.
4. Use dedicated lab accounts for practical exercises.
5. Separate authentication results from authorization findings.
6. Use appropriate thread and timeout values.
7. Save relevant output for reproducibility.
8. Protect credentials, hashes, and assessment logs.
9. Record the exact command and NetExec version used during an assessment.
10. Review module behavior and options before executing a module.

---

## 16. References

### Official Documentation

- [NetExec Official Wiki — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec Official Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec Official Wiki — Database Usage](https://www.netexec.wiki/getting-started/using-the-database)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Additional Reference

- [Kali Linux NetExec Documentation](https://www.kali.org/tools/netexec/)

---

## 17. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 01 - NetExec Commands |
| Document Type | Command Reference |
| Language | English |
| Primary Tool | NetExec |
| Executable | `nxc` |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*