# Answer Key — Quiz 03: NetExec Modules

## NetExec Master Academy

**Part:** 03 — NetExec Modules  
**Related Quiz:** `Quiz_03.md`  
**Question Count:** 35  
**Passing Score:** 70%

---

## 1. Answer Summary

| Question | Correct Answer | Topic |
|---:|:---:|---|
| 01 | B | Module Fundamentals |
| 02 | C | Module Discovery |
| 03 | A | Module Selection |
| 04 | B | Module Options |
| 05 | B | Module Execution |
| 06 | A | SMB Module Listing |
| 07 | A | Module Configuration |
| 08 | B | Module Arguments |
| 09 | B | Option Passing |
| 10 | B | Configuration Inspection |
| 11 | B | Protocol vs. Module |
| 12 | A | Authentication Context |
| 13 | B | Permission Handling |
| 14 | B | Unsupported Options |
| 15 | C | Compatibility |
| 16 | A | SMB Modules |
| 17 | A | LDAP Module Listing |
| 18 | A | LDAP Built-in Options |
| 19 | B | WinRM Module Discovery |
| 20 | B | MSSQL Module Support |
| 21 | A | Key/Value Arguments |
| 22 | A | Troubleshooting |
| 23 | B | Output Interpretation |
| 24 | B | Unsupported Operations |
| 25 | A | Result Validation |
| 26 | B | Module Discovery Workflow |
| 27 | B | Parameter Documentation |
| 28 | A | Practical Execution |
| 29 | B | Protocol Compatibility |
| 30 | A | Permission Differences |
| 31 | B | Version Compatibility |
| 32 | B | Privilege Requirements |
| 33 | B | Operational Safety |
| 34 | B | Reporting |
| 35 | B | Responsible Usage |

---

## 2. Detailed Explanations

### Section 1 — Module Fundamentals

**Question 1 — B**

NetExec modules extend the functionality available through protocol-specific operations.

They allow analysts to perform additional tasks without treating every operation as a separate protocol implementation.

**Question 2 — C**

The `-L` argument lists modules available for the selected protocol.

Example:

```bash
nxc smb -L
```

Module availability may vary between NetExec releases.

**Question 3 — A**

The `-M` argument selects a module for execution.

Example:

```bash
nxc smb <authorized_target> -M <module_name>
```

**Question 4 — B**

The `--options` argument displays the configuration options supported by the selected module.

Example:

```bash
nxc smb -M <module_name> --options
```

**Question 5 — B**

The general module execution pattern places the protocol and target before the module selection:

```bash
nxc smb <authorized_target> -M <module_name>
```

---

### Section 2 — Module Discovery and Configuration

**Question 6 — A**

Use the protocol-specific module listing command:

```bash
nxc smb -L
```

This helps identify the modules available for SMB in the installed release.

**Question 7 — A**

The module's options can be inspected before execution:

```bash
nxc smb -M <module_name> --options
```

This helps identify required parameters and their expected configuration.

**Question 8 — B**

The `-o` argument passes module-specific key/value options.

It is distinct from global protocol arguments such as target and authentication parameters.

**Question 9 — B**

The general syntax is:

```bash
nxc smb <authorized_target> -M <module_name> -o KEY=value
```

The actual key and accepted value must be obtained from the selected module's documentation or options output.

**Question 10 — B**

Inspecting module options helps prevent incorrect parameter usage and clarifies the module's configuration requirements.

It also helps the analyst understand what the module is intended to do before execution.

---

### Section 3 — Module Execution and Authentication

**Question 11 — B**

Protocol selection and module selection serve different purposes:

- Protocol identifies the service context.
- Module selects the additional operation.

For example:

```bash
nxc smb <authorized_target> -M <module_name>
```

**Question 12 — A**

Credentials establish the authentication context used during the connection or operation.

The permissions associated with the authenticated identity still determine which actions are permitted.

**Question 13 — B**

Authentication and authorization are separate concepts.

A successful SMB login does not guarantee that the account has permission to perform every module operation.

**Question 14 — B**

Unsupported options should be investigated through module documentation and installed-version help.

Guessing parameter names can lead to incorrect execution or misleading results.

**Question 15 — C**

Module availability and compatibility depend on the protocol and installed NetExec release.

A module should never be assumed to work across every protocol.

---

### Section 4 — Protocol-Specific Module Concepts

**Question 16 — A**

SMB modules operate within the SMB protocol context.

Their behavior depends on the selected module, target service, permissions, and configuration.

**Question 17 — A**

The protocol-specific module listing command for LDAP follows this pattern:

```bash
nxc ldap -L
```

**Question 18 — A**

LDAP built-in enumeration options and LDAP modules are different interfaces.

An option exposed directly by `nxc ldap --help` should not automatically be classified as a module selected through `-M`.

**Question 19 — B**

The correct first step is to inspect the installed WinRM protocol's module list and help:

```bash
nxc winrm -L
nxc winrm --help
```

This avoids assuming that functionality available under another protocol is also available under WinRM.

**Question 20 — B**

MSSQL module support must be verified against the installed release.

An analyst should inspect the protocol-specific module list and help rather than assuming that SMB modules are compatible with MSSQL.

---

### Section 5 — Module Arguments and Result Interpretation

**Question 21 — A**

The general key/value format is:

```bash
-o KEY=value
```

The accepted key and value depend on the selected module.

**Question 22 — A**

An empty or limited result can have several explanations:

- Missing required module options.
- Insufficient permissions.
- Unsupported target functionality.
- Service configuration restrictions.
- Incorrect target scope.
- Version-specific behavior.

The analyst should investigate these factors before drawing conclusions.

**Question 23 — B**

Authentication output and module output represent different stages of an operation.

Authentication output describes the connection or identity result. Module output describes the result of the selected operation.

**Question 24 — B**

An unsupported-operation result indicates that the requested operation could not be performed under the current conditions.

It does not prove that the target is vulnerable or compromised.

**Question 25 — A**

Module output must be interpreted in context.

Permissions, service configuration, version differences, and execution errors can affect the completeness and accuracy of the results.

---

### Section 6 — Practical Scenarios

**Question 26 — B**

A reliable discovery workflow is:

1. Identify the protocol.
2. List available modules.
3. Select an appropriate module.
4. Inspect its options.
5. Confirm authorization and permissions.
6. Execute within the approved scope.
7. Validate and document the results.

**Question 27 — B**

Module documentation and options output should be used to identify accepted parameter values.

Values should not be guessed from unrelated modules.

**Question 28 — A**

The command specifies:

- SMB as the protocol.
- An authorized target.
- Authentication credentials.
- A selected module.

It does not install the module or create a new account.

**Question 29 — B**

Module availability is protocol-specific.

A module listed for SMB should not be assumed to be available for SSH.

**Question 30 — A**

Different accounts can have different permissions and visibility.

Consequently, the same module may return different results when executed with different authentication contexts.

**Question 31 — B**

NetExec functionality can change between releases.

When an older tutorial references an unavailable module, verify:

```bash
nxc --version
nxc smb --help
nxc smb -L
```

Use the corresponding protocol-specific commands for other protocols.

**Question 32 — B**

If a module requires administrative privileges, a standard account may receive an access-denied result or limited information.

NetExec does not automatically grant the account additional privileges.

---

### Section 7 — Safe Module Usage and Reporting

**Question 33 — B**

Before executing a module in a production environment, an analyst should:

- Confirm authorization.
- Understand the module's purpose.
- Inspect its options.
- Check required permissions.
- Evaluate potential operational impact.
- Stay within the approved target scope.

**Question 34 — B**

A reproducible assessment record should include the protocol, target scope, NetExec version, module name, relevant options, authentication context, and observed result.

Sensitive credentials should not be stored in assessment reports.

**Question 35 — B**

Responsible module usage requires selecting operations based on the assessment objective, authorization, permissions, and potential impact.

A successful module execution is not automatically proof of compromise.

---

## 3. Scoring Guide

| Score | Correct Answers | Result |
|---|---:|---|
| 90–100% | 32–35 | Excellent |
| 80–89% | 28–31 | Very Good |
| 70–79% | 25–27 | Passed |
| 60–69% | 21–24 | Needs Improvement |
| Below 60% | 0–20 | Review Required |

**Passing requirement:** At least 25 correct answers out of 35.

---

## 4. Recommended Review by Topic

| Topic | Questions | Review Focus |
|---|---|---|
| Module Fundamentals | 1–5 | Module purpose and command structure |
| Discovery and Configuration | 6–10 | Listing modules and inspecting options |
| Execution and Authentication | 11–15 | Authentication, authorization, compatibility |
| Protocol-Specific Concepts | 16–20 | SMB, LDAP, WinRM, MSSQL |
| Arguments and Results | 21–25 | Key/value options and output interpretation |
| Practical Scenarios | 26–32 | Troubleshooting and execution workflow |
| Safe Usage and Reporting | 33–35 | Authorization, impact, documentation |

---

## 5. Student Result Record

```text
NetExec Master Academy
Quiz 03 — NetExec Modules

Student:
Date:

Total Questions: 35
Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Instructor Notes:
```

---

## 6. Completion Criteria

The student successfully completes Quiz 03 when:

- At least 70% of questions are answered correctly.
- The distinction between protocols and modules is understood.
- Module discovery and option inspection are understood.
- Module-specific arguments can be interpreted.
- Authentication and authorization are distinguished.
- Protocol-specific module availability is verified rather than assumed.
- Module results can be evaluated and documented responsibly.

**End of Answer Key — Quiz 03: NetExec Modules**