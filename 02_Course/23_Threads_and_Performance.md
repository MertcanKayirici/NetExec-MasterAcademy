# 23 - Threads and Performance

> **NetExec Master Academy — Course 23**

---

## 1. Introduction

NetExec can perform operations against multiple targets and process multiple authentication attempts.

When working with larger target lists, performance becomes an important consideration.

NetExec provides several options for controlling how operations are executed.

These options help users manage:

- Concurrent operations
- Connection timeouts
- Authentication delays
- Progress display
- Network resource consumption
- Assessment execution time

The main performance-related options include:

| Option | Purpose |
|---|---|
| `-t`, `--threads` | Set the number of concurrent threads |
| `--timeout` | Set the maximum timeout in seconds for each thread |
| `--jitter` | Introduce a random delay between authentication attempts |
| `--no-progress` | Disable the progress bar |

This lesson explains how these options work and how to configure them responsibly.

All examples are intended for authorized assessment environments.

---

## 2. Understanding Concurrent Execution

Concurrency allows multiple operations to make progress during the same period.

Instead of processing every target strictly one after another, NetExec can process multiple targets concurrently.

### 2.1 Sequential Execution

In sequential execution, operations are processed one at a time.

Simplified example:

```text
Target 1
   |
   v
Target 2
   |
   v
Target 3
   |
   v
Target 4
```

The next operation starts after the previous operation has progressed or completed.

This approach can be slower when many targets are involved.

### 2.2 Concurrent Execution

Concurrent execution allows multiple operations to run at the same time.

Simplified example:

```text
              NetExec
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Target 1  Target 2  Target 3
       |         |         |
       +---------+---------+
                 |
                 v
             Target 4
```

The number of concurrent operations is controlled by the thread configuration.

### 2.3 Why Concurrency Matters

Concurrency can improve performance when:

- Multiple targets must be assessed.
- Network connections have noticeable latency.
- Operations spend time waiting for responses.
- The environment can handle simultaneous connections.

However, increasing concurrency does not always improve performance.

It can also increase resource consumption and place additional load on target systems.

---

## 3. The Threads Option

NetExec uses the `-t` or `--threads` option to configure the number of concurrent threads.

### 3.1 General Command Structure

```bash
nxc <protocol> <targets> -t <thread_count>
```

### 3.2 Example

Use a small number of threads in an authorized lab:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> -t 5
```

This configures NetExec to use five concurrent threads.

### 3.3 Long Option Form

The same setting can be written using the long option:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --threads 5
```

Both forms configure the thread count.

### 3.4 Choosing a Thread Count

The appropriate value depends on the assessment environment.

| Environment | Consideration |
|---|---|
| Small laboratory | Use a low thread count |
| Single target | Additional concurrency may provide little benefit |
| Multiple authorized targets | Moderate concurrency may improve throughput |
| Limited network | Reduce concurrent operations |
| Sensitive production environment | Follow approved assessment limits |

Do not assume that the highest possible thread count is the best configuration.

### 3.5 Thread Count and Resource Usage

Increasing the number of threads can increase:

- Open network connections
- CPU usage
- Memory consumption
- Authentication requests
- Service workload

The actual impact depends on the protocol, target systems, network conditions, and operation being performed.

---

## 4. Understanding Timeouts

A timeout defines how long an operation can wait before it is treated as timed out.

Network operations may take longer when:

- A target is slow to respond.
- Network latency is high.
- A service is overloaded.
- A firewall or filtering device delays communication.
- A connection cannot be established.

NetExec provides the `--timeout` option to configure the maximum timeout in seconds for each thread.

### 4.1 General Command Structure

```bash
nxc <protocol> <authorized_target> --timeout <seconds>
```

### 4.2 Example

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --timeout 10
```

This configures a maximum timeout of ten seconds for each thread.

### 4.3 Short Timeouts

A shorter timeout can reduce waiting time when targets are unavailable.

However, it may also cause legitimate operations to fail when the network is slow.

### 4.4 Long Timeouts

A longer timeout provides more time for delayed responses.

However, it can increase the total execution time when many targets are unreachable or unresponsive.

### 4.5 Timeout Comparison

| Configuration | Potential Benefit | Potential Disadvantage |
|---|---|---|
| Short timeout | Less waiting for unresponsive operations | May interrupt slow connections |
| Moderate timeout | Balanced waiting time | May still be insufficient in difficult networks |
| Long timeout | More time for delayed responses | Can increase total assessment duration |

### 4.6 Timeout Is Not a Performance Guarantee

Changing the timeout does not make a service respond faster.

It only changes how long NetExec waits for an operation.

---

## 5. Understanding Jitter

Jitter introduces a random delay between authentication attempts.

NetExec provides the `--jitter` option for authentication throttling.

This can be useful when an authorized assessment requires controlled request timing.

### 5.1 General Command Structure

```bash
nxc <protocol> <authorized_target> --jitter <interval>
```

### 5.2 Fixed Delay

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --jitter 3
```

This configures a delay selected between zero and three seconds.

### 5.3 Random Interval

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --jitter 2-5
```

NetExec randomly selects a delay between two and five seconds.

### 5.4 Fixed Interval

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --jitter 4-4
```

Both interval boundaries are identical, resulting in a fixed four-second delay.

### 5.5 Jitter Behavior

| Configuration | Delay Behavior |
|---|---|
| `--jitter 3` | Random delay from zero to three seconds |
| `--jitter 2-5` | Random delay from two to five seconds |
| `--jitter 4-4` | Fixed four-second delay |

### 5.6 Important Limitation

Authentication throttling operates on a per-host basis.

When multiple targets are involved, the delay should not be interpreted as one global pause between every request across the entire assessment.

Jitter also does not guarantee that a system will avoid account lockouts or security alerts.

---

## 6. Progress Display

NetExec can display progress information during operations.

Progress indicators help users understand how an operation is progressing.

### 6.1 Default Progress Display

During operations involving multiple targets, NetExec may display a progress bar.

The exact appearance depends on the terminal and NetExec version.

### 6.2 Disabling Progress Display

Use the `--no-progress` option:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --no-progress
```

This disables the progress bar during the operation.

### 6.3 When to Use It

The option can be useful when:

- Running commands in automated scripts.
- Redirecting output to files.
- Working in terminals with limited display support.
- Collecting cleaner command output.
- Using logging workflows.

### 6.4 Progress Display and Performance

Disabling the progress bar changes terminal output behavior.

It does not directly increase the number of concurrent threads or change the network timeout.

---

## 7. Combining Performance Options

NetExec allows multiple global options to be used in the same command.

This makes it possible to configure concurrency, timeout, jitter, and progress display together.

### 7.1 General Command Structure

```bash
nxc <protocol> <authorized_target> \
    -t <thread_count> \
    --timeout <seconds> \
    --jitter <interval> \
    --no-progress
```

### 7.2 Example

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 5 \
    --timeout 10 \
    --jitter 2-4 \
    --no-progress
```

This configuration:

- Uses five concurrent threads.
- Sets a ten-second per-thread timeout.
- Introduces a random authentication delay between two and four seconds.
- Disables the progress bar.

### 7.3 Understanding the Configuration

| Option | Configured Value | Purpose |
|---|---:|---|
| `-t` | 5 | Concurrent threads |
| `--timeout` | 10 | Maximum timeout in seconds |
| `--jitter` | 2-4 | Random authentication delay |
| `--no-progress` | Enabled | Disable progress display |

The values above are examples for a controlled laboratory environment, not universal recommendations.

---

## 8. Performance Considerations

Performance depends on several factors.

Increasing the thread count alone does not guarantee faster execution.

### 8.1 Network Latency

Network latency affects how long operations take to receive responses.

A distant or congested network may produce slower results.

### 8.2 Target Capacity

Target systems have limited resources.

A large number of simultaneous connections can affect service responsiveness.

### 8.3 Protocol Behavior

Different protocols have different connection and authentication mechanisms.

For example:

- SMB operations may involve several network exchanges.
- LDAP queries depend on directory response times.
- SSH requires successful connection establishment and authentication.
- WinRM operations depend on remote management service availability.
- MSSQL operations depend on SQL Server responsiveness.

Therefore, the same thread and timeout configuration may produce different results across protocols.

### 8.4 Authentication Policies

Authentication policies can restrict repeated login attempts.

Possible controls include:

- Account lockout thresholds
- Authentication rate limits
- Network access restrictions
- Monitoring and alerting
- Conditional access requirements

Performance configuration must respect these controls.

### 8.5 Local System Resources

The system running NetExec also affects performance.

Important resources include:

- CPU
- RAM
- Network bandwidth
- Open file descriptors
- Operating system connection limits

Monitor the local system when running larger authorized assessments.

---

## 9. Responsible Performance Configuration

The goal of performance tuning is not simply to maximize request volume.

It is to complete authorized assessment operations reliably while respecting network and service limitations.

### 9.1 Start with Conservative Values

Begin with a low thread count and observe the results.

Increase concurrency only when the environment and assessment authorization permit it.

### 9.2 Avoid Unnecessary Authentication Requests

Repeated authentication attempts can trigger account lockout policies and security monitoring.

Use approved credentials and follow the agreed testing procedure.

### 9.3 Respect Assessment Windows

Some environments allow testing only during specific periods.

Performance configuration should follow the approved schedule.

### 9.4 Monitor Target Responses

Watch for:

- Connection failures
- Increased response times
- Service instability
- Authentication errors
- Network interruptions

Reduce the workload when the environment shows signs of stress.

### 9.5 Keep a Record of Configuration

Record the selected values for:

- Thread count
- Timeout
- Jitter
- Protocol
- Target scope
- Assessment date

This helps make the assessment reproducible.

---

## 10. Performance Troubleshooting

| Problem | Possible Explanation |
|---|---|
| Operations are slow | Network latency or low concurrency |
| Connections frequently fail | Timeout too short or service unavailable |
| Target becomes unresponsive | Excessive concurrent workload |
| Authentication takes too long | Jitter or authentication response delays |
| Progress bar causes display issues | Terminal compatibility |
| Results are inconsistent | Network conditions or target service behavior |
| Local system resource usage is high | Too many concurrent operations |

### 10.1 Slow Operations

Check the network connection and target response time.

Review the thread configuration and determine whether a moderate increase is appropriate.

### 10.2 Frequent Timeouts

Inspect the target service and network path.

If the environment is known to be slow, consider increasing `--timeout`.

Do not assume every timeout is caused by an insufficient timeout value.

### 10.3 Excessive Resource Usage

Reduce the number of concurrent threads.

Monitor CPU, memory, and network usage.

### 10.4 Authentication Delays

Review the configured jitter interval.

Remember that jitter intentionally introduces delays between authentication attempts.

### 10.5 Progress Display Problems

Use:

```bash
--no-progress
```

when the progress display interferes with terminal output or automated logging.

---

## 11. Practical Performance Workflow

A repeatable workflow helps users select appropriate settings.

### 11.1 Initial Assessment

Begin with a conservative configuration:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2
```

Observe the response time and connection stability.

### 11.2 Adjust Timeout

If the environment has slow responses, configure an appropriate timeout:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2 \
    --timeout 15
```

### 11.3 Configure Authentication Delay

When controlled authentication pacing is required:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2 \
    --jitter 2-4
```

### 11.4 Disable Progress Display

For cleaner output:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2 \
    --timeout 15 \
    --jitter 2-4 \
    --no-progress
```

### 11.5 Review the Results

After the operation, evaluate:

1. Execution time.
2. Successful connections.
3. Failed connections.
4. Timeout messages.
5. Target responsiveness.
6. Local resource consumption.

Adjust the configuration only when the results justify a change.

### 11.6 Complete Workflow

```text
+----------------------+
| Define Authorized    |
| Target Scope         |
+----------------------+
           |
           v
+----------------------+
| Start with Low       |
| Thread Count         |
+----------------------+
           |
           v
+----------------------+
| Observe Connections  |
| and Response Times   |
+----------------------+
           |
           v
+----------------------+
| Adjust Timeout       |
| if Necessary         |
+----------------------+
           |
           v
+----------------------+
| Configure Jitter     |
| if Required          |
+----------------------+
           |
           v
+----------------------+
| Review Performance   |
| and Target Stability |
+----------------------+
           |
           v
+----------------------+
| Document Settings    |
+----------------------+
```

---

## 12. Best Practices

Performance configuration should be deliberate and repeatable.

### 12.1 Use Appropriate Thread Counts

Do not increase concurrency without considering target capacity and assessment scope.

### 12.2 Configure Timeouts Carefully

Choose a timeout that accounts for expected network conditions.

Avoid setting extremely short values that produce unreliable results.

### 12.3 Use Jitter When Required

Use jitter to introduce controlled delays between authentication attempts.

Do not treat it as a guarantee against detection or account lockout.

### 12.4 Monitor Resource Consumption

Monitor both the local system and the target environment.

### 12.5 Use Progress Options Appropriately

Disable progress output when it improves logging or terminal compatibility.

### 12.6 Keep Testing Within Scope

Only assess systems included in the approved scope.

### 12.7 Verify the Installed Version

NetExec options and defaults can change between releases.

Check the installed command help:

```bash
nxc --help
```

For protocol-specific options:

```bash
nxc smb --help
```

---

## 13. Common Errors and Troubleshooting

### 13.1 Invalid Thread Value

If the thread configuration is rejected, verify that the supplied value is a valid integer.

Example:

```bash
nxc smb <authorized_target> -t 5
```

### 13.2 Invalid Timeout Value

The timeout value must be a valid numeric value supported by the installed version.

Example:

```bash
nxc smb <authorized_target> --timeout 10
```

### 13.3 Invalid Jitter Interval

Check the interval format.

Valid documented examples include:

```bash
--jitter 3
--jitter 2-5
--jitter 4-4
```

### 13.4 Unexpectedly Slow Execution

Review:

- Thread count
- Timeout configuration
- Jitter configuration
- Network latency
- Target service availability

### 13.5 Option Not Recognized

Check the installed NetExec version and global help output.

```bash
nxc --version
nxc --help
```

Do not assume that an option documented for another version is available in the installed release.

---

## 14. Practical Exercises

Complete the following exercises in an authorized lab.

### Exercise 1 — Display Global Options

Run:

```bash
nxc --help
```

Identify the thread, timeout, jitter, and progress options.

### Exercise 2 — Configure Threads

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2
```

Record the execution result.

### Exercise 3 — Use the Long Thread Option

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --threads 2
```

Explain why this is equivalent to Exercise 2.

### Exercise 4 — Configure a Timeout

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --timeout 10
```

Explain what the timeout controls.

### Exercise 5 — Configure Jitter

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --jitter 2-4
```

Explain how the delay is selected.

### Exercise 6 — Compare Jitter Intervals

Compare:

```bash
--jitter 3
```

```bash
--jitter 2-5
```

```bash
--jitter 4-4
```

Describe the difference between the three configurations.

### Exercise 7 — Disable Progress Display

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    --no-progress
```

Observe the terminal output.

### Exercise 8 — Combine Performance Options

Run:

```bash
nxc smb <authorized_target> \
    -u <lab_username> \
    -p <lab_password> \
    -t 2 \
    --timeout 10 \
    --jitter 2-4 \
    --no-progress
```

Explain the purpose of each option.

### Exercise 9 — Analyze Resource Consumption

Observe CPU, memory, and network usage during an authorized laboratory operation.

Explain how increasing concurrency may affect these resources.

### Exercise 10 — Document a Configuration

Prepare a short configuration record containing:

- Protocol
- Authorized target
- Thread count
- Timeout
- Jitter interval
- Progress setting
- Execution result

Explain why documenting these values improves reproducibility.

---

## 15. Knowledge Check

**1. Which option controls the number of concurrent threads?**

A) `--timeout`  
B) `-t`  
C) `--jitter`  
D) `--no-progress`

**2. What does `--timeout` configure?**

A) Maximum timeout in seconds for each thread  
B) Number of authentication attempts  
C) Network port  
D) Progress bar refresh interval  

**3. What is the purpose of `--jitter`?**

A) Increase CPU usage  
B) Introduce a random delay between authentication attempts  
C) Disable authentication  
D) Change the target protocol  

**4. What does `--jitter 4-4` configure?**

A) A random delay between zero and four seconds  
B) A fixed four-second delay  
C) Four concurrent threads  
D) A four-second connection timeout  

**5. Which option disables the progress bar?**

A) `--no-progress`  
B) `--no-output`  
C) `--quiet`  
D) `--disable-log`

**6. Does increasing the thread count always improve performance?**

A) Yes  
B) No  

**7. What can happen when too many concurrent operations are used?**

A) Resource consumption can increase  
B) All network latency disappears  
C) Authentication becomes unnecessary  
D) Targets automatically increase their capacity  

**8. Does increasing the timeout make a target respond faster?**

A) Yes  
B) No  

**9. What is an important limitation of jitter?**

A) It guarantees that authentication will not be detected  
B) It guarantees that accounts cannot be locked  
C) Authentication throttling operates on a per-host basis  
D) It disables authentication logging  

**10. What is the primary goal of responsible performance tuning?**

A) Maximize request volume regardless of impact  
B) Complete authorized operations reliably while respecting system limitations  
C) Disable security monitoring  
D) Avoid documenting configuration settings  

---

## 16. Key Takeaways

In this lesson, you learned:

- What concurrent execution means.
- How NetExec manages concurrent threads.
- How to configure threads using `-t` and `--threads`.
- How the `--timeout` option works.
- How jitter controls authentication request timing.
- How to configure fixed and random jitter intervals.
- How to disable progress display.
- How to combine performance options.
- How network latency and target capacity affect performance.
- How authentication policies influence assessment operations.
- How to troubleshoot performance problems.
- How to configure NetExec responsibly.

Performance tuning is not simply about increasing concurrency. A reliable assessment requires appropriate thread counts, realistic timeouts, controlled authentication pacing, and continuous observation of the environment.

---

## 17. Next Lesson

In the next lesson, we will study **Logging and Troubleshooting**.

Topics will include:

- NetExec logging behavior
- Debugging connection problems
- Authentication troubleshooting
- Protocol-specific errors
- Database-related issues
- Configuration problems
- Interpreting debug output
- Systematic troubleshooting workflows
- Evidence collection during troubleshooting

---

## 18. References

- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — Logging](https://www.netexec.wiki/getting-started/log-your-results)
- [Kali Linux — NetExec Package and Command Options](https://www.kali.org/tools/netexec/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>