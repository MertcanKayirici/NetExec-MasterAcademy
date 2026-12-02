# 20. Module Development

## 1. Overview

NetExec uses a modular architecture that allows developers to extend its functionality through Python modules.

Modules are designed to perform specialized operations within supported protocols.

Instead of modifying NetExec's core implementation for every new feature, developers can create independent modules that integrate with the existing execution workflow.

This makes NetExec extensible and allows security professionals to develop custom functionality for authorized assessments.

In this lesson, we will explore:

- NetExec's module architecture.
- The `NXCModule` class.
- Module metadata.
- Module loading and discovery.
- The `options()` method.
- Module lifecycle hooks.
- Logging and error handling.
- Creating a basic custom enumeration module.
- Testing and troubleshooting custom modules.

> **Lab restriction:** Custom modules should only interact with systems and data you are authorized to assess. The example in this lesson performs a harmless local calculation and does not modify remote systems.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the purpose of NetExec's module framework.
- Describe the structure of an `NXCModule` class.
- Identify required module attributes.
- Understand how NetExec loads modules.
- Parse custom module options.
- Explain the `on_login()` and `on_admin_login()` hooks.
- Use NetExec's logging interface.
- Develop a basic custom module.
- Test and troubleshoot a module.

---

## 3. Understanding the Module Architecture

### 3.1 What Is Module Development?

Module development means creating additional functionality that integrates with NetExec's existing protocol implementations.

A module is generally a Python file containing an `NXCModule` class.

The class defines:

- Module metadata.
- Supported protocols.
- Module category.
- Configuration options.
- Execution hooks.

NetExec's module loader discovers and prepares these modules for execution.

### 3.2 Why Develop Custom Modules?

Custom modules are useful when:

- An assessment requires a specialized enumeration task.
- A repetitive operation needs automation.
- Existing modules do not cover a specific requirement.
- A team wants standardized assessment procedures.
- A developer wants to integrate a custom Python workflow.

Before developing a module, check whether the required functionality already exists.

```bash
nxc smb -L
```

Replace `smb` with the protocol you intend to use.

Avoid creating duplicate functionality unnecessarily.

### 3.3 Module Architecture

A simplified architecture:

```text
              NetExec CLI
                  |
                  v
              ModuleLoader
                  |
                  v
           Module Discovery
                  |
                  v
           Module Validation
                  |
                  v
          Module Initialization
                  |
                  v
          Option Configuration
                  |
                  v
          Protocol Connection
                  |
                  v
           Authentication
                  |
                  v
          Lifecycle Hook
                  |
                  v
          Module Functionality
                  |
                  v
             CLI Output
```

The module loader is responsible for discovering and preparing modules.

The protocol connection lifecycle determines when the appropriate module hooks execute.

---

## 4. The NXCModule Class

### 4.1 Basic Structure

NetExec modules use a class named:

```python
class NXCModule:
    pass
```

The class contains the module's metadata and implementation.

A simplified module structure:

```python
from nxc.helpers.misc import CATEGORY


class NXCModule:

    name = "example_module"
    description = "Example custom NetExec module"

    supported_protocols = ["smb"]

    category = CATEGORY.ENUMERATION

    def options(self, context, module_options):
        pass

    def on_login(self, context, connection):
        pass
```

This is a structural example. A functional module must implement the appropriate methods and behavior.

### 4.2 Required Metadata

The official example module defines the following metadata:

| Attribute | Purpose |
|---|---|
| `name` | Module identifier |
| `description` | Short module description |
| `supported_protocols` | Protocols supported by the module |
| `category` | Module classification |

The `name` should correspond to the module filename without its `.py` extension.

For example:

```text
example_module.py
```

```python
name = "example_module"
```

### 4.3 Module Categories

NetExec defines categories for classifying modules.

Common categories include:

- `CATEGORY.ENUMERATION`
- `CATEGORY.PRIVILEGE_ESCALATION`
- `CATEGORY.CREDENTIAL_DUMPING`

Select the category that accurately describes the module's purpose.

Do not classify a module as enumeration if its actual behavior modifies systems or accesses sensitive credentials.

---

## 5. Module Discovery and Loading

### 5.1 Built-in Module Directory

NetExec's built-in modules are stored in:

```text
nxc/modules/
```

Each module is generally represented by a Python file.

Example:

```text
nxc/
└── modules/
    ├── example_module.py
    ├── laps.py
    ├── whoami.py
    └── ...
```

### 5.2 User Module Directory

NetExec also supports a user-specific module directory:

```text
~/.nxc/modules/
```

This allows custom modules to be kept separate from the main NetExec source tree.

The exact paths depend on the installation and configuration.

### 5.3 Module Discovery

After placing a correctly structured module in a supported directory, inspect the available modules:

```bash
nxc smb -L
```

If your module supports SMB, its name should appear in the available module list when it loads successfully.

Use the appropriate protocol when checking other modules.

### 5.4 Module Validation

The module loader validates important properties before loading a module.

Examples of problems include:

- Missing metadata.
- Incorrect module name.
- Missing required options method.
- Missing lifecycle hook.
- Python import errors.
- Unsupported module structure.

A module that fails validation may not appear in the module list.

---

## 6. Module Options

### 6.1 The options() Method

The `options()` method processes user-provided module configuration.

Its general structure is:

```python
def options(self, context, module_options):
    pass
```

Parameters:

| Parameter | Description |
|---|---|
| `self` | Current module instance |
| `context` | NetExec execution context |
| `module_options` | Dictionary containing supplied module options |

### 6.2 Passing Options Through the CLI

NetExec uses `-o` to pass module-specific options.

Example:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M example_module \
-o MESSAGE=Hello
```

The module can retrieve the value:

```python
def options(self, context, module_options):
    self.message = module_options.get("MESSAGE", "Default message")
```

This gives the module a configurable input without requiring changes to its source code.

### 6.3 Validating Options

If a required option is missing or invalid, the module should report the problem and stop the module run.

Example:

```python
def options(self, context, module_options):

    self.target_name = module_options.get("NAME")

    if not self.target_name:
        context.log.fail("NAME is required")
        return False
```

The official development guidance recommends returning `False` after logging an invalid option.

Avoid calling `exit()` for ordinary option-validation failures.

### 6.4 Default Values

Options can have default values.

```python
def options(self, context, module_options):

    self.limit = int(module_options.get("LIMIT", 10))
```

In production modules, validate values that could otherwise cause the operation to fail.

For example, if a value must be a positive integer, reject zero and negative values.

---

## 7. Module Lifecycle Hooks

Lifecycle hooks determine when module functionality executes.

Two important hooks are:

- `on_login()`
- `on_admin_login()`

### 7.1 on_login()

The `on_login()` method is called after successful authentication.

General structure:

```python
def on_login(self, context, connection):

    context.log.display("Authentication succeeded")
```

It is appropriate for operations that do not require administrative privileges.

Examples include:

- Authorized information gathering.
- Non-privileged enumeration.
- Basic account-context inspection.

### 7.2 on_admin_login()

The `on_admin_login()` method is called for authenticated connections with administrative privileges.

General structure:

```python
def on_admin_login(self, context, connection):

    context.log.display("Administrative access confirmed")
```

It is appropriate only for functionality that genuinely requires administrative access.

Do not assume that an authenticated connection is automatically administrative.

### 7.3 Hook Selection

| Hook | Execution Condition |
|---|---|
| `on_login()` | Successful authentication |
| `on_admin_login()` | Successful authentication with administrative privileges |

The official example module describes these methods as alternative required execution hooks.

The NetExec connection implementation invokes `on_login()` when present and invokes `on_admin_login()` when administrative privileges are available and that hook exists.

### 7.4 Concurrent Execution

NetExec's module example describes these hooks as concurrent.

This matters when designing modules for multiple targets.

Avoid relying on shared mutable global state.

Keep module-specific state inside the `NXCModule` instance and make sure the implementation is safe for the execution model.

---

## 8. Logging and Error Handling

NetExec provides a logging interface through:

```python
context.log
```

Using this interface keeps module output consistent with the rest of NetExec.

### 8.1 Common Logging Methods

| Method | Purpose |
|---|---|
| `display()` | Normal status message |
| `success()` | Successful operation |
| `fail()` | Non-critical failure |
| `highlight()` | Important information |
| `info()` | Verbose informational output |
| `debug()` | Debugging information |
| `error()` | Critical error |
| `exception()` | Exception information and traceback |

### 8.2 Logging Example

```python
def on_login(self, context, connection):

    context.log.display("Starting module")

    context.log.success("Operation completed")

    context.log.info("Additional diagnostic information")
```

### 8.3 Exception Handling

A module should handle expected failures gracefully.

Example:

```python
def on_login(self, context, connection):

    try:
        result = 10 / 2

        context.log.success(
            f"Calculation result: {result}"
        )

    except Exception as error:

        context.log.fail(
            f"Operation failed: {error}"
        )
```

Use `context.log.exception()` when a critical exception requires traceback information.

Do not expose passwords, tokens, or other secrets in ordinary logs.

---

## 9. Building Your First Custom Module

We will now create a simple module that performs a harmless calculation.

The module does not execute commands on the target or modify remote systems.

### 9.1 Project Structure

Create the following file:

```text
~/.nxc/modules/
└── academy_calc.py
```

### 9.2 Module Source Code

```python
from nxc.helpers.misc import CATEGORY


class NXCModule:

    name = "academy_calc"

    description = "NetExec Academy calculation example"

    supported_protocols = ["smb"]

    category = CATEGORY.ENUMERATION

    def options(self, context, module_options):

        self.number = int(
            module_options.get("NUMBER", 10)
        )

    def on_login(self, context, connection):

        result = self.number * 2

        context.log.display(
            "Running Academy calculation module"
        )

        context.log.success(
            f"{self.number} multiplied by 2 = {result}"
        )
```

### 9.3 Understanding the Code

**Import:**

```python
from nxc.helpers.misc import CATEGORY
```

Imports NetExec's module category definitions.

**Class definition:**

```python
class NXCModule:
```

Defines the module class recognized by NetExec.

**Metadata:**

```python
name = "academy_calc"
description = "NetExec Academy calculation example"
supported_protocols = ["smb"]
category = CATEGORY.ENUMERATION
```

Describes the module and declares SMB as its supported protocol.

**Option parsing:**

```python
self.number = int(
    module_options.get("NUMBER", 10)
)
```

Reads the `NUMBER` option and uses `10` as the default.

**Execution hook:**

```python
def on_login(self, context, connection):
```

Runs after successful authentication.

**Result:**

```python
result = self.number * 2
```

Performs a local calculation.

### 9.4 Important Development Improvement

The example above is intentionally small.

For a production module, invalid input should be handled explicitly.

For example:

```python
def options(self, context, module_options):

    try:
        self.number = int(
            module_options.get("NUMBER", 10)
        )

    except ValueError:
        context.log.fail(
            "NUMBER must be an integer"
        )
        return False
```

This prevents invalid input from causing an unhandled conversion error.

---

## 10. Testing the Custom Module

### 10.1 Verify Module Discovery

Run:

```bash
nxc smb -L
```

Look for:

```text
academy_calc
```

If the module is missing, check:

- File location.
- Filename.
- Class name.
- Metadata.
- Python imports.
- Module validation errors.

### 10.2 Inspect Module Options

Run:

```bash
nxc smb -M academy_calc --options
```

This should display the module's supported options and documentation.

### 10.3 Execute the Module

Against an authorized lab target:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M academy_calc
```

The default number is `10`.

Expected calculation:

```text
10 multiplied by 2 = 20
```

### 10.4 Execute with a Custom Option

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M academy_calc \
-o NUMBER=25
```

Expected calculation:

```text
25 multiplied by 2 = 50
```

The remote connection is used to trigger the module lifecycle, but the calculation itself is local.

---

## 11. Development Best Practices

### 11.1 Follow NetExec's Module Structure

Use:

- One clearly named Python module file.
- One `NXCModule` class.
- Appropriate metadata.
- A supported lifecycle hook.
- A clearly defined options method.

### 11.2 Avoid Global State

Do not define module-specific variables, constants, or helper functions at module scope.

Keep module-specific state and helper methods inside the class.

This follows the current official NetExec repository guidance.

### 11.3 Validate Only What Is Necessary

Validate:

- Required arguments.
- Mutually exclusive options.
- Values that would cause an operation to fail before it can run.

Avoid unnecessarily validating values that the underlying protocol lookup can handle.

### 11.4 Keep Modules Focused

A good module should have a clear responsibility.

Avoid combining unrelated operations into one module.

### 11.5 Use Appropriate Logging

Use:

- `display()` for normal progress.
- `success()` for successful results.
- `fail()` for recoverable failures.
- `debug()` for diagnostic details.

Avoid logging sensitive information.

### 11.6 Test Against a Lab

Before using a custom module in an assessment:

1. Review the source code.
2. Test option parsing.
3. Test error handling.
4. Test the supported protocol.
5. Confirm the module does not perform unintended operations.
6. Verify output behavior.

---

## 12. Troubleshooting Module Development

### 12.1 Module Does Not Appear

Possible causes:

- Incorrect file location.
- Incorrect filename.
- Missing `NXCModule` class.
- Incorrect module metadata.
- Missing required methods.
- Python import failure.

Check the module path and NetExec output.

### 12.2 Module Name Validation Failure

The module name should match the filename without `.py`.

Example:

```text
academy_calc.py
```

```python
name = "academy_calc"
```

### 12.3 Invalid Option Error

Possible causes:

- Incorrect option name.
- Incorrect value type.
- Missing required parameter.

Use:

```bash
nxc smb -M academy_calc --options
```

### 12.4 Python Import Error

Possible causes:

- Missing dependency.
- Incorrect import path.
- Incompatible Python environment.
- Incorrect NetExec installation.

Verify that NetExec and the module use the expected Python environment.

### 12.5 Lifecycle Hook Does Not Run

Check:

- Whether authentication succeeded.
- Whether the module supports the selected protocol.
- Whether the required hook exists.
- Whether the connection reached the expected lifecycle stage.

For `on_admin_login()`, also verify that NetExec identified the connection as administrative.

---

## 13. Practical Exercises

### Exercise 1: Understand the Example Module

Read the official example module:

https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/example_module.py

Tasks:

1. Identify its metadata.
2. Find the `options()` method.
3. Find the lifecycle hooks.
4. List its logging methods.
5. Explain why the example contains both `on_login()` and `on_admin_login()`.

### Exercise 2: Build a Custom Module

Create:

```text
academy_calc.py
```

Requirements:

1. Define the `NXCModule` class.
2. Set the module name and description.
3. Support SMB.
4. Use the enumeration category.
5. Accept a `NUMBER` option.
6. Multiply the value by two.
7. Display the result through NetExec logging.

### Exercise 3: Add Input Validation

Modify the module so that:

- `NUMBER` must be an integer.
- Invalid values produce a clear error.
- Invalid options return `False`.
- Valid values continue normally.

### Exercise 4: Add a Second Option

Add:

```text
MULTIPLIER
```

The module should calculate:

```text
NUMBER * MULTIPLIER
```

For example:

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M academy_calc \
-o NUMBER=15 MULTIPLIER=4
```

Expected result:

```text
15 * 4 = 60
```

### Exercise 5: Review Module Security

Inspect the source of an existing module from the official repository.

Tasks:

1. Identify its supported protocols.
2. Identify its lifecycle hook.
3. Identify its required permissions.
4. Review its module options.
5. Determine whether it modifies remote state.
6. Explain how it handles errors.

---

## 14. Knowledge Check

**Question 1:** What is the class name used by NetExec modules?

A. `NetExecModule`  
B. `NXCModule`  
C. `ModuleBase`  
D. `NXCPlugin`

**Question 2:** Which method processes module-specific options?

A. `execute()`  
B. `run()`  
C. `options()`  
D. `initialize()`

**Question 3:** Which hook runs after successful authentication?

A. `on_login()`  
B. `on_admin()`  
C. `on_start()`  
D. `on_connect()`

**Question 4:** Which hook is intended for authenticated connections with administrative privileges?

A. `on_login()`  
B. `on_admin_login()`  
C. `on_error()`  
D. `on_options()`

**Question 5:** Which method displays a successful result?

A. `context.log.success()`  
B. `context.log.debug()`  
C. `context.log.error()`  
D. `context.log.info()`

**Question 6:** Where are built-in NetExec modules stored?

A. `nxc/database/`  
B. `nxc/modules/`  
C. `nxc/logs/`  
D. `nxc/targets/`

**Question 7:** Which directory supports user-specific modules?

A. `~/.nxc/modules/`  
B. `~/.ssh/modules/`  
C. `/etc/modules/`  
D. `~/netexec/logs/`

**Question 8:** What should a module do when required options are invalid?

A. Ignore the error  
B. Continue execution  
C. Log the reason and return `False` from `options()`  
D. Automatically change the supplied values

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | C |

---

## 16. Key Takeaways

- NetExec modules extend protocol functionality through Python.
- The primary module class is `NXCModule`.
- Module metadata describes its name, purpose, supported protocols, and category.
- `options()` processes configuration passed through `-o`.
- `on_login()` executes after successful authentication.
- `on_admin_login()` executes when administrative privileges are available.
- NetExec provides a logging interface through `context.log`.
- Built-in modules reside in `nxc/modules/`.
- User-specific modules can be stored in `~/.nxc/modules/`.
- Module names should match their filenames.
- Invalid module options should be logged and rejected.
- Custom modules should be focused, tested, and reviewed before use.

---

## 17. Next Part

**Part 04 — Advanced Usage**

The next lesson begins the advanced usage section.

**Lesson 21 — Target Specification**

We will explore:

- Single-target specification.
- Multiple targets.
- IP addresses and ranges.
- CIDR notation.
- Hostname and domain targets.
- Target files.
- Exclusion options.
- Target validation and assessment planning.

---

## 18. References

1. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec GitHub — Example Module  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/example_module.py

3. NetExec GitHub — Module Loader  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/loaders/moduleloader.py

4. NetExec GitHub — Connection Lifecycle  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py

5. NetExec GitHub — Repository Development Guidance  
   https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md

---

**NetExec Master Academy**  
*Understand the protocol. Master the tool. Practice responsibly.*