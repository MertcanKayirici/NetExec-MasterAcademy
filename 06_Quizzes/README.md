# NetExec Master Academy — Quizzes

## Knowledge Assessment and Evaluation

The `06_Quizzes/` directory contains the knowledge assessment system for NetExec Master Academy.

It is designed to evaluate the student's understanding progressively, from fundamental concepts to advanced practical assessment and automation workflows.

The assessment system consists of five progressive quizzes and one comprehensive final examination.

---

## 1. Directory Structure

```text
06_Quizzes/
│
├── Part_01_Fundamentals/
│   ├── Answer_Key.md
│   └── Quiz_01.md
│
├── Part_02_Protocols_and_Enumeration/
│   ├── Answer_Key.md
│   └── Quiz_02.md
│
├── Part_03_NetExec_Modules/
│   ├── Answer_Key.md
│   └── Quiz_03.md
│
├── Part_04_Real_World/
│   ├── Answer_Key.md
│   └── Quiz_04.md
│
├── Part_05_Automation/
│   ├── Answer_Key.md
│   └── Quiz_05.md
│
├── Part_06_Final_Exam/
│   ├── 01_Fundamentals.md
│   ├── 02_Protocols_and_Authentication.md
│   ├── 03_Modules_and_Enumeration.md
│   ├── 04_Real_World.md
│   ├── 05_Automation.md
│   ├── Answer_Key.md
│   ├── Certificate.md
│   ├── Final_Exam.md
│   └── README.md
│
└── README.md
```

---

## 2. Assessment Roadmap

The quizzes follow the academy's learning progression.

| Part | Assessment | Main Focus | Difficulty |
|---|---|---|---|
| 01 | Fundamentals | Core concepts and basic usage | Beginner |
| 02 | Protocols and Enumeration | Protocols, authentication, enumeration | Beginner / Intermediate |
| 03 | NetExec Modules | Module discovery and execution | Intermediate |
| 04 | Real World | Practical assessment scenarios | Intermediate / Advanced |
| 05 | Automation | Scripting, workflow design, reporting | Intermediate / Advanced |
| 06 | Final Exam | Comprehensive knowledge evaluation | Comprehensive |

Students should complete the quizzes in numerical order.

---

## 3. Individual Quizzes

### Part 01 — Fundamentals

**Directory:** `Part_01_Fundamentals/`

Evaluates the basic knowledge required to work with NetExec.

Topics include:

- NetExec fundamentals.
- Command structure.
- Target specification.
- Basic authentication concepts.
- Service enumeration.

Files:

- `Quiz_01.md`
- `Answer_Key.md`

### Part 02 — Protocols and Enumeration

**Directory:** `Part_02_Protocols_and_Enumeration/`

Evaluates understanding of supported network protocols and enumeration techniques.

Topics include:

- SMB.
- LDAP.
- WinRM.
- MSSQL.
- SSH.
- RDP.
- Authentication behavior.
- Enumeration results.

Files:

- `Quiz_02.md`
- `Answer_Key.md`

### Part 03 — NetExec Modules

**Directory:** `Part_03_NetExec_Modules/`

Evaluates the ability to understand and work with NetExec modules.

Topics include:

- Module discovery.
- Module selection.
- Module options.
- Module execution.
- Output interpretation.
- Version compatibility.

Files:

- `Quiz_03.md`
- `Answer_Key.md`

### Part 04 — Real-World Assessment

**Directory:** `Part_04_Real_World/`

Evaluates practical reasoning in realistic assessment environments.

Topics include:

- Internal network assessment.
- Active Directory enumeration.
- Windows domain assessment.
- Linux and SSH assessment.
- Database server assessment.
- Multi-protocol workflows.
- Evidence collection and reporting.

Files:

- `Quiz_04.md`
- `Answer_Key.md`

### Part 05 — Automation

**Directory:** `Part_05_Automation/`

Evaluates automation and workflow management knowledge.

Topics include:

- Bash automation.
- Python automation.
- Target management.
- Subprocess execution.
- Error handling.
- Structured output.
- Logging.
- Reporting.
- Operational impact management.

Files:

- `Quiz_05.md`
- `Answer_Key.md`

---

## 4. Final Examination

**Directory:** `Part_06_Final_Exam/`

The final examination evaluates the knowledge developed throughout the academy.

It contains five sections with 20 questions each.

| Section | Topic | Questions |
|---|---|---:|
| 01 | Fundamentals | 20 |
| 02 | Protocols and Authentication | 20 |
| 03 | Modules and Enumeration | 20 |
| 04 | Real-World Assessment | 20 |
| 05 | Automation and Reporting | 20 |
| **Total** | | **100** |

### Final Examination Files

| File | Purpose |
|---|---|
| `01_Fundamentals.md` | Fundamentals examination |
| `02_Protocols_and_Authentication.md` | Protocols and authentication examination |
| `03_Modules_and_Enumeration.md` | Modules and enumeration examination |
| `04_Real_World.md` | Real-world assessment examination |
| `05_Automation.md` | Automation examination |
| `Final_Exam.md` | Main examination instructions |
| `Answer_Key.md` | Complete answer key and explanations |
| `Certificate.md` | Certificate of completion template |
| `README.md` | Final examination guide |

### Final Examination Requirements

- Total questions: 100.
- Maximum score: 100.
- Passing score: 70.
- Recommended duration: 165 minutes.
- Each correct answer: 1 point.

The overall result is determined by the final score.

An individual section score of at least 14/20 is recommended for demonstrating balanced understanding across all five subjects.

---

## 5. Recommended Assessment Workflow

Follow this sequence:

```text
Complete Academy Lessons
          |
          v
Complete Practical Labs
          |
          v
Quiz 01 — Fundamentals
          |
          v
Quiz 02 — Protocols and Enumeration
          |
          v
Quiz 03 — NetExec Modules
          |
          v
Quiz 04 — Real-World Assessment
          |
          v
Quiz 05 — Automation
          |
          v
Final Examination
          |
          v
Review Answer Key
          |
          v
Calculate Final Score
          |
          v
Complete Certificate Template
```

---

## 6. Quiz Evaluation

Each individual quiz has its own answer key.

The recommended workflow is:

1. Complete the quiz without consulting its answer key.
2. Record all selected answers.
3. Open the corresponding answer key.
4. Calculate the result.
5. Review incorrect answers and explanations.
6. Revisit the relevant lessons and labs.

Answer keys are intentionally stored separately to preserve assessment integrity.

---

## 7. Learning Objectives

After completing the assessment program, students should be able to:

- Explain NetExec's purpose and command structure.
- Identify the role of supported protocols.
- Understand authentication and authorization differences.
- Perform and interpret enumeration tasks.
- Discover and use available modules.
- Analyze realistic network assessment scenarios.
- Correlate information from multiple protocols.
- Design responsible automation workflows.
- Handle credentials and assessment data securely.
- Produce evidence-based technical reports.

---

## 8. Important Notes

### Version Compatibility

NetExec functionality can change between releases.

Students should verify installed-version behavior using protocol-specific help:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
nxc mssql --help
nxc ssh --help
nxc rdp --help
```

Module availability and supported options should never be assumed to be identical across protocols.

### Authorized Usage

All practical knowledge must be applied within authorized environments.

Students are expected to respect:

- Defined assessment scope.
- System ownership.
- Credential security.
- Operational restrictions.
- Network availability.
- Evidence integrity.

### Certification Notice

The certificate template is an educational completion record for NetExec Master Academy.

It does not represent an official certification or accreditation issued by NetExec, Microsoft, or another external certification authority.

---

## 9. Completion Checklist

- [ ] Quiz 01 — Fundamentals completed.
- [ ] Quiz 02 — Protocols and Enumeration completed.
- [ ] Quiz 03 — NetExec Modules completed.
- [ ] Quiz 04 — Real-World Assessment completed.
- [ ] Quiz 05 — Automation completed.
- [ ] All individual answer keys reviewed.
- [ ] Final Examination completed.
- [ ] Final score calculated.
- [ ] Incorrect answers reviewed.
- [ ] Certificate template completed, if eligible.

---

**End of NetExec Master Academy — Quizzes**

*Learn. Enumerate. Understand. Assess Responsibly.*