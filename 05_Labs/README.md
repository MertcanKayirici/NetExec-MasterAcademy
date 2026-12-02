# NetExec Master Academy — Labs

## 1. Overview

Welcome to the practical laboratory section of NetExec Master Academy.

This section provides structured, hands-on exercises for learning how to use NetExec in authorized security assessments.

The labs progress from basic environment preparation and command execution to protocol-specific enumeration, real-world assessment workflows, CTF exercises, operational security, and automation.

Each laboratory is designed to reinforce practical knowledge through command examples, execution workflows, result interpretation, troubleshooting, and assessment exercises.

The objective is to develop the ability to use NetExec responsibly, understand its output, and organize assessment activities into repeatable workflows.

---

## 2. Learning Path

The Labs section contains seven parts.

<escape>
Part 01 — Basic Usage
        |
        v
Part 02 — Enumeration
        |
        v
Part 03 — Protocols and Modules
        |
        v
Part 04 — Real-World Assessments
        |
        v
Part 05 — CTF and Hack The Box
        |
        v
Part 06 — Operational Security
        |
        v
Part 07 — Automation
</escape>

| Part | Section | Focus |
|---|---|---|
| 01 | Basic Usage | Environment setup, installation, connections, targets, authentication |
| 02 | Enumeration | SMB, shares, users, groups, and domain information |
| 03 | Protocols and Modules | Protocol-specific capabilities and module usage |
| 04 | Real-World | Structured internal network and service assessments |
| 05 | CTF and HTB | Practical exercises in authorized training environments |
| 06 | Operational Security | Logging, detection, authentication safety, and operational impact |
| 07 | Automation | Bash, Python, bulk enumeration, and reporting |

---

## 3. Directory Structure

```text
05_Labs/
│
├── Part_01_Basic_Usage/
│   ├── 01_Lab_Environment.md
│   ├── 02_NetExec_Installation.md
│   ├── 03_Basic_Connection.md
│   ├── 04_Target_Specification.md
│   ├── 05_Basic_Authentication.md
│   └── README.md
│
├── Part_02_Enumeration/
│   ├── 06_SMB_Enumeration.md
│   ├── 07_Share_Enumeration.md
│   ├── 08_User_Enumeration.md
│   ├── 09_Group_Enumeration.md
│   ├── 10_Domain_Enumeration.md
│   └── README.md
│
├── Part_03_Protocols_and_Modules/
│   ├── 11_SMB_Modules.md
│   ├── 12_LDAP_Modules.md
│   ├── 13_WinRM_Modules.md
│   ├── 14_MSSQL_Modules.md
│   ├── 15_SSH_Modules.md
│   ├── 16_RDP_Modules.md
│   ├── 17_Module_Arguments.md
│   ├── 18_Custom_Module_Exploration.md
│   └── README.md
│
├── Part_04_Real_World/
│   ├── 19_Internal_Network_Assessment.md
│   ├── 20_Active_Directory_Enumeration.md
│   ├── 21_Windows_Domain_Assessment.md
│   ├── 22_Linux_and_SSH_Assessment.md
│   ├── 23_Database_Server_Assessment.md
│   ├── 24_Multi_Protocol_Assessment.md
│   ├── 25_Full_Network_Assessment.md
│   └── README.md
│
├── Part_05_CTF_and_HTB/
│   ├── 26_HTB_Basic_Enumeration.md
│   ├── 27_HTB_Active_Directory.md
│   ├── 28_TryHackMe_NetExec.md
│   ├── 29_CTF_Network_Enumeration.md
│   ├── 30_Final_CTF_Lab.md
│   └── README.md
│
├── Part_06_Operational_Security/
│   ├── 31_NetExec_Logging.md
│   ├── 32_Detection_and_Monitoring.md
│   ├── 33_Authentication_Safety.md
│   ├── 34_Rate_Limiting_and_Impact.md
│   └── README.md
│
├── Part_07_Automation/
│   ├── 35_Bash_Automation.md
│   ├── 36_Python_Automation.md
│   ├── 37_Bulk_Enumeration_and_Reporting.md
│   └── README.md
│
└── README.md
```

---

## 4. Part 01 — Basic Usage

**Directory:** `Part_01_Basic_Usage/`

This section introduces the NetExec laboratory environment and the fundamental operations required before performing an assessment.

### Labs

| Lab | Topic |
|---|---|
| 01 | Lab Environment |
| 02 | NetExec Installation |
| 03 | Basic Connection |
| 04 | Target Specification |
| 05 | Basic Authentication |

### Learning Outcomes

- Prepare an isolated assessment environment.
- Install and verify NetExec.
- Understand basic command structure.
- Specify individual targets and target ranges.
- Understand authentication parameters.
- Interpret basic connection results.

**Recommended starting point:** `01_Lab_Environment.md`

---

## 5. Part 02 — Enumeration

**Directory:** `Part_02_Enumeration/`

This section focuses on collecting information from accessible services and understanding the information exposed by network systems.

### Labs

| Lab | Topic |
|---|---|
| 06 | SMB Enumeration |
| 07 | Share Enumeration |
| 08 | User Enumeration |
| 09 | Group Enumeration |
| 10 | Domain Enumeration |

### Learning Outcomes

- Identify SMB service information.
- Enumerate accessible shares.
- Understand user enumeration results.
- Examine group membership information.
- Collect domain-related information.
- Organize enumeration findings.

**Recommended starting point:** `06_SMB_Enumeration.md`

---

## 6. Part 03 — Protocols and Modules

**Directory:** `Part_03_Protocols_and_Modules/`

This section explores NetExec's protocol-specific functionality and module system.

### Labs

| Lab | Topic |
|---|---|
| 11 | SMB Modules |
| 12 | LDAP Modules |
| 13 | WinRM Modules |
| 14 | MSSQL Modules |
| 15 | SSH Modules |
| 16 | RDP Modules |
| 17 | Module Arguments |
| 18 | Custom Module Exploration |

### Learning Outcomes

- Understand protocol-specific command structures.
- Inspect available modules.
- Examine module arguments.
- Distinguish built-in protocol options from modules.
- Explore module behavior using installed-version documentation.
- Understand how protocol capabilities differ.

### Important Note

NetExec functionality can vary between releases.

Before using a protocol or module, inspect the installed version's help output:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

List available modules for a protocol:

```bash
nxc smb -L
```

Inspect a module's supported arguments:

```bash
nxc smb -M <module_name> --options
```

Do not assume that every protocol supports the same modules or arguments.

**Recommended starting point:** `11_SMB_Modules.md`

---

## 7. Part 04 — Real-World Assessments

**Directory:** `Part_04_Real_World/`

This section combines previously learned concepts into structured assessment scenarios.

Instead of focusing on isolated commands, these labs emphasize planning, information collection, result interpretation, and reporting.

### Labs

| Lab | Topic |
|---|---|
| 19 | Internal Network Assessment |
| 20 | Active Directory Enumeration |
| 21 | Windows Domain Assessment |
| 22 | Linux and SSH Assessment |
| 23 | Database Server Assessment |
| 24 | Multi-Protocol Assessment |
| 25 | Full Network Assessment |

### Learning Outcomes

- Define assessment scope.
- Plan enumeration activities.
- Evaluate multiple services.
- Organize findings by target and protocol.
- Distinguish observations from confirmed findings.
- Prepare structured assessment reports.

### Assessment Workflow

```text
Scope Definition
       |
       v
Environment Verification
       |
       v
Target Identification
       |
       v
Service Enumeration
       |
       v
Protocol-Specific Assessment
       |
       v
Result Analysis
       |
       v
Evidence Collection
       |
       v
Final Reporting
```

**Recommended starting point:** `19_Internal_Network_Assessment.md`

---

## 8. Part 05 — CTF and Hack The Box

**Directory:** `Part_05_CTF_and_HTB/`

This section applies NetExec knowledge to controlled cybersecurity training environments.

The exercises are intended for systems and targets explicitly provided or authorized by the relevant training platform.

### Labs

| Lab | Topic |
|---|---|
| 26 | HTB Basic Enumeration |
| 27 | HTB Active Directory |
| 28 | TryHackMe NetExec |
| 29 | CTF Network Enumeration |
| 30 | Final CTF Lab |

### Learning Outcomes

- Work with training-environment target information.
- Perform structured enumeration.
- Interpret service and authentication results.
- Organize findings during CTF exercises.
- Document the assessment process.
- Combine multiple NetExec capabilities.

### Important Note

Training platform rules and target boundaries must always be respected.

Do not use these exercises as authorization to assess unrelated systems.

**Recommended starting point:** `26_HTB_Basic_Enumeration.md`

---

## 9. Part 06 — Operational Security

**Directory:** `Part_06_Operational_Security/`

This section introduces the operational considerations associated with using NetExec during security assessments.

It covers logging, detection, authentication safety, and the impact of assessment activity on monitored systems.

### Labs

| Lab | Topic |
|---|---|
| 31 | NetExec Logging |
| 32 | Detection and Monitoring |
| 33 | Authentication Safety |
| 34 | Rate Limiting and Impact |

### Learning Outcomes

- Understand NetExec logging.
- Preserve assessment evidence.
- Recognize common monitoring signals.
- Understand authentication-related risks.
- Consider account lockout policies.
- Reduce unnecessary operational impact.
- Coordinate assessment activities with system owners.

### Operational Principles

- Obtain authorization before testing.
- Respect defined assessment windows.
- Use approved accounts.
- Avoid unnecessary authentication attempts.
- Follow agreed operational limits.
- Preserve logs and evidence.
- Report unexpected service impact.

**Recommended starting point:** `31_NetExec_Logging.md`

---

## 10. Part 07 — Automation

**Directory:** `Part_07_Automation/`

This section focuses on building repeatable NetExec workflows through scripting and structured reporting.

### Labs

| Lab | Topic |
|---|---|
| 35 | Bash Automation |
| 36 | Python Automation |
| 37 | Bulk Enumeration and Reporting |

### Learning Outcomes

- Automate repetitive command execution.
- Process authorized target inventories.
- Use Bash for shell-based workflows.
- Integrate NetExec with Python.
- Handle external processes and errors.
- Preserve raw execution output.
- Normalize assessment data.
- Generate JSON and CSV reports.

### Expected Outcome

A small automation pipeline that processes an approved inventory, executes controlled assessment tasks, collects results, and produces structured reports.

**Recommended starting point:** `35_Bash_Automation.md`

---

## 11. Recommended Study Strategy

Follow the sections in numerical order.

### Beginner

Start with:

1. Part 01 — Basic Usage.
2. Part 02 — Enumeration.

Focus on understanding command syntax, target specification, authentication, and output interpretation.

### Intermediate

Continue with:

3. Part 03 — Protocols and Modules.
4. Part 04 — Real-World Assessments.

Focus on protocol differences and structured assessment workflows.

### Advanced Practice

Complete:

5. Part 05 — CTF and Hack The Box.
6. Part 06 — Operational Security.
7. Part 07 — Automation.

Focus on practical problem-solving, operational responsibility, and repeatability.

---

## 12. Laboratory Requirements

Before starting the exercises, prepare the following:

| Requirement | Purpose |
|---|---|
| Linux environment | Run NetExec |
| Python environment | Install and manage dependencies |
| NetExec | Perform protocol-based assessment |
| Authorized lab targets | Practice safely |
| Target inventory | Organize assessment scope |
| Text editor | Maintain scripts and notes |
| Git | Track changes to scripts and reports |
| Evidence directory | Preserve assessment results |

### Verify Installation

```bash
nxc --version
```

Inspect available protocols:

```bash
nxc --help
```

Inspect protocol-specific options:

```bash
nxc smb --help
```

The installed version's help output should be treated as the authoritative reference for available command-line options in that environment.

---

## 13. Command Placeholder Convention

Commands throughout this academy use placeholders to distinguish example values from actual laboratory information.

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | An approved individual target |
| `<authorized_target_range>` | An approved target range |
| `<authorized_hostname>` | An approved hostname |
| `<lab_username>` | An authorized laboratory account |
| `<lab_password>` | A laboratory password |
| `<lab_domain>` | The laboratory domain |
| `<domain_controller_fqdn>` | The domain controller's fully qualified domain name |
| `<module_name>` | A module available in the installed NetExec version |

Replace placeholders only with values belonging to an authorized environment.

---

## 14. General Reporting Template

Use the following structure to document laboratory results.

```markdown
# Laboratory Report

## Assessment Information

- Lab:
- Date:
- Environment:
- NetExec Version:
- Authorized Scope:

## Objective

Describe the purpose of the exercise.

## Methodology

Describe the operations performed.

## Results

Summarize the observed results.

## Evidence

List relevant output files and observations.

## Errors and Limitations

Document unsuccessful or incomplete operations.

## Conclusion

Summarize what was learned.
```

A report should clearly distinguish successful execution, observed information, confirmed findings, and unresolved questions.

---

## 15. Completion Checklist

### Basic Usage

- [ ] Prepare the laboratory environment.
- [ ] Install NetExec.
- [ ] Understand basic connections.
- [ ] Specify targets correctly.
- [ ] Understand authentication options.

### Enumeration

- [ ] Perform SMB enumeration.
- [ ] Examine accessible shares.
- [ ] Understand user enumeration.
- [ ] Examine group information.
- [ ] Collect domain information.

### Protocols and Modules

- [ ] Explore SMB functionality.
- [ ] Explore LDAP functionality.
- [ ] Explore WinRM functionality.
- [ ] Explore MSSQL functionality.
- [ ] Explore SSH functionality.
- [ ] Understand RDP support.
- [ ] Inspect module arguments.
- [ ] Explore available custom modules.

### Real-World Assessments

- [ ] Define assessment scope.
- [ ] Assess an internal network.
- [ ] Perform Active Directory enumeration.
- [ ] Assess Windows domain services.
- [ ] Assess Linux and SSH services.
- [ ] Assess database services.
- [ ] Combine multiple protocols.
- [ ] Produce a final assessment report.

### CTF and HTB

- [ ] Complete basic enumeration exercises.
- [ ] Practice Active Directory enumeration.
- [ ] Complete a TryHackMe exercise.
- [ ] Complete a network enumeration challenge.
- [ ] Complete the final CTF laboratory.

### Operational Security

- [ ] Understand logging.
- [ ] Recognize monitoring signals.
- [ ] Apply authentication safety practices.
- [ ] Understand operational impact.

### Automation

- [ ] Create Bash automation scripts.
- [ ] Create Python automation scripts.
- [ ] Process bulk target inventories.
- [ ] Generate structured reports.

---

## 16. Final Objective

After completing all 37 laboratories, you should be able to:

- Prepare and verify a NetExec environment.
- Use basic NetExec commands confidently.
- Perform protocol-specific enumeration.
- Understand the module system.
- Conduct structured assessments in authorized environments.
- Interpret and document results.
- Understand operational security considerations.
- Automate repetitive assessment tasks.
- Produce structured technical reports.

The purpose of this laboratory collection is to turn theoretical knowledge into practical capability.

**Learn the command. Understand the result. Verify the evidence. Document the finding.**