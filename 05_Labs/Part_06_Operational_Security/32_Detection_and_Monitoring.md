# Lab 32 — Detection and Monitoring

## 1. Lab Overview

Understanding how security tools are detected is an important part of operational security.

NetExec communicates with remote services to perform enumeration, authentication validation, and other authorized assessment activities. These interactions can generate events in Windows Security logs, domain controller logs, endpoint telemetry, network monitoring systems, and SIEM platforms.

This lab approaches NetExec from the defensive perspective.

You will investigate:

- How network enumeration appears in monitoring systems.
- Which Windows events are relevant to authentication monitoring.
- How SMB and Active Directory activity can be investigated.
- How endpoint and network telemetry complement each other.
- How to build basic detection hypotheses.
- How to distinguish legitimate administration from suspicious activity.
- How to document and investigate security alerts.

> **Important:** A single Windows event does not prove that NetExec was used. Detection should rely on correlated evidence, context, and behavior rather than a single event ID or signature.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Identify log sources relevant to NetExec-related activity.
2. Understand important Windows Security event IDs.
3. Recognize authentication patterns.
4. Investigate SMB access events.
5. Understand Active Directory monitoring sources.
6. Correlate endpoint and network telemetry.
7. Develop basic detection hypotheses.
8. Investigate potential false positives.
9. Document findings in a defensive security report.

---

## 3. Understanding the Detection Surface

NetExec activity may be visible in several security monitoring layers.

### 3.1 Monitoring Layers

| Layer | Data Source | What It Can Reveal |
|---|---|---|
| Network | Firewall logs | Source, destination, ports, connection patterns |
| Network | IDS/IPS | Suspicious protocol behavior and signatures |
| Endpoint | Windows Security logs | Authentication and resource access events |
| Endpoint | Sysmon | Process and network telemetry, when configured |
| Endpoint | EDR | Process behavior, network activity, identity context |
| Active Directory | Domain Controller logs | Authentication and directory-related activity |
| SIEM | Centralized event collection | Correlated activity across multiple systems |

### 3.2 Example Activity Flow

```text
Assessment Workstation
        |
        | Network connection
        v
Target Windows Server
        |
        +---- Security Event Log
        |
        +---- SMB Service Events
        |
        +---- Authentication Events
        |
        v
Centralized Log Collection
        |
        v
SIEM / Security Monitoring
        |
        v
Alert Investigation
```

The visibility of each activity depends on the operating system, audit policy, service configuration, and monitoring infrastructure.

---

## 4. Windows Security Event Monitoring

Windows Security logs provide important information about authentication, account management, and access to protected resources.

### 4.1 Important Authentication Events

| Event ID | Description | Monitoring Purpose |
|---:|---|---|
| 4624 | Successful account logon | Identify successful authentication |
| 4625 | Failed account logon | Investigate authentication failures |
| 4634 | Account logged off | Track session termination |
| 4647 | User initiated logoff | Track user-initiated logoff |
| 4648 | Logon attempted using explicit credentials | Investigate explicit credential use |
| 4672 | Special privileges assigned to a new logon | Identify privileged logon sessions |

Microsoft documents these events as part of Windows security auditing. Their presence depends on the relevant audit configuration.

Reference: [Microsoft — Appendix L: Events to Monitor](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)

### 4.2 Event 4624 — Successful Logon

Event 4624 records a successful logon.

Important fields include:

- Account name.
- Account domain.
- Logon type.
- Source network address, when available.
- Workstation name, when available.
- Authentication package.

Some useful logon types:

| Logon Type | Description |
|---:|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 4 | Batch logon |
| 5 | Service logon |
| 10 | RemoteInteractive logon |

A network-based SMB access commonly produces a network logon event on the system hosting the accessed resource.

Do not assume that every Event 4624 represents suspicious activity. Administrative tools, scheduled tasks, applications, and normal users can generate the same event.

### 4.3 Event 4625 — Failed Logon

Event 4625 records an unsuccessful logon attempt.

Useful investigation fields:

- Account name.
- Failure reason.
- Status and substatus.
- Logon type.
- Source network address.
- Workstation name.

Potential investigation scenarios:

- Repeated failures from one source.
- Failures against multiple accounts.
- Failures followed by successful authentication.
- Unexpected authentication attempts outside normal working hours.

A single failure is not sufficient evidence of password spraying or malicious activity.

### 4.4 Event 4648 — Explicit Credentials

Event 4648 indicates that a logon was attempted using explicit credentials.

This event can be useful when investigating applications or processes that use credentials different from the currently logged-on user.

It does not uniquely identify NetExec or any other specific security tool.

### 4.5 Event 4672 — Special Privileges

Event 4672 indicates that special privileges were assigned to a new logon.

This event can help identify privileged sessions.

However, it should be correlated with:

- Account identity.
- Logon ID.
- Source address.
- Logon time.
- Expected administrative activity.

---

## 5. SMB Monitoring

SMB is an important monitoring area because it is frequently used for file sharing and Windows administration.

### 5.1 Relevant Events

| Event ID | Description | Monitoring Purpose |
|---:|---|---|
| 5140 | Network share object accessed | Identify share access |
| 5145 | Detailed network share check | Investigate share-level access checks |

These events require the relevant auditing configuration. They may not be present in every environment.

Reference: [Microsoft — Advanced Audit Policy Configuration](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)

### 5.2 Event 5140

Event 5140 indicates that a network share was accessed.

Investigate:

- Account name.
- Source address.
- Share name.
- Access time.
- Whether the access was expected.

Example investigation:

```text
Event ID: 5140
Account: LAB\student
Source Address: 192.0.2.50
Share Name: \\*\Shared
Time: 2026-12-02 14:30:00
```

The values above are illustrative only.

### 5.3 Event 5145

Event 5145 provides more detailed information about a network share access check.

It can help analysts understand which access rights were requested for a shared resource.

Interpret the event in context. An access check does not necessarily mean that a file was successfully read or modified.

### 5.4 SMB Monitoring Questions

When investigating SMB activity, ask:

1. Which source address initiated the connection?
2. Which destination server was accessed?
3. Which account was used?
4. Which share was accessed?
5. What access was requested?
6. Was the activity expected?
7. Were there related authentication events?
8. Did the activity occur across multiple hosts?

---

## 6. Active Directory Monitoring

Active Directory environments generate authentication and directory service events that can help identify unusual activity.

### 6.1 Important Domain Controller Events

| Event ID | Description | Investigation Focus |
|---:|---|---|
| 4768 | Kerberos authentication ticket requested | Authentication activity |
| 4769 | Kerberos service ticket requested | Service access patterns |
| 4771 | Kerberos pre-authentication failed | Authentication failures |
| 4776 | Domain controller attempted to validate credentials | Credential validation |
| 4720 | User account created | Account management |
| 4722 | User account enabled | Account management |
| 4724 | Password reset attempt | Account security |
| 4728 | Member added to a global security group | Group membership changes |
| 4732 | Member added to a local security group | Group membership changes |
| 5136 | Directory object modified | Directory changes |

These event IDs are useful monitoring references, not proof that a particular NetExec command was executed.

References:

- [Microsoft — Events to Monitor](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [Microsoft — Active Directory Domain Services Audit Events](https://learn.microsoft.com/en-us/entra/identity/domain-services/security-audit-events)

### 6.2 Event 4768

Event 4768 is generated when a Kerberos authentication ticket is requested.

Investigate:

- Account name.
- Client address.
- Ticket encryption information.
- Result status.
- Time of the request.

### 6.3 Event 4769

Event 4769 is generated when a Kerberos service ticket is requested.

This can help analysts understand which services accounts are accessing.

For example, unusual service-ticket activity may deserve investigation when it differs significantly from an account's normal behavior.

### 6.4 Event 4776

Event 4776 records an attempt by a computer to validate account credentials using NTLM.

This event can be useful when investigating NTLM authentication patterns.

It does not necessarily identify the originating application. Correlate it with endpoint and network records where available.

### 6.5 Directory Changes

Events such as 4720, 4728, 4732, and 5136 can help identify account and directory modifications.

These events are especially relevant when an assessment involves authorized administrative changes.

For a read-only enumeration exercise, do not expect every directory change event to appear. Enumeration and directory modification are different activities.

---

## 7. Endpoint Monitoring

Network logs show communication between systems. Endpoint telemetry can provide additional information about which processes generated that communication.

### 7.1 Sysmon

Sysmon is a Windows system service and driver that records detailed system activity when configured.

Relevant event types include:

| Sysmon Event ID | Description |
|---:|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image loaded |
| 11 | File created |
| 22 | DNS query |

The availability and detail of these events depend on the Sysmon configuration.

Reference: [Microsoft Sysinternals — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

### 7.2 Process Creation

Event ID 1 can provide:

- Process image.
- Process command line, when configured.
- Parent process.
- User context.
- Process identifiers.
- Hash information, when configured.

This can help identify whether an approved assessment workstation launched a known NetExec installation.

However, the target Windows server may not have direct visibility into the remote process running NetExec.

### 7.3 Network Connection Events

Sysmon Event ID 3 can record network connections.

Useful fields may include:

- Source process.
- Source address.
- Destination address.
- Destination port.
- Protocol.

A connection to TCP port 445 is not sufficient to conclude that NetExec was used. Normal Windows file sharing and administrative activity also use SMB.

### 7.4 EDR Monitoring

Endpoint Detection and Response platforms can combine:

- Process telemetry.
- Network activity.
- User identity.
- File activity.
- Security alerts.
- Behavioral analytics.

An EDR investigation should consider the full process and network context rather than relying on a single alert.

---

## 8. Network Monitoring

Network monitoring provides visibility into traffic patterns independently of endpoint logging.

### 8.1 Useful Network Fields

| Field | Purpose |
|---|---|
| Source IP | Identify the originating system |
| Destination IP | Identify the target |
| Source port | Identify the client-side port |
| Destination port | Identify the service |
| Protocol | Identify TCP or UDP |
| Timestamp | Correlate activity |
| Connection duration | Understand session behavior |
| Bytes transferred | Estimate communication volume |

### 8.2 Common Ports to Monitor

| Port | Service | Monitoring Context |
|---:|---|---|
| 22 | SSH | Remote access |
| 139 | NetBIOS Session Service | SMB-related communication |
| 445 | SMB | File sharing and remote administration |
| 389 | LDAP | Directory communication |
| 636 | LDAPS | Encrypted directory communication |
| 1433 | MSSQL | Database access |
| 3389 | RDP | Remote desktop |
| 5985 | WinRM HTTP | Remote management |
| 5986 | WinRM HTTPS | Encrypted remote management |

### 8.3 Network Monitoring Considerations

- Identify unexpected source-to-destination relationships.
- Compare traffic against approved administrative systems.
- Investigate unusual access times.
- Correlate connections with authentication records.
- Consider encrypted traffic limitations.
- Avoid treating a port connection as proof of a specific tool.

---

## 9. Building Detection Hypotheses

A detection hypothesis describes a behavior that may indicate suspicious activity and identifies the telemetry needed to investigate it.

### 9.1 Hypothesis 1 — Unusual SMB Access

**Scenario:** A workstation accesses multiple Windows servers over SMB within a short period.

Potential data sources:

- Firewall or network flow logs.
- Security Event 4624.
- Security Event 5140.
- Security Event 5145.
- Endpoint telemetry.

Investigation questions:

- Is the source an approved administration workstation?
- Is the account authorized to access these servers?
- Are the accessed shares expected?
- Does the activity match normal operational behavior?

### 9.2 Hypothesis 2 — Unexpected Authentication Failures

**Scenario:** A source generates failed authentication events against multiple accounts.

Potential data sources:

- Security Event 4625.
- Domain Controller authentication events.
- Firewall logs.
- EDR telemetry.

Investigation questions:

- Are the failures concentrated on one target?
- Are multiple accounts involved?
- Is the source expected?
- Did any successful authentication follow?
- Could an application or service explain the behavior?

### 9.3 Hypothesis 3 — Unusual LDAP Activity

**Scenario:** A workstation performs directory queries outside normal administrative patterns.

Potential data sources:

- Domain Controller logs.
- Directory Service auditing, where configured.
- Network telemetry.
- Endpoint telemetry.
- EDR records.

Investigation questions:

- Which source initiated the queries?
- Was the source expected to perform directory administration?
- Which account was used?
- Is the activity consistent with normal directory clients?

Not all LDAP queries generate a corresponding Windows Security event. Visibility depends on the auditing configuration and available telemetry.

### 9.4 Hypothesis 4 — Unexpected Remote Management

**Scenario:** A workstation establishes WinRM or RDP connections to multiple servers.

Potential data sources:

- Network flow logs.
- Security Event 4624.
- Remote management service logs.
- RDP-related events.
- EDR telemetry.

Investigation questions:

- Is the source approved?
- Is the account authorized?
- Are the destination systems within the expected administration scope?
- Was the connection successful?
- Is there evidence of an interactive or remote management session?

---

## 10. Detection Correlation

A reliable investigation combines multiple data sources.

### 10.1 Example Correlation

Consider this illustrative sequence:

```text
14:30:00 — Source connects to target TCP/445
14:30:01 — Target records successful network logon
14:30:03 — Target records network share access
14:30:10 — Additional SMB activity observed
```

Possible interpretation:

The sequence is consistent with SMB-based access.

It does not establish that NetExec was used. The same pattern could be generated by other SMB clients or administrative tools.

### 10.2 Correlation Table

| Source | Event | Useful Context |
|---|---|---|
| Firewall | TCP/445 connection | Source and destination |
| Security log | 4624 | Account and logon type |
| Security log | 5140 | Share access |
| Security log | 5145 | Access check details |
| Sysmon | Event 3 | Process-associated network connection |
| EDR | Process and network telemetry | Endpoint behavior |

### 10.3 Correlation Principles

1. Normalize timestamps.
2. Account for clock differences.
3. Use source and destination addresses.
4. Correlate account names and logon IDs.
5. Consider the audit configuration.
6. Check for legitimate administrative activity.
7. Preserve the original event records.
8. Document uncertainty.

---

## 11. Basic Windows Event Investigation

The following examples are for defensive investigation on a Windows system where you have administrative or authorized log access.

### 11.1 Open Event Viewer

Run:

```powershell
eventvwr.msc
```

Navigate to:

```text
Windows Logs
└── Security
```

Filter for relevant event IDs.

### 11.2 Query Event 4624

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
} -MaxEvents 20
```

### 11.3 Query Event 4625

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 20
```

### 11.4 Query SMB Access Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 5140, 5145
} -MaxEvents 20
```

These commands retrieve recent matching events. They do not enable auditing or guarantee that the requested event types exist.

### 11.5 Query Event 4769

On a domain controller with the relevant audit records:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4769
} -MaxEvents 20
```

### 11.6 Review Event Details

Use:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 5 | Format-List *
```

Review the event's XML or structured properties when additional fields are needed.

---

## 12. Audit Policy and Visibility

A detection system cannot report an event that was never collected or generated.

### 12.1 Check Audit Policy

On an authorized Windows lab machine:

```powershell
auditpol /get /category:*
```

This displays the current audit policy configuration.

### 12.2 Important Audit Categories

| Category | Monitoring Purpose |
|---|---|
| Logon/Logoff | Authentication and session activity |
| Account Logon | Credential validation |
| Account Management | User and group changes |
| Object Access | Access to files, shares, and other objects |
| DS Access | Active Directory object activity |
| Policy Change | Security policy changes |
| Detailed Tracking | Process-related activity |

### 12.3 Audit Configuration Considerations

- Audit policies should be designed for the environment.
- Enable only the auditing needed to satisfy monitoring and compliance requirements.
- Consider log volume and storage capacity.
- Verify that events are actually reaching the collection platform.
- Monitor audit configuration changes.
- Avoid changing production policies without approval.

Reference: [Microsoft — Advanced Audit Policy Configuration](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)

---

## 13. False Positives and Context

Detection rules can generate alerts for legitimate administrative activity.

### 13.1 Common Legitimate Sources

- System administrators.
- Vulnerability scanners.
- Asset inventory tools.
- Backup software.
- Monitoring agents.
- Configuration management platforms.
- Approved penetration testing systems.

### 13.2 Investigation Checklist

Before classifying activity as malicious:

- [ ] Verify the source address.
- [ ] Identify the account.
- [ ] Check the destination host.
- [ ] Review the event timestamp.
- [ ] Examine the logon type.
- [ ] Review related network events.
- [ ] Check approved administrative activity.
- [ ] Correlate endpoint telemetry.
- [ ] Record missing telemetry.
- [ ] Document the final reasoning.

### 13.3 Avoid Overclassification

A single failed authentication does not prove password spraying.

A connection to port 445 does not prove NetExec usage.

An LDAP query does not automatically indicate directory reconnaissance.

A successful network logon does not prove administrative privileges.

Detection conclusions must be supported by evidence.

---

## 14. Practical Exercises

All exercises should be performed in a controlled environment with authorized log access.

### Exercise 1 — Authentication Event Review

Retrieve recent Event 4624 and Event 4625 records.

Tasks:

- Identify account names.
- Review logon types.
- Identify source addresses when available.
- Compare successful and failed events.

**Expected Output:** An authentication event summary.

### Exercise 2 — SMB Access Investigation

Retrieve Event 5140 and Event 5145 records where auditing is enabled.

Tasks:

- Identify accessed shares.
- Record source addresses.
- Identify the account.
- Review requested access information.
- Document whether the activity was expected.

**Expected Output:** An SMB access investigation record.

### Exercise 3 — Active Directory Event Review

On an authorized domain controller, inspect relevant authentication events.

Tasks:

- Review Event 4768.
- Review Event 4769.
- Review Event 4776.
- Record available account and source information.
- Explain any missing data.

**Expected Output:** A domain authentication monitoring summary.

### Exercise 4 — Network and Endpoint Correlation

Use available firewall, Sysmon, or EDR telemetry.

Tasks:

- Identify a network connection.
- Find related endpoint information.
- Correlate timestamps.
- Determine whether the activity can be attributed to a known process.

**Expected Output:** A correlation table.

### Exercise 5 — Detection Hypothesis

Choose one scenario:

- Unexpected SMB access.
- Unusual authentication failures.
- Unexpected LDAP activity.
- Unexpected remote management.

Tasks:

- Define the behavior.
- Identify required log sources.
- Define the investigation fields.
- Describe legitimate explanations.
- Document the limitations.

**Expected Output:** A basic detection hypothesis.

### Exercise 6 — Final Investigation

Create a short investigation report using multiple event sources.

Tasks:

- Establish a timeline.
- Correlate authentication and network events.
- Identify relevant accounts and hosts.
- Separate observations from interpretations.
- State whether evidence is sufficient for attribution.

**Expected Output:** A defensive investigation report.

---

## 15. Detection Investigation Report Template

```markdown
# Detection and Monitoring Investigation

## Case Information

- Case ID:
- Analyst:
- Date:
- Environment:
- Related Assessment:

## Alert Summary

<Describe the activity that triggered the investigation.>

## Scope

- Source systems:
- Destination systems:
- Relevant accounts:
- Time window:

## Data Sources

| Source | Event / Record | Available |
|---|---|---|
| Windows Security | 4624 | |
| Windows Security | 4625 | |
| Windows Security | 5140 | |
| Windows Security | 5145 | |
| Domain Controller | 4768 / 4769 | |
| Sysmon | Event 1 / 3 | |
| Firewall | Network connections | |
| EDR | Process and network telemetry | |

## Timeline

| Timestamp | Source | Event | Observation |
|---|---|---|---|
| | | | |
| | | | |

## Analysis

### Observed Facts

- 

### Correlated Evidence

- 

### Alternative Explanations

- 

### Missing Telemetry

- 

## Conclusion

<Supported conclusion based on available evidence.>

## Recommendations

- 

## Limitations

- 
```

---

## 16. Best Practices

### Monitoring

- Collect authentication events from important systems.
- Monitor SMB access on sensitive servers.
- Collect domain controller security events.
- Maintain endpoint telemetry where appropriate.
- Monitor remote management activity.
- Centralize logs when possible.

### Detection Engineering

- Use behavioral context.
- Correlate events across multiple sources.
- Establish baselines for normal administration.
- Tune alerts to reduce false positives.
- Document the logic behind detection rules.
- Test detection coverage in an authorized environment.

### Investigation

- Preserve original event records.
- Normalize timestamps.
- Identify the account and source system.
- Distinguish authentication from authorization.
- Record missing or incomplete telemetry.
- Avoid attributing activity to a specific tool without supporting evidence.

---

## 17. Knowledge Check

1. Which Windows event records a successful logon?
2. Which event records a failed logon?
3. What does Event 5140 indicate?
4. What additional information can Event 5145 provide?
5. What is the purpose of Event 4769?
6. What does Sysmon Event 3 record?
7. Does an SMB connection prove that NetExec was used?
8. Why should Event 4624 be reviewed alongside network telemetry?
9. What is a false positive?
10. Why is audit policy important for detection?
11. Why should multiple log sources be correlated?
12. What should an analyst do when the available evidence is insufficient?

### Suggested Answers

1. Event 4624.
2. Event 4625.
3. A network share object was accessed.
4. Detailed information about a network share access check.
5. It records a Kerberos service ticket request.
6. Network connection activity, when configured.
7. No. Many applications and administrative tools use SMB.
8. To establish additional context about the source, account, and activity.
9. A legitimate activity incorrectly classified as suspicious.
10. It determines which events are generated and available for investigation.
11. To improve context and reduce unsupported conclusions.
12. Document the uncertainty and avoid making unsupported claims.

---

## 18. Completion Checklist

### Windows Monitoring

- [ ] Understand Event 4624.
- [ ] Understand Event 4625.
- [ ] Understand Event 4648.
- [ ] Understand Event 4672.
- [ ] Understand Events 5140 and 5145.

### Active Directory Monitoring

- [ ] Understand Event 4768.
- [ ] Understand Event 4769.
- [ ] Understand Event 4776.
- [ ] Understand relevant account management events.
- [ ] Understand directory auditing limitations.

### Endpoint and Network Monitoring

- [ ] Understand Sysmon Event 1.
- [ ] Understand Sysmon Event 3.
- [ ] Identify useful network telemetry fields.
- [ ] Understand EDR context.

### Investigation

- [ ] Retrieve relevant Windows events.
- [ ] Correlate multiple log sources.
- [ ] Identify potential false positives.
- [ ] Write a detection hypothesis.
- [ ] Complete an investigation report.

---

## 19. Quick Reference

| Activity | Relevant Event / Source |
|---|---|
| Successful logon | Security 4624 |
| Failed logon | Security 4625 |
| Explicit credentials | Security 4648 |
| Special privileges | Security 4672 |
| SMB share access | Security 5140 |
| Detailed SMB access check | Security 5145 |
| Kerberos authentication ticket | Security 4768 |
| Kerberos service ticket | Security 4769 |
| NTLM credential validation | Security 4776 |
| Process creation | Sysmon 1 |
| Network connection | Sysmon 3 |
| User account creation | Security 4720 |
| Group membership change | Security 4728 / 4732 |
| Directory object modification | Security 5136 |

Event generation depends on the relevant audit configuration and system role.

---

## 20. References

- [Microsoft — Appendix L: Events to Monitor](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [Microsoft — Advanced Audit Policy Configuration](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- [Microsoft — Audit Logon Events](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/basic-audit-logon-events)
- [Microsoft Sysinternals — Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Microsoft Sentinel — Windows Security Event Reference](https://learn.microsoft.com/en-us/azure/sentinel/windows-security-event-id-reference)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

---

## 21. Lab Completion

You have completed this lab when you can identify relevant Windows and network telemetry, investigate authentication and SMB activity, correlate events, and document findings without making unsupported attribution claims.

**Key takeaway:** Effective detection is based on visibility, context, and correlation. Knowing which events exist is only the beginning; understanding what they prove—and what they do not prove—is the real skill.