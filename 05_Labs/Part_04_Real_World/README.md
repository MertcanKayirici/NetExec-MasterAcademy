# Part 04 — Real-World Assessment

## Overview

This section focuses on applying NetExec in realistic, authorized network assessment scenarios.

The labs combine individual protocol techniques into practical assessment workflows. Instead of examining services in isolation, you will learn how to collect, compare, and interpret information from multiple systems and protocols.

The emphasis is on structured methodology, evidence collection, access analysis, and professional reporting.

## Learning Objectives

By completing this section, you should be able to:

- Plan an authorized internal network assessment.
- Identify and document network assets.
- Discover exposed network services.
- Perform SMB enumeration and share assessment.
- Enumerate Active Directory through LDAP.
- Assess Windows remote-management services.
- Evaluate MSSQL authentication and permissions.
- Assess Linux systems through SSH.
- Examine RDP service accessibility and authentication.
- Correlate results across multiple protocols.
- Identify configuration inconsistencies.
- Collect and preserve assessment evidence.
- Produce a consolidated network assessment report.

## Lab Structure

| Lab | Title | Main Focus |
|---|---|---|
| 19 | Internal Network Assessment | Internal network discovery and enumeration |
| 20 | Active Directory Enumeration | Active Directory information gathering |
| 21 | Windows Domain Assessment | Windows domain infrastructure assessment |
| 22 | Linux and SSH Assessment | Linux service and SSH assessment |
| 23 | Database Server Assessment | MSSQL authentication and database enumeration |
| 24 | Multi-Protocol Assessment | Cross-protocol assessment and correlation |
| 25 | Full Network Assessment | Complete assessment workflow |

## Labs

### Lab 19 — Internal Network Assessment

**File:** `19_Internal_Network_Assessment.md`

Focus:

- Internal network assessment methodology.
- Authorized target identification.
- Host and service discovery.
- Initial NetExec enumeration.
- Assessment documentation.

### Lab 20 — Active Directory Enumeration

**File:** `20_Active_Directory_Enumeration.md`

Focus:

- Active Directory environment identification.
- LDAP connectivity.
- Domain information.
- User enumeration.
- Group enumeration.
- Computer object enumeration.
- Directory information analysis.

### Lab 21 — Windows Domain Assessment

**File:** `21_Windows_Domain_Assessment.md`

Focus:

- Windows domain infrastructure.
- SMB authentication.
- Share enumeration.
- Windows service accessibility.
- WinRM and RDP assessment.
- Domain and local account distinctions.

### Lab 22 — Linux and SSH Assessment

**File:** `22_Linux_and_SSH_Assessment.md`

Focus:

- Linux service identification.
- SSH connectivity.
- Authorized authentication.
- Account context.
- Linux assessment documentation.

### Lab 23 — Database Server Assessment

**File:** `23_Database_Server_Assessment.md`

Focus:

- MSSQL service identification.
- SQL Server authentication.
- Database enumeration.
- Table enumeration.
- Server-role permissions.
- Encryption-related observations.

### Lab 24 — Multi-Protocol Assessment

**File:** `24_Multi_Protocol_Assessment.md`

Focus:

- SMB assessment.
- LDAP assessment.
- WinRM assessment.
- MSSQL assessment.
- SSH assessment.
- RDP assessment.
- Cross-protocol result correlation.

### Lab 25 — Full Network Assessment

**File:** `25_Full_Network_Assessment.md`

Focus:

- Assessment scope definition.
- Host and service discovery.
- Asset inventory.
- Multi-protocol enumeration.
- Authentication and authorization analysis.
- Evidence collection.
- Risk classification.
- Final assessment reporting.

---

## Recommended Learning Order

Complete the labs in numerical order.

```text
Internal Network Assessment
          |
          v
Active Directory Enumeration
          |
          v
Windows Domain Assessment
          |
          v
Linux and SSH Assessment
          |
          v
Database Server Assessment
          |
          v
Multi-Protocol Assessment
          |
          v
Full Network Assessment
```

The sequence moves from individual infrastructure components toward a complete network assessment.

## Required Knowledge

Before starting this section, you should understand:

- NetExec installation and basic usage.
- Target specification.
- Authentication parameters.
- SMB enumeration.
- LDAP enumeration.
- Protocol-specific options.
- NetExec module usage.
- Basic network service discovery.

Refer to the earlier sections when you need to review these topics.

## Assessment Principles

All labs must follow these principles:

1. **Authorization:** Test only explicitly authorized systems.
2. **Scope:** Respect the defined target range and exclusions.
3. **Accuracy:** Verify observations before classifying findings.
4. **Separation:** Distinguish authentication from authorization.
5. **Evidence:** Associate findings with collected evidence.
6. **Confidentiality:** Protect credentials and sensitive output.
7. **Impact Awareness:** Avoid unnecessary service disruption.
8. **Reporting:** Document limitations and unverified assumptions.

## Completion Checklist

- [ ] Lab 19 — Internal Network Assessment
- [ ] Lab 20 — Active Directory Enumeration
- [ ] Lab 21 — Windows Domain Assessment
- [ ] Lab 22 — Linux and SSH Assessment
- [ ] Lab 23 — Database Server Assessment
- [ ] Lab 24 — Multi-Protocol Assessment
- [ ] Lab 25 — Full Network Assessment

## Section Completion Criteria

You have completed this section when you can:

- Build an asset inventory.
- Identify exposed services.
- Assess Windows and Linux infrastructure.
- Perform authorized protocol-specific enumeration.
- Interpret authentication results correctly.
- Correlate information from multiple protocols.
- Distinguish confirmed findings from assumptions.
- Produce a structured network assessment report.

## Next Section

**Part 05 — CTF and Hack The Box**

The next section applies NetExec techniques in intentionally vulnerable training environments.

You will practice:

- CTF-oriented enumeration.
- Hack The Box environment assessment.
- Active Directory lab scenarios.
- TryHackMe exercises.
- Network enumeration challenges.
- A final integrated CTF lab.

**End of Part 04 — Real-World Assessment**