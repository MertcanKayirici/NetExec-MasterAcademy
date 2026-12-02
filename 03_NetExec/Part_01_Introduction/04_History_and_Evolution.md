# 04 - History and Evolution

> **NetExec Master Academy — Part 01: Introduction**

---

## 1. Overview

NetExec is the result of several years of development, maintenance, and community contributions.

Its history begins with CrackMapExec, a network security assessment tool originally created in 2015.

Over time, the project evolved through different maintenance periods, gained new functionality, and became an important tool for working with Windows networks and other supported protocols.

In 2023, the project continued under the name NetExec.

Understanding this evolution provides useful context for the tool's current identity, command-line interface, development model, and documentation.

---

## 2. Learning Objectives

After completing this lesson, you will be able to:

- Describe the historical development of CrackMapExec.
- Identify the major project milestones between 2015 and 2023.
- Understand the different maintenance periods.
- Explain the transition from CrackMapExec to NetExec.
- Identify the contributors involved in the transition.
- Understand how the project evolved into a community-maintained tool.
- Recognize historical command names and compatibility considerations.
- Locate the official resources for following ongoing development.

---

## 3. The Beginning: CrackMapExec (2015)

The project began in 2015 under the name **CrackMapExec**.

It was originally created by **byt3bl33d3r**.

The initial project focused on providing practical functionality for interacting with Windows network environments.

At the time, security professionals frequently needed to combine different utilities to perform authentication checks, enumerate network information, and interact with remote systems.

CrackMapExec brought several related operations together through a common command-line interface.

### 3.1 Initial Project Direction

The original project focused primarily on Windows network environments.

Its important areas included:

- SMB communication.
- Windows authentication.
- Remote system interaction.
- Network enumeration.
- Active Directory assessment.

These capabilities helped establish CrackMapExec as a useful tool for penetration testers and security researchers.

### 3.2 Early Development

As the project developed, additional functionality was introduced.

Its development reflected the practical requirements of network security assessments.

The project gradually became more than a basic SMB interaction tool.

It developed into a broader framework for working with multiple network services.

---

## 4. The 2019 Maintenance Transition

In 2019, **mpgn_x64** began maintaining CrackMapExec.

This marked an important period in the project's development.

During the following four years, the project received additional features, improvements, and contributions.

### 4.1 Development Between 2019 and 2023

The project continued to evolve during this period.

Its development involved:

- New functionality.
- Bug fixes.
- Protocol-related improvements.
- Community contributions.
- Changes to existing implementations.

The tool continued to be used in network security assessments and Active Directory environments.

### 4.2 Growing Project Complexity

As a project gains functionality, maintaining its codebase becomes increasingly important.

A growing project requires coordination between:

- Feature development.
- Bug fixing.
- Code review.
- Documentation.
- Testing.
- Release management.

These responsibilities become more difficult when development is distributed across different repositories or workflows.

This became an important issue in the later history of CrackMapExec.

---

## 5. Development Challenges

The NetExec maintainers describe several problems that affected the earlier development process.

According to the project's official repository, the development process involved both private and public repositories.

Community contributions were not always easy to merge into the project.

The maintainers also described a codebase discrepancy of approximately six to eight months.

### 5.1 Repository Synchronization

Maintaining separate codebases can create synchronization problems.

When different repositories contain different development states, contributors may have difficulty determining which changes should be integrated.

This can affect:

- Feature development.
- Bug fixes.
- Code review.
- Community contributions.
- Release consistency.

### 5.2 Community Contribution Difficulties

Open-source development depends on effective collaboration.

When contributions are difficult to integrate, community participation can become less effective.

The NetExec maintainers identified this as one of the problems that reduced community-driven development during the earlier period.

### 5.3 Maintenance Sustainability

A project also needs a sustainable maintenance structure.

When important development responsibilities depend heavily on a limited number of maintainers, changes in their availability can affect the project.

This became especially relevant when the previous maintainer decided to retire.

---

## 6. September 2023: A Major Turning Point

In September 2023, **mpgn_x64 retired from maintaining CrackMapExec**.

This marked the end of an important maintenance period.

The project still had active contributors who had worked on features, fixes, and other improvements.

These contributors decided to continue maintaining the project together.

The result was the transition to a new project identity:

**NetExec — The Network Execution Tool**

### 6.1 Contributors Behind the Transition

The official project history identifies several contributors involved in continuing the project.

These include:

- NeffIsBack
- Marshall-Hallenbeck
- zblurx

They had already contributed to the original CrackMapExec project.

Following the previous maintainer's retirement, they continued development under the NetExec name.

### 6.2 Why a New Project Identity?

The transition established a new development direction.

The remaining active contributors wanted to maintain the project together as a fully free and open-source project.

Their stated goals included:

- Community-driven development.
- Continued maintenance.
- Regular updates.
- More accessible contributions.
- Ongoing bug fixes and feature development.

The transition therefore represented both a new project name and a change in the maintenance model.

---

## 7. The NetExec Era

NetExec continued the work of CrackMapExec under a community-driven development structure.

The project retained its focus on network security assessment while continuing to develop its functionality.

### 7.1 Project Identity

The current project is known as:

**NetExec — The Network Execution Tool**

Its primary command-line executable is:

```bash
nxc
```

The official repository is:

https://github.com/Pennyw0rth/NetExec

### 7.2 Community-Driven Development

The project provides several ways for users and developers to participate.

| Contribution Method | Purpose |
|---|---|
| Issues | Report bugs and technical problems |
| Pull Requests | Propose code changes and improvements |
| Discussions | Discuss questions and project ideas |
| Documentation | Improve usage instructions and explanations |
| Testing | Help identify problems and compatibility issues |

This approach allows the project to receive contributions from a wider group of developers and security researchers.

### 7.3 Documentation and Development

The official repository and project wiki provide information about the tool.

Users should consult these resources when learning new functionality or checking whether older instructions remain valid.

The available documentation and implementation details can change as the project evolves.

---

## 8. CrackMapExec and NetExec: Historical Relationship

NetExec should be understood as the continuation of CrackMapExec rather than an entirely unrelated tool.

The relationship can be represented as follows:

```text
CrackMapExec
     |
     | Original project
     | Created in 2015
     |
     v
Development and Maintenance
     |
     | 2015 - 2023
     |
     v
Maintainer Transition
     |
     | September 2023
     |
     v
NetExec
     |
     | Community-driven continuation
     |
     v
Ongoing Development
```

### 8.1 Command-Line Names

Historical CrackMapExec installations commonly used:

```bash
crackmapexec
```

Some environments also used:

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

The executable name is one of the most visible differences between historical CrackMapExec instructions and current NetExec usage.

### 8.2 Compatibility Considerations

The transition does not mean that every historical command, option, or module is guaranteed to work unchanged.

When using older tutorials:

1. Identify whether the material was written for CrackMapExec or NetExec.
2. Check the command syntax.
3. Review the current protocol help.
4. Verify whether the referenced functionality still exists.
5. Test examples in an authorized laboratory environment.

Historical documentation can still be useful, but it should not replace current project documentation.

---

## 9. Project Evolution Timeline

The following timeline summarizes the major historical milestones.

| Year | Milestone |
|---|---|
| 2015 | CrackMapExec was created by byt3bl33d3r |
| 2019 | mpgn_x64 began maintaining the project |
| 2019–2023 | Continued development, feature additions, and maintenance |
| September 2023 | mpgn_x64 retired from project maintenance |
| 2023 | Active contributors continued the project under the NetExec name |
| 2023 onward | NetExec continued under a community-driven maintenance model |

### 9.1 Simplified Timeline

```text
2015
  |
  v
CrackMapExec Created
  |
  v
2019
  |
  v
New Maintenance Period
  |
  v
2019 - 2023
  |
  v
Development and Contributions
  |
  v
September 2023
  |
  v
Previous Maintainer Retires
  |
  v
NetExec Project Begins
  |
  v
Community-Driven Development
```

---

## 10. Why the Evolution Matters

Understanding the history of NetExec is useful when working with the tool.

### 10.1 Understanding Older Tutorials

Many tutorials and educational resources were originally written for CrackMapExec.

They may contain:

- Historical executable names.
- Older command options.
- Outdated installation instructions.
- References to previous repositories.
- Examples that no longer match current behavior.

Recognizing the project's history makes it easier to identify these differences.

### 10.2 Understanding Current Development

NetExec is maintained as an open-source community project.

Its functionality and documentation can evolve over time.

Users should therefore verify important commands and features against the current repository and documentation.

### 10.3 Understanding the Project's Identity

The transition from CrackMapExec to NetExec is an important part of the project's identity.

It explains why older educational resources use a different name while describing functionality that may still be relevant.

---

## 11. Practical Exercises

Complete the following exercises using the official project resources.

### Exercise 1 — Build a Project Timeline

Create a timeline containing the following events:

1. CrackMapExec's creation.
2. The beginning of mpgn_x64's maintenance period.
3. The development period between 2019 and 2023.
4. The previous maintainer's retirement.
5. The transition to NetExec.

Include the year or date for each event.

### Exercise 2 — Compare Historical and Current Commands

Compare:

```bash
crackmapexec smb <authorized_target>
```

```bash
nxc smb <authorized_target>
```

Explain:

- Which command belongs to the historical project.
- Which command belongs to NetExec.
- Why older tutorials may use the historical command.

### Exercise 3 — Explore the Official Repository

Visit:

https://github.com/Pennyw0rth/NetExec

Identify:

- The project's current name.
- The main maintainers identified in its historical description.
- How users report bugs.
- How developers contribute code.
- Where users can find documentation.

### Exercise 4 — Historical Documentation Review

Find an older CrackMapExec tutorial.

Compare one command from that tutorial with the current NetExec documentation.

Record:

- The original command.
- The current equivalent, if one exists.
- Any differences in options or syntax.
- The documentation source used for verification.

Do not assume that every historical command has a direct replacement.

---

## 12. Knowledge Check

**1. In which year was CrackMapExec originally created?**

A. 2012

B. 2015

C. 2019

D. 2023

**2. Who began maintaining CrackMapExec in 2019?**

A. byt3bl33d3r

B. mpgn_x64

C. NeffIsBack

D. zblurx

**3. When did mpgn_x64 retire from maintaining the project?**

A. 2019

B. January 2023

C. September 2023

D. December 2024

**4. Which contributors are identified in the official project history as continuing the project under NetExec?**

A. NeffIsBack, Marshall-Hallenbeck, and zblurx

B. byt3bl33d3r, mpgn_x64, and Nmap

C. Wireshark, Nmap, and NetExec

D. Only the original creator

**5. What was one development problem described by the NetExec maintainers?**

A. Lack of network protocols

B. A six-to-eight-month discrepancy between codebases

C. Lack of a command-line interface

D. Inability to use Python

**6. Which command is used by NetExec?**

A. `crackmapexec`

B. `cme`

C. `nxc`

D. `nmap`

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | C |

---

## 13. Key Takeaways

- NetExec evolved from CrackMapExec, originally created in 2015.
- byt3bl33d3r created the original CrackMapExec project.
- mpgn_x64 began maintaining the project in 2019.
- The project received continued development and contributions between 2019 and 2023.
- Repository synchronization and contribution difficulties affected the earlier development process.
- mpgn_x64 retired from maintenance in September 2023.
- Active contributors continued the project under the NetExec name.
- NetExec adopted a community-driven development and maintenance model.
- The current command-line executable is `nxc`.
- Historical CrackMapExec documentation should be checked against current NetExec documentation.

---

## 14. Next Lesson

You have completed **Part 01 — Introduction**.

You now understand:

- What NetExec is.
- How its protocol-oriented structure works.
- Why the project was created.
- How CrackMapExec evolved into NetExec.
- Why the community-driven development model matters.

In the next part, we will move from project history to technical architecture.

We will examine the internal organization of NetExec and understand how its major components work together.

**Next Lesson: 05 — NetExec Architecture**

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