# Lab 21 — Windows Domain Assessment

## 1. Lab Overview

A Windows Domain Assessment evaluates the security configuration, authentication boundaries, administrative access, and exposed resources of Windows systems operating within an Active Directory environment.

In this lab, you will use NetExec to assess Windows domain systems through SMB and WinRM, correlate the results with LDAP information, and document security-relevant observations.

The focus is on understanding what an authorized account can access and identifying configuration weaknesses without unnecessarily modifying target systems.

### Learning Objectives

By completing this lab, you will be able to:

- Identify Windows domain systems and their exposed services.
- Validate authorized domain credentials.
- Distinguish domain authentication from local authentication.
- Enumerate SMB shares and their access permissions.
- Review local and domain group information.
- Understand administrative access indicators.
- Assess WinRM availability and authentication.
- Review SMB signing and other relevant security configurations.
- Correlate Windows host information with Active Directory data.
- Build an access matrix and document findings.

### Scope and Safety

All commands must target explicitly authorized lab systems.

This lab does not require:

- Password spraying or brute-force authentication.
- Credential dumping.
- NTDS extraction.
- LSASS access.
- Remote command execution.
- Account or group modification.
- Persistence or privilege escalation.

If an assessment requires any of these activities, they must be separately authorized and documented.

---

## 2. Assessment Architecture

A Windows domain assessment usually involves several components.

| Component | Purpose |
|---|---|
| Domain Controller | Central authentication and directory services |
| Domain Member Server | Provides applications or infrastructure services |
| Workstation | Domain-joined client system |
| SMB | File sharing and Windows network services |
| LDAP | Directory information |
| WinRM | Remote Windows administration |
| Kerberos | Domain authentication |
| DNS | Domain name resolution |

### 2.1 Common Ports

| Port | Protocol | Purpose |
|---|---|---|
| 445/TCP | SMB | Windows file sharing |
| 5985/TCP | WinRM | HTTP-based remote management |
| 5986/TCP | WinRM over TLS | Encrypted remote management |
| 389/TCP | LDAP | Directory services |
| 636/TCP | LDAPS | Encrypted directory services |
| 88/TCP/UDP | Kerberos | Domain authentication |
| 3389/TCP | RDP | Remote desktop |
| 135/TCP | RPC Endpoint Mapper | Windows RPC services |

Not every domain member exposes every service.

---

## 3. Prepare the Assessment Environment

### 3.1 Define Target Variables

```bash
export DC_IP="<authorized_target>"
export SERVER_IP="<authorized_target>"
export DOMAIN="<lab_domain>"
export USER="<lab_username>"
export PASS="<lab_password>"
```

Keep target variables specific to the approved assessment scope.

### 3.2 Verify NetExec

```bash
nxc --version
nxc --help
```

Inspect the protocol-specific options:

```bash
nxc smb --help
nxc winrm --help
nxc ldap --help
```

NetExec protocols do not necessarily expose identical options. Check the installed release before using a command from an older guide.

Reference: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

### 3.3 Create an Assessment Workspace

```bash
mkdir -p windows-domain-assessment/{discovery,smb,winrm,ldap,access-matrix,evidence,reports}
```

Suggested structure:

```text
windows-domain-assessment/
├── discovery/
│   ├── targets.txt
│   └── host-inventory.txt
├── smb/
│   ├── smb-results.txt
│   ├── shares.txt
│   └── signing-review.txt
├── winrm/
│   └── winrm-results.txt
├── ldap/
│   └── directory-correlation.txt
├── access-matrix/
│   └── access-matrix.csv
├── evidence/
│   └── evidence-index.md
└── reports/
    └── final-report.md
```

---

## 4. Identify Windows Domain Systems

Begin by confirming the systems in scope.

### 4.1 Verify Target Availability

```bash
ping -c 3 "$SERVER_IP"
```

Check SMB:

```bash
nc -zv "$SERVER_IP" 445
```

Check WinRM:

```bash
nc -zv "$SERVER_IP" 5985
nc -zv "$SERVER_IP" 5986
```

A successful TCP connection confirms that a port is reachable. It does not prove that authentication will succeed.

### 4.2 Identify the Windows Host

```bash
nxc smb "$SERVER_IP"
```

Review the output for:

- Hostname
- Operating system information
- Domain name
- SMB signing information
- SMB service availability

Save the output:

```bash
nxc smb "$SERVER_IP" | tee windows-domain-assessment/discovery/host-inventory.txt
```

### 4.3 Build a Target Inventory

| Target | Hostname | Role | SMB | WinRM |
|---|---|---|---|---|
| `<authorized_target>` | `<authorized_hostname>` | Domain Controller | Unknown | Unknown |
| `<authorized_target>` | `<authorized_hostname>` | Member Server | Unknown | Unknown |
| `<authorized_target>` | `<authorized_hostname>` | Workstation | Unknown | Unknown |

Do not infer a machine's role solely from its hostname.

---

## 5. Validate Domain Authentication

Authentication testing should begin with known, authorized credentials.

### 5.1 Domain Authentication over SMB

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

Alternative domain notation:

```bash
nxc smb "$SERVER_IP" -u "$DOMAIN\\$USER" -p "$PASS"
```

Use the format supported by your installed version and environment.

### 5.2 Local Authentication

When the account is local to the target system, use the local authentication option:

```bash
nxc smb "$SERVER_IP" --local-auth -u "$USER" -p "$PASS"
```

The distinction is important:

| Authentication type | Account location |
|---|---|
| Domain authentication | Active Directory domain |
| Local authentication | Local Security Account Manager database on the target |

A successful domain authentication result does not establish that the same username and password are valid as a local account.

### 5.3 Interpret Authentication Results

| Result | Meaning |
|---|---|
| `[+]` | Authentication succeeded |
| `[-]` | Authentication failed |
| `STATUS_LOGON_FAILURE` | Credentials or authentication context rejected |
| `STATUS_ACCOUNT_LOCKED_OUT` | Account is locked |
| `STATUS_PASSWORD_EXPIRED` | Password expiration condition |
| `(Pwn3d!)` | NetExec indicates an administrative-level capability for the protocol |

**Important:** Successful authentication does not automatically mean local administrator access.

Likewise, `(Pwn3d!)` should not be interpreted as proof of unrestricted access to every resource in the domain.

If an account is reported as locked, stop further authentication attempts and follow the assessment escalation procedure.

---

## 6. SMB Security Assessment

SMB is one of the primary protocols used during Windows domain assessments.

It provides information about host configuration, shares, and access permissions.

### 6.1 Basic SMB Enumeration

```bash
nxc smb "$SERVER_IP"
```

Authenticated enumeration:

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

Record:

- Hostname
- Domain
- OS information
- SMB signing status
- Authentication result

### 6.2 SMB Signing Review

SMB signing helps protect SMB communications against certain tampering and relay-related risks.

Review the SMB information returned by NetExec.

Example observation:

```text
Signing: True
```

or:

```text
Signing: False
```

Interpretation:

| Observation | Assessment meaning |
|---|---|
| Signing required | Stronger protection against certain SMB relay scenarios |
| Signing not required | Potential security exposure depending on environment and other controls |

SMB signing not being required is not, by itself, proof that an attack is possible. Other network, authentication, and service conditions matter.

### 6.3 SMB Share Enumeration

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares
```

Filter for readable shares:

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares READ
```

Filter for writable shares:

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares WRITE
```

Filter for shares with both permissions:

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --shares READ,WRITE
```

These filters identify access levels reported by NetExec. They do not replace a complete review of share permissions and underlying NTFS permissions.

Reference: https://www.netexec.wiki/smb-protocol/enumeration

### 6.4 Interpret Share Permissions

| Permission | Meaning | Assessment question |
|---|---|---|
| READ | Account can read the share | Is sensitive information exposed? |
| WRITE | Account can write to the share | Can unauthorized changes occur? |
| READ,WRITE | Both access types are available | Is the permission broader than necessary? |
| No access | Requested access is unavailable | Is this expected for the account? |

### 6.5 Review Common Shares

| Share | Typical purpose |
|---|---|
| ADMIN$ | Remote administration |
| C$ | Administrative access to the system drive |
| IPC$ | Inter-process communication |
| SYSVOL | Domain policy and logon-related files |
| NETLOGON | Domain logon scripts and related resources |
| Shared folders | Organization-specific data |

The presence of a share is not automatically a vulnerability.

For example, SYSVOL and NETLOGON are normal Active Directory components. Their permissions and contents must be evaluated in context.

### 6.6 Share Assessment Record

| Host | Share | Access | Expected? | Notes |
|---|---|---|---|---|
| `<authorized_hostname>` | SYSVOL | READ | Yes | Lab observation |
| `<authorized_hostname>` | `<share_name>` | WRITE | Review | Lab observation |

---

## 7. Review Windows Groups

Windows group membership determines which permissions an account may receive.

### 7.1 Enumerate Local Groups

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --local-groups
```

The availability and behavior of local-group enumeration depend on the target and the permissions of the supplied account.

### 7.2 Inspect Group Membership

If supported by the installed version, specify a group to inspect its members:

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --local-groups "<group_name>"
```

Check `nxc smb --help` for the exact syntax.

### 7.3 Important Windows Groups

| Group | General purpose |
|---|---|
| Administrators | Local administrative privileges |
| Remote Desktop Users | Remote Desktop access |
| Remote Management Users | Remote management access |
| Backup Operators | Backup-related privileges |
| Event Log Readers | Event log reading permissions |
| Users | Standard local user permissions |
| Guests | Restricted guest permissions |

Group membership alone does not prove that every operation is permitted. Effective access may also depend on user rights, security policies, service configuration, and other controls.

### 7.4 Administrative Access Review

For each account, document:

- Domain or local account
- Target host
- Authentication result
- Relevant group membership
- Administrative capability indicator
- Access method

Do not treat access to one server as evidence of administrative access to every domain member.

---

## 8. Review WinRM Access

Windows Remote Management provides remote administration capabilities.

Common ports:

| Port | Service |
|---|---|
| 5985 | WinRM over HTTP |
| 5986 | WinRM over HTTPS |

### 8.1 Check WinRM Availability

```bash
nc -zv "$SERVER_IP" 5985
nc -zv "$SERVER_IP" 5986
```

### 8.2 Validate Authorized Credentials

```bash
nxc winrm "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS"
```

Review the result and record whether authentication succeeds.

### 8.3 Understand WinRM Access

| Observation | Interpretation |
|---|---|
| Port reachable | WinRM endpoint may be available |
| Authentication successful | Credentials accepted by the WinRM service |
| Authentication failed | Credentials or authentication context rejected |
| Access denied | Authentication or authorization requirements not satisfied |
| No response | Connectivity or service issue |

Successful SMB authentication does not guarantee successful WinRM authentication.

WinRM access also does not automatically imply unrestricted administrative privileges.

### 8.4 SMB and WinRM Comparison

| Target | SMB | WinRM | Interpretation |
|---|---|---|---|
| Server A | Success | Success | Both services accept the account |
| Server B | Success | Failure | SMB access does not imply WinRM access |
| Server C | Failure | Success | Different authentication or authorization outcome |
| Server D | Failure | Failure | No validated access |

The table is illustrative. Record only observed results.

---

## 9. Correlate Windows Hosts with Active Directory

Windows domain assessment results become more useful when correlated with LDAP information.

### 9.1 Enumerate Domain Computers

```bash
nxc ldap "$DC_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --computers
```

### 9.2 Enumerate Domain Groups

```bash
nxc ldap "$DC_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --groups
```

### 9.3 Review Domain Controllers

```bash
nxc ldap "$DC_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" --dc-list
```

### 9.4 Correlation Table

| LDAP observation | SMB/WinRM observation | Assessment question |
|---|---|---|
| Computer account exists | SMB host responds | Does the directory object match the host? |
| Domain Controller identified | SMB domain information matches | Is the target correctly identified? |
| User belongs to a group | SMB access succeeds | Does the access align with the expected role? |
| Computer account exists | WinRM unavailable | Is remote management intentionally restricted? |

A directory object does not prove that the corresponding host is online.

Similarly, a reachable host does not prove that it is correctly joined to the expected domain.

---

## 10. Build an Access Matrix

An access matrix provides a consolidated view of the assessment.

### 10.1 Example Structure

| Account | Host | SMB | Share access | WinRM | Admin indicator |
|---|---|---|---|---|---|
| `<lab_username>` | `<host_01>` | Success | READ | Success | Not confirmed |
| `<lab_username>` | `<host_02>` | Success | None identified | Failure | Not confirmed |
| `<lab_username>` | `<host_03>` | Failure | Unknown | Success | Not confirmed |

The entries are illustrative and must be replaced with actual observations.

### 10.2 CSV Template

```csv
account,host,domain,smb,share_access,winrm,admin_indicator,notes
<lab_username>,<host_01>,<lab_domain>,Success,READ,Success,Not confirmed,Lab observation
<lab_username>,<host_02>,<lab_domain>,Success,None identified,Failure,Not confirmed,Lab observation
```

### 10.3 Questions to Ask

- Which systems accept the authorized account?
- Which systems expose SMB?
- Which systems expose WinRM?
- Are share permissions appropriate?
- Does administrative access appear broader than required?
- Are workstation and server access patterns different?
- Are the observed permissions consistent with the account's expected role?

---

## 11. Review Security Configuration

This section focuses on configuration observations rather than exploitation.

### 11.1 SMB Signing

Review whether signing is required on relevant Windows systems.

Potential concern:

- SMB signing is not required where organizational policy expects it.

Recommendation:

- Evaluate SMB signing requirements across domain members.
- Apply appropriate policies based on compatibility and operational requirements.

### 11.2 Share Permissions

Potential concerns:

- Excessively broad WRITE permissions.
- Sensitive files accessible to general users.
- Shared folders without a clear owner.
- Unnecessary access for service accounts.

Recommendations:

- Apply least privilege.
- Separate read and write permissions where practical.
- Review share permissions alongside NTFS permissions.
- Assign ownership and retention rules to shared data.

### 11.3 WinRM Exposure

Potential concerns:

- Remote management exposed to unnecessary network segments.
- Too many accounts authorized for remote management.
- Weak management network segmentation.

Recommendations:

- Restrict WinRM to approved administration networks.
- Limit access to authorized management groups.
- Use encrypted management connections where appropriate.
- Monitor remote management activity.

### 11.4 Administrative Privileges

Potential concerns:

- Standard accounts receiving unnecessary local administrator access.
- Excessive membership in privileged groups.
- Shared administrative accounts without individual accountability.

Recommendations:

- Apply least privilege.
- Review local administrator membership.
- Separate normal and administrative accounts.
- Maintain an auditable privilege assignment process.

---

## 12. Logging and Evidence Collection

Evidence should be sufficient to reproduce and verify each observation.

### 12.1 Save SMB Results

```bash
nxc smb "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" \
  --shares | tee windows-domain-assessment/smb/shares.txt
```

### 12.2 Save WinRM Results

```bash
nxc winrm "$SERVER_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" \
  | tee windows-domain-assessment/winrm/winrm-results.txt
```

### 12.3 Save LDAP Results

```bash
nxc ldap "$DC_IP" -d "$DOMAIN" -u "$USER" -p "$PASS" \
  --computers | tee windows-domain-assessment/ldap/computers.txt
```

### 12.4 Evidence Index

| Evidence ID | Description | Source | Date |
|---|---|---|---|
| WIN-001 | Host identification | SMB | `<date>` |
| WIN-002 | Share permissions | SMB | `<date>` |
| WIN-003 | WinRM authentication result | WinRM | `<date>` |
| WIN-004 | Computer inventory | LDAP | `<date>` |

Do not store plaintext passwords in evidence files.

Before sharing results, redact sensitive usernames, hostnames, addresses, and internal organizational information where required.

---

## 13. Troubleshooting

### 13.1 SMB Connection Failure

Check:

```bash
nc -zv "$SERVER_IP" 445
```

Possible causes:

- Firewall restrictions.
- SMB service unavailable.
- Incorrect target address.
- Network segmentation.
- Host offline.

### 13.2 WinRM Connection Failure

Check:

```bash
nc -zv "$SERVER_IP" 5985
nc -zv "$SERVER_IP" 5986
```

Possible causes:

- WinRM service disabled.
- Firewall blocking the management port.
- WinRM configured for another listener.
- Network restrictions.
- TLS or certificate configuration issues.

### 13.3 SMB Authentication Works but WinRM Fails

This is not necessarily an error.

Possible explanations:

- Account lacks the required WinRM authorization.
- Remote management is disabled.
- WinRM uses different authentication settings.
- Network access is restricted.

Record the difference rather than repeatedly attempting authentication.

### 13.4 Share Enumeration Returns Limited Results

Possible explanations:

- Insufficient permissions.
- Share-level access restrictions.
- NTFS permissions.
- Administrative shares unavailable.
- Target-specific SMB configuration.

### 13.5 NetExec Reports an Unexpected Result

Check:

```bash
nxc smb --help
nxc winrm --help
nxc ldap --help
```

Record the installed version:

```bash
nxc --version
```

Use the protocol-specific documentation for the installed release.

---

## 14. Practical Exercises

### Exercise 1 — Windows Host Identification

**Task:**

Identify one authorized Windows domain member.

```bash
nxc smb <authorized_target>
```

Record:

- Hostname
- Domain
- Operating system information
- SMB signing status

**Expected result:** A Windows host identification record.

### Exercise 2 — Domain Authentication

**Task:**

Validate an authorized domain account.

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

**Expected result:** Authentication status and domain context.

### Exercise 3 — Local vs Domain Authentication

**Task:**

Understand the distinction between domain and local authentication.

Inspect the help:

```bash
nxc smb --help
```

Review the `--local-auth` option and document when it is appropriate.

Do not guess passwords or perform repeated authentication attempts.

**Expected result:** A short explanation of the two authentication contexts.

### Exercise 4 — Share Permission Review

**Task:**

Enumerate authorized SMB shares.

```bash
nxc smb <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>' --shares
```

Record the access levels.

**Expected result:** A share permission inventory.

### Exercise 5 — WinRM Access Review

**Task:**

Check WinRM connectivity and validate authorized credentials.

```bash
nc -zv <authorized_target> 5985
```

```bash
nxc winrm <authorized_target> -d <lab_domain> -u <lab_username> -p '<lab_password>'
```

**Expected result:** A WinRM access record.

### Exercise 6 — Access Matrix

**Task:**

Combine SMB and WinRM observations into one access matrix.

**Expected result:** A table showing which services accept the account on each target.

### Exercise 7 — Security Configuration Review

**Task:**

Review the following:

- SMB signing status.
- Share access permissions.
- WinRM exposure.
- Administrative access indicators.

**Expected result:** At least three documented observations, each supported by evidence.

---

## 15. Assessment Report Template

```markdown
# Windows Domain Assessment Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Authorized Scope:
- NetExec Version:

## 2. Host Inventory

| IP | Hostname | Domain | Role | SMB | WinRM |
|---|---|---|---|---|---|

## 3. Authentication Results

| Account | Host | Protocol | Result | Notes |
|---|---|---|---|---|

## 4. SMB Assessment

- SMB Hosts:
- Signing Observations:
- Enumerated Shares:
- READ Permissions:
- WRITE Permissions:
- Relevant Findings:

## 5. Windows Group Review

- Local Groups:
- Relevant Memberships:
- Administrative Access Observations:

## 6. WinRM Assessment

- Reachable Hosts:
- Successful Authentication:
- Restricted Access:
- Security Observations:

## 7. Active Directory Correlation

- Domain Controllers:
- Computer Accounts:
- Relevant Groups:
- Host Correlation:

## 8. Access Matrix

Attach the completed access matrix.

## 9. Findings

### Finding ID:
- Title:
- Affected Host:
- Evidence:
- Impact:
- Recommendation:
- Severity:

## 10. Conclusion

Summarize the Windows domain access model and
the most important security observations.
```

---

## 16. Best Practices

- Confirm scope before testing each host.
- Use known authorized credentials.
- Distinguish domain and local authentication.
- Avoid repeated failed authentication attempts.
- Stop immediately if an account is locked.
- Review share permissions in context.
- Do not confuse successful authentication with administrative access.
- Do not assume SMB access grants WinRM access.
- Correlate host information with LDAP results.
- Record the installed NetExec version.
- Protect collected directory and host information.
- Avoid remote execution unless explicitly authorized.
- Prefer minimal-impact evidence collection.
- Document configuration weaknesses with clear remediation advice.

---

## 17. Quick Reference Cheat Sheet

| Objective | Command |
|---|---|
| NetExec version | `nxc --version` |
| SMB help | `nxc smb --help` |
| WinRM help | `nxc winrm --help` |
| Basic SMB check | `nxc smb <target>` |
| Domain authentication | `nxc smb <target> -d <domain> -u <user> -p '<pass>'` |
| Local authentication | `nxc smb <target> --local-auth -u <user> -p '<pass>'` |
| Enumerate shares | `nxc smb <target> -u <user> -p '<pass>' --shares` |
| Readable shares | `nxc smb <target> -u <user> -p '<pass>' --shares READ` |
| Writable shares | `nxc smb <target> -u <user> -p '<pass>' --shares WRITE` |
| Local groups | `nxc smb <target> -u <user> -p '<pass>' --local-groups` |
| WinRM authentication | `nxc winrm <target> -u <user> -p '<pass>'` |
| LDAP computer inventory | `nxc ldap <target> -u <user> -p '<pass>' --computers` |
| LDAP group inventory | `nxc ldap <target> -u <user> -p '<pass>' --groups` |

---

## 18. Knowledge Check

1. What is the difference between domain and local authentication?
2. What information can NetExec obtain from a basic SMB connection?
3. What does SMB signing protect against?
4. Why is SMB signing not required a security observation rather than automatic proof of exploitability?
5. What is the difference between share permissions and NTFS permissions?
6. What does READ access mean?
7. What does WRITE access mean?
8. Why does successful SMB authentication not guarantee WinRM access?
9. What does `(Pwn3d!)` indicate in NetExec output?
10. Why should administrative access be verified separately for each target?
11. Why should LDAP results be correlated with SMB results?
12. Why is an access matrix useful during a domain assessment?

### Completion Criteria

- [ ] NetExec version recorded.
- [ ] Authorized Windows targets identified.
- [ ] SMB connectivity checked.
- [ ] Domain authentication validated.
- [ ] Local and domain authentication distinguished.
- [ ] SMB signing reviewed.
- [ ] SMB shares enumerated.
- [ ] Share permissions documented.
- [ ] Local groups reviewed where permitted.
- [ ] WinRM connectivity checked.
- [ ] WinRM authentication reviewed.
- [ ] LDAP and Windows host information correlated.
- [ ] Access matrix completed.
- [ ] Evidence stored securely.
- [ ] Final report completed.

---

## 19. References

- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — SMB Enumeration: https://www.netexec.wiki/smb-protocol/enumeration
- NetExec — NetExec Official Wiki: https://www.netexec.wiki/
- NetExec — Source Code: https://github.com/Pennyw0rth/NetExec
- Kali Linux — NetExec Tool Documentation: https://www.kali.org/tools/netexec/

**Lab 21 Complete — Windows Domain Assessment**

You have completed a structured Windows domain assessment covering authentication, SMB access, WinRM availability, group permissions, and host correlation.