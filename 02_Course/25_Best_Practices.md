# 25 - Best Practices

> **NetExec Master Academy — Course 25**

---

## 1. Introduction

Using NetExec effectively requires more than knowing its commands and options.

A successful assessment depends on preparation, authorization, careful execution, evidence management, and accurate reporting.

Best practices help ensure that NetExec operations remain controlled, reproducible, and aligned with the assessment objectives.

In this lesson, we will examine:

- Assessment authorization and scope
- Target management
- Credential handling
- Authentication practices
- Responsible enumeration
- Remote execution considerations
- Module usage
- Performance management
- Logging and evidence management
- Database and workspace organization
- Operational documentation
- Common mistakes to avoid

The objective is to establish a consistent methodology for using NetExec in authorized security assessments.

---

## 2. Authorization and Assessment Scope

Before running NetExec, define which systems are included in the assessment.

Authorization determines what activities may be performed and which targets may be tested.

### 2.1 Define the Scope

An assessment scope should identify:

- Authorized IP addresses
- Authorized IP ranges
- Hostnames and domains
- Included network services
- Testing period
- Permitted assessment activities
- Restricted systems
- Emergency contact information

### 2.2 Example Scope

A hypothetical laboratory scope:

| Item | Example |
|---|---|
| Network | `192.0.2.0/24` |
| Domain | `lab.example.test` |
| Protocols | SMB, LDAP, WinRM |
| Assessment type | Internal security assessment |
| Credentials | Approved laboratory accounts |
| Environment | Isolated test network |

The example network uses documentation-only IP addressing.

### 2.3 Respect Scope Boundaries

Never assume that an accessible system is automatically authorized for testing.

For example, if the approved scope contains:

```text
192.0.2.10
192.0.2.20
```

Do not automatically expand the assessment to:

```text
192.0.2.0/24
```

The exact authorized scope must determine the targets used.

### 2.4 Rules of Engagement

Rules of engagement define how the assessment should be performed.

They may specify:

- Allowed authentication methods
- Permitted enumeration activities
- Restrictions on remote execution
- Credential testing limits
- Testing hours
- Data collection requirements
- Incident reporting procedures

### 2.5 Authorization Checklist

Before beginning an assessment, verify:

```text
[ ] Written authorization obtained
[ ] Target scope defined
[ ] Testing period confirmed
[ ] Permitted activities identified
[ ] Restricted systems documented
[ ] Approved credentials available
[ ] Evidence handling requirements understood
[ ] Emergency contact identified
```

---

## 3. Target Management

Correct target management reduces accidental testing outside the approved scope.

### 3.1 Use Explicit Target Definitions

Use specific IP addresses or approved target lists.

Example:

```bash
nxc smb <authorized_target>
```

For multiple explicitly authorized targets:

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

### 3.2 Use Target Files

NetExec supports target input from a file using `-tL`.

Example:

```bash
nxc smb -tL authorized_targets.txt
```

A target file can contain one target per line:

```text
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

This makes the target scope easier to review before execution.

### 3.3 Organize Targets by Environment

Separate target lists when working with different environments.

Example:

```text
targets/
├── laboratory.txt
├── development.txt
└── production-approved.txt
```

Do not mix unrelated environments without a clear reason.

### 3.4 Validate Target Lists

Before executing a command:

1. Review the target file.
2. Remove unauthorized entries.
3. Verify the intended environment.
4. Confirm the protocol.
5. Confirm that the assessment window is active.

### 3.5 Avoid Unnecessary Target Expansion

Do not expand a target list simply because a network range is reachable.

Keep every operation within the approved scope.

---

## 4. Credential Management

Credentials are sensitive assessment data.

Poor credential management can expose accounts and increase operational risk.

### 4.1 Use Approved Credentials

Use only credentials explicitly provided or approved for the assessment.

Avoid testing unrelated accounts.

### 4.2 Separate Domain and Local Authentication

Understand whether the account belongs to a domain or to the local target system.

Domain authentication example:

```bash
nxc smb <authorized_target> \
    -d <lab_domain> \
    -u <lab_username> \
    -p <lab_password>
```

Local authentication example:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --local-auth
```

Selecting the correct authentication context helps prevent unnecessary authentication failures.

### 4.3 Avoid Exposing Credentials

Avoid placing real credentials directly in:

- Public scripts
- Screenshots
- Shared command histories
- Public repositories
- Unprotected documentation

Use placeholders in educational examples.

For example:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

### 4.4 Use Credential Files Carefully

When credential files are required, verify their contents and access restrictions.

Do not include unrelated credentials in assessment files.

### 4.5 Understand Account Lockout Policies

Repeated authentication failures can trigger account lockout policies.

Before authentication testing, understand:

- Lockout threshold
- Observation window
- Lockout duration
- Approved testing limits

Do not assume that a low thread count or jitter setting guarantees that account lockouts will not occur.

### 4.6 Minimize Credential Collection

Collect only the credential material required by the assessment objectives.

If a finding can be demonstrated without extracting sensitive credential material, prefer the less intrusive method.

---

## 5. Authentication Best Practices

Authentication should be deliberate and controlled.

### 5.1 Validate the Authentication Context

Before testing, identify:

- Username
- Domain
- Local or domain account
- Authentication method
- Target service
- Approved testing limits

### 5.2 Test Only Required Protocols

Do not automatically test every available protocol with every credential.

Select protocols based on the assessment objectives and authorized scope.

### 5.3 Understand Authentication Success

Successful authentication does not necessarily mean administrative access.

For example:

```text
Authentication Successful
          |
          v
Permission Evaluation
          |
          v
Authorized Operations
```

Always distinguish between:

- Successful authentication
- Ordinary user access
- Administrative privileges
- Permission to perform a specific operation

### 5.4 Avoid Unnecessary Repeated Attempts

Do not repeatedly test known credentials without a clear purpose.

Record successful authentication results and use them according to the assessment plan.

---

## 6. Enumeration Best Practices

Enumeration should answer specific assessment questions.

Collecting everything available is not always necessary.

### 6.1 Start with Basic Information

Begin by identifying the service and collecting basic host information.

Example:

```bash
nxc smb <authorized_target>
```

Review the result before selecting additional enumeration options.

### 6.2 Use Focused Enumeration

For SMB share enumeration:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares
```

For LDAP user enumeration:

```bash
nxc ldap <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --users
```

For WinRM authentication verification:

```bash
nxc winrm <authorized_target> \
    -u <lab_username> \
    -p <lab_password>
```

Each operation should have a defined purpose.

### 6.3 Avoid Unnecessary Data Collection

Before running an enumeration command, ask:

1. What information is required?
2. Why is it relevant?
3. Is the operation authorized?
4. Is the information already available?
5. How will the result be documented?

### 6.4 Verify Important Findings

Do not treat every discovered item as a confirmed security issue.

Review the result and determine whether additional validation is required.

### 6.5 Respect Service Limitations

Enumeration may be restricted by:

- Permissions
- Directory policies
- Firewall rules
- Service configuration
- Network segmentation

A failed enumeration operation does not automatically indicate a vulnerability.

---

## 7. Remote Execution Best Practices

Remote execution can have a greater operational impact than basic enumeration.

It may create processes, services, scheduled tasks, or other changes on the target system, depending on the execution method.

### 7.1 Confirm Administrative Permissions

Before attempting remote execution, verify that the account has the required permissions.

Successful authentication alone is not sufficient.

### 7.2 Use Minimal Commands

When remote execution is explicitly authorized, use commands that are necessary for the assessment objective.

Example:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -x "whoami"
```

This is a simple identity verification command for an authorized laboratory system.

### 7.3 Understand Execution Methods

Different execution methods can interact with Windows services and management components differently.

Review the execution method and its potential impact before using it.

### 7.4 Avoid Unnecessary Changes

Do not modify:

- User accounts
- Group membership
- Services
- Scheduled tasks
- Security settings
- System configuration

unless the assessment explicitly authorizes the change.

### 7.5 Verify and Document Changes

If a permitted operation changes the target system:

1. Record the original state.
2. Record the executed command.
3. Record the resulting state.
4. Restore the original state when required.
5. Document any restoration limitations.

---

## 8. Module Usage Best Practices

NetExec modules extend protocol functionality.

Modules can perform additional enumeration and assessment operations.

### 8.1 Review Available Modules

Use:

```bash
nxc smb -L
```

This lists available SMB modules.

### 8.2 Review Module Options

Before executing a module, inspect its supported options.

Example:

```bash
nxc smb <authorized_target> -M <module_name> --options
```

### 8.3 Use Modules with a Defined Purpose

A module should be selected because it supports a specific assessment objective.

Avoid executing modules simply because they are available.

### 8.4 Review Module Behavior

Before execution, determine:

- What information the module collects
- Whether it performs remote operations
- Whether it changes system state
- Which permissions are required
- What output it produces

### 8.5 Verify Module Compatibility

Module availability and behavior may change between NetExec versions.

Use the installed version's module list and documentation.

---

## 9. Performance and Operational Control

Performance settings should balance execution time and system stability.

### 9.1 Use Appropriate Thread Counts

Start with conservative thread counts.

Increase concurrency only when authorized and when the environment can support it.

### 9.2 Configure Timeouts Carefully

Use an appropriate timeout for the network conditions.

A short timeout may cause valid operations to fail.

### 9.3 Use Jitter When Required

Jitter can introduce delays between authentication attempts.

It does not guarantee that authentication activity will avoid monitoring or account lockout policies.

### 9.4 Monitor Resource Consumption

Observe:

- CPU usage
- Memory usage
- Network utilization
- Target responsiveness
- Connection failures

### 9.5 Respect Testing Windows

Follow the agreed assessment schedule.

Stop operations when the authorized testing window ends.

---

## 10. Logging and Evidence Management

Evidence should be collected in a structured and reproducible way.

### 10.1 Enable Appropriate Logging

For a specific command:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log smb-assessment.log
```

For global logging, configure:

```ini
log_mode = True
```

in the NetExec configuration file.

### 10.2 Use Descriptive Filenames

Examples:

```text
smb-enumeration.log
ldap-users.log
winrm-authentication.log
mssql-assessment.log
```

### 10.3 Organize Evidence

A simple assessment structure:

```text
assessment/
├── authorization/
├── targets/
├── logs/
├── screenshots/
├── exports/
├── findings/
└── reports/
```

### 10.4 Preserve Original Evidence

Avoid modifying original evidence files.

If information must be redacted, create a separate copy.

### 10.5 Record Execution Context

For important operations, document:

- Date and time
- NetExec version
- Protocol
- Target
- Command
- Authentication context
- Result
- Evidence filename

### 10.6 Protect Sensitive Information

Logs and exports may contain sensitive information.

Use approved storage and sharing procedures.

Do not publish assessment data in public repositories.

---

## 11. Database and Workspace Organization

NetExec workspaces help separate assessment data.

### 11.1 Use Separate Workspaces

Create a workspace for a specific authorized engagement.

Example:

```text
workspace create laboratory
```

Select the intended workspace using the documented database interface.

### 11.2 Keep Engagements Separate

Avoid mixing data from different clients, laboratories, or assessment periods.

A clear workspace structure makes it easier to identify where information originated.

### 11.3 Review Stored Information

Use the database interface to inspect collected information.

Before exporting data, verify the active workspace.

### 11.4 Export Only Required Information

Do not export every available record automatically.

Select the information required for the assessment report.

### 11.5 Maintain Database Consistency

Avoid unnecessary database clearing or modification.

Keep important assessment records until they are no longer required under the applicable retention policy.

---

## 12. Reporting Best Practices

A technical assessment should produce understandable and verifiable results.

### 12.1 Separate Observations from Findings

An observation is something discovered during an operation.

A finding is a security-relevant issue supported by evidence and analysis.

Example:

| Observation | Potential Finding |
|---|---|
| A share is accessible | Sensitive information may be exposed through excessive share permissions |
| A user authenticates successfully | The account may have access beyond its intended role |
| SMB signing is not required | The environment may be exposed to certain relay-related risks, depending on other conditions |

Additional validation is required before classifying an observation as a confirmed vulnerability.

### 12.2 Include Supporting Evidence

Each finding should include:

- Finding title
- Affected system
- Description
- Evidence
- Security impact
- Risk level
- Recommended remediation

### 12.3 Avoid Unsupported Conclusions

Do not claim that a system is vulnerable solely because a command returned an unusual result.

Verify the condition and its impact.

### 12.4 Keep Reports Reproducible

Include enough technical information for another authorized reviewer to understand how the result was obtained.

---

## 13. Common Mistakes to Avoid

| Mistake | Why It Is a Problem | Better Practice |
|---|---|---|
| Testing outside the approved scope | Unauthorized activity | Validate targets before execution |
| Using excessive threads | Can increase system and network load | Start conservatively |
| Repeating failed authentication attempts | May trigger account lockouts | Verify credentials and policies |
| Confusing authentication with authorization | Can lead to incorrect privilege conclusions | Evaluate permissions separately |
| Running every module | Produces unnecessary activity | Select modules by objective |
| Collecting excessive data | Increases exposure of sensitive information | Minimize collection |
| Ignoring logs | Makes troubleshooting difficult | Preserve relevant execution records |
| Mixing workspaces | Creates assessment confusion | Separate engagements |
| Trusting every output without validation | Can produce incorrect findings | Verify important results |
| Sharing raw logs publicly | May expose sensitive data | Review and redact copies |

---

## 14. Recommended Assessment Workflow

A consistent workflow makes NetExec operations easier to manage.

### 14.1 Preparation

Before execution:

1. Confirm written authorization.
2. Define the target scope.
3. Review the rules of engagement.
4. Identify approved credentials.
5. Prepare target lists.
6. Create an appropriate workspace.
7. Define evidence storage.

### 14.2 Initial Discovery

Identify available services within the authorized scope.

Select the relevant NetExec protocol.

### 14.3 Authentication

Validate approved credentials using the required authentication context.

Record the results.

### 14.4 Enumeration

Perform focused enumeration based on the assessment objectives.

Avoid unnecessary collection.

### 14.5 Validation

Review important observations.

Perform only the additional validation permitted by the assessment.

### 14.6 Evidence Collection

Save relevant output and supporting evidence.

Protect sensitive information.

### 14.7 Reporting

Document confirmed findings, their impact, and recommended remediation.

### 14.8 Completion

Stop assessment operations at the end of the approved testing period.

Review evidence and follow the agreed data retention and cleanup procedures.

### 14.9 Workflow Diagram

```text
+---------------------------+
| Authorization and Scope   |
+---------------------------+
              |
              v
+---------------------------+
| Preparation and Workspace |
+---------------------------+
              |
              v
+---------------------------+
| Service Discovery         |
+---------------------------+
              |
              v
+---------------------------+
| Approved Authentication  |
+---------------------------+
              |
              v
+---------------------------+
| Focused Enumeration       |
+---------------------------+
              |
              v
+---------------------------+
| Finding Validation       |
+---------------------------+
              |
              v
+---------------------------+
| Evidence Collection       |
+---------------------------+
              |
              v
+---------------------------+
| Reporting and Review      |
+---------------------------+
              |
              v
+---------------------------+
| Assessment Completion     |
+---------------------------+
```

---

## 15. Practical Exercises

Complete the following exercises in an authorized laboratory.

### Exercise 1 — Define an Assessment Scope

Create a fictional laboratory assessment scope.

Include:

- Network range
- Authorized hosts
- Domain
- Protocols
- Testing period
- Permitted operations

Explain why scope definition is important.

### Exercise 2 — Prepare a Target List

Create:

```text
authorized_targets.txt
```

Add only explicitly authorized laboratory targets.

Review the file before using it.

### Exercise 3 — Perform Basic SMB Discovery

Run:

```bash
nxc smb <authorized_target>
```

Record the discovered host information.

### Exercise 4 — Perform Focused Enumeration

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --shares
```

Document the discovered shares and their permissions.

### Exercise 5 — Separate Authentication and Authorization

Use an approved laboratory account.

Determine whether successful authentication provides administrative permissions.

Explain the difference.

### Exercise 6 — Configure Logging

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --log smb-assessment.log
```

Review the resulting log and identify sensitive information that should not be shared publicly.

### Exercise 7 — Organize a Workspace

Open the NetExec database interface.

Create and select a workspace for the laboratory assessment.

Explain how separate workspaces improve data organization.

### Exercise 8 — Review a Module

List available SMB modules:

```bash
nxc smb -L
```

Select a module and inspect its options.

Do not execute modules that perform unauthorized or unnecessary operations.

### Exercise 9 — Prepare an Evidence Record

Create an evidence record containing:

- Operation
- Target
- Protocol
- Command
- Date and time
- Result
- Evidence filename

### Exercise 10 — Write a Finding

Use a verified laboratory observation.

Prepare a short finding containing:

- Title
- Description
- Affected system
- Evidence
- Impact
- Recommendation

Explain why an observation must be validated before it becomes a confirmed finding.

---

## 16. Knowledge Check

**1. What should be established before running NetExec against a system?**

A) Maximum thread count  
B) Written authorization and target scope  
C) Database export format  
D) Terminal theme  

**2. Why should target lists be reviewed before execution?**

A) To increase CPU usage  
B) To prevent operations outside the approved scope  
C) To disable authentication  
D) To change the NetExec version  

**3. What is the difference between authentication and authorization?**

A) They are identical  
B) Authentication verifies identity; authorization determines permitted actions  
C) Authentication determines network routes  
D) Authorization verifies DNS records  

**4. Why should unnecessary authentication attempts be avoided?**

A) They can trigger account lockout policies  
B) They automatically disable SMB  
C) They delete workspace data  
D) They change the target IP address  

**5. What is a good enumeration practice?**

A) Collect all available information regardless of purpose  
B) Use focused operations based on assessment objectives  
C) Execute every module  
D) Ignore permissions  

**6. What should be considered before remote execution?**

A) Only the terminal color  
B) Authorization, permissions, and potential target impact  
C) Only the log filename  
D) The number of saved workspaces  

**7. Why should assessment workspaces be separated?**

A) To mix all engagement data  
B) To organize information from different assessments  
C) To disable database functionality  
D) To avoid documenting results  

**8. What should be done before sharing a debug log?**

A) Publish it without review  
B) Review and remove sensitive information when necessary  
C) Delete all assessment evidence  
D) Rename the target system  

**9. When does an observation become a confirmed finding?**

A) Whenever NetExec displays a warning  
B) When the condition and its security relevance are sufficiently validated  
C) Whenever authentication succeeds  
D) Whenever a port is open  

**10. What is the main purpose of an assessment workflow?**

A) Maximize the number of commands  
B) Make assessment operations controlled, consistent, and reproducible  
C) Avoid evidence collection  
D) Skip authorization checks  

---

## 17. Key Takeaways

In this lesson, you learned:

- Why authorization and scope definition are essential.
- How to manage authorized target lists.
- How to handle credentials responsibly.
- How to distinguish authentication from authorization.
- How to perform focused enumeration.
- What to consider before remote execution.
- How to review and use NetExec modules.
- How to manage performance and operational impact.
- How to organize logs and evidence.
- How to separate assessment workspaces.
- How to prepare technical findings.
- How to avoid common operational mistakes.
- How to follow a consistent assessment workflow.

Effective NetExec usage requires technical knowledge and disciplined assessment practices. Every operation should have a clear purpose, remain within the approved scope, and produce results that can be reviewed and verified.

---

## 18. Next Lesson

In the next lesson, we will study **Real-World Workflows**.

Topics will include:

- Assessment preparation
- Network service discovery
- SMB assessment workflow
- Active Directory enumeration workflow
- Authentication validation
- Cross-protocol assessment
- Evidence collection
- Finding validation
- Reporting
- End-to-end laboratory scenarios

---

## 19. References

- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [NetExec — Installation and Configuration](https://www.netexec.wiki/getting-started/installation)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec — Database General Usage](https://www.netexec.wiki/getting-started/database)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>