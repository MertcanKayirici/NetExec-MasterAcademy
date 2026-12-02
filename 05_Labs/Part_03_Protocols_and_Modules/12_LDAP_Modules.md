# Lab 12 — LDAP Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** LDAP  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand LDAP module discovery, inspect module options, and perform controlled Active Directory directory assessments.

---

## 1. Lab Objectives

LDAP (Lightweight Directory Access Protocol) is one of the primary protocols used to communicate with Active Directory.

NetExec's LDAP implementation supports directory enumeration and additional module-based operations.

In this lab, you will learn how to:

- Understand LDAP protocol functionality.
- Establish an LDAP connection.
- Discover available LDAP modules.
- Inspect module-specific options.
- Understand the difference between LDAP protocol options and modules.
- Explore LDAP directory enumeration capabilities.
- Identify module execution requirements.
- Inspect module source code.
- Document LDAP assessment results.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| LDAP connectivity | Establish an LDAP connection |
| Module discovery | List available LDAP modules |
| Module inspection | Review module descriptions and options |
| Directory enumeration | Understand LDAP directory queries |
| Module analysis | Identify module behavior and requirements |
| Evidence collection | Produce an LDAP assessment report |

---

## 2. LDAP Fundamentals

LDAP is a protocol used to access and manage directory information.

In Active Directory environments, LDAP provides access to directory objects such as:

- Users
- Groups
- Computers
- Organizational Units
- Domains
- Group Policy-related objects
- Trust relationships

### LDAP and Active Directory

```text
                  Active Directory
                         |
                         v
                  LDAP Directory
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
        Users          Groups        Computers
          |              |              |
          +--------------+--------------+
                         |
                         v
                Organizational Units
                         |
                         v
                  Directory Queries
                         |
                         v
                      NetExec
```

### Common LDAP Ports

| Port | Protocol | Description |
|---:|---|---|
| 389 | TCP | LDAP |
| 389 | UDP | Connectionless LDAP |
| 636 | TCP | LDAP over SSL/TLS (LDAPS) |
| 3268 | TCP | Global Catalog |
| 3269 | TCP | Global Catalog over SSL/TLS |

Port availability depends on the server configuration and network access controls.

### LDAP vs SMB

| Feature | LDAP | SMB |
|---|---|---|
| Directory queries | Primary purpose | Limited directory-related functionality |
| User enumeration | Yes | Supported methods |
| Group enumeration | Yes | Version and functionality dependent |
| Computer enumeration | Yes | Supported methods |
| Organizational Units | Yes | Not its primary purpose |
| Share enumeration | No | Yes |
| File access | No | Yes |
| Directory attributes | Extensive | Limited |

LDAP is generally the preferred protocol for querying Active Directory directory objects.

---

## 3. LDAP Connection Basics

Before using LDAP modules, establish a basic connection to the authorized domain controller.

### 3.1 Basic LDAP Discovery

```bash
nxc ldap <authorized_target>
```

This performs an LDAP connection and collects information available through the target service.

### 3.2 Authenticated LDAP Connection

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>'
```

### 3.3 Using an IP Address

```bash
nxc ldap <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>'
```

Some LDAP and Kerberos-related operations depend on correct DNS resolution and domain controller identification. Prefer the domain controller's FQDN when the operation requires domain-aware name resolution.

### 3.4 Check LDAP Help

```bash
nxc ldap --help
```

### 3.5 Check NetExec Version

```bash
nxc --version
```

**Important:** Protocol options and module availability can change between NetExec releases. Use the installed version's help output as the authoritative reference for your lab.

---

## 4. LDAP Module Discovery

NetExec supports protocol-specific module discovery.

### 4.1 List LDAP Modules

```bash
nxc ldap -L
```

This lists the LDAP modules available in the installed NetExec version.

### 4.2 Filter LDAP Modules

```bash
nxc ldap -L | grep -i enum
```

Search for directory-related modules:

```bash
nxc ldap -L | grep -i ldap
```

Search for auditing-related modules:

```bash
nxc ldap -L | grep -i audit
```

The search results depend on the installed module catalogue.

### 4.3 Module Discovery Notes

Record the modules relevant to your assessment.

| Module | Description | Assessment Purpose |
|---|---|---|
| | | |
| | | |
| | | |
| | | |
| | | |

Do not assume that a module available under SMB is also available under LDAP.

---

## 5. LDAP Module Inspection

Before executing a module, inspect its options.

### General Syntax

```bash
nxc ldap -M <module_name> --options
```

### Example

```bash
nxc ldap -M <module_name> --options
```

Replace `<module_name>` with an actual module discovered through `nxc ldap -L`.

### Information to Collect

| Field | Description |
|---|---|
| Module name | Module identifier |
| Description | Intended functionality |
| Required options | Arguments required for execution |
| Optional options | Additional supported arguments |
| Default values | Values used when options are omitted |
| Permissions | Required directory privileges |
| Side effects | Possible changes to directory objects |
| Output | Information returned by the module |

### Module Inspection Template

```text
Module:
Protocol:
Description:
Required Options:
Optional Options:
Default Values:
Required Permissions:
Potential Side Effects:
Expected Output:
```

### Why Inspection Matters

A module may:

- Query directory information.
- Retrieve configuration details.
- Export information to a local file.
- Request authentication-related information.
- Modify directory attributes.
- Perform operations that require elevated permissions.

Always establish what the module actually does before executing it.

---

## 6. LDAP Protocol Options vs LDAP Modules

NetExec provides both built-in LDAP options and additional LDAP modules.

These mechanisms should not be confused.

### Built-in LDAP Options

Built-in options are implemented directly in the LDAP protocol functionality.

Depending on the installed release, examples include:

| Option | Purpose |
|---|---|
| `--users` | Enumerate domain users |
| `--groups` | Enumerate domain groups |
| `--computers` | Enumerate domain computers |
| `--dc-list` | Enumerate domain controllers |
| `--get-sid` | Retrieve domain SID information |
| `--active-users` | Enumerate active user accounts |
| `--trusted-for-delegation` | Identify accounts configured for delegation |
| `--find-delegation` | Inspect delegation-related configuration |
| `--admin-count` | Identify objects with the administrative count attribute |
| `--gmsa` | Enumerate supported group Managed Service Account information |
| `--asreproast` | Perform AS-REP-related ticket collection |
| `--kerberoasting` | Perform Kerberos service ticket collection |

The exact options and behavior must be checked against the installed version:

```bash
nxc ldap --help
```

### Modules

Modules are additional components selected using `-M`.

General syntax:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### Comparison

| Feature | Built-in LDAP Option | LDAP Module |
|---|---|---|
| Implementation | LDAP protocol functionality | Additional module component |
| Discovery | `nxc ldap --help` | `nxc ldap -L` |
| Inspection | Protocol help | `-M <module> --options` |
| Execution | Protocol flag | `-M` |
| Additional arguments | Protocol-specific arguments | `-o KEY=value` |

---

## 7. LDAP Module Execution

### 7.1 General Syntax

```bash
nxc ldap <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### 7.2 Module With Additional Options

```bash
nxc ldap <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o OPTION_NAME=<value>
```

### 7.3 Multiple Module Options

```bash
nxc ldap <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o OPTION_ONE=<value> OPTION_TWO=<value>
```

The option names and accepted values are module-specific.

Do not copy option names from another protocol's module.

### Execution Components

| Component | Purpose |
|---|---|
| `nxc ldap` | Select LDAP protocol |
| `<authorized_target>` | Select authorized target |
| `-d` | Specify domain |
| `-u` | Specify username |
| `-p` | Specify password |
| `-M` | Select module |
| `-o` | Supply module options |

---

## 8. LDAP Directory Enumeration

LDAP provides direct access to Active Directory directory objects.

The following examples use built-in LDAP protocol options rather than additional modules.

### 8.1 Enumerate Users

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

Information may include:

- Username
- Description
- Password-related metadata
- Account-related attributes

The exact fields returned depend on the NetExec version and directory permissions.

### 8.2 Enumerate Groups

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

This operation can help identify:

- Group names
- Group descriptions
- Member information
- Administrative group objects

### 8.3 Enumerate Computers

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--computers
```

Computer objects can help build a domain asset inventory.

### 8.4 Enumerate Domain Controllers

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--dc-list
```

### 8.5 Retrieve Domain SID

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--get-sid
```

### 8.6 Enumerate Organizational Units

Verify whether the installed version supports an OU option:

```bash
nxc ldap --help
```

If supported, inspect the exact syntax before use.

### Important Distinction

Directory enumeration and module execution are separate operations. The commands in this section demonstrate built-in LDAP functionality and should not be documented as module execution examples.

---

## 9. Understanding LDAP Module Behavior

LDAP modules may interact with Active Directory in different ways.

### Common Operation Types

| Operation | Description | Assessment Consideration |
|---|---|---|
| Directory query | Retrieves directory attributes | Review returned data sensitivity |
| Configuration inspection | Reads configuration information | Check access requirements |
| Account inspection | Examines account attributes | Avoid unnecessary personal data collection |
| Ticket-related operation | Interacts with Kerberos authentication | Requires specific authorization |
| Directory modification | Changes directory attributes | Requires explicit approval |
| File export | Writes results locally | Protect collected information |

### Important Assessment Questions

Before executing an LDAP module, ask:

1. Does it perform a read-only query?
2. Does it authenticate to the domain controller?
3. Does it modify directory objects?
4. Does it request Kerberos tickets?
5. Does it export information locally?
6. Does it require elevated directory permissions?
7. Does it have cleanup or rollback behavior?

---

## 10. Inspecting LDAP Module Source Code

Module source inspection helps verify behavior when documentation is insufficient.

### 10.1 Locate NetExec

```bash
which nxc
```

### 10.2 Inspect Package Information

```bash
python -m pip show netexec
```

### 10.3 Identify the Installation Directory

```bash
python -c "import nxc; print(nxc.__file__)"
```

The exact package structure may vary depending on the installation method.

### 10.4 Locate LDAP Modules

After identifying the NetExec installation directory, inspect the relevant module directory.

```bash
find <netexec_installation_path> -type f -iname '*.py'
```

Filter for LDAP-related files:

```bash
find <netexec_installation_path> -type f -iname '*ldap*.py'
```

### 10.5 Inspect a Module

```bash
sed -n '1,240p' <module_file_path>
```

Search for relevant implementation elements:

```bash
grep -nE 'def |class |options|execute|modify|search' <module_file_path>
```

### What to Review

- Module initialization.
- LDAP connection usage.
- Search filters.
- Requested directory attributes.
- Authentication requirements.
- Directory modification operations.
- Local file writes.
- Network communication.
- Error handling.
- Cleanup behavior.

### Source Inspection Checklist

```text
[ ] Module purpose identified.
[ ] LDAP operations reviewed.
[ ] Search filters reviewed.
[ ] Requested attributes identified.
[ ] Authentication requirements understood.
[ ] Directory modifications checked.
[ ] Local file writes checked.
[ ] Cleanup behavior reviewed.
[ ] Potential side effects documented.
```

---

## 11. LDAP Security and Operational Considerations

LDAP enumeration can expose sensitive organizational information.

Examples include:

- Employee account names.
- Organizational structure.
- Group memberships.
- Computer inventories.
- Service account information.
- Domain configuration.

### Operational Risks

| Risk | Description | Recommended Action |
|---|---|---|
| Excessive enumeration | Collecting unnecessary directory data | Apply data minimization |
| Sensitive output files | Directory data stored insecurely | Protect evidence files |
| Unapproved modification | Changing directory attributes | Require explicit authorization |
| Excessive query volume | Generating unnecessary directory traffic | Use controlled query scope |
| Credential exposure | Credentials appearing in command history | Use approved secret handling |
| Incomplete results | Access restrictions or query limits | Document limitations |

### Security Principles

1. Use only authorized domain controllers.
2. Use the minimum required privileges.
3. Prefer read-only queries during initial assessment.
4. Avoid collecting unnecessary personal information.
5. Protect locally exported information.
6. Do not modify directory objects without explicit approval.
7. Document all module execution.
8. Verify cleanup behavior before using modules with side effects.

---

## 12. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| LDAP connection failed | Port unavailable or incorrect target | Check LDAP connectivity |
| Authentication failed | Invalid credentials or account restrictions | Verify lab credentials |
| Domain not identified | DNS or domain configuration issue | Verify domain resolution |
| Module list unavailable | Installation or environment problem | Verify NetExec installation |
| Module not found | Incorrect module name | Check `nxc ldap -L` |
| Module options unavailable | Incorrect inspection syntax | Review module documentation |
| Permission denied | Insufficient directory privileges | Review required permissions |
| Empty query results | Incorrect search scope or access restrictions | Verify target and permissions |
| Kerberos-related error | DNS or time synchronization issue | Check domain configuration |
| Unexpected modification | Module has side effects | Stop execution and investigate |

### Verify LDAP Connectivity

```bash
nc -vz <domain_controller_fqdn> 389
```

### Verify LDAPS Connectivity

```bash
nc -vz <domain_controller_fqdn> 636
```

### Verify DNS Resolution

```bash
nslookup <domain_controller_fqdn>
```

### Verify NetExec LDAP Support

```bash
nxc ldap --help
```

A successful TCP connection only verifies basic network reachability. It does not guarantee successful LDAP authentication or directory access.

---

## 13. Practical Exercises

All exercises must be performed in an isolated Active Directory lab or against explicitly authorized systems.

### Exercise 01 — Establish an LDAP Connection

**Objective:** Verify basic LDAP connectivity.

```bash
nxc ldap <domain_controller_fqdn>
```

Record:

- Target hostname
- Target IP
- Domain information
- LDAP service availability
- Returned connection information

### Exercise 02 — Discover LDAP Modules

**Objective:** List modules available for LDAP.

```bash
nxc ldap -L
```

Create a module inventory.

| Module | Description | Potential Use |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

### Exercise 03 — Inspect a Module

**Objective:** Review a selected LDAP module.

```bash
nxc ldap -M <module_name> --options
```

Complete:

```text
Module:
Description:
Required Options:
Optional Options:
Default Values:
Required Permissions:
Potential Side Effects:
```

### Exercise 04 — Compare Built-in Options and Modules

**Objective:** Understand the difference between protocol functionality and module functionality.

Run:

```bash
nxc ldap --help
```

Then:

```bash
nxc ldap -L
```

Answer:

1. Which options are built into LDAP?
2. Which operations are provided by modules?
3. How are module-specific arguments supplied?
4. Why should the two mechanisms be documented separately?

### Exercise 05 — Enumerate Domain Users

**Objective:** Collect basic directory user information.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

Record only information required for the exercise.

### Exercise 06 — Enumerate Domain Groups

**Objective:** Identify domain group objects.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

Identify standard and privileged group names.

### Exercise 07 — Enumerate Domain Computers

**Objective:** Build a basic computer inventory.

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--computers
```

Record the returned computer accounts.

### Exercise 08 — Inspect LDAP Module Source

**Objective:** Understand a module's implementation.

Locate a selected module and inspect its source.

```bash
grep -nE 'def |class |options|execute|modify|search' <module_file_path>
```

Identify:

- LDAP search operations.
- Directory attributes accessed.
- Possible modification operations.
- Local file operations.
- Required permissions.

### Exercise 09 — Build an LDAP Assessment Inventory

**Objective:** Consolidate the information collected.

| Category | Result |
|---|---|
| Domain | |
| Domain Controller | |
| Users | |
| Groups | |
| Computers | |
| Organizational Units | |
| LDAP Modules Reviewed | |
| Module Side Effects | |
| Access Limitations | |

---

## 14. LDAP Assessment Report

Use this template to document the lab.

```markdown
# LDAP Module Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target Domain:
- Domain Controller:
- Assessment Scope:

## LDAP Connectivity

- LDAP Available:
- LDAPS Available:
- Authentication Result:

## Module Discovery

| Module | Description | Reviewed |
|---|---|---|
| | | |

## Module Inspection

- Selected Module:
- Required Options:
- Optional Options:
- Required Permissions:
- Potential Side Effects:

## Directory Enumeration

- Users:
- Groups:
- Computers:
- Organizational Units:
- Domain Controllers:

## Execution Results

- Module:
- Target:
- Execution Status:
- Returned Information:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

- Permission Restrictions:
- Unavailable Information:
- Execution Errors:

## Conclusion

Summarize the LDAP assessment and relevant observations.
```

---

## 15. Quick Reference

| Task | Command |
|---|---|
| LDAP help | `nxc ldap --help` |
| LDAP connection | `nxc ldap <target>` |
| Authenticated connection | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>'` |
| List LDAP modules | `nxc ldap -L` |
| Inspect module | `nxc ldap -M <module> --options` |
| Execute module | `nxc ldap <target> -u <user> -p '<pass>' -M <module>` |
| Module argument | `nxc ldap <target> -u <user> -p '<pass>' -M <module> -o KEY=value` |
| Enumerate users | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --users` |
| Enumerate groups | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --groups` |
| Enumerate computers | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --computers` |
| Enumerate DCs | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --dc-list` |
| Retrieve domain SID | `nxc ldap <dc> -d <domain> -u <user> -p '<pass>' --get-sid` |
| Check LDAP port | `nc -vz <dc> 389` |
| Check LDAPS port | `nc -vz <dc> 636` |

---

## 16. Lab Completion Checklist

```text
[ ] Understand LDAP fundamentals.
[ ] Understand LDAP and Active Directory integration.
[ ] Identify common LDAP ports.
[ ] Establish an LDAP connection.
[ ] Display LDAP help.
[ ] List available LDAP modules.
[ ] Inspect module-specific options.
[ ] Distinguish built-in options from modules.
[ ] Understand LDAP module execution syntax.
[ ] Understand module argument handling.
[ ] Enumerate domain users.
[ ] Enumerate domain groups.
[ ] Enumerate domain computers.
[ ] Understand domain controller discovery.
[ ] Inspect module source code.
[ ] Identify possible side effects.
[ ] Document LDAP findings.
[ ] Complete the knowledge check.
```

---

## 17. Knowledge Check

1. What is LDAP?
2. What is the role of LDAP in Active Directory?
3. What is the difference between LDAP and LDAPS?
4. Which ports are commonly used by LDAP?
5. Which command lists available LDAP modules?
6. How do you inspect a module's options?
7. What is the difference between a built-in LDAP option and an LDAP module?
8. What does the `-M` parameter do?
9. What does the `-o` parameter do?
10. Why should module source code be inspected?
11. Why should LDAP directory data be protected?
12. What is the difference between directory enumeration and directory modification?
13. Why might an LDAP query return incomplete information?
14. Why is DNS important in domain-aware LDAP operations?
15. What should be included in an LDAP assessment report?

---

## 18. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec LDAP Protocol Source](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py)
- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/active-directory-domain-services-overview)
- [Microsoft Learn — LDAP](https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-adspath)

---

**Lab 12 Complete — LDAP Modules**

**Next Lab:** `13_WinRM_Modules.md`

The next lab introduces Windows Remote Management (WinRM), its role in Windows administration, and NetExec's WinRM protocol functionality.