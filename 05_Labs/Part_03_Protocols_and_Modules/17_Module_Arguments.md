# Lab 17 — Module Arguments

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Topic:** Module Arguments and Configuration  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand how NetExec modules receive arguments, inspect module-specific options, configure parameters, and execute modules safely.

---

## 1. Lab Objectives

NetExec modules extend the functionality of individual protocols.

A module may require additional parameters to determine:

- Which operation should be performed.
- Which resource should be inspected.
- Which file or directory should be used.
- Which configuration values should be applied.
- How the module should process collected information.

Module arguments are separate from the standard protocol arguments.

In this lab, you will learn how to:

- Understand NetExec module architecture.
- Discover available modules.
- Inspect module-specific options.
- Understand the `-M` argument.
- Understand the `-o` argument.
- Distinguish protocol options from module options.
- Supply module parameters.
- Validate module configuration.
- Interpret module execution results.
- Troubleshoot module argument errors.
- Document module execution.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Module discovery | Identify available modules |
| Option inspection | Understand module parameters |
| Module selection | Use `-M` correctly |
| Argument configuration | Use `-o` correctly |
| Option validation | Identify missing or invalid parameters |
| Execution | Run an approved module |
| Troubleshooting | Diagnose configuration errors |
| Reporting | Document module behavior |

---

## 2. Understanding NetExec Modules

A NetExec module is an extension that provides additional functionality to a supported protocol.

The module system allows functionality to be organized independently from the main protocol implementation.

### General Architecture

```text
                 NetExec
                    |
                    v
              Protocol Layer
                    |
          +---------+---------+
          |         |         |
          v         v         v
         SMB       LDAP      SSH
          |         |         |
          v         v         v
       Modules   Modules   Modules
          |         |         |
          v         v         v
       Options   Options   Options
          |         |         |
          +---------+---------+
                    |
                    v
              Module Execution
                    |
                    v
                Results
```

### Module Responsibilities

A module may:

- Collect additional information.
- Query a remote service.
- Process protocol responses.
- Inspect an authorized resource.
- Generate assessment output.
- Perform a controlled operation.

Not every module supports every protocol.

---

## 3. Standard Module Command Structure

The general module command structure is:

```bash
nxc <protocol> <target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

### Command Components

| Argument | Purpose |
|---|---|
| `nxc` | NetExec executable |
| `<protocol>` | Protocol selector |
| `<target>` | Authorized target |
| `-u` | Username |
| `-p` | Password |
| `-M` | Select a module |
| `-o` | Supply module-specific options |

### Example Structure

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

This is a generic example. Replace the module name and option with values documented by the installed module.

---

## 4. Module Discovery

Before using a module, determine whether it is available for the selected protocol.

### 4.1 List Available Modules

```bash
nxc smb -L
```

For LDAP:

```bash
nxc ldap -L
```

For WinRM:

```bash
nxc winrm -L
```

For SSH:

```bash
nxc ssh -L
```

For RDP:

```bash
nxc rdp -L
```

### 4.2 Understand Module Availability

Module availability may vary according to:

- NetExec version.
- Protocol compatibility.
- Installed dependencies.
- Module implementation.
- Runtime environment.

An empty module list does not necessarily indicate that the protocol is unsupported.

### 4.3 Record Discovery Results

```text
Protocol:
NetExec Version:
Module Count:
Available Modules:
Missing Dependencies:
Notes:
```

---

## 5. Understanding the `-M` Argument

The `-M` argument selects the module that NetExec should execute.

### Syntax

```bash
-M <module_name>
```

### Example

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### Important Rules

- Use an exact module name from the available module list.
- Module names are not necessarily interchangeable between protocols.
- Do not assume that a module exists because it appears in an online example.
- Inspect the installed module before execution.
- Check dependencies and possible side effects.

### Common Mistakes

| Mistake | Explanation |
|---|---|
| Incorrect module name | Module cannot be found |
| Wrong protocol | Module may not support the selected protocol |
| Missing dependency | Module may fail during initialization |
| Unsupported version | Module behavior may differ |
| Incorrect capitalization | Name may not match the expected identifier |

---

## 6. Understanding the `--options` Argument

The `--options` argument is used with module selection to display the module's available configuration options.

### Syntax

```bash
nxc <protocol> -M <module_name> --options
```

### Example

```bash
nxc smb -M <module_name> --options
```

### What to Inspect

When reviewing module options, identify:

| Property | Description |
|---|---|
| Option name | Parameter identifier |
| Required | Whether the module requires the parameter |
| Default value | Value used when no explicit value is provided |
| Accepted format | Expected data type or format |
| Description | What the parameter controls |
| Side effects | Whether using the option changes remote state |

### Example of a Hypothetical Module Option Display

The following is an illustrative format, not actual output from a specific NetExec module.

```text
Module: example_module

Options:
  MODE       Operation mode
  PATH       Resource path
  OUTPUT     Output destination
```

The actual output depends on the selected module.

### Inspection Checklist

```text
[ ] Module exists.
[ ] Module supports selected protocol.
[ ] Required options identified.
[ ] Default values recorded.
[ ] Accepted formats understood.
[ ] Dependencies reviewed.
[ ] Side effects reviewed.
```

---

## 7. Understanding the `-o` Argument

The `-o` argument passes configuration values to a selected module.

### Syntax

```bash
-o KEY=value
```

### Example

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o MODE=example
```

This example demonstrates argument formatting only. `MODE` is not claimed to be a real option for a particular module.

### Multiple Options

Some modules support multiple key-value options.

A generic example:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY1=value1 KEY2=value2
```

Verify the installed version's argument parsing and the module's documented options before using multiple parameters.

### Important Rules

1. Use the exact option names shown by `--options`.
2. Respect the expected value format.
3. Do not supply parameters that the module does not recognize.
4. Check whether the option is mandatory.
5. Review default values before overriding them.
6. Avoid placing secrets directly in command history.
7. Use only approved values and targets.

---

## 8. Protocol Options vs Module Options

This distinction is essential.

NetExec has protocol-level options and module-level options.

They serve different purposes.

### Protocol-Level Options

These configure the connection or authentication process.

Examples include:

- Username.
- Password.
- Domain.
- Target port.
- Local authentication.
- Timeout.

### Module-Level Options

These configure the selected module.

Examples may include:

- Operation mode.
- Resource path.
- Output format.
- Module-specific filters.
- Processing parameters.

The actual available options depend on the protocol and module.

### Comparison

| Feature | Protocol Option | Module Option |
|---|---|---|
| Purpose | Configure protocol interaction | Configure module behavior |
| Username | Yes | No, unless explicitly implemented |
| Password | Yes | No, unless explicitly implemented |
| Port | Yes | No, unless explicitly implemented |
| Module name | No | Selected with `-M` |
| Module parameters | No | Supplied with `-o` |

### Example

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

Interpretation:

- `smb`: Selects the protocol.
- `<authorized_target>`: Selects the target.
- `-u`: Supplies the authentication username.
- `-p`: Supplies the authentication password.
- `-M`: Selects the module.
- `-o`: Supplies the module configuration.

---

## 9. Module Argument Data Types

Module parameters may accept different data types.

The accepted format must be determined from the module documentation.

### Common Data Types

| Type | Example | Description |
|---|---|---|
| String | `MODE=basic` | Text value |
| Integer | `LIMIT=10` | Whole number |
| Boolean | `ENABLED=true` | True or false |
| Path | `PATH=/tmp/example` | File or directory path |
| List | `ITEMS=a,b,c` | Multiple values in a defined format |
| Address | `SERVER=192.0.2.10` | Network address |

These are generic examples, not guaranteed NetExec option names.

### String Parameters

```bash
-o MODE=basic
```

### Numeric Parameters

```bash
-o LIMIT=10
```

### Boolean Parameters

```bash
-o ENABLED=true
```

### Path Parameters

```bash
-o PATH=/tmp/lab-output
```

### Important Consideration

A module may parse all received option values as strings and convert them internally.

Do not assume that every module supports the same data types or conversion behavior.

---

## 10. Module Argument Validation

Before executing a module, validate its configuration.

### Validation Workflow

```text
Select Protocol
      |
      v
List Available Modules
      |
      v
Select Module
      |
      v
Inspect Module Options
      |
      v
Identify Required Parameters
      |
      v
Check Value Formats
      |
      v
Review Side Effects
      |
      v
Execute Approved Module
      |
      v
Validate Results
```

### Pre-Execution Questions

- Does the module exist?
- Is it compatible with the selected protocol?
- Are required parameters present?
- Are values in the expected format?
- Are default values acceptable?
- Does the module require additional dependencies?
- Can the module modify remote data?
- Is the target within the authorized scope?

### Validation Record

```text
Protocol:
Module:
Required Options:
Optional Options:
Provided Values:
Dependencies:
Potential Side Effects:
Approved for Execution:
```

---

## 11. Multiple Module Options

Some modules accept more than one configuration option.

A generic command pattern is:

```bash
nxc <protocol> <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY1=value1 KEY2=value2
```

### Example Configuration

```text
KEY1 = example_value
KEY2 = 10
KEY3 = true
```

The option names and values above are illustrative.

### Handling Spaces

When a module option accepts text containing spaces, use the quoting format supported by the installed CLI parser.

Example:

```bash
-o MESSAGE="authorized lab test"
```

Because command-line parsing can differ between shells, validate the command locally before executing it against a target.

### Configuration Best Practices

- Keep values simple when possible.
- Avoid unnecessary special characters.
- Quote values containing spaces.
- Verify how the shell interprets the command.
- Never assume that one module's parsing behavior applies to another.

---

## 12. Common Module Argument Errors

| Error | Possible Cause | Recommended Action |
|---|---|---|
| Module not found | Incorrect module name | Recheck `-L` output |
| Unknown option | Invalid option name | Inspect `--options` |
| Missing required option | Mandatory value not supplied | Review module requirements |
| Invalid value | Incorrect value format | Check accepted format |
| Dependency error | Required package unavailable | Review module dependencies |
| Permission denied | Insufficient remote permissions | Review authorized account permissions |
| Unexpected output | Incorrect configuration | Validate supplied values |
| Argument parsing error | Incorrect shell quoting or syntax | Simplify and validate the command |
| Protocol incompatibility | Module does not support protocol | Select a compatible module |

### Troubleshooting Commands

```bash
nxc smb --help
```

```bash
nxc smb -L
```

```bash
nxc smb -M <module_name> --options
```

These commands help isolate whether the problem relates to the protocol, module discovery, or module configuration.

---

## 13. Module Execution and Operational Safety

A module is executable functionality, not merely a display option.

Some modules may perform read-only operations. Others may modify files, configuration, services, or remote resources.

### Risk Categories

| Category | Typical Behavior | Assessment Consideration |
|---|---|---|
| Informational | Collects information | Verify data sensitivity |
| Read-only | Reads authorized resources | Confirm scope |
| Administrative | Interacts with privileged functionality | Review permission requirements |
| Modifying | Changes remote state | Require explicit approval |
| Destructive | May delete or disrupt resources | Exclude unless specifically authorized |

### Safe Execution Principles

1. Read the module description.
2. Inspect every available option.
3. Review the module source when necessary.
4. Identify remote side effects.
5. Use a dedicated lab target.
6. Avoid unnecessary privilege requirements.
7. Record the exact command.
8. Verify the resulting system state.
9. Stop if unexpected behavior occurs.

### Important Rule

A module should never be executed solely because its name sounds useful.

Understand its behavior first.

---

## 14. Practical Exercises

All exercises must be performed against an isolated lab or explicitly authorized targets.

### Exercise 01 — Inspect Protocol Help

**Objective:** Understand the available module-related arguments.

```bash
nxc smb --help
```

Record:

```text
NetExec Version:
Protocol:
Module Selection Argument:
Module Option Argument:
Other Relevant Arguments:
```

### Exercise 02 — Discover Available Modules

**Objective:** Identify modules available for SMB.

```bash
nxc smb -L
```

Record:

- Number of listed modules.
- Module names.
- Descriptions.
- Any visible dependencies.

### Exercise 03 — Inspect a Module

**Objective:** Inspect the configuration of a listed module.

```bash
nxc smb -M <module_name> --options
```

Record:

```text
Module Name:
Description:
Required Options:
Optional Options:
Default Values:
Accepted Formats:
Potential Side Effects:
```

### Exercise 04 — Understand Protocol Arguments

**Objective:** Separate connection configuration from module configuration.

Review:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

Identify which arguments configure authentication and which select the module.

### Exercise 05 — Configure a Hypothetical Option

**Objective:** Understand key-value argument formatting.

Given this hypothetical configuration:

```text
MODE = basic
LIMIT = 5
ENABLED = true
```

Write a generic module command using these values.

Do not execute the command unless the selected module actually supports the specified options.

### Exercise 06 — Inspect Another Protocol

**Objective:** Compare module discovery across protocols.

```bash
nxc ldap -L
```

```bash
nxc winrm -L
```

Record differences between the module catalogues.

### Exercise 07 — Compare Module Options

Select two modules that are actually listed by the installed version.

For each module:

1. Inspect its options.
2. Record mandatory parameters.
3. Record optional parameters.
4. Compare accepted values.
5. Identify possible side effects.

### Exercise 08 — Diagnose Configuration Errors

Consider these hypothetical errors:

```text
Module not found
Unknown option
Missing required option
Invalid value
```

For each error, document:

- The likely cause.
- The command or output you would inspect.
- The correction process.

### Exercise 09 — Create a Module Execution Record

Use the following structure:

```text
Protocol:
Target:
Module:
NetExec Version:
Authentication Context:
Module Options:
Execution Time:
Execution Result:
Observed Side Effects:
Evidence:
```

### Exercise 10 — Build a Module Reference Table

| Protocol | Module | Required Options | Optional Options | Side Effects |
|---|---|---|---|---|
| SMB | | | | |
| LDAP | | | | |
| WinRM | | | | |
| SSH | | | | |
| RDP | | | | |

Only include modules confirmed by your installed NetExec version.

---

## 15. Module Execution Report

Use this template for practical assessments.

```markdown
# NetExec Module Execution Report

## Assessment Information

- Date:
- NetExec Version:
- Protocol:
- Target:
- Assessor:

## Module Information

- Module Name:
- Module Description:
- Module Compatibility:
- Module Source Reviewed:

## Configuration

| Option | Required | Supplied Value | Validation |
|---|---|---|---|
| | | | |
| | | | |

## Authentication Context

- Username:
- Authentication Method:
- Authentication Result:

## Execution

- Command:
- Execution Time:
- Execution Status:
- Output:

## Operational Impact

- Read-Only:
- Remote Changes:
- Dependencies:
- Permission Requirements:
- Potential Side Effects:

## Findings

### Finding 01

- Observation:
- Evidence:
- Impact:
- Recommendation:

## Conclusion

Summarize module behavior, configuration,
execution results, and operational impact.
```

---

## 16. Quick Reference

| Task | Command |
|---|---|
| Show NetExec version | `nxc --version` |
| Show protocol help | `nxc smb --help` |
| List SMB modules | `nxc smb -L` |
| List LDAP modules | `nxc ldap -L` |
| List WinRM modules | `nxc winrm -L` |
| Select a module | `-M <module_name>` |
| Inspect module options | `-M <module_name> --options` |
| Supply one option | `-o KEY=value` |
| Supply multiple options | `-o KEY1=value1 KEY2=value2` |
| Execute selected module | `nxc <protocol> <target> -M <module_name>` |

### Command Pattern

```bash
nxc <protocol> <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

---

## 17. Lab Completion Checklist

```text
[ ] Understand NetExec module architecture.
[ ] Understand protocol-specific module availability.
[ ] List available modules.
[ ] Understand the -M argument.
[ ] Understand the --options argument.
[ ] Understand the -o argument.
[ ] Distinguish protocol options from module options.
[ ] Identify required module parameters.
[ ] Identify optional module parameters.
[ ] Understand key-value argument formatting.
[ ] Understand common data types.
[ ] Validate module configuration.
[ ] Review module dependencies.
[ ] Review module side effects.
[ ] Understand common argument errors.
[ ] Create a module execution record.
[ ] Complete the knowledge check.
```

---

## 18. Knowledge Check

1. What is a NetExec module?
2. Why does NetExec use a module architecture?
3. What does the `-L` argument do?
4. What does the `-M` argument do?
5. What does `--options` display?
6. What is the purpose of `-o`?
7. What is the difference between protocol options and module options?
8. Why should module availability be checked before execution?
9. Does every module support every protocol?
10. What is a required module parameter?
11. What is an optional module parameter?
12. Why should default values be inspected?
13. What does a key-value option look like?
14. Why can quoting matter when supplying values?
15. What can cause a module-not-found error?
16. What can cause an unknown-option error?
17. Why should module dependencies be checked?
18. Why is reviewing module source code useful?
19. What is the difference between a read-only and modifying module?
20. What information should be recorded after module execution?

---

## 19. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Module Source Directory](https://github.com/Pennyw0rth/NetExec/tree/main/nxc/modules)

---

**Lab 17 Complete — Module Arguments**

**Next Lab:** `18_Custom_Module_Exploration.md`

The next lab focuses on exploring NetExec's module implementation, understanding module source code, identifying dependencies, and evaluating how custom modules are structured.