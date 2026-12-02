# Lab 19 — Internal Network Assessment

> **NetExec Master Academy**  
> **Part:** 04 — Real-World Assessments  
> **Topic:** Internal Network Assessment Workflow  
> **Level:** Intermediate / Advanced  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Perform a structured internal network security assessment using NetExec, covering target validation, protocol discovery, authentication assessment, authorized enumeration, evidence collection, and reporting.

---

## 1. Lab Objectives

An internal network assessment evaluates the security posture of systems and services accessible within an organization's internal network.

NetExec provides a consistent interface for interacting with several network protocols, making it useful for authorized infrastructure assessments.

This lab combines the techniques learned in Parts 01–03 into a practical assessment workflow.

### Learning Outcomes

By completing this lab, you should be able to:

- Define an internal assessment scope.
- Prepare an assessment environment.
- Identify authorized targets.
- Discover relevant network services.
- Select the appropriate NetExec protocol.
- Collect basic host information.
- Validate supplied credentials carefully.
- Enumerate accessible resources.
- Interpret authentication and authorization results.
- Identify security-relevant observations.
- Preserve evidence.
- Produce a structured assessment report.

### Assessment Workflow

```text
Define Scope
     |
     v
Prepare Environment
     |
     v
Identify Authorized Targets
     |
     v
Discover Network Services
     |
     v
Select NetExec Protocol
     |
     v
Collect Host Information
     |
     v
Validate Authorized Credentials
     |
     v
Enumerate Accessible Resources
     |
     v
Review Security Configuration
     |
     v
Validate Findings
     |
     v
Collect Evidence
     |
     v
Generate Assessment Report
```

---

## 2. Lab Environment

Use an isolated network or an explicitly authorized internal assessment environment.

### Suggested Lab Architecture

```text
                    Assessment Network
                           |
                           |
                    Linux Assessment VM
                         NetExec
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
        Windows Host   Domain Controller  Linux Host
           SMB              LDAP            SSH
             |
             v
        Windows Server
           WinRM
             |
             v
         SQL Server
           MSSQL
```

### Suggested Components

| System | Purpose | Relevant Protocol |
|---|---|---|
| Linux assessment VM | Assessment workstation | NetExec |
| Windows workstation | File sharing and authentication | SMB |
| Windows Server | Remote management | WinRM |
| Domain Controller | Directory services | LDAP / SMB |
| Database Server | Database access assessment | MSSQL |
| Linux Server | Remote access assessment | SSH |
| Windows Desktop | Remote desktop assessment | RDP |

Not every lab needs all these systems. Begin with the services available in your environment.

### Example Lab Variables

Use placeholders instead of real credentials.

```bash
export TARGET="<authorized_target>"
export TARGET_RANGE="<authorized_target_range>"
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASSWORD="<lab_password>"
export DC="<domain_controller_fqdn>"
```

Example target inventory:

```text
Target ID | Address | Hostname | System | Owner | Scope
----------|---------|----------|--------|-------|------
HOST-01   |         |          | Windows|        | In scope
HOST-02   |         |          | Linux  |        | In scope
HOST-03   |         |          | Server |        | In scope
```

Do not include out-of-scope systems in assessment commands.

---

## 3. Assessment Preparation

Before running NetExec, establish the assessment boundaries.

### 3.1 Define the Scope

Record:

- Authorized IP addresses and ranges.
- Authorized hostnames.
- Approved protocols.
- Approved credentials.
- Permitted assessment activities.
- Testing windows.
- Excluded systems.
- Emergency contacts.
- Reporting requirements.

### 3.2 Understand Operational Restrictions

Some assessment activities can:

- Generate authentication logs.
- Trigger security monitoring.
- Cause account lockouts.
- Increase network traffic.
- Access sensitive information.
- Modify remote systems.
- Interrupt active sessions.

Do not assume that an internal network is automatically safe to test.

### 3.3 Check NetExec Installation

```bash
nxc --version
```

Check general help:

```bash
nxc --help
```

Check protocol-specific options:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

NetExec options and protocol functionality can change between releases.

Record the version used in the assessment.

### 3.4 Prepare an Assessment Directory

```bash
mkdir -p internal-assessment/{scope,discovery,enumeration,evidence,reports,logs}
```

Suggested structure:

```text
internal-assessment/
├── scope/
│   ├── targets.txt
│   ├── exclusions.txt
│   └── authorization.txt
├── discovery/
│   ├── service-discovery.txt
│   └── host-inventory.txt
├── enumeration/
│   ├── smb.txt
│   ├── ldap.txt
│   ├── winrm.txt
│   ├── mssql.txt
│   ├── ssh.txt
│   └── rdp.txt
├── evidence/
├── reports/
└── logs/
```

---

## 4. Target Identification

The first technical stage is identifying which systems are within the assessment scope.

NetExec accepts several target formats.

### 4.1 Single Target

```bash
nxc smb <authorized_target>
```

### 4.2 Authorized Target Range

```bash
nxc smb <authorized_target_range>
```

### 4.3 Target File

Create a file containing authorized targets:

```text
<authorized_target>
<authorized_target>
<authorized_target>
```

Save it as:

```text
targets.txt
```

Use:

```bash
nxc smb targets.txt
```

### Target Selection Best Practices

- Use a reviewed target inventory.
- Separate in-scope and excluded targets.
- Avoid broad network ranges unless explicitly authorized.
- Confirm that DNS resolution points to the intended systems.
- Record the target source.
- Keep target files synchronized with the approved scope.

### Target Inventory Template

```text
Target:
Hostname:
IP Address:
Operating System:
Owner:
Scope Status:
Assessment Notes:
```

---

## 5. Service Discovery

Before choosing a NetExec protocol, determine which services are available.

NetExec is not a replacement for a complete network discovery process. Use an approved discovery method to identify relevant services, then use NetExec for protocol-specific assessment.

### 5.1 Common Service Ports

| Protocol | Default Port | Purpose |
|---|---:|---|
| SMB | 445 | Windows file sharing |
| LDAP | 389 | Directory services |
| LDAPS | 636 | LDAP over TLS |
| WinRM | 5985 | HTTP-based remote management |
| WinRM HTTPS | 5986 | HTTPS-based remote management |
| MSSQL | 1433 | Microsoft SQL Server |
| SSH | 22 | Secure remote access |
| RDP | 3389 | Remote desktop |

These are common defaults, not guaranteed service ports.

### 5.2 Authorized Service Discovery

For a single authorized host:

```bash
nmap -sV -p 22,445,389,636,1433,3389,5985,5986 <authorized_target>
```

For an explicitly approved range:

```bash
nmap -sV -p 22,445,389,636,1433,3389,5985,5986 <authorized_target_range>
```

### 5.3 Discovery Results

Record:

```text
Target:
Port:
Service:
Version:
Protocol:
Observed Status:
Potential Assessment Path:
```

### 5.4 Service-to-Protocol Mapping

| Discovered Service | NetExec Protocol |
|---|---|
| SMB | `smb` |
| LDAP | `ldap` |
| WinRM | `winrm` |
| MSSQL | `mssql` |
| SSH | `ssh` |
| RDP | `rdp` |

Do not select a protocol solely because a port is open. Confirm the service identity.

---

## 6. Initial Host Enumeration

After identifying the available services, collect basic information.

### 6.1 SMB Host Enumeration

```bash
nxc smb <authorized_target>
```

This can provide information such as:

- Hostname.
- Domain or workgroup.
- Operating system information when available.
- SMB signing status.
- SMB protocol information.
- Other connection details.

### 6.2 SSH Service Validation

```bash
nxc ssh <authorized_target>
```

This checks whether the SSH service can be reached through the selected protocol.

### 6.3 WinRM Service Validation

```bash
nxc winrm <authorized_target>
```

### 6.4 MSSQL Service Validation

```bash
nxc mssql <authorized_target>
```

### 6.5 RDP Service Validation

```bash
nxc rdp <authorized_target>
```

### 6.6 LDAP Service Validation

```bash
nxc ldap <authorized_target>
```

### Important Interpretation

A successful network connection does not prove that authentication will succeed.

Likewise, authentication success does not automatically prove administrative access.

Keep these concepts separate:

1. Service availability.
2. Protocol communication.
3. Authentication success.
4. Authorization level.
5. Access to specific resources.

---

## 7. Credential Assessment

Credential assessment determines whether approved credentials can authenticate to in-scope services.

Only use credentials explicitly supplied for the assessment.

### 7.1 Prepare Credentials

For this lab, use:

```bash
export USER="<lab_username>"
export PASSWORD="<lab_password>"
export DOMAIN="<lab_domain>"
```

Avoid storing real passwords in shell history, scripts, screenshots, or assessment reports.

Environment variables reduce repeated typing but are not a secure secrets-management solution. Use an approved secrets-management mechanism for sensitive assessments.

### 7.2 SMB Authentication

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 7.3 LDAP Authentication

```bash
nxc ldap <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 7.4 WinRM Authentication

```bash
nxc winrm <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 7.5 MSSQL Authentication

```bash
nxc mssql <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 7.6 SSH Authentication

```bash
nxc ssh <authorized_target> \
-u "$USER" \
-p "$PASSWORD"
```

### 7.7 RDP Authentication

```bash
nxc rdp <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 7.8 Authentication Result Interpretation

| Result | General Meaning | Recommended Action |
|---|---|---|
| Authentication successful | Supplied identity authenticated | Review authorization |
| Authentication failed | Authentication was rejected | Verify approved credentials and account context |
| Access denied | Requested resource or operation is not permitted | Review permissions |
| Account locked | Account lockout condition detected | Stop testing and escalate |
| Connection timeout | Service did not respond within the timeout | Review connectivity and service state |
| Protocol error | Protocol communication failed | Review service configuration |

### Important Rule

Do not respond to authentication failures by automatically increasing the number of attempts.

Repeated attempts can trigger account lockouts and security alerts.

---

## 8. SMB Assessment

SMB is commonly used for file sharing and Windows network services.

The SMB assessment should focus on identifying accessible resources and reviewing their permissions.

### 8.1 Basic SMB Enumeration

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 8.2 Enumerate Shares

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares
```

### 8.3 Review Share Permissions

If supported by the installed version, share filtering can be used to focus on particular access levels.

Read access:

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares READ
```

Read and write access:

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares READ,WRITE
```

### 8.4 Interpret Share Access

| Permission | Meaning | Security Consideration |
|---|---|---|
| READ | Account can read the share | Review whether sensitive information is exposed |
| WRITE | Account can modify permitted share content | Review who consumes or executes shared files |
| READ, WRITE | Account can read and modify content | Review business justification and access scope |
| No access | Account cannot access the resource | Record the result if relevant |

### 8.5 SMB Security Review

Review:

- SMB signing configuration.
- SMBv1 availability.
- Share permissions.
- Guest access.
- Anonymous access.
- Sensitive information exposure.
- Excessive write permissions.

### Assessment Notes

A share being readable does not automatically mean a vulnerability exists. Determine what information is exposed and whether access is appropriate.

Likewise, write access should be evaluated in the context of the files, applications, and users that depend on the share.

---

## 9. LDAP and Active Directory Assessment

LDAP is commonly used to communicate with directory services.

In an Active Directory environment, LDAP can provide information about users, groups, computers, and domain configuration.

### 9.1 Basic LDAP Connection

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

For environments using Kerberos or directory-specific name resolution, verify that DNS and time synchronization are correctly configured.

### 9.2 Enumerate Domain Users

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--users
```

### 9.3 Enumerate Domain Groups

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--groups
```

### 9.4 Enumerate Computers

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--computers
```

### 9.5 Identify Domain Controllers

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--dc-list
```

### 9.6 LDAP Assessment Areas

| Area | What to Review |
|---|---|
| Users | Account inventory and account configuration |
| Groups | Membership and privilege assignments |
| Computers | Domain-joined system inventory |
| Domain Controllers | Directory infrastructure |
| Delegation | Delegation configuration and exposure |
| Service Accounts | Account purpose and permissions |
| Directory Permissions | Whether access aligns with organizational policy |

### 9.7 Important Distinction

LDAP enumeration is not automatically a security finding.

For example:

- A user account existing is not a vulnerability.
- A privileged group existing is not a vulnerability.
- Delegation configuration is not automatically insecure.
- A service account is not automatically misconfigured.

Assess the security implications of the configuration and its business purpose.

---

## 10. WinRM Assessment

Windows Remote Management provides remote management capabilities.

WinRM access should be assessed carefully because successful access may provide significant control over a Windows system.

### 10.1 Basic WinRM Connection

```bash
nxc winrm <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 10.2 Review Authentication

Record:

- Authentication result.
- Account identity.
- Domain context.
- Reported privilege information.
- Whether remote management access is expected.

### 10.3 Authorization Review

Questions to investigate:

- Is the account supposed to have remote management access?
- Is membership in the relevant management groups justified?
- Is access restricted to appropriate systems?
- Are administrative privileges excessive?
- Is access monitored?

### Operational Warning

Do not execute remote commands merely to prove that WinRM authentication works.

Authentication and authorization evidence should be collected without unnecessary changes to the target system.

---

## 11. MSSQL Assessment

Microsoft SQL Server is commonly used by internal applications and business systems.

A database assessment should determine whether the supplied account has appropriate access.

### 11.1 Basic MSSQL Connection

```bash
nxc mssql <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 11.2 Assessment Areas

Review:

- Authentication configuration.
- Database access.
- Server roles.
- Database roles.
- Permissions.
- Network exposure.
- Encryption configuration.
- Application service accounts.
- Backup and operational security.

### 11.3 Permission Review

Authentication success does not prove that an account has administrative database privileges.

Record the actual permissions demonstrated by the assessment.

### 11.4 Avoid Unnecessary Database Changes

Do not modify databases, enable server features, or execute operating-system commands as part of a basic access assessment.

Any state-changing operation requires explicit authorization and a separate test plan.

---

## 12. SSH Assessment

SSH is commonly used for Linux and Unix administration.

### 12.1 Basic SSH Connection

```bash
nxc ssh <authorized_target> \
-u "$USER" \
-p "$PASSWORD"
```

### 12.2 SSH Key Authentication

Where an approved private key is supplied, consult:

```bash
nxc ssh --help
```

Use the installed version's documented key-file argument.

### 12.3 Assessment Areas

Review:

- Authentication configuration.
- Account purpose.
- Privilege level.
- Root access restrictions.
- SSH key management.
- Password authentication policy.
- Access restrictions.
- Logging and monitoring.

### 12.4 Interpret Access Carefully

A successful SSH login confirms that the account authenticated.

It does not automatically prove that the account has root privileges.

Record the actual account permissions separately.

---

## 13. RDP Assessment

Remote Desktop Protocol provides graphical remote access to Windows systems.

### 13.1 Basic RDP Connection

```bash
nxc rdp <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

### 13.2 Network Level Authentication

Network Level Authentication (NLA) adds an authentication stage before a full remote desktop session is established.

Review:

- Whether NLA is enabled.
- Whether remote desktop access is expected.
- Which accounts are permitted to connect.
- Whether access is restricted appropriately.
- Whether remote desktop sessions are monitored.

### 13.3 Operational Considerations

RDP testing can interact with active desktop sessions.

Avoid unnecessary screenshot collection or session interaction.

Some RDP functionality may be version-dependent. Check:

```bash
nxc rdp --help
```

---

## 14. Multi-Protocol Assessment

A real internal environment rarely depends on a single protocol.

The same host may expose multiple services, and different services may reveal different aspects of its security posture.

### 14.1 Example Assessment Matrix

| Target | SMB | LDAP | WinRM | MSSQL | SSH | RDP |
|---|---|---|---|---|---|---|
| HOST-01 | Available | — | Available | — | — | Available |
| HOST-02 | Available | Available | — | — | — | — |
| HOST-03 | — | — | — | Available | — | — |
| HOST-04 | — | — | — | — | Available | — |

This is an illustrative inventory, not real scan output.

### 14.2 Assessment Strategy

For each target:

1. Identify the system.
2. Record available services.
3. Select the appropriate NetExec protocol.
4. Collect basic information.
5. Validate only approved credentials.
6. Review accessible resources.
7. Determine the actual authorization level.
8. Record security-relevant observations.
9. Preserve evidence.
10. Avoid unnecessary remote actions.

### 14.3 Example Command Set

```bash
nxc smb <authorized_target>
```

```bash
nxc ldap <domain_controller_fqdn>
```

```bash
nxc winrm <authorized_target>
```

```bash
nxc mssql <authorized_target>
```

```bash
nxc ssh <authorized_target>
```

```bash
nxc rdp <authorized_target>
```

Use the commands only for protocols confirmed to be within the authorized scope.

---

## 15. Logging and Evidence Collection

A professional assessment must be reproducible.

Record the commands used, the time of execution, and the results obtained.

### 15.1 NetExec Logging

NetExec provides a global logging option:

```bash
nxc --help
```

Check the installed version's `--log` option.

Example:

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares \
--log logs/smb-assessment.log
```

Verify the exact option placement and behavior with your installed version's help.

### 15.2 Shell Output Capture

For a separate terminal record:

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares | tee enumeration/smb.txt
```

Be careful: command output may contain sensitive infrastructure information.

### 15.3 Evidence Categories

| Evidence | Purpose |
|---|---|
| Host information | Identify the assessed system |
| Service information | Confirm exposed services |
| Authentication result | Document credential validation |
| Share permissions | Record resource access |
| LDAP results | Document directory observations |
| Database permissions | Record database access |
| SSH access | Document remote account access |
| RDP configuration | Record remote desktop observations |

### 15.4 Evidence Handling

- Remove passwords and secrets from reports.
- Avoid collecting unnecessary sensitive data.
- Preserve timestamps.
- Record the source host.
- Store evidence in an access-controlled location.
- Follow the organization's retention policy.
- Do not publish internal infrastructure details without permission.

---

## 16. Finding Validation

Not every unexpected result is a vulnerability.

A finding must be validated before it is reported.

### Validation Questions

1. Is the target in scope?
2. Is the result reproducible?
3. Is the configuration actually insecure?
4. Is the observed access expected?
5. Is there a meaningful security impact?
6. Is the evidence sufficient?
7. Can the issue be explained without making unsupported assumptions?
8. Does validation require additional approval?

### Example Finding Categories

| Observation | Possible Security Concern |
|---|---|
| Unnecessary SMB exposure | Excessive network service exposure |
| Overly broad share permissions | Unauthorized information access |
| Excessive directory permissions | Privilege management weakness |
| Unnecessary remote management access | Excessive administrative access |
| Excessive database privileges | Database access control weakness |
| Weak SSH access restrictions | Remote access control weakness |
| Unnecessary RDP access | Excessive remote desktop exposure |

These are investigation categories, not automatic vulnerability conclusions.

### Evidence-Based Reporting

For every finding, record:

- What was observed.
- Where it was observed.
- How it was verified.
- Why it matters.
- Who or what is affected.
- What corrective action is recommended.

---

## 17. Common Assessment Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Host unreachable | Network path or host availability | Verify scope and connectivity |
| Service unavailable | Service disabled or different port | Review service discovery results |
| DNS resolution failure | Incorrect DNS configuration | Verify approved DNS settings |
| Authentication failure | Incorrect credentials or domain context | Verify credentials through the approved process |
| Account locked | Lockout policy triggered | Stop attempts and escalate |
| LDAP connection failure | Directory service or TLS configuration | Review directory endpoint and configuration |
| SMB access denied | Insufficient permissions | Record the authorization boundary |
| WinRM access denied | Account lacks remote management rights | Review group membership and policy |
| MSSQL login failure | Authentication configuration mismatch | Review approved account and authentication mode |
| SSH authentication failure | Key, account, or password configuration | Verify approved access method |
| RDP connection failure | NLA, firewall, or service configuration | Review service availability |
| Inconsistent results | Different target identity or configuration | Confirm hostname, IP, and execution context |

### Troubleshooting Principles

- Do not repeatedly retry failed authentication.
- Confirm the target before testing.
- Verify the protocol.
- Check the installed NetExec version.
- Review the exact error message.
- Keep testing within approved boundaries.

---

## 18. Practical Exercises

All exercises must be performed in an isolated lab or against explicitly authorized systems.

### Exercise 01 — Prepare the Assessment Environment

**Objective:** Build the assessment directory and record the environment.

Tasks:

1. Create the directory structure.
2. Record the NetExec version.
3. Identify the assessment workstation.
4. Record approved target addresses.
5. Document excluded targets.

Expected output:

```text
Assessment Workstation:
NetExec Version:
Authorized Targets:
Excluded Targets:
Assessment Window:
```

### Exercise 02 — Build a Target Inventory

**Objective:** Organize the in-scope systems.

Create a target inventory containing:

- Target ID.
- IP address.
- Hostname.
- Operating system.
- Owner.
- Scope status.

### Exercise 03 — Perform Service Discovery

**Objective:** Identify available assessment protocols.

Use an approved service-discovery process.

Example:

```bash
nmap -sV -p 22,445,389,636,1433,3389,5985,5986 <authorized_target_range>
```

Record the services found.

### Exercise 04 — Perform Initial SMB Enumeration

**Objective:** Collect basic host information.

```bash
nxc smb <authorized_target>
```

Record:

- Hostname.
- Domain.
- Operating system information.
- SMB signing information.
- Other relevant observations.

### Exercise 05 — Enumerate SMB Shares

**Objective:** Understand accessible resources.

```bash
nxc smb <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--shares
```

Record share names and access levels.

Do not download or modify files unless explicitly authorized.

### Exercise 06 — Perform LDAP Enumeration

**Objective:** Review directory information.

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--users
```

Repeat for groups:

```bash
nxc ldap <domain_controller_fqdn> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN" \
--groups
```

Document the information collected and its relevance.

### Exercise 07 — Review Remote Management Access

**Objective:** Assess approved WinRM and RDP access.

```bash
nxc winrm <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

```bash
nxc rdp <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

Record authentication and authorization observations separately.

### Exercise 08 — Review Database Access

**Objective:** Assess the supplied account's MSSQL access.

```bash
nxc mssql <authorized_target> \
-u "$USER" \
-p "$PASSWORD" \
-d "$DOMAIN"
```

Record the authentication result and any confirmed permission information.

### Exercise 09 — Review SSH Access

**Objective:** Assess approved Linux remote access.

```bash
nxc ssh <authorized_target> \
-u "$USER" \
-p "$PASSWORD"
```

Record the account identity and confirmed access level.

### Exercise 10 — Build a Multi-Protocol Matrix

**Objective:** Combine observations from the previous exercises.

| Target | Protocol | Service Status | Authentication | Authorization | Notes |
|---|---|---|---|---|---|
| | SMB | | | | |
| | LDAP | | | | |
| | WinRM | | | | |
| | MSSQL | | | | |
| | SSH | | | | |
| | RDP | | | | |

### Exercise 11 — Validate a Security Observation

Choose one observation from your lab.

Document:

1. Initial observation.
2. Supporting evidence.
3. Validation method.
4. Security impact.
5. Alternative explanations.
6. Recommended remediation.

### Exercise 12 — Produce the Final Report

Prepare an internal network assessment report using the template below.

---

## 19. Internal Network Assessment Report

```markdown
# Internal Network Security Assessment

## 1. Assessment Information

- Assessment Name:
- Organization:
- Assessor:
- Start Date:
- End Date:
- NetExec Version:

## 2. Scope

### In-Scope Targets

- Target:
- Target:
- Target:

### Excluded Targets

- Target:
- Target:

### Assessment Restrictions

- Approved Activities:
- Restricted Activities:
- Testing Window:

## 3. Environment

- Assessment Workstation:
- Network Segment:
- DNS Configuration:
- Authentication Context:

## 4. Service Discovery

| Target | Port | Service | Version | Status |
|---|---|---|---|---|
| | | | | |

## 5. Protocol Assessment

### SMB

- Host Information:
- Share Enumeration:
- Permissions:
- Observations:

### LDAP

- Domain Information:
- Users:
- Groups:
- Computers:
- Observations:

### WinRM

- Authentication:
- Authorization:
- Observations:

### MSSQL

- Authentication:
- Database Access:
- Permissions:
- Observations:

### SSH

- Authentication:
- Account:
- Privilege Level:
- Observations:

### RDP

- Authentication:
- NLA:
- Access Configuration:
- Observations:

## 6. Findings

### Finding 01

- Title:
- Affected Asset:
- Severity:
- Evidence:
- Impact:
- Recommendation:

## 7. Limitations

- Systems Not Assessed:
- Services Not Available:
- Testing Restrictions:
- Unverified Observations:

## 8. Recommendations

- Recommendation 01:
- Recommendation 02:
- Recommendation 03:

## 9. Conclusion

Summarize the assessment scope, major observations,
security implications, and recommended next steps.
```

---

## 20. Quick Reference

### Environment Preparation

```bash
nxc --version
nxc --help
```

### Protocol Help

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

### Initial Enumeration

```bash
nxc smb <authorized_target>
```

### SMB Shares

```bash
nxc smb <authorized_target> -u "$USER" -p "$PASSWORD" --shares
```

### LDAP Users

```bash
nxc ldap <domain_controller_fqdn> -u "$USER" -p "$PASSWORD" --users
```

### LDAP Groups

```bash
nxc ldap <domain_controller_fqdn> -u "$USER" -p "$PASSWORD" --groups
```

### WinRM

```bash
nxc winrm <authorized_target> -u "$USER" -p "$PASSWORD"
```

### MSSQL

```bash
nxc mssql <authorized_target> -u "$USER" -p "$PASSWORD"
```

### SSH

```bash
nxc ssh <authorized_target> -u "$USER" -p "$PASSWORD"
```

### RDP

```bash
nxc rdp <authorized_target> -u "$USER" -p "$PASSWORD"
```

### Save Output

```bash
nxc smb <authorized_target> -u "$USER" -p "$PASSWORD" --shares | tee smb-results.txt
```

---

## 21. Operational Security Checklist

```text
[ ] Written authorization obtained.
[ ] Assessment scope reviewed.
[ ] Excluded systems documented.
[ ] Testing window confirmed.
[ ] Account lockout policy understood.
[ ] Approved credentials prepared.
[ ] NetExec version recorded.
[ ] DNS configuration verified.
[ ] Target inventory prepared.
[ ] Service discovery completed.
[ ] Protocol selection verified.
[ ] Authentication attempts kept controlled.
[ ] Sensitive information handled securely.
[ ] Remote modifications avoided unless approved.
[ ] Evidence collected and timestamped.
[ ] Findings validated.
[ ] Report reviewed.
[ ] Assessment data stored securely.
```

---

## 22. Knowledge Check

1. What is the purpose of an internal network assessment?
2. Why must assessment scope be defined before testing?
3. What information belongs in a target inventory?
4. Why is service discovery useful before selecting a NetExec protocol?
5. What is the difference between service availability and authentication success?
6. Does successful authentication automatically mean administrative access?
7. What information can SMB enumeration reveal?
8. Why should share permissions be reviewed?
9. What types of information can LDAP provide?
10. Why should directory enumeration results be interpreted in context?
11. What does WinRM provide?
12. Why should remote management access be restricted?
13. What should be reviewed during an MSSQL assessment?
14. Why is SSH authentication success not proof of root access?
15. What is NLA in RDP?
16. Why should repeated authentication failures be avoided?
17. Why is multi-protocol assessment useful?
18. What makes an observation a reportable finding?
19. Why should evidence be timestamped?
20. What information belongs in the final assessment report?

---

## 23. References

- [NetExec Official Documentation](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Kali Linux — NetExec Tool Documentation](https://www.kali.org/tools/netexec/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)

---

**Lab 19 Complete — Internal Network Assessment**

**Next Lab:** `20_Active_Directory_Enumeration.md`

The next lab focuses on Active Directory enumeration, including domain controllers, users, groups, computers, directory relationships, and security-relevant configuration.