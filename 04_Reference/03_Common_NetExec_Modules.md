# Common NetExec Modules Reference

## 1. Overview

NetExec modules extend the functionality of individual protocols.

They allow operators to perform specialized operations without manually implementing every protocol interaction.

Modules can support activities such as:

- Share enumeration
- File discovery
- Active Directory assessment
- System configuration checks
- Security vulnerability checks
- Credential-related auditing
- Remote system information gathering

Module availability depends on the selected protocol and installed NetExec version.

This reference covers:

1. Module architecture
2. Module discovery
3. Module execution syntax
4. Module options
5. Multiple module execution
6. Common module categories
7. Module security considerations
8. Troubleshooting

---

## 2. Module Architecture

NetExec follows this general command structure:

```bash
nxc <protocol> <target> [authentication] -M <module> [-o KEY=VALUE]
```

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `<protocol>` | Protocol associated with the module |
| `<target>` | Authorized target |
| Authentication | Credentials or supported authentication options |
| `-M` | Select a module |
| `-o` | Supply module-specific options |

### Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name>
```

A module is not a standalone protocol. It operates through a protocol implementation.

For example, an SMB module requires the SMB protocol context.

---

## 3. Discovering Available Modules

### 3.1 List SMB Modules

```bash
nxc smb -L
```

### 3.2 List LDAP Modules

```bash
nxc ldap -L
```

### 3.3 List WinRM Modules

```bash
nxc winrm -L
```

### 3.4 List MSSQL Modules

```bash
nxc mssql -L
```

### 3.5 General Discovery Pattern

```bash
nxc <protocol> -L
```

### Module Discovery Table

| Command | Purpose |
|---|---|
| `nxc smb -L` | List SMB modules |
| `nxc ldap -L` | List LDAP modules |
| `nxc winrm -L` | List WinRM modules |
| `nxc mssql -L` | List MSSQL modules |
| `nxc ssh -L` | List SSH modules |
| `nxc rdp -L` | List RDP modules |

**Important:** The module list is protocol-specific. A module available for SMB may not be available for LDAP.

---

## 4. Inspecting Module Options

Before executing a module, inspect its supported options.

### Syntax

```bash
nxc <protocol> -M <module_name> --options
```

### Example

```bash
nxc smb -M <module_name> --options
```

### Understanding Module Options

A module may expose configurable parameters.

| Element | Description |
|---|---|
| Option name | Parameter accepted by the module |
| Option value | Value assigned to the parameter |
| Required | Whether the module needs the option |
| Default | Value used when no custom value is supplied |
| Description | Explanation of the option |

The exact option names and defaults must be read from the module's own help output.

---

## 5. Executing a Module

### 5.1 Basic Execution

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name>
```

### 5.2 Execution with Module Options

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name> \
    -o KEY=VALUE
```

### 5.3 Multiple Module Options

The `-o` argument accepts module-specific configuration.

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name> \
    -o OPTION_ONE=VALUE_ONE OPTION_TWO=VALUE_TWO
```

Always verify the expected option names and value formats first.

### 5.4 Multiple Modules

NetExec supports specifying multiple modules in one command.

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_one> \
    -M <module_two>
```

The modules must be available for the selected protocol.

---

## 6. Common Module Categories

NetExec's module collection evolves over time. The following categories describe common module purposes rather than a guarantee that every listed module exists in every release.

### 6.1 Active Directory and Domain Assessment

These modules help assess Active Directory configuration and domain-related security conditions.

Typical activities:

- Domain configuration assessment
- Domain controller-related checks
- Trust and delegation-related assessment
- Account configuration checks
- Directory information collection

**Module discovery:**

```bash
nxc ldap -L
```

**Inspect a module:**

```bash
nxc ldap -M <module_name> --options
```

Use these modules only against authorized directory environments.

### 6.2 SMB File and Share Enumeration

SMB-related modules can help inspect accessible shares and files.

Common activities:

- Share discovery
- Directory traversal
- File metadata collection
- File inventory
- Permission assessment

**Module discovery:**

```bash
nxc smb -L
```

#### spider_plus

`spider_plus` is a commonly referenced SMB module for recursively enumerating accessible share contents.

Inspect its options:

```bash
nxc smb -M spider_plus --options
```

Use it only against approved shares. Recursive enumeration can generate substantial network traffic and expose sensitive file metadata.

### 6.3 Credential and Security Assessment

Some modules perform credential-related or security-sensitive operations.

Examples of module names found in NetExec documentation and module catalogs include:

- `lsassy`
- `ntdsutil`

These modules can involve highly sensitive operations.

Before using them:

1. Confirm explicit authorization.
2. Read the module source and documentation.
3. Review every available option.
4. Understand what information may be accessed.
5. Use a dedicated isolated lab.
6. Protect any generated evidence.

This reference does not provide credential extraction procedures.

### 6.4 Vulnerability Assessment

Some modules test for specific security vulnerabilities or configuration weaknesses.

Examples found in module catalogs include:

- `zerologon`
- `ms17-010`

These names refer to security vulnerability checks associated with particular Windows technologies.

Before running a vulnerability module:

- Verify the affected product and version.
- Confirm that the target is within the approved scope.
- Review whether the module performs a passive check or an active test.
- Understand possible service disruption.
- Prefer a dedicated vulnerable lab.

### 6.5 System and Service Information

Other modules collect information about system configuration or installed services.

Typical assessment objectives include:

- Service configuration
- Software inventory
- System information
- Administrative configuration
- Security posture

Discover the available modules for the protocol being assessed.

---

## 7. Commonly Referenced Module Names

The following table provides a quick index of module names referenced in NetExec's documentation and ecosystem.

| Module | General Purpose | Security Consideration |
|---|---|---|
| `spider_plus` | SMB share content enumeration | May expose sensitive file metadata |
| `lsassy` | Credential-related assessment | Highly sensitive operation |
| `ntdsutil` | Active Directory database-related operations | Requires strict authorization |
| `add-computer` | Computer account management | Changes directory state |
| `zerologon` | Vulnerability assessment | Potentially disruptive |
| `ms17-010` | SMB vulnerability assessment | Validate target applicability |

**Availability warning:** This is not a complete or version-independent module list. Use `nxc <protocol> -L` to confirm current availability.

---

## 8. Module Execution Workflow

Use the following workflow when working with a NetExec module.

```text
              START
                |
                v
       Select Protocol
                |
                v
        List Available Modules
                |
                v
        Select Required Module
                |
                v
        Inspect Module Options
                |
                v
       Review Module Behavior
                |
                v
       Confirm Authorization
                |
                v
       Execute in Approved Scope
                |
                v
        Review Module Output
                |
                v
         Save Assessment Evidence
                |
                v
               END
```

### Recommended Command Sequence

```bash
# Step 1: Identify protocol options
nxc smb --help

# Step 2: List available modules
nxc smb -L

# Step 3: Inspect a selected module
nxc smb -M <module_name> --options

# Step 4: Execute an approved module
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name>

# Step 5: Save output
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -M <module_name> \
    --log module-assessment.log
```

---

## 9. Module Output and Evidence

Module output should be treated as assessment evidence.

Record:

- NetExec version
- Protocol
- Target
- Module name
- Module options
- Execution time
- Authentication context
- Result
- Errors or warnings
- Output file location

### Suggested Evidence Format

| Field | Example |
|---|---|
| Assessment ID | LAB-001 |
| Protocol | SMB |
| Target | `<authorized_target>` |
| Module | `spider_plus` |
| Account | `<lab_username>` |
| Result | Completed / Failed |
| Evidence | `module-assessment.log` |

Do not include plaintext passwords, private keys, or sensitive authentication material in reports.

---

## 10. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Module not listed | Module unavailable for protocol | Check the correct protocol |
| Module option error | Invalid option name | Run `--options` |
| Unsupported module | Version mismatch | Update or verify installation |
| Authentication failure | Incorrect credentials | Verify authentication context |
| Access denied | Insufficient permissions | Review account privileges |
| Unexpected output | Module behavior differs by version | Inspect documentation and source |
| Timeout | Network or service issue | Check connectivity and timeout |
| Module failure | Missing dependency or configuration | Review error output |

### Diagnostic Commands

```bash
# Check installed version
nxc --version

# List SMB modules
nxc smb -L

# Inspect a module
nxc smb -M <module_name> --options

# Enable debug output
nxc smb <authorized_target> --debug
```

---

## 11. Best Practices

1. Always discover modules using the selected protocol.
2. Inspect module options before execution.
3. Review the module's source code when its behavior is unclear.
4. Never assume that a module is passive.
5. Confirm authorization before executing security-sensitive modules.
6. Avoid running multiple modules without understanding their effects.
7. Record the exact options used.
8. Preserve logs and assessment evidence securely.
9. Check module availability after upgrading NetExec.
10. Prefer isolated lab environments for testing state-changing or sensitive modules.

---

## 12. References

### Official NetExec Documentation

- [Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Additional Technical References

- [NetExec Wiki Source — Module Usage](https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/using-modules.md)
- [Kali Linux NetExec Documentation](https://www.kali.org/tools/netexec/)

---

## 13. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 03 - Common NetExec Modules |
| Document Type | Module Reference |
| Language | English |
| Tool | NetExec |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*