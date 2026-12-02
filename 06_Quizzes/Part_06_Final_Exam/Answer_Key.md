# NetExec Master Academy — Final Examination Answer Key

## Comprehensive Answer Key and Explanations

**Exam:** Final Examination  
**Total Sections:** 5  
**Total Questions:** 100  
**Points per Question:** 1  
**Maximum Score:** 100

---

## 1. Important Instructions

This document contains the official answer key for the NetExec Master Academy Final Examination.

**Do not consult this document before completing all five examination sections.**

Each question has exactly one correct answer.

The explanations clarify the technical reasoning behind each answer and reinforce important concepts.

---

# Section 01 — Fundamentals

**Source:** `01_Fundamentals.md`  
**Total Questions:** 20  
**Maximum Score:** 20

| Question | Correct Answer |
|---:|:---:|
| 01 | B |
| 02 | C |
| 03 | A |
| 04 | B |
| 05 | B |
| 06 | A |
| 07 | B |
| 08 | B |
| 09 | C |
| 10 | B |
| 11 | A |
| 12 | B |
| 13 | B |
| 14 | A |
| 15 | B |
| 16 | A |
| 17 | A |
| 18 | A |
| 19 | B |
| 20 | B |

### Explanations

**Q01 — B:** NetExec is a network service assessment and enumeration framework. Its purpose includes evaluating services and authentication behavior across supported protocols.

**Q02 — C:** NetExec follows a protocol-oriented command structure. The selected protocol determines which command implementation and options are available.

**Q03 — A:** The basic command structure identifies the protocol, target, and optional arguments. Correct command construction is essential for reliable execution.

**Q04 — B:** Target specification determines which systems are included in an assessment. The analyst must use approved target identifiers and ranges.

**Q05 — B:** Protocol-specific help provides the authoritative option list for the installed NetExec version.

**Q06 — A:** Authentication results indicate whether an identity was accepted under the tested conditions. They do not independently establish administrative privileges.

**Q07 — B:** SMB enumeration can reveal service information and accessible resources, depending on the identity and permissions used.

**Q08 — B:** Network reachability and service availability are different from authentication and authorization. Each must be evaluated separately.

**Q09 — C:** A successful connection does not establish that every resource or operation is accessible.

**Q10 — B:** NetExec supports different protocols with distinct behaviors and capabilities. Protocol-specific knowledge is necessary.

**Q11 — A:** Target ranges should be defined carefully to prevent accidental assessment outside the authorized scope.

**Q12 — B:** A failed authentication attempt is an observed result, not automatic proof of an incorrect password. Other configuration and protocol conditions may affect the outcome.

**Q13 — B:** The installed version determines the available commands, options, and module behavior. Help output should be checked before relying on syntax.

**Q14 — A:** A service banner or response can provide useful information, but it should be interpreted as an observation rather than a complete security assessment.

**Q15 — B:** Enumeration is the process of collecting information about systems, services, identities, and resources.

**Q16 — A:** Authorized assessment requires a defined scope and responsible handling of systems and credentials.

**Q17 — A:** Results should be documented so that observations can be verified and reproduced.

**Q18 — A:** A successful protocol connection does not prove that another protocol is available or accessible.

**Q19 — B:** Accurate interpretation requires separating observed facts from assumptions and conclusions.

**Q20 — B:** A responsible assessment combines authorization, correct command usage, evidence collection, and careful result interpretation.

---

# Section 02 — Protocols and Authentication

**Source:** `02_Protocols_and_Authentication.md`  
**Total Questions:** 20  
**Maximum Score:** 20

| Question | Correct Answer |
|---:|:---:|
| 01 | B |
| 02 | C |
| 03 | A |
| 04 | B |
| 05 | B |
| 06 | A |
| 07 | B |
| 08 | B |
| 09 | C |
| 10 | B |
| 11 | A |
| 12 | B |
| 13 | B |
| 14 | A |
| 15 | B |
| 16 | A |
| 17 | A |
| 18 | A |
| 19 | B |
| 20 | B |

### Explanations

**Q01 — B:** SMB is commonly used for Windows file and resource sharing. NetExec's SMB protocol implementation supports several enumeration and assessment operations.

**Q02 — C:** LDAP is used to access and query directory information. Visibility depends on the directory configuration and the identity performing the query.

**Q03 — A:** WinRM provides Windows remote management functionality. Successful authentication alone does not guarantee that the account is authorized to use it.

**Q04 — B:** MSSQL is Microsoft's relational database management system. Access to the service and permissions inside the database engine must be evaluated separately.

**Q05 — B:** SSH provides secure remote access to systems. Authentication does not automatically grant root privileges.

**Q06 — A:** RDP provides remote graphical session access. Its availability and authorization requirements depend on the target configuration.

**Q07 — B:** Domain authentication and local authentication are distinct identity contexts. The appropriate context must be selected for the assessment.

**Q08 — B:** A successful login confirms authentication under the tested conditions. Authorization determines which resources and operations are permitted.

**Q09 — C:** Protocols can use different authentication mechanisms, configuration settings, and permission models.

**Q10 — B:** SMB access does not automatically imply WinRM access. Service configuration and account authorization must be evaluated independently.

**Q11 — A:** LDAP query results depend on the bind identity, directory permissions, search base, and query scope.

**Q12 — B:** A domain account and a local account are not interchangeable. The selected authentication context affects the result.

**Q13 — B:** SQL Server permissions are determined by server-level and database-level security configuration.

**Q14 — A:** A SQL Server `sysadmin` role membership indicates extensive administrative privileges within that SQL Server instance.

**Q15 — B:** An encryption requirement is a connection-security indicator. It does not independently validate certificate trust, TLS configuration, or encryption at rest.

**Q16 — A:** SSH users receive permissions according to their operating-system account and assigned privileges.

**Q17 — A:** Different protocols expose different services and access paths. Their results should be interpreted independently.

**Q18 — A:** A successful authentication attempt does not prove that the account has access to every resource.

**Q19 — B:** RDP access, SMB access, and other protocol permissions must not be treated as identical.

**Q20 — B:** Protocol-specific help and documentation should be used to verify supported options and behavior for the installed release.

---

# Section 03 — Modules and Enumeration

**Source:** `03_Modules_and_Enumeration.md`  
**Total Questions:** 20  
**Maximum Score:** 20

| Question | Correct Answer |
|---:|:---:|
| 01 | B |
| 02 | C |
| 03 | A |
| 04 | B |
| 05 | B |
| 06 | A |
| 07 | B |
| 08 | B |
| 09 | C |
| 10 | B |
| 11 | A |
| 12 | B |
| 13 | B |
| 14 | A |
| 15 | B |
| 16 | A |
| 17 | A |
| 18 | A |
| 19 | B |
| 20 | B |

### Explanations

**Q01 — B:** NetExec modules extend protocol functionality with additional operations.

**Q02 — C:** The `-L` option lists modules available for the selected protocol.

**Q03 — A:** The `-M` option selects a module for execution. Module availability depends on the selected protocol and installed release.

**Q04 — B:** Module options define additional configuration for the selected module.

**Q05 — B:** Module-specific options should be inspected before execution instead of assuming that every module accepts identical arguments.

**Q06 — A:** The `-o` option supplies module-specific key-value options in the general module execution pattern.

**Q07 — B:** Protocol-specific help and module discovery are important because functionality can vary between releases.

**Q08 — B:** Built-in protocol options and modules are different mechanisms. They should not be confused.

**Q09 — C:** Enumeration results provide observations that require interpretation and, where necessary, additional validation.

**Q10 — B:** Module execution must remain within the authorized target scope and approved operational limits.

**Q11 — A:** Different modules may require different options and produce different output. Their behavior must be reviewed individually.

**Q12 — B:** A module's successful execution does not automatically prove that every returned observation is a security vulnerability.

**Q13 — B:** Output should be preserved and interpreted in the context of the selected protocol, module, and target.

**Q14 — A:** Module discovery helps determine which functionality is available in the current installation.

**Q15 — B:** Not every protocol supports the same modules. Availability must be verified rather than assumed.

**Q16 — A:** A responsible analyst checks module requirements and options before running an operation.

**Q17 — A:** Module-specific output should be correlated with other observations when appropriate.

**Q18 — A:** Version differences can affect module availability, option names, and execution behavior.

**Q19 — B:** Modules are selected through the protocol's supported module interface rather than by assuming a universal command format.

**Q20 — B:** Correct module usage requires understanding the protocol, selected module, options, scope, and expected output.

---

# Section 04 — Real-World Assessment

**Source:** `04_Real_World.md`  
**Total Questions:** 20  
**Maximum Score:** 20

| Question | Correct Answer |
|---:|:---:|
| 01 | B |
| 02 | A |
| 03 | B |
| 04 | B |
| 05 | A |
| 06 | A |
| 07 | B |
| 08 | C |
| 09 | B |
| 10 | A |
| 11 | B |
| 12 | B |
| 13 | A |
| 14 | A |
| 15 | B |
| 16 | A |
| 17 | A |
| 18 | B |
| 19 | A |
| 20 | C |

### Explanations

**Q01 — B:** A professional assessment begins by confirming authorization, approved targets, protocols, testing windows, and operational restrictions.

**Q02 — A:** `nxc smb <authorized_target_range>` follows the general protocol-and-target command pattern.

**Q03 — B:** An SMB connection response establishes reachability under the observed conditions. It does not prove vulnerability or administrative access.

**Q04 — B:** Organizing results by network segment helps identify differences in exposure, configuration, and access conditions.

**Q05 — A:** Users, groups, and computer objects are common subjects of Active Directory LDAP enumeration.

**Q06 — A:** LDAP visibility depends on the bind identity, directory ACLs, search base, and search scope.

**Q07 — B:** Successful SMB authentication does not establish administrative privileges. Actual local and domain permissions must be evaluated.

**Q08 — C:** Local administrator privileges apply to the relevant computer and do not automatically confer domain-wide administrative rights.

**Q09 — B:** Share enumeration can reveal a share's existence without granting access to its contents. Visibility and authorization are separate.

**Q10 — A:** WinRM access depends on service availability, configuration, authentication requirements, and account permissions.

**Q11 — B:** Successful SSH authentication establishes access as the authenticated account. Root privileges require separate authorization.

**Q12 — B:** SMB and SSH are independent services. Their availability depends on the target's configuration and network exposure.

**Q13 — A:** MSSQL authentication must be followed by permission analysis to determine the login's actual database-engine privileges.

**Q14 — A:** Membership in the SQL Server `sysadmin` role indicates extensive administrative privileges within that SQL Server instance. It does not automatically grant Windows domain administrator privileges.

**Q15 — B:** An encryption requirement indicates a connection-level requirement. A complete TLS assessment must also evaluate certificate validation and negotiated security settings.

**Q16 — A:** Multi-protocol assessment provides different perspectives on service exposure, identities, and authorization.

**Q17 — A:** Correlating SMB host observations with LDAP directory information helps connect system-level and directory-level evidence.

**Q18 — B:** Different protocols can apply different authentication and authorization rules. Conflicting results require investigation rather than assumptions.

**Q19 — A:** Professional findings should include evidence, affected targets, observed behavior, impact, limitations, and recommendations.

**Q20 — C:** Multi-protocol findings must be validated and interpreted in context. Neither successful authentication nor service reachability proves unrestricted access or complete compromise.

---

# Section 05 — Automation and Reporting

**Source:** `05_Automation.md`  
**Total Questions:** 20  
**Maximum Score:** 20

| Question | Correct Answer |
|---:|:---:|
| 01 | B |
| 02 | A |
| 03 | A |
| 04 | B |
| 05 | B |
| 06 | A |
| 07 | A |
| 08 | B |
| 09 | B |
| 10 | B |
| 11 | A |
| 12 | A |
| 13 | C |
| 14 | A |
| 15 | A |
| 16 | B |
| 17 | B |
| 18 | A |
| 19 | A |
| 20 | B |

### Explanations

**Q01 — B:** Automation improves consistency and reduces repetitive manual work. It does not eliminate the need for human validation.

**Q02 — A:** Every target must be checked against the approved scope before execution.

**Q03 — A:** The Bash loop reads entries from a file and processes them individually. For more complex target files, careful handling of whitespace and special characters is necessary.

**Q04 — B:** Python's `subprocess` module allows external programs to be executed and their output, errors, and exit codes to be inspected.

**Q05 — B:** Passing arguments as a list with `shell=False` avoids unnecessary shell interpretation and reduces command-injection risk.

**Q06 — A:** Input validation prevents malformed or unauthorized target values from entering the execution workflow.

**Q07 — A:** Controlled concurrency helps reduce unnecessary load on target systems and network infrastructure.

**Q08 — B:** Timeouts prevent individual operations from running indefinitely and allow the workflow to recover or report an execution problem.

**Q09 — B:** A non-zero exit code indicates that the process did not complete with a successful status. The workflow should record and handle the result appropriately.

**Q10 — B:** Standard output and standard error have different purposes. Separating them improves troubleshooting and result processing.

**Q11 — A:** Structured output makes it easier to parse, filter, correlate, and process assessment results.

**Q12 — A:** Useful logs record execution context, timestamps, targets, operations, exit statuses, and relevant errors.

**Q13 — C:** Credentials should be handled through approved secret-management mechanisms and protected from unnecessary exposure.

**Q14 — A:** Recording the tool version and command options makes the assessment easier to reproduce and interpret.

**Q15 — A:** Upgrades can change available options and behavior. Protocol-specific help should be checked when an automation workflow stops working.

**Q16 — B:** When an assessment affects service responsiveness, the analyst should reduce or stop the workload, review limits, and coordinate with system owners.

**Q17 — B:** Bounded retries with appropriate delays prevent endless execution and reduce unnecessary load.

**Q18 — A:** Correlating results using consistent target identifiers improves analysis while preserving protocol-specific context.

**Q19 — A:** Reports should distinguish confirmed observations from interpretations, limitations, and recommendations.

**Q20 — B:** Responsible automation combines validated scope, controlled execution, secure credential handling, error management, and evidence-based reporting.

---

## 7. Complete Answer Summary

The following table provides all 100 correct answers in one place.

| Q | Answer | Q | Answer | Q | Answer | Q | Answer | Q | Answer |
|---:|:---:|---:|:---:|---:|:---:|---:|:---:|---:|:---:|
| 01 | B | 21 | B | 41 | B | 61 | B | 81 | B |
| 02 | C | 22 | C | 42 | C | 62 | A | 82 | A |
| 03 | A | 23 | A | 43 | A | 63 | B | 83 | A |
| 04 | B | 24 | B | 44 | B | 64 | B | 84 | B |
| 05 | B | 25 | B | 45 | B | 65 | A | 85 | B |
| 06 | A | 26 | A | 46 | A | 66 | A | 86 | A |
| 07 | B | 27 | B | 47 | B | 67 | B | 87 | A |
| 08 | B | 28 | B | 48 | B | 68 | C | 88 | B |
| 09 | C | 29 | C | 49 | C | 69 | B | 89 | B |
| 10 | B | 30 | B | 50 | B | 70 | A | 90 | B |
| 11 | A | 31 | A | 51 | A | 71 | B | 91 | A |
| 12 | B | 32 | B | 52 | B | 72 | B | 92 | A |
| 13 | B | 33 | B | 53 | B | 73 | A | 93 | C |
| 14 | A | 34 | A | 54 | A | 74 | A | 94 | A |
| 15 | B | 35 | B | 55 | B | 75 | B | 95 | A |
| 16 | A | 36 | A | 56 | A | 76 | A | 96 | B |
| 17 | A | 37 | A | 57 | A | 77 | A | 97 | B |
| 18 | A | 38 | A | 58 | B | 78 | B | 98 | A |
| 19 | B | 39 | B | 59 | A | 79 | A | 99 | A |
| 20 | B | 40 | B | 60 | C | 80 | C | 100 | B |

---

## 8. Final Score Calculation

Each correct answer contributes one point.

```text
Final Score = Total Correct Answers
```

Because the examination contains 100 questions, the number of correct answers is also the final percentage score.

### Example

```text
Section 01: 16 / 20
Section 02: 15 / 20
Section 03: 17 / 20
Section 04: 14 / 20
Section 05: 18 / 20

Total Correct: 80 / 100
Final Score: 80%

Result: PASS
```

---

## 9. Post-Examination Review

After calculating the final score, review incorrect answers by topic.

| Section | Review Focus |
|---|---|
| Fundamentals | Command structure, targets, scope, basic concepts |
| Protocols | Service behavior, authentication, authorization |
| Modules | Module discovery, options, execution, output |
| Real-World | Assessment methodology, evidence, correlation |
| Automation | Scripting, validation, logging, error handling |

Students should revisit the corresponding lessons and practical labs before repeating an unsuccessful section.

---

## 10. Answer Key Disclaimer

This answer key corresponds to the five examination sections in this academy.

The explanations describe the intended learning objectives and technical reasoning. NetExec behavior, supported options, and module availability can change between releases.

For practical work, always verify the installed version and consult protocol-specific help output.

**End of NetExec Master Academy — Final Examination Answer Key**