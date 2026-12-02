# Lesson 41 — Target Discovery

**Part:** 05 — Practical Labs  
**Level:** Beginner to Intermediate  
**Tool:** NetExec (NXC)  
**Focus:** Target Specification, IP Addresses, CIDR, IP Ranges, Target Files

---

## 1. Overview

Before performing an assessment, we need to identify which systems are included in the authorized scope.

NetExec supports several target formats, allowing operators to work with individual machines, multiple addresses, network ranges, hostnames, and files containing target lists.

In this lesson, we will examine:

1. Single IP address targeting.
2. Multiple IP addresses.
3. IP ranges.
4. CIDR notation.
5. Hostname and FQDN targeting.
6. Target files.
7. Combining different target formats.
8. Validating and organizing target lists.

The objective is to understand how to define targets accurately and avoid accidentally including systems outside the authorized assessment scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Identify individual targets.
- Specify multiple IP addresses.
- Understand CIDR notation.
- Specify IP ranges.
- Use hostnames and fully qualified domain names.
- Create and use target files.
- Combine different target formats.
- Validate a target list before execution.
- Select an appropriate target format for a laboratory exercise.

---

## 3. Understanding Target Specification

NetExec follows this general command structure:

```bash
nxc <protocol> <target(s)> [options]
```

The target parameter determines which systems NetExec will attempt to contact.

NetExec supports the following target formats:

| Target Format | Example |
|---|---|
| Single IP | `192.168.56.20` |
| Multiple IPs | `192.168.56.20 192.168.56.30` |
| IP range | `192.168.56.20-30` |
| CIDR | `192.168.56.0/24` |
| Hostname | `WINLAB01` |
| FQDN | `winlab01.lab.example` |
| Target file | `targets.txt` |

These formats can be used with supported NetExec protocols.

---

## 4. Single IP Address

The simplest target format is an individual IP address.

### Example

```bash
nxc smb 192.168.56.20
```

This command attempts an SMB connection to the specified target.

### Explanation

- `nxc`: Starts NetExec.
- `smb`: Selects the SMB protocol.
- `192.168.56.20`: Identifies the target.

### Practical exercise

Find the IP address of your Windows laboratory machine.

Then execute:

```bash
nxc smb <authorized_target>
```

Record:

- Target IP.
- Hostname.
- Domain or workgroup, if available.
- Operating system information, if available.
- Connection result.

### When should you use a single IP?

Use an individual IP when:

- Testing a specific machine.
- Troubleshooting a connection.
- Validating a known server.
- Performing a focused laboratory exercise.

---

## 5. Multiple IP Addresses

NetExec also supports multiple individual targets in one command.

### Example

```bash
nxc smb 192.168.56.20 192.168.56.30
```

This command specifies two targets.

### Explanation

Both addresses are supplied as positional targets.

NetExec attempts the selected protocol against each target.

### Practical example

Suppose your laboratory contains:

| Machine | IP |
|---|---|
| Windows Server | 192.168.56.20 |
| Windows Client | 192.168.56.30 |

You can specify both:

```bash
nxc smb 192.168.56.20 192.168.56.30
```

### Important consideration

Do not assume that every target will respond.

Each system can have different:

- Operating systems.
- Firewall rules.
- Service availability.
- SMB configurations.
- Authentication requirements.

Review the result for each target separately.

---

## 6. IP Ranges

NetExec supports IP range notation.

This allows you to define a sequence of addresses within an authorized range.

### Example

```bash
nxc smb 192.168.56.20-30
```

This represents the address sequence:

```text
192.168.56.20
192.168.56.21
192.168.56.22
192.168.56.23
192.168.56.24
192.168.56.25
192.168.56.26
192.168.56.27
192.168.56.28
192.168.56.29
192.168.56.30
```

### Understanding the notation

The final octet identifies the beginning and end of the range.

In this example:

- Starting address: `192.168.56.20`
- Ending address: `192.168.56.30`

### Multiple ranges

NetExec can also accept multiple ranges.

Example:

```bash
nxc smb 192.168.56.20-30 192.168.57.10-15
```

Only use this format when both ranges are explicitly included in your authorized scope.

### When should you use IP ranges?

IP ranges are useful when:

- A laboratory has several known machines.
- An assessment scope explicitly defines a contiguous address range.
- You need to inventory a group of authorized systems.

Do not use an entire network range merely because NetExec supports it.

---

## 7. CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

It represents an IP network using an address and prefix length.

Example:

```text
192.168.56.0/24
```

The `/24` prefix indicates that the first 24 bits identify the network portion.

### 7.1 Understanding a /24 network

For:

```text
192.168.56.0/24
```

The network information is:

| Property | Value |
|---|---|
| Network address | 192.168.56.0 |
| Prefix length | /24 |
| Subnet mask | 255.255.255.0 |
| Address count | 256 |
| Traditional usable host addresses | 254 |
| Broadcast address | 192.168.56.255 |

The usable host range is:

```text
192.168.56.1 - 192.168.56.254
```

### 7.2 Using CIDR with NetExec

Example:

```bash
nxc smb 192.168.56.0/24
```

This specifies the entire subnet as the target scope.

NetExec processes the target addresses according to its target handling and protocol behavior.

### 7.3 Other CIDR examples

| Network | Address Count |
|---|---:|
| `192.168.56.0/24` | 256 |
| `192.168.56.0/25` | 128 |
| `192.168.56.0/26` | 64 |
| `192.168.56.0/27` | 32 |
| `192.168.56.0/28` | 16 |

The number of addresses represented by a prefix is:

\[
2^{(32-\text{prefix length})}
\]

For example, a `/24` network contains:

\[
2^{(32-24)}=256
\]

### 7.4 Why CIDR matters

CIDR allows administrators and security professionals to describe network boundaries precisely.

It also helps prevent mistakes when defining an assessment scope.

Before using a CIDR target:

1. Confirm the network address.
2. Confirm the prefix length.
3. Calculate the address range.
4. Compare it with the authorized scope.
5. Confirm that excluded addresses are not accidentally included.

---

## 8. Hostname and FQDN Targeting

NetExec can also accept hostnames.

### Hostname example

```bash
nxc smb WINLAB01
```

### FQDN example

```bash
nxc smb winlab01.lab.example
```

An FQDN is a Fully Qualified Domain Name.

It identifies a host within its DNS domain.

### 8.1 Why use hostnames?

Hostnames are useful because:

- They are easier to recognize than IP addresses.
- They describe the system's identity.
- They are commonly used in Active Directory environments.
- They can remain stable when an IP address changes.

### 8.2 Verify hostname resolution

Before using a hostname, check whether Linux can resolve it.

```bash
getent hosts <authorized_hostname>
```

You can also use:

```bash
nslookup <authorized_hostname>
```

### 8.3 Inspect the local hosts file

Linux can use `/etc/hosts` for local hostname resolution.

Inspect it:

```bash
cat /etc/hosts
```

An illustrative entry:

```text
192.168.56.20 winlab01.lab.example winlab01
```

Only add entries corresponding to your actual laboratory configuration.

### 8.4 Practical exercise

Use both the target IP and its hostname.

```bash
nxc smb <authorized_target>
```

```bash
nxc smb <authorized_hostname>
```

Compare the returned information.

---

## 9. Target Files

When working with multiple systems, maintaining a target file is often more convenient than repeatedly typing IP addresses.

A target file contains one target per line.

### 9.1 Create a target file

Create:

```text
targets.txt
```

Example contents:

```text
192.168.56.20
192.168.56.30
winlab01.lab.example
```

These entries are illustrative. Use only authorized laboratory targets.

### 9.2 Create the file from Linux

```bash
nano targets.txt
```

Enter the targets and save the file.

Alternatively:

```bash
cat > targets.txt << 'EOF'
192.168.56.20
192.168.56.30
winlab01.lab.example
EOF
```

### 9.3 Execute NetExec against the file

```bash
nxc smb targets.txt
```

NetExec reads the target list and attempts the selected protocol against the listed systems.

### 9.4 Verify file contents

Before execution:

```bash
cat targets.txt
```

Count the lines:

```bash
wc -l targets.txt
```

Check for duplicate lines:

```bash
sort targets.txt | uniq -d
```

### 9.5 Remove blank lines and surrounding whitespace

For a simple Linux target file, you can create a cleaned copy:

```bash
sed '/^[[:space:]]*$/d; s/^[[:space:]]*//; s/[[:space:]]*$//' targets.txt > targets_clean.txt
```

Review the resulting file:

```bash
cat targets_clean.txt
```

This basic cleanup removes blank lines and surrounding whitespace. It does not validate whether each target is authorized or reachable.

### 9.6 Why target files are useful

Target files provide:

- Reusable target lists.
- Easier assessment documentation.
- Consistent input between exercises.
- Better organization.
- Simpler review of the authorized scope.

---

## 10. Combining Target Formats

NetExec's target handling supports combinations of different target formats.

For example, an authorized assessment might include:

- One individual IP.
- One hostname.
- One IP range.

Illustrative command:

```bash
nxc smb 192.168.56.20 WINLAB01 192.168.56.30-32
```

Another example using a target file:

```bash
nxc smb targets.txt
```

The important point is that target selection should remain explicit and controlled.

Avoid combining unrelated target lists without reviewing their contents.

---

## 11. Target Validation Before Execution

A target list should be reviewed before running NetExec.

A simple validation process:

```text
           Target List
                |
                v
        Inspect File Contents
                |
                v
        Check IP / Hostname
                |
                v
        Calculate CIDR Scope
                |
                v
        Remove Duplicates
                |
                v
        Compare With Approval
                |
                v
        Execute Authorized Test
                |
                v
        Review Results
```

### 11.1 Questions to ask

Before executing a target list, confirm:

- Are all IP addresses within the approved range?
- Are all hostnames included in the assessment?
- Are there any duplicate entries?
- Does the CIDR prefix include unintended systems?
- Are excluded systems absent?
- Is the selected protocol permitted?
- Is the assessment time window active?

### 11.2 Target inventory table

Maintain a record:

| Target | Address | Type | In Scope |
|---|---|---|---|
| WINLAB01 | 192.168.56.20 | Windows Server | Yes |
| WINCLIENT01 | 192.168.56.30 | Windows Client | Yes |
| LINUXLAB01 | 192.168.56.40 | Linux Server | Yes |

This makes the target list easier to understand and audit.

---

## 12. Practical Laboratory — Building a Target Inventory

We will now create a target inventory for the academy.

### Scenario

Your laboratory contains:

| Machine | IP Address |
|---|---|
| Linux Operator | 192.168.56.10 |
| Windows Server | 192.168.56.20 |
| Windows Client | 192.168.56.30 |
| Linux Server | 192.168.56.40 |

The Linux Operator is the machine running NetExec.

The remaining machines are potential assessment targets.

### Task 1 — Create the target file

Create:

```text
academy_targets.txt
```

Add:

```text
192.168.56.20
192.168.56.30
192.168.56.40
```

### Task 2 — Review the file

```bash
cat academy_targets.txt
```

### Task 3 — Count the targets

```bash
wc -l academy_targets.txt
```

### Task 4 — Review duplicate entries

```bash
sort academy_targets.txt | uniq -d
```

### Task 5 — Execute a controlled SMB inventory

```bash
nxc smb academy_targets.txt
```

This is a basic service inventory against the three explicitly authorized laboratory targets.

### Task 6 — Save the result

```bash
nxc smb academy_targets.txt --log academy_target_inventory.log
```

### Task 7 — Review the output

Identify which systems:

- Respond to SMB.
- Provide hostname information.
- Provide operating system information.
- Return connection errors.

Remember that the Linux Server may not provide SMB at all. That is not necessarily an error in your target file.

---

## 13. Common Target Specification Problems

### Problem 1 — Incorrect IP address

Example:

```text
192.168.56.200
```

The address may not belong to your laboratory.

**Solution:** Verify the target IP on the destination machine.

### Problem 2 — Incorrect CIDR prefix

Example:

```text
192.168.56.0/16
```

This represents a much larger address space than:

```text
192.168.56.0/24
```

**Solution:** Calculate the intended network range before execution.

### Problem 3 — Hostname cannot be resolved

Possible causes:

- Missing DNS record.
- Incorrect hostname.
- Incorrect DNS server.
- Missing `/etc/hosts` entry.

**Solution:** Use `getent hosts` and verify DNS configuration.

### Problem 4 — Target file not found

Example:

```text
targets.txt: No such file or directory
```

Check:

```bash
pwd
ls -la
```

Use the correct path:

```bash
nxc smb /path/to/targets.txt
```

### Problem 5 — Duplicate targets

A target may appear multiple times in the file.

Check:

```bash
sort targets.txt | uniq -d
```

### Problem 6 — Target outside the authorized scope

This is an assessment planning failure.

**Solution:** Stop and correct the target list before continuing.

Do not rely on NetExec to determine which systems you are authorized to assess.

---

## 14. Practical Exercises

### Exercise 1 — Single Target

Use one authorized IP address.

```bash
nxc smb <authorized_target>
```

Record the result.

### Exercise 2 — Multiple Targets

Use two authorized laboratory addresses.

```bash
nxc smb <authorized_target_1> <authorized_target_2>
```

Compare the results.

### Exercise 3 — IP Range

Use a small, explicitly authorized laboratory range.

```bash
nxc smb <authorized_range>
```

Explain the beginning and ending addresses.

### Exercise 4 — CIDR

Use a laboratory subnet that has been approved for testing.

```bash
nxc smb <authorized_target_range>
```

Calculate its address count and usable host range.

### Exercise 5 — Hostname

Use an authorized hostname.

```bash
nxc smb <authorized_hostname>
```

Verify DNS resolution before execution.

### Exercise 6 — Target File

Create a target file containing three authorized machines.

Execute:

```bash
nxc smb targets.txt
```

Record the result of each target.

### Exercise 7 — Scope Review

Create a table showing:

- Target.
- IP address.
- Hostname.
- Protocol.
- Authorization status.
- Connection result.

Explain why target validation is important.

---

## 15. Knowledge Check

**Question 1:** Which target format represents one individual machine?

A. `192.168.56.20`  
B. `192.168.56.0/24`  
C. `targets.txt`  
D. All of the above

**Question 2:** What does `/24` represent in CIDR notation?

A. 24 hosts.  
B. A network prefix length of 24 bits.  
C. Port 24.  
D. 24 protocols.

**Question 3:** How many total addresses are represented by an IPv4 `/24` network?

A. 24  
B. 64  
C. 128  
D. 256

**Question 4:** What is the purpose of a target file?

A. Store passwords.  
B. Store a list of target systems.  
C. Configure SMB.  
D. Change the target operating system.

**Question 5:** Which command displays the contents of a target file?

A. `cat targets.txt`  
B. `nxc targets.txt`  
C. `ip targets.txt`  
D. `show nxc`

**Question 6:** Can NetExec use hostnames as targets?

A. Yes.  
B. No.

**Question 7:** What should happen before executing a large target range?

A. Increase all thread settings.  
B. Validate the target range against the authorized scope.  
C. Disable logging.  
D. Remove all hostnames.

---

## 16. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | D |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |

---

## 17. Key Takeaways

- NetExec supports individual IPs, multiple IPs, ranges, CIDR, hostnames, and target files.
- The general command structure remains `nxc <protocol> <target(s)> [options]`.
- CIDR notation describes network boundaries.
- Target files make repeated assessments easier to manage.
- Hostname targeting depends on correct name resolution.
- Multiple target formats can be combined.
- Target lists should be checked for duplicates and incorrect entries.
- A supported target format does not automatically mean that the target is authorized.
- Scope validation must happen before execution.

---

## 18. Next Lesson

**Lesson 42 — SMB Authentication Lab**

In the next lesson, we will move from target identification to authentication.

We will study:

- SMB authentication requirements.
- Username and password parameters.
- Domain authentication context.
- Authentication result interpretation.
- Successful and unsuccessful login attempts.
- Authentication evidence.
- Common authentication errors.

---

## 19. References

1. NetExec Official Documentation — Target Formats: https://www.netexec.wiki/getting-started/target-formats
2. NetExec Wiki — Target Formats (GitHub source): https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/target-formats.md
3. NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
4. RFC 4632 — Classless Inter-domain Routing (CIDR): https://www.rfc-editor.org/rfc/rfc4632
5. RFC 1918 — Address Allocation for Private Internets: https://www.rfc-editor.org/rfc/rfc1918

---

**NetExec Master Academy**  
**Part 05 — Practical Labs**  
**Lesson 41 — Target Discovery**

*Define the scope. Validate the targets. Then execute.*