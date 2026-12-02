# Final Exam — Section 03: Modules and Enumeration

## NetExec Master Academy

**Exam Section:** 03 — Modules and Enumeration  
**Difficulty:** Intermediate / Advanced  
**Question Count:** 20  
**Recommended Time:** 30 minutes  
**Question Type:** Multiple Choice  
**Points:** 1 point per question

---

## 1. Exam Objectives

This section evaluates the student's understanding of:

- NetExec module architecture.
- Protocol-specific module discovery.
- Module selection and execution.
- Module-specific arguments.
- Built-in protocol options versus modules.
- SMB and LDAP enumeration.
- Authentication and permission requirements.
- Module output interpretation and validation.

---

## 2. Questions

### Question 01 — Module Fundamentals

What is the primary purpose of NetExec modules?

A) Replace the operating system's network stack  
B) Extend protocol-specific functionality with additional operations  
C) Automatically install remote services  
D) Grant administrative privileges to authenticated accounts  

### Question 02 — Module Discovery

Which argument lists modules available for a selected protocol?

A) `-M`  
B) `-u`  
C) `-L`  
D) `-o`  

### Question 03 — Module Selection

Which argument selects a module for execution?

A) `-M`  
B) `-L`  
C) `-d`  
D) `-p`  

### Question 04 — Module Options

What is the purpose of `--options` when inspecting a selected module?

A) Display available target IP addresses  
B) Display the module's supported configuration options  
C) List all domain users  
D) Install missing protocol dependencies  

### Question 05 — Module Execution

Which command follows the general syntax for executing a module against an authorized SMB target?

A) `nxc -M smb <authorized_target>`  
B) `nxc smb <authorized_target> -M <module_name>`  
C) `nxc <module_name> smb -L`  
D) `nxc smb -M -u <module_name>`  

### Question 06 — Module Arguments

What is the general purpose of the `-o` argument during module execution?

A) Specify module-specific key/value options  
B) Select the target operating system  
C) List installed protocols  
D) Set the domain controller address automatically  

### Question 07 — Option Syntax

Which example demonstrates the general module-specific option format?

A) `-M KEY=value`  
B) `-o KEY=value`  
C) `-L KEY=value`  
D) `-u KEY=value`  

### Question 08 — Protocol and Module Relationship

Which statement correctly distinguishes a protocol from a module?

A) A protocol selects an additional operation, while a module identifies the network service  
B) A protocol identifies the service context, while a module selects an additional operation  
C) Both always perform identical functions  
D) Modules automatically select every available protocol  

### Question 09 — Module Compatibility

An analyst finds a module in the SMB module list. What should the analyst assume about its availability for SSH?

A) It is automatically available for SSH  
B) It is guaranteed to behave identically over SSH  
C) Its availability for SSH must be checked separately  
D) SSH automatically inherits all SMB modules  

### Question 10 — Module Troubleshooting

A module reports that an option is unsupported. What is the best next step?

A) Guess additional parameter names  
B) Inspect the installed version's module options and documentation  
C) Disable authentication  
D) Execute the module repeatedly with random values  

---

### Question 11 — SMB Enumeration

Which command lists modules associated with SMB?

A) `nxc smb -L`  
B) `nxc -L smb --install`  
C) `nxc smb --modules-all`  
D) `nxc modules smb`  

### Question 12 — SMB Share Enumeration

What is an important distinction when interpreting SMB share enumeration?

A) A visible share is always writable  
B) Share visibility does not guarantee access to its contents  
C) Every share requires domain administrator credentials  
D) Share enumeration automatically changes permissions  

### Question 13 — SMB Authentication and Modules

An analyst authenticates successfully to SMB but a selected module returns an access-denied result. What is the most appropriate explanation?

A) The module is necessarily corrupted  
B) Authentication succeeded, but the account may lack the permissions required for the operation  
C) The target is automatically compromised  
D) Successful SMB authentication guarantees administrator privileges  

### Question 14 — LDAP Module Discovery

Which command follows the general pattern for listing LDAP modules?

A) `nxc ldap -L`  
B) `nxc -L ldap --install`  
C) `nxc ldap -M -L <module_name>`  
D) `nxc modules --ldap`  

### Question 15 — LDAP Built-in Options

Why should LDAP built-in enumeration options not automatically be classified as LDAP modules?

A) LDAP does not support enumeration  
B) Built-in protocol options and module execution are separate command interfaces  
C) LDAP modules cannot use authentication  
D) Built-in options are always external applications  

### Question 16 — LDAP Enumeration

Which factor can affect the information returned by LDAP enumeration?

A) Bind identity and directory permissions  
B) The color of the analyst's terminal  
C) The number of local desktop applications  
D) The SSH terminal font  

### Question 17 — Directory Search Scope

What does an LDAP search base determine?

A) The starting directory location for a search  
B) The SMB share name  
C) The SQL Server role  
D) The SSH authentication method  

### Question 18 — Enumeration Result Interpretation

An LDAP query returns fewer objects than expected. What should be investigated?

A) Search base, search scope, authentication context, and directory ACLs  
B) Whether RDP uses graphical authentication  
C) Whether an unrelated SSH account has root access  
D) Whether every network share is writable  

### Question 19 — Result Validation

Why should module output be validated before it is included in a security report?

A) Module results are always complete  
B) Results can be affected by permissions, configuration, version differences, and execution errors  
C) Validation automatically grants additional access  
D) Module output does not contain useful evidence  

### Question 20 — Responsible Enumeration

Which workflow best represents responsible module-based enumeration?

A) Execute every available module against every discovered host  
B) Identify the objective, verify authorization, inspect module options, execute within scope, and validate results  
C) Ignore module documentation and rely on random execution  
D) Treat every successful module execution as proof of compromise  

---

## 3. Answer Submission

Record one answer for each question.

| Question | Answer | Question | Answer |
|---:|:---:|---:|:---:|
| 01 | | 11 | |
| 02 | | 12 | |
| 03 | | 13 | |
| 04 | | 14 | |
| 05 | | 15 | |
| 06 | | 16 | |
| 07 | | 17 | |
| 08 | | 18 | |
| 09 | | 19 | |
| 10 | | 20 | |

---

## 4. Scoring

Each correct answer is worth one point.

```text
Section Score = Correct Answers / 20 × 100
```

| Correct Answers | Result |
|---:|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 12–13 | Needs Improvement |
| 0–11 | Review Required |

**Section Passing Requirement:** At least 14 correct answers out of 20.

---

## 5. Review Objectives

After completing this section, the student should be able to:

- Explain the purpose of NetExec modules.
- Distinguish module discovery from module execution.
- Use the general `-L`, `-M`, `--options`, and `-o` command patterns.
- Understand protocol-specific module availability.
- Distinguish LDAP built-in options from modules.
- Explain SMB share visibility and accessibility.
- Interpret LDAP enumeration limitations.
- Validate module results before reporting.

---

## 6. Completion Record

```text
NetExec Master Academy
Final Exam — Section 03: Modules and Enumeration

Student:
Date:

Total Questions: 20
Correct Answers:
Incorrect Answers:
Section Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.
```

**End of Final Exam — Section 03: Modules and Enumeration**