# Final Exam — Section 01: Fundamentals

## NetExec Master Academy

**Exam Section:** 01 — Fundamentals  
**Difficulty:** Beginner / Intermediate  
**Question Count:** 20  
**Recommended Time:** 25 minutes  
**Question Type:** Multiple Choice  
**Points:** 1 point per question

---

## 1. Exam Objectives

This section evaluates the student's understanding of:

- NetExec fundamentals and architecture.
- Supported protocol concepts.
- Target specification.
- Basic command structure.
- Authentication and authorization.
- Service availability and connection results.
- Responsible enumeration practices.

---

## 2. Questions

### Question 01 — NetExec Fundamentals

What is the primary purpose of NetExec?

A) Automatically repair Windows systems  
B) Perform network service assessment and enumeration using supported protocols  
C) Replace all network security monitoring systems  
D) Manage operating system updates  

### Question 02 — Command Structure

Which command correctly selects the SMB protocol and specifies a target?

A) `nxc <authorized_target> smb`  
B) `nxc smb <authorized_target>`  
C) `nxc -M <authorized_target> smb`  
D) `nxc --target smb`  

### Question 03 — Protocol Selection

Which protocol is commonly associated with Windows file sharing?

A) SSH  
B) LDAP  
C) SMB  
D) RDP  

### Question 04 — Protocol Purpose

Which protocol is commonly used to access directory information in Active Directory environments?

A) LDAP  
B) SSH  
C) RDP  
D) FTP  

### Question 05 — Target Specification

What does a CIDR suffix such as `/24` represent?

A) The number of available protocols  
B) The number of network prefix bits  
C) The number of authenticated users  
D) The number of open services  

### Question 06 — Network Scope

An analyst receives authorization to assess a specific subnet. What should the analyst do before execution?

A) Add neighboring networks to the target list  
B) Confirm that all selected targets are within the approved scope  
C) Run all available modules against the entire network  
D) Ignore the scope if the services respond  

### Question 07 — Authentication

Which argument is commonly used to provide a username?

A) `-u`  
B) `-M`  
C) `-L`  
D) `-o`  

### Question 08 — Authentication

Which argument is commonly used to provide a password?

A) `-d`  
B) `-p`  
C) `-L`  
D) `-M`  

### Question 09 — Domain Context

What is the general purpose of the `-d` argument in protocols that support it?

A) Specify a domain context  
B) Select a database table  
C) List available modules  
D) Change the destination port automatically  

### Question 10 — Authentication vs. Authorization

What is the difference between authentication and authorization?

A) Authentication identifies or verifies an identity; authorization determines permitted actions  
B) Authentication grants administrator privileges automatically  
C) Authorization verifies network connectivity only  
D) Both terms always mean the same thing  

### Question 11 — Service Availability

An SMB connection attempt succeeds. What does this establish?

A) Every SMB share is accessible  
B) The tested SMB connection was successful  
C) The account is a domain administrator  
D) The host has no security weaknesses  

### Question 12 — Permission Interpretation

A share is visible during enumeration, but access is denied. What is the best interpretation?

A) The share does not exist  
B) Visibility does not guarantee permission to access the share  
C) The account automatically has write access  
D) The target is necessarily compromised  

### Question 13 — Protocol Differences

An account authenticates successfully through SMB but fails through WinRM. What should the analyst consider?

A) All protocols must use identical access rules  
B) WinRM may have different service configuration and permission requirements  
C) SMB authentication automatically enables WinRM  
D) The account must be a domain administrator  

### Question 14 — NetExec Help

Which command should be used to inspect general SMB command options?

A) `nxc smb --help`  
B) `nxc smb --install`  
C) `nxc --remove smb`  
D) `nxc smb --reset`  

### Question 15 — Version Compatibility

Why should the installed NetExec version be checked before following a tutorial?

A) All releases have identical features  
B) Options, modules, and behavior may differ between releases  
C) Version information determines the target IP address  
D) Older tutorials always describe unsupported functionality  

### Question 16 — Authentication Results

A credential check succeeds. What should be investigated next?

A) Whether the account has the permissions required for the assessment objective  
B) Whether the account should automatically become an administrator  
C) Whether all other protocols can be ignored  
D) Whether the target should be removed from the report  

### Question 17 — Enumeration

What is the main purpose of enumeration?

A) Collect information exposed by accessible services  
B) Automatically modify every discovered system  
C) Guarantee that vulnerabilities exist  
D) Replace authorization checks  

### Question 18 — Evidence Collection

Why should an analyst preserve command output?

A) To provide traceable evidence for review and reporting  
B) To automatically correct errors  
C) To guarantee successful authentication  
D) To remove the need for assessment notes  

### Question 19 — Operational Safety

Which practice is most appropriate during an authorized assessment?

A) Execute every available command without review  
B) Respect approved scope, service limits, and operational constraints  
C) Disable monitoring before enumeration  
D) Expand the target range whenever a host responds  

### Question 20 — Fundamental Assessment Principle

Which statement best describes a reliable NetExec assessment?

A) Every successful connection proves a vulnerability  
B) Authentication success means unrestricted access  
C) Results must be interpreted in context, validated, and documented  
D) More executed commands always produce a better assessment  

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

- Explain the purpose of NetExec.
- Recognize common protocol selectors.
- Understand basic target specification.
- Distinguish authentication from authorization.
- Interpret basic service and access results.
- Identify why version-specific help matters.
- Explain the importance of scope and evidence.

---

## 6. Completion Record

```text
NetExec Master Academy
Final Exam — Section 01: Fundamentals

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

**End of Final Exam — Section 01: Fundamentals**