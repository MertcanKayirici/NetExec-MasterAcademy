 <p align="center">
  <img src="Assets/Banner/repository-banner.png" alt="NetExec Master Academy Banner" width="100%">
</p>

<h1 align="center">🛡️ NetExec Master Academy</h1>

<p align="center">
  <strong>A Structured Learning Platform for NetExec</strong>
</p>

<p align="center">
  Learn the fundamentals, understand the architecture, explore protocols and modules,
  practice through hands-on labs, and build structured security assessment workflows.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Documentation-Markdown-blue" alt="Markdown">
  <img src="https://img.shields.io/badge/Lessons-84+-brightgreen" alt="Lessons">
  <img src="https://img.shields.io/badge/Hands--on%20Labs-37-orange" alt="Hands-on Labs">
  <img src="https://img.shields.io/badge/Final%20Exam-100%20Questions-purple" alt="Final Exam">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-learning-path">Learning Path</a> •
  <a href="#-repository-contents">Contents</a> •
  <a href="#-visual-learning">Visual Learning</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

## 📖 About the Project

**NetExec Master Academy** is an open-source educational repository designed to provide a structured and practical learning experience for **NetExec**, a network service enumeration and assessment tool.

The project brings together technical documentation, command references, practical exercises, knowledge assessments, and penetration testing workflows in one organized learning environment.

Rather than presenting commands as isolated examples, the academy focuses on understanding how NetExec works, why specific options are used, how to interpret results, and how individual techniques fit into broader security assessment workflows.

The learning material progresses from fundamental networking concepts to protocol-specific operations, advanced NetExec usage, practical labs, automation, and reporting.

### 🎯 Project Goals

- Build a structured learning path for NetExec.
- Explain NetExec architecture and its execution workflow.
- Develop a practical understanding of network protocols and authentication.
- Demonstrate enumeration techniques through organized examples.
- Reinforce theoretical knowledge with hands-on exercises.
- Evaluate progress through quizzes and a comprehensive final examination.
- Introduce responsible and structured penetration testing workflows.
- Provide reusable technical references for everyday learning and practice.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📘 Structured Course | 26 lessons covering NetExec fundamentals, protocols, authentication, and workflows. |
| 🧩 NetExec Deep Dive | 58 lessons exploring architecture, protocols, modules, advanced usage, and practical exercises. |
| ⚡ Command Cheat Sheet | A centralized reference for commonly used NetExec commands and options. |
| 📚 Reference Library | 10 technical reference documents for commands, protocols, authentication, and output formats. |
| 🧪 Hands-on Labs | 37 practical exercises covering basic usage, enumeration, protocols, real-world scenarios, and automation. |
| ❓ Knowledge Assessment | Five progressive quizzes with dedicated answer keys. |
| 🎓 Final Examination | A comprehensive 100-question examination with an answer key and certificate template. |
| 🛡️ Pentesting Workflows | Reconnaissance, enumeration, NetExec workflows, evidence collection, and reporting resources. |
| 📊 Visual Documentation | Architecture diagrams, execution workflows, protocol illustrations, and learning roadmaps. |
| ⚙️ Automation | Practical Bash and Python automation topics, including bulk enumeration and reporting. |

---

## 🗺️ Learning Path

The academy is organized into seven main sections. Each section serves a different purpose within the learning process.

<p align="center">
  <img src="Assets/Diagrams/10_NetExec_Learning_Roadmap.png" alt="NetExec Master Academy Learning Roadmap" width="95%">
</p>

| Stage | Section | Learning Focus |
|---:|---|---|
| 01 | [Cheat Sheet](01_Cheat_Sheet/) | Quick command reference and common usage patterns. |
| 02 | [Course](02_Course/) | Structured introduction to NetExec and its practical capabilities. |
| 03 | [NetExec](03_NetExec/) | In-depth technical learning, advanced usage, protocols, modules, and labs. |
| 04 | [Reference](04_Reference/) | Detailed technical reference materials. |
| 05 | [Labs](05_Labs/) | Practical exercises and scenario-based learning. |
| 06 | [Quizzes](06_Quizzes/) | Knowledge checks and final examination. |
| 07 | [Pentest](07_Pentest/) | Structured penetration testing methodology and reporting. |

### Recommended Learning Sequence

```text
          01_Cheat_Sheet
                 │
                 ▼
             02_Course
                 │
                 ▼
             03_NetExec
                 │
                 ▼
            04_Reference
                 │
                 ▼
              05_Labs
                 │
                 ▼
             06_Quizzes
                 │
                 ▼
             07_Pentest
                 │
                 ▼
        Practical Knowledge
```

---

## 📂 Repository Contents

### 01 — Cheat Sheet

**Directory:** [`01_Cheat_Sheet/`](01_Cheat_Sheet/)

A quick-access command reference designed to help learners recall NetExec syntax, options, protocols, and common workflows.

Topics include:

- Command structure and global options.
- Target specification.
- SMB, LDAP, WinRM, MSSQL, SSH, and RDP.
- Authentication and enumeration.
- Module usage.
- Output handling and troubleshooting.

**Main document:** `NetExec_Cheat_Sheet.md`

### 02 — Course

**Directory:** [`02_Course/`](02_Course/)

A structured course containing **26 lessons**, progressing from fundamental concepts to practical NetExec workflows.

Main topics:

- Introduction to NetExec.
- Network and domain fundamentals.
- Installation and architecture.
- Command structure and target specification.
- Authentication and credential management.
- SMB, LDAP, WinRM, MSSQL, SSH, and RDP.
- Workspaces and database functionality.
- Output, reporting, and troubleshooting.
- Performance and best practices.
- Real-world workflows.

**Start here:** [`02_Course/README.md`](02_Course/README.md)

### 03 — NetExec Deep Dive

**Directory:** [`03_NetExec/`](03_NetExec/)

The main technical deep-dive section, containing **58 lessons** organized into five progressive parts.

| Part | Subject | Focus |
|---|---|---|
| Part 01 | Introduction | NetExec fundamentals, purpose, history, and evolution. |
| Part 02 | Architecture | Internal architecture and execution workflow. |
| Part 03 | Protocols and Modules | Protocol-specific capabilities and module functionality. |
| Part 04 | Advanced Usage | Authentication, enumeration, workspaces, and advanced workflows. |
| Part 05 | Labs | Practical exercises and a final project. |

This section goes beyond basic command usage and explores how NetExec operates across different network services.

**Start here:** [`03_NetExec/README.md`](03_NetExec/README.md)

### 04 — Reference Library

**Directory:** [`04_Reference/`](04_Reference/)

A collection of **10 technical reference documents** for quick access to important concepts and command information.

| Document | Subject |
|---|---|
| 01 | NetExec Commands |
| 02 | NetExec Protocols |
| 03 | Common NetExec Modules |
| 04 | Authentication Methods |
| 05 | SMB Reference |
| 06 | LDAP Reference |
| 07 | WinRM Reference |
| 08 | MSSQL Reference |
| 09 | Kerberos Reference |
| 10 | Output Formats |

**Start here:** [`04_Reference/README.md`](04_Reference/README.md)

### 05 — Hands-on Labs

**Directory:** [`05_Labs/`](05_Labs/)

Contains **37 practical exercises** organized into seven learning stages.

| Part | Subject | Focus |
|---|---|---|
| 01 | Basic Usage | Lab environment, installation, connections, and authentication. |
| 02 | Enumeration | SMB, shares, users, groups, and domain enumeration. |
| 03 | Protocols and Modules | Protocol-specific modules and module arguments. |
| 04 | Real World | Internal network and service assessments. |
| 05 | CTF and HTB | Exercises in authorized training environments. |
| 06 | Operational Security | Logging, monitoring, authentication safety, and operational impact. |
| 07 | Automation | Bash, Python, and automated reporting workflows. |

The labs are designed to turn theoretical knowledge into practical experience through exercises and scenario-based tasks.

**Start here:** [`05_Labs/README.md`](05_Labs/README.md)

### 06 — Quizzes and Final Examination

**Directory:** [`06_Quizzes/`](06_Quizzes/)

A progressive assessment system designed to evaluate understanding throughout the academy.

**Assessment structure:**

| Assessment | Focus |
|---|---|
| Quiz 01 | Fundamentals |
| Quiz 02 | Protocols and Enumeration |
| Quiz 03 | NetExec Modules |
| Quiz 04 | Real-World Assessment |
| Quiz 05 | Automation |
| Final Exam | Comprehensive Knowledge Assessment |

**Final Examination:**

- 5 examination sections.
- 20 questions per section.
- 100 questions in total.
- 100 maximum points.
- 70% overall passing score.
- Dedicated answer key.
- Certificate template.

**Start here:** [`06_Quizzes/README.md`](06_Quizzes/README.md)

### 07 — Penetration Testing

**Directory:** [`07_Pentest/`](07_Pentest/)

This section connects the technical knowledge acquired throughout the academy to a structured penetration testing workflow.

Main lessons:

- Reconnaissance.
- Enumeration.
- NetExec assessment workflow.
- Reporting.

Additional resources:

- Engagement workflow.
- Penetration testing checklist.
- Reporting template.

The focus is on scope validation, responsible assessment activities, evidence collection, result interpretation, and professional reporting.

**Start here:** [`07_Pentest/README.md`](07_Pentest/README.md)

---

## 📊 Repository Highlights

| Category | Content |
|---|---:|
| Course Lessons | 26 |
| NetExec Deep-Dive Lessons | 58 |
| Hands-on Labs | 37 |
| Reference Documents | 10 |
| Progressive Quizzes | 5 |
| Final Examination Questions | 100 |
| Pentest Main Lessons | 4 |
| Pentest Resources | 3 |
| Technical Diagrams | 10 |

---

## 📊 Visual Learning

Visual documentation is an important part of the academy.

The repository includes diagrams that explain NetExec's architecture, execution flow, protocol structure, authentication workflows, module architecture, and learning methodology.

### Architecture and Workflow Diagrams

<p align="center">
  <img src="Assets/Diagrams/01_NetExec_Architecture.png" alt="NetExec Architecture" width="85%">
</p>

<p align="center">
  <em>NetExec architecture and its major components.</em>
</p>

<p align="center">
  <img src="Assets/Diagrams/02_NetExec_Execution_Workflow.png" alt="NetExec Execution Workflow" width="85%">
</p>

<p align="center">
  <em>How NetExec processes commands and interacts with targets.</em>
</p>

<p align="center">
  <img src="Assets/Diagrams/08_NetExec_Module_Architecture.png" alt="NetExec Module Architecture" width="85%">
</p>

<p align="center">
  <em>Understanding the module architecture and execution flow.</em>
</p>

For the complete collection, explore [`Assets/Diagrams/`](Assets/Diagrams/).

---

## 📸 Screenshots and Project Preview

This section is reserved for screenshots of the repository and its learning materials.

Screenshots will provide a visual overview of the documentation, practical labs, quizzes, diagrams, and project organization.

<!-- Add Assets/Screenshots/ when the screenshots are ready. -->

<!--
<p align="center">
  <img src="Assets/Screenshots/01-repository-overview.png" alt="Repository Overview" width="90%">
</p>
<p align="center"><em>Repository overview</em></p>

<p align="center">
  <img src="Assets/Screenshots/02-course-preview.png" alt="Course Preview" width="90%">
</p>
<p align="center"><em>Course documentation preview</em></p>

<p align="center">
  <img src="Assets/Screenshots/03-lab-preview.png" alt="Hands-on Labs Preview" width="90%">
</p>
<p align="center"><em>Hands-on laboratory exercises</em></p>

<p align="center">
  <img src="Assets/Screenshots/04-quiz-preview.png" alt="Quiz Preview" width="90%">
</p>
<p align="center"><em>Knowledge assessment preview</em></p>

<p align="center">
  <img src="Assets/Screenshots/05-pentest-preview.png" alt="Pentest Workflow Preview" width="90%">
</p>
<p align="center"><em>Penetration testing workflow preview</em></p>
-->

---

## 🚀 Getting Started

You can explore the academy directly through GitHub without installing anything.

### 1. Clone the Repository

```bash
git clone https://github.com/MertcanKayirici/NetExec-Master-Academy.git
```

### 2. Enter the Project Directory

```bash
cd NetExec-Master-Academy
```

### 3. Choose Your Starting Point

- New to NetExec? Start with [`02_Course/`](02_Course/).
- Need a quick command reference? Open [`01_Cheat_Sheet/`](01_Cheat_Sheet/).
- Want a deeper technical understanding? Explore [`03_NetExec/`](03_NetExec/).
- Ready for practical exercises? Continue with [`05_Labs/`](05_Labs/).
- Want to evaluate your knowledge? Visit [`06_Quizzes/`](06_Quizzes/).

### Requirements

The repository primarily contains Markdown documentation and visual learning materials.

To follow practical exercises, learners should prepare:

- A suitable environment for running NetExec.
- Basic networking knowledge.
- An authorized lab environment or explicitly approved assessment scope.
- Familiarity with the command line.

Installation instructions and environment preparation are covered in the course and lab sections.

---

## 🛡️ Responsible Use

NetExec is a powerful security assessment tool. Its capabilities must be used responsibly.

All practical examples and exercises in this repository are intended for:

- Systems you own.
- Authorized security testing environments.
- CTF platforms and intentionally vulnerable labs.
- Assessments covered by explicit written permission.

**Never scan, enumerate, authenticate to, or interact with systems without appropriate authorization.**

Always respect the agreed scope, rules of engagement, applicable laws, and operational limitations of the environment being assessed.

---

## 🤝 Contributing

Contributions are welcome!

You can help improve the academy by:

- 📝 Correcting documentation errors.
- 📚 Improving technical explanations.
- 🧪 Creating new laboratory exercises.
- ❓ Developing quizzes and assessment questions.
- 📊 Improving diagrams and visual materials.
- 🐛 Reporting bugs or inaccurate examples.
- 💡 Suggesting new topics and improvements.

Before submitting a contribution, please review:

- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security Policy](SECURITY.md)

---

## 🗺️ Future Development

The academy can continue to grow through additional educational materials and learning tools.

Potential future improvements include:

- Interactive documentation website.
- Additional protocol-specific exercises.
- Advanced NetExec module development projects.
- More practical assessment scenarios.
- Expanded automation examples.
- Additional diagrams and visual explanations.
- More comprehensive knowledge assessments.
- Multi-language documentation.

For planned project improvements, see [`ROADMAP.md`](ROADMAP.md).

---

## 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project in accordance with the license terms.

See the [`LICENSE`](LICENSE) file for details.

---

## 👨‍💻 Author

**Mertcan Kayırıcı**

Cybersecurity • Networking • Software Development • Open Source

- GitHub: [@MertcanKayirici](https://github.com/MertcanKayirici)

If you find this project useful, consider giving it a ⭐ and sharing it with others.

---

<p align="center">
  <strong>NetExec Master Academy</strong>
  <br>
  Learn. Understand. Enumerate. Validate. Automate.
  <br><br>
  Made with ❤️ for the cybersecurity learning community.
</p>