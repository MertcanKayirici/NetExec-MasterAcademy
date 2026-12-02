# Lab 18 — Custom Module Exploration

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Topic:** Custom Module Architecture and Source Code Exploration  
> **Level:** Intermediate / Advanced  
> **Language:** Python  
> **Objective:** Understand how NetExec modules are structured, loaded, configured, and executed. Learn how to inspect existing modules and build a minimal educational custom module for an isolated lab environment.

---

## 1. Lab Objectives

NetExec uses a modular architecture that allows protocol-specific functionality to be extended through Python modules.

Understanding this architecture helps security professionals:

- Inspect how existing modules work.
- Understand module lifecycle methods.
- Identify supported protocols.
- Understand module configuration.
- Trace how module arguments are processed.
- Identify dependencies.
- Build a minimal custom module.
- Validate module behavior in an isolated environment.
- Maintain and troubleshoot custom modules.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| Source exploration | Locate module source files |
| Architecture | Understand the `NXCModule` class |
| Module metadata | Identify required attributes |
| Lifecycle | Understand module hooks |
| Configuration | Understand the `options()` method |
| Logging | Use the module context logger |
| Development | Create a minimal educational module |
| Validation | Verify module discovery and behavior |
| Documentation | Record implementation details |

---

## 2. Understanding the Module Architecture

NetExec modules are Python files that implement the module interface expected by NetExec.

The standard repository contains module implementations under:

```text
nxc/
└── modules/
    ├── example_module.py
    ├── ...
```

The module loader is responsible for discovering and initializing modules.

### Simplified Architecture

```text
NetExec CLI
    |
    v
Protocol Selection
    |
    v
Module Selection (-M)
    |
    v
Module Loader
    |
    v
NXCModule Class
    |
    v
Module Initialization
    |
    v
Options Processing
    |
    v
Protocol Connection
    |
    v
Authentication
    |
    v
Module Hooks
    |
    v
Execution Results
```

### Important Components

| Component | Responsibility |
|---|---|
| CLI | Receives user arguments |
| Protocol | Handles protocol-specific communication |
| Module Loader | Discovers and initializes modules |
| `NXCModule` | Defines module behavior |
| `options()` | Processes module configuration |
| `on_login()` | Handles successful authentication |
| `on_admin_login()` | Handles successful administrative authentication |
| `context` | Provides execution context and logging |

The exact lifecycle and available hooks should be checked against the installed NetExec version.

---

## 3. Exploring the NetExec Source Code

Start by locating your NetExec installation.

### 3.1 Identify the Executable

```bash
which nxc
```

Check the installed version:

```bash
nxc --version
```

### 3.2 Locate the Python Package

If NetExec was installed using pipx:

```bash
pipx list
```

Inspect the package environment:

```bash
pipx runpip netexec show netexec
```

The package name or installation layout can differ between installation methods.

### 3.3 Clone the Official Repository

For source-code exploration, clone the official repository:

```bash
git clone https://github.com/Pennyw0rth/NetExec.git
```

Enter the repository:

```bash
cd NetExec
```

Inspect its main directories:

```bash
ls
```

### 3.4 Important Source Directories

```text
NetExec/
├── nxc/
│   ├── modules/
│   ├── protocols/
│   ├── loaders/
│   ├── helpers/
│   ├── connection.py
│   └── context.py
├── tests/
├── pyproject.toml
└── README.md
```

| Path | Purpose |
|---|---|
| `nxc/modules/` | Module implementations |
| `nxc/loaders/` | Module discovery and loading |
| `nxc/protocols/` | Protocol implementations |
| `nxc/helpers/` | Shared helper functions |
| `nxc/connection.py` | Connection and execution flow |
| `nxc/context.py` | Module execution context |
| `tests/` | Project tests and validation resources |

---

## 4. Exploring Existing Modules

Do not start writing a module before understanding the existing implementations.

### 4.1 List Module Files

```bash
find nxc/modules -maxdepth 1 -type f -name "*.py"
```

### 4.2 Inspect the Example Module

```bash
cat nxc/modules/example_module.py
```

If the file is unavailable in your repository version, inspect another simple, informational module.

### 4.3 Inspect Module Metadata

Look for:

- Module name.
- Description.
- Supported protocols.
- Category.
- Constructor behavior.
- Option handling.
- Execution hooks.

### 4.4 Inspect the Loader

```bash
sed -n '1,220p' nxc/loaders/moduleloader.py
```

Pay attention to:

- Module discovery.
- Module metadata validation.
- Module initialization.
- Option parsing.
- Error handling.

### 4.5 Inspect the Connection Lifecycle

```bash
grep -n "call_modules\|load_modules" nxc/connection.py
```

Then inspect the relevant source ranges.

The purpose is to understand when NetExec loads modules and when it invokes their hooks.

---

## 5. The `NXCModule` Class

A module implementation is organized around a class named:

```python
NXCModule
```

The class provides metadata and methods that NetExec uses to discover and execute the module.

### Common Metadata Attributes

| Attribute | Purpose |
|---|---|
| `name` | Module identifier |
| `description` | Short module description |
| `supported_protocols` | Protocols supported by the module |
| `category` | Module classification |

The exact interface should be confirmed against the current repository.

### Example Metadata

```python
class NXCModule:
    name = "example_module"
    description = "Educational example module"
    supported_protocols = ["smb"]
```

This snippet illustrates the metadata concept. It is not a complete implementation.

### Module Filename

A module named:

```text
example_module.py
```

normally uses the corresponding identifier:

```python
name = "example_module"
```

Keep the filename and module identifier consistent.

---

## 6. Understanding Module Hooks

Hooks are methods that NetExec invokes at particular stages of its execution lifecycle.

### 6.1 `options()`

The `options()` method processes module-specific arguments.

Conceptual signature:

```python
def options(self, context, module_options):
    pass
```

It is responsible for interpreting configuration passed through the CLI.

Typical responsibilities:

- Read supplied values.
- Apply appropriate defaults.
- Check required parameters.
- Reject incompatible combinations.
- Store validated module configuration.

A module should not terminate the entire NetExec process when its configuration is invalid.

Current repository guidance recommends reporting the problem through the context logger and returning `False` from `options()`.

### 6.2 `on_login()`

This hook is associated with successful authentication.

Conceptual signature:

```python
def on_login(self, context, connection):
    pass
```

It is commonly appropriate for informational operations that do not require administrative privileges.

### 6.3 `on_admin_login()`

This hook is associated with successful authentication where administrative privileges are available.

Conceptual signature:

```python
def on_admin_login(self, context, connection):
    pass
```

Use this hook only when the module genuinely requires administrative access.

### Hook Comparison

| Hook | Purpose |
|---|---|
| `options()` | Configure module behavior |
| `on_login()` | Execute after successful authentication |
| `on_admin_login()` | Execute after successful administrative authentication |

Do not assume that every module must implement every hook.

---

## 7. Understanding the Module Context

NetExec provides a context object to module methods.

The context allows a module to interact with shared execution resources.

### Common Context Usage

```python
context.log.display("Informational message")
context.log.success("Operation completed")
context.log.fail("Operation failed")
context.log.debug("Debug information")
```

### Logger Methods

| Method | Purpose |
|---|---|
| `display()` | General information |
| `success()` | Successful result |
| `highlight()` | Important finding |
| `fail()` | Failure or missing requirement |
| `debug()` | Diagnostic information |

Use the logger provided by NetExec rather than creating an unrelated logging system for ordinary module output.

### Context Responsibilities

Depending on the version and execution environment, the context can provide access to:

- Database resources.
- Logging.
- Parsed command arguments.
- Shared execution information.

Inspect `nxc/context.py` before relying on a particular context property.

---

## 8. Module Configuration and Option Parsing

Module options are supplied through the CLI:

```bash
nxc <protocol> <target> -M <module_name> -o KEY=value
```

The module loader parses the supplied options and passes them to the module's `options()` method.

### Configuration Flow

```text
CLI
 |
 v
-o KEY=value
 |
 v
Module Loader
 |
 v
Option Dictionary
 |
 v
options(context, module_options)
 |
 v
Validation
 |
 +---- Invalid ---> Return False
 |
 v
Store Configuration
 |
 v
Module Execution
```

### Example Configuration

Suppose an educational module accepts:

```text
LABEL=training
```

The module could process it conceptually as:

```python
label = module_options.get("LABEL", "default")
```

This demonstrates Python dictionary access. The option is specific to the educational example.

### Configuration Best Practices

- Use clear option names.
- Document defaults.
- Validate only what is necessary.
- Avoid accepting unused options.
- Reject incompatible configurations.
- Keep module state inside the class.
- Do not expose sensitive values in logs.

---

## 9. Module Categories

NetExec organizes modules using categories.

The available category definitions should be inspected in the installed source.

For example:

```bash
grep -R "class CATEGORY" -n nxc
```

A module's category helps organize its purpose.

Possible functional areas include:

- Enumeration.
- Discovery.
- Authentication-related assessment.
- Administrative assessment.
- Reporting.

Do not assume that these descriptive areas correspond directly to every category constant in a particular release.

---

## 10. Creating a Minimal Educational Custom Module

This exercise creates a harmless informational module.

It does not execute remote commands, retrieve credentials, modify remote resources, or perform exploitation.

The objective is to understand module discovery, metadata, configuration, and logging.

### 10.1 Create a Development Directory

```bash
mkdir -p ~/netexec-module-lab
cd ~/netexec-module-lab
```

### 10.2 Create the Module File

Create:

```text
example_training.py
```

### 10.3 Educational Module Example

The following example illustrates the core module structure. Confirm compatibility with your checked-out NetExec version before attempting to load it.

```python
class NXCModule:
    name = "example_training"
    description = "Educational module for understanding module structure"
    supported_protocols = ["smb"]

    def options(self, context, module_options):
        self.label = module_options.get("LABEL", "training")

        context.log.display(
            f"Module configuration loaded: {self.label}"
        )

    def on_login(self, context, connection):
        context.log.success(
            f"Educational module executed for {connection.host}"
        )
```

### 10.4 Understand the Code

| Code | Explanation |
|---|---|
| `class NXCModule` | Defines the expected module class |
| `name` | Declares the module identifier |
| `description` | Describes its purpose |
| `supported_protocols` | Declares protocol compatibility |
| `options()` | Processes module configuration |
| `module_options.get()` | Reads an optional value |
| `on_login()` | Runs after successful authentication |
| `context.log.success()` | Reports an informational result |

### Important Compatibility Note

The example is intentionally minimal. Depending on the current NetExec release, the module may also require a category attribute or other interface details.

Inspect the repository's example module and current loader validation before adapting it.

---

## 11. Understanding Custom Module Discovery

NetExec can discover modules from its standard module locations.

The loader implementation should be inspected to confirm the locations used by your installed version.

The current source documentation describes discovery from:

```text
nxc/modules/
~/.nxc/modules/
```

The user configuration directory may be changed through the `NXC_PATH` environment variable.

### Inspect the Configuration Path

```bash
echo "$NXC_PATH"
```

If the variable is unset, NetExec normally uses its default configuration directory.

### Inspect the Module Directory

```bash
ls -la ~/.nxc/modules/
```

If the directory does not exist, do not assume that custom modules have already been installed there.

### Create the Custom Module Directory

```bash
mkdir -p ~/.nxc/modules/
```

### Copy the Educational Module

```bash
cp example_training.py ~/.nxc/modules/
```

Confirm that the file exists:

```bash
ls -l ~/.nxc/modules/example_training.py
```

### Discovery Verification

```bash
nxc smb -L
```

Look for:

```text
example_training
```

If the module is not listed, investigate:

- Module search paths.
- Filename and module identifier.
- Python syntax.
- Required metadata.
- Loader validation.
- NetExec version.

---

## 12. Inspecting a Module's Dependencies

Modules may depend on external Python packages.

### Inspect Imports

```bash
head -n 60 nxc/modules/example_module.py
```

Look for:

```python
import package_name
```

and:

```python
from package_name import component
```

### Dependency Categories

| Dependency | Example |
|---|---|
| Python standard library | `os`, `json` |
| NetExec internal module | `nxc.helpers` |
| Third-party library | External Python package |
| Protocol library | SMB, LDAP, or other protocol package |

### Check Installed Packages

```bash
python -m pip list
```

Check an individual dependency:

```bash
python -m pip show <package_name>
```

### Important Considerations

- A dependency may be installed in a different Python environment.
- The system Python may not be the same interpreter used by pipx.
- An import may succeed in one environment and fail in another.
- Optional dependencies may only be required by specific modules.

For pipx installations, inspect the package environment rather than assuming the system Python contains all dependencies.

---

## 13. Understanding Module Errors

A custom module can fail at several stages.

### Error Categories

| Stage | Possible Problem |
|---|---|
| Discovery | Module file not found |
| Import | Missing dependency |
| Validation | Required metadata missing |
| Initialization | Constructor or initialization error |
| Options | Invalid module configuration |
| Execution | Hook implementation error |
| Protocol interaction | Unsupported connection behavior |

### Troubleshooting Workflow

```text
Module Not Listed?
       |
       v
Check Search Path
       |
       v
Check Filename
       |
       v
Check Module Metadata
       |
       v
Check Import Errors
       |
       v
Check Loader Validation
       |
       v
Inspect Module Options
       |
       v
Review Execution Logs
```

### Diagnostic Commands

```bash
nxc --version
```

```bash
nxc smb -L
```

```bash
nxc smb -M example_training --options
```

```bash
python -m pip list
```

For more detailed diagnostics, consult the installed version's logging and debug options.

---

## 14. Source Code Quality and Development Rules

When exploring or developing NetExec modules, follow the project's current development conventions.

### Important Source Rules

The repository's development guidance includes:

1. Keep module-specific state and helper methods inside the `NXCModule` class.
2. Keep module scope limited to imports and the module class.
3. Handle invalid options through the context logger.
4. Return `False` from `options()` when configuration is invalid.
5. Avoid unnecessary option validation.
6. Use the protocol's normal lookup behavior for user-supplied identifiers where appropriate.
7. Follow the existing module interface.
8. Keep code concise and consistent with the project.

### Example of Configuration Validation

Conceptual pattern:

```python
def options(self, context, module_options):
    required_value = module_options.get("REQUIRED")

    if not required_value:
        context.log.fail("REQUIRED option is missing")
        return False

    self.required_value = required_value
```

This example demonstrates required-value validation. It is not a complete standalone module.

### Development Checklist

```text
[ ] Module name matches filename.
[ ] Required metadata is present.
[ ] Supported protocols are accurate.
[ ] Configuration is documented.
[ ] Required values are checked.
[ ] Invalid configuration returns False.
[ ] Logging follows NetExec conventions.
[ ] Module state remains inside NXCModule.
[ ] Dependencies are documented.
[ ] Side effects are understood.
```

---

## 15. Module Validation and Testing

A module should be validated in an authorized development environment.

The NetExec repository's development guidance recommends verifying module behavior by executing the actual NetExec command rather than relying only on compilation or pytest checks.

For a module that requires authentication, use only a dedicated authorized test target.

### Discovery Check

```bash
nxc smb -L
```

### Option Check

```bash
nxc smb -M example_training --options
```

### Authorized Execution Pattern

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M example_training \
-o LABEL=training
```

This command is appropriate only after the module is installed, its interface is compatible, and the target is explicitly authorized.

### Record Verification Commands

The repository's development guidance requires module verification commands to be recorded in:

```text
tests/e2e_commands.txt
```

Use the repository's prescribed placeholders:

```text
TARGET_HOST
LOGIN_USERNAME
LOGIN_PASSWORD
KERBEROS
```

Never commit real targets or credentials into test command records.

### Validation Record

```text
Module:
NetExec Version:
Protocol:
Discovery Result:
Option Inspection:
Execution Result:
Dependencies:
Errors:
Side Effects:
```

---

## 16. Module Security Review

Before using a custom module, inspect what it actually does.

### Source Review Questions

- Does the module communicate with a remote system?
- Does it read remote files?
- Does it write or modify remote resources?
- Does it execute commands?
- Does it handle authentication material?
- Does it create local files?
- Does it require elevated privileges?
- Does it send information to an external service?
- Does it use dependencies that require additional review?

### Risk Classification

| Risk Level | Description |
|---|---|
| Low | Local informational output |
| Moderate | Read-only remote interaction |
| High | Privileged access or remote modification |
| Critical | Destructive or disruptive operations |

The classification depends on implementation and context, not merely the module name.

### Safe Development Principles

- Review source code before execution.
- Prefer read-only educational modules.
- Use isolated lab environments.
- Avoid real production credentials.
- Keep test targets within the authorized scope.
- Record all modifications.
- Stop execution if unexpected behavior occurs.

---

## 17. Practical Exercises

All exercises must use an isolated environment or explicitly authorized targets.

### Exercise 01 — Locate the Source Directory

**Objective:** Find NetExec's module implementation directory.

```bash
find nxc -maxdepth 2 -type d
```

Record:

```text
Repository Path:
Module Directory:
Protocol Directory:
Loader Directory:
```

### Exercise 02 — Inspect an Existing Module

**Objective:** Understand an existing module's structure.

```bash
cat nxc/modules/example_module.py
```

If unavailable, select another suitable informational module.

Record:

- Module name.
- Description.
- Supported protocols.
- Category.
- Implemented hooks.
- Imported dependencies.

### Exercise 03 — Inspect the Module Loader

**Objective:** Understand module discovery and initialization.

```bash
sed -n '1,220p' nxc/loaders/moduleloader.py
```

Explain:

1. How modules are discovered.
2. How module metadata is inspected.
3. How the module class is initialized.
4. How options are passed to the module.
5. How invalid options are handled.

### Exercise 04 — Inspect the Connection Lifecycle

**Objective:** Understand when module hooks are executed.

```bash
grep -n "call_modules\|load_modules" nxc/connection.py
```

Explain the relationship between:

- Module loading.
- Authentication.
- `on_login()`.
- `on_admin_login()`.

### Exercise 05 — Create the Educational Module

**Objective:** Create the harmless `example_training` module.

Tasks:

1. Create the Python file.
2. Define the `NXCModule` class.
3. Add module metadata.
4. Implement `options()`.
5. Implement `on_login()`.
6. Use the context logger.
7. Review compatibility with the current loader.

### Exercise 06 — Install the Module Locally

**Objective:** Make the educational module discoverable.

```bash
mkdir -p ~/.nxc/modules/
cp example_training.py ~/.nxc/modules/
```

Check:

```bash
nxc smb -L
```

Record whether the module appears.

### Exercise 07 — Inspect Module Options

**Objective:** Verify option handling.

```bash
nxc smb -M example_training --options
```

Compare the output with your implementation.

### Exercise 08 — Review Dependencies

**Objective:** Identify dependencies in an existing module.

Record:

```text
Module:
Standard Library Imports:
Internal NetExec Imports:
Third-Party Imports:
Optional Dependencies:
```

### Exercise 09 — Perform a Security Review

**Objective:** Understand the operational behavior of a selected module.

Inspect the source and classify:

- Local operations.
- Remote read operations.
- Remote write operations.
- Privilege requirements.
- External communication.
- Potential side effects.

### Exercise 10 — Produce a Development Report

Document the module's structure, implementation, discovery behavior, configuration, dependencies, and validation results.

---

## 18. Custom Module Development Report

```markdown
# NetExec Custom Module Report

## Project Information

- Module Name:
- Developer:
- Date:
- NetExec Version:
- Repository Version:

## Module Metadata

- Description:
- Supported Protocols:
- Category:

## Implementation

- File Name:
- Implemented Methods:
- Configuration Options:
- Default Values:

## Dependencies

| Dependency | Type | Required |
|---|---|---|
| | | |

## Module Lifecycle

- Discovery:
- Initialization:
- Options:
- Authentication Hook:
- Execution:

## Validation

- Module Listed:
- Options Inspected:
- Authorized Execution:
- Result:

## Security Review

- Remote Read:
- Remote Write:
- Privilege Requirements:
- External Communication:
- Potential Side Effects:

## Issues

- Issue:
- Root Cause:
- Resolution:

## Conclusion

Summarize the module's purpose, implementation,
compatibility, and validation results.
```

---

## 19. Quick Reference

| Task | Command or Location |
|---|---|
| Clone repository | `git clone https://github.com/Pennyw0rth/NetExec.git` |
| Enter repository | `cd NetExec` |
| Find module files | `find nxc/modules -type f -name "*.py"` |
| Inspect example module | `cat nxc/modules/example_module.py` |
| Inspect module loader | `nxc/loaders/moduleloader.py` |
| Inspect connection flow | `nxc/connection.py` |
| Inspect context | `nxc/context.py` |
| List available modules | `nxc smb -L` |
| Inspect module options | `nxc smb -M <module_name> --options` |
| Inspect NetExec version | `nxc --version` |
| Inspect Python packages | `python -m pip list` |
| Inspect NetExec home path | `echo "$NXC_PATH"` |
| Default user module directory | `~/.nxc/modules/` |
| Verification command records | `tests/e2e_commands.txt` |

---

## 20. Lab Completion Checklist

```text
[ ] Understand NetExec module architecture.
[ ] Locate the module source directory.
[ ] Locate the module loader.
[ ] Inspect the connection lifecycle.
[ ] Understand the NXCModule class.
[ ] Identify module metadata.
[ ] Understand options().
[ ] Understand on_login().
[ ] Understand on_admin_login().
[ ] Understand the context logger.
[ ] Understand module option parsing.
[ ] Inspect module dependencies.
[ ] Create a harmless educational module.
[ ] Understand module discovery.
[ ] Inspect custom module options.
[ ] Review source code quality rules.
[ ] Understand module validation.
[ ] Complete a module security review.
[ ] Create a development report.
```

---

## 21. Knowledge Check

1. What is the purpose of NetExec's module architecture?
2. Where are standard module implementations stored?
3. What is the responsibility of the module loader?
4. What is the expected module class name?
5. What is the purpose of module metadata?
6. What does `supported_protocols` represent?
7. What is the responsibility of `options()`?
8. When is `on_login()` used?
9. When is `on_admin_login()` used?
10. What is the purpose of the module context?
11. Why should module state remain inside the module class?
12. How are CLI module options passed to the module?
13. Why should invalid configuration return `False`?
14. Why should dependencies be inspected?
15. What is the difference between module discovery and module execution?
16. Why might a custom module fail to appear in `nxc -L`?
17. Why should the installed NetExec version be checked?
18. Why is source-code review important?
19. What information belongs in a module development report?
20. Why should module verification commands use placeholders?

---

## 22. References

- [NetExec Official Documentation](https://www.netexec.wiki/)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Module Source Directory](https://github.com/Pennyw0rth/NetExec/tree/main/nxc/modules)
- [NetExec Module Loader](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/loaders/moduleloader.py)
- [NetExec Connection Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py)
- [NetExec Development Guidelines](https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md)

---

**Lab 18 Complete — Custom Module Exploration**

**Part 03 Complete — Protocols and Modules**

**Next Part:** Part 04 — Real-World Assessments

**Next Lab:** `19_Internal_Network_Assessment.md`