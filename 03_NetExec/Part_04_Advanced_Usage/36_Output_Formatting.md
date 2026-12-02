# 36. Output Formatting

**Academy:** NetExec Master Academy  
**Part:** 04 — Advanced Usage  
**Lesson:** 36 — Output Formatting  
**Difficulty:** Advanced  
**Primary Tool:** NetExec (`nxc`)

---

## 1. Overview

Output formatting is an important part of using NetExec effectively.

During an assessment, NetExec generates information about connections, authentication attempts, discovered hosts, protocol responses, and enumeration results.

Understanding this output is essential for:

- Identifying successful and failed operations.
- Understanding authentication results.
- Troubleshooting connection problems.
- Recording assessment findings.
- Maintaining evidence for technical reports.
- Separating important findings from diagnostic information.

NetExec provides several output-related options, including:

- `--verbose`
- `--debug`
- `--no-progress`
- `--log`

It also supports persistent logging through the `nxc.conf` configuration file.

This lesson explains how these options work and how to organize NetExec output into useful assessment records.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Understand the structure of NetExec terminal output.
2. Interpret common status indicators.
3. Distinguish successful operations from failures.
4. Explain the difference between normal, verbose, and debug output.
5. Use `--verbose` and `--debug`.
6. Disable progress indicators with `--no-progress`.
7. Save command output using `--log`.
8. Configure persistent logging through `nxc.conf`.
9. Organize logs for individual assessments.
10. Protect sensitive information contained in log files.

---

## 3. Understanding NetExec Output

NetExec uses structured console messages to make assessment results easier to understand.

A typical output line may look like:

```text
SMB  192.0.2.10  445  DC01  [+] CORP\labuser:Password123!
```

This is an illustrative example. Actual output depends on the protocol, NetExec version, and operation.

### 3.1 Output Components

| Component | Description |
|---|---|
| Protocol | Protocol being used |
| IP Address | Target IP address |
| Port | Target service port |
| Hostname | Resolved or reported hostname |
| Status Indicator | Result category |
| Message | Authentication or enumeration information |

The output format helps associate each result with its target.

### 3.2 Common Status Indicators

NetExec commonly uses these indicators:

| Indicator | General Meaning |
|---|---|
| `[+]` | Successful operation or positive finding |
| `[-]` | Failed operation or negative result |
| `[*]` | Informational message |
| `[!]` | Warning or noteworthy condition |

The exact meaning depends on the message and the operation.

For example:

```text
[+] Connection successful
[-] Authentication failed
[*] Enumerating shares
[!] Access denied
```

Do not interpret every `[+]` as proof of administrative privileges. Read the accompanying message.

### 3.3 Target Context

NetExec output commonly includes:

- Target address.
- Service port.
- Hostname.
- Protocol.
- Module name, when applicable.

This context helps identify which system generated a particular result.

---

## 4. Standard Output

Standard output is the default display mode when no additional verbosity option is specified.

Example:

```bash
nxc smb <authorized_target>
```

Standard output is useful for routine operations because it avoids excessive diagnostic information.

A typical workflow:

```text
Command
   |
   v
Connection Attempt
   |
   v
Authentication / Enumeration
   |
   v
Result Messages
```

Standard output should be sufficient for many ordinary enumeration tasks.

---

## 5. Verbose Output

### 5.1 What Is Verbose Mode?

Verbose mode provides additional operational information.

It is useful when the standard output does not provide enough context to understand what NetExec is doing.

Enable it with:

```bash
nxc smb <authorized_target> --verbose
```

Short form:

```bash
nxc smb <authorized_target> -v
```

The exact availability of short aliases should be checked against the installed version. `--verbose` is the explicit form.

### 5.2 When Should You Use Verbose Mode?

Use verbose mode when:

- You need additional information about an operation.
- You are investigating unexpected behavior.
- You want more context about protocol processing.
- Standard output is insufficient for your troubleshooting task.

### 5.3 Verbose Output Example

Conceptual example:

```text
[*] Starting SMB connection
[*] Connecting to target
[*] Negotiating SMB protocol
[+] Connection established
```

The exact messages vary by protocol and version.

Verbose mode increases visibility into application activity, but it does not necessarily expose every internal operation.

---

## 6. Debug Output

### 6.1 What Is Debug Mode?

Debug mode provides more detailed diagnostic information than standard output or verbose mode.

Enable it with:

```bash
nxc smb <authorized_target> --debug
```

Debug mode is especially useful when investigating:

- Unexpected exceptions.
- Protocol negotiation problems.
- Authentication failures.
- Connection interruptions.
- Module execution errors.
- Internal application behavior.

### 6.2 Debug Output Example

A conceptual example:

```text
DEBUG: Initializing SMB connection
DEBUG: Preparing authentication context
DEBUG: Starting protocol negotiation
DEBUG: Processing server response
DEBUG: Connection operation completed
```

The exact content depends on the code path being executed.

### 6.3 Verbose vs. Debug

| Feature | Standard | Verbose | Debug |
|---|---|---|---|
| Basic results | Yes | Yes | Yes |
| Additional operational information | Limited | Yes | Yes |
| Diagnostic details | Limited | More | Extensive |
| Troubleshooting usefulness | Basic | Moderate | High |
| Output volume | Low | Medium | High |

### 6.4 Important Rule

Use debug mode when necessary.

Large amounts of diagnostic information can make important findings harder to identify.

Debug output may also reveal sensitive operational details, so protect it like other assessment evidence.

---

## 7. Controlling Progress Output

### 7.1 What Is Progress Output?

NetExec can display progress information while processing targets or operations.

This is useful when working with multiple authorized targets.

However, progress indicators may be inconvenient when:

- Redirecting output.
- Running automated scripts.
- Saving logs.
- Processing output in CI/CD environments.
- Working with terminals that do not support dynamic progress rendering.

### 7.2 Disabling Progress

Use:

```bash
nxc smb <authorized_target> --no-progress
```

Example:

```bash
nxc smb 192.0.2.10 --no-progress
```

This disables the progress display.

### 7.3 When Is It Useful?

`--no-progress` can make output easier to consume in automated workflows.

For example:

```bash
nxc smb <authorized_target> --no-progress --verbose
```

This provides verbose output without the progress indicator.

---

## 8. Saving Output with --log

### 8.1 What Does --log Do?

NetExec supports the `--log` option to save the output of the current command into a specified file.

Example:

```bash
nxc smb <authorized_target> --log smb_results.log
```

This is useful when you want to save an individual command's results without enabling persistent logging.

### 8.2 Saving Verbose Output

```bash
nxc smb <authorized_target> --verbose --log smb_verbose.log
```

### 8.3 Saving Debug Output

```bash
nxc smb <authorized_target> --debug --log smb_debug.log
```

### 8.4 Saving Output Without Progress

```bash
nxc smb <authorized_target> --no-progress --log smb_results.log
```

### 8.5 Important Distinction

The `--log` option is intended for logging the current command.

It should not be confused with global logging through `nxc.conf`.

Use `--log` when you want a specific command to produce a dedicated log file.

---

## 9. Persistent Logging with nxc.conf

### 9.1 What Is nxc.conf?

NetExec uses a configuration file to store persistent application settings.

The default configuration file is:

```text
~/.nxc/nxc.conf
```

This file can control settings that affect future NetExec executions.

### 9.2 Enabling log_mode

NetExec supports persistent logging through the `log_mode` setting.

Configuration:

```ini
[logging]
log_mode = True
```

The precise configuration section should be checked against the installed version's configuration file.

When enabled, NetExec logs application output and commands automatically.

### 9.3 Default Log Location

Persistent logs are stored under:

```text
~/.nxc/logs/
```

A conceptual directory structure:

```text
~/.nxc/
│
├── nxc.conf
│
├── logs/
│   │
│   ├── 2026-12-02/
│   │   ├── log_2026-12-02-14-30-00.log
│   │   └── log_2026-12-02-15-10-00.log
│   │
│   └── 2026-12-03/
│       └── log_2026-12-03-09-15-00.log
│
└── workspaces/
```

The actual filenames and directories depend on when NetExec is executed.

### 9.4 Using Both Logging Methods

NetExec allows both methods to be used together:

- Persistent logging through `log_mode`.
- Per-command logging through `--log`.

This can be useful when maintaining a complete application log while also creating dedicated files for important commands.

---

## 10. Organizing Assessment Logs

A good logging strategy should make it easy to understand which operation produced each result.

Example:

```text
assessment/
│
├── logs/
│   ├── 01_connectivity.log
│   ├── 02_smb_enumeration.log
│   ├── 03_ldap_enumeration.log
│   ├── 04_winrm_results.log
│   └── 05_debug.log
│
├── reports/
│   ├── hosts.md
│   ├── credentials.md
│   └── findings.md
│
└── README.md
```

### 10.1 Recommended Naming Convention

Use filenames that identify:

- Assessment name.
- Protocol.
- Operation.
- Date, if useful.

Example:

```text
training_lab_smb_enumeration.log
training_lab_ldap_users.log
training_lab_winrm_connection.log
```

### 10.2 Keep Raw Output Separate from Reports

Raw logs preserve command output.

Reports should contain interpreted findings.

Do not treat raw output as a finished security report.

A good workflow is:

```text
NetExec Command
      |
      v
Raw Log File
      |
      v
Result Review
      |
      v
Verified Findings
      |
      v
Assessment Report
```

### 10.3 Preserve Evidence

When recording a finding, retain enough information to reproduce and verify it:

- Command executed.
- Target.
- Protocol.
- Date and time from an appropriate external record if required.
- Relevant output.
- Interpretation.
- Verification status.

Do not invent timestamps if the tool output does not provide them.

---

## 11. Troubleshooting Output Problems

### 11.1 Output Is Too Limited

Possible solution:

```bash
nxc smb <authorized_target> --verbose
```

If additional diagnostics are needed:

```bash
nxc smb <authorized_target> --debug
```

### 11.2 Output Is Too Large

Return to standard output or use a dedicated log file.

Avoid debug mode unless it is required.

### 11.3 Progress Indicators Interfere with Automation

Use:

```bash
nxc smb <authorized_target> --no-progress
```

### 11.4 Log File Is Not Created

Check:

1. The supplied path.
2. Whether the destination directory exists.
3. Whether the current user can write to the directory.
4. Whether the installed NetExec version accepts the selected option.
5. Whether the command actually executed.

Example:

```bash
mkdir -p ./logs
nxc smb <authorized_target> --log ./logs/smb_results.log
```

### 11.5 Persistent Logs Are Missing

Check the configuration:

```bash
cat ~/.nxc/nxc.conf
```

Verify that the logging configuration is enabled.

Also inspect:

```bash
ls -la ~/.nxc/logs/
```

---

## 12. Practical Workflow

This workflow demonstrates output control in an authorized laboratory.

### Step 1 — Run a Standard Command

```bash
nxc smb <authorized_target>
```

Observe the default output.

### Step 2 — Enable Verbose Mode

```bash
nxc smb <authorized_target> --verbose
```

Compare the additional information.

### Step 3 — Enable Debug Mode

```bash
nxc smb <authorized_target> --debug
```

Observe the diagnostic output.

### Step 4 — Disable Progress

```bash
nxc smb <authorized_target> --no-progress
```

Observe the difference in terminal behavior.

### Step 5 — Save a Command Log

```bash
mkdir -p ./logs
nxc smb <authorized_target> --log ./logs/smb_results.log
```

### Step 6 — Save Verbose Output

```bash
nxc smb <authorized_target> --verbose --log ./logs/smb_verbose.log
```

### Step 7 — Review the Files

```bash
ls -lh ./logs/
```

Inspect a log:

```bash
cat ./logs/smb_results.log
```

### Step 8 — Configure Persistent Logging

Review:

```bash
cat ~/.nxc/nxc.conf
```

If supported by the installed configuration, enable:

```ini
[logging]
log_mode = True
```

### Step 9 — Verify Persistent Logs

```bash
find ~/.nxc/logs/ -type f
```

### Step 10 — Document the Results

Keep raw logs separate from your interpreted findings.

---

## 13. Practical Exercises

### Exercise 1 — Read Standard Output

Run:

```bash
nxc smb <authorized_target>
```

Identify:

- Protocol.
- Target IP.
- Port.
- Hostname.
- Status indicator.
- Result message.

### Exercise 2 — Compare Verbosity Levels

Run:

```bash
nxc smb <authorized_target>
```

Then:

```bash
nxc smb <authorized_target> --verbose
```

Finally:

```bash
nxc smb <authorized_target> --debug
```

Answer:

1. Which command produces the least output?
2. Which command provides more operational information?
3. Which command is most useful for detailed troubleshooting?

### Exercise 3 — Disable Progress

Run:

```bash
nxc smb <authorized_target> --no-progress
```

Answer:

1. What changed?
2. Why might this option be useful in automation?

### Exercise 4 — Save Output

Execute:

```bash
mkdir -p ./logs
nxc smb <authorized_target> --log ./logs/lab_smb.log
```

Then inspect:

```bash
cat ./logs/lab_smb.log
```

Answer:

1. Where was the output saved?
2. What is the purpose of `--log`?
3. Does this enable persistent logging for every future command?

### Exercise 5 — Persistent Logging

Inspect:

```bash
cat ~/.nxc/nxc.conf
```

Find the `log_mode` setting.

Answer:

1. What does `log_mode` control?
2. Where are persistent logs stored?
3. How does persistent logging differ from `--log`?

### Exercise 6 — Build a Logging Structure

Create:

```text
assessment/
└── logs/
    ├── smb.log
    ├── ldap.log
    ├── winrm.log
    └── debug.log
```

Explain why separating logs by protocol makes assessment review easier.

---

## 14. Knowledge Check

**Question 1:** Which option enables verbose output?

A. `--debug`  
B. `--verbose`  
C. `--no-progress`  
D. `--log`

**Question 2:** Which option enables detailed diagnostic output?

A. `--debug`  
B. `--verbose`  
C. `--log`  
D. `--version`

**Question 3:** What does `--no-progress` do?

A. Disables authentication  
B. Disables the progress display  
C. Deletes logs  
D. Disables database storage  

**Question 4:** What does `--log` do?

A. Saves the current command's output to a file  
B. Creates a workspace  
C. Changes the target protocol  
D. Enables Kerberos authentication  

**Question 5:** Where is the default NetExec configuration file?

A. `/etc/nxc.conf`  
B. `~/.nxc/nxc.conf`  
C. `/tmp/nxc.conf`  
D. `/var/log/nxc.conf`

**Question 6:** Which setting enables persistent logging?

A. `debug_mode`  
B. `verbose_mode`  
C. `log_mode`  
D. `output_mode`

**Question 7:** Where are persistent logs stored by default?

A. `~/.nxc/logs/`  
B. `/tmp/logs/`  
C. `/etc/nxc/logs/`  
D. `~/Desktop/`

**Question 8:** What is the main difference between `--log` and `log_mode`?

A. They are identical  
B. `--log` is for an individual command; `log_mode` enables persistent logging  
C. `log_mode` disables output  
D. `--log` only works with SMB  

**Question 9:** Why should debug logs be protected?

A. They may contain sensitive operational information  
B. They automatically delete the database  
C. They disable the network interface  
D. They contain no useful information  

**Question 10:** Should raw command output be treated as a finished assessment report?

A. Yes  
B. No

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |

---

## 16. Key Takeaways

- NetExec output contains protocol, target, service, and result information.
- Status indicators help distinguish successful operations, failures, and informational messages.
- Standard output is suitable for routine operations.
- `--verbose` provides additional operational information.
- `--debug` provides detailed diagnostic information.
- `--no-progress` disables the progress display.
- `--log` saves output from an individual command.
- `log_mode` enables persistent logging through `nxc.conf`.
- Persistent logs are stored under `~/.nxc/logs/`.
- Raw logs and interpreted reports should be maintained separately.
- Logs may contain sensitive information and must be protected.

---

## 17. Next Lesson

**Lesson 37 — Threads and Connection Management**

In the next lesson, we will examine how NetExec manages concurrent operations and network connections.

Topics will include:

- Thread configuration.
- The `-t` and `--threads` options.
- Connection timeouts.
- Jitter.
- Concurrency considerations.
- Network reliability.
- Resource management.
- Responsible performance tuning.

---

## 18. References

1. NetExec Official Wiki — Logging  
   https://www.netexec.wiki/getting-started/log-your-results

2. NetExec Official Wiki — Logging Source  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/log-your-results.md

3. NetExec Official Source Code — Logger  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/logger.py

4. NetExec Official Source Code — CLI  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/cli.py

5. Kali Linux Tools — NetExec  
   https://www.kali.org/tools/netexec/

---

**NetExec Master Academy**  
**Part 04 — Advanced Usage**  
**Lesson 36 — Output Formatting**

*Read the output. Preserve the evidence. Report only verified findings.*