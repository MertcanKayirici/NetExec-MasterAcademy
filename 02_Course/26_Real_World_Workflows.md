# 26 - Real-World Workflows

> **NetExec Master Academy — Course 26**

---

## 1. Introduction

Understanding individual NetExec commands is important, but practical assessments require combining those commands into structured workflows.

A workflow defines the sequence of operations used to achieve an assessment objective.

Instead of running commands without a clear purpose, an organized workflow helps users:

- Identify available services.
- Select the appropriate protocol.
- Validate approved credentials.
- Determine accessible resources.
- Perform focused enumeration.
- Verify security-relevant observations.
- Collect evidence.
- Prepare assessment reports.

This lesson combines the concepts covered throughout NetExec Master Academy into practical assessment scenarios.

The examples use authorized laboratory placeholders and are designed to demonstrate workflow structure rather than unrestricted testing.

---

## 2. Understanding an Assessment Workflow

A typical NetExec assessment follows a logical sequence.

```text id="m8x5wd"
+--------------------------+
| Define Assessment Scope  |
+--------------------------+
             |
             v
+--------------------------+
| Identify Target Services |
+--------------------------+
             |
             v
+--------------------------+
| Select NetExec Protocol  |
+--------------------------+
             |
             v
+--------------------------+
| Validate Authentication  |
+--------------------------+
             |
             v
+--------------------------+
| Evaluate Access          |
+--------------------------+
             |
             v
+--------------------------+
| Perform Enumeration      |
+--------------------------+
             |
             v
+--------------------------+
| Validate Observations    |
+--------------------------+
             |
             v
+--------------------------+
| Collect Evidence         |
+--------------------------+
             |
             v
+--------------------------+
| Prepare Assessment Report|
+--------------------------+
```

Each stage should have a defined objective.

### 2.1 Preparation

Before execution:

- Confirm authorization.
- Review the target scope.
- Identify approved credentials.
- Select the relevant protocols.
- Prepare the evidence directory.
- Create the appropriate database workspace.

### 2.2 Discovery

Identify which services are available on authorized targets.

### 2.3 Authentication

Determine whether approved credentials can authenticate to the selected services.

### 2.4 Enumeration

Collect information relevant to the assessment objectives.

### 2.5 Validation

Review important observations and determine whether they represent security-relevant conditions.

### 2.6 Reporting

Document verified results and recommended improvements.

---

## 3. Scenario 1 — Initial Network Service Assessment

The first scenario demonstrates how to begin an assessment against an authorized laboratory target.

### 3.1 Objective

Identify available services and select the appropriate NetExec protocol.

### 3.2 Define the Target

```text id="j2g3qh"
Target: <authorized_target>
Environment: Isolated laboratory
Authorization: Confirmed
```

### 3.3 Identify Available Services

Use an approved discovery method to identify relevant service ports.

Example:

```bash id="m9s4yp"
nmap -sV -p 22,445,389,1433,3389,5985,5986 <authorized_target>
```

This checks selected service ports and attempts service-version detection.

Only use this command against systems included in the authorized scope.

### 3.4 Select the Protocol

NetExec supports multiple protocols.

Examples:

| Service | NetExec Protocol |
|---|---|
| SMB | `smb` |
| LDAP | `ldap` |
| WinRM | `winrm` |
| MSSQL | `mssql` |
| SSH | `ssh` |
| RDP | `rdp` |

Not every protocol provides the same options.

Check the protocol help before selecting additional operations.

### 3.5 Verify Basic Service Information

For SMB:

```bash id="g1q8lr"
nxc smb <authorized_target>
```

For LDAP:

```bash id="1b3s9x"
nxc ldap <authorized_target>
```

For WinRM:

```bash id="2d7p4m"
nxc winrm <authorized_target>
```

### 3.6 Expected Result

At the end of this scenario, you should know:

- Which selected services are reachable.
- Which NetExec protocols are relevant.
- Which services require further investigation.
- Which targets are ready for the next assessment stage.

---

## 4. Scenario 2 — SMB Assessment Workflow

SMB is commonly used to assess Windows systems and Active Directory environments.

This scenario combines basic SMB identification, authentication, enumeration, and evidence collection.

### 4.1 Objective

Evaluate an authorized Windows target through SMB.

### 4.2 Step 1 — Identify the SMB Service

```bash id="4y0f6k"
nxc smb <authorized_target>
```

Review the available host and service information.

### 4.3 Step 2 — Validate Approved Credentials

```bash id="7z2m1x"
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

Record whether authentication succeeds.

Do not interpret successful authentication as proof of administrative access.

### 4.4 Step 3 — Enumerate Shares

```bash id="c6x4vq"
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares
```

Review:

- Share names
- Share permissions
- Read access
- Write access
- Administrative shares

### 4.5 Step 4 — Review Domain Information

If the assessment account and environment permit it:

```bash id="f3a8zv"
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --pass-pol
```

This requests domain password policy information.

### 4.6 Step 5 — Review Local Groups

For an authorized account with sufficient permissions:

```bash id="s5j3qn"
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --local-groups
```

Review the available local group information.

### 4.7 Step 6 — Save Results

```bash id="w0r6cx"
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares \
    --log smb-assessment.log
```

### 4.8 SMB Assessment Summary

| Stage | Operation | Purpose |
|---|---|---|
| Discovery | Basic SMB check | Identify the service |
| Authentication | Credential validation | Confirm access |
| Enumeration | `--shares` | Review accessible shares |
| Enumeration | `--pass-pol` | Review password policy |
| Enumeration | `--local-groups` | Review local group information |
| Evidence | `--log` | Preserve command output |

---

## 5. Scenario 3 — Active Directory LDAP Assessment

LDAP provides access to directory information in Active Directory environments.

This scenario focuses on directory discovery and authorized enumeration.

### 5.1 Objective

Collect relevant Active Directory information using LDAP.

### 5.2 Step 1 — Identify LDAP

```bash id="r4w6mp"
nxc ldap <authorized_target>
```

Review the initial LDAP response.

### 5.3 Step 2 — Validate Credentials

```bash id="b7z1vk"
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

Record the authentication result.

### 5.4 Step 3 — Enumerate Users

```bash id="y3c5nj"
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users
```

Review the returned directory user information.

### 5.5 Step 4 — Enumerate Groups

```bash id="x8k2qa"
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --groups
```

Identify relevant group information.

### 5.6 Step 5 — Enumerate Computers

```bash id="n2v9bf"
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --computers
```

Review computer account information.

### 5.7 Step 6 — Save Results

```bash id="h6d4pr"
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users \
    --log ldap-assessment.log
```

### 5.8 LDAP Assessment Summary

| Stage | Operation | Purpose |
|---|---|---|
| Discovery | LDAP connection | Identify directory service |
| Authentication | Credential validation | Confirm directory access |
| Enumeration | `--users` | Review user accounts |
| Enumeration | `--groups` | Review group information |
| Enumeration | `--computers` | Review computer accounts |
| Evidence | `--log` | Preserve command output |

### 5.9 Important Consideration

LDAP enumeration results depend on directory permissions and the selected query.

A successful LDAP connection does not mean every directory object is accessible.

---

## 6. Scenario 4 — WinRM Access Assessment

WinRM provides remote management functionality for Windows systems.

This scenario demonstrates authentication verification and basic access evaluation.

### 6.1 Objective

Determine whether an approved account can authenticate to the WinRM service.

### 6.2 Step 1 — Identify the Service

```bash id="g8v3zc"
nxc winrm <authorized_target>
```

### 6.3 Step 2 — Validate Credentials

```bash id="e1p5wy"
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

Review the authentication result.

### 6.4 Step 3 — Review Access

Successful authentication does not automatically guarantee that remote command execution is permitted.

The account must have the required remote management permissions.

### 6.5 Step 4 — Perform a Basic Authorized Check

In a controlled laboratory where remote execution is explicitly permitted:

```bash id="p7m4xq"
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -x "whoami"
```

This verifies the identity associated with the remote command execution context.

### 6.6 Step 5 — Save Results

```bash id="q9f2ab"
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log winrm-assessment.log
```

### 6.7 WinRM Assessment Summary

| Stage | Operation | Purpose |
|---|---|---|
| Discovery | WinRM connection | Identify the service |
| Authentication | Credential validation | Confirm access |
| Permission evaluation | Review access level | Determine permitted operations |
| Validation | Basic identity command | Verify execution context |
| Evidence | `--log` | Preserve results |

---

## 7. Scenario 5 — MSSQL Assessment Workflow

Microsoft SQL Server may expose database services to authorized network clients.

This scenario demonstrates basic service identification and access evaluation.

### 7.1 Objective

Assess an authorized MSSQL service.

### 7.2 Step 1 — Identify MSSQL

```bash id="d5w8km"
nxc mssql <authorized_target>
```

### 7.3 Step 2 — Validate Approved Credentials

```bash id="t2z6vc"
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 7.4 Step 3 — Understand Authentication Context

SQL Server may support different authentication configurations.

Examples include:

- SQL Server authentication
- Windows authentication

For an authorized local SQL account, the `--local-auth` option may be appropriate.

```bash id="v6n3qr"
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --local-auth
```

### 7.5 Step 4 — Review Access Permissions

Determine which database operations the account is permitted to perform.

Do not assume that a successful login grants database administrator permissions.

### 7.6 Step 5 — Preserve Results

```bash id="c4y7pn"
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log mssql-assessment.log
```

### 7.7 MSSQL Assessment Summary

| Stage | Operation | Purpose |
|---|---|---|
| Discovery | MSSQL connection | Identify the service |
| Authentication | Credential validation | Confirm access |
| Authentication context | `--local-auth` when applicable | Select local authentication |
| Permission evaluation | Review available access | Determine privileges |
| Evidence | `--log` | Preserve results |

---

## 8. Scenario 6 — SSH Assessment Workflow

SSH provides remote access to Linux and other systems.

This scenario demonstrates basic SSH authentication and permission verification.

### 8.1 Objective

Assess an authorized SSH service.

### 8.2 Step 1 — Identify SSH

```bash id="n4q8sd"
nxc ssh <authorized_target>
```

### 8.3 Step 2 — Validate Credentials

```bash id="a5j9fk"
nxc ssh <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 8.4 Step 3 — Verify the Execution Context

If command execution is authorized:

```bash id="u7c3mb"
nxc ssh <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -x "id"
```

The `id` command displays the effective user and group identity on a Unix-like system.

### 8.5 Step 4 — Review Sudo Permissions

If the assessment permits privilege evaluation:

```bash id="k3p6wf"
nxc ssh <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --sudo-check
```

This checks sudo-related privileges using the supported NetExec functionality.

### 8.6 Step 5 — Save Results

```bash id="z8m1vc"
nxc ssh <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log ssh-assessment.log
```

### 8.7 SSH Assessment Summary

| Stage | Operation | Purpose |
|---|---|---|
| Discovery | SSH connection | Identify the service |
| Authentication | Credential validation | Confirm access |
| Validation | `id` | Review execution identity |
| Permission evaluation | `--sudo-check` | Review sudo-related privileges |
| Evidence | `--log` | Preserve results |

---

## 9. Scenario 7 — Cross-Protocol Assessment

A target may expose multiple services.

In such cases, using more than one NetExec protocol can provide a broader understanding of the target.

### 9.1 Objective

Evaluate multiple authorized services on the same target.

### 9.2 Example Service Inventory

```text id="f2j7wc"
Target: <authorized_target>

Available Services:
- SMB
- LDAP
- WinRM
- MSSQL
```

### 9.3 SMB Check

```bash id="q6p3zn"
nxc smb <authorized_target>
```

### 9.4 LDAP Check

```bash id="r8m4xk"
nxc ldap <authorized_target>
```

### 9.5 WinRM Check

```bash id="y5n2vb"
nxc winrm <authorized_target>
```

### 9.6 MSSQL Check

```bash id="d9c7wf"
nxc mssql <authorized_target>
```

### 9.7 Compare Results

| Protocol | Assessment Question |
|---|---|
| SMB | Which shares and host information are accessible? |
| LDAP | Which directory information is available? |
| WinRM | Can the approved account authenticate to remote management? |
| MSSQL | Can the approved account access the SQL Server service? |

### 9.8 Cross-Protocol Considerations

Different protocols may authenticate the same account differently.

A successful result on one protocol does not guarantee successful access to another.

Evaluate each protocol independently.

---

## 10. Scenario 8 — Evidence Collection and Reporting

An assessment is not complete when commands finish running.

Results must be reviewed, verified, and documented.

### 10.1 Objective

Create a reproducible evidence record for an authorized assessment.

### 10.2 Organize the Assessment Directory

Example:

```text id="m4v8qz"
assessment/
├── authorization/
├── targets/
├── logs/
│   ├── smb-assessment.log
│   ├── ldap-assessment.log
│   ├── winrm-assessment.log
│   ├── mssql-assessment.log
│   └── ssh-assessment.log
├── findings/
└── report/
```

### 10.3 Record Execution Information

For every important operation, record:

| Field | Description |
|---|---|
| Date and time | When the operation occurred |
| Target | Authorized system |
| Protocol | Selected NetExec protocol |
| Command | Executed command |
| Authentication context | Approved account and method |
| Result | Observed outcome |
| Evidence | Associated log or screenshot |

### 10.4 Validate Findings

Before reporting a security issue:

1. Review the original output.
2. Confirm the affected target.
3. Verify the relevant permission or configuration.
4. Determine the potential impact.
5. Avoid unsupported conclusions.

### 10.5 Prepare a Finding

Example structure:

```text id="x7p2km"
Finding ID: NMA-001

Title:
Excessive Access to a Shared Resource

Affected System:
<authorized_target>

Description:
The assessment identified a shared resource
with permissions that require further review.

Evidence:
smb-assessment.log

Impact:
Depending on the data and permissions involved,
unauthorized access may expose sensitive information.

Recommendation:
Review share permissions and apply least-privilege
access controls.
```

This is an example finding template. A real finding must be supported by verified evidence.

---

## 11. Scenario 9 — Troubleshooting a Failed Assessment

Not every NetExec operation succeeds on the first attempt.

This scenario demonstrates how to investigate a failure systematically.

### 11.1 Objective

Identify the cause of a failed connection or authentication operation.

### 11.2 Step 1 — Identify the Failure

Determine whether the issue is related to:

- Network connectivity
- Service availability
- Authentication
- Permissions
- Protocol configuration
- NetExec configuration

### 11.3 Step 2 — Enable Verbose Output

```bash id="g4k9pn"
nxc smb <authorized_target> --verbose
```

Review the additional operational messages.

### 11.4 Step 3 — Enable Debug Output

```bash id="s8w2mc"
nxc smb <authorized_target> --debug
```

Review the detailed diagnostic information.

### 11.5 Step 4 — Verify Network Connectivity

Check whether the expected service port is reachable.

Example:

```bash id="v6n3qx"
nmap -p 445 <authorized_target>
```

### 11.6 Step 5 — Verify Authentication Context

Check:

- Username
- Domain
- Password or approved authentication material
- Local or domain authentication
- Account restrictions

### 11.7 Step 6 — Document the Cause

Record the error, diagnostic steps, and final result.

### 11.8 Troubleshooting Summary

```text id="j9r5kf"
Operation Failed
       |
       v
Identify Failure Type
       |
       v
Review Verbose Output
       |
       v
Inspect Debug Output
       |
       v
Verify Network and Service
       |
       v
Verify Authentication
       |
       v
Document the Result
```

---

## 12. Scenario 10 — Complete Laboratory Assessment

This final scenario combines the major concepts covered throughout the academy.

### 12.1 Laboratory Environment

Assume an isolated, authorized laboratory containing:

```text id="b8n4vz"
Domain Controller:
<authorized_dc>

Windows Server:
<authorized_windows_server>

Linux Server:
<authorized_linux_server>

SQL Server:
<authorized_sql_server>
```

The systems and credentials must be explicitly included in the laboratory authorization.

### 12.2 Phase 1 — Preparation

Prepare:

- Target list
- Approved credentials
- Assessment workspace
- Evidence directory
- Testing schedule

### 12.3 Phase 2 — Service Discovery

Identify the relevant services on each authorized system.

### 12.4 Phase 3 — SMB Assessment

```bash id="c2m7qx"
nxc smb <authorized_windows_server> \
    -u <lab_username> \
    -p <lab_password> \
    --shares \
    --log windows-smb.log
```

Review accessible shares and permissions.

### 12.5 Phase 4 — LDAP Assessment

```bash id="k8v3mp"
nxc ldap <authorized_dc> \
    -u <lab_username> \
    -p <lab_password> \
    --users \
    --log domain-users.log
```

Review the returned directory information.

### 12.6 Phase 5 — WinRM Assessment

```bash id="q5n9zr"
nxc winrm <authorized_windows_server> \
    -u <lab_username> \
    -p <lab_password> \
    --log windows-winrm.log
```

Review the authentication result and available access.

### 12.7 Phase 6 — MSSQL Assessment

```bash id="f7w2kc"
nxc mssql <authorized_sql_server> \
    -u <lab_username> \
    -p <lab_password> \
    --log sql-assessment.log
```

Review SQL Server access and permissions.

### 12.8 Phase 7 — SSH Assessment

```bash id="r3m6vp"
nxc ssh <authorized_linux_server> \
    -u <lab_username> \
    -p <lab_password> \
    --log linux-ssh.log
```

Review the SSH authentication result.

### 12.9 Phase 8 — Evidence Review

Review the generated logs.

Identify:

- Successful connections
- Failed connections
- Authentication results
- Accessible resources
- Permission information
- Potential security concerns

### 12.10 Phase 9 — Reporting

Prepare a final assessment report containing:

1. Assessment scope
2. Methodology
3. Tested systems
4. Protocols assessed
5. Authentication results
6. Enumeration results
7. Verified findings
8. Evidence references
9. Recommendations
10. Assessment limitations

### 12.11 Final Workflow

```text id="m2w8qx"
+---------------------------+
| Laboratory Preparation   |
+---------------------------+
              |
              v
+---------------------------+
| Service Discovery         |
+---------------------------+
              |
              v
+---------------------------+
| SMB and LDAP Assessment   |
+---------------------------+
              |
              v
+---------------------------+
| WinRM and MSSQL Assessment|
+---------------------------+
              |
              v
+---------------------------+
| SSH Assessment            |
+---------------------------+
              |
              v
+---------------------------+
| Evidence Review           |
+---------------------------+
              |
              v
+---------------------------+
| Finding Validation        |
+---------------------------+
              |
              v
+---------------------------+
| Final Assessment Report   |
+---------------------------+
```

---

## 13. Practical Exercises

Complete the following exercises in an authorized laboratory.

### Exercise 1 — Prepare an Assessment Plan

Define a fictional laboratory containing at least three authorized targets.

Document the network scope, available services, credentials, and permitted operations.

### Exercise 2 — Perform Initial Discovery

Identify the services available on one authorized target.

Record which NetExec protocols are relevant.

### Exercise 3 — Perform an SMB Assessment

Use SMB to identify host information and enumerate accessible shares.

Save the output to a log file.

### Exercise 4 — Perform LDAP Enumeration

Use LDAP to enumerate users and groups in the authorized laboratory domain.

Document the returned information.

### Exercise 5 — Verify WinRM Authentication

Test an approved laboratory account against the WinRM service.

Explain the difference between successful authentication and permission to execute remote commands.

### Exercise 6 — Assess MSSQL Access

Connect to the laboratory SQL Server using approved credentials.

Record the authentication result and available permissions.

### Exercise 7 — Assess SSH Access

Connect to the authorized Linux server.

If permitted, verify the execution identity using the `id` command.

### Exercise 8 — Compare Protocol Results

Prepare a comparison table containing:

- Protocol
- Target
- Authentication result
- Available information
- Permission level
- Evidence filename

### Exercise 9 — Troubleshoot a Failure

Use a controlled laboratory failure.

Enable verbose and debug output.

Identify the likely cause and document the troubleshooting process.

### Exercise 10 — Prepare a Final Report

Combine the results from the previous exercises.

Include verified observations, evidence, limitations, and recommendations.

---

## 14. Knowledge Check

**1. What should happen before an assessment begins?**

A) Execute every available module  
B) Confirm authorization and define scope  
C) Increase the thread count  
D) Export all database records  

**2. Why should service discovery happen before selecting a protocol?**

A) To identify relevant services  
B) To disable authentication  
C) To modify the target configuration  
D) To create database credentials  

**3. Does successful SMB authentication guarantee successful LDAP authentication?**

A) Yes  
B) No  

**4. What is the purpose of SMB share enumeration?**

A) Identify accessible network shares  
B) Change the domain password policy  
C) Configure SSH keys  
D) Create SQL databases  

**5. Which protocol is commonly used to query Active Directory directory information?**

A) SSH  
B) LDAP  
C) FTP  
D) RDP  

**6. What should be verified after successful WinRM authentication?**

A) Whether the account has the required remote management permissions  
B) Whether SMB is disabled  
C) Whether the target uses SSH  
D) Whether the database workspace is empty  

**7. What does the `id` command help verify on a Unix-like system?**

A) Network latency  
B) User and group identity  
C) SQL Server configuration  
D) LDAP signing  

**8. Why should assessment evidence be organized?**

A) To make results reproducible and reviewable  
B) To hide authentication failures  
C) To avoid reporting findings  
D) To increase network traffic  

**9. What should happen before an observation is reported as a vulnerability?**

A) It should be verified and its impact assessed  
B) It should be copied without review  
C) It should be assumed critical  
D) It should be deleted from the logs  

**10. What is the purpose of combining protocols in an assessment?**

A) To perform unrelated operations  
B) To evaluate different services within the authorized scope  
C) To bypass authorization  
D) To avoid documenting results  

---

## 15. Key Takeaways

In this lesson, you learned:

- How to structure a complete NetExec assessment.
- How to identify services and select protocols.
- How to perform an SMB assessment workflow.
- How to perform Active Directory LDAP enumeration.
- How to evaluate WinRM authentication and permissions.
- How to assess MSSQL access.
- How to verify SSH authentication and execution context.
- How to combine multiple protocols.
- How to collect and organize evidence.
- How to troubleshoot failed operations.
- How to prepare an end-to-end laboratory assessment.
- How to create a structured technical report.

A successful assessment is not defined by the number of commands executed. It is defined by clear objectives, authorized operations, reliable evidence, validated findings, and useful recommendations.

---

## 16. Next Steps

You have now completed the main lesson sequence of NetExec Master Academy.

The next stage should focus on consolidating the knowledge gained throughout the academy.

Recommended activities:

1. Review all course lessons.
2. Complete the practical exercises.
3. Build an isolated laboratory environment.
4. Perform an end-to-end authorized assessment.
5. Create reusable target and evidence templates.
6. Document troubleshooting cases.
7. Maintain a personal NetExec command reference.
8. Revisit official documentation when NetExec changes.

NetExec is actively developed. Always verify command options, module availability, and protocol behavior against the installed version.

---

## 17. References

- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — SMB Protocol](https://www.netexec.wiki/smb-protocol)
- [NetExec — LDAP Protocol](https://www.netexec.wiki/ldap-protocol)
- [NetExec — WinRM Protocol](https://www.netexec.wiki/winrm-protocol)
- [NetExec — MSSQL Protocol](https://www.netexec.wiki/mssql-protocol)
- [NetExec — SSH Protocol](https://www.netexec.wiki/ssh-protocol)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>