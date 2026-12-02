# 17. LDAP Modules

## 1. Overview

NetExec provides LDAP-specific modules that extend its built-in Active Directory enumeration capabilities.

While the LDAP protocol implementation provides standard operations such as authentication, directory searches, and domain information gathering, LDAP modules provide additional functionality for specialized tasks.

LDAP modules can help security professionals:

- Collect Active Directory information.
- Inspect domain configuration.
- Identify exposed directory information.
- Review specific account and computer attributes.
- Collect data for authorized security assessments.
- Integrate LDAP enumeration results with other security tools.

This lesson explains how LDAP modules work, how to discover and execute them, and how to interpret their results in an authorized lab environment.

> **Lab restriction:** All commands in this lesson are intended for systems you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the purpose of LDAP modules.
- Distinguish built-in LDAP functionality from LDAP modules.
- List available LDAP modules.
- Inspect module-specific options.
- Execute an LDAP module against an authorized target.
- Understand how module options are supplied.
- Explain the relationship between NetExec and BloodHound.
- Recognize LDAP permission and connectivity requirements.
- Troubleshoot common LDAP module problems.

---

## 3. LDAP Modules: Core Concepts

### 3.1 What Is an LDAP Module?

An LDAP module is an extension that performs a specialized operation through NetExec's LDAP protocol implementation.

Instead of manually performing every directory query, an operator can use a module that handles a specific task.

For example, a module might:

- Retrieve LAPS-related information.
- Collect directory attributes.
- Inspect specific Active Directory configurations.
- Gather information required by an assessment workflow.

The exact functionality depends on the module.

### 3.2 Built-in LDAP Features vs. LDAP Modules

It is important to understand that not every LDAP operation is a module.

| Component | Purpose |
|---|---|
| Built-in LDAP functionality | Standard authentication, directory queries, and enumeration |
| LDAP modules | Specialized operations built on top of LDAP functionality |
| BloodHound integration | Collection of Active Directory relationship data for graph analysis |
| External LDAP tools | Independent tools that communicate with LDAP servers |

For example, NetExec's built-in LDAP query functionality can perform directory searches without requiring a separate module.

A module is useful when a specialized workflow has already been implemented.

### 3.3 How LDAP Modules Work

A simplified execution flow looks like this:

```text
             NetExec CLI
                 |
                 v
          LDAP Protocol
                 |
                 v
        LDAP Authentication
                 |
                 v
          Module Selection
                 |
                 v
          Module Execution
                 |
                 v
        Active Directory
                 |
                 v
          Result Processing
                 |
                 v
            CLI Output
```

The module operates through the LDAP protocol implementation and uses the authenticated connection and available permissions.

A successful LDAP connection does not automatically mean that every module operation will succeed. Directory permissions and module-specific requirements still apply.

---

## 4. Discovering LDAP Modules

### 4.1 List Available LDAP Modules

Use the following command:

```bash
nxc ldap -L
```

This displays the LDAP modules available in your installed NetExec environment.

The available list may differ between NetExec versions.

### 4.2 Understand the Module List

When reviewing the module list, pay attention to:

- Module name.
- Module description.
- Required permissions.
- Whether additional configuration is necessary.
- Whether the module is suitable for your assessment objective.

Do not assume that every available module is appropriate for every environment.

### 4.3 Inspect Module Options

Before executing a module, inspect its supported options:

```bash
nxc ldap -M <module_name> --options
```

Replace `<module_name>` with a module name returned by your installed version.

This is important because different modules may require different parameters.

---

## 5. Executing LDAP Modules

### 5.1 Basic Module Execution

The general command structure is:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_name>
```

Command components:

| Argument | Description |
|---|---|
| `ldap` | Selects the LDAP protocol |
| `<authorized_target>` | Authorized domain controller or LDAP server |
| `-u` | Specifies the username |
| `-p` | Specifies the password |
| `-M` | Selects the module |

The selected module executes using the LDAP connection established by NetExec.

### 5.2 Supplying Module Options

Some modules require additional configuration.

Use `-o` to provide module-specific options:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_name> \
-o KEY=value
```

The option names and accepted values depend on the selected module.

Always inspect the module's options first.

### 5.3 Multiple Modules

NetExec supports specifying multiple modules using separate `-M` arguments.

General structure:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_one> \
-M <module_two>
```

Only combine modules when their purposes and requirements are understood.

For repeatable assessments, executing and recording modules individually can make troubleshooting and result attribution easier.

---

## 6. Understanding LDAP Module Examples

### 6.1 LAPS-Related Enumeration

LAPS is a Microsoft technology used to manage local administrator passwords on domain-joined computers.

NetExec includes an LDAP module named `laps`.

Its source is available in the official NetExec repository:

```text
nxc/modules/laps.py
```

The module is an example of how specialized LDAP functionality can be implemented.

Important concepts:

- LAPS-related information is stored in Active Directory.
- Reading protected attributes requires appropriate directory permissions.
- The presence of a LAPS attribute does not mean every authenticated user can read it.
- Access to password-related information must be treated as highly sensitive.

For this lesson, focus on understanding the module's purpose and permission requirements rather than attempting to retrieve sensitive credentials.

### 6.2 BloodHound Data Collection

BloodHound is used to analyze relationships within Active Directory environments.

It represents directory information as a graph, helping security professionals understand relationships between:

- Users.
- Groups.
- Computers.
- Sessions.
- Domain permissions.
- Other Active Directory objects.

NetExec provides BloodHound collection functionality through its LDAP protocol implementation.

An important distinction:

**BloodHound collection is not simply another ordinary LDAP module.**

NetExec exposes BloodHound collection through its built-in LDAP functionality and associated collection options.

The collection process can generate data files that can subsequently be imported into a compatible BloodHound environment.

The exact supported collection methods and BloodHound compatibility depend on the installed NetExec version and configuration.

### 6.3 Built-in LDAP Queries

NetExec also supports direct LDAP queries.

For example:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
--query "(objectClass=user)" \
"sAMAccountName"
```

This example illustrates the difference between a direct LDAP query and a module:

- `--query` performs a directory search.
- `-M` selects a specialized module.

The query filter determines which directory objects are requested, while the attribute list determines which values are returned.

---

## 7. LDAP Permissions and Security Considerations

LDAP modules depend on the permissions of the authenticated account and the security configuration of the directory.

### 7.1 Authentication Does Not Equal Authorization

A successful LDAP login proves that the server accepted the authentication attempt.

It does not prove that the account can:

- Read every directory attribute.
- Access protected LAPS information.
- Modify directory objects.
- Read confidential attributes.
- Perform administrative operations.

Always distinguish authentication from authorization.

### 7.2 Anonymous and Authenticated Access

Some LDAP servers permit limited anonymous directory access.

Others require authenticated binds.

Even when anonymous access is available, the accessible directory information may be restricted.

For controlled assessments, use a designated lab account with explicitly defined permissions.

### 7.3 LDAP and LDAPS

LDAP commonly uses TCP port `389`.

LDAPS commonly uses TCP port `636`.

| Protocol | Common Port | Description |
|---|---:|---|
| LDAP | 389 | LDAP communication |
| LDAPS | 636 | LDAP over TLS |

NetExec's LDAP implementation distinguishes LDAP and LDAPS connections based on the selected connection port.

TLS certificate configuration and trust are important when using LDAPS.

### 7.4 LDAP Signing and Channel Binding

LDAP signing and channel binding are security mechanisms that help protect authentication and communication.

Misconfigured clients or servers may encounter authentication failures when these protections are required.

When troubleshooting, consider:

- Whether LDAP signing is enforced.
- Whether channel binding is required.
- Whether the client supports the server's security requirements.
- Whether the correct LDAP or LDAPS endpoint is being used.

Do not weaken domain security settings merely to make an assessment tool work.

---

## 8. Understanding Module Output

Module output should be interpreted in context.

A result may indicate:

- Successful connection.
- Successful module initialization.
- Successful directory search.
- Permission denied.
- Missing module options.
- Unsupported operation.
- Incomplete collection.

These outcomes are not interchangeable.

For example:

```text
[+] LDAP connection established
[*] Executing module
[-] Insufficient access rights
```

This hypothetical output indicates that authentication succeeded but the requested operation was not authorized.

When reviewing results, record:

1. Target server.
2. Module name.
3. NetExec version.
4. Authenticated account.
5. Module options.
6. Execution status.
7. Relevant errors.

Avoid storing sensitive directory data or credentials in unsecured reports.

---

## 9. Troubleshooting LDAP Modules

### 9.1 Module Not Found

**Possible causes:**

- Incorrect module name.
- Module not included in the installed version.
- Different module availability between releases.

**Recommended checks:**

```bash
nxc ldap -L
```

Use the exact module name returned by the installed environment.

### 9.2 Invalid Module Options

**Possible causes:**

- Incorrect option name.
- Missing required value.
- Unsupported option for the selected module.

**Recommended check:**

```bash
nxc ldap -M <module_name> --options
```

### 9.3 Insufficient Access Rights

**Possible causes:**

- Account lacks permission to read the requested attribute.
- The directory object has restricted access.
- The operation requires elevated privileges.

**Recommended approach:**

Review the account's authorized directory permissions. Do not assume that a successful bind grants administrative access.

### 9.4 LDAP Connection Failure

**Possible causes:**

- Incorrect target address.
- LDAP service unavailable.
- Firewall restrictions.
- DNS resolution problems.
- Incorrect port or TLS configuration.

**Recommended checks:**

- Verify the target address.
- Confirm network connectivity.
- Confirm the LDAP service is available.
- Review the selected LDAP or LDAPS endpoint.
- Check the NetExec error output.

### 9.5 BloodHound Collection Failure

**Possible causes:**

- Incompatible BloodHound package.
- Incorrect NetExec configuration.
- DNS resolution problems.
- LDAP security requirements.
- Missing dependencies.

Check the installed NetExec version and the corresponding official documentation before changing dependencies.

---

## 10. Practical Exercises

All exercises must be performed in an authorized lab.

### Exercise 1: Discover LDAP Modules

Run:

```bash
nxc ldap -L
```

Tasks:

1. Record the available module names.
2. Identify three modules.
3. Read their descriptions.
4. Explain what each module is designed to do.

### Exercise 2: Inspect Module Options

Choose a non-destructive module from your installed module list.

Run:

```bash
nxc ldap -M <module_name> --options
```

Tasks:

1. Record its available options.
2. Identify any required parameters.
3. Explain what each option controls.
4. Determine whether the module requires additional permissions.

### Exercise 3: Perform an Authorized LDAP Module Run

Use a designated lab account and a module approved for your environment.

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <approved_module>
```

Tasks:

1. Record the connection result.
2. Record the module execution status.
3. Identify any permission errors.
4. Explain the difference between connection success and module success.

### Exercise 4: Compare Queries and Modules

Compare these two approaches:

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
--query "(objectClass=user)" \
"sAMAccountName"
```

```bash
nxc ldap <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_name>
```

Tasks:

1. Explain how the two commands differ.
2. Identify when a direct LDAP query is appropriate.
3. Identify when a module is more suitable.

### Exercise 5: Research BloodHound Integration

Using the official NetExec documentation:

1. Find the LDAP BloodHound collection documentation.
2. Identify the collection methods supported by your installed version.
3. Explain what type of data BloodHound analyzes.
4. Explain why BloodHound collection is distinct from an ordinary LDAP module.

---

## 11. Knowledge Check

**Question 1:** Which command lists LDAP modules?

A. `nxc smb -L`  
B. `nxc ldap -L`  
C. `nxc ldap --list-users`  
D. `nxc ldap -M`

**Question 2:** Which argument selects a module?

A. `-u`  
B. `-p`  
C. `-M`  
D. `-o`

**Question 3:** What does `--options` help you inspect?

A. Network interfaces  
B. Module-specific options  
C. Operating system information  
D. Firewall rules

**Question 4:** Does successful LDAP authentication guarantee permission to read every directory attribute?

A. Yes  
B. No

**Question 5:** What is the primary purpose of BloodHound?

A. Password storage  
B. Network packet capture  
C. Active Directory relationship analysis  
D. File compression

**Question 6:** Which port is commonly associated with LDAPS?

A. 21  
B. 80  
C. 389  
D. 636

**Question 7:** What is the difference between `--query` and `-M`?

A. They are identical  
B. `--query` performs a directory search; `-M` selects a module  
C. `-M` selects a target  
D. `--query` authenticates users

---

## 12. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | D |
| 7 | B |

---

## 13. Key Takeaways

- LDAP modules extend NetExec's built-in LDAP functionality.
- `nxc ldap -L` lists available LDAP modules.
- `nxc ldap -M <module_name> --options` displays module-specific options.
- `-M` selects a module.
- `-o` supplies module-specific configuration.
- Multiple modules can be selected with multiple `-M` arguments.
- Authentication success does not guarantee directory authorization.
- LAPS-related information requires appropriate permissions.
- BloodHound collection is integrated into NetExec's LDAP functionality but is not simply an ordinary LDAP module.
- LDAP and LDAPS have different transport security characteristics.
- Module availability and behavior can change between NetExec releases.

---

## 14. Next Lesson

**Lesson 18 — WinRM Modules**

In the next lesson, we will explore:

- WinRM module architecture.
- Discovering available WinRM modules.
- Inspecting module options.
- Executing authorized WinRM modules.
- Understanding remote management permissions.
- Interpreting module output.
- Troubleshooting WinRM module execution.

---

## 15. References

1. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec Official Wiki — LDAP Protocol  
   https://www.netexec.wiki/ldap-protocol

3. NetExec GitHub Repository — LDAP Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

4. NetExec GitHub Repository — LAPS Module  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/laps.py

5. Microsoft Learn — Active Directory Domain Services  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/

6. RFC 4511 — Lightweight Directory Access Protocol (LDAP): The Protocol  
   https://www.rfc-editor.org/rfc/rfc4511

---

**NetExec Master Academy**  
*Understand the protocol. Master the tool. Practice responsibly.*