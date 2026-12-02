# Lab 35 — Bash Automation

## 1. Lab Overview

Bash is a command-line scripting language commonly used in Linux environments.

It can automate repetitive tasks, organize command execution, process text files, and simplify assessment workflows.

NetExec supports multiple protocols and assessment operations. Bash can help organize these operations into repeatable workflows while maintaining control over targets and execution results.

This lab introduces practical Bash automation techniques for authorized NetExec assessments.

Topics include:

- Bash fundamentals.
- Variables and command arguments.
- Target lists.
- Loops and conditional statements.
- NetExec command execution.
- Exit codes and error handling.
- Output redirection.
- Logging.
- Basic reporting.
- Safe automation practices.

> **Safety boundary:** All examples are intended for isolated labs or explicitly authorized assessment environments. Automation must preserve scope restrictions and must not be used to perform uncontrolled authentication attempts or disruptive operations.

---

## 2. Learning Objectives

By completing this lab, you should be able to:

1. Create and execute Bash scripts.
2. Store NetExec targets in text files.
3. Use variables to organize commands.
4. Iterate over authorized targets.
5. Execute basic NetExec enumeration commands.
6. Capture command output.
7. Handle errors and exit codes.
8. Create structured activity logs.
9. Build reusable assessment scripts.
10. Understand the limitations of simple automation.

---

## 3. Bash Fundamentals

### 3.1 What Is Bash?

Bash stands for Bourne Again Shell.

It provides:

- Command execution.
- Variables.
- Conditional statements.
- Loops.
- Functions.
- Input and output redirection.
- Pipeline processing.
- Script automation.

Check the installed Bash version:

```bash
bash --version
```

Check the current shell:

```bash
echo "$SHELL"
```

### 3.2 Creating a Script

Create a file:

```bash
nano basic.sh
```

Example:

```bash
#!/usr/bin/env bash

echo "NetExec Automation Lab"
echo "Bash is ready."
```

Make the script executable:

```bash
chmod +x basic.sh
```

Execute it:

```bash
./basic.sh
```

Alternatively:

```bash
bash basic.sh
```

### 3.3 Shebang

The first line:

```bash
#!/usr/bin/env bash
```

Identifies the interpreter used to execute the script.

It helps the operating system locate Bash through the current environment.

---

## 4. Variables

Variables make scripts reusable.

### 4.1 Basic Variables

```bash
#!/usr/bin/env bash

TARGET="192.0.2.10"
PROTOCOL="smb"

echo "Target: $TARGET"
echo "Protocol: $PROTOCOL"
```

### 4.2 NetExec Variables

```bash
#!/usr/bin/env bash

TARGET="<authorized_target>"
USERNAME="<lab_username>"
PROTOCOL="smb"

echo "Running $PROTOCOL assessment"
echo "Target: $TARGET"
echo "Account: $USERNAME"
```

### 4.3 Variable Assignment Rules

Correct:

```bash
TARGET="192.0.2.10"
```

Incorrect:

```bash
TARGET = "192.0.2.10"
```

Do not place spaces around the assignment operator.

### 4.4 Read User Input

```bash
#!/usr/bin/env bash

read -r -p "Enter authorized target: " TARGET

echo "Selected target: $TARGET"
```

For security-sensitive input, avoid displaying or echoing secrets unnecessarily.

---

## 5. Command-Line Arguments

Bash scripts can accept arguments.

Example:

```bash
#!/usr/bin/env bash

TARGET="$1"
PROTOCOL="$2"

echo "Target: $TARGET"
echo "Protocol: $PROTOCOL"
```

Execute:

```bash
./assessment.sh 192.0.2.10 smb
```

### 5.1 Common Special Variables

| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Exit code of the last command |
| `$$` | Current shell process ID |

### 5.2 Validate Required Arguments

```bash
#!/usr/bin/env bash

set -u

if [[ $# -lt 2 ]]; then
    echo "Usage: $0 <authorized_target> <protocol>"
    exit 1
fi

TARGET="$1"
PROTOCOL="$2"

echo "Target: $TARGET"
echo "Protocol: $PROTOCOL"
```

This prevents the script from continuing without its required arguments.

---

## 6. Conditional Statements

Conditional statements allow scripts to make decisions.

### 6.1 Basic If Statement

```bash
#!/usr/bin/env bash

TARGET="<authorized_target>"

if [[ -n "$TARGET" ]]; then
    echo "Target is configured."
else
    echo "Target is missing."
fi
```

### 6.2 Check Whether NetExec Exists

```bash
#!/usr/bin/env bash

if command -v nxc >/dev/null 2>&1; then
    echo "NetExec is installed."
else
    echo "NetExec was not found."
    exit 1
fi
```

### 6.3 Check a Command's Exit Code

```bash
#!/usr/bin/env bash

nxc smb "<authorized_target>"

STATUS=$?

if [[ "$STATUS" -eq 0 ]]; then
    echo "Command completed successfully."
else
    echo "Command returned exit code: $STATUS"
fi
```

An exit code of zero generally indicates successful command completion.

It does not necessarily mean that the target was reachable or that every intended assessment operation succeeded. Interpret NetExec output as well.

---

## 7. Loops

Loops are useful when an assessment includes multiple authorized targets.

### 7.1 For Loop

```bash
#!/usr/bin/env bash

for TARGET in \
    "<authorized_target_1>" \
    "<authorized_target_2>"
do
    echo "Processing: $TARGET"
done
```

This example demonstrates iteration without making network requests.

### 7.2 While Loop

```bash
#!/usr/bin/env bash

while IFS= read -r TARGET; do
    [[ -z "$TARGET" ]] && continue

    echo "Processing: $TARGET"

done < targets.txt
```

`IFS=` and `read -r` help preserve input lines without unwanted splitting or backslash interpretation.

### 7.3 Reading a Target File

Create:

```text
targets.txt
```

Example content:

```text
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

Read the file:

```bash
while IFS= read -r TARGET; do
    [[ -z "$TARGET" ]] && continue
    echo "$TARGET"
done < targets.txt
```

Only place explicitly authorized targets in this file.

---

## 8. Executing NetExec Commands

### 8.1 Basic SMB Validation

```bash
nxc smb "<authorized_target>"
```

### 8.2 Using a Variable

```bash
#!/usr/bin/env bash

TARGET="<authorized_target>"

nxc smb "$TARGET"
```

### 8.3 Basic LDAP Validation

```bash
nxc ldap "<authorized_target>"
```

### 8.4 Basic SSH Validation

```bash
nxc ssh "<authorized_target>"
```

These examples demonstrate command organization. They do not imply that every protocol is enabled or reachable on every target.

### 8.5 Protocol Selection

A script can select a protocol through an argument:

```bash
#!/usr/bin/env bash

set -u

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 <protocol> <authorized_target>"
    exit 1
fi

PROTOCOL="$1"
TARGET="$2"

case "$PROTOCOL" in
    smb|ldap|winrm|ssh|mssql|rdp)
        nxc "$PROTOCOL" "$TARGET"
        ;;
    *)
        echo "Unsupported protocol: $PROTOCOL"
        exit 1
        ;;
esac
```

Before using a protocol, verify that it is supported by the installed NetExec version:

```bash
nxc --help
```

---

## 9. Combining Target Lists and NetExec

A target-list workflow can organize basic validation across approved hosts.

### 9.1 Example Directory

```text
netexec-automation/
├── targets.txt
├── smb_check.sh
└── logs/
```

### 9.2 SMB Validation Script

Create `smb_check.sh`:

```bash
#!/usr/bin/env bash

set -u

TARGET_FILE="targets.txt"
LOG_DIR="logs"
LOG_FILE="$LOG_DIR/smb-validation.log"

if ! command -v nxc >/dev/null 2>&1; then
    echo "Error: NetExec is not installed."
    exit 1
fi

if [[ ! -f "$TARGET_FILE" ]]; then
    echo "Error: Target file not found."
    exit 1
fi

mkdir -p "$LOG_DIR"

echo "SMB validation started: $(date -Is)" >> "$LOG_FILE"

while IFS= read -r TARGET; do
    [[ -z "$TARGET" ]] && continue
    [[ "$TARGET" == \#* ]] && continue

    echo "Checking: $TARGET"

    {
        echo "----------------------------------------"
        echo "Target: $TARGET"
        echo "Time: $(date -Is)"

        nxc smb "$TARGET"
        STATUS=$?

        echo "Exit code: $STATUS"
    } >> "$LOG_FILE" 2>&1

done < "$TARGET_FILE"

echo "SMB validation completed: $(date -Is)" >> "$LOG_FILE"

echo "Results saved to: $LOG_FILE"
```

Make it executable:

```bash
chmod +x smb_check.sh
```

Run:

```bash
./smb_check.sh
```

### 9.3 What This Script Does

1. Checks whether NetExec is installed.
2. Checks whether the target file exists.
3. Creates a log directory.
4. Reads targets one line at a time.
5. Skips empty lines and comments.
6. Executes a basic SMB validation.
7. Records output and exit codes.
8. Records start and completion timestamps.

The script processes targets sequentially. This makes the execution order easier to understand and review.

---

## 10. Output Redirection

Bash provides several mechanisms for capturing output.

### 10.1 Standard Output

```bash
nxc smb "<authorized_target>" > result.txt
```

Writes standard output to a file, replacing its previous contents.

### 10.2 Append Output

```bash
nxc smb "<authorized_target>" >> result.txt
```

Appends standard output.

### 10.3 Capture Errors

```bash
nxc smb "<authorized_target>" 2> errors.txt
```

Writes standard error to a separate file.

### 10.4 Capture Both Streams

```bash
nxc smb "<authorized_target>" > result.txt 2>&1
```

Captures standard output and standard error in one file.

### 10.5 Tee

```bash
nxc smb "<authorized_target>" 2>&1 | tee result.txt
```

Displays output while saving it.

Append instead:

```bash
nxc smb "<authorized_target>" 2>&1 | tee -a result.txt
```

---

## 11. Functions

Functions help organize reusable script logic.

### 11.1 Basic Function

```bash
#!/usr/bin/env bash

show_target() {
    echo "Current target: $1"
}

show_target "<authorized_target>"
```

### 11.2 NetExec Validation Function

```bash
#!/usr/bin/env bash

validate_smb() {
    local TARGET="$1"

    echo "Starting SMB validation for: $TARGET"

    nxc smb "$TARGET"
}

validate_smb "<authorized_target>"
```

### 11.3 Reusable Logging Function

```bash
#!/usr/bin/env bash

LOG_FILE="assessment.log"

log_message() {
    local MESSAGE="$1"

    printf '[%s] %s\n' "$(date -Is)" "$MESSAGE" >> "$LOG_FILE"
}

log_message "Assessment started."
log_message "Scope validation completed."
log_message "Assessment finished."
```

Functions reduce duplication and make larger scripts easier to maintain.

---

## 12. Error Handling

Automation should detect and document failures.

### 12.1 Strict Mode

A common starting point is:

```bash
set -Eeuo pipefail
```

This enables:

- `-e`: Exit when certain commands fail.
- `-E`: Inherit error traps in functions and subshell contexts.
- `-u`: Treat unset variables as errors.
- `pipefail`: Return a failing status when a command in a pipeline fails.

However, strict mode does not eliminate the need for explicit error handling. Some commands are expected to return non-zero status during normal workflows.

### 12.2 Explicit Error Handling

```bash
#!/usr/bin/env bash

TARGET="<authorized_target>"

if nxc smb "$TARGET"; then
    echo "Command completed with a successful exit status."
else
    STATUS=$?
    echo "Command failed with exit code: $STATUS"
fi
```

### 12.3 Error Categories

| Error | Possible Cause |
|---|---|
| Command not found | NetExec is not installed or unavailable in PATH |
| File not found | Incorrect target-list path |
| Permission denied | Script lacks execution permission |
| Invalid protocol | Unsupported or incorrectly specified protocol |
| Connection failure | Service unavailable or network issue |
| Authentication failure | Incorrect credentials or account context |
| Timeout | Target or service did not respond in time |

Do not interpret every non-zero exit code as the same type of failure.

---

## 13. Basic Automation Project

### Project: NetExec Basic Assessment Runner

Build a small Bash tool that:

- Checks NetExec availability.
- Accepts an authorized target file.
- Accepts a protocol argument.
- Validates the requested protocol.
- Processes targets sequentially.
- Records execution output.
- Records exit codes.
- Produces a completion summary.

### Suggested Structure

```text
NetExec-Bash-Runner/
├── assessment.sh
├── targets.txt
├── logs/
│   └── assessment.log
└── README.md
```

### Implementation

Create `assessment.sh`:

```bash
#!/usr/bin/env bash

set -u

if [[ $# -ne 2 ]]; then
    echo "Usage: $0 <protocol> <target_file>"
    exit 1
fi

PROTOCOL="$1"
TARGET_FILE="$2"

case "$PROTOCOL" in
    smb|ldap|winrm|ssh|mssql|rdp)
        ;;
    *)
        echo "Unsupported protocol: $PROTOCOL"
        exit 1
        ;;
esac

if ! command -v nxc >/dev/null 2>&1; then
    echo "Error: NetExec was not found."
    exit 1
fi

if [[ ! -f "$TARGET_FILE" ]]; then
    echo "Error: Target file does not exist."
    exit 1
fi

LOG_DIR="logs"
LOG_FILE="$LOG_DIR/assessment-$(date +%Y%m%d-%H%M%S).log"

mkdir -p "$LOG_DIR"

TOTAL=0
COMPLETED=0
FAILED=0

log() {
    printf '[%s] %s\n' "$(date -Is)" "$1" | tee -a "$LOG_FILE"
}

log "Assessment started."
log "Protocol: $PROTOCOL"

while IFS= read -r TARGET; do
    [[ -z "$TARGET" ]] && continue
    [[ "$TARGET" == \#* ]] && continue

    TOTAL=$((TOTAL + 1))

    log "Processing target: $TARGET"

    if nxc "$PROTOCOL" "$TARGET" >> "$LOG_FILE" 2>&1; then
        COMPLETED=$((COMPLETED + 1))
        log "Command completed for: $TARGET"
    else
        STATUS=$?
        FAILED=$((FAILED + 1))
        log "Command returned exit code $STATUS for: $TARGET"
    fi

done < "$TARGET_FILE"

log "Assessment completed."
log "Targets processed: $TOTAL"
log "Successful command exits: $COMPLETED"
log "Non-zero command exits: $FAILED"
log "Log file: $LOG_FILE"
```

Run:

```bash
chmod +x assessment.sh
```

```bash
./assessment.sh smb targets.txt
```

**Important:** The summary counts command exit statuses, not verified reachable hosts or successful security findings. NetExec output must still be reviewed to determine what happened on each target.

---

## 14. Troubleshooting

### Problem 1 — Permission Denied

Error:

```text
Permission denied
```

Solution:

```bash
chmod +x assessment.sh
```

Or execute with:

```bash
bash assessment.sh
```

### Problem 2 — NetExec Not Found

Error:

```text
nxc: command not found
```

Check:

```bash
command -v nxc
```

Check the installation environment and PATH.

### Problem 3 — Target File Not Found

Check:

```bash
ls -l targets.txt
```

Verify the current directory:

```bash
pwd
```

Use an absolute path when necessary.

### Problem 4 — Empty Target Lines

Skip empty lines:

```bash
[[ -z "$TARGET" ]] && continue
```

### Problem 5 — Unexpected Exit Codes

Review:

- NetExec output.
- Protocol-specific errors.
- Network connectivity.
- Target service availability.
- Authentication context.
- Installed NetExec version.

### Problem 6 — Log File Is Empty

Check:

- Whether the command actually executed.
- Whether the log directory exists.
- Whether the script has write permission.
- Whether output was redirected correctly.

---

## 15. Best Practices

### Script Design

- Use clear variable names.
- Separate configuration from execution.
- Validate arguments.
- Use functions for reusable logic.
- Keep scripts small and focused.
- Document assumptions.

### Target Management

- Use explicit authorized target lists.
- Validate input files.
- Skip comments and empty lines.
- Avoid automatically expanding scope.
- Review target lists before execution.

### Error Handling

- Check command availability.
- Capture exit codes.
- Preserve standard error.
- Distinguish execution failure from assessment findings.
- Record unexpected behavior.

### Logging

- Include timestamps.
- Record the selected protocol.
- Record each processed target.
- Preserve relevant command output.
- Protect logs because they may contain sensitive information.

### Security

- Do not hardcode passwords.
- Do not place secrets in command-line arguments unnecessarily.
- Avoid storing credentials in scripts.
- Restrict access to output files.
- Do not run scripts against unapproved target ranges.

---

## 16. Knowledge Check

1. What is Bash?
2. What does a shebang identify?
3. What does `$1` represent?
4. What does `$?` represent?
5. Why should `read -r` be used when reading target files?
6. What is the difference between `>` and `>>`?
7. What does `2>&1` do?
8. Why are functions useful?
9. What does `command -v nxc` check?
10. Why should scripts validate their arguments?
11. Does exit code zero prove that every target was successfully assessed?
12. Why should target lists contain only authorized systems?

### Suggested Answers

1. A command-line shell and scripting language.
2. The interpreter used to execute a script.
3. The first command-line argument.
4. The exit status of the last executed command.
5. It prevents backslash interpretation and helps preserve input lines.
6. `>` replaces a file's contents; `>>` appends.
7. Redirects standard error to the same destination as standard output.
8. They provide reusable and organized script logic.
9. Whether the `nxc` executable is available through PATH.
10. To prevent execution with missing or invalid input.
11. No. It indicates command completion status, not complete assessment success.
12. To maintain authorization and scope boundaries.

---

## 17. Completion Checklist

### Bash Fundamentals

- [ ] Create a Bash script.
- [ ] Understand the shebang.
- [ ] Use variables.
- [ ] Read command-line arguments.
- [ ] Use conditional statements.
- [ ] Use loops.
- [ ] Create functions.

### NetExec Integration

- [ ] Check NetExec availability.
- [ ] Execute a basic protocol command.
- [ ] Read targets from a file.
- [ ] Validate protocol arguments.
- [ ] Process targets sequentially.

### Error Handling and Logging

- [ ] Capture exit codes.
- [ ] Handle missing files.
- [ ] Capture standard output.
- [ ] Capture standard error.
- [ ] Generate timestamped logs.
- [ ] Produce a completion summary.

### Operational Safety

- [ ] Use an authorized target list.
- [ ] Avoid hardcoded credentials.
- [ ] Review scripts before execution.
- [ ] Keep logs protected.
- [ ] Avoid uncontrolled automation.

---

## 18. Quick Reference

### Bash Variables

```bash
TARGET="<authorized_target>"
PROTOCOL="smb"
```

### Arguments

```bash
$0
$1
$2
$#
$@
$?
```

### Conditions

```bash
if [[ -f "targets.txt" ]]; then
    echo "File exists."
fi
```

### Loops

```bash
for ITEM in one two three; do
    echo "$ITEM"
done
```

```bash
while IFS= read -r ITEM; do
    echo "$ITEM"
done < targets.txt
```

### Output

```bash
command > output.txt
command >> output.txt
command 2> errors.txt
command > output.txt 2>&1
command 2>&1 | tee output.txt
```

### Functions

```bash
my_function() {
    echo "Hello"
}
```

### NetExec

```bash
nxc --version
nxc smb --help
nxc smb "<authorized_target>"
nxc ldap "<authorized_target>"
nxc ssh "<authorized_target>"
```

---

## 19. References

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [GNU Bash Reference Manual — Shell Scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [ShellCheck](https://www.shellcheck.net/)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Documentation](https://www.netexec.wiki/)

---

## 20. Lab Completion

You have completed this lab when you can write a reusable Bash script that validates input, processes an authorized target list, executes basic NetExec commands, captures output, handles errors, and generates structured logs.

**Key takeaway:** Bash automation should improve consistency and repeatability without removing human control over scope, authorization, and operational impact.