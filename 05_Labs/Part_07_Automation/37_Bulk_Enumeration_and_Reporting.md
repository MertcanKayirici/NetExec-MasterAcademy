# Lab 37 — Bulk Enumeration and Reporting

## 1. Lab Overview

Large network assessments often involve multiple hosts, services, protocols, and information sources.

Performing every operation manually can make results difficult to organize, compare, and report.

Automation helps structure these activities by:

- Managing authorized target inventories.
- Organizing protocol-specific assessment tasks.
- Collecting results consistently.
- Recording execution metadata.
- Normalizing assessment records.
- Generating structured reports.
- Identifying incomplete or failed operations.

This lab combines concepts from the previous Bash and Python automation labs into a larger assessment workflow.

The focus is on building a controlled enumeration and reporting pipeline using NetExec.

> **Safety boundary:** Bulk enumeration must remain within explicitly authorized scope. This lab uses controlled, sequential execution examples and does not cover credential spraying, uncontrolled parallel scanning, or techniques for bypassing monitoring and rate limits.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Organize an authorized target inventory.
2. Define protocol-specific assessment tasks.
3. Execute controlled enumeration workflows.
4. Collect results from multiple targets.
5. Preserve raw command output.
6. Normalize assessment data.
7. Distinguish process results from security findings.
8. Generate JSON and CSV reports.
9. Identify incomplete assessment records.
10. Produce a final assessment summary.

---

## 3. Bulk Enumeration Fundamentals

### 3.1 What Is Bulk Enumeration?

Bulk enumeration is the organized collection of information from multiple authorized targets.

Instead of manually executing commands against each host, an assessment workflow processes a predefined inventory.

Example:

```text
Authorized Inventory
        |
        v
Target Validation
        |
        v
Protocol Selection
        |
        v
Controlled Execution
        |
        v
Result Collection
        |
        v
Data Normalization
        |
        v
Report Generation
```

### 3.2 Why Organize Enumeration?

A structured workflow improves:

- Consistency.
- Repeatability.
- Evidence management.
- Result comparison.
- Error tracking.
- Reporting quality.

### 3.3 Common Challenges

| Challenge | Description |
|---|---|
| Large inventories | Many targets must be tracked |
| Incomplete results | Some services may be unavailable |
| Different output formats | Protocols produce different output |
| Duplicate records | The same host may appear in multiple sources |
| Execution failures | Commands may fail or time out |
| Data sensitivity | Results may contain internal infrastructure details |
| Scope violations | Incorrect target selection may exceed authorization |

---

## 4. Assessment Inventory Design

A reliable bulk workflow starts with a well-defined inventory.

### 4.1 Suggested Project Structure

```text
NetExec-Bulk-Assessment/
├── config/
│   ├── targets.json
│   └── protocols.json
├── data/
│   ├── raw/
│   └── normalized/
├── logs/
├── reports/
├── scripts/
│   ├── main.py
│   ├── inventory.py
│   ├── runner.py
│   └── reporting.py
└── README.md
```

### 4.2 Target Inventory

Create `config/targets.json`:

```json
{
    "assessment": "Internal Lab Assessment",
    "authorized_targets": [
        {
            "id": "HOST-001",
            "target": "<authorized_target_1>",
            "description": "Lab Windows Server"
        },
        {
            "id": "HOST-002",
            "target": "<authorized_target_2>",
            "description": "Lab Linux Server"
        }
    ],
    "excluded_targets": []
}
```

The inventory should contain only approved targets.

### 4.3 Why Use JSON?

JSON provides:

- Structured data.
- Easy Python integration.
- Human-readable configuration.
- Support for nested objects.
- Consistent report generation.

### 4.4 Loading the Inventory

```python
import json
from pathlib import Path

def load_inventory(file_path):
    path = Path(file_path)

    if not path.is_file():
        raise FileNotFoundError(file_path)

    with path.open(encoding="utf-8") as file:
        inventory = json.load(file)

    targets = inventory.get("authorized_targets", [])

    if not targets:
        raise ValueError("No authorized targets found.")

    return inventory
```

### 4.5 Basic Inventory Validation

```python
def validate_inventory(inventory):
    targets = inventory.get("authorized_targets", [])
    excluded = set(inventory.get("excluded_targets", []))

    seen = set()

    for item in targets:
        target = item.get("target")

        if not target:
            raise ValueError("Target entry is missing.")

        if target in excluded:
            raise ValueError(
                f"Excluded target found in authorized list: {target}"
            )

        if target in seen:
            raise ValueError(
                f"Duplicate target found: {target}"
            )

        seen.add(target)

    return True
```

This is a basic consistency check. It does not replace formal authorization or network-range validation.

---

## 5. Protocol Task Configuration

Different protocols require different assessment operations.

Keep the protocol selection separate from the target inventory.

### 5.1 Protocol Configuration

Create `config/protocols.json`:

```json
{
    "protocols": [
        {
            "name": "smb",
            "enabled": true,
            "description": "SMB service validation"
        },
        {
            "name": "ldap",
            "enabled": true,
            "description": "LDAP service validation"
        },
        {
            "name": "ssh",
            "enabled": true,
            "description": "SSH service validation"
        },
        {
            "name": "winrm",
            "enabled": false,
            "description": "WinRM service validation"
        }
    ]
}
```

Only enable protocols permitted by the assessment scope.

### 5.2 Loading Protocol Configuration

```python
import json

def load_protocols(file_path):
    with open(file_path, encoding="utf-8") as file:
        config = json.load(file)

    return [
        item["name"]
        for item in config.get("protocols", [])
        if item.get("enabled") is True
    ]
```

### 5.3 Verify Installed NetExec Support

Before running protocol tasks:

```bash
nxc --help
```

Review protocol-specific options:

```bash
nxc smb --help
nxc ldap --help
nxc ssh --help
nxc winrm --help
```

Do not assume that every protocol or option is available in every NetExec release.

---

## 6. Designing the Enumeration Workflow

A controlled bulk assessment should separate preparation, execution, and reporting.

### Phase 1 — Preparation

- Load the authorized inventory.
- Validate target records.
- Load approved protocols.
- Confirm NetExec availability.
- Create output directories.
- Record the tool version.

### Phase 2 — Execution

- Iterate over authorized targets.
- Select approved protocols.
- Execute basic validation.
- Capture standard output.
- Capture standard error.
- Record process status.
- Continue or stop according to the defined error policy.

### Phase 3 — Data Processing

- Preserve raw results.
- Normalize record fields.
- Identify incomplete operations.
- Retain target and protocol relationships.
- Avoid unsupported security conclusions.

### Phase 4 — Reporting

- Generate structured output.
- Produce summary statistics.
- Document failures.
- Identify limitations.
- Prepare the final assessment report.

---

## 7. Building the Bulk Enumeration Runner

This example uses Python and NetExec subprocess execution.

The workflow is deliberately sequential.

### 7.1 Create `runner.py`

```python
import subprocess
from datetime import datetime, timezone


def execute_task(protocol, target, timeout=60):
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
            "stderr": "Execution exceeded the configured timeout."
        }
```

### 7.2 Understanding the Result

Each execution produces a structured record.

| Field | Description |
|---|---|
| `target` | Target associated with the operation |
| `protocol` | Selected protocol |
| `started_at` | Execution start timestamp |
| `returncode` | Subprocess exit code |
| `status` | Process execution status |
| `stdout` | Captured standard output |
| `stderr` | Captured standard error |

The process status describes execution behavior. It does not independently establish whether a host was vulnerable or whether authentication succeeded.

---

## 8. Processing the Inventory

Create `inventory.py`:

```python
import json
from pathlib import Path


def load_json(file_path):
    path = Path(file_path)

    if not path.is_file():
        raise FileNotFoundError(file_path)

    with path.open(encoding="utf-8") as file:
        return json.load(file)


def get_authorized_targets(inventory):
    targets = inventory.get("authorized_targets", [])

    if not targets:
        raise ValueError("No authorized targets configured.")

    return targets


def get_enabled_protocols(config):
    protocols = config.get("protocols", [])

    enabled = [
        item["name"]
        for item in protocols
        if item.get("enabled") is True
    ]

    if not enabled:
        raise ValueError("No protocols enabled.")

    return enabled
```

This module separates configuration loading from command execution.

---

## 9. Collecting Results

Create `main.py`:

```python
import shutil
import logging

from inventory import (
    load_json,
    get_authorized_targets,
    get_enabled_protocols
)

from runner import execute_task
from reporting import save_json_report


def main():
    if shutil.which("nxc") is None:
        raise RuntimeError("NetExec executable was not found.")

    inventory = load_json("config/targets.json")
    protocol_config = load_json("config/protocols.json")

    targets = get_authorized_targets(inventory)
    protocols = get_enabled_protocols(protocol_config)

    logging.basicConfig(
        level=logging.INFO,
        format="%(asctime)s %(levelname)s %(message)s"
    )

    results = []

    logging.info("Bulk assessment started.")

    for target_info in targets:
        target = target_info["target"]

        for protocol in protocols:
            logging.info(
                "Executing protocol=%s target=%s",
                protocol,
                target
            )

            result = execute_task(
                protocol,
                target
            )

            result["target_id"] = target_info.get("id")
            results.append(result)

    report_path = save_json_report(results)

    logging.info("Assessment completed.")
    logging.info("Report saved: %s", report_path)


if __name__ == "__main__":
    main()
```

### 9.1 Execution Order

For two targets and two protocols, the script executes:

```text
Target 1 → SMB
Target 1 → LDAP
Target 2 → SMB
Target 2 → LDAP
```

The workflow processes one task at a time.

### 9.2 Why Preserve Target IDs?

Target IDs make it easier to correlate records across:

- Inventory files.
- Raw command output.
- Normalized data.
- Reports.
- Follow-up assessment activities.

---

## 10. Raw Output Management

Raw output should be preserved separately from normalized data.

### 10.1 Why Preserve Raw Results?

Raw output provides:

- Original command evidence.
- Troubleshooting information.
- A reference for parser verification.
- Context for unexpected results.
- A way to review classification decisions.

### 10.2 Suggested Directory

```text
data/
├── raw/
│   ├── HOST-001_smb.txt
│   ├── HOST-001_ldap.txt
│   └── HOST-002_smb.txt
└── normalized/
    └── results.json
```

### 10.3 Saving Raw Output

A basic implementation:

```python
from pathlib import Path


def save_raw_output(result, output_directory="data/raw"):
    output_path = Path(output_directory)
    output_path.mkdir(parents=True, exist_ok=True)

    target_id = result.get("target_id", "UNKNOWN")
    protocol = result["protocol"]

    file_name = f"{target_id}_{protocol}.txt"

    content = (
        f"Target: {result['target']}\n"
        f"Protocol: {protocol}\n"
        f"Started: {result['started_at']}\n"
        f"Status: {result['status']}\n"
        f"Return Code: {result['returncode']}\n\n"
        f"STDOUT:\n{result['stdout']}\n"
        f"STDERR:\n{result['stderr']}\n"
    )

    (output_path / file_name).write_text(
        content,
        encoding="utf-8"
    )
```

For larger projects, include an assessment ID or unique execution identifier in filenames to avoid overwriting earlier evidence.

---

## 11. Data Normalization

Different protocols produce different output.

Normalization creates a common structure for reporting.

### 11.1 Example Normalized Record

```json
{
    "assessment_id": "LAB-001",
    "target_id": "HOST-001",
    "target": "<authorized_target>",
    "protocol": "smb",
    "operation": "basic_validation",
    "execution_status": "process_completed",
    "returncode": 0,
    "started_at": "2026-01-01T10:00:00+00:00",
    "raw_output_file": "HOST-001_smb.txt"
}
```

The timestamp is illustrative.

### 11.2 Normalization Function

```python
def normalize_result(result, assessment_id):
    return {
        "assessment_id": assessment_id,
        "target_id": result.get("target_id"),
        "target": result["target"],
        "protocol": result["protocol"],
        "operation": "basic_validation",
        "execution_status": result["status"],
        "returncode": result["returncode"],
        "started_at": result["started_at"]
    }
```

### 11.3 Separate Execution Status from Findings

Use distinct fields for:

- Process execution.
- Service availability.
- Authentication outcome.
- Enumeration findings.
- Confirmed security issues.

Do not infer all these categories from a single exit code.

---

## 12. JSON Reporting

Create `reporting.py`:

```python
import json
from pathlib import Path
from datetime import datetime, timezone


def save_json_report(results, output_directory="reports"):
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
        "result_count": len(results),
        "results": results
    }

    report_file.write_text(
        json.dumps(report, indent=4),
        encoding="utf-8"
    )

    return report_file
```

### 12.1 Example Report

```json
{
    "generated_at": "2026-01-01T10:30:00+00:00",
    "tool": "NetExec",
    "result_count": 2,
    "results": [
        {
            "target": "<authorized_target_1>",
            "protocol": "smb",
            "status": "process_completed",
            "returncode": 0
        },
        {
            "target": "<authorized_target_2>",
            "protocol": "smb",
            "status": "process_failed",
            "returncode": 1
        }
    ]
}
```

The records are illustrative and do not represent actual assessment results.

---

## 13. CSV Reporting

CSV is useful for spreadsheet-based review.

### 13.1 Export Results

```python
import csv
from pathlib import Path


def save_csv_report(results, file_path="reports/assessment.csv"):
    path = Path(file_path)
    path.parent.mkdir(parents=True, exist_ok=True)

    fields = [
        "target_id",
        "target",
        "protocol",
        "status",
        "returncode",
        "started_at"
    ]

    with path.open(
        "w",
        newline="",
        encoding="utf-8"
    ) as file:

        writer = csv.DictWriter(
            file,
            fieldnames=fields,
            extrasaction="ignore"
        )

        writer.writeheader()
        writer.writerows(results)

    return path
```

### 13.2 CSV Example

```csv
target_id,target,protocol,status,returncode
HOST-001,<authorized_target_1>,smb,process_completed,0
HOST-002,<authorized_target_2>,smb,process_failed,1
```

CSV is suitable for summary information. Preserve complete raw output separately.

---

## 14. Generating Assessment Statistics

A report should summarize execution without making unsupported security claims.

### 14.1 Basic Summary

```python
from collections import Counter


def generate_summary(results):
    status_counts = Counter(
        result["status"]
        for result in results
    )

    protocol_counts = Counter(
        result["protocol"]
        for result in results
    )

    return {
        "total_operations": len(results),
        "status_counts": dict(status_counts),
        "protocol_counts": dict(protocol_counts)
    }
```

### 14.2 Example

```python
summary = generate_summary(results)

print("Total operations:", summary["total_operations"])
print("Status counts:", summary["status_counts"])
print("Protocol counts:", summary["protocol_counts"])
```

### 14.3 Useful Metrics

| Metric | Description |
|---|---|
| Total targets | Number of inventory entries |
| Total operations | Number of attempted protocol tasks |
| Completed processes | Processes returning exit code zero |
| Failed processes | Processes returning non-zero status |
| Timeouts | Tasks exceeding their configured timeout |
| Missing executable | Tasks not executed because NetExec was unavailable |
| Protocol distribution | Number of tasks per protocol |

These metrics describe workflow execution, not the security posture of the environment.

---

## 15. Handling Incomplete Assessments

A bulk assessment may finish with incomplete results.

Possible reasons:

- Target unavailable.
- Service unavailable.
- Network interruption.
- Process timeout.
- NetExec executable missing.
- Invalid configuration.
- Unexpected output.
- Permission or environment problems.

### 15.1 Identify Incomplete Tasks

```python
def find_incomplete_results(results):
    incomplete_statuses = {
        "process_failed",
        "timeout",
        "executable_not_found"
    }

    return [
        result
        for result in results
        if result["status"] in incomplete_statuses
    ]
```

### 15.2 Review Incomplete Tasks

```python
incomplete = find_incomplete_results(results)

for item in incomplete:
    print(
        item["target"],
        item["protocol"],
        item["status"]
    )
```

### 15.3 Retry Policy

Retries should not be automatic by default.

Before retrying:

1. Identify the failure category.
2. Review the original output.
3. Confirm the target remains in scope.
4. Check service availability.
5. Consider authentication lockout risk.
6. Obtain approval if the retry changes the original test plan.

Do not repeatedly retry authentication failures.

---

## 16. Final Assessment Report

A technical report should communicate both findings and limitations.

### 16.1 Recommended Report Structure

```markdown
# Internal Network Assessment Report

## 1. Executive Summary

## 2. Assessment Scope

## 3. Environment Description

## 4. Tools and Versions

## 5. Assessment Methodology

## 6. Target Inventory

## 7. Protocol Coverage

## 8. Execution Summary

## 9. Enumeration Results

## 10. Incomplete Operations

## 11. Operational Impact

## 12. Limitations

## 13. Recommendations

## 14. Appendix
```

### 16.2 Example Execution Summary

| Metric | Result |
|---|---:|
| Authorized targets | 10 |
| Protocols selected | 3 |
| Planned operations | 30 |
| Process completed | 27 |
| Process failed | 2 |
| Timed out | 1 |

The numbers are illustrative.

### 16.3 Limitations

A report should clearly state:

- Which targets were assessed.
- Which targets were excluded.
- Which protocols were tested.
- Which operations were not completed.
- Whether monitoring coverage was available.
- Whether results were manually verified.
- Which findings require additional investigation.

---

## 17. Practical Exercises

All exercises must use an isolated lab or explicitly authorized environment.

### Exercise 1 — Build an Inventory

Create a JSON inventory containing:

- Assessment name.
- Authorized targets.
- Target identifiers.
- Target descriptions.
- Excluded targets.

Tasks:

1. Create `targets.json`.
2. Load it with Python.
3. Validate required fields.
4. Detect duplicate target identifiers.
5. Confirm excluded targets are not included.

**Expected Output:** A validated target inventory.

### Exercise 2 — Configure Protocol Tasks

Create a protocol configuration file.

Tasks:

1. List approved protocols.
2. Enable permitted protocols.
3. Disable protocols outside scope.
4. Load the configuration.
5. Verify protocol names against the installed NetExec version.

**Expected Output:** A protocol task configuration.

### Exercise 3 — Build a Controlled Runner

Implement a Python script that:

- Loads the inventory.
- Loads approved protocols.
- Executes basic validation sequentially.
- Captures output.
- Records process status.

**Expected Output:** A collection of structured execution records.

### Exercise 4 — Preserve Raw Evidence

Tasks:

1. Save standard output.
2. Save standard error.
3. Include target identifiers.
4. Include protocol names.
5. Record timestamps.
6. Avoid overwriting earlier assessment evidence.

**Expected Output:** A raw evidence directory.

### Exercise 5 — Generate Reports

Tasks:

1. Export JSON results.
2. Export CSV summary data.
3. Calculate execution statistics.
4. Identify incomplete operations.
5. Preserve the original command output.

**Expected Output:** JSON and CSV assessment reports.

### Exercise 6 — Final Review

Review the complete workflow.

Tasks:

1. Compare the inventory with the approved scope.
2. Verify all planned tasks have records.
3. Identify missing results.
4. Review error messages.
5. Confirm that no unsupported security conclusions were generated.
6. Prepare the final assessment report.

**Expected Output:** A completed bulk assessment report.

---

## 18. Troubleshooting

### Problem 1 — Invalid JSON Configuration

Possible causes:

- Missing commas.
- Incorrect quotation marks.
- Invalid JSON structure.
- Incorrect field names.

Validate:

```bash
python3 -m json.tool config/targets.json
```

### Problem 2 — Missing Target Identifier

Verify that each inventory record contains the expected fields.

Example:

```python
required_fields = {"id", "target"}

for item in targets:
    missing = required_fields - item.keys()

    if missing:
        print("Missing fields:", missing)
```

### Problem 3 — Duplicate Output Files

Use unique assessment IDs or execution timestamps in filenames.

### Problem 4 — Unexpected Protocol Failure

Check:

```bash
nxc --version
nxc smb --help
```

Then review:

- Protocol availability.
- Target service state.
- Network connectivity.
- Command output.
- Installed NetExec version.

### Problem 5 — Incomplete Reports

Check:

- Whether all results were collected.
- Whether report generation completed.
- Whether output directories exist.
- Whether the process had write permission.
- Whether exceptions interrupted execution.

### Problem 6 — Confusing Process Status with Findings

Do not classify a target as secure or vulnerable based only on a subprocess return code.

Review the original output and verify findings using the appropriate assessment methodology.

---

## 19. Best Practices

### Inventory Management

- Maintain an approved target inventory.
- Use unique target identifiers.
- Keep excluded targets separate.
- Validate configuration before execution.
- Record inventory changes.

### Execution Management

- Start with small assessment scopes.
- Process tasks sequentially unless concurrency is explicitly approved.
- Use reasonable timeouts.
- Avoid unnecessary repeated operations.
- Monitor service health.

### Evidence Management

- Preserve raw output.
- Store normalized results separately.
- Record timestamps.
- Use unique assessment identifiers.
- Protect sensitive information.

### Reporting

- Separate facts from interpretation.
- Document incomplete operations.
- Include assessment limitations.
- Distinguish process results from security findings.
- Keep recommendations actionable.

### Security

- Never assume that a target is authorized because it appears in a file.
- Avoid hardcoded credentials.
- Protect configuration and reports.
- Avoid uncontrolled retries.
- Stop when unexpected operational impact occurs.

---

## 20. Knowledge Check

1. What is bulk enumeration?
2. Why should target inventories be structured?
3. What is the purpose of a protocol configuration file?
4. Why should raw output be preserved?
5. What is data normalization?
6. What is the difference between JSON and CSV reporting?
7. Why should process status be separated from security findings?
8. What information should be included in an assessment record?
9. Why should retries require review?
10. What is an incomplete assessment operation?
11. Why are unique target identifiers useful?
12. What should a final report say about limitations?

### Suggested Answers

1. Organized information collection across multiple authorized targets.
2. To maintain consistency, scope control, and traceability.
3. To define which protocol tasks are approved for execution.
4. To retain original evidence and support verification.
5. Converting different records into a common structure.
6. JSON supports nested structured data; CSV is useful for tabular data.
7. A completed process does not automatically prove a security finding.
8. Target, protocol, operation, timestamp, status, and relevant output.
9. Repeated operations may create unnecessary workload or authentication risks.
10. An operation that did not complete as planned.
11. They allow records to be correlated across files and reports.
12. It should identify what was not tested, completed, or verified.

---

## 21. Completion Checklist

### Inventory

- [ ] Create a structured target inventory.
- [ ] Define authorized targets.
- [ ] Record excluded targets.
- [ ] Validate target records.
- [ ] Use unique target identifiers.

### Execution

- [ ] Configure approved protocols.
- [ ] Verify NetExec availability.
- [ ] Execute tasks sequentially.
- [ ] Capture standard output.
- [ ] Capture standard error.
- [ ] Record execution status.

### Data Management

- [ ] Preserve raw output.
- [ ] Normalize result records.
- [ ] Identify incomplete operations.
- [ ] Avoid duplicate records.
- [ ] Protect assessment data.

### Reporting

- [ ] Generate JSON output.
- [ ] Generate CSV output.
- [ ] Calculate execution statistics.
- [ ] Document limitations.
- [ ] Prepare a final report.

### Operational Safety

- [ ] Confirm scope before execution.
- [ ] Avoid unnecessary retries.
- [ ] Monitor service health.
- [ ] Stop on unexpected impact.
- [ ] Maintain evidence integrity.

---

## 22. Quick Reference

### Configuration Files

```text
config/
├── targets.json
└── protocols.json
```

### NetExec Verification

```bash
nxc --version
nxc smb --help
nxc ldap --help
nxc ssh --help
```

### Python Execution

```python
import subprocess

result = subprocess.run(
    ["nxc", "smb", "<authorized_target>"],
    capture_output=True,
    text=True,
    timeout=60
)
```

### JSON

```python
import json

with open("report.json", "w", encoding="utf-8") as file:
    json.dump(data, file, indent=4)
```

### CSV

```python
import csv

with open("report.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=fields)
    writer.writeheader()
    writer.writerows(results)
```

### Result Statistics

```python
from collections import Counter

status_counts = Counter(
    item["status"] for item in results
)
```

### Recommended Data Layers

| Layer | Purpose |
|---|---|
| Inventory | Authorized target definitions |
| Configuration | Approved protocol tasks |
| Raw data | Original command output |
| Normalized data | Consistent result records |
| Reports | Human-readable assessment summaries |

---

## 23. References

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)
- [Python Documentation](https://docs.python.org/3/)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Python — json](https://docs.python.org/3/library/json.html)
- [Python — csv](https://docs.python.org/3/library/csv.html)
- [Python — logging](https://docs.python.org/3/library/logging.html)
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)

---

## 24. Lab Completion

You have completed this lab when you can build a controlled bulk enumeration workflow that loads an authorized inventory, executes approved NetExec tasks, preserves raw evidence, normalizes results, identifies incomplete operations, and generates structured reports.

**Key takeaway:** Bulk automation is not simply about executing commands against more targets. It is about maintaining scope, traceability, evidence quality, and operational control throughout the assessment.