# Final Exam — Section 05: Automation and Reporting

## NetExec Master Academy

**Exam Section:** 05 — Automation and Reporting  
**Difficulty:** Intermediate / Advanced  
**Question Count:** 20  
**Recommended Time:** 35 minutes  
**Question Type:** Multiple Choice  
**Points:** 1 point per question

---

## 1. Exam Objectives

This section evaluates the student's ability to design and operate responsible NetExec automation workflows.

Topics include:

- Bash automation.
- Python automation.
- Subprocess execution.
- Target validation and scope control.
- Concurrency and execution limits.
- Timeouts and error handling.
- Structured output and logging.
- Credential handling.
- Reproducibility and reporting.
- Operational impact management.

---

## 2. Questions

### Question 01 — Automation Fundamentals

What is the primary benefit of automating repetitive NetExec assessment tasks?

A) It eliminates the need for authorization  
B) It improves consistency and reduces repetitive manual work  
C) It guarantees that every result is correct  
D) It removes the need to validate findings  

### Question 02 — Bash Target Lists

An analyst has an approved list of targets stored in `targets.txt`. What is an important validation step before using the list in an automation workflow?

A) Confirm that every entry belongs to the authorized assessment scope  
B) Automatically add every discovered network to the list  
C) Remove all target restrictions  
D) Assume every line contains a valid hostname  

### Question 03 — Bash Execution

Which command demonstrates a basic way to read target entries from a file?

A) `for target in $(cat targets.txt); do echo "$target"; done`  
B) `nxc targets.txt --execute-all`  
C) `read --network targets.txt`  
D) `targets.txt | nxc --all`  

### Question 04 — Python Subprocess

Why is Python's `subprocess` module useful in a NetExec automation script?

A) It automatically grants administrative access  
B) It allows the script to execute external commands and inspect their results  
C) It replaces the need for operating-system permissions  
D) It guarantees that every command succeeds  

### Question 05 — Command Argument Safety

Which approach is generally safer when executing a command through Python's `subprocess` module?

A) Constructing an unrestricted shell command from untrusted input  
B) Passing arguments as a list with `shell=False`  
C) Concatenating all inputs into one command string  
D) Disabling input validation  

### Question 06 — Target Validation

An automation script accepts a target range from a user. What should happen before execution?

A) Validate the input against the authorized scope and expected format  
B) Execute it immediately without inspection  
C) Expand it to every reachable network  
D) Replace it with the local network automatically  

### Question 07 — Concurrency

Why should an assessment script use a controlled concurrency limit?

A) To avoid overwhelming target systems and network infrastructure  
B) To bypass authentication restrictions  
C) To make every service respond successfully  
D) To disable network monitoring  

### Question 08 — Execution Timeouts

A NetExec subprocess does not finish within the expected time. What is the purpose of a timeout?

A) To guarantee a successful login  
B) To prevent an individual operation from running indefinitely  
C) To disable the target service  
D) To automatically retry forever  

### Question 09 — Error Handling

A Python automation script receives a non-zero exit code from a NetExec process. What should the script do?

A) Treat the result as successful  
B) Record the failure context and handle it according to the workflow's error policy  
C) Delete the entire output directory  
D) Ignore every subsequent error  

### Question 10 — Standard Output and Error

Why should an automation script distinguish between standard output and standard error?

A) They always contain identical information  
B) They can provide different information about command results and execution problems  
C) Standard error always means the target is compromised  
D) Standard output contains only passwords  

### Question 11 — Structured Results

Why is structured output, such as JSON, useful in assessment automation?

A) It makes results easier to parse, filter, correlate, and process  
B) It automatically verifies every finding  
C) It removes the need for documentation  
D) It guarantees compatibility with every NetExec version  

### Question 12 — Logging

Which information is most useful in an automation log?

A) Execution timestamp, target, operation, exit status, and relevant error details  
B) Only the analyst's username  
C) Only the number of commands executed  
D) Unrelated system information  

### Question 13 — Credential Handling

Which practice is most appropriate when an automation workflow requires credentials?

A) Hardcode credentials directly into a public script  
B) Store passwords in plaintext output files  
C) Use an approved secure secret-handling mechanism and restrict access to credentials  
D) Include passwords in every log entry  

### Question 14 — Reproducibility

Why should an automated assessment record the NetExec version and relevant command options?

A) To make the assessment easier to reproduce and interpret  
B) To guarantee that future versions behave identically  
C) To eliminate all protocol differences  
D) To avoid validating results  

### Question 15 — Version Compatibility

An automation script stops working after NetExec is upgraded. What should the developer check first?

A) Protocol-specific help output and changes in supported options or behavior  
B) Whether the target network should be expanded  
C) Whether authentication should be disabled  
D) Whether every previous result should be deleted  

### Question 16 — Rate and Impact Management

An assessment workflow generates excessive traffic and affects service responsiveness. What is the most appropriate response?

A) Increase concurrency immediately  
B) Stop or reduce the workload, review execution limits, and coordinate with system owners  
C) Ignore the impact because the assessment is authorized  
D) Run the workflow continuously until it finishes  

### Question 17 — Retry Logic

A temporary network error occurs during an automated assessment. What is a responsible retry strategy?

A) Retry indefinitely without delay  
B) Use a bounded retry policy with appropriate delays and logging  
C) Retry every failed command simultaneously  
D) Ignore the original error and report success  

### Question 18 — Result Correlation

A script collects SMB, LDAP, and MSSQL results for the same approved environment. What is a useful next step?

A) Combine results using consistent target identifiers while preserving their protocol-specific context  
B) Treat every result as identical  
C) Discard unsuccessful authentication results  
D) Assume all discovered accounts have the same privileges  

### Question 19 — Reporting Automation

What should an automated assessment report distinguish?

A) Confirmed observations, interpretation, limitations, and recommendations  
B) Successful commands and verified vulnerabilities as if they were identical  
C) Only the total number of targets  
D) Only the fastest command execution  

### Question 20 — Automation Design

Which design best represents a responsible NetExec automation workflow?

A) Unrestricted targets, unlimited concurrency, and no logging  
B) Validated scope, controlled execution, secure credential handling, error management, and evidence-based reporting  
C) Automatic privilege escalation on every discovered host  
D) Continuous execution without monitoring or stopping conditions  

---

## 3. Answer Submission

Record one answer for each question.

| Question | Answer | Question | Answer |
|---:|:---:|---:|:---:|
| 01 | | 11 | |
| 02 | | 12 | |
| 03 | | 13 | |
| 04 | | 14 | |
| 05 | | 15 | |
| 06 | | 16 | |
| 07 | | 17 | |
| 08 | | 18 | |
| 09 | | 19 | |
| 10 | | 20 | |

---

## 4. Scoring

Each correct answer is worth one point.

```text
Section Score = Correct Answers / 20 × 100
```

| Correct Answers | Result |
|---:|---|
| 18–20 | Excellent |
| 16–17 | Very Good |
| 14–15 | Passed |
| 12–13 | Needs Improvement |
| 0–11 | Review Required |

**Section Passing Requirement:** At least 14 correct answers out of 20.

---

## 5. Review Objectives

After completing this section, the student should be able to:

- Build basic Bash workflows for approved target lists.
- Execute external processes through Python.
- Validate target input before execution.
- Apply controlled concurrency and timeouts.
- Handle subprocess errors and exit codes.
- Separate standard output from standard error.
- Process structured assessment results.
- Maintain useful execution logs.
- Protect credentials and sensitive assessment data.
- Record tool versions and execution parameters.
- Apply bounded retry strategies.
- Generate reports based on verified evidence.

---

## 6. Completion Record

```text
NetExec Master Academy
Final Exam — Section 05: Automation and Reporting

Student:
Date:

Total Questions: 20
Correct Answers:
Incorrect Answers:
Section Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Assessment Notes:
```

**End of Final Exam — Section 05: Automation and Reporting**