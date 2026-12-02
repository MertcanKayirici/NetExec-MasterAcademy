# 03 - Why NetExec Was Created

> **NetExec Master Academy — Part 01: Introduction**

---

## 1. Overview

NetExec did not appear as an entirely new project.

It evolved from an existing network security tool called **CrackMapExec (CME)**.

CrackMapExec was originally created to provide security professionals with a practical way to interact with Windows networks, particularly environments using SMB and Active Directory.

Over time, the project gained additional functionality, protocol support, and contributions from the security community.

However, development and maintenance challenges eventually affected the project's development model.

In 2023, active community contributors continued the project under a new name: **NetExec**.

Understanding this transition helps explain the project's history, development goals, and community-driven approach.

---

## 2. Learning Objectives

After completing this lesson, you will be able to:

- Explain the origins of NetExec.
- Understand why CrackMapExec was developed.
- Describe the challenges that affected the original project.
- Explain the transition from CrackMapExec to NetExec.
- Understand the importance of community-driven development.
- Distinguish the project's historical name from its current identity.
- Recognize the development goals behind NetExec.

---

## 3. The Problem Before NetExec

Network security assessments often require interaction with multiple systems and services.

In Windows and Active Directory environments, security professionals may need to:

- Identify accessible network services.
- Test authentication.
- Enumerate domain information.
- Review share permissions.
- Interact with remote systems.
- Perform authorized assessment operations.

Historically, these activities could require several different utilities and individual command sequences.

This created practical challenges:

- Different tools had different command structures.
- Repeating operations across multiple targets required additional effort.
- Authentication workflows could become complicated.
- Collecting and organizing results required additional work.
- Security professionals needed to understand several tools to complete related tasks.

A unified tool could simplify these workflows by providing a consistent interface for supported network operations.

This was part of the problem space addressed by CrackMapExec.

---

## 4. The Origins of CrackMapExec

CrackMapExec was initially created in **2015 by byt3bl33d3r**.

The project was developed as a network execution tool, with a strong focus on Windows network environments.

It provided functionality that helped security professionals interact with remote systems and perform network assessment operations.

As the project evolved, it became widely used in penetration testing and Active Directory security assessments.

### 4.1 Early Project Direction

The original project focused heavily on Windows network environments.

Important areas included:

- SMB communication.
- Authentication testing.
- Remote system interaction.
- Network enumeration.
- Active Directory-related assessment workflows.

The project gradually expanded beyond its initial capabilities.

### 4.2 Growth of the Project

As more users adopted CrackMapExec, additional functionality and improvements were introduced.

The project benefited from contributions by developers and security researchers.

These contributions helped expand its capabilities and made it useful across a wider range of assessment scenarios.

---

## 5. CrackMapExec Maintenance and Development

In 2019, **mpgn_x64** began maintaining CrackMapExec.

The project continued to receive new functionality, improvements, and bug fixes during this period.

The maintainer worked on the project for approximately four years.

However, the development process also faced challenges.

### 5.1 Development and Repository Challenges

According to the current NetExec project maintainers, the development process involved both private and public repositories.

Community contributions were not always easy to integrate into the project.

The maintainers also described a codebase discrepancy of approximately six to eight months between the repositories.

This created several problems:

- Community contributions were harder to merge.
- Development changes were not always synchronized.
- Maintaining consistent codebases became more difficult.
- Community-driven development was reduced.
- New features and fixes could become harder to coordinate.

These challenges affected the project's long-term maintenance model.

### 5.2 End of the Original Maintainer's Role

In September 2023, mpgn_x64 retired from maintaining CrackMapExec.

This created an important transition point for the project.

The remaining active contributors had to decide how development and maintenance should continue.

---

## 6. Why the Project Became NetExec

Following the end of the previous maintainer's role, several active contributors decided to continue the project together.

The project transitioned to a new name:

**NetExec — The Network Execution Tool**

The transition was not simply a name change.

It represented a decision to continue development under a community-driven model.

The new project aimed to provide:

- Fully open-source development.
- More accessible community contributions.
- Shared project maintenance.
- Continued feature development.
- Bug fixes and improvements.
- Regular updates for users.

The maintainers explicitly described their intention to keep the project community-driven and actively maintained.

### 6.1 The New Development Model

The NetExec project is maintained through community participation.

Contributors can participate in development through mechanisms such as:

- Reporting issues.
- Submitting pull requests.
- Reviewing changes.
- Discussing proposed improvements.
- Contributing documentation.
- Testing new functionality.

This model allows development to continue through collaboration rather than depending entirely on a single maintainer.

### 6.2 Why Community Development Matters

Open-source projects depend on sustainable development and maintenance.

A community-driven model can provide several advantages:

| Area | Potential Benefit |
|---|---|
| Maintenance | More than one contributor can maintain the project |
| Bug Fixes | Issues can be investigated and addressed collaboratively |
| Development | New functionality can be proposed by contributors |
| Documentation | Users can help improve technical documentation |
| Testing | More contributors can identify compatibility problems |
| Sustainability | Project development is less dependent on one individual |

Community participation does not automatically guarantee that every contribution will be accepted or that every issue will be resolved quickly.

However, it creates a collaborative structure for continued development.

---

## 7. CrackMapExec vs. NetExec

NetExec is the continuation of the CrackMapExec project under a new name and development model.

Understanding the relationship between them is important.

| Category | CrackMapExec | NetExec |
|---|---|---|
| Original project | Original project name | Continuation of the project |
| Initial creation | 2015 | 2023 transition |
| Original creator | byt3bl33d3r | Community continuation |
| Historical maintenance | mpgn_x64 and contributors | Community maintainers |
| Development model | Earlier project maintenance structure | Community-driven maintenance |
| Command name | `crackmapexec` / `cme` in historical usage | `nxc` |
| Project identity | Historical project name | Current project name |

The transition should not be understood as two completely unrelated tools.

NetExec continues the work of the original CrackMapExec project.

### 7.1 Command Name Transition

One visible difference is the command-line executable.

Historical CrackMapExec installations commonly used:

```bash
crackmapexec
```

Some installations and environments also used:

```bash
cme
```

NetExec uses:

```bash
nxc
```

Example:

```bash
nxc smb <authorized_target>
```

When following older tutorials, remember that commands may use historical executable names or options.

Always verify commands against the documentation for your installed NetExec version.

---

## 8. Timeline of the Project

The following timeline summarizes the major historical milestones.

```text
2015
  |
  | CrackMapExec is created
  | by byt3bl33d3r
  |
  v
2019
  |
  | mpgn_x64 begins maintaining
  | the project
  |
  v
2019 - 2023
  |
  | New features, improvements,
  | and community contributions
  |
  v
September 2023
  |
  | mpgn_x64 retires from
  | project maintenance
  |
  v
2023
  |
  | Active contributors continue
  | the project as NetExec
  |
  v
NetExec
  |
  | Community-driven development
  | and maintenance
  |
  v
Ongoing Development
```

The timeline is based on the project's own historical description.

---

## 9. What NetExec Aims to Improve

The transition to NetExec established a clear direction for continued project development.

### 9.1 Accessible Contributions

The project aims to make community participation more accessible.

Developers and security researchers can contribute through the public repository.

### 9.2 Collaborative Maintenance

Project maintenance is handled through community participation.

This helps distribute development responsibilities.

### 9.3 Continued Development

The project aims to continue improving existing functionality while introducing new features.

### 9.4 Open-Source Availability

NetExec is maintained as a free and open-source project.

Its source code and development activity are publicly available through its GitHub repository.

### 9.5 Documentation and Community Support

The project provides documentation and community discussion channels.

These resources help users understand the tool and participate in its development.

---

## 10. Why This History Matters to Users

Understanding the project's history is useful for practical reasons.

### 10.1 Older Tutorials May Use Different Commands

Documentation written for CrackMapExec may contain commands that differ from current NetExec usage.

For example:

```bash
crackmapexec smb <authorized_target>
```

The corresponding NetExec command is:

```bash
nxc smb <authorized_target>
```

Do not assume that every historical command or option is identical.

### 10.2 Documentation May Be Outdated

Older guides may describe functionality that has changed.

Before applying an example:

1. Identify the tool version used by the guide.
2. Compare the command with current documentation.
3. Check the installed protocol help.
4. Test the command in an authorized laboratory environment.

### 10.3 Historical Context Helps Explain the Project

NetExec's architecture and development direction are easier to understand when viewed as an evolution of CrackMapExec.

Its history explains why the project retains many established concepts while continuing under a new name and maintenance structure.

---

## 11. Practical Exercises

### Exercise 1 — Project History

Answer the following questions:

1. In which year was CrackMapExec originally created?
2. Who created the original project?
3. Who began maintaining it in 2019?
4. When did the previous maintainer retire?
5. Which contributors continued the project under the NetExec name?

### Exercise 2 — Compare Command Names

Identify the difference between the historical and current command names.

```bash
crackmapexec smb <authorized_target>
```

```bash
nxc smb <authorized_target>
```

Explain why older tutorials may use a different executable name.

### Exercise 3 — Development Challenges

List three challenges described by the NetExec maintainers regarding the earlier development process.

Explain how a community-driven development model can help address them.

### Exercise 4 — Research the Official Repository

Visit the official repository:

https://github.com/Pennyw0rth/NetExec

Identify:

- The current project name.
- The project's purpose.
- How users can report problems.
- How developers can contribute.
- Where documentation is provided.

Record your findings.

---

## 12. Knowledge Check

**1. In which year was CrackMapExec originally created?**

A. 2012

B. 2015

C. 2019

D. 2023

**2. Who originally created CrackMapExec?**

A. mpgn_x64

B. byt3bl33d3r

C. NeffIsBack

D. Marshall-Hallenbeck

**3. Who began maintaining CrackMapExec in 2019?**

A. mpgn_x64

B. byt3bl33d3r

C. zblurx

D. NeffIsBack

**4. When did mpgn_x64 retire from maintaining the project?**

A. 2015

B. 2019

C. September 2023

D. January 2024

**5. Why did the active contributors continue the project as NetExec?**

A. To replace the Python programming language

B. To establish a community-driven and actively maintained project

C. To discontinue all existing functionality

D. To create a commercial-only product

**6. Which command is associated with the current NetExec project?**

A. `nmap`

B. `cme`

C. `nxc`

D. `wireshark`

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | C |

---

## 13. Key Takeaways

- NetExec evolved from the original CrackMapExec project.
- CrackMapExec was created in 2015 by byt3bl33d3r.
- mpgn_x64 began maintaining the project in 2019.
- The previous maintainer retired in September 2023.
- Repository synchronization and contribution difficulties affected the earlier development process.
- Active contributors continued the project under the NetExec name.
- NetExec adopted a community-driven development and maintenance approach.
- The current command-line executable is `nxc`.
- Older CrackMapExec tutorials may contain historical commands and outdated instructions.
- Understanding the project's history helps users follow current documentation correctly.

---

## 14. Next Lesson

In the next lesson, we will examine the historical development of CrackMapExec and NetExec in more detail.

We will explore the major stages of the project's evolution, its maintenance periods, and the transition into the current NetExec project.

**Next Lesson: 04 — History and Evolution**

---

## 15. References

- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec Documentation](https://www.netexec.wiki/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>