# Lab 36 — Python Automation

## 1. Lab Overview

Python is a general-purpose programming language widely used for scripting, system administration, data processing, and security automation.

When combined with NetExec, Python can help organize assessment workflows, process target lists, execute approved commands, collect results, and generate structured reports.

Python provides more flexibility than simple shell scripts when an assessment requires:

- Structured data processing.
- Reusable functions.
- Input validation.
- Process management.
- Error handling.
- JSON reporting.
- Result classification.
- Integration with other tools.

This lab introduces practical Python automation techniques for authorized NetExec assessments.

Topics include:

- Python fundamentals.
- Variables and data structures.
- Functions.
- File handling.
- Subprocess execution.
- Output processing.
- Error handling.
- JSON reporting.
- Assessment workflow automation.

> **Safety boundary:** All examples are intended for isolated labs or explicitly authorized environments. Scripts must preserve assessment scope, avoid unnecessary authentication attempts, and must not automate disruptive or unauthorized operations.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Create Python scripts for security assessment workflows.
2. Store and process target information.
3. Use lists, dictionaries, and functions.
4. Execute NetExec through Python subprocesses.
5. Capture standard output and standard error.
6. Handle execution errors.
7. Parse command results.
8. Generate JSON reports.
9. Organize reusable automation components.
10. Understand the limitations of automated result interpretation.

---

## 3. Environment Preparation

### 3.1 Check Python

```bash
python3 --version
```

Check pip:

```bash
python3 -m pip --version
```

### 3.2 Create a Project Directory

```bash
mkdir NetExec-Python-Automation
cd NetExec-Python-Automation
```

### 3.3 Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it on Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3.4 Verify NetExec

NetExec may be installed in a separate Python environment or through a system package.

```bash
command -v nxc
```

```bash
nxc --version
```

Python does not need to import NetExec directly for this lab. The examples execute the installed `nxc` command as a subprocess.

---

## 4. Python Fundamentals

### 4.1 Variables

```python
target = "<authorized_target>"
protocol = "smb"

print("Target:", target)
print("Protocol:", protocol)
```

Variables store information that can be reused throughout a script.

### 4.2 Strings

```python
target = "<authorized_target>"
message = f"Selected target: {target}"

print(message)
```

Formatted strings make it easier to build readable messages.

### 4.3 Lists

Lists store multiple values.

```python
targets = [
    "<authorized_target_1>",
    "<authorized_target_2>",
    "<authorized_target_3>"
]

for target in targets:
    print(target)
```

### 4.4 Dictionaries

Dictionaries store key-value pairs.

```python
assessment = {
    "name": "Internal Lab Assessment",
    "protocol": "smb",
    "status": "planned"
}

print(assessment["protocol"])
```

Dictionaries are useful for representing structured assessment information.

### 4.5 Functions

```python
def show_target(target):
    print(f"Processing: {target}")

show_target("<authorized_target>")
```

Functions allow code to be reused without duplicating implementation.

---

## 5. Organizing Target Information

A target list should be maintained separately from the script.

### 5.1 Project Structure

```text
NetExec-Python-Automation/
├── main.py
├── targets.txt
├── config.py
├── netexec_runner.py
├── report.py
└── reports/
```

### 5.2 Example Target File

Create `targets.txt`:

```text
# Authorized lab targets
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

### 5.3 Reading a Target File

```python
from pathlib import Path

target_file = Path("targets.txt")

targets = []

for line in target_file.read_text(encoding="utf-8").splitlines():
    target = line.strip()

    if not target or target.startswith("#"):
        continue

    targets.append(target)

print(targets)
```

### 5.4 Validate the Target File

```python
from pathlib import Path

def load_targets(file_path):
    path = Path(file_path)

    if not path.is_file():
        raise FileNotFoundError(
            f"Target file not found: {file_path}"
        )

    targets = []

    for line in path.read_text(encoding="utf-8").splitlines():
        target = line.strip()

        if not target or target.startswith("#"):
            continue

        targets.append(target)

    if not targets:
        raise ValueError("No targets were found.")

    return targets
```

This function checks whether the file exists and contains usable entries.

It does not establish whether those targets are authorized. Authorization must be verified separately.

---

## 6. Executing NetExec with Subprocess

Python's `subprocess` module allows a program to execute external commands.

It is the primary integration method used in this lab.

### 6.1 Basic Execution

```python
import subprocess

result = subprocess.run(
    ["nxc", "--version"],
    capture_output=True,
    text=True
)

print(result.stdout)
```

### 6.2 Understanding the Result

A `CompletedProcess` object provides:

| Attribute | Meaning |
|---|---|
| `args` | Executed arguments |
| `returncode` | Process exit code |
| `stdout` | Standard output |
| `stderr` | Standard error |

### 6.3 Basic NetExec Execution

```python
import subprocess

target = "<authorized_target>"

result = subprocess.run(
    ["nxc", "smb", target],
    capture_output=True,
    text=True
)

print("Exit code:", result.returncode)
print("Output:")
print(result.stdout)

if result.stderr:
    print("Errors:")
    print(result.stderr)
```

The argument list is preferable to constructing a shell command string. It avoids unnecessary shell interpretation and reduces command-injection risk.

### 6.4 Why `shell=True` Should Be Avoided

Avoid this pattern when executing externally supplied values:

```python
# Avoid this pattern
subprocess.run(
    f"nxc smb {target}",
    shell=True
)
```

Prefer:

```python
subprocess.run(
    ["nxc", "smb", target],
    capture_output=True,
    text=True
)
```

Using an argument list provides clearer command boundaries.

---

## 7. Creating a Reusable NetExec Runner

Instead of writing subprocess code repeatedly, create a reusable function.

### 7.1 Basic Runner

Create `netexec_runner.py`:

```python
import subprocess

def run_netexec(protocol, target):
    command = ["nxc", protocol, target]

    result = subprocess.run(
        command,
        capture_output=True,
        text=True
    )

    return {
        "target": target,
        "protocol": protocol,
        "returncode": result.returncode,
        "stdout": result.stdout,
        "stderr": result.stderr
    }
```

### 7.2 Use the Runner

Create `main.py`:

```python
from netexec_runner import run_netexec

result = run_netexec(
    "smb",
    "<authorized_target>"
)

print(result["stdout"])
print("Exit code:", result["returncode"])
```

### 7.3 Benefits

A reusable runner:

- Centralizes subprocess execution.
- Makes error handling consistent.
- Simplifies testing.
- Reduces duplicated code.
- Provides a common result format.

---

## 8. Input Validation

Automation should reject unexpected input before execution.

### 8.1 Protocol Validation

```python
SUPPORTED_PROTOCOLS = {
    "smb",
    "ldap",
    "winrm",
    "ssh",
    "mssql",
    "rdp"
}

def validate_protocol(protocol):
    if protocol not in SUPPORTED_PROTOCOLS:
        raise ValueError(
            f"Unsupported protocol: {protocol}"
        )

    return protocol
```

This list represents the protocols used in this academy. Actual support must be verified against the installed NetExec version.

### 8.2 Target Validation

```python
def validate_target(target):
    if not target:
        raise ValueError("Target cannot be empty.")

    if target.startswith("-"):
        raise ValueError("Invalid target format.")

    return target
```

This is a basic input check, not a complete IP address, hostname, or authorization validator.

### 8.3 Combine Validation

```python
def validate_assessment_input(protocol, target):
    validate_protocol(protocol)
    validate_target(target)

    return True
```

Input validation should occur before subprocess execution.

---

## 9. Error Handling

External commands can fail for multiple reasons.

Python provides exceptions and process return codes to handle these situations.

### 9.1 Handling Missing Executables

```python
import subprocess

try:
    result = subprocess.run(
        ["nxc", "--version"],
        capture_output=True,
        text=True,
        check=False
    )

except FileNotFoundError:
    print("NetExec executable was not found.")
```

### 9.2 Handling Execution Timeouts

```python
import subprocess

try:
    result = subprocess.run(
        ["nxc", "smb", "<authorized_target>"],
        capture_output=True,
        text=True,
        timeout=60
    )

except subprocess.TimeoutExpired:
    print("The command exceeded the configured timeout.")
```

A timeout limits how long Python waits for the subprocess. It does not guarantee that every underlying network operation has been rolled back.

### 9.3 Handling Non-Zero Exit Codes

```python
import subprocess

result = subprocess.run(
    ["nxc", "smb", "<authorized_target>"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("Process exited successfully.")
else:
    print("Process returned an error.")
    print("Exit code:", result.returncode)
    print(result.stderr)
```

A non-zero return code does not identify the exact cause by itself.

Always review NetExec output and relevant environmental information.

---

## 10. Processing Multiple Targets

A controlled workflow can process an approved target list sequentially.

### 10.1 Basic Target Loop

```python
from netexec_runner import run_netexec
from pathlib import Path

targets = Path("targets.txt").read_text(
    encoding="utf-8"
).splitlines()

for target in targets:
    target = target.strip()

    if not target or target.startswith("#"):
        continue

    result = run_netexec("smb", target)

    print(f"Target: {target}")
    print(result["stdout"])
```

### 10.2 Add a Result Collection

```python
from netexec_runner import run_netexec

targets = [
    "<authorized_target_1>",
    "<authorized_target_2>"
]

results = []

for target in targets:
    result = run_netexec("smb", target)
    results.append(result)

print("Processed:", len(results))
```

### 10.3 Why Sequential Processing?

Sequential execution:

- Makes activity easier to follow.
- Simplifies troubleshooting.
- Reduces simultaneous subprocess activity.
- Makes logging easier to interpret.

Parallel execution should not be introduced without understanding target capacity, network conditions, assessment authorization, and operational limits.

---

## 11. Logging

Python's built-in `logging` module provides structured application logging.

### 11.1 Basic Logging

```python
import logging

logging.basicConfig(
    filename="assessment.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

logging.info("Assessment started.")
logging.warning("Target returned an unexpected result.")
logging.error("NetExec execution failed.")
```

### 11.2 Logging NetExec Results

```python
import logging
from netexec_runner import run_netexec

logging.basicConfig(
    filename="assessment.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

result = run_netexec(
    "smb",
    "<authorized_target>"
)

logging.info(
    "Target=%s Protocol=%s ExitCode=%s",
    result["target"],
    result["protocol"],
    result["returncode"]
)

if result["stderr"]:
    logging.warning(result["stderr"])
```

### 11.3 Logging Levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed development information |
| INFO | Normal execution events |
| WARNING | Unexpected but recoverable situations |
| ERROR | Failed operations |
| CRITICAL | Severe application problems |

### 11.4 Protect Log Files

Assessment logs may contain:

- Internal hostnames.
- IP addresses.
- Usernames.
- Domain information.
- Service details.
- Authentication-related output.

Restrict access to logs and follow the engagement's data-handling requirements.

---

## 12. Parsing NetExec Output

NetExec output is generally human-readable terminal output. Its formatting can vary between versions and protocols.

A simple script can extract lines for preliminary classification.

### 12.1 Basic Line Processing

```python
output = """
SMB 192.0.2.10 445 SERVER01
SMB 192.0.2.10 445 WORKGROUP
"""

for line in output.splitlines():
    if not line.strip():
        continue

    print(line.strip())
```

### 12.2 Basic Classification

```python
def classify_output(output):
    lines = output.splitlines()

    return {
        "line_count": len(lines),
        "contains_pwned_marker": any(
            "Pwn3d!" in line for line in lines
        ),
        "contains_error_text": any(
            "error" in line.lower() for line in lines
        )
    }
```

### 12.3 Important Limitations

Simple text matching is not a complete result parser.

For example:

- Output wording can change.
- Protocols use different output formats.
- A line may contain multiple pieces of information.
- The absence of an error string does not prove success.
- A marker must be interpreted in its protocol-specific context.

Always preserve the original output alongside derived classifications.

Do not treat a text match as definitive proof of access, privilege, or vulnerability.

---

## 13. JSON Reporting

JSON is useful for storing structured assessment results.

### 13.1 Basic JSON

```python
import json

assessment = {
    "name": "Internal Lab Assessment",
    "protocol": "smb",
    "status": "completed"
}

print(json.dumps(assessment, indent=4))
```

### 13.2 Save JSON to a File

```python
import json

assessment = {
    "target": "<authorized_target>",
    "protocol": "smb",
    "status": "completed"
}

with open("report.json", "w", encoding="utf-8") as file:
    json.dump(assessment, file, indent=4)
```

### 13.3 Store Multiple Results

```python
import json

results = [
    {
        "target": "<authorized_target_1>",
        "protocol": "smb",
        "returncode": 0
    },
    {
        "target": "<authorized_target_2>",
        "protocol": "smb",
        "returncode": 1
    }
]

with open("results.json", "w", encoding="utf-8") as file:
    json.dump(results, file, indent=4)
```

### 13.4 Recommended Result Schema

```json
{
    "assessment": {
        "name": "Internal Lab Assessment",
        "tool": "NetExec",
        "protocol": "smb"
    },
    "results": [
        {
            "target": "<authorized_target>",
            "returncode": 0,
            "status": "process_completed",
            "output": "Original command output"
        }
    ]
}
```

Use explicit status names. A process completion status should not be confused with successful authentication or confirmed access.

---

## 14. Building a Complete Automation Project

### Project: NetExec Python Assessment Runner

Create a small application that:

- Loads an approved target file.
- Validates the selected protocol.
- Checks NetExec availability.
- Executes basic protocol validation sequentially.
- Captures output and errors.
- Records timestamps.
- Saves JSON results.
- Generates a short summary.

### 14.1 Suggested Structure

```text
NetExec-Python-Runner/
├── main.py
├── config.py
├── targets.txt
├── netexec_runner.py
├── report.py
├── reports/
└── README.md
```

### 14.2 Configuration

Create `config.py`:

```python
SUPPORTED_PROTOCOLS = {
    "smb",
    "ldap",
    "winrm",
    "ssh",
    "mssql",
    "rdp"
}

DEFAULT_TIMEOUT = 60
TARGET_FILE = "targets.txt"
REPORT_DIRECTORY = "reports"
```

### 14.3 NetExec Runner

Create `netexec_runner.py`:

```python
import subprocess
from datetime import datetime, timezone

def run_netexec(protocol, target, timeout=60):
    command = ["nxc", protocol, target]

    started_at = datetime.now(timezone.utc).isoformat()

    try:
        result = subprocess.run(
            command,
            capture_output=True,
            text=True,
            timeout=timeout,
            check=False
        )

        return {
            "target": target,
            "protocol": protocol,
            "started_at": started_at,
            "returncode": result.returncode,
            "status": (
                "process_completed"
                if result.returncode == 0
                else "process_failed"
            ),
            "stdout": result.stdout,
            "stderr": result.stderr
        }

    except FileNotFoundError:
        return {
            "target": target,
            "protocol": protocol,
            "started_at": started_at,
            "returncode": None,
            "status": "executable_not_found",
            "stdout": "",
            "stderr": "NetExec executable was not found."
        }

    except subprocess.TimeoutExpired:
        return {
            "target": target,
            "protocol": protocol,
            "started_at": started_at,
            "returncode": None,
            "status": "timeout",
            "stdout": "",
            "stderr": "Command exceeded the configured timeout."
        }
```

### 14.4 Report Generator

Create `report.py`:

```python
import json
from pathlib import Path
from datetime import datetime, timezone

def save_report(results, output_directory):
    output_path = Path(output_directory)
    output_path.mkdir(parents=True, exist_ok=True)

    timestamp = datetime.now(
        timezone.utc
    ).strftime("%Y%m%d-%H%M%S")

    report_file = output_path / f"assessment-{timestamp}.json"

    report = {
        "generated_at": datetime.now(
            timezone.utc
        ).isoformat(),
        "tool": "NetExec",
        "results": results
    }

    report_file.write_text(
        json.dumps(report, indent=4),
        encoding="utf-8"
    )

    return report_file
```

### 14.5 Main Application

Create `main.py`:

```python
import argparse
import logging
import shutil

from pathlib import Path

from config import (
    SUPPORTED_PROTOCOLS,
    DEFAULT_TIMEOUT,
    TARGET_FILE,
    REPORT_DIRECTORY
)

from netexec_runner import run_netexec
from report import save_report


def load_targets(file_path):
    path = Path(file_path)

    if not path.is_file():
        raise FileNotFoundError(
            f"Target file not found: {file_path}"
        )

    targets = []

    for line in path.read_text(encoding="utf-8").splitlines():
        target = line.strip()

        if not target or target.startswith("#"):
            continue

        if target.startswith("-"):
            raise ValueError("Invalid target entry.")

        targets.append(target)

    if not targets:
        raise ValueError("No valid targets found.")

    return targets


def main():
    parser = argparse.ArgumentParser(
        description="NetExec authorized assessment runner"
    )

    parser.add_argument(
        "--protocol",
        required=True,
        choices=sorted(SUPPORTED_PROTOCOLS)
    )

    parser.add_argument(
        "--targets",
        default=TARGET_FILE
    )

    args = parser.parse_args()

    if shutil.which("nxc") is None:
        raise RuntimeError("NetExec executable was not found.")

    targets = load_targets(args.targets)

    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(message)s"
    )

    results = []

    logging.info("Assessment started.")
    logging.info("Protocol: %s", args.protocol)
    logging.info("Target count: %s", len(targets))

    for target in targets:
        logging.info("Processing target: %s", target)

        result = run_netexec(
            args.protocol,
            target,
            DEFAULT_TIMEOUT
        )

        results.append(result)

        logging.info(
            "Target=%s Status=%s",
            target,
            result["status"]
        )

    report_file = save_report(
        results,
        REPORT_DIRECTORY
    )

    completed = sum(
        result["status"] == "process_completed"
        for result in results
    )

    failed = len(results) - completed

    print("\nAssessment Summary")
    print("------------------")
    print("Targets processed:", len(results))
    print("Successful process exits:", completed)
    print("Other process outcomes:", failed)
    print("Report:", report_file)


if __name__ == "__main__":
    main()
```

### 14.6 Execute the Project

```bash
python3 main.py --protocol smb --targets targets.txt
```

### 14.7 Example Output

```text
Assessment Summary
------------------
Targets processed: 3
Successful process exits: 2
Other process outcomes: 1
Report: reports/assessment-YYYYMMDD-HHMMSS.json
```

The numbers above are illustrative.

The summary describes subprocess outcomes only. It does not establish whether a host was vulnerable, whether authentication succeeded, or whether access was obtained.

---

## 15. Testing and Code Quality

Automation should be tested before it is used in an assessment.

### 15.1 Test Input Validation

Test cases:

| Input | Expected Behavior |
|---|---|
| Existing target file | Load targets |
| Missing target file | Raise file error |
| Empty target file | Reject input |
| Comment-only file | Reject input |
| Unsupported protocol | Reject input |
| Missing NetExec executable | Stop before assessment |

### 15.2 Test Without Running NetExec

A useful practice is to separate target loading, validation, command construction, and report generation from actual command execution.

For example:

```python
def build_command(protocol, target):
    return ["nxc", protocol, target]


command = build_command(
    "smb",
    "<authorized_target>"
)

print(command)
```

This allows command construction to be tested without making a network connection.

### 15.3 Syntax Validation

```bash
python3 -m py_compile main.py
```

### 15.4 Static Analysis

Install Ruff:

```bash
python3 -m pip install ruff
```

Run:

```bash
ruff check .
```

Static analysis can identify common code quality issues before execution.

---

## 16. Troubleshooting

### Problem 1 — Python Cannot Find NetExec

Possible error:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'nxc'
```

Check:

```bash
command -v nxc
```

If NetExec is installed in another environment, ensure the script can access its executable through PATH.

### Problem 2 — Permission Error

Possible error:

```text
PermissionError
```

Check:

- File permissions.
- Directory permissions.
- Execution environment.
- Access to the report directory.

### Problem 3 — Timeout

Possible cause:

- Target does not respond.
- Network path is unavailable.
- Service response is delayed.
- The configured timeout is insufficient.

Review the target and service state before changing the timeout.

### Problem 4 — Invalid JSON

Common causes:

- Incorrect quotation marks.
- Trailing commas.
- Unsupported object types.
- Improper file handling.

Validate generated JSON:

```bash
python3 -m json.tool reports/assessment.json
```

Use the actual report filename.

### Problem 5 — Results Are Misclassified

Possible causes:

- Output format changed.
- Protocol output differs.
- String matching is too broad.
- Process status was confused with assessment status.

Preserve raw output and avoid making unsupported conclusions.

---

## 17. Best Practices

### Python Design

- Use small, reusable functions.
- Separate configuration from execution.
- Use clear variable names.
- Validate input before execution.
- Use type hints in larger projects.
- Keep dependencies minimal.

### Subprocess Safety

- Prefer argument lists over shell command strings.
- Avoid `shell=True` for externally supplied input.
- Set reasonable execution timeouts.
- Capture standard output and standard error.
- Handle missing executables.
- Record process exit codes.

### Target Management

- Load targets from explicit files.
- Review the target list before execution.
- Reject malformed or unexpected entries.
- Do not automatically expand target scope.
- Keep excluded targets out of the execution list.

### Reporting

- Use JSON for structured data.
- Preserve original command output.
- Record timestamps.
- Distinguish process outcomes from security findings.
- Protect generated reports.

### Operational Safety

- Use authorized accounts and systems.
- Avoid hardcoded credentials.
- Avoid uncontrolled parallel execution.
- Monitor service health.
- Stop when unexpected impact occurs.

---

## 18. Knowledge Check

1. What is Python's `subprocess` module used for?
2. What is the difference between `stdout` and `stderr`?
3. What does `returncode` represent?
4. Why is an argument list preferable to `shell=True`?
5. What does `Path.is_file()` check?
6. Why should target files be validated?
7. What is the purpose of exception handling?
8. Why should a subprocess timeout be configured?
9. What is JSON useful for?
10. Why should raw NetExec output be preserved?
11. Does a successful process exit prove successful authentication?
12. Why is sequential processing useful during initial automation development?

### Suggested Answers

1. Executing and managing external processes.
2. Standard output and standard error are separate output streams.
3. The process exit status.
4. It avoids unnecessary shell interpretation and reduces command-injection risk.
5. Whether a path refers to an existing file.
6. To prevent invalid or unintended inputs from reaching execution logic.
7. To handle unexpected conditions without uncontrolled script failure.
8. To prevent a script from waiting indefinitely.
9. Storing and exchanging structured information.
10. So that derived classifications can be checked against the original evidence.
11. No. Process completion and authentication success are different outcomes.
12. It simplifies debugging, logging, and workload management.

---

## 19. Completion Checklist

### Python Fundamentals

- [ ] Understand variables and strings.
- [ ] Use lists and dictionaries.
- [ ] Create functions.
- [ ] Read text files.
- [ ] Handle exceptions.

### NetExec Integration

- [ ] Execute NetExec through subprocess.
- [ ] Use argument lists.
- [ ] Capture standard output.
- [ ] Capture standard error.
- [ ] Handle missing executables.
- [ ] Configure execution timeouts.

### Data Processing

- [ ] Process authorized target lists.
- [ ] Validate protocol input.
- [ ] Collect structured results.
- [ ] Preserve original output.
- [ ] Generate JSON reports.

### Project Development

- [ ] Separate configuration and execution.
- [ ] Build reusable functions.
- [ ] Test input validation.
- [ ] Validate Python syntax.
- [ ] Run static analysis.

### Operational Safety

- [ ] Use authorized targets.
- [ ] Avoid hardcoded credentials.
- [ ] Avoid uncontrolled parallel execution.
- [ ] Protect generated reports.
- [ ] Distinguish process outcomes from assessment findings.

---

## 20. Quick Reference

### Python Environment

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

### NetExec

```bash
command -v nxc
nxc --version
nxc smb --help
```

### Subprocess

```python
import subprocess

result = subprocess.run(
    ["nxc", "smb", "<authorized_target>"],
    capture_output=True,
    text=True,
    timeout=60
)
```

### Process Result

```python
result.returncode
result.stdout
result.stderr
```

### File Handling

```python
from pathlib import Path

path = Path("targets.txt")

if path.is_file():
    content = path.read_text(encoding="utf-8")
```

### JSON

```python
import json

with open("report.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=4)
```

### Logging

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Started")
logging.warning("Unexpected result")
logging.error("Execution failed")
```

### Validation

```bash
python3 -m py_compile main.py
ruff check .
```

---

## 21. References

- [Python Documentation](https://docs.python.org/3/)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python — pathlib](https://docs.python.org/3/library/pathlib.html)
- [Python — logging](https://docs.python.org/3/library/logging.html)
- [Python — json](https://docs.python.org/3/library/json.html)
- [Python — argparse](https://docs.python.org/3/library/argparse.html)
- [Ruff Documentation](https://docs.astral.sh/ruff/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)

---

## 22. Lab Completion

You have completed this lab when you can create a Python application that validates input, loads an authorized target list, executes basic NetExec commands through subprocesses, handles errors, preserves output, and generates structured JSON reports.

**Key takeaway:** Python automation should make assessment workflows more organized, reproducible, and maintainable while keeping authorization, validation, and operational control explicit.