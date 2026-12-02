# 05 - Command Structure

> **NetExec Master Academy — Course 05**

---

## 1. Introduction

NetExec uses a consistent command-line structure across its supported network protocols.

Although individual protocols provide different capabilities, the general command format remains similar.

Understanding this structure makes it easier to:

- Select the correct protocol.
- Specify one or more targets.
- Provide authentication information.
- Configure protocol-specific behavior.
- Select modules.
- Customize module options.
- Control execution and output.

This lesson focuses on understanding and constructing NetExec commands rather than memorizing individual commands.

---

## 2. General Command Syntax

The general NetExec command structure is:

```bash
nxc <protocol> <target(s)> [options]
```

A more detailed conceptual representation is:

```bash
nxc <protocol> <target(s)> \
    -u <username> \
    -p <password> \
    [authentication-options] \
    [protocol-options] \
    [module-options] \
    [output-options]
```

Each component has a different responsibility.

| Component | Description |
|---|---|
| `nxc` | Starts NetExec |
| `<protocol>` | Selects the network protocol |
| `<target(s)>` | Specifies the target system or systems |
| `-u` | Specifies a username |
| `-p` | Specifies a password |
| Authentication options | Configure authentication behavior |
| Protocol options | Configure protocol-specific operations |
| Module options | Load and configure additional functionality |
| Output options | Control output and reporting |

Not every command requires authentication credentials or additional options.

---

## 3. Understanding Command Components

Consider the following command template:

```bash
nxc smb <authorized_target> -u <username> -p '<password>'
```

Let's examine each component.

### 3.1 Executable

```bash
nxc
```

Starts the NetExec application.

### 3.2 Protocol

```bash
smb
```

Selects the SMB protocol implementation.

Other supported protocol names include:

```text
smb
ldap
winrm
mssql
ssh
ftp
rdp
wmi
nfs
vnc
```

The available protocols and their supported features may differ between versions.

### 3.3 Target

```bash
<authorized_target>
```

Identifies the system against which the operation will be performed.

Targets can be specified using several formats:

- Individual IP addresses.
- CIDR network ranges.
- IP ranges.
- Target files.

Target syntax is covered in detail in the next lesson.

### 3.4 Username

```bash
-u <username>
```

Specifies the identity used during authentication.

### 3.5 Password

```bash
-p '<password>'
```

Specifies the password associated with the username.

Quoting is important when passwords contain shell-special characters.

**Security note:** Avoid placing real passwords directly in commands that may be saved in shell history, logs, screenshots, or shared documentation. Use disposable lab credentials for exercises.

---

## 4. Global Options vs Protocol-Specific Options

One of the most important distinctions in NetExec is the difference between general application options and protocol-specific options.

### 4.1 Global Options

Global options control behavior shared by the application or its command-line interface.

They are available independently of a particular protocol, although some options may only be meaningful in certain execution contexts.

Examples of general command-line options can be inspected using:

```bash
nxc --help
```

### 4.2 Protocol-Specific Options

Protocol-specific options control functionality implemented by an individual protocol.

For example:

```bash
nxc smb --help
```

Displays SMB-related options.

```bash
nxc ldap --help
```

Displays LDAP-related options.

```bash
nxc winrm --help
```

Displays WinRM-related options.

### Comparison

| Feature | Global Options | Protocol-Specific Options |
|---|---|---|
| Scope | Application-level | Individual protocol |
| Availability | General CLI | Selected protocol |
| Purpose | General execution behavior | Protocol operations |
| Help command | `nxc --help` | `nxc <protocol> --help` |

**Important:** Do not assume an option available under SMB will also work under LDAP or WinRM.

Always inspect the help output for the selected protocol.

---

## 5. Authentication Options

NetExec supports different authentication mechanisms depending on the selected protocol.

### 5.1 Username and Password

The general credential format is:

```bash
nxc <protocol> <target> -u <username> -p '<password>'
```

For example, using placeholders:

```bash
nxc smb <authorized_target> -u <username> -p '<lab_password>'
```

### 5.2 Domain Specification

The `-d` option specifies a domain in supported authentication contexts.

General format:

```bash
nxc smb <authorized_target> -d <domain> -u <username> -p '<password>'
```

Domain authentication and local account authentication are not interchangeable.

### 5.3 Local Authentication

The `--local-auth` option requests local-account authentication where supported.

Example:

```bash
nxc smb <authorized_target> -u <local_user> -p '<lab_password>' --local-auth
```

### 5.4 NTLM Hash Authentication

The `-H` option is used for hash-based authentication where supported.

General format:

```bash
nxc smb <authorized_target> -u <username> -H <NTLM_HASH>
```

### 5.5 Kerberos Authentication

The `-k` option enables Kerberos authentication in supported protocol contexts.

General format:

```bash
nxc smb <authorized_target> -u <username> -d <domain> -k
```

Kerberos authentication may require additional configuration, such as a valid ticket or access to the appropriate Key Distribution Center.

### Authentication Summary

| Option | Purpose |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-d` | Domain |
| `-H` | NTLM hash |
| `-k` | Kerberos authentication |
| `--local-auth` | Local-account authentication |

The precise authentication options and requirements depend on the selected protocol.

---

## 6. Target and Credential Combinations

NetExec can combine target specifications with authentication information.

For example, the following command uses a single target:

```bash
nxc smb <authorized_target> -u <username> -p '<lab_password>'
```

A target file can also be supplied:

```bash
nxc smb targets.txt -u <username> -p '<lab_password>'
```

### Important Considerations

When working with multiple targets:

- Verify that every target is within the authorized assessment scope.
- Understand how the selected protocol handles authentication.
- Consider account lockout policies.
- Avoid uncontrolled authentication attempts.
- Keep credentials protected.
- Record the scope and purpose of the assessment.

This academy focuses on controlled exercises using systems you own or have explicit permission to assess.

---

## 7. Module Options

Modules extend NetExec functionality.

A module is selected using:

```bash
-M <module_name>
```

### 7.1 List Available Modules

To list modules associated with SMB:

```bash
nxc smb -L
```

### 7.2 Display Module Options

To inspect a module's configuration:

```bash
nxc smb -M <module_name> --options
```

### 7.3 Configure Module Options

Module-specific parameters are supplied through:

```bash
-o KEY=VALUE
```

General structure:

```bash
nxc <protocol> <target> -M <module_name> -o KEY=VALUE
```

A module may require multiple configuration values.

For example, a hypothetical module might accept:

```bash
nxc smb <authorized_target> -M example_module -o MODE=check
```

`example_module` is a placeholder, not a claim that a module with that exact name is installed.

### 7.4 Multiple Modules

NetExec supports specifying multiple modules in a command.

General structure:

```bash
nxc <protocol> <target> \
    -M <module_one> \
    -M <module_two>
```

Whether multiple modules are appropriate depends on their compatibility and execution behavior.

### Module Option Summary

| Option | Purpose |
|---|---|
| `-L` | Lists available modules |
| `-M` | Selects a module |
| `--options` | Displays module options |
| `-o` | Supplies module configuration |

---

## 8. Command Ordering and Shell Syntax

A command is interpreted by both the operating system's shell and NetExec's argument parser.

This means quoting and special characters matter.

### 8.1 Quoting Values

Consider a password containing special characters:

```bash
-p 'Example!Password'
```

Single quotes help prevent the shell from interpreting characters as shell syntax.

### 8.2 Values Containing Spaces

Values containing spaces should generally be quoted.

Example:

```bash
nxc smb <authorized_target> -u '<username with spaces>'
```

Whether a particular value is accepted still depends on the option's expected format.

### 8.3 Arguments Beginning With a Dash

Some credential values may begin with `-`.

The official NetExec documentation describes using the long argument format with an equals sign to avoid argument parsing problems.

Example:

```bash
nxc smb <authorized_target> -u='-example-user' -p='-example-password'
```

### 8.4 Line Continuation

Long commands can be split across multiple lines.

Linux shell example:

```bash
nxc smb <authorized_target> \
    -u <username> \
    -p '<lab_password>'
```

PowerShell example:

```powershell
nxc smb <authorized_target> `
    -u <username> `
    -p '<lab_password>'
```

The line continuation character differs between shells.

---

## 9. Help and Discovery Commands

The help system is one of the most useful features when learning NetExec.

Instead of guessing an option, inspect the installed version.

### General Help

```bash
nxc --help
```

Displays general command information and available protocols.

### Protocol Help

```bash
nxc smb --help
```

Displays SMB options.

### Module Listing

```bash
nxc smb -L
```

Lists SMB modules.

### Module Configuration

```bash
nxc smb -M <module_name> --options
```

Displays configuration options for the selected module.

### Version Information

```bash
nxc --version
```

Displays the installed NetExec version.

### Discovery Workflow

```text
          nxc --help
               |
               v
       Select a Protocol
               |
               v
    nxc <protocol> --help
               |
               v
      Inspect Protocol Options
               |
               v
         nxc <protocol> -L
               |
               v
       Inspect Required Module
               |
               v
     Review Module Configuration
               |
               v
        Build the Command
```

This workflow reduces errors caused by using unsupported or outdated options.

---

## 10. Practical Command Construction

In this section, we will build commands step by step.

All examples use placeholders for authorized lab systems and credentials.

### Exercise 1 — Select a Protocol

Start with the executable:

```bash
nxc
```

Select SMB:

```bash
nxc smb
```

Add an authorized target:

```bash
nxc smb <authorized_target>
```

### Exercise 2 — Add Authentication

Add a username:

```bash
nxc smb <authorized_target> -u <username>
```

Add a password:

```bash
nxc smb <authorized_target> -u <username> -p '<lab_password>'
```

### Exercise 3 — Add a Domain

```bash
nxc smb <authorized_target> \
    -d <domain> \
    -u <username> \
    -p '<lab_password>'
```

### Exercise 4 — Inspect Another Protocol

Switch from SMB to LDAP:

```bash
nxc ldap --help
```

Notice that the general command structure is still recognizable, but the available options are different.

### Exercise 5 — Inspect Modules

```bash
nxc smb -L
```

Choose a module from the displayed list and inspect its options:

```bash
nxc smb -M <module_name> --options
```

Do not execute modules simply because they are available. First understand their behavior and whether they modify the target.

---

## 11. Common Command Construction Mistakes

| Mistake | Explanation | Recommended Approach |
|---|---|---|
| Missing protocol | NetExec cannot determine the intended protocol | Specify the protocol |
| Missing target | The operation has no target specification | Provide an authorized target |
| Incorrect option | The selected protocol may not support it | Inspect protocol help |
| Incorrect quoting | Shell interprets special characters | Quote values appropriately |
| Incorrect domain | Authentication context may be wrong | Verify domain information |
| Incorrect module name | Module cannot be loaded | Inspect available modules |
| Invalid module option | Module does not recognize the supplied value | Inspect module options |
| Outdated syntax | Installed version may differ from documentation | Check `nxc --version` and local help |

### A Particularly Important Mistake

Do not assume that every command follows the same option rules.

For example:

```bash
nxc smb --help
```

and:

```bash
nxc ldap --help
```

may show different capabilities.

The selected protocol determines which operations and parameters are available.

---

## 12. Command Construction Checklist

Before executing a NetExec command, verify the following:

- [ ] Is the target within the authorized scope?
- [ ] Is the correct protocol selected?
- [ ] Is the target format valid?
- [ ] Are authentication details correct?
- [ ] Are domain or local-account settings appropriate?
- [ ] Are protocol-specific options supported?
- [ ] Are module options valid?
- [ ] Does the operation modify the target?
- [ ] Is the expected output understood?
- [ ] Are sensitive credentials protected?

---

## 13. Knowledge Check

Answer these questions before moving to the next lesson.

### Question 1

What is the general NetExec command structure?

### Question 2

Which command displays the general application help?

### Question 3

How can you display SMB-specific options?

### Question 4

What is the difference between `-M` and `-o`?

### Question 5

Which option specifies a domain?

### Question 6

Why should you inspect protocol help before using an unfamiliar option?

### Question 7

What is the purpose of quoting a password containing special shell characters?

---

## 14. Key Takeaways

After completing this lesson, you should understand:

- The general NetExec command structure.
- The purpose of each command component.
- The difference between global and protocol-specific options.
- How authentication parameters are specified.
- How domain and local authentication differ.
- How modules are selected and configured.
- How to use the help system.
- How shell quoting affects command interpretation.
- How to construct commands systematically.
- How to identify and avoid common syntax mistakes.

---

## 15. Next Lesson

Now that we understand the command structure, we can examine how NetExec identifies and processes target systems.

The next lesson covers individual IP addresses, CIDR notation, IP ranges, target files, hostname resolution, and target validation.

**Next:** `06_Target_Specification.md`

---

## References

### Official NetExec Documentation

- [Selecting & Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Documentation Notes

Command-line options can change between NetExec releases. Always use the help output from the installed version as the primary reference for supported syntax.

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>