# Lesson 31 — Session Enumeration

## 1. Overview

Session enumeration is the process of identifying users who are logged on to a Windows computer and examining the interactive sessions currently present on that system.

In Windows environments, several different types of information can indicate that a user has interacted with a machine.

For example:

- A user may have an active Remote Desktop session.
- A user may have logged on previously and still have a loaded registry profile.
- A user may have an active logon context without an interactive desktop session.
- Multiple users may have sessions on the same server.

NetExec provides several SMB enumeration options for examining these conditions.

This lesson covers three important options:

- `--loggedon-users`
- `--qwinsta`
- `--reg-sessions`

Understanding their differences is essential because they do not return the same information.

> **Important:** All practical exercises must be performed against systems you own or are explicitly authorized to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain what a Windows logon session is.
2. Understand the difference between logged-on users and interactive sessions.
3. Enumerate logged-on users through SMB.
4. Enumerate active Windows sessions using `--qwinsta`.
5. Identify loaded user registry profiles using `--reg-sessions`.
6. Understand the privileges required for session enumeration.
7. Interpret session states and enumeration limitations.
8. Document session-related findings.

---

## 3. Understanding Windows Sessions

A Windows session represents a user's logon environment on a computer.

When a user authenticates to Windows, the operating system establishes a security context associated with that user.

Depending on the logon method, the user may receive an interactive desktop session or another type of logon context.

### 3.1 Interactive Sessions

An interactive session allows a user to interact with the Windows environment.

Examples include:

- Logging in directly at the computer.
- Connecting through Remote Desktop Protocol (RDP).
- Using a graphical Windows session.

Example:

```text
SERVER01
├── Session 1: Administrator
├── Session 2: alice
└── Session 3: bob
```

Multiple interactive sessions may exist simultaneously on a Windows Server.

### 3.2 Remote Desktop Sessions

Remote Desktop allows users to access a Windows system through a graphical network connection.

For example:

```text
Administrator Computer
        |
        | RDP
        |
        v
   SERVER01
        |
        ├── Session: alice
        └── Session: bob
```

Depending on the Windows edition, configuration, and policies, multiple sessions may be supported.

### 3.3 Logon Context vs Interactive Session

These concepts should not be confused.

A user can have a logon context without having an active interactive desktop session.

For example:

- A service may authenticate using a service account.
- A scheduled task may execute under a user account.
- A user's registry profile may remain loaded.
- A user may have an interactive session that is disconnected.

Therefore, discovering a logged-on user does not automatically prove that the user has an active interactive session.

---

## 4. NetExec Session Enumeration Options

NetExec provides multiple methods for examining user session information.

| Option | Purpose |
|---|---|
| `--loggedon-users` | Enumerate logged-on users through the Workstation Service |
| `--qwinsta` | Enumerate Windows interactive sessions |
| `--reg-sessions` | Identify loaded user registry profiles |

Each option examines a different aspect of the Windows logon environment.

---

## 5. Enumerating Logged-On Users

### 5.1 Understanding `--loggedon-users`

NetExec provides the following option:

```bash
--loggedon-users
```

It uses the Workstation Service to enumerate logged-on user information on the remote Windows system.

Basic syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --loggedon-users
```

The example address is reserved for documentation and should be replaced with an authorized lab target.

### 5.2 Understanding the Results

The returned information may include:

- User identity
- Logged-on user information
- Domain Controller information associated with the logon

The exact output depends on the target environment and the available permissions.

### 5.3 Filtering by Username

You can specify a username to search for a particular account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users <target_username>
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --loggedon-users alice
```

This is useful when you are checking whether a particular user appears in the logged-on user information.

### 5.4 Required Permissions

The official NetExec documentation specifies that this enumeration method requires at least local administrator privileges on the remote target.

If the supplied account is a local account, use `--local-auth`:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth --loggedon-users
```

A domain account with sufficient local administrative privileges may also be used.

---

## 6. Enumerating Interactive Sessions with `--qwinsta`

### 6.1 What Is QWINSTA?

`qwinsta` is a Windows command-line utility associated with querying Remote Desktop Services sessions.

NetExec provides its functionality through:

```bash
--qwinsta
```

This option enumerates interactive Windows sessions on a remote system.

Basic syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --qwinsta
```

### 6.2 Filtering by Username

You can search for a particular username:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta <target_username>
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --qwinsta alice
```

### 6.3 Understanding Session Information

Session enumeration may expose information such as:

- Session identifier
- Username
- Session name
- Session state
- Connection information, where available

Common Windows session states include:

| State | Meaning |
|---|---|
| Active | The session is currently active |
| Disc | The session is disconnected |
| Listen | The session is waiting for a connection |
| Conn | The session is connecting |
| Idle | The session is idle |

Not every output contains every state or field.

### 6.4 Why Is `--qwinsta` Important?

A logged-on user does not necessarily have an interactive Windows session.

For example:

```text
Logged-on user:
    CORP\alice
```

This does not prove that Alice has an active RDP or desktop session.

An interactive session query provides a different perspective:

```text
Session information:
    Username: alice
    Session state: Active
```

The two results answer different questions.

**Important:** Session information alone does not establish that an account can be impersonated or that credentials are available in memory.

---

## 7. Enumerating Loaded Registry Profiles

### 7.1 Understanding `--reg-sessions`

NetExec also supports:

```bash
--reg-sessions
```

This option uses the Remote Registry Service through the `\\winreg` pipe.

It examines loaded user registry hives under:

```text
HKEY_USERS
```

Each loaded user hive can indicate that a user profile or logon context is present on the system.

Basic syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --reg-sessions
```

### 7.2 Filtering by Username

You can search for a specific account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions <target_username>
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_admin -p '<lab_password>' --reg-sessions alice
```

You can also provide a file containing usernames:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions ./users.txt
```

### 7.3 What Does a Loaded Registry Hive Mean?

Windows loads user registry information when a user profile is loaded.

For example:

```text
HKEY_USERS
├── .DEFAULT
├── S-1-5-21-...-1001
└── S-1-5-21-...-1002
```

The SID-based entries represent user security contexts.

However, a loaded registry hive does not necessarily indicate that the user currently has an active interactive session.

This distinction is important when analyzing the results.

---

## 8. Comparing the Three Methods

The three options should be treated as complementary enumeration methods.

| Feature | `--loggedon-users` | `--qwinsta` | `--reg-sessions` |
|---|---|---|---|
| Primary purpose | Logged-on user enumeration | Interactive session enumeration | Loaded registry profile enumeration |
| Information source | Workstation Service | Windows session information | Remote Registry |
| Identifies user information | Yes | Yes, where available | Through loaded user hives |
| Shows interactive session state | Not its primary purpose | Yes | No |
| Requires local administrator privileges | Yes, according to documentation | Yes, according to documentation | Depends on Remote Registry access and permissions |
| Proves an active desktop session | No | Can identify interactive sessions | No |

### 8.1 Example Scenario

Imagine a Windows server with the following state:

```text
SERVER01

Logged-on Users:
    CORP\alice
    CORP\bob
    CORP\service01

Interactive Sessions:
    alice - Active
    bob   - Disc

Loaded Registry Profiles:
    alice
    bob
    service01
```

These results can be interpreted as follows:

- Alice has an interactive session that is active.
- Bob has an interactive session that is disconnected.
- The service account has a loaded registry profile but does not appear in the interactive session list.
- The presence of a loaded profile does not prove that a user is actively using the desktop.

The exact results on a real system will depend on Windows configuration and current activity.

---

## 9. Authentication and Troubleshooting

### 9.1 Local Authentication

If you are using a local account, specify:

```bash
--local-auth
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth --qwinsta
```

### 9.2 Domain Authentication

For a domain account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users
```

The domain account must have the required privileges on the target.

### 9.3 Common Problems

| Problem | Possible Explanation |
|---|---|
| Access denied | Insufficient privileges |
| No logged-on users returned | No visible users or enumeration restrictions |
| QWINSTA returns no sessions | No discoverable interactive sessions |
| Remote Registry error | Service unavailable or access restricted |
| SMB connection failure | Network, firewall, or SMB service issue |
| User filter returns no match | The specified account was not found in the queried information |

### 9.4 Important Troubleshooting Principle

A successful SMB connection does not guarantee that every session enumeration method will work.

Each method depends on different Windows services, interfaces, and permissions.

When an enumeration method fails, investigate its requirements instead of assuming the target has no sessions.

---

## 10. Practical Enumeration Workflow

The following workflow combines the three methods.

### Step 1 — Establish SMB Connectivity

```bash
nxc smb <authorized_target>
```

Confirm that the target responds.

### Step 2 — Authenticate

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Verify that the credentials are accepted.

### Step 3 — Enumerate Logged-On Users

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users
```

Record the user information returned.

### Step 4 — Enumerate Interactive Sessions

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta
```

Record usernames and session states.

### Step 5 — Enumerate Loaded Registry Profiles

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions
```

Record the loaded profile information.

### Step 6 — Compare Results

Create a comparison:

| Username | Logged-On User | Interactive Session | Loaded Profile |
|---|---|---|---|
| alice | Yes | Active | Yes |
| bob | Yes | Disconnected | Yes |
| service01 | Yes | Not observed | Yes |

The table above is an illustrative example, not actual scan output.

### Step 7 — Document Findings

Record:

- Target hostname and IP address
- Authentication context
- Enumeration method
- Discovered usernames
- Interactive session states
- Loaded profiles
- Permission limitations
- Date and time of assessment

---

## 11. Practical Exercises

All exercises must be performed inside your authorized lab.

### Exercise 1 — Logged-On User Enumeration

Use:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users
```

Tasks:

1. Establish an authenticated SMB connection.
2. Enumerate logged-on users.
3. Record the returned usernames.
4. Identify any available Domain Controller information.
5. Explain what this enumeration method tells you.

**Expected Result:** A documented list of logged-on user information.

### Exercise 2 — Interactive Session Enumeration

Use:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta
```

Tasks:

1. Enumerate interactive sessions.
2. Record session identifiers.
3. Identify usernames.
4. Record session states.
5. Distinguish active and disconnected sessions.

**Expected Result:** An interactive session inventory.

### Exercise 3 — Loaded Registry Profile Enumeration

Use:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions
```

Tasks:

1. Query loaded user profiles.
2. Record the returned user information.
3. Compare the results with `--qwinsta`.
4. Explain why the results may differ.

**Expected Result:** A list of loaded user profile information and a comparison with interactive sessions.

### Exercise 4 — Username Filtering

Search for a specific authorized lab account:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users <target_username>
```

Repeat with:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta <target_username>
```

Tasks:

1. Compare the filtered results.
2. Identify which methods return information about the account.
3. Explain why a user may appear in one result but not another.

**Expected Result:** A comparison of username filtering across enumeration methods.

### Exercise 5 — Complete Session Inventory

Perform all three operations:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --loggedon-users
```

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --qwinsta
```

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --reg-sessions
```

Tasks:

1. Collect the results.
2. Compare discovered usernames.
3. Identify interactive sessions.
4. Identify loaded profiles.
5. Document differences between the methods.

**Expected Result:** A complete session enumeration report.

---

## 12. Knowledge Check

**Question 1**

Which NetExec option enumerates logged-on users through the Workstation Service?

A. `--qwinsta`  
B. `--loggedon-users`  
C. `--reg-sessions`  
D. `--local-group`

**Question 2**

Which option enumerates interactive Windows sessions?

A. `--qwinsta`  
B. `--users`  
C. `--shares`  
D. `--pass-pol`

**Question 3**

What does `--reg-sessions` examine?

A. Active network connections  
B. Windows firewall rules  
C. Loaded user registry hives  
D. SMB shares

**Question 4**

Does a user appearing in `--loggedon-users` necessarily have an active interactive session?

A. Yes  
B. No

**Question 5**

Which Windows registry location is examined by `--reg-sessions`?

A. `HKEY_LOCAL_MACHINE`  
B. `HKEY_CURRENT_USER`  
C. `HKEY_USERS`  
D. `HKEY_CLASSES_ROOT`

**Question 6**

What does a disconnected interactive session indicate?

A. The account has been deleted.  
B. The session exists but is disconnected.  
C. The user has no Windows account.  
D. The computer has no network connection.

**Question 7**

Does successful SMB authentication guarantee that session enumeration will succeed?

A. Yes  
B. No

---

## 13. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B — `--loggedon-users` |
| 2 | A — `--qwinsta` |
| 3 | C — Loaded user registry hives |
| 4 | B — No |
| 5 | C — `HKEY_USERS` |
| 6 | B — The session exists but is disconnected |
| 7 | B — No |

---

## 14. Key Takeaways

- Windows logon contexts and interactive sessions are different concepts.
- NetExec provides three useful session-related enumeration methods.
- `--loggedon-users` queries logged-on user information through the Workstation Service.
- `--qwinsta` enumerates interactive Windows sessions.
- `--reg-sessions` examines loaded user registry hives through Remote Registry.
- A loaded registry profile does not necessarily indicate an active interactive session.
- A disconnected session is not the same as a terminated session.
- The official documentation specifies local administrator privileges for `--loggedon-users` and `--qwinsta`.
- Authentication, service availability, and permissions affect enumeration results.
- Findings from different methods should be compared rather than treated as interchangeable.

---

## 15. Next Lesson

**Lesson 32 — Password Policy Enumeration**

In the next lesson, we will examine Windows and Active Directory password policies, understand password complexity and lockout settings, and learn how NetExec retrieves password policy information through SMB.

---

## 16. References

1. NetExec Wiki — Enumerate Logged-On Users with the Workstation Service  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-logged-on-users-wkssvc

2. NetExec Wiki — Enumerate Active Windows Sessions  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-active-windows-sessions

3. NetExec Wiki — Enumerate Logged-On Users with the Remote Registry Service  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-logged-on-users-winreg

4. NetExec Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

5. NetExec Wiki — Impersonate Logged-On Users  
   https://www.netexec.wiki/smb-protocol/impersonate-logged-on-users

---

**NetExec Master Academy**  
*Advanced Network Enumeration and Security Assessment*

**Part 04 — Advanced Usage**  
**Lesson 31 — Session Enumeration**