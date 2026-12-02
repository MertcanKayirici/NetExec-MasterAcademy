# NetExec Master Academy — Reference Library

## 1. Overview

Welcome to the NetExec Master Academy Reference Library.

This section provides a structured collection of quick-reference documents for NetExec commands, protocols, authentication methods, modules and assessment workflows.

The reference library is designed to complement the academy's detailed lessons.

Use these documents when you need to:

- Quickly recall a NetExec command.
- Identify protocol-specific options.
- Review authentication methods.
- Understand common modules.
- Check enumeration syntax.
- Troubleshoot common errors.
- Organize assessment output and evidence.

**Main tool:** NetExec  
**Primary environment:** Authorized network security labs  
**Documentation language:** English

---

## 2. Reference Library Structure

```text
04_Reference/
│
├── README.md
│
├── 01_NetExec_Commands.md
├── 02_NetExec_Protocols.md
├── 03_Common_NetExec_Modules.md
├── 04_Authentication_Methods.md
├── 05_SMB_Reference.md
├── 06_LDAP_Reference.md
├── 07_WinRM_Reference.md
├── 08_MSSQL_Reference.md
├── 09_Kerberos_Reference.md
└── 10_Output_Formats.md
```

---

## 3. Document Index

### 01 — NetExec Commands

**File:** `01_NetExec_Commands.md`

General command-line reference for NetExec.

Topics:

- Basic command syntax
- Global options
- Target specification
- Credential arguments
- Protocol selection
- Enumeration options
- Module execution
- Output and logging
- Common command patterns

Use this document when you need to remember the general NetExec command structure.

---

### 02 — NetExec Protocols

**File:** `02_NetExec_Protocols.md`

Overview of the protocols supported by NetExec.

Topics:

- SMB
- LDAP
- LDAPS
- FTP
- SSH
- WinRM
- RDP
- MSSQL
- WMI
- VNC

Use this document to identify which protocol is appropriate for a target service.

---

### 03 — Common NetExec Modules

**File:** `03_Common_NetExec_Modules.md`

Reference for NetExec's modular architecture.

Topics:

- Module discovery
- Module listing
- Module execution
- Module options
- Protocol-specific modules
- Enumeration modules
- Authentication-related modules
- Module troubleshooting

Use this document when built-in protocol functionality is insufficient for a particular assessment task.

---

### 04 — Authentication Methods

**File:** `04_Authentication_Methods.md`

Reference for authentication mechanisms supported by NetExec.

Topics:

- Username and password authentication
- NTLM hash authentication
- Domain authentication
- Local authentication
- Kerberos authentication
- Ticket cache authentication
- AES key authentication
- Certificate-based authentication

Use this document when selecting or troubleshooting an authentication method.

---

### 05 — SMB Reference

**File:** `05_SMB_Reference.md`

Protocol-specific reference for Server Message Block.

Topics:

- SMB connectivity
- Share enumeration
- Share permissions
- User and group enumeration
- Password policy
- SMB signing
- File operations
- Remote command execution
- SMB modules
- Troubleshooting

Use this document when assessing Windows file-sharing services.

---

### 06 — LDAP Reference

**File:** `06_LDAP_Reference.md`

Directory enumeration and Active Directory information reference.

Topics:

- LDAP authentication
- User enumeration
- Group enumeration
- Computer enumeration
- Organizational Units
- Domain information
- LDAP filters
- Password policy
- Trust relationships
- Delegation
- gMSA
- BloodHound collection

Use this document when reviewing Active Directory directory information.

---

### 07 — WinRM Reference

**File:** `07_WinRM_Reference.md`

Reference for Windows Remote Management.

Topics:

- WinRM connectivity
- Authentication
- Domain and local accounts
- NTLM hash authentication
- LAPS
- Command execution
- PowerShell execution
- Windows security information
- WinRM modules
- Troubleshooting

Use this document when assessing authorized Windows remote management access.

---

### 08 — MSSQL Reference

**File:** `08_MSSQL_Reference.md`

Reference for Microsoft SQL Server assessment.

Topics:

- MSSQL connectivity
- SQL authentication
- Windows authentication
- NTLM hash authentication
- Database enumeration
- Table and column enumeration
- Login and role enumeration
- SQL query execution
- Linked servers
- Command execution
- MSSQL modules

Use this document when reviewing SQL Server services and database permissions.

---

### 09 — Kerberos Reference

**File:** `09_Kerberos_Reference.md`

Reference for Kerberos authentication in Active Directory.

Topics:

- KDC
- TGT and TGS
- Kerberos authentication
- NTLM hash with Kerberos
- AES keys
- Ticket cache
- KDC configuration
- Service Principal Names
- Kerberoasting
- AS-REP Roasting
- Troubleshooting

Use this document when working with Kerberos authentication and ticket-based access.

---

### 10 — Output Formats

**File:** `10_Output_Formats.md`

Reference for collecting and managing NetExec assessment results.

Topics:

- Terminal output
- Command-specific logging
- Global logging
- Verbose and debug output
- NetExec database
- Workspaces
- Database exports
- Shell redirection
- Evidence organization
- Security reporting
- Sensitive data handling

Use this document when saving, organizing and reviewing assessment results.

---

## 4. Recommended Study Order

The reference library is organized to support progressive learning.

| Order | Document | Learning Objective |
|---:|---|---|
| 1 | NetExec Commands | Understand command syntax |
| 2 | NetExec Protocols | Understand protocol selection |
| 3 | Authentication Methods | Understand credential handling |
| 4 | Common NetExec Modules | Understand modular functionality |
| 5 | SMB Reference | Learn Windows file-sharing assessment |
| 6 | LDAP Reference | Learn Active Directory enumeration |
| 7 | Kerberos Reference | Understand ticket-based authentication |
| 8 | WinRM Reference | Understand remote Windows management |
| 9 | MSSQL Reference | Understand SQL Server assessment |
| 10 | Output Formats | Organize results and evidence |

**Recommendation:** Complete the relevant academy lesson before using its corresponding reference document for practical exercises.

---

## 5. Quick Navigation by Task

| Task | Recommended Document |
|---|---|
| Find a NetExec command | `01_NetExec_Commands.md` |
| Choose a protocol | `02_NetExec_Protocols.md` |
| Find a module | `03_Common_NetExec_Modules.md` |
| Select an authentication method | `04_Authentication_Methods.md` |
| Enumerate SMB shares | `05_SMB_Reference.md` |
| Enumerate Active Directory | `06_LDAP_Reference.md` |
| Execute authorized Windows commands | `07_WinRM_Reference.md` |
| Enumerate SQL Server | `08_MSSQL_Reference.md` |
| Work with Kerberos tickets | `09_Kerberos_Reference.md` |
| Save and export results | `10_Output_Formats.md` |

---

## 6. General Command Syntax

The general NetExec command structure is:

```bash
nxc <protocol> <target> [options]
```

Examples:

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
```

For protocol-specific options:

```bash
nxc <protocol> --help
```

For the installed NetExec version:

```bash
nxc --version
```

---

## 7. Documentation Conventions

The reference library uses consistent placeholders.

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized target IP or hostname |
| `<authorized_target_range>` | Authorized target range |
| `<authorized_hostname>` | Target hostname or FQDN |
| `<lab_username>` | Lab account username |
| `<lab_password>` | Lab account password |
| `<lab_domain>` | Active Directory domain |
| `<NT_HASH>` | NTLM hash |
| `<AES_KEY>` | Kerberos AES key |
| `<domain_controller_fqdn>` | Domain Controller FQDN |
| `<output_file>` | Output file path |
| `<module_name>` | NetExec module name |
| `<port_number>` | Target service port |

### Command Formatting

- Commands are shown in Bash syntax.
- SQL queries are shown in SQL code blocks.
- Interactive database commands are shown separately.
- Placeholders must be replaced with values from an authorized lab.
- Examples are templates, not real target credentials.

---

## 8. Version Compatibility

NetExec is actively developed. Command-line options, module names and protocol functionality may change between releases.

Before using a command, verify the installed version:

```bash
nxc --version
```

Check the global help:

```bash
nxc --help
```

Check protocol-specific help:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
```

List installed modules:

```bash
nxc smb -L
nxc ldap -L
nxc winrm -L
nxc mssql -L
```

Inspect module options:

```bash
nxc <protocol> -M <module_name> --options
```

Official documentation and installed command help should take precedence over examples that may refer to older releases.

---

## 9. Operational Security

All commands and workflows in this reference library are intended for authorized security assessments and controlled laboratory environments.

Follow these principles:

1. Obtain authorization before testing any target.
2. Stay within the defined assessment scope.
3. Protect passwords, hashes, tickets and keys.
4. Avoid unnecessary changes to target systems.
5. Do not execute commands against systems outside the authorized scope.
6. Preserve assessment evidence securely.
7. Document relevant findings and remediation recommendations.
8. Verify the effect of potentially disruptive operations before execution.

---

## 10. Official Resources

### NetExec

- [Official NetExec Documentation](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Microsoft

- [Microsoft Learn](https://learn.microsoft.com/)
- [Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
- [SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)

### Security References

- [MITRE ATT&CK](https://attack.mitre.org/)
- [CISA](https://www.cisa.gov/)
- [OWASP](https://owasp.org/)

---

## 11. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | README |
| Document Type | Reference Library Index |
| Language | English |
| Total Reference Documents | 10 |
| Status | Section Complete |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*