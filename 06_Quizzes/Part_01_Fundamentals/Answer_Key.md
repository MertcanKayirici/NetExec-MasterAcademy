# Answer Key — Quiz 01: Fundamentals

## NetExec Master Academy

**Part:** 01 — Fundamentals  
**Related Quiz:** `Quiz_01.md`  
**Question Count:** 30  
**Passing Score:** 70%

---

## 1. Answer Summary

| Question | Correct Answer | Topic |
|---:|:---:|---|
| 01 | B | NetExec Fundamentals |
| 02 | A | Help |
| 03 | B | Version |
| 04 | B | Protocol Selection |
| 05 | A | Command Structure |
| 06 | B | Installation |
| 07 | A | Virtual Environment |
| 08 | B | Environment Activation |
| 09 | B | Installation Verification |
| 10 | B | Version Differences |
| 11 | A | Individual Target |
| 12 | A | CIDR Notation |
| 13 | B | Target Files |
| 14 | A | Scope Validation |
| 15 | A | Hostname Resolution |
| 16 | A | Authentication Parameters |
| 17 | B | Domain Parameter |
| 18 | B | Credential Security |
| 19 | A | Local Authentication |
| 20 | A | Authentication Safety |
| 21 | A | SMB Connection |
| 22 | B | Connection Interpretation |
| 23 | A | Authentication vs. Authorization |
| 24 | B | Troubleshooting |
| 25 | A | Output Interpretation |
| 26 | A | Target Selection |
| 27 | B | Version Compatibility |
| 28 | A | Permission Analysis |
| 29 | A | Assessment Reporting |
| 30 | B | Responsible Usage |

---

## 2. Detailed Explanations

### Question 1 — B

**NetExec is designed for assessing network services and environments.**

It provides protocol-specific functionality for network assessment, enumeration, and related security testing activities.

### Question 2 — A

```bash
nxc --help
```

The general help command displays available command-line usage information.

Protocol-specific help can provide additional details:

```bash
nxc smb --help
nxc ldap --help
```

### Question 3 — B

```bash
nxc --version
```

This command displays the installed NetExec version.

Knowing the installed version is important because functionality and command-line options may change between releases.

### Question 4 — B

The protocol argument determines which service or protocol NetExec should interact with.

Examples include:

```bash
nxc smb <authorized_target>
nxc ldap <authorized_target>
nxc ssh <authorized_target>
```

### Question 5 — A

The general command structure is:

```bash
nxc <protocol> <target> [options]
```

The protocol, target, and optional arguments determine the operation being performed.

---

### Question 6 — B

A Python virtual environment isolates project dependencies.

This reduces the possibility of dependency conflicts between NetExec and other Python applications.

### Question 7 — A

```bash
python -m venv .venv
```

This creates a virtual environment named `.venv` in the current directory.

### Question 8 — B

Activating the environment makes its Python interpreter and installed packages available in the current shell session.

Activation commands depend on the operating system and shell.

### Question 9 — B

After installation, verify the version and inspect the available commands.

```bash
nxc --version
nxc --help
```

This confirms that the executable is accessible and provides information about the installed release.

### Question 10 — B

Different NetExec releases may introduce, modify, or remove functionality.

Documentation from another release may therefore contain options that are unavailable in the installed version.

---

### Question 11 — A

`<authorized_target>` represents an individual target.

It is a placeholder and must be replaced with an approved IP address or hostname.

### Question 12 — A

```text
192.168.1.0/24
```

CIDR notation describes an IP network and its prefix length.

The `/24` prefix represents a network with 24 network bits.

### Question 13 — B

A target file provides an organized way to supply multiple targets.

It can simplify repeatable assessment workflows and help maintain a clearly defined inventory.

### Question 14 — A

Target scope must be verified before execution.

A technically reachable system is not automatically an authorized assessment target.

### Question 15 — A

Hostname-based connections depend on successful name resolution.

DNS configuration, local name resolution, and network connectivity can all affect the result.

---

### Question 16 — A

The common username and password parameters are:

```bash
-u <lab_username>
-p '<lab_password>'
```

The exact authentication behavior may depend on the selected protocol.

### Question 17 — B

The `-d` option commonly specifies domain information for authentication.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -d <lab_domain>
```

### Question 18 — B

Hardcoded credentials can be exposed through source code, Git history, logs, or accidental file sharing.

Use an appropriate secret-management mechanism and avoid committing sensitive values.

### Question 19 — A

Local authentication is used when authentication should be performed against an account local to the target rather than through domain authentication.

Its availability and exact behavior depend on the protocol.

### Question 20 — A

Approved test accounts and defined authentication policies reduce the risk of account lockouts and unintended access attempts.

Uncontrolled authentication attempts are not an appropriate testing strategy.

---

### Question 21 — A

```bash
nxc smb <authorized_target>
```

This command attempts an SMB interaction with the specified target without explicitly supplying credentials.

The resulting information depends on service availability, configuration, and the installed NetExec version.

### Question 22 — B

A successful connection indicates that the specified service was reachable and responded sufficiently for the connection attempt.

It does not prove that every service is accessible or that the target is secure.

### Question 23 — A

Authentication and authorization are different concepts.

- **Authentication:** Establishes the identity of an account.
- **Authorization:** Determines which operations that identity is permitted to perform.

A successfully authenticated account may still have limited permissions.

### Question 24 — B

Troubleshooting should begin with the available evidence.

Check:

1. Command syntax.
2. Installed NetExec version.
3. Protocol-specific help.
4. Network connectivity.
5. Target service availability.
6. Error output.

Avoid repeating failed operations without understanding the cause.

### Question 25 — A

Command output must be interpreted to understand what was actually observed.

A command completing successfully does not automatically establish a security finding.

---

### Question 26 — A

An explicitly authorized individual target is the appropriate choice.

Assessment scope must be respected even when additional systems are reachable.

### Question 27 — B

Inspect the installed version's protocol-specific help.

```bash
nxc smb --help
```

This helps identify whether an option has changed, been removed, or is unavailable in the installed release.

### Question 28 — A

Successful authentication does not necessarily provide administrative privileges.

The account may have authenticated correctly but lack permission for the requested operation.

### Question 29 — A

A useful assessment report should include:

- Scope.
- Tool version.
- Commands and methodology.
- Observations.
- Evidence.
- Errors and limitations.

Only documenting successful operations can create a misleading picture of assessment coverage.

### Question 30 — B

Responsible usage requires authorization, scope control, an understanding of operational impact, and accurate reporting.

NetExec should be used as an assessment tool within clearly defined boundaries.

---

## 3. Scoring Guide

| Score | Correct Answers | Result |
|---|---:|---|
| 90–100% | 27–30 | Excellent |
| 80–89% | 24–26 | Very Good |
| 70–79% | 21–23 | Passed |
| 60–69% | 18–20 | Needs Improvement |
| Below 60% | 0–17 | Review Required |

**Passing requirement:** At least 21 correct answers out of 30.

---

## 4. Recommended Review by Topic

| Topic | Related Questions | Recommended Review |
|---|---|---|
| NetExec Fundamentals | 1–5 | Command structure and basic usage |
| Installation | 6–10 | Environment preparation and version verification |
| Target Specification | 11–15 | IP addresses, CIDR, target files, and scope |
| Authentication | 16–20 | Credentials, domains, and authentication safety |
| Command Interpretation | 21–25 | Connection results and troubleshooting |
| Practical Scenarios | 26–30 | Scope control, permissions, and reporting |

---

## 5. Student Result Record

```text
NetExec Master Academy
Quiz 01 — Fundamentals

Student:
Date:

Total Questions: 30
Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Instructor Notes:
```

---

## 6. Completion Criteria

The student successfully completes Quiz 01 when:

- At least 70% of questions are answered correctly.
- Basic NetExec command structure is understood.
- Installation and version verification concepts are understood.
- Target specification and authorization boundaries are understood.
- Authentication and authorization are clearly distinguished.
- Basic command output can be interpreted correctly.

**End of Answer Key — Quiz 01: Fundamentals**