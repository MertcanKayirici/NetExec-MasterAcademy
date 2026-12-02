# Final Exam — Section 04: Real-World Assessment

## NetExec Master Academy

**Exam Section:** 04 — Real-World Assessment  
**Difficulty:** Intermediate / Advanced  
**Question Count:** 20  
**Recommended Time:** 35 minutes  
**Question Type:** Multiple Choice  
**Points:** 1 point per question

---

## 1. Exam Objectives

This section evaluates the student's ability to interpret realistic assessment scenarios involving:

- Internal network assessment.
- Active Directory enumeration.
- Windows domain environments.
- Linux and SSH services.
- Database server assessment.
- Multi-protocol enumeration.
- Evidence correlation.
- Assessment reporting and operational safety.

---

## 2. Questions

### Question 01 — Assessment Scope

An organization authorizes an internal assessment of a specific network range. What should the analyst do first?

A) Scan all networks reachable from the workstation  
B) Confirm the approved targets, protocols, testing window, and restrictions  
C) Execute every available NetExec module  
D) Begin authentication testing against all discovered systems  

### Question 02 — Internal Network Enumeration

An analyst wants to identify SMB services within an approved target range. Which command follows the correct general pattern?

A) `nxc smb <authorized_target_range>`  
B) `nxc <authorized_target_range> smb --install`  
C) `nxc -M smb <authorized_target_range>`  
D) `nxc --protocol <authorized_target_range>`  

### Question 03 — Service Reachability

A host responds to an SMB connection attempt. Which conclusion is justified?

A) The host is vulnerable to remote code execution  
B) The tested SMB service was reachable under the observed conditions  
C) The analyst has administrative privileges  
D) Every share on the host is accessible  

### Question 04 — Network Segmentation

An approved target range contains systems from several network segments. Why should results be organized by segment?

A) To make authentication unnecessary  
B) To identify differences in service exposure and access conditions  
C) To guarantee that every host uses the same configuration  
D) To automatically identify domain administrators  

### Question 05 — Active Directory Enumeration

An analyst is examining an Active Directory environment. Which information may be useful during permitted LDAP enumeration?

A) User, group, and computer objects  
B) Only local Linux package versions  
C) Only SQL Server database tables  
D) Only graphical desktop settings  

### Question 06 — LDAP Enumeration Limitations

An authenticated LDAP query returns fewer objects than expected. What should the analyst investigate?

A) Bind identity, directory ACLs, search base, and search scope  
B) Whether SMB shares are writable  
C) Whether the target supports SSH  
D) Whether the analyst's workstation has a graphical interface  

### Question 07 — Windows Domain Assessment

An account authenticates successfully to SMB on a domain-joined computer. What should be checked before describing the account as privileged?

A) Whether the computer has an active network connection  
B) The account's actual local and domain permissions  
C) Whether the account name contains the word administrator  
D) Whether LDAP is enabled  

### Question 08 — Domain and Local Privileges

An account is a local administrator on one Windows computer. Which statement is correct?

A) It is automatically a domain administrator  
B) It has administrative permissions on every domain computer  
C) Local administrative access does not automatically grant domain-wide administrative privileges  
D) It can automatically modify every Active Directory object  

### Question 09 — SMB Share Assessment

A share is listed during enumeration, but a read attempt is denied. What is the most appropriate interpretation?

A) The share is definitely empty  
B) The share is visible, but the tested identity lacks the required access  
C) The target has been compromised  
D) The share must be writable by another account  

### Question 10 — Windows Remote Management

An account can authenticate through SMB but cannot access WinRM. What should the analyst investigate?

A) WinRM availability, configuration, authentication requirements, and account permissions  
B) Whether SMB authentication should automatically enable WinRM  
C) Whether the account must be deleted  
D) Whether the system should be rebooted immediately  

### Question 11 — Linux and SSH Assessment

An approved Linux host accepts an SSH login for a standard user. What should the analyst conclude?

A) The user has root privileges  
B) SSH authentication succeeded, but the user's permissions must be evaluated separately  
C) The host has no security weaknesses  
D) Every filesystem path is accessible  

### Question 12 — SSH Service Differences

SSH is unavailable on a host where SMB is reachable. What is the best explanation?

A) All services on a host must be available together  
B) Service availability and configuration can differ independently  
C) SMB automatically replaces SSH  
D) The host cannot run Linux or Windows  

### Question 13 — Database Server Assessment

An analyst successfully authenticates to an MSSQL service. What should be examined before reporting administrative access?

A) Whether the login has the required SQL Server role membership and permissions  
B) Whether the server responds to ping  
C) Whether the host has SMB shares  
D) Whether the database server uses SSH  

### Question 14 — SQL Server Privileges

A login is confirmed as a member of the SQL Server `sysadmin` role. What does this indicate?

A) It has extensive SQL Server administrative privileges  
B) It is necessarily a Windows domain administrator  
C) It has root access to every Linux host  
D) It can access every network share  

### Question 15 — Encryption Assessment

An MSSQL assessment reports that encryption is required for connections. What is the correct interpretation?

A) Every database file is encrypted at rest  
B) The connection requirement is indicated, but a complete TLS assessment still requires further validation  
C) The server necessarily uses a valid trusted certificate  
D) The SQL Server login has administrator privileges  

### Question 16 — Multi-Protocol Assessment

An analyst assesses one host through SMB, LDAP, and WinRM. Why is this useful?

A) Each protocol can provide a different perspective on service exposure, identity, and access  
B) Every protocol returns identical information  
C) One successful protocol proves all other services are secure  
D) Multi-protocol assessment eliminates the need for evidence collection  

### Question 17 — Correlating Findings

SMB enumeration identifies a domain-joined computer, while LDAP enumeration provides information about its directory object. What is the main benefit of correlating these observations?

A) It helps connect host-level observations with directory information  
B) It automatically grants access to the computer  
C) It proves that the computer is vulnerable  
D) It eliminates the need to verify the results  

### Question 18 — Conflicting Results

Two protocols produce different authentication results for the same account. What should the analyst do?

A) Assume one result is false  
B) Investigate protocol-specific configuration, permissions, and authentication requirements  
C) Automatically classify the account as privileged  
D) Ignore the unsuccessful result  

### Question 19 — Assessment Reporting

Which information should be included in a professional assessment finding?

A) Evidence, affected target, observed behavior, impact, limitations, and recommendations  
B) Only the command used  
C) Only the analyst's opinion  
D) Only successful authentication messages  

### Question 20 — Final Assessment Interpretation

A multi-protocol assessment identifies reachable services, successful authentication on some protocols, and restricted access on others. Which conclusion is most appropriate?

A) The environment is completely compromised  
B) The environment is completely secure  
C) The findings must be interpreted in context, correlated, validated, and reported with limitations  
D) Successful authentication proves unrestricted access throughout the network  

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

- Define an assessment scope before execution.
- Interpret internal network service discovery results.
- Understand Active Directory enumeration limitations.
- Distinguish local administrative privileges from domain-wide privileges.
- Evaluate SMB share accessibility.
- Explain differences between SMB and WinRM access.
- Interpret SSH authentication and authorization separately.
- Evaluate MSSQL role membership and encryption indicators.
- Correlate findings from multiple protocols.
- Produce evidence-based assessment reports.

---

## 6. Completion Record

```text
NetExec Master Academy
Final Exam — Section 04: Real-World Assessment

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

Assessment Notes:
```

**End of Final Exam — Section 04: Real-World Assessment**