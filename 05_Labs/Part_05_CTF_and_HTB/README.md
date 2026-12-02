# Part 05 — CTF and Hack The Box

## Overview

This section applies NetExec knowledge to controlled Capture The Flag (CTF) environments and authorized Hack The Box and TryHackMe machines.

The objective is to move beyond isolated commands and practice a structured assessment workflow. Each lab introduces a different scenario, progressively building the ability to identify services, enumerate protocols, interpret results, correlate findings, and document evidence.

All exercises must be performed against machines and networks explicitly authorized for testing.

## Learning Objectives

By completing this section, you will be able to:

- Prepare a controlled CTF assessment environment.
- Identify exposed network services.
- Select appropriate NetExec protocols.
- Perform SMB and Active Directory enumeration.
- Validate explicitly authorized credentials.
- Analyze multiple services within a single assessment.
- Explore NetExec modules available in your installation.
- Correlate findings from different protocols.
- Collect reproducible evidence.
- Produce a structured technical report.

## Lab Structure

| Lab | Title | Main Focus |
|---|---|---|
| 26 | HTB Basic Enumeration | Initial discovery and service enumeration |
| 27 | HTB Active Directory | SMB, LDAP, and domain enumeration |
| 28 | TryHackMe NetExec | Applying NetExec in guided learning environments |
| 29 | CTF Network Enumeration | Multi-service discovery and correlation |
| 30 | Final CTF Lab | Complete assessment and reporting workflow |

---

## Lab 26 — HTB Basic Enumeration

**File:** `26_HTB_Basic_Enumeration.md`

### Objectives

- Prepare an authorized Hack The Box target.
- Identify reachable services.
- Perform initial Nmap discovery.
- Select relevant NetExec protocols.
- Enumerate available service information.
- Record initial findings.

### Key Topics

- HTB lab connectivity.
- Target scope.
- Nmap service discovery.
- SMB enumeration.
- SSH service validation.
- Basic evidence collection.

**Expected Outcome:** A service inventory and initial enumeration report for an assigned HTB machine.

---

## Lab 27 — HTB Active Directory

**File:** `27_HTB_Active_Directory.md`

### Objectives

- Identify Active Directory services.
- Understand domain and domain controller information.
- Perform authorized SMB enumeration.
- Perform LDAP enumeration.
- Identify users, groups, and computers.
- Correlate domain-related findings.

### Key Topics

- SMB and LDAP.
- Domain identification.
- User enumeration.
- Group enumeration.
- Computer enumeration.
- Authentication validation.
- Domain assessment documentation.

**Expected Outcome:** An Active Directory enumeration summary based on observed lab results.

---

## Lab 28 — TryHackMe NetExec

**File:** `28_TryHackMe_NetExec.md`

### Objectives

- Prepare a TryHackMe environment.
- Understand how NetExec fits into guided security exercises.
- Identify relevant services.
- Practice protocol-specific enumeration.
- Interpret command output.
- Document the assessment process.

### Key Topics

- TryHackMe room preparation.
- Network connectivity.
- NetExec command structure.
- Protocol selection.
- Enumeration workflows.
- Troubleshooting.
- Lab notes and evidence.

**Expected Outcome:** A documented NetExec exercise completed within an authorized TryHackMe environment.

---

## Lab 29 — CTF Network Enumeration

**File:** `29_CTF_Network_Enumeration.md`

### Objectives

- Perform structured network discovery.
- Identify multiple exposed services.
- Select the appropriate NetExec protocol for each service.
- Enumerate available information.
- Correlate findings across protocols.
- Build an evidence matrix.

### Key Topics

- Network discovery.
- Service inventory.
- SMB enumeration.
- LDAP enumeration.
- SSH, WinRM, MSSQL, and RDP validation.
- Cross-protocol analysis.
- Evidence collection.

**Expected Outcome:** A multi-protocol enumeration report with correlated findings.

---

## Lab 30 — Final CTF Lab

**File:** `30_Final_CTF_Lab.md`

### Objectives

- Combine the skills from previous labs.
- Conduct an end-to-end assessment.
- Validate authorized credentials.
- Explore available NetExec modules.
- Correlate service and authentication results.
- Produce a professional technical report.

### Key Topics

- Assessment planning.
- Initial discovery.
- Protocol validation.
- SMB and Active Directory enumeration.
- Protocol-specific assessment.
- Module discovery.
- Cross-protocol correlation.
- Evidence management.
- Final reporting.

**Expected Outcome:** A complete CTF assessment report supported by documented evidence.

---

## Recommended Learning Order

Follow the labs sequentially:

```text
Lab 26 — HTB Basic Enumeration
        |
        v
Lab 27 — HTB Active Directory
        |
        v
Lab 28 — TryHackMe NetExec
        |
        v
Lab 29 — CTF Network Enumeration
        |
        v
Lab 30 — Final CTF Lab
```

Each lab builds on concepts introduced earlier. Completing them in order provides a gradual transition from basic service discovery to complete assessment workflows.

## General Lab Guidelines

### 1. Authorization and Scope

- Use only assigned CTF targets.
- Respect platform rules and machine-specific restrictions.
- Do not scan unrelated infrastructure.
- Do not reuse discovered credentials outside the authorized environment.
- Stop testing when the authorized scope expires or changes.

### 2. Command Verification

NetExec syntax and available functionality can change between releases.

Before using an unfamiliar option, inspect the installed help:

```bash
nxc --help
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

For module discovery:

```bash
nxc smb -L
nxc ldap -L
```

Inspect module-specific options before execution:

```bash
nxc smb -M <module_name> --options
```

### 3. Evidence Management

Maintain a separate record for each lab:

```text
lab-results/
├── lab-26/
│   ├── notes.md
│   └── evidence/
├── lab-27/
│   ├── notes.md
│   └── evidence/
├── lab-28/
│   ├── notes.md
│   └── evidence/
├── lab-29/
│   ├── notes.md
│   └── evidence/
└── lab-30/
    ├── notes.md
    ├── evidence/
    └── final-report.md
```

Avoid storing real credentials in notes, scripts, or shared reports.

### 4. Result Interpretation

For every finding, distinguish between:

- Service availability.
- Successful protocol communication.
- Successful authentication.
- Authorization to perform an operation.
- Administrative privileges.
- Confirmed security impact.

These are different concepts and must not be treated as interchangeable.

---

## Completion Checklist

### Environment Preparation

- [ ] Understand the authorized CTF scope.
- [ ] Prepare the lab network connection.
- [ ] Verify NetExec installation.
- [ ] Verify Nmap installation.

### Enumeration

- [ ] Complete Lab 26.
- [ ] Complete Lab 27.
- [ ] Complete Lab 28.
- [ ] Complete Lab 29.

### Final Assessment

- [ ] Complete Lab 30.
- [ ] Perform multi-protocol enumeration.
- [ ] Interpret authentication and permission results correctly.
- [ ] Collect evidence.
- [ ] Complete the final report.

---

## Section Completion

After completing all five labs, you should be comfortable applying NetExec in structured CTF environments.

You should be able to move from an assigned target to a documented assessment without relying on random command execution.

**Next Section:** Part 06 — Operational Security

This section focuses on logging, detection, authentication safety, rate limiting, and understanding the operational impact of NetExec activities.