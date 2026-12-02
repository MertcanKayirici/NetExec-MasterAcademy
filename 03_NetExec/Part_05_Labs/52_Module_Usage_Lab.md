# 52. Module Usage Lab

**Part:** Part 05 — Practical Labs  
**Module:** NetExec Module Usage  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Environment:** Authorized Windows Lab

---

## 1. Overview

NetExec uses a modular architecture to extend the functionality of its supported network protocols.

A module is an additional component that performs a specific operation through a supported protocol.

Modules can provide functionality such as:

- System information collection.
- Security configuration inspection.
- Service discovery.
- Domain information collection.
- Application inventory.
- Protocol-specific enumeration.

Instead of implementing every operation directly inside a protocol command, NetExec allows additional functionality to be loaded through modules.

In this lesson, we will learn how to:

- Discover available modules.
- Understand module metadata.
- Inspect module options.
- Execute an approved read-only module.
- Configure module parameters.
- Interpret module output.
- Troubleshoot module execution.
- Understand module security requirements.

**Authorization requirement:** Only use modules against systems that you own or have explicit permission to assess. Some modules can access sensitive information, modify remote systems, or execute privileged operations. This lesson focuses on module discovery and controlled, read-only lab exercises.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of NetExec modules.
2. Understand the relationship between protocols and modules.
3. List available modules.
4. Identify supported protocols.
5. Inspect module options.
6. Understand module parameters.
7. Use the `-M` and `-o` arguments.
8. Recognize privilege requirements.
9. Execute an approved read-only module.
10. Interpret module output.
11. Identify common module errors.
12. Understand the security implications of module execution.

---

## 3. Understanding NetExec Modules

### 3.1 What Is a Module?

A module is a component that adds a particular capability to NetExec.

For example, the SMB protocol provides communication with Windows SMB services.

An SMB module can extend that functionality by performing an additional operation.

Conceptually:

```text
NetExec
   |
   v
Protocol
   |
   v
Module Loader
   |
   v
Selected Module
   |
   v
Module Execution
   |
   v
Output
```

### 3.2 Protocol vs. Module

These concepts should not be confused.

| Component | Responsibility |
|---|---|
| NetExec | Main application |
| Protocol | Defines how NetExec communicates with a service |
| Module | Adds a specific operation |
| Module option | Configures module behavior |
| Target | System against which the operation runs |

For example:

```bash
nxc smb <authorized_target>
```

This selects the SMB protocol.

Adding a module:

```bash
nxc smb <authorized_target> -M <approved_module>
```

This selects an additional module to execute through SMB.

### 3.3 Module Compatibility

Not every module supports every protocol.

A module may support:

- SMB only.
- LDAP only.
- WinRM only.
- Multiple protocols.

Always inspect the module's supported protocols before using it.

---

## 4. Understanding Module Arguments

NetExec provides several arguments for module management.

| Argument | Purpose |
|---|---|
| `-L` | List available modules |
| `-M` | Select a module |
| `--options` | Display module options |
| `-o` | Supply module options |

The general syntax is:

```bash
nxc <protocol> <target> -M <module_name>
```

With module options:

```bash
nxc <protocol> <target> \
  -M <module_name> \
  -o OPTION_NAME=OPTION_VALUE
```

Module options use a `KEY=value` format.

The actual option names depend on the selected module.

---

## 5. Practical Exercise 1 — Verify NetExec

First, verify that NetExec is installed:

```bash
nxc --version
```

Display the general help:

```bash
nxc --help
```

Inspect the SMB protocol options:

```bash
nxc smb --help
```

Inspect another protocol:

```bash
nxc ldap --help
```

### Record Your Findings

| Check | Result |
|---|---|
| NetExec version | |
| SMB protocol available | |
| LDAP protocol available | |
| Module-related arguments identified | |

---

## 6. Practical Exercise 2 — List Available Modules

NetExec can display modules supported by a particular protocol.

List SMB modules:

```bash
nxc smb -L
```

List LDAP modules:

```bash
nxc ldap -L
```

List WinRM modules:

```bash
nxc winrm -L
```

The available modules depend on the installed NetExec version.

### Understanding the Output

The module listing can include information such as:

- Module name.
- Module description.
- Supported protocols.
- Required privileges.

Some versions divide modules into privilege categories.

For example:

```text
LOW PRIVILEGE MODULES

Module A
Module B

HIGH PRIVILEGE MODULES (requires admin privs)

Module C
Module D
```

This is an illustrative example, not a real module inventory.

### Why Are Privilege Requirements Important?

Some operations can run with ordinary authenticated access.

Others require administrative permissions.

Before selecting a module, understand:

1. What information it accesses.
2. Whether it changes the target.
3. Whether it requires administrator privileges.
4. Whether it is appropriate for the assessment scope.

---

## 7. Practical Exercise 3 — Inspect a Module

After listing the modules, select an approved module suitable for read-only inventory or configuration inspection.

Do not select a module designed for credential extraction, lateral movement, persistence, or destructive operations.

The following command displays the options of a selected module:

```bash
nxc smb -M <approved_module> --options
```

For another protocol:

```bash
nxc ldap -M <approved_module> --options
```

### Example Output Structure

```text
Module: <approved_module>

Options:

OPTION_ONE
    Description of option one

OPTION_TWO
    Description of option two
```

This is a generic illustration.

The real option names and descriptions are provided by the installed module.

### What Should You Inspect?

For each module, identify:

| Property | Description |
|---|---|
| Module name | Unique module identifier |
| Description | What the module does |
| Supported protocols | Where the module can run |
| Required privileges | Permissions needed |
| Options | Configurable parameters |
| Side effects | Whether it changes the target |
| Output | Information returned by the module |

---

## 8. Practical Exercise 4 — Understand Module Options

Module options are passed using `-o`.

General syntax:

```bash
nxc <protocol> <target> \
  -M <module_name> \
  -o OPTION_NAME=OPTION_VALUE
```

A module might define a configuration option such as:

```text
OUTPUT_FORMAT
```

An illustrative command could look like:

```bash
nxc smb <authorized_target> \
  -M <approved_module> \
  -o OUTPUT_FORMAT=text
```

**Important:** `OUTPUT_FORMAT` is an illustrative option name. It is not a universal NetExec module option.

Always use the exact option names displayed by:

```bash
nxc smb -M <approved_module> --options
```

### Multiple Options

Some modules accept multiple options.

The general syntax is:

```bash
nxc smb <authorized_target> \
  -M <approved_module> \
  -o OPTION_ONE=value1 OPTION_TWO=value2
```

Only supply options that are documented by the selected module.

---

## 9. Practical Exercise 5 — Execute an Approved Read-Only Module

Now select a module that meets all of these conditions:

- Supports the chosen protocol.
- Performs read-only inventory or configuration inspection.
- Does not extract credentials or secrets.
- Does not modify the target.
- Is appropriate for the account's permissions.

First inspect its options:

```bash
nxc smb -M <approved_module> --options
```

Then execute it against your authorized lab target:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -M <approved_module>
```

If the module requires a documented option, supply it using `-o`.

### Example Execution Flow

```text
1. Select protocol
       |
       v
2. Identify compatible module
       |
       v
3. Inspect module options
       |
       v
4. Review required privileges
       |
       v
5. Confirm read-only behavior
       |
       v
6. Execute against authorized target
       |
       v
7. Review module output
```

### Record Your Results

| Field | Result |
|---|---|
| Module name | |
| Supported protocol | |
| Required privileges | |
| Options inspected | |
| Target | |
| Execution successful | |
| Information collected | |
| Target modified | |

---

## 10. Practical Exercise 6 — Understand Multiple Modules

NetExec supports selecting multiple modules in a single command.

The general syntax is:

```bash
nxc <protocol> <target> \
  -M <module_one> \
  -M <module_two>
```

The official module documentation describes this multi-module syntax.

However, executing multiple modules increases the scope and potential impact of an assessment.

For this academy exercise:

- Do not combine modules with unknown behavior.
- Inspect every module independently.
- Confirm that each module is compatible with the protocol.
- Review all module options.
- Confirm that all operations are authorized.
- Prefer separate executions when investigating unfamiliar modules.

The goal is to understand the syntax, not to execute an uncontrolled collection of operations.

---

## 11. Understanding Module Execution

A module execution generally follows several stages.

### Stage 1 — Module Discovery

NetExec identifies the available modules.

### Stage 2 — Compatibility Check

The selected module is checked against the requested protocol.

### Stage 3 — Module Initialization

NetExec loads the module and validates its configuration.

### Stage 4 — Protocol Connection

NetExec establishes the required protocol connection.

### Stage 5 — Module Execution

The module performs its defined operation.

### Stage 6 — Output Processing

The module reports its findings or execution status.

### Simplified Workflow

```text
User Command
     |
     v
Protocol Selection
     |
     v
Module Loader
     |
     v
Module Validation
     |
     v
Module Initialization
     |
     v
Protocol Connection
     |
     v
Module Execution
     |
     v
Result Processing
     |
     v
Console Output
```

This is a conceptual workflow. Internal implementation details may vary between releases.

---

## 12. Understanding Module Errors

Module execution can fail for several reasons.

| Error | Possible Cause |
|---|---|
| Module not found | Incorrect module name or unavailable module |
| Unsupported protocol | Module does not support the selected protocol |
| Missing option | Required module parameter was not supplied |
| Invalid option | Incorrect option name or value |
| Authentication failure | Credentials were rejected |
| Permission denied | Account lacks required privileges |
| Connection failure | Target service is unavailable |
| Initialization failure | Module could not initialize |
| Dependency error | Required Python package or dependency is missing |

### Troubleshooting Workflow

Start by checking the installed version:

```bash
nxc --version
```

Check the protocol:

```bash
nxc smb --help
```

List available modules:

```bash
nxc smb -L
```

Inspect the selected module:

```bash
nxc smb -M <approved_module> --options
```

Review the error message before changing any configuration.

Do not assume that every module failure is caused by authentication.

---

## 13. Module Security and Risk Classification

Not all modules have the same security impact.

A useful way to assess modules is to classify them by behavior.

| Category | Typical Behavior | Assessment |
|---|---|---|
| Information gathering | Collects basic system information | Generally lower impact |
| Configuration inspection | Reads security or service configuration | Generally lower impact |
| Application inventory | Identifies installed applications | May expose sensitive information |
| File access | Reads or transfers files | Higher data exposure risk |
| Credential access | Accesses authentication material | High risk |
| Remote execution | Executes commands on a target | High risk |
| Configuration modification | Changes system settings | High operational risk |

This is a practical risk classification, not an official NetExec module taxonomy.

### Questions Before Executing a Module

1. What does the module do?
2. Which protocol does it use?
3. Does it require administrator privileges?
4. Does it read sensitive information?
5. Does it modify the target?
6. Does it generate files or other artifacts?
7. Is its execution explicitly authorized?
8. How will the output be protected?

---

## 14. Practical Exercises

Complete these exercises in your isolated lab.

### Exercise 1 — List SMB Modules

```bash
nxc smb -L
```

Record five available module names.

### Exercise 2 — List LDAP Modules

```bash
nxc ldap -L
```

Identify which modules are compatible with LDAP.

### Exercise 3 — Inspect a Module

```bash
nxc smb -M <approved_module> --options
```

Record all available options.

### Exercise 4 — Analyze Privilege Requirements

Choose one module and determine:

- Whether administrator privileges are required.
- Whether the module is read-only.
- Which information it accesses.

### Exercise 5 — Execute a Read-Only Module

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -M <approved_module>
```

Record the result.

### Exercise 6 — Investigate an Error

Use a deliberately incorrect module name in a local command that does not connect to a target:

```bash
nxc smb -M <nonexistent_module> --options
```

Observe the error.

Explain why module discovery is important.

### Exercise 7 — Prepare a Module Assessment Report

Document:

- Module name.
- Description.
- Supported protocols.
- Required privileges.
- Available options.
- Execution purpose.
- Target information.
- Results.
- Security impact.
- Recommendations.

Do not include passwords, hashes, tokens, or other secrets.

---

## 15. Knowledge Check

**Question 1**

What is the primary purpose of a NetExec module?

A. Replace the protocol layer.  
B. Extend NetExec with additional functionality.  
C. Configure the operating system.  
D. Replace the NetExec database.

**Question 2**

Which argument lists available modules?

A. `-M`  
B. `-o`  
C. `-L`  
D. `-p`

**Question 3**

Which argument selects a module?

A. `-M`  
B. `-L`  
C. `-u`  
D. `-d`

**Question 4**

Which argument displays a module's options?

A. `--shares`  
B. `--options`  
C. `--local-auth`  
D. `--port`

**Question 5**

How are module options generally supplied?

A. `-o KEY=value`  
B. `-u KEY=value`  
C. `-p KEY=value`  
D. `-H KEY=value`

**Question 6**

Does every module support every protocol?

A. Yes.  
B. No.

**Question 7**

Why should module privilege requirements be checked?

A. To change the protocol automatically.  
B. To understand the permissions required for execution.  
C. To disable authentication.  
D. To increase the target's network speed.

**Question 8**

What should you do before executing an unfamiliar module?

A. Execute it immediately.  
B. Combine it with several other modules.  
C. Inspect its behavior, options, compatibility, and side effects.  
D. Disable the target firewall.

---

## 16. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Modules extend NetExec functionality. |
| 2 | C | `-L` lists available modules. |
| 3 | A | `-M` selects a module. |
| 4 | B | `--options` displays module options. |
| 5 | A | Module options use `-o KEY=value`. |
| 6 | B | Module compatibility depends on supported protocols. |
| 7 | B | Some modules require elevated privileges. |
| 8 | C | Understanding behavior and impact is essential. |

---

## 17. Key Takeaways

1. NetExec modules extend protocol functionality.
2. Modules are loaded through the module loader.
3. `-L` lists available modules.
4. `-M` selects a module.
5. `--options` displays module options.
6. `-o` supplies module configuration.
7. Module options use a `KEY=value` format.
8. Module compatibility depends on protocol support.
9. Some modules require administrator privileges.
10. Module execution can have different security impacts.
11. Unknown modules should be inspected before execution.
12. Read-only operations are preferable for introductory inventory exercises.

---

## 18. Next Lesson

**Lesson 53 — Credential Management Lab**

In the next lesson, we will examine how NetExec handles credentials during practical assessments.

Topics will include:

- Credential sources.
- Username and password handling.
- Credential database integration.
- Credential IDs.
- Credential organization.
- Secure credential storage.
- Credential reuse considerations.
- Authentication result management.
- Credential exposure prevention.

---

## 19. References

1. NetExec Official Wiki — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec GitHub — Module Loader and Execution  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/loaders/moduleloader.py

3. NetExec GitHub — Main Execution Workflow  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

4. NetExec GitHub — Official Repository  
   https://github.com/Pennyw0rth/NetExec

5. NetExec Official Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

---

**NetExec Master Academy**  
*Understand the Module. Inspect Its Behavior. Execute Responsibly.*