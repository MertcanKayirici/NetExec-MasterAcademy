# Part 03 — Protocols and Modules

> **NetExec Master Academy**  
> **Section:** 05 — Labs  
> **Part:** 03 — Protocols and Modules  
> **Level:** Intermediate to Advanced  
> **Focus:** Protocol-specific functionality, module usage, module arguments, and custom module exploration.

---

## 1. Overview

This part focuses on understanding how NetExec interacts with different network protocols and how its module system extends protocol functionality.

You will explore protocol-specific commands, discover available modules, inspect module options, and understand how to configure and execute modules.

The final labs introduce module source-code exploration and the fundamentals of custom module development.

### Learning Objectives

By completing this part, you should be able to:

- Understand protocol-specific NetExec functionality.
- Identify the purpose of SMB, LDAP, WinRM, MSSQL, SSH, and RDP.
- Discover available protocol modules.
- Distinguish built-in protocol options from module functionality.
- Inspect module-specific configuration.
- Use module arguments correctly.
- Understand module execution behavior.
- Explore NetExec's Python module architecture.
- Identify module dependencies and lifecycle methods.
- Create and validate a basic educational custom module.

---

## 2. Lab Structure

This part contains eight sequential labs.

| Lab | Title | Main Focus |
|---|---|---|
| 11 | [SMB Modules](11_SMB_Modules.md) | SMB-specific modules |
| 12 | [LDAP Modules](12_LDAP_Modules.md) | LDAP functionality and module exploration |
| 13 | [WinRM Modules](13_WinRM_Modules.md) | WinRM-specific functionality |
| 14 | [MSSQL Modules](14_MSSQL_Modules.md) | MSSQL protocol functionality |
| 15 | [SSH Modules](15_SSH_Modules.md) | SSH-specific functionality |
| 16 | [RDP Modules](16_RDP_Modules.md) | RDP protocol functionality |
| 17 | [Module Arguments](17_Module_Arguments.md) | Module selection and configuration |
| 18 | [Custom Module Exploration](18_Custom_Module_Exploration.md) | Module architecture and source-code exploration |

---

## 3. Learning Path

Follow the labs in numerical order.

```text
Part 03 — Protocols and Modules
              |
              v
    Protocol-Specific Functionality
              |
     +--------+--------+
     |        |        |
     v        v        v
    SMB     LDAP     WinRM
     |        |        |
     +--------+--------+
              |
              v
       MSSQL / SSH / RDP
              |
              v
       Module Discovery
              |
              v
       Module Arguments
              |
              v
       Custom Module
              |
              v
       Part 03 Complete
```

### Recommended Progression

**Stage 1 — Protocol Exploration**

Labs 11–16 introduce protocol-specific functionality.

Focus on:

- Protocol purpose.
- Connection requirements.
- Authentication.
- Available commands.
- Module availability.
- Result interpretation.

**Stage 2 — Module Configuration**

Lab 17 focuses on module arguments.

Learn:

- Module discovery.
- Module selection.
- Option inspection.
- Key-value configuration.
- Parameter validation.
- Troubleshooting.

**Stage 3 — Module Development**

Lab 18 introduces module internals.

Learn:

- Python module structure.
- `NXCModule`.
- Module metadata.
- Lifecycle methods.
- Module context.
- Dependency inspection.
- Custom module validation.

---

## 4. Protocol Reference

The following table summarizes the protocols covered in this part.

| Protocol | Typical Port | Primary Purpose |
|---|---:|---|
| SMB | 445 | Windows file sharing and network services |
| LDAP | 389 / 636 | Directory services |
| WinRM | 5985 / 5986 | Windows remote management |
| MSSQL | 1433 | Microsoft SQL Server |
| SSH | 22 | Secure remote access |
| RDP | 3389 | Remote desktop access |

Ports shown are common defaults. Actual deployments may use different ports.

### Protocol Selection

General command structure:

```bash
nxc <protocol> <target> [options]
```

Examples:

```bash
nxc smb <authorized_target>
```

```bash
nxc ldap <authorized_target>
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

Always inspect the installed version's protocol help before using an option:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

---

## 5. Module System Reference

NetExec modules provide additional functionality beyond standard protocol operations.

### Module Discovery

```bash
nxc smb -L
```

### Module Selection

```bash
-M <module_name>
```

### Module Option Inspection

```bash
nxc smb -M <module_name> --options
```

### Module Configuration

```bash
-o KEY=value
```

### General Execution Pattern

```bash
nxc <protocol> <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

The module name and option names must match the installed version's actual module implementation.

### Important Distinction

| Component | Responsibility |
|---|---|
| Protocol | Defines the communication method |
| Built-in protocol options | Configure protocol operations |
| Module | Provides additional functionality |
| Module arguments | Configure module behavior |
| Authentication | Establishes the supplied identity and credentials |

Not every protocol supports the same modules or module arguments.

---

## 6. Module Development Reference

Lab 18 introduces the internal structure of NetExec modules.

### Important Components

| Component | Purpose |
|---|---|
| `NXCModule` | Main module class |
| `name` | Module identifier |
| `description` | Module description |
| `supported_protocols` | Protocol compatibility |
| `options()` | Module configuration |
| `on_login()` | Successful authentication hook |
| `on_admin_login()` | Administrative authentication hook |
| `context` | Execution context and logging |

The exact interface must be verified against the installed NetExec source version.

### Source Directories

```text
NetExec/
└── nxc/
    ├── modules/
    ├── protocols/
    ├── loaders/
    ├── helpers/
    ├── connection.py
    └── context.py
```

### Development Principles

- Inspect existing modules before implementing new ones.
- Follow the project's module interface.
- Validate configuration.
- Document dependencies.
- Use NetExec's context logger.
- Review potential side effects.
- Test only in an isolated or authorized environment.

---

## 7. Practical Skills Checklist

Use this checklist to evaluate your progress.

### Protocol Knowledge

- [ ] Understand SMB functionality.
- [ ] Understand LDAP functionality.
- [ ] Understand WinRM functionality.
- [ ] Understand MSSQL functionality.
- [ ] Understand SSH functionality.
- [ ] Understand RDP functionality.
- [ ] Identify common protocol ports.
- [ ] Interpret protocol-specific results.

### Module Usage

- [ ] List available modules.
- [ ] Identify protocol compatibility.
- [ ] Select modules using `-M`.
- [ ] Inspect module options.
- [ ] Configure modules using `-o`.
- [ ] Distinguish module options from protocol options.
- [ ] Validate required parameters.
- [ ] Troubleshoot module errors.

### Module Development

- [ ] Locate module source files.
- [ ] Inspect the module loader.
- [ ] Understand `NXCModule`.
- [ ] Understand module metadata.
- [ ] Understand lifecycle methods.
- [ ] Identify dependencies.
- [ ] Create an educational custom module.
- [ ] Validate module discovery.
- [ ] Review module security and side effects.

---

## 8. Recommended Working Environment

Use an isolated lab environment containing only systems you own or are explicitly authorized to assess.

### Suggested Components

| Component | Purpose |
|---|---|
| Linux VM | NetExec execution environment |
| Windows VM | SMB, WinRM, and RDP practice |
| Active Directory lab | LDAP and domain-related practice |
| SQL Server lab | MSSQL practice |
| Linux VM | SSH practice |
| Python environment | Module source-code exploration |

### Operational Recommendations

1. Keep lab credentials separate from real credentials.
2. Use dedicated test accounts.
3. Record the NetExec version.
4. Verify protocol availability before testing.
5. Avoid unnecessary authentication attempts.
6. Review module behavior before execution.
7. Record findings and unexpected behavior.
8. Preserve the lab environment's original state.

---

## 9. Assessment and Completion Criteria

Part 03 is complete when you can demonstrate the following skills.

| Assessment Area | Completion Criteria |
|---|---|
| Protocol knowledge | Explain the six covered protocols |
| Protocol usage | Select the appropriate NetExec protocol |
| Module discovery | Identify available modules |
| Module configuration | Inspect and configure module options |
| Argument handling | Understand `-M` and `-o` |
| Troubleshooting | Diagnose common module errors |
| Source exploration | Locate and inspect module implementations |
| Development | Understand the basic custom module structure |
| Security review | Identify potential module side effects |
| Documentation | Produce a module execution report |

### Final Practical Assessment

Complete the following tasks in an authorized lab:

1. Identify an available protocol.
2. Inspect its command-line help.
3. Discover its available modules.
4. Select a compatible module.
5. Inspect the module's options.
6. Document required parameters.
7. Execute an appropriate read-only operation if available.
8. Record the output.
9. Inspect the module's source code.
10. Explain how the module is loaded and executed.

### Final Report

```markdown
# Part 03 — Final Assessment Report

## Environment

- Operating System:
- NetExec Version:
- Lab Configuration:

## Protocols

- SMB:
- LDAP:
- WinRM:
- MSSQL:
- SSH:
- RDP:

## Module Exploration

- Modules Discovered:
- Module Selected:
- Required Options:
- Optional Options:

## Module Execution

- Execution Command:
- Result:
- Errors:
- Observations:

## Source Code Exploration

- Module Structure:
- Metadata:
- Lifecycle Methods:
- Dependencies:

## Security Review

- Potential Side Effects:
- Permission Requirements:
- Operational Risks:

## Conclusion

Summarize the protocol and module skills
demonstrated during this assessment.
```

---

## 10. Important Notes

- Module availability depends on the installed NetExec version.
- Module options may change between releases.
- Some functionality is implemented as built-in protocol options rather than standalone modules.
- An empty module list does not automatically mean the protocol is unsupported.
- Authentication success does not automatically imply administrative privileges.
- Module execution can have operational side effects.
- Always inspect module documentation and source code when behavior is unclear.

---

## 11. References

- [NetExec Official Documentation](https://www.netexec.wiki/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Module Documentation](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec Module Source Directory](https://github.com/Pennyw0rth/NetExec/tree/main/nxc/modules)
- [NetExec Protocol Implementations](https://github.com/Pennyw0rth/NetExec/tree/main/nxc/protocols)

---

## 12. Part Completion

**Part 03 — Protocols and Modules: Complete**

You have explored NetExec's major protocol interfaces, module discovery, module configuration, and the fundamentals of custom module architecture.

The next part moves from individual protocol and module operations toward practical, multi-step assessment scenarios.

**Next Part:** Part 04 — Real-World Assessments

**Next Lab:** `19_Internal_Network_Assessment.md`

**Academy Progression:**

```text
Part 01 — Basic Usage                  Completed
Part 02 — Enumeration                  Completed
Part 03 — Protocols and Modules        Completed
Part 04 — Real-World Assessments       Next
Part 05 — CTF and HTB                  Upcoming
Part 06 — Operational Security         Upcoming
Part 07 — Automation                   Upcoming
```