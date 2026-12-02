# 16. SMB Modules

## 1. Overview

NetExec modules extend the functionality of the tool beyond its built-in protocol operations.

They provide additional capabilities for enumeration, information gathering, security assessment, and authorized remote operations.

The SMB protocol has a large collection of modules designed to interact with Windows systems and Active Directory environments.

Examples of module functionality include:

- Enumerating Windows configuration.
- Collecting system information.
- Inspecting network shares.
- Identifying security configurations.
- Collecting authorized assessment data.
- Performing specific administrative checks.

Understanding modules is essential for using NetExec effectively.

This lesson focuses on the SMB module system, module discovery, execution, configuration, output interpretation, and practical workflows.

All module operations in this lesson are intended for authorized lab environments.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what NetExec modules are.
- Understand the relationship between protocols and modules.
- Discover available SMB modules.
- Inspect module descriptions and options.
- Execute a selected module.
- Pass configuration values to modules.
- Understand module output.
- Execute multiple modules in one command.
- Understand module execution requirements.
- Identify common module execution problems.
- Develop a structured SMB module assessment workflow.

## 3. What Are NetExec Modules?

A NetExec module is an extension that adds a specific operation to an existing protocol implementation.

The protocol handles communication with the remote service.

The module performs a specialized task using that protocol connection.

For example:

```text
                    NETEXEC
                       |
                       v
                    SMB PROTOCOL
                       |
             +---------+---------+
             |         |         |
             v         v         v
          MODULE A  MODULE B  MODULE C
             |         |         |
             v         v         v
         Enumeration  System   Assessment
                      Checks    Collection
```

A module is not a separate network protocol.

It works through an existing NetExec protocol implementation.

### 3.1 Protocol vs. Module

These concepts should not be confused.

| Component | Responsibility |
|---|---|
| Protocol | Establishes communication with a service |
| Authentication | Establishes the identity of the connecting account |
| Module | Performs a specialized operation |
| Module Options | Configure module behavior |
| Output | Reports the result of the operation |

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name>
```

In this command:

- `smb` selects the protocol.
- The target identifies the remote system.
- The credentials are used for authentication.
- `-M` selects the module.

## 4. SMB Module Architecture

SMB modules operate through NetExec's SMB protocol implementation.

A simplified execution architecture:

```text
                 NETEXEC COMMAND
                        |
                        v
                  SMB PROTOCOL
                        |
                        v
                 TARGET CONNECTION
                        |
                        v
                 AUTHENTICATION
                        |
                        v
                 MODULE SELECTION
                        |
                        v
                MODULE INITIALIZATION
                        |
                        v
                 MODULE EXECUTION
                        |
                        v
                 RESULT PROCESSING
                        |
                        v
                   OUTPUT LOGGING
```

### 4.1 Protocol Connection

NetExec establishes an SMB connection to the target.

The connection provides the communication context used by the module.

### 4.2 Authentication

Depending on the module, authentication may be required.

The available operations depend on the permissions of the authenticated account.

### 4.3 Module Initialization

NetExec loads the selected module and processes its configuration.

The module can validate required options before execution.

### 4.4 Module Execution

The module performs its specific operation.

This may involve:

- Querying remote information.
- Enumerating configuration.
- Reading permitted resources.
- Performing a security check.
- Collecting assessment data.

### 4.5 Result Processing

The module reports its findings through NetExec's logging system.

Results may be displayed directly in the terminal or saved through the relevant module functionality.

## 5. Discovering SMB Modules

NetExec provides a built-in module discovery mechanism.

To list the available SMB modules:

```bash
nxc smb -L
```

The `-L` option lists modules available for the selected protocol.

### 5.1 Understanding the Module List

The output generally contains information such as:

- Module name.
- Module description.
- Supported protocol.
- Module purpose.

Example of a simplified module listing:

```text
SMB Modules

Name              Description
------------------------------------------------
spider_plus       Enumerate accessible share contents
enum_av           Collect antivirus information
enum_dns          Collect DNS-related information
printnightmare    Check related printer configuration
```

This is an illustrative example, not a guaranteed list of modules in every NetExec version.

Module availability can change between releases.

### 5.2 Why Module Discovery Matters

Module discovery helps identify which capabilities are available in the installed version.

It also prevents assumptions about unsupported module names or options.

Always inspect the local module list before building an assessment command.

## 6. Understanding Module Information

A module name alone does not explain its complete behavior.

Before running a module, inspect its description and available options.

A module may require specific permissions, dependencies, or configuration values.

### 6.1 Inspect Module Options

The general syntax is:

```bash
nxc smb -M <module_name> --options
```

Example:

```bash
nxc smb -M spider_plus --options
```

This displays the options supported by the selected module.

### 6.2 Module Options

Module options control how a module operates.

Examples of possible configuration values include:

- Directory paths.
- Search filters.
- Output locations.
- Collection settings.
- Operation limits.
- Feature toggles.

The actual options depend on the module.

### 6.3 Module Option Format

NetExec uses the `-o` option to pass module-specific configuration.

The general format is:

```text
KEY=value
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name> -o OPTION=value
```

The option name must match the module's supported configuration.

Do not assume that all modules use the same options.

## 7. Executing an SMB Module

The general command structure is:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name>
```

### 7.1 Basic Module Execution

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M spider_plus
```

This executes the selected SMB module against the authorized target.

The module's behavior depends on its implementation and configuration.

### 7.2 Execute a Module With Options

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name> -o OPTION=value
```

Multiple module options may be supplied:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name> -o OPTION1=value OPTION2=value
```

Use only options documented by the selected module.

### 7.3 Execute Multiple Modules

NetExec allows multiple modules to be specified in one command.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_a> -M <module_b>
```

Another example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_a> -M <module_b> -M <module_c>
```

Each module is selected using another `-M` argument.

Important considerations:

- Each module may perform a different operation.
- Each module may have separate requirements.
- Execution order and behavior depend on the implementation.
- A failure in one module does not necessarily mean every other module will fail.
- Review the output of each module separately.

## 8. Understanding Module Output

NetExec uses structured logging to communicate execution results.

The output may contain:

- Information messages.
- Successful operations.
- Warnings.
- Errors.
- Module-specific findings.

Example:

```text
SMB 192.0.2.50 445 LAB-WIN01
[*] Starting module: example_module
[+] Information collected
[*] Module execution completed
```

This is an illustrative output format.

### 8.1 Information Messages

Information messages describe what the module is doing.

Example:

```text
[*] Starting module
```

This does not necessarily mean the operation succeeded.

### 8.2 Success Messages

A success message indicates that a particular operation completed successfully.

Example:

```text
[+] Information collected
```

Interpret the result in the context of the module's purpose.

### 8.3 Warning Messages

Warnings indicate conditions that may affect the result.

Possible reasons include:

- Missing optional configuration.
- Limited permissions.
- Unsupported target behavior.
- Incomplete information.

### 8.4 Error Messages

Errors indicate that an operation could not complete.

Common causes include:

- Missing module dependencies.
- Incorrect module options.
- Insufficient permissions.
- Network connectivity problems.
- Unsupported target configuration.

## 9. Module Permissions and Requirements

Not every SMB module requires the same level of access.

Some modules may work with ordinary authenticated users.

Others may require administrative permissions or access to specific Windows services.

### 9.1 Authentication Requirements

A module may require an authenticated SMB session.

Other modules may support operations that do not require valid credentials.

Check the module documentation before execution.

### 9.2 Permission Requirements

The account must have the permissions needed by the selected operation.

Examples:

| Operation | Possible Requirement |
|---|---|
| Basic Information Collection | Authenticated access |
| Share Enumeration | Share enumeration permissions |
| Remote Registry Query | Remote Registry access |
| Administrative Configuration Checks | Administrative permissions |
| Sensitive Data Collection | Explicit authorization and elevated permissions |

The actual requirements depend on the module and target configuration.

### 9.3 Authentication Does Not Guarantee Module Success

A successful SMB login does not guarantee that every module can execute.

For example:

- The user may authenticate successfully.
- The user may lack permission to access a specific share.
- The user may be unable to query a protected registry location.
- The module may require a service that is disabled.

Always distinguish authentication results from module execution results.

## 10. Example: Spider Plus

`spider_plus` is an SMB module used to enumerate files and directories in accessible shares.

It can help identify:

- Available files.
- Directory structures.
- File metadata.
- Potentially interesting file locations.

It is useful for authorized file exposure assessments.

### 10.1 Inspect Options

```bash
nxc smb -M spider_plus --options
```

Review the available options before execution.

### 10.2 Execute the Module

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M spider_plus
```

### 10.3 Understanding the Results

The module can enumerate accessible share contents.

Depending on its configuration and permissions, it may produce information about:

- Share names.
- Directory paths.
- File names.
- File metadata.

Some configurations may also download selected files.

Always inspect the module options and output location before enabling file downloads.

## 11. Example: Antivirus Information Collection

NetExec includes SMB modules that can collect antivirus-related information.

An example module is:

```text
enum_av
```

### 11.1 Inspect the Module

```bash
nxc smb -M enum_av --options
```

### 11.2 Execute the Module

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M enum_av
```

### 11.3 Assessment Purpose

Antivirus information can help document the endpoint security configuration.

A report may include:

- Detected antivirus products.
- Available security information.
- Collection limitations.
- Whether the result could be retrieved.

The presence of an antivirus product does not automatically establish that the system is fully protected.

## 12. Example: Module Configuration

Consider a module that accepts an output directory option.

The following example demonstrates the general configuration format:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name> -o OUTPUT_DIR=./results
```

This is a syntax example.

`OUTPUT_DIR` is not a universal NetExec module option. The selected module must explicitly support it.

Always inspect:

```bash
nxc smb -M <module_name> --options
```

before supplying module configuration.

## 13. Module Development Structure

NetExec modules are implemented in Python.

The module system provides a framework for extending NetExec functionality.

A simplified module file may look like this:

```python
from impacket.smbconnection import SMBConnection

class NXCModule:

    name = "example"
    description = "Example SMB module"
    supported_protocols = ["smb"]
    opsec_safe = True
    multiple_hosts = True

    def options(self, context, module_options):
        pass

    def on_login(self, context, connection):
        pass
```

This is a simplified structural illustration, not a complete production-ready module.

### 13.1 NXCModule Class

The module defines an `NXCModule` class.

This class provides the module metadata and lifecycle methods.

### 13.2 Module Metadata

Common metadata attributes include:

| Attribute | Purpose |
|---|---|
| `name` | Module identifier |
| `description` | Module description |
| `supported_protocols` | Supported protocols |
| `opsec_safe` | Indicates the module's declared operational security classification |
| `multiple_hosts` | Indicates whether the module supports multiple hosts |

The exact module metadata and behavior should follow the current NetExec development conventions.

### 13.3 Module Lifecycle Methods

Common lifecycle methods include:

- `options()`
- `on_login()`
- `on_admin_login()`
- `on_request()`
- `on_shutdown()`

The methods used depend on the module's requirements.

For example:

**`options()`**

Processes module-specific configuration.

**`on_login()`**

Runs when the protocol connection reaches the authenticated login stage.

**`on_admin_login()`**

Runs when an administrative login condition is reached.

**`on_request()`**

Handles protocol-specific request events when implemented.

**`on_shutdown()`**

Performs cleanup or finalization when implemented.

### 13.4 Module Development Considerations

When developing a module:

- Follow the current NetExec module structure.
- Keep module-specific state inside the module class.
- Validate required configuration.
- Use the provided context and connection objects.
- Handle errors safely.
- Avoid unnecessary network operations.
- Document module requirements.
- Test against an isolated lab.

The module API may change between releases.

Use the current source code and development guidance when building custom modules.

## 14. Common Module Execution Problems

### 14.1 Module Not Found

Possible causes:

- Incorrect module name.
- Module unavailable in the installed version.
- Incomplete installation.
- Module removed or renamed.

Solution:

```bash
nxc smb -L
```

Use the exact module name displayed by the installed version.

### 14.2 Invalid Module Options

Possible causes:

- Incorrect option name.
- Incorrect value format.
- Missing required option.
- Unsupported option.

Solution:

```bash
nxc smb -M <module_name> --options
```

Compare the supplied values with the documented options.

### 14.3 Permission Denied

Possible causes:

- Insufficient user privileges.
- Restricted share access.
- Disabled Windows service.
- Access restrictions on the requested resource.

Solution:

- Verify the account's permissions.
- Review the module's requirements.
- Check the relevant Windows service.
- Confirm that the resource is within the authorized scope.

### 14.4 Missing Dependencies

Some modules rely on external Python packages.

Possible causes:

- Missing dependency.
- Incorrect Python environment.
- Incomplete installation.

Solution:

- Review the module documentation.
- Verify the NetExec installation.
- Install dependencies through the supported project installation process.

### 14.5 No Results Returned

Possible causes:

- No matching information.
- Insufficient permissions.
- Unsupported target configuration.
- Empty or inaccessible resources.
- Module-specific filtering.

A module returning no findings does not automatically mean that the target has no security issues.

## 15. SMB Module Assessment Workflow

A structured workflow helps prevent unnecessary operations.

```text
                 IDENTIFY TARGET
                       |
                       v
                 VERIFY SMB ACCESS
                       |
                       v
                DISCOVER MODULES
                       |
                       v
                SELECT A MODULE
                       |
                       v
                INSPECT OPTIONS
                       |
                       v
              REVIEW REQUIREMENTS
                       |
                       v
                EXECUTE MODULE
                       |
                       v
                ANALYZE OUTPUT
                       |
                       v
               DOCUMENT FINDINGS
```

### Workflow Checklist

| Stage | Action |
|---|---|
| 1 | Confirm target authorization |
| 2 | Verify SMB connectivity |
| 3 | Identify available modules |
| 4 | Select a relevant module |
| 5 | Inspect module options |
| 6 | Verify permission requirements |
| 7 | Execute the module |
| 8 | Review results and errors |
| 9 | Save assessment evidence |
| 10 | Prepare the report |

## 16. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Discover SMB Modules

Run:

```bash
nxc smb -L
```

Record:

- Total modules displayed.
- Module names.
- Module descriptions.
- Modules relevant to enumeration.

### Exercise 2 — Inspect Module Options

Run:

```bash
nxc smb -M spider_plus --options
```

Document:

- Available options.
- Default values.
- Required options.
- Optional configuration values.

### Exercise 3 — Execute an SMB Module

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M spider_plus
```

Record:

- Authentication result.
- Module initialization result.
- Shares accessed.
- Files or directories discovered.
- Any permission errors.

### Exercise 4 — Inspect Antivirus Module Options

Run:

```bash
nxc smb -M enum_av --options
```

Explain what information the module is designed to collect.

### Exercise 5 — Collect Antivirus Information

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M enum_av
```

Record the returned information.

If the module cannot retrieve information, identify possible permission or configuration limitations.

### Exercise 6 — Configure a Module Option

Choose a module that supports at least one configurable option.

First inspect its options:

```bash
nxc smb -M <module_name> --options
```

Then execute it using a valid option:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_name> -o KEY=value
```

Document the difference between the default behavior and the configured behavior.

### Exercise 7 — Execute Multiple Modules

Select two harmless enumeration modules available in your installed version.

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -M <module_a> -M <module_b>
```

Compare their output.

Explain why different modules can produce different results even when they use the same SMB connection.

### Exercise 8 — Troubleshooting

Intentionally use an invalid module name in your isolated lab:

```bash
nxc smb <authorized_target> -M nonexistent_module
```

Observe the error.

Then inspect the available module list and identify the correct syntax.

### Exercise 9 — Prepare a Module Assessment Report

Create a report containing:

- Target information.
- SMB connection status.
- Selected module names.
- Module descriptions.
- Required permissions.
- Module options.
- Execution results.
- Errors and limitations.
- Security findings.
- Recommendations.

## 17. Knowledge Check

### Question 1

What is the primary purpose of a NetExec module?

A. Replace the network protocol  
B. Extend protocol functionality with specialized operations  
C. Install a new operating system  
D. Replace authentication  

### Question 2

Which command lists available SMB modules?

A. `nxc smb --shares`  
B. `nxc smb -L`  
C. `nxc smb --users`  
D. `nxc smb --sessions`  

### Question 3

Which option selects a module?

A. `-M`  
B. `-u`  
C. `-p`  
D. `-d`  

### Question 4

Which command displays the options of a specific SMB module?

A. `nxc smb -M <module_name> --options`  
B. `nxc smb --shares`  
C. `nxc smb --users`  
D. `nxc smb --version`  

### Question 5

Which option passes module-specific configuration?

A. `-o`  
B. `-H`  
C. `-t`  
D. `-k`  

### Question 6

What is the general format of a module option?

A. `KEY=value`  
B. `KEY:value:value`  
C. `VALUE/KEY`  
D. `KEY->VALUE->KEY`  

### Question 7

Can multiple modules be specified in one NetExec command?

A. No  
B. Yes, using multiple `-M` arguments  
C. Only with LDAP  
D. Only without authentication  

### Question 8

Does successful SMB authentication guarantee that every module will execute successfully?

A. Yes  
B. No  
C. Only with domain accounts  
D. Only with guest accounts  

### Question 9

Which module is commonly used for SMB share-content enumeration?

A. `spider_plus`  
B. `enum_dns`  
C. `rdp`  
D. `ssh`  

### Question 10

What is the purpose of the `options()` lifecycle method?

A. Establish a TCP connection  
B. Process module-specific configuration  
C. Replace the SMB protocol  
D. Terminate the operating system  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | A |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | B |

## 18. Key Takeaways

- NetExec modules extend the capabilities of protocol implementations.
- SMB modules operate through the SMB protocol implementation.
- Modules perform specialized operations such as enumeration and information collection.
- `nxc smb -L` lists available SMB modules.
- `-M` selects a module.
- `--options` displays module-specific configuration options.
- `-o` passes configuration values to a module.
- Module options use the `KEY=value` format.
- Multiple modules can be selected in one command.
- Successful authentication does not guarantee successful module execution.
- Module permissions and dependencies vary.
- NetExec modules are implemented in Python.
- Custom module development requires understanding the module lifecycle and current API.
- Module output must be interpreted in the context of its operation and limitations.

## 19. Next Lesson

**Lesson 17 — LDAP Modules**

In the next lesson, we will examine NetExec's LDAP module system.

Topics will include:

- LDAP module architecture.
- Discovering available LDAP modules.
- LDAP module execution.
- Module-specific options.
- Active Directory information collection.
- LDAP module permissions.
- Understanding LDAP module output.
- Practical LDAP module assessment workflows.

## 20. References

1. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

3. NetExec Official GitHub Repository — SMB Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py

4. NetExec Official GitHub Repository — Module Directory  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/modules

5. NetExec Official GitHub Repository — Development Guidance  
   https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md

6. NetExec Official Documentation — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

7. NetExec Official GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>