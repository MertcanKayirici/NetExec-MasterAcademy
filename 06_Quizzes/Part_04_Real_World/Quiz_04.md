# Quiz 04 — Real-World NetExec Assessment

## NetExec Master Academy

**Part:** 04 — Real World  
**Difficulty:** Intermediate / Advanced  
**Question Count:** 35  
**Recommended Time:** 50 minutes  
**Passing Score:** 70%

---

## Instructions

1. Read each scenario carefully.
2. Select exactly one answer for each question.
3. Each question has four possible answers.
4. Each correct answer is worth one point.
5. Incorrect answers do not reduce your score.
6. The answer key is provided separately.

**Passing Requirement:** At least 25 correct answers out of 35.

> **Assessment Scope:** All scenarios assume an explicitly authorized environment. Use only approved targets, accounts, and testing windows.

---

# Section 1 — Internal Network Assessment

### Question 01

An analyst receives an approved internal network range for an assessment. What should be the first priority?

A) Execute every available NetExec module  
B) Confirm the authorized scope and identify the services that are permitted to be assessed  
C) Attempt administrative authentication against every host  
D) Modify network configurations before enumeration  

### Question 02

An analyst wants to assess SMB services across an approved target range. Which command follows the general NetExec pattern?

A) `nxc smb <authorized_target_range>`  
B) `nxc <authorized_target_range> smb --install`  
C) `nxc -M smb <authorized_target_range>`  
D) `nxc smb --domain <authorized_target_range>`  

### Question 03

A host responds to an SMB connection attempt. What can the analyst reasonably conclude?

A) The host is fully compromised  
B) The host has an accessible SMB service under the tested conditions  
C) The analyst has administrator privileges  
D) All network shares are readable  

### Question 04

Why should an analyst record unsuccessful connections during an internal assessment?

A) They prove that the target is secure  
B) They provide evidence about reachability, service availability, and assessment limitations  
C) They automatically identify vulnerabilities  
D) They replace the need for successful enumeration  

### Question 05

An assessment includes multiple network segments. What is the best approach to target organization?

A) Combine all addresses without documenting their origin  
B) Separate targets by approved scope or segment and maintain clear records  
C) Ignore network boundaries  
D) Run the same commands indefinitely  

---

# Section 2 — Active Directory Enumeration

### Question 06

What is the primary purpose of Active Directory enumeration?

A) Discover and understand directory objects and relationships  
B) Automatically reset all domain passwords  
C) Disable domain authentication  
D) Replace the domain controller  

### Question 07

An analyst wants to understand domain users and groups. Which protocol is particularly relevant?

A) RDP  
B) LDAP  
C) SSH  
D) FTP  

### Question 08

Why is the authentication context important during LDAP enumeration?

A) It determines the target's physical location  
B) Directory permissions can affect which objects and attributes are visible  
C) It automatically changes the search base  
D) It disables LDAP access controls  

### Question 09

An LDAP query returns fewer objects than expected. What should the analyst investigate?

A) Search scope, bind identity, directory ACLs, and query parameters  
B) Whether the target has a graphical desktop  
C) Whether SMB shares are writable  
D) Whether the analyst can access SSH  

### Question 10

Which statement about domain group enumeration is correct?

A) Group membership can help explain access relationships and privilege assignments  
B) Every domain group automatically has administrative privileges  
C) Group membership is unrelated to authorization  
D) LDAP cannot expose group information  

---

# Section 3 — Windows Domain Assessment

### Question 11

An analyst successfully authenticates to SMB using a domain account. What does this establish?

A) The account is a domain administrator  
B) The credentials were accepted for the tested SMB authentication context  
C) The account can execute every remote command  
D) The account has unrestricted access to all domain computers  

### Question 12

Why should local administrative privileges and domain administrative privileges be distinguished?

A) They are always equivalent  
B) They apply to different security scopes and privilege contexts  
C) Local administrators cannot access Windows systems  
D) Domain administrators cannot access local resources  

### Question 13

A domain account can access a shared folder on one computer but not another. What is the most reasonable explanation?

A) Share and filesystem permissions may differ between the systems  
B) Domain accounts always have identical access everywhere  
C) The second computer must be compromised  
D) SMB does not support per-resource permissions  

### Question 14

What is the purpose of correlating SMB and LDAP findings during a domain assessment?

A) To identify relationships between host information and directory objects  
B) To guarantee that every account is privileged  
C) To replace all authentication checks  
D) To disable directory security  

### Question 15

An analyst discovers that an account can authenticate but cannot access a sensitive administrative resource. What should be documented?

A) Only the successful authentication  
B) Both the authentication result and the resource access restriction  
C) That the account is a domain administrator  
D) That the resource does not exist  

---

# Section 4 — Linux and SSH Assessment

### Question 16

Which protocol is commonly used for secure remote command-line access to Linux systems?

A) SMB  
B) SSH  
C) RDP  
D) LDAP  

### Question 17

An analyst successfully authenticates to SSH with a standard account. What can be concluded?

A) The account has root privileges  
B) The SSH service accepted the tested authentication  
C) The host has no security weaknesses  
D) The account can access every system file  

### Question 18

Why is checking account privileges important after SSH authentication?

A) Authentication alone does not establish the account's authorization level  
B) SSH always grants root access  
C) Linux systems do not use file permissions  
D) NetExec automatically changes account privileges  

### Question 19

An SSH connection fails while SMB succeeds on the same host. What is the best interpretation?

A) Both services must have identical configurations  
B) SSH may be unavailable, restricted, or configured with different authentication requirements  
C) The SMB result must be false  
D) The host is necessarily compromised  

### Question 20

What should be included when documenting SSH assessment findings?

A) Only the username  
B) Target, service result, authentication context, observed permissions, and limitations  
C) Only the operating system name  
D) Only the connection timestamp  

---

# Section 5 — Database Server Assessment

### Question 21

An analyst identifies an MSSQL service on an approved target. What should be assessed first?

A) Whether the service is reachable and what authentication context is available  
B) Whether all databases can be deleted  
C) Whether the server can be shut down  
D) Whether every account has sysadmin privileges  

### Question 22

An account successfully authenticates to MSSQL. What does this prove?

A) The account belongs to the SQL Server `sysadmin` role  
B) The tested authentication was accepted  
C) The account can modify every database  
D) The server is vulnerable  

### Question 23

Why is SQL Server role membership important?

A) It helps determine the permissions available to a database login  
B) It determines the host's IP address  
C) It replaces database access controls  
D) It automatically enables encrypted connections  

### Question 24

What does the `EncryptionReq` indication generally describe in NetExec MSSQL output?

A) Whether the server requires encryption for connections  
B) Whether the SQL Server account is a domain administrator  
C) Whether every database is encrypted at rest  
D) Whether the SQL Server is vulnerable  

### Question 25

An analyst can connect to MSSQL but cannot access a particular database. What is the most appropriate interpretation?

A) Connection success does not guarantee access to every database  
B) The database must be empty  
C) The server has no access controls  
D) The account automatically has sysadmin privileges  

---

# Section 6 — Multi-Protocol Assessment

### Question 26

An analyst finds that SMB authentication succeeds, but WinRM authentication or access fails. What should be investigated?

A) WinRM service availability, configuration, authentication requirements, and account permissions  
B) Whether SMB should be removed  
C) Whether the target has no operating system  
D) Whether all protocols share identical permissions  

### Question 27

Why is multi-protocol enumeration valuable?

A) It provides different perspectives on services, identities, and access boundaries  
B) It guarantees administrative access  
C) It removes the need for authorization  
D) It automatically discovers every vulnerability  

### Question 28

An analyst receives different access results from SMB, SSH, and RDP for the same identity. What should be considered?

A) Each protocol may have distinct service configuration and authorization requirements  
B) The results must be identical  
C) The identity must be invalid  
D) All services use the same permission model  

### Question 29

Which approach best supports reliable multi-protocol reporting?

A) Merge every result into one unstructured text file  
B) Record results separately by target, protocol, authentication context, and observed permissions  
C) Report only successful connections  
D) Ignore conflicting observations  

### Question 30

A target is reachable over SMB and MSSQL but not SSH. What should the analyst conclude?

A) The target is completely secure  
B) The tested services have different reachability or availability conditions  
C) The host has no network services  
D) SMB and MSSQL must use the same authentication system  

---

# Section 7 — Full Assessment and Reporting

### Question 31

What is the most appropriate starting point for a full network assessment using NetExec?

A) Run all protocols and modules against every discovered address  
B) Define scope, identify assessment objectives, and plan protocol-specific checks  
C) Attempt to obtain administrative access immediately  
D) Disable target logging  

### Question 32

Why should findings be correlated before drawing conclusions?

A) Individual observations may be incomplete or misleading without context  
B) Correlation automatically proves compromise  
C) Correlation eliminates the need for evidence  
D) Each protocol always provides identical results  

### Question 33

An analyst finds an account with successful authentication on several hosts. What additional information is important?

A) The account's permissions and accessible resources on each host  
B) Only the number of successful connections  
C) The color of the host's desktop  
D) Whether the account name is short  

### Question 34

Which information is essential in a professional assessment report?

A) Scope, methodology, evidence, findings, limitations, and recommendations  
B) Only the commands executed  
C) Only successful authentication messages  
D) Only the number of scanned hosts  

### Question 35

What is the most important principle when performing a real-world NetExec assessment?

A) Maximize the number of executed commands  
B) Keep all activity authorized, scoped, evidence-based, and proportionate to the assessment objective  
C) Treat every successful connection as a vulnerability  
D) Execute every available module regardless of impact  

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

**Passing Score:** 70%  
**Minimum Correct Answers:** 25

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

- **Questions 1–5:** Internal network assessment and scope management.
- **Questions 6–10:** Active Directory and LDAP enumeration.
- **Questions 11–15:** Windows domain access and permissions.
- **Questions 16–20:** Linux and SSH assessment.
- **Questions 21–25:** MSSQL authentication and authorization.
- **Questions 26–30:** Multi-protocol analysis.
- **Questions 31–35:** Full assessment methodology and reporting.

---

## Completion Record

```text
NetExec Master Academy
Quiz 04 — Real-World NetExec Assessment

Student:
Date:

Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Assessment Notes:
```

**End of Quiz 04 — Real-World NetExec Assessment**