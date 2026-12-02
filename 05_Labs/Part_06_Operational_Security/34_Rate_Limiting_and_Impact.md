# Lab 34 — Rate Limiting and Impact

## 1. Lab Overview

Network security assessments must be performed in a controlled manner.

Even legitimate enumeration and authentication validation can generate significant network traffic, increase service load, trigger security alerts, or affect business operations.

NetExec can interact with multiple hosts and protocols. The impact of these operations depends on:

- Number of targets.
- Selected protocol.
- Network latency.
- Service capacity.
- Authentication behavior.
- Enumeration depth.
- Concurrency.
- Monitoring and security controls.

This lab focuses on controlling assessment impact and maintaining operational stability.

Topics include:

- Rate limiting fundamentals.
- Concurrency and parallel execution.
- Network and service impact.
- Authentication-related risks.
- Assessment scope management.
- Controlled testing procedures.
- Monitoring and response.
- Impact reporting.

> **Safety boundary:** This lab focuses on reducing operational impact. It does not provide instructions for bypassing rate limits, evading security monitoring, or overwhelming services.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Explain rate limiting and concurrency.
2. Identify factors that influence assessment impact.
3. Understand the risks of large target lists.
4. Recognize authentication-related operational risks.
5. Plan controlled enumeration activities.
6. Monitor service availability during testing.
7. Establish stop conditions.
8. Document operational impact.
9. Prepare a safe assessment execution plan.

---

## 3. Rate Limiting Fundamentals

### 3.1 What Is Rate Limiting?

Rate limiting controls how frequently requests or operations are performed.

It can be applied at different levels:

- Application.
- Network service.
- Authentication provider.
- API gateway.
- Firewall.
- Security monitoring platform.

For security assessments, rate limiting helps prevent unnecessary load and reduces the likelihood of disrupting systems.

### 3.2 Example

Consider an assessment involving 100 authorized hosts.

Two approaches may produce different operational effects:

| Approach | Execution Style | Potential Impact |
|---|---|---|
| Controlled | Small batches with observation periods | Easier to monitor |
| Uncontrolled | Large simultaneous workload | Higher resource and monitoring impact |

The goal is not to complete the assessment as quickly as possible. The goal is to obtain reliable results without causing unnecessary disruption.

### 3.3 Why Rate Control Matters

Uncontrolled execution may cause:

- High network traffic.
- Increased CPU usage.
- Increased memory consumption.
- Service response delays.
- Authentication failures.
- Account lockouts.
- Security alerts.
- Incomplete or unreliable results.

---

## 4. Concurrency and Parallel Execution

### 4.1 What Is Concurrency?

Concurrency means performing multiple operations during overlapping periods.

For example, a security assessment may communicate with several hosts at the same time.

### 4.2 Concurrency vs. Sequential Execution

<escape>```text
Sequential:
Host A → Host B → Host C → Host D

Concurrent:
Host A ─┐
Host B ─┼── Operations overlap
Host C ─┤
Host D ─┘
```</escape>

Concurrency can reduce total execution time, but it can also increase resource consumption.

### 4.3 Factors Affecting Concurrency

| Factor | Impact |
|---|---|
| Number of targets | More hosts may increase total activity |
| Network bandwidth | Limits communication capacity |
| Target capacity | Limits how much traffic a service can handle |
| Protocol behavior | Different protocols have different overhead |
| Authentication backend | Domain controllers may process additional requests |
| Network latency | Influences operation duration |
| Security monitoring | May generate additional alerts |

### 4.4 Recommended Approach

For a new assessment:

1. Start with a small, approved target set.
2. Observe service behavior.
3. Review network and endpoint telemetry.
4. Confirm that the workload is acceptable.
5. Expand only when the environment remains stable.
6. Stop if unexpected impact occurs.

Do not assume that a concurrency setting suitable for one network is appropriate for another.

---

## 5. Target Scope and Workload Planning

A well-defined scope reduces unnecessary activity.

### 5.1 Scope Definition

Before running NetExec, document:

- Authorized IP addresses.
- Authorized network ranges.
- Excluded systems.
- Permitted protocols.
- Approved accounts.
- Testing window.
- Maximum acceptable impact.
- Emergency contact.

### 5.2 Example Scope

```text
Assessment:
Internal Network Lab

Authorized Target:
192.0.2.10

Authorized Range:
192.0.2.0/28

Allowed Protocols:
SMB, LDAP, SSH

Excluded Systems:
192.0.2.14
192.0.2.15

Testing Window:
09:00–17:00

Maximum Impact:
No intentional service disruption
```

The addresses above are documentation examples only.

### 5.3 Scope Validation

Before execution, verify:

- The target belongs to the approved range.
- The target is not excluded.
- The protocol is permitted.
- The activity is allowed by the engagement rules.
- The assessment is being performed during the approved window.

---

## 6. NetExec Workload Considerations

NetExec provides protocol-specific functionality. The exact options and defaults may differ between releases.

Always inspect the installed version:

```bash
nxc --version
```

Review the selected protocol's help:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc ssh --help
nxc mssql --help
nxc rdp --help
```

### 6.1 Target Count

A command targeting one host has a different operational profile from a command targeting a large network range.

Example of a single-host validation:

```bash
nxc smb <authorized_target>
```

Example of an approved range:

```bash
nxc smb <authorized_target_range>
```

Use the smallest target scope that satisfies the assessment objective.

### 6.2 Enumeration Depth

Different operations can produce different workloads.

| Activity | General Consideration |
|---|---|
| Basic service validation | Usually limited to connection and protocol checks |
| Host information collection | Additional service interaction |
| Share enumeration | Additional resource queries |
| User enumeration | Directory or account-related queries |
| Group enumeration | Additional identity information |
| Module execution | Depends on module implementation |

The actual impact depends on the protocol, target, configuration, and implementation.

### 6.3 Module Execution

Before using a module:

1. Identify what it does.
2. Review its documentation.
3. Inspect required options.
4. Understand whether it performs read or write operations.
5. Confirm that the activity is within scope.
6. Estimate its operational impact.

Inspect available modules:

```bash
nxc smb -L
```

Inspect a module's options:

```bash
nxc smb -M <module_name> --options
```

Do not execute an unfamiliar module against production systems without explicit approval.

---

## 7. Authentication-Related Impact

Authentication operations require special care because they can affect account availability.

### 7.1 Account Lockout

Repeated failed authentication attempts may trigger account lockout policies.

Potential consequences:

- User account becomes unavailable.
- Service account authentication fails.
- Administrative access is interrupted.
- Business applications lose access to dependent services.

### 7.2 Safe Authentication Validation

Use this procedure:

1. Confirm the account is authorized.
2. Confirm the target and protocol.
3. Verify the account context.
4. Understand the lockout policy.
5. Perform only the approved validation.
6. Stop after unexpected failures.
7. Record the result.

### 7.3 Authentication Risk Table

| Risk | Potential Consequence | Mitigation |
|---|---|---|
| Incorrect credentials | Failed authentication | Verify supplied credentials |
| Repeated failures | Account lockout | Avoid unnecessary retries |
| Wrong domain context | Unexpected authentication behavior | Confirm account authority |
| Service account testing | Service disruption | Obtain explicit approval |
| Credential exposure | Security incident | Use secure secret handling |

### 7.4 Important Principle

Do not treat authentication testing as a harmless operation.

A valid account may support critical business processes. Testing it without understanding its role can cause operational disruption.

---

## 8. Network and Service Impact

### 8.1 Network Impact

Assessment activity may affect:

- Bandwidth utilization.
- Firewall connection tracking.
- Network device CPU.
- Intrusion detection systems.
- VPN capacity.
- Network latency.

### 8.2 Service Impact

Target systems may experience:

- Increased connection counts.
- Additional authentication processing.
- Increased directory query volume.
- Additional database connections.
- Increased logging volume.

### 8.3 Protocol-Specific Considerations

| Protocol | Operational Consideration |
|---|---|
| SMB | Share access and authentication activity |
| LDAP | Directory query processing |
| WinRM | Remote management service activity |
| SSH | Remote session and authentication handling |
| MSSQL | Database connection and query processing |
| RDP | Remote desktop authentication and session handling |

A protocol's operational impact depends on the specific command and service configuration.

---

## 9. Monitoring Assessment Impact

An assessment should be monitored while it is running.

### 9.1 Network Monitoring

Useful metrics include:

- Network throughput.
- Connection count.
- Packet loss.
- Latency.
- Firewall events.
- Service availability.

### 9.2 Endpoint Monitoring

Useful metrics include:

- CPU utilization.
- Memory utilization.
- Disk activity.
- Service health.
- Authentication events.
- Security alerts.

### 9.3 Linux Monitoring

On an authorized Linux assessment workstation:

```bash
uptime
```

Displays system load averages.

```bash
free -h
```

Displays memory usage.

```bash
top
```

Provides a live process and resource overview.

```bash
ip -s link
```

Displays network interface statistics.

### 9.4 Windows Monitoring

On an authorized Windows system:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
```

Displays CPU utilization.

```powershell
Get-Counter '\Memory\Available MBytes'
```

Displays available memory.

```powershell
Get-NetAdapterStatistics
```

Displays network adapter statistics.

These commands provide general system visibility. They do not independently establish that NetExec caused a resource change.

---

## 10. Establishing Stop Conditions

A responsible assessment defines conditions under which testing must stop.

### 10.1 Example Stop Conditions

Stop the relevant activity if:

- A target becomes unavailable.
- A critical service becomes unstable.
- Unexpected account lockouts occur.
- Network latency increases beyond the approved threshold.
- The monitoring team requests suspension.
- An excluded system is contacted.
- The approved testing window ends.
- The activity exceeds the authorized scope.

### 10.2 Stop Procedure

1. Stop the active assessment operation.
2. Avoid starting additional commands.
3. Notify the designated contact.
4. Record the time and observed condition.
5. Preserve relevant logs.
6. Confirm system recovery.
7. Resume only after explicit approval.

### 10.3 Emergency Contact Information

Every assessment plan should include:

```text
Assessment Owner:
Technical Contact:
Monitoring Contact:
Emergency Contact:
Escalation Procedure:
Approved Restart Conditions:
```

---

## 11. Controlled Execution Workflow

Use the following workflow for authorized assessments.

### Phase 1 — Preparation

- Confirm scope.
- Confirm protocols.
- Review exclusions.
- Confirm credentials.
- Understand account lockout policies.
- Define stop conditions.

### Phase 2 — Baseline

- Record current service health.
- Record normal network behavior.
- Record relevant system metrics.
- Confirm monitoring visibility.

### Phase 3 — Limited Validation

- Start with a small target set.
- Run the minimum required operation.
- Observe target behavior.
- Review logs and alerts.
- Document the results.

### Phase 4 — Controlled Expansion

- Expand only with approval.
- Monitor service health.
- Maintain the approved workload.
- Stop when an operational threshold is reached.

### Phase 5 — Completion

- Stop unnecessary activity.
- Verify that no test process remains active.
- Review authentication and service logs.
- Record any observed impact.
- Prepare the assessment report.

---

## 12. Practical Exercises

All exercises must be performed in an isolated or explicitly authorized environment.

### Exercise 1 — Scope Review

Create a scope document.

Tasks:

- Identify authorized targets.
- Identify excluded systems.
- List permitted protocols.
- Define the testing window.
- Identify the assessment contact.

**Expected Output:** `scope.md`.

### Exercise 2 — Baseline Measurement

Record system and network metrics before an authorized test.

On Linux:

```bash
uptime
free -h
ip -s link
```

On Windows:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
Get-Counter '\Memory\Available MBytes'
Get-NetAdapterStatistics
```

Tasks:

- Record the timestamp.
- Record available metrics.
- Document the system condition.
- Identify monitoring limitations.

**Expected Output:** A baseline measurement record.

### Exercise 3 — Controlled Single-Host Validation

Run one approved protocol validation against a lab target.

Example:

```bash
nxc smb <authorized_target>
```

Tasks:

- Record the command.
- Record execution time.
- Observe service availability.
- Review generated logs.
- Document any unexpected behavior.

**Expected Output:** A controlled execution record.

### Exercise 4 — Impact Comparison

Use pre-generated lab measurements or an approved isolated environment.

Compare two documented test scenarios:

- A small, controlled assessment.
- A larger approved assessment.

Tasks:

- Compare execution duration.
- Compare connection counts.
- Compare resource metrics.
- Identify operational differences.
- Explain why results may vary.

Do not increase workload beyond the approved lab limits.

**Expected Output:** An impact comparison table.

### Exercise 5 — Stop Condition Simulation

Use a simulated incident or pre-generated monitoring alert.

Tasks:

- Identify the stop condition.
- Document the required response.
- Identify who must be notified.
- Create an activity suspension record.
- Define the conditions for resuming work.

**Expected Output:** An assessment suspension record.

### Exercise 6 — Final Operational Review

Review the complete exercise.

Tasks:

- Verify scope compliance.
- Review authentication results.
- Review system metrics.
- Identify unexpected events.
- Document operational impact.
- Provide recommendations.

**Expected Output:** A final operational impact report.

---

## 13. Impact Assessment Report Template

```markdown
# Rate Limiting and Impact Assessment

## Assessment Information

- Assessment ID:
- Operator:
- Date:
- Environment:
- NetExec Version:

## Scope

- Authorized targets:
- Excluded targets:
- Permitted protocols:
- Testing window:

## Execution Plan

- Test objective:
- Planned operations:
- Expected impact:
- Monitoring sources:
- Stop conditions:

## Baseline Measurements

| Metric | Before Test | During Test | After Test |
|---|---|---|---|
| CPU utilization | | | |
| Memory usage | | | |
| Network throughput | | | |
| Network latency | | | |
| Service availability | | | |

## Activity Record

| Time | Target | Protocol | Operation | Result |
|---|---|---|---|---|
| | | | | |

## Observed Impact

- Network impact:
- Service impact:
- Authentication impact:
- Security alerts:
- Unexpected behavior:

## Stop Conditions

- Triggered:
- Time:
- Response:
- Notification:

## Conclusion

<Describe the observed impact and whether the assessment remained within its approved limits.>

## Recommendations

- 
```

---

## 14. Best Practices

### Scope Management

- Use explicitly authorized target lists.
- Exclude critical systems unless specifically approved.
- Confirm protocol permissions.
- Maintain a documented testing window.
- Revalidate scope before expanding an assessment.

### Workload Management

- Begin with limited operations.
- Avoid unnecessary enumeration.
- Understand the selected module before execution.
- Monitor network and system health.
- Avoid assumptions about safe concurrency levels.

### Authentication Safety

- Use dedicated assessment accounts.
- Understand lockout policies.
- Avoid repeated failed attempts.
- Do not test service accounts without approval.
- Stop when unexpected authentication behavior occurs.

### Operational Response

- Establish stop conditions.
- Maintain emergency contacts.
- Preserve logs.
- Document service impact.
- Resume only after approval.

---

## 15. Knowledge Check

1. What is rate limiting?
2. What is concurrency?
3. Why can a large target list increase operational impact?
4. What is the difference between sequential and concurrent execution?
5. Why should account lockout policies be reviewed?
6. What is a baseline measurement?
7. Name three useful network monitoring metrics.
8. Name three useful endpoint monitoring metrics.
9. What is a stop condition?
10. Why should an unfamiliar module be reviewed before execution?
11. Does a change in CPU usage prove NetExec caused it?
12. What should happen when a critical service becomes unstable?

### Suggested Answers

1. Controlling how frequently requests or operations are performed.
2. Performing multiple operations during overlapping periods.
3. It may increase network, service, and authentication workload.
4. Sequential execution performs operations one after another; concurrent execution allows them to overlap.
5. To prevent unintended account lockouts.
6. A measurement of system behavior before testing.
7. Throughput, latency, and connection count.
8. CPU, memory, and disk utilization.
9. A predefined condition that requires an assessment operation to stop.
10. Its behavior and operational impact may be unknown.
11. No. Other processes and environmental changes may explain the difference.
12. Stop the activity, notify the responsible contact, preserve evidence, and resume only after approval.

---

## 16. Completion Checklist

### Preparation

- [ ] Define the authorized scope.
- [ ] Identify excluded systems.
- [ ] Confirm permitted protocols.
- [ ] Review account lockout policies.
- [ ] Define stop conditions.
- [ ] Identify emergency contacts.

### Execution

- [ ] Record baseline measurements.
- [ ] Start with limited operations.
- [ ] Monitor system and network behavior.
- [ ] Review protocol-specific workload.
- [ ] Avoid unnecessary repeated commands.

### Operational Safety

- [ ] Monitor service availability.
- [ ] Stop on unexpected impact.
- [ ] Preserve relevant logs.
- [ ] Notify the appropriate contact.
- [ ] Resume only with approval.

### Reporting

- [ ] Complete the impact report.
- [ ] Document observed resource changes.
- [ ] Record any service disruption.
- [ ] Identify limitations.
- [ ] Provide recommendations.

---

## 17. Quick Reference

| Area | Key Consideration |
|---|---|
| Scope | Only approved targets |
| Target count | Use the smallest required scope |
| Concurrency | Consider service and network capacity |
| Enumeration | Avoid unnecessary operations |
| Authentication | Understand account lockout policies |
| Modules | Review behavior before execution |
| Monitoring | Observe network and endpoint health |
| Stop conditions | Suspend activity when thresholds are exceeded |
| Evidence | Preserve logs and timestamps |
| Reporting | Document actual impact, not assumptions |

Useful system commands:

```bash
uptime
free -h
top
ip -s link
```

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
Get-Counter '\Memory\Available MBytes'
Get-NetAdapterStatistics
```

Check NetExec options:

```bash
nxc --version
nxc smb --help
```

---

## 18. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [Microsoft — Account Lockout Policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-policy)
- [Microsoft — Performance Counters](https://learn.microsoft.com/en-us/windows/win32/perfctrs/about-performance-counters)
- [Linux Manual Pages — uptime](https://man7.org/linux/man-pages/man1/uptime.1.html)
- [Linux Manual Pages — free](https://man7.org/linux/man-pages/man1/free.1.html)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

## 19. Lab Completion

You have completed this lab when you can plan a controlled assessment, understand workload and concurrency, monitor operational impact, recognize account lockout risks, and apply documented stop conditions.

**Key takeaway:** A successful security assessment is not measured only by the amount of information collected. It is also measured by how safely and responsibly the assessment was performed.