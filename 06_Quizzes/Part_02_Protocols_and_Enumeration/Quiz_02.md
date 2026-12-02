# Quiz 02 — Protocols and Enumeration

## NetExec Master Academy

**Part:** 02 — Protocols and Enumeration  
**Difficulty:** Beginner to Intermediate  
**Question Count:** 35  
**Question Type:** Multiple Choice  
**Recommended Time:** 45–55 minutes  
**Passing Score:** 70%

---

## Instructions

- Select the single best answer for each question.
- Each question has four possible answers.
- Only one answer is correct.
- Each correct answer is worth one point.
- No negative marking is applied.
- Complete the quiz before consulting the answer key.

All practical scenarios assume an explicitly authorized laboratory environment.

---

# Section 1 — Protocol Fundamentals

### Question 1

What is the primary purpose of protocol-specific enumeration in NetExec?

A. To modify the target operating system  
B. To collect information exposed by accessible network services  
C. To automatically exploit every discovered service  
D. To replace network infrastructure  

### Question 2

Which protocol is commonly associated with Windows file sharing and remote administration?

A. SMB  
B. SMTP  
C. FTP  
D. DNS  

### Question 3

Which protocol is primarily used for directory services and Active Directory information?

A. SSH  
B. RDP  
C. LDAP  
D. HTTP  

### Question 4

Which protocol provides remote command-line access commonly used on Linux systems?

A. SMB  
B. SSH  
C. LDAP  
D. RDP  

### Question 5

Which protocol is designed to provide remote graphical desktop access to Windows systems?

A. MSSQL  
B. LDAP  
C. RDP  
D. DNS  

### Question 6

Which protocol is associated with Microsoft SQL Server database services?

A. MSSQL  
B. SMB  
C. WinRM  
D. SSH  

---

# Section 2 — SMB Enumeration

### Question 7

What is the primary purpose of SMB enumeration?

A. To inspect accessible SMB service information and resources  
B. To configure DNS records  
C. To create SQL databases  
D. To establish an SSH tunnel  

### Question 8

Which NetExec command selects the SMB protocol?

A. `nxc smb <authorized_target>`  
B. `nxc windows <authorized_target>`  
C. `nxc file <authorized_target>`  
D. `nxc tcp <authorized_target>`  

### Question 9

What information may be exposed through SMB enumeration?

A. Host information, domain information, and SMB configuration details  
B. Only the target's physical location  
C. Only installed web browser extensions  
D. Only database transaction history  

### Question 10

What is the purpose of share enumeration?

A. To identify available SMB shares and their accessibility  
B. To enumerate DNS zones  
C. To list Linux kernel modules  
D. To modify SQL Server roles  

### Question 11

Why is share accessibility important during an assessment?

A. It helps determine which resources an account can access  
B. It automatically proves administrative privileges  
C. It confirms that all files are publicly accessible  
D. It disables Windows authentication  

### Question 12

An SMB share is visible, but access is denied. What is the most reasonable interpretation?

A. The share exists, but the tested identity may lack permission to access it  
B. The server is necessarily compromised  
C. The SMB service is completely unavailable  
D. The target has no authentication system  

---

# Section 3 — LDAP and Active Directory

### Question 13

What is LDAP primarily used for?

A. Directory information access and management  
B. Remote graphical desktop access  
C. Database transaction processing  
D. File compression  

### Question 14

Which information can commonly be associated with Active Directory enumeration?

A. Users, groups, computers, and domain information  
B. Only installed Linux packages  
C. Only open browser tabs  
D. Only network cable specifications  

### Question 15

What does a distinguished name (DN) represent in LDAP?

A. A unique name that identifies an entry within a directory  
B. A Windows firewall rule  
C. A SQL Server database name  
D. A network interface identifier  

### Question 16

What is the purpose of an LDAP search base?

A. To define the directory subtree from which a search begins  
B. To select an SMB share  
C. To specify an SSH port  
D. To enable RDP encryption  

### Question 17

Why is group enumeration useful during an Active Directory assessment?

A. It helps understand group membership and organizational access relationships  
B. It automatically grants membership in privileged groups  
C. It disables domain policies  
D. It changes user passwords  

### Question 18

What should be considered when interpreting LDAP enumeration results?

A. Directory permissions, query scope, and the information returned  
B. Only the local computer's display resolution  
C. The number of installed desktop themes  
D. Whether the target has a web browser  

---

# Section 4 — WinRM

### Question 19

What is Windows Remote Management (WinRM)?

A. A Windows remote management service based on WS-Management  
B. A database query language  
C. A Linux package manager  
D. A file compression protocol  

### Question 20

Which NetExec protocol selector is used for WinRM?

A. `nxc winrm`  
B. `nxc remote`  
C. `nxc windowsrm`  
D. `nxc powershell`  

### Question 21

What does successful WinRM authentication establish?

A. The supplied credentials were accepted for the tested WinRM connection  
B. The account is automatically a domain administrator  
C. The target has no security vulnerabilities  
D. Every remote management operation is permitted  

### Question 22

Why might an account authenticate successfully through SMB but fail through WinRM?

A. The account's permissions, service configuration, or authentication context may differ  
B. SMB and WinRM always use identical access policies  
C. Successful SMB authentication guarantees WinRM access  
D. WinRM does not use authentication  

---

# Section 5 — MSSQL

### Question 23

What is MSSQL?

A. Microsoft's relational database management system  
B. A remote desktop protocol  
C. A directory synchronization service  
D. A Linux shell  

### Question 24

Which NetExec protocol selector is used for Microsoft SQL Server?

A. `nxc sqlserver`  
B. `nxc mssql`  
C. `nxc database`  
D. `nxc db`  

### Question 25

What does SQL Server's `sysadmin` server role represent?

A. A highly privileged fixed server role  
B. A normal database user role with no elevated permissions  
C. A network firewall group  
D. An LDAP organizational unit  

### Question 26

In NetExec MSSQL output, what does `EncryptionReq` indicate?

A. Whether SQL Server requires encryption for connections  
B. Whether the database contains encrypted passwords  
C. Whether the account is a SQL administrator  
D. Whether the target supports SMB signing  

### Question 27

Why should a successful MSSQL connection not automatically be treated as proof of database administrator privileges?

A. Connection authentication and SQL Server role membership are different concepts  
B. Every SQL Server account has sysadmin privileges  
C. MSSQL does not support user accounts  
D. Database access is unrelated to authorization  

---

# Section 6 — SSH and RDP

### Question 28

Which NetExec command selects the SSH protocol?

A. `nxc linux <authorized_target>`  
B. `nxc ssh <authorized_target>`  
C. `nxc terminal <authorized_target>`  
D. `nxc shell <authorized_target>`  

### Question 29

Which authentication methods are commonly associated with SSH?

A. Password and public-key authentication  
B. SMB share authentication only  
C. SQL database roles only  
D. LDAP group membership only  

### Question 30

What is an important consideration when interpreting SSH authentication results?

A. Successful authentication does not necessarily imply root privileges  
B. Every SSH account is automatically root  
C. SSH authentication disables Linux permissions  
D. SSH connections cannot be restricted by account configuration  

### Question 31

Which NetExec protocol selector is associated with Remote Desktop Protocol?

A. `nxc desktop`  
B. `nxc remote-desktop`  
C. `nxc rdp`  
D. `nxc gui`  

### Question 32

What does successful RDP authentication establish?

A. The credentials were accepted for the tested RDP authentication context  
B. The account has unrestricted administrative access  
C. The target has no security weaknesses  
D. Every Windows service is accessible  

---

# Section 7 — Enumeration Analysis and Practical Scenarios

### Question 33

You are authorized to assess a Windows server. SMB enumeration succeeds, but LDAP enumeration fails.

Which conclusion is most appropriate?

A. The server is necessarily compromised  
B. SMB access does not guarantee LDAP availability or access  
C. The SMB result must be incorrect  
D. LDAP failure proves that Active Directory does not exist  

### Question 34

You discover that an account can authenticate through multiple protocols.

What should you do next?

A. Assume the account has administrator privileges everywhere  
B. Record the authentication results separately and evaluate permissions for each service  
C. Automatically classify every service as vulnerable  
D. Ignore protocol-specific differences  

### Question 35

You are preparing an enumeration report. Which approach provides the most reliable result?

A. Combine all protocol results without recording their sources  
B. Record each protocol, target, authentication context, observations, evidence, and limitations  
C. Report only successful connections  
D. Treat every discovered account as privileged  

---

# Score Calculation

| Correct Answers | Result |
|---|---|
| 32–35 | Excellent |
| 28–31 | Very Good |
| 25–27 | Good |
| 21–24 | Needs Improvement |
| 0–20 | Review Recommended |

**Passing Score:** 25/35 (approximately 71.4%)

---

# Review Recommendations

After completing the quiz:

- Review the protocol-specific questions you answered incorrectly.
- Revisit the corresponding enumeration lessons.
- Practice identifying the differences between authentication and authorization.
- Inspect the help output for the installed NetExec version.
- Review how service availability and permissions affect enumeration results.

---

# Completion Record

```text
NetExec Master Academy
Quiz 02 — Protocols and Enumeration

Student:
Date:

Total Questions: 35
Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics to Review:
1.
2.
3.

Instructor Notes:
```

**End of Quiz 02 — Protocols and Enumeration**