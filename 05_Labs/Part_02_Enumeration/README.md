# Part 02 — Enumeration

> **NetExec Master Academy**  
> **Section:** 05 — Labs  
> **Level:** Beginner to Intermediate  
> **Focus:** Network, SMB, and Active Directory Enumeration

---

## 1. Overview

Enumeration is the process of collecting structured information from authorized network systems and services.

In this section, you will use NetExec to identify Windows systems, inspect SMB services, enumerate shares, discover users and groups, and collect basic Active Directory domain information.

The primary goal is to understand how to move from basic service discovery to a structured view of a Windows domain environment.

### Learning Objectives

By completing this section, you will be able to:

- Identify SMB-enabled Windows systems.
- Interpret basic SMB connection information.
- Enumerate accessible network shares.
- Understand share permissions and access levels.
- Enumerate domain users.
- Identify domain groups and their purposes.
- Discover Active Directory domain information.
- Understand the difference between SMB and LDAP enumeration.
- Document findings in a structured assessment report.

---

## 2. Lab Structure

| Lab | File | Topic | Level |
|---:|---|---|---|
| 06 | `06_SMB_Enumeration.md` | SMB Enumeration | Beginner |
| 07 | `07_Share_Enumeration.md` | Share Enumeration | Beginner |
| 08 | `08_User_Enumeration.md` | User Enumeration | Intermediate |
| 09 | `09_Group_Enumeration.md` | Group Enumeration | Intermediate |
| 10 | `10_Domain_Enumeration.md` | Domain Enumeration | Intermediate |

---

## 3. Recommended Learning Order

Complete the labs in sequence.

```text
06 — SMB Enumeration
          |
          v
07 — Share Enumeration
          |
          v
08 — User Enumeration
          |
          v
09 — Group Enumeration
          |
          v
10 — Domain Enumeration
          |
          v
Part 02 Assessment
```

Each lab builds on concepts introduced in the previous labs.

---

## 4. Lab Environment

All exercises must be performed against an isolated environment or systems for which explicit testing authorization exists.

### Required Tools

| Tool | Purpose |
|---|---|
| NetExec | SMB and LDAP enumeration |
| Linux | Lab operating environment |
| DNS utilities | Domain and service discovery |
| `nc` | Basic service connectivity checks |
| Terminal | Command execution and evidence collection |

### Required Placeholders

Use the following placeholders throughout the exercises:

| Placeholder | Description |
|---|---|
| `<authorized_target>` | Authorized target IP address |
| `<authorized_target_range>` | Authorized target range |
| `<authorized_hostname>` | Authorized target hostname |
| `<lab_username>` | Lab account username |
| `<lab_password>` | Lab account password |
| `<lab_domain>` | Active Directory domain |
| `<domain_controller_fqdn>` | Domain controller FQDN |

Never replace these placeholders with credentials or targets outside your authorized scope.

---

## 5. Core Commands

### SMB Enumeration

```bash
nxc smb <authorized_target>
```

### SMB Enumeration Across an Authorized Range

```bash
nxc smb <authorized_target_range>
```

### Share Enumeration

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--shares
```

### User Enumeration

```bash
nxc smb <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--users
```

### LDAP Group Enumeration

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--groups
```

### LDAP Computer Enumeration

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--computers
```

### Domain SID Enumeration

```bash
nxc ldap <domain_controller_fqdn> \
-d <lab_domain> \
-u <lab_username> \
-p '<lab_password>' \
--domain-id
```

### Password Policy Enumeration

```bash
nxc smb <domain_controller_fqdn> \
-u <lab_username> \
-p '<lab_password>' \
--pass-pol
```

**Version compatibility:** NetExec options can change between releases. Before using a command, verify the installed version and protocol-specific help:

```bash
nxc --version
nxc smb --help
nxc ldap --help
```

---

## 6. Enumeration Methodology

Follow a consistent methodology throughout Part 02.

### Phase 1 — SMB Discovery

Identify SMB-enabled systems and collect basic information.

**Tasks:**
- Identify reachable SMB services.
- Record target hostnames.
- Record detected domains.
- Inspect SMB signing information.
- Record operating system information when available.

### Phase 2 — Share Enumeration

Identify available network shares.

**Tasks:**
- Enumerate accessible shares.
- Understand share names and descriptions.
- Identify available access information.
- Distinguish share permissions from filesystem permissions.
- Document access limitations.

### Phase 3 — User Enumeration

Collect domain user information.

**Tasks:**
- Enumerate available user accounts.
- Record returned account attributes.
- Identify relevant account descriptions.
- Document enumeration limitations.

### Phase 4 — Group Enumeration

Identify domain groups and understand their purpose.

**Tasks:**
- Enumerate domain groups through LDAP.
- Identify important administrative groups.
- Understand group membership.
- Document potentially excessive privileges.

### Phase 5 — Domain Enumeration

Build a basic Active Directory inventory.

**Tasks:**
- Identify the domain.
- Discover domain controllers.
- Inspect DNS service records.
- Retrieve domain SID information.
- Enumerate domain users, groups, and computers.
- Inspect password policy information.

---

## 7. Evidence Collection

Keep evidence organized by lab.

Recommended structure:

```text
evidence/
└── part-02-enumeration/
    ├── lab-06-smb/
    │   └── smb-enumeration.txt
    ├── lab-07-shares/
    │   └── share-enumeration.txt
    ├── lab-08-users/
    │   └── user-enumeration.txt
    ├── lab-09-groups/
    │   └── group-enumeration.txt
    └── lab-10-domain/
        ├── domain-discovery.txt
        ├── domain-controllers.txt
        ├── domain-users.txt
        ├── domain-groups.txt
        ├── domain-computers.txt
        ├── domain-sid.txt
        └── password-policy.txt
```

### Evidence Handling Rules

- Store only information required for the assessment.
- Do not store plaintext passwords in evidence.
- Do not include private keys or authentication tokens.
- Redact sensitive personal information when sharing reports.
- Record the command and target associated with each result.
- Preserve timestamps where possible.

---

## 8. Enumeration Results Template

Use this template to consolidate the results of all five labs.

```markdown
# Part 02 — Enumeration Report

## Assessment Information

- Date:
- NetExec Version:
- Authorized Scope:
- Lab Environment:

## SMB Discovery

| Target | Hostname | Domain | Operating System | SMB Signing |
|---|---|---|---|---|
| | | | | |

## Share Enumeration

| Target | Share | Access Information | Notes |
|---|---|---|---|
| | | | |

## User Enumeration

| Username | Description | Account Information |
|---|---|---|
| | | |

## Group Enumeration

| Group | Purpose | Membership Observations |
|---|---|---|
| | | |

## Domain Enumeration

- Domain:
- Domain SID:
- Domain Controllers:
- DNS Records:
- Domain Computers:
- Password Policy:

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

- Access Restrictions:
- Unavailable Information:
- Enumeration Errors:

## Conclusion

Summarize the results and the security observations.
```

---

## 9. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| SMB connection failed | Target unreachable or SMB unavailable | Verify network connectivity |
| Authentication failed | Incorrect credentials or account restrictions | Verify lab credentials |
| Shares unavailable | Insufficient permissions | Review account access |
| User enumeration incomplete | Enumeration restrictions | Record limitations |
| LDAP connection failed | LDAP unavailable or incorrect DC | Check DNS and port 389 |
| Group enumeration failed | Incorrect protocol or option | Review LDAP help |
| Domain not identified | Incorrect target or domain configuration | Verify SMB output |
| Password policy unavailable | Access restrictions | Verify SMB connectivity and permissions |

---

## 10. Security Considerations

Enumeration is not automatically harmless.

Even read-oriented operations can generate network traffic and security monitoring events.

Follow these principles:

1. Work only within the authorized assessment scope.
2. Use the minimum required privileges.
3. Avoid unnecessary repeated queries.
4. Do not attempt password spraying.
5. Do not modify domain configuration.
6. Avoid accessing sensitive share contents unless explicitly authorized.
7. Preserve evidence securely.
8. Document unsuccessful queries as well as successful ones.

---

## 11. Part 02 Completion Checklist

```text
[ ] Lab 06 — SMB Enumeration
[ ] Lab 07 — Share Enumeration
[ ] Lab 08 — User Enumeration
[ ] Lab 09 — Group Enumeration
[ ] Lab 10 — Domain Enumeration

[ ] Understand SMB enumeration.
[ ] Understand share access information.
[ ] Understand domain user enumeration.
[ ] Understand domain group enumeration.
[ ] Understand domain computer enumeration.
[ ] Understand domain SID structure.
[ ] Understand domain controller discovery.
[ ] Understand basic password policy enumeration.
[ ] Complete the consolidated enumeration report.
```

---

## 12. Final Assessment

Before moving to Part 03, answer the following questions:

1. What information can NetExec retrieve from an SMB service?
2. What is the difference between share enumeration and share access?
3. Why should share permissions and filesystem permissions be considered separately?
4. What is the difference between a local user and a domain user?
5. What is the purpose of Active Directory groups?
6. Why is LDAP useful for domain enumeration?
7. What is a domain controller?
8. How can DNS SRV records help identify domain controllers?
9. What is a domain SID?
10. Why should enumeration results be documented with their limitations?

### Completion Criteria

Part 02 is complete when:

- All five labs have been completed.
- Relevant commands have been tested in an authorized environment.
- Results have been documented.
- Enumeration limitations have been identified.
- The final assessment questions have been answered.

---

## 13. Next Section

**Part 03 — Protocols and Modules**

The next section focuses on protocol-specific functionality and NetExec modules.

Planned labs:

| Lab | Topic |
|---:|---|
| 11 | SMB Modules |
| 12 | LDAP Modules |
| 13 | WinRM Modules |
| 14 | MSSQL Modules |
| 15 | SSH Modules |
| 16 | RDP Modules |
| 17 | Module Arguments |
| 18 | Custom Module Exploration |

**Part 02 Complete — Enumeration**