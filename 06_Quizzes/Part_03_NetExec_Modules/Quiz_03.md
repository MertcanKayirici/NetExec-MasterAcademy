# Quiz 03 — NetExec Modules

## NetExec Master Academy

**Part:** 03 — NetExec Modules  
**Difficulty:** Intermediate  
**Question Count:** 35  
**Recommended Time:** 45 minutes  
**Passing Score:** 70%

---

## Instructions

1. Read each question carefully.
2. Select exactly one answer for each question.
3. Each question has four possible answers.
4. Each correct answer is worth one point.
5. Incorrect answers do not reduce your score.
6. The answer key is provided separately.

**Passing Requirement:** At least 25 correct answers out of 35.

> **Important:** NetExec module availability and options can vary between releases. Verify the installed version and protocol-specific help before executing commands.

---

# Section 1 — Module Fundamentals

### Question 01

What is the primary purpose of NetExec modules?

A) Replace all protocol implementations  
B) Extend protocol-specific functionality with additional operations  
C) Automatically install services on remote systems  
D) Configure network interfaces  

### Question 02

Which option lists modules available for a selected protocol?

A) `--modules`  
B) `-M`  
C) `-L`  
D) `--list-targets`  

### Question 03

Which option selects a module for execution?

A) `-M`  
B) `-L`  
C) `-u`  
D) `-d`  

### Question 04

What is the purpose of the `--options` argument when used with a module?

A) Display all network interfaces  
B) Display the module's supported configuration options  
C) Install the selected module  
D) Export all credentials  

### Question 05

Which command follows the general pattern for executing a module against an authorized SMB target?

A) `nxc -M smb <authorized_target>`  
B) `nxc smb <authorized_target> -M <module_name>`  
C) `nxc <module_name> smb -L`  
D) `nxc smb -u <module_name> <authorized_target>`  

---

# Section 2 — Module Discovery and Configuration

### Question 06

An analyst wants to inspect the modules available for SMB. Which command is appropriate?

A) `nxc smb -L`  
B) `nxc -L smb`  
C) `nxc smb --install`  
D) `nxc modules smb`  

### Question 07

An analyst wants to inspect the options supported by a specific module. Which command pattern is appropriate?

A) `nxc smb -M <module_name> --options`  
B) `nxc smb --options <authorized_target>`  
C) `nxc --module-options smb`  
D) `nxc smb -L --options <authorized_target>`  

### Question 08

What does the `-o` argument generally provide during module execution?

A) A target IP address  
B) Module-specific key/value options  
C) A protocol selector  
D) A list of installed Python packages  

### Question 09

Which example correctly demonstrates passing a module-specific option?

A) `nxc smb -o <module_name> <authorized_target>`  
B) `nxc smb <authorized_target> -M <module_name> -o KEY=value`  
C) `nxc -o smb <authorized_target> -M`  
D) `nxc smb -M -o KEY=value`  

### Question 10

Why should an analyst inspect module options before execution?

A) To guarantee that the target is vulnerable  
B) To determine required and optional module parameters  
C) To bypass authentication requirements  
D) To automatically grant administrative permissions  

---

# Section 3 — Module Execution and Authentication

### Question 11

Which statement about protocol selection and module selection is correct?

A) They are interchangeable arguments  
B) The protocol identifies the service context, while the module selects an additional operation  
C) The module always determines the target IP address  
D) Protocol selection is unnecessary when modules are used  

### Question 12

What is the purpose of supplying credentials when executing an authenticated module?

A) To establish the authentication context used by the operation  
B) To automatically create a new domain account  
C) To change the target's operating system  
D) To disable access controls  

### Question 13

An analyst successfully authenticates to SMB but receives an access-denied result from a module. What is the most reasonable interpretation?

A) NetExec is necessarily broken  
B) Authentication succeeded, but the account may lack the permissions required by the module  
C) The target is automatically compromised  
D) SMB authentication always grants administrator privileges  

### Question 14

What should an analyst do if a module returns an error indicating an unsupported option?

A) Guess additional option names until one works  
B) Inspect the module's documented options and installed-version help  
C) Disable all target security controls  
D) Assume the module has no configuration requirements  

### Question 15

Which statement about module execution is most accurate?

A) Every module works with every protocol  
B) Modules are necessarily available on all NetExec installations  
C) Module compatibility and behavior depend on the selected protocol and installed release  
D) Module execution never requires authentication  

---

# Section 4 — Protocol-Specific Module Concepts

### Question 16

An analyst is assessing an SMB environment. Which statement best describes SMB module usage?

A) SMB modules operate in the context of the SMB protocol  
B) SMB modules automatically become LDAP modules  
C) SMB modules can only inspect Linux systems  
D) SMB modules do not use authentication context  

### Question 17

Which command pattern is appropriate for listing modules associated with LDAP?

A) `nxc ldap -L`  
B) `nxc -L ldap --install`  
C) `nxc ldap -M -L <module_name>`  
D) `nxc modules --ldap`  

### Question 18

Why should LDAP built-in enumeration options not automatically be described as LDAP modules?

A) Built-in options and module execution are different interfaces with different command semantics  
B) LDAP does not support enumeration  
C) LDAP modules cannot use credentials  
D) Built-in options are always third-party extensions  

### Question 19

An analyst wants to investigate module availability for WinRM. What is the best first step?

A) Assume every SMB module also works with WinRM  
B) Inspect `nxc winrm -L` and the installed protocol help  
C) Run all modules against every target  
D) Modify the NetExec source code immediately  

### Question 20

Which statement about MSSQL module support is correct?

A) All SMB modules are automatically compatible with MSSQL  
B) MSSQL module availability should be verified using the installed protocol's module list and help  
C) MSSQL does not have protocol-specific behavior  
D) MSSQL modules always execute with SQL Server administrator privileges  

---

# Section 5 — Module Arguments and Result Interpretation

### Question 21

A module requires a parameter named `KEY`. Which example demonstrates the general option-passing format?

A) `-o KEY=value`  
B) `-M KEY=value`  
C) `-L KEY=value`  
D) `-u KEY=value`  

### Question 22

A module executes successfully but returns no useful results. What should the analyst investigate first?

A) Whether the module's required options, permissions, and target conditions are satisfied  
B) Whether the target should be attacked with unrelated tools  
C) Whether the entire network should be rescanned continuously  
D) Whether all security controls can be disabled  

### Question 23

Why is it important to distinguish module output from authentication output?

A) They always contain identical information  
B) Authentication output establishes connection or identity results, while module output reports the selected operation's findings  
C) Module output is always more reliable than authentication output  
D) Authentication output is irrelevant to module execution  

### Question 24

A module reports that an operation is unsupported by the target service. What is the best conclusion?

A) The target must be vulnerable  
B) The requested operation may not be supported under the current service configuration or environment  
C) Authentication was necessarily successful  
D) The module should be executed repeatedly until it works  

### Question 25

Why should module results be validated before including them in an assessment report?

A) Module output can be affected by permissions, configuration, version differences, and execution errors  
B) All module results are automatically verified by an external authority  
C) NetExec modules always return complete information  
D) Validation is only necessary for failed authentication attempts  

---

# Section 6 — Practical Scenarios

### Question 26

An analyst wants to discover which modules are available for a protocol before selecting one. Which workflow is most appropriate?

A) Select a random module and execute it immediately  
B) List available modules, inspect the selected module's options, then plan an authorized execution  
C) Run every module without reviewing its requirements  
D) Modify the target configuration before inspecting the module list  

### Question 27

A module requires a custom parameter. The analyst knows the parameter name but does not know its accepted values. What should the analyst do?

A) Guess a value based on another unrelated module  
B) Inspect the module's options and documentation  
C) Omit all parameters and assume defaults are safe  
D) Replace the protocol selector with the parameter name  

### Question 28

An analyst uses the following command:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -M <module_name>
```

What does this command specify?

A) An SMB target, authentication credentials, and a selected module  
B) An LDAP target and a database name  
C) A module installation procedure  
D) A command to create a new Windows user  

### Question 29

A module is listed for SMB but not for SSH. What should the analyst conclude?

A) The module is guaranteed to work with SSH anyway  
B) The module's availability is protocol-specific and should not be assumed for SSH  
C) SSH automatically inherits all SMB modules  
D) The SSH service must be disabled  

### Question 30

An analyst sees different results when running the same module with two different accounts. What is the most likely explanation?

A) The accounts may have different permissions or directory visibility  
B) NetExec randomly changes module behavior for each account  
C) The target operating system must have changed  
D) Modules cannot be executed with different accounts  

### Question 31

An installed NetExec release does not recognize a module name found in an older tutorial. What is the best response?

A) Assume the installation is corrupted  
B) Check the installed version, available modules, and current module documentation  
C) Repeatedly execute the same command with different passwords  
D) Replace the protocol with an unrelated one  

### Question 32

A module requires administrative privileges, but the supplied account is a standard user. What should the analyst expect?

A) The module will always elevate the account automatically  
B) The operation may fail or return limited results because the account lacks required permissions  
C) The account will automatically become a local administrator  
D) The protocol will be changed automatically  

---

# Section 7 — Safe Module Usage and Reporting

### Question 33

What is the best practice before running a module in a production assessment?

A) Execute it without reviewing its behavior  
B) Confirm authorization, understand its purpose, inspect its options, and assess potential impact  
C) Run it against unrelated network ranges  
D) Disable logging to avoid generating evidence  

### Question 34

An analyst is documenting a module execution. Which information is most useful for reproducibility?

A) Only the module's name  
B) Protocol, target scope, NetExec version, module name, relevant options, authentication context, and observed result  
C) Only the analyst's operating system  
D) Only the command execution time  

### Question 35

Which statement best represents responsible module usage?

A) Execute every available module against every discovered host  
B) Select modules based on the assessment objective, authorization scope, permissions, and potential operational impact  
C) Ignore module documentation if a command appears to work  
D) Treat every successful module execution as proof of compromise  

---

## Answer Submission

Record your selected answers before checking the separate answer key.

| Question | Your Answer | Question | Your Answer |
|---:|:---:|---:|:---:|
| 01 | | 19 | |
| 02 | | 20 | |
| 03 | | 21 | |
| 04 | | 22 | |
| 05 | | 23 | |
| 06 | | 24 | |
| 07 | | 25 | |
| 08 | | 26 | |
| 09 | | 27 | |
| 10 | | 28 | |
| 11 | | 29 | |
| 12 | | 30 | |
| 13 | | 31 | |
| 14 | | 32 | |
| 15 | | 33 | |
| 16 | | 34 | |
| 17 | | 35 | |
| 18 | | | |

---

## Score Calculation

```text
Final Score = (Correct Answers / 35) × 100
```

**Passing score:** 70%  
**Minimum correct answers:** 25

### Performance Levels

| Score | Performance |
|---|---|
| 90–100% | Excellent |
| 80–89% | Very Good |
| 70–79% | Passed |
| 60–69% | Needs Improvement |
| Below 60% | Review Required |

---

## Recommended Review

After completing the quiz, review the following areas according to your results:

- **Questions 1–5:** Module fundamentals and command structure.
- **Questions 6–10:** Module discovery and configuration.
- **Questions 11–15:** Authentication and execution behavior.
- **Questions 16–20:** Protocol-specific module concepts.
- **Questions 21–25:** Arguments and result interpretation.
- **Questions 26–32:** Practical module scenarios.
- **Questions 33–35:** Operational safety and reporting.

---

## Completion Record

```text
NetExec Master Academy
Quiz 03 — NetExec Modules

Student:
Date:

Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics to Review:
1.
2.
3.

Notes:
```

**End of Quiz 03 — NetExec Modules**