# Lab 11 — SMB Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** SMB  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Discover, inspect, and safely use NetExec SMB modules in an authorized Windows lab.

---

## 1. Lab Objectives

NetExec modules extend the functionality of its protocol implementations.

Instead of relying only on built-in enumeration options, modules provide additional operations for inspecting and interacting with supported services.

In this lab, you will learn how to:

- Understand NetExec's module architecture.
- List available SMB modules.
- Inspect individual module options.
- Execute an SMB module against an authorized target.
- Interpret module output.
- Distinguish built-in protocol options from modules.
- Save and document module results.
- Troubleshoot common module execution problems.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Module discovery | List available SMB modules |
| Module inspection | Understand module descriptions and options |
| Module execution | Execute an appropriate read-only module |
| Output analysis | Interpret module results |
| Documentation | Record module execution and findings |

---

## 2. Understanding NetExec Modules

NetExec supports protocol-specific modules.

A module is an additional component that performs a particular operation using an available protocol connection.

For example:

- SMB modules operate through SMB.
- LDAP modules operate through LDAP.
- MSSQL modules operate through MSSQL.
- WinRM modules operate through WinRM.

### Basic Architecture

```text
                 NetExec
                    |
          +---------+---------+
          |                   |
       Protocols            Modules
          |                   |
     +----+----+         +----+----+
     |    |    |         |    |    |
    SMB  LDAP WinRM    SMB  LDAP MSSQL
     |
     v
  SMB Connection
     |
     v
 Authentication
     |
     v
 Module Execution
     |
     v
 Output
```

The diagram is conceptual. Actual execution behavior depends on the selected protocol, module implementation, authentication context, and target configuration.

### Built-in Options vs Modules

These two mechanisms are related but different.

| Feature | Built-in Protocol Option | Module |
|---|---|---|
| Purpose | Native protocol functionality | Additional functionality |
| Discovery | Protocol help | Module listing |
| Syntax | Protocol command options | `-M` |
| Arguments | Protocol-specific flags | Module-specific options |
| Example | `--shares` | `-M <module_name>` |

---

## 3. SMB Module Environment

Before using modules, confirm that NetExec is installed.

### 3.1 Check Version

```bash
nxc --version
```

### 3.2 Display SMB Help

```bash
nxc smb --help
```

### 3.3 List SMB Modules

```bash
nxc smb -L
```

The module listing displays modules available to the installed NetExec version.

### 3.4 Search the Module List

You can filter the displayed module list using your terminal:

```bash
nxc smb -L | grep -i <keyword>
```

Examples:

```bash
nxc smb -L | grep -i enum
```

```bash
nxc smb -L | grep -i inventory
```

```bash
nxc smb -L | grep -i audit
```

The available module names and descriptions depend on your installed release.

---

## 4. Module Discovery Workflow

Use the following workflow before executing a module.

```text
1. Identify the protocol
          |
          v
2. List available modules
          |
          v
3. Select a relevant module
          |
          v
4. Inspect module options
          |
          v
5. Understand its behavior
          |
          v
6. Confirm target authorization
          |
          v
7. Execute the module
          |
          v
8. Review output
          |
          v
9. Document findings
```

### Discovery Checklist

Before executing a module, determine:

- What does the module do?
- Does it only read information?
- Does it modify remote configuration?
- Does it create or delete files?
- Does it require administrative permissions?
- Does it transmit collected information elsewhere?
- What arguments does it accept?
- What output should you expect?

Never assume that a module is read-only based solely on its name.

---

## 5. Inspecting Module Options

NetExec provides a module inspection mechanism.

### General Syntax

```bash
nxc smb -M <module_name> --options
```

### Example

```bash
nxc smb -M <module_name> --options
```

Replace `<module_name>` with a module discovered through `nxc smb -L`.

### Information to Inspect

| Item | Meaning |
|---|---|
| Module name | Identifier used to execute the module |
| Description | Module's intended functionality |
| Required options | Arguments that must be supplied |
| Optional options | Additional configuration |
| Defaults | Values used when no argument is supplied |
| Side effects | Changes the module may make |
| Permissions | Required access level |

### Example Module Inspection Notes

```text
Module:
Description:
Required Options:
Optional Options:
Default Values:
Required Permissions:
Potential Side Effects:
Expected Output:
```

This is a documentation template, not actual output from a specific module.

---

## 6. SMB Module Execution Syntax

### General Syntax

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### With Module Arguments

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o OPTION_NAME=<value>
```

The exact argument names must come from the selected module's own `--options` output.

### Multiple Module Options

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o OPTION_ONE=<value> OPTION_TWO=<value>
```

Only provide options that the module actually supports.

### Important Syntax Notes

- `nxc smb` selects the SMB protocol.
- `<authorized_target>` identifies the lab target.
- `-u` supplies the authorized lab username.
- `-p` supplies the lab password.
- `-M` selects a module.
- `-o` supplies module-specific options.

Module execution does not automatically mean that the requested operation will succeed. Permissions, connectivity, operating system configuration, and module requirements still apply.

---

## 7. Choosing an Appropriate SMB Module

A module should be selected based on the assessment objective.

### Module Selection Categories

| Category | Purpose | Assessment Consideration |
|---|---|---|
| Enumeration | Collect system information | Usually suitable for discovery |
| Inventory | Identify configuration details | Useful for asset documentation |
| Auditing | Inspect security settings | Verify read-only behavior |
| Authentication-related | Interact with authentication mechanisms | Requires careful authorization |
| Execution-related | Perform remote operations | Higher operational impact |
| Configuration-related | Change remote settings | Requires explicit approval |

This classification is conceptual. It does not represent a guaranteed list of module categories in every NetExec release.

### Selection Principles

1. Prefer read-only modules for initial discovery.
2. Review module source code when behavior is unclear.
3. Identify required privileges.
4. Avoid modules with unnecessary side effects.
5. Record the exact module and options used.
6. Stop if module behavior differs from expectations.

---

## 8. Understanding Module Output

Module output can contain several types of information.

### Common Output Elements

| Output Element | Meaning |
|---|---|
| Target | Remote system being assessed |
| Protocol | Protocol used for communication |
| Module | Executed module |
| Status | Execution result |
| Information | Data returned by the module |
| Error | Reason execution failed |
| Warning | Potential issue or limitation |

### Example Output Structure

```text
SMB  192.0.2.10  445  DC01  [+] Authentication successful
SMB  192.0.2.10  445  [*] Module: example_module
SMB  192.0.2.10  445  [+] Module execution completed
SMB  192.0.2.10  445  [*] Result: Example information
```

This is illustrative output, not the guaranteed output of a real module.

### Interpretation

A successful authentication message means that the supplied credentials were accepted.

It does not necessarily mean:

- The module executed successfully.
- The account has administrative privileges.
- All requested information was accessible.
- The target is fully enumerated.

Evaluate authentication and module execution separately.

---

## 9. Module Source Code Inspection

When documentation does not explain a module sufficiently, inspect its source code.

This helps you understand its actual behavior.

### 9.1 Locate NetExec

```bash
which nxc
```

### 9.2 Inspect the Installation

If NetExec was installed in a Python virtual environment, identify the active Python environment:

```bash
which python
```

Inspect the installed package:

```bash
python -m pip show netexec
```

The package installation location can help you locate the module directory.

### 9.3 Inspect a Module File

Once you have identified the module file:

```bash
sed -n '1,240p' <module_file_path>
```

You can also search for relevant functions:

```bash
grep -nE 'def |class |options|execute' <module_file_path>
```

### What to Look For

- Module initialization.
- Required options.
- Optional arguments.
- Authentication requirements.
- Network operations.
- File operations.
- Configuration changes.
- Cleanup behavior.
- Error handling.

### Source Inspection Checklist

```text
[ ] Module purpose identified.
[ ] Required options identified.
[ ] Optional options identified.
[ ] Authentication requirements understood.
[ ] Network operations reviewed.
[ ] File operations reviewed.
[ ] Configuration changes reviewed.
[ ] Cleanup behavior reviewed.
[ ] Potential side effects documented.
```

---

## 10. Safe Module Execution Practices

Modules may interact with remote systems in different ways.

Some only collect information. Others can change remote state or perform operations with significant impact.

### Before Execution

1. Confirm the target is within the authorized scope.
2. Inspect the module options.
3. Review the module's source if necessary.
4. Determine whether it is read-only.
5. Identify required privileges.
6. Understand the expected output.
7. Consider the operational impact.

### During Execution

- Use a single authorized target during initial testing.
- Avoid unnecessary concurrency.
- Monitor terminal output.
- Stop if unexpected behavior occurs.
- Do not execute unknown modules against production systems.

### After Execution

- Verify the result.
- Document the module name.
- Record all supplied options.
- Preserve relevant evidence.
- Record errors and limitations.
- Confirm that no unintended changes occurred.

---

## 11. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Module list is empty | Installation or environment issue | Verify NetExec installation |
| Module not found | Incorrect module name | Check `nxc smb -L` |
| Options not displayed | Incorrect inspection syntax | Check SMB help |
| Missing required option | Required argument not supplied | Review module options |
| Authentication failed | Incorrect credentials or account restrictions | Verify authorized credentials |
| Permission denied | Account lacks required privileges | Review module requirements |
| Connection failed | Network or SMB service issue | Verify target connectivity |
| Module execution failed | Unsupported operation or target configuration | Inspect error output |
| Unexpected remote changes | Module has side effects | Stop and investigate |

### Verify Installation

```bash
nxc --version
```

### Verify Protocol Support

```bash
nxc smb --help
```

### Verify Module Availability

```bash
nxc smb -L
```

### Verify Module Options

```bash
nxc smb -M <module_name> --options
```

---

## 12. Practical Exercises

All exercises must be performed in an isolated, authorized lab environment.

### Exercise 01 — Discover SMB Modules

**Objective:** Identify available SMB modules.

```bash
nxc smb -L
```

Record at least five relevant module names and descriptions.

| Module | Description | Intended Use |
|---|---|---|
| | | |
| | | |
| | | |
| | | |
| | | |

### Exercise 02 — Search for Relevant Modules

**Objective:** Filter the module list.

```bash
nxc smb -L | grep -i enum
```

```bash
nxc smb -L | grep -i audit
```

Record the results and identify which modules are relevant to information gathering.

### Exercise 03 — Inspect a Module

**Objective:** Understand module arguments.

```bash
nxc smb -M <module_name> --options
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

### Exercise 04 — Inspect Module Source

**Objective:** Understand implementation details.

Locate the selected module and inspect its source.

```bash
grep -nE 'def |class |options|execute' <module_file_path>
```

Answer:

1. Which function performs the main operation?
2. What arguments does the module accept?
3. Does it communicate with the target?
4. Does it write or modify remote data?
5. Does it perform cleanup?

### Exercise 05 — Execute a Verified Read-Only Module

**Objective:** Execute a module whose read-only behavior has been verified.

First inspect the module:

```bash
nxc smb -M <module_name> --options
```

Then execute it against the authorized lab target:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

If the module requires options, provide only the documented values.

Record:

- Module name.
- Target.
- Authentication result.
- Module execution result.
- Returned information.
- Errors or limitations.

### Exercise 06 — Build a Module Inventory

**Objective:** Document your module discoveries.

| Module | Protocol | Purpose | Read-Only Verified? | Notes |
|---|---|---|---|---|
| | SMB | | | |
| | SMB | | | |
| | SMB | | | |

Do not mark a module as read-only until its behavior has been verified.

---

## 13. Module Assessment Report

Use the following template to document your work.

```markdown
# SMB Module Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target:
- Lab Environment:

## Module Discovery

- Total Modules Reviewed:
- Relevant Modules:
- Selected Module:

## Module Inspection

- Module Name:
- Description:
- Required Options:
- Optional Options:
- Required Permissions:
- Side Effects:

## Execution

- Target:
- Protocol:
- Authentication Result:
- Module Execution Result:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

- Access Restrictions:
- Unsupported Operations:
- Errors:
- Unavailable Information:

## Conclusion

Summarize the module behavior and assessment results.
```

---

## 14. Quick Reference

| Task | Command |
|---|---|
| Check NetExec version | `nxc --version` |
| SMB help | `nxc smb --help` |
| List SMB modules | `nxc smb -L` |
| Filter modules | `nxc smb -L \| grep -i <keyword>` |
| Inspect module | `nxc smb -M <module> --options` |
| Execute module | `nxc smb <target> -u <user> -p '<pass>' -M <module>` |
| Execute with options | `nxc smb <target> -u <user> -p '<pass>' -M <module> -o OPTION=value` |
| Locate executable | `which nxc` |
| Inspect package | `python -m pip show netexec` |
| Inspect source | `sed -n '1,240p' <module_file_path>` |

---

## 15. Lab Completion Checklist

```text
[ ] Understand NetExec module architecture.
[ ] Understand the difference between protocol options and modules.
[ ] Display SMB help.
[ ] List available SMB modules.
[ ] Filter the module list.
[ ] Inspect module-specific options.
[ ] Identify required and optional arguments.
[ ] Understand module execution syntax.
[ ] Interpret module output.
[ ] Inspect a module's source code.
[ ] Identify potential side effects.
[ ] Execute a verified read-only module.
[ ] Document module findings.
[ ] Complete the assessment report.
[ ] Answer the knowledge check.
```

---

## 16. Knowledge Check

1. What is a NetExec module?
2. What is the difference between a built-in SMB option and an SMB module?
3. Which command lists available SMB modules?
4. How do you inspect a module's options?
5. What does the `-M` parameter do?
6. What does the `-o` parameter do?
7. Why should module source code be inspected?
8. Why should you verify whether a module is read-only?
9. Does successful authentication guarantee successful module execution?
10. What information should be included in a module assessment report?

---

## 17. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec SMB Protocol Documentation](https://www.netexec.wiki/smb-protocol)
- [NetExec Modules Documentation](https://www.netexec.wiki/using-modules)
- [Python Documentation](https://docs.python.org/3/)

---

**Lab 11 Complete — SMB Modules**

**Next Lab:** `12_LDAP_Modules.md`

In the next lab, you will explore LDAP-specific modules and learn how NetExec interacts with Active Directory directory services.