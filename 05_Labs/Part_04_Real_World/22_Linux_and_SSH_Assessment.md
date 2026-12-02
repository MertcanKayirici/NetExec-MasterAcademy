# Lab 22 — Linux and SSH Assessment

## 1. Lab Overview

Linux systems frequently provide critical infrastructure services, including web servers, databases, file storage, application hosting, and network management.

SSH (Secure Shell) is one of the primary protocols used to administer Linux systems remotely. Assessing SSH access helps identify exposed services, authentication configuration, account privileges, and potential access-control weaknesses.

In this lab, you will use NetExec to assess authorized Linux systems through SSH, validate credentials, review access indicators, and build a structured system inventory.

The objective is to understand the access available to an authorized account without performing unauthorized privilege escalation or modifying the target.

### Learning Objectives

By completing this lab, you will be able to:

- Identify Linux systems exposing SSH.
- Verify SSH service availability.
- Validate authorized SSH credentials with NetExec.
- Understand password-based and private-key authentication.
- Identify successful authentication and privilege indicators.
- Review SSH access across multiple authorized targets.
- Understand the limitations of NetExec SSH enumeration.
- Use the sudo-check functionality where supported.
- Document SSH access and configuration observations.
- Build a Linux access assessment report.

### Scope and Safety

All activities must be restricted to explicitly authorized lab systems.

This lab does not require:

- Password spraying or brute-force attacks.
- Unauthorized private-key discovery.
- Credential harvesting.
- Exploitation of vulnerable services.
- Unauthorized sudo execution.
- Persistence or account modification.
- Privilege escalation.

Use only credentials and private keys provided for the lab.

---

## 2. SSH Fundamentals

### 2.1 What Is SSH?

SSH is an encrypted network protocol used to access and administer remote systems.

Common uses include:

- Remote terminal access.
- Secure file transfer.
- Remote system administration.
- Automated server management.
- Secure tunneling.

SSH commonly listens on TCP port 22, although administrators can configure a different port.

### 2.2 Common SSH Components

| Component | Description |
|---|---|
| SSH Client | Initiates an SSH connection |
| SSH Server | Accepts incoming SSH connections |
| Username | Identifies the account |
| Password | Password-based authentication method |
| Private Key | Client-side cryptographic authentication material |
| Public Key | Corresponding public key installed or trusted by the server |
| Host Key | Identifies the SSH server |
| Port | TCP port used by the SSH service |

### 2.3 Common SSH Ports

| Port | Service | Purpose |
|---|---|---|
| 22/TCP | SSH | Default SSH service |
| 2222/TCP | Custom SSH | Example alternative SSH port |

Do not assume that every SSH service listens on port 22.

---

## 3. Prepare the Assessment Environment

### 3.1 Define Target Variables

```bash
export SSH_TARGET="<authorized_target>"
export SSH_USER="<lab_username>"
export SSH_PASS="<lab_password>"
```

For a custom SSH port:

```bash
export SSH_PORT="2222"
```

Use placeholders in documentation and avoid storing actual passwords in shared scripts.

### 3.2 Verify NetExec

```bash
nxc --version
nxc --help
```

Inspect SSH-specific options:

```bash
nxc ssh --help
```

NetExec protocol options can change between releases. Always check the installed version before using commands from external tutorials.

Reference: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

### 3.3 Create an Assessment Workspace

```bash
mkdir -p linux-ssh-assessment/{discovery,authentication,privileges,inventory,evidence,reports}
```

Suggested structure:

```text
linux-ssh-assessment/
├── discovery/
│   └── ssh-targets.txt
├── authentication/
│   └── authentication-results.txt
├── privileges/
│   └── privilege-observations.txt
├── inventory/
│   └── linux-host-inventory.txt
├── evidence/
│   └── evidence-index.md
└── reports/
    └── final-report.md
```

---

## 4. Identify SSH Services

Before testing authentication, verify that SSH is reachable.

### 4.1 Check Network Connectivity

```bash
ping -c 3 "$SSH_TARGET"
```

A failed ping does not necessarily indicate that the host is unavailable. ICMP may be blocked.

### 4.2 Check the Default SSH Port

```bash
nc -zv "$SSH_TARGET" 22
```

Possible results:

| Result | Meaning |
|---|---|
| Connection succeeded | TCP connection established |
| Connection refused | Host responded but service is not accepting connections |
| Connection timed out | Connection did not complete |
| Network unreachable | Routing or network connectivity problem |

### 4.3 Identify the SSH Service

Use NetExec:

```bash
nxc ssh "$SSH_TARGET"
```

The output may display an SSH service banner.

Example:

```text
SSH         192.0.2.10    22    192.0.2.10    [*] SSH-2.0-OpenSSH_9.x
```

The address and version are illustrative.

Record:

- Target address
- SSH port
- SSH banner
- Service availability
- Assessment timestamp

### 4.4 Check a Custom Port

If the lab uses a custom SSH port:

```bash
nxc ssh "$SSH_TARGET" --port "$SSH_PORT"
```

The equivalent connectivity check:

```bash
nc -zv "$SSH_TARGET" "$SSH_PORT"
```

NetExec's SSH documentation describes the `--port` option for selecting a non-default SSH port.

Reference: https://github.com/Pennyw0rth/NetExec/blob/main/ssh-protocol/authentication.md

---

## 5. Validate SSH Authentication

Authentication testing should use credentials explicitly supplied for the lab.

### 5.1 Password-Based Authentication

```bash
nxc ssh "$SSH_TARGET" -u "$SSH_USER" -p "$SSH_PASS"
```

This attempts to authenticate the specified account against the SSH service.

### 5.2 Interpret Authentication Results

Example successful authentication:

```text
SSH 192.0.2.10 22 192.0.2.10 [+] labuser:********
```

Possible result indicators:

| Result | Meaning |
|---|---|
| `[+]` | Authentication succeeded |
| `[-]` | Authentication failed |
| Connection timeout | SSH connection did not complete |
| Connection refused | SSH service is not accepting the connection |
| Authentication method unavailable | Server does not accept the attempted method |

Exact output formatting may differ by NetExec release.

### 5.3 Understand the `Pwn3d!` Indicator

NetExec's credential documentation explains that SSH's `Pwn3d!` indicator is associated with root-level access.

A normal successful SSH login should not automatically be interpreted as root access.

| Observation | Interpretation |
|---|---|
| Authentication success | Account credentials were accepted |
| Non-root access | Account authenticated without root-level privilege |
| `Pwn3d!` | NetExec identified root-level access |
| Authentication failure | Credentials or authentication context were rejected |

**Important:** Root access on one Linux system does not establish root access on other systems.

Reference: https://www.netexec.wiki/getting-started/using-credentials

### 5.4 Shell Quoting

Passwords may contain characters interpreted specially by the shell.

Use single quotes when appropriate:

```bash
nxc ssh "$SSH_TARGET" -u "$SSH_USER" -p '<lab_password>'
```

Avoid placing real credentials directly into shared command history or screenshots.

---

## 6. Private-Key Authentication

SSH supports authentication using cryptographic key pairs.

### 6.1 Key-Based Authentication Fundamentals

A typical SSH key pair consists of:

| File | Purpose |
|---|---|
| Private key | Kept securely by the client |
| Public key | Installed or authorized on the server |

A private key must never be shared or committed to a public repository.

### 6.2 Inspect the Installed NetExec Options

```bash
nxc ssh --help
```

Look for the SSH private-key option:

```text
--key-file
```

### 6.3 Use an Authorized Private Key

```bash
nxc ssh "$SSH_TARGET" \
  -u "$SSH_USER" \
  --key-file "<authorized_private_key_path>"
```

If the key is protected by a passphrase, follow the authentication behavior documented by the installed NetExec version.

### 6.4 Verify Key Permissions

On the assessment machine:

```bash
ls -l "<authorized_private_key_path>"
```

Private keys should be readable only by their intended owner.

For a lab-owned key file, restrictive permissions can be applied with:

```bash
chmod 600 "<authorized_private_key_path>"
```

Do not modify permissions on files outside your control or authorization.

### 6.5 Compare Authentication Methods

| Method | Required material | Main consideration |
|---|---|---|
| Password | Username and password | Password handling and account policy |
| Private key | Username and private key | Private-key protection and authorization |
| Host key verification | Server identity information | Helps detect unexpected server identity changes |

A successful key-based login does not prove that password authentication is enabled or disabled.

---

## 7. Review Account Privileges

Authentication and authorization are separate concepts.

An account may authenticate successfully but have very limited system permissions.

### 7.1 Understand Linux Account Types

| Account type | Typical purpose |
|---|---|
| Root | Full administrative account |
| Standard user | Regular interactive account |
| Service account | Runs applications or services |
| System account | Used by operating-system services |
| Restricted account | Limited login or command capabilities |

### 7.2 Root Access

Root is the primary administrative identity on traditional Linux systems.

A root-level account generally has extensive control over the operating system.

When NetExec identifies the SSH account as root-level access, document the observation and validate it through approved lab evidence.

### 7.3 Sudo Privileges

`sudo` allows authorized users to execute commands with elevated privileges according to the system's sudo policy.

NetExec provides an SSH sudo-check option in supported versions.

Inspect the installed help:

```bash
nxc ssh --help
```

If `--sudo-check` is available, use it against the authorized target:

```bash
nxc ssh "$SSH_TARGET" \
  -u "$SSH_USER" \
  -p "$SSH_PASS" \
  --sudo-check
```

The check is intended to identify sudo-related privilege information.

Its output must be interpreted carefully:

- Sudo access does not necessarily mean unrestricted root access.
- A user may be allowed to execute only specific commands.
- Password requirements may affect the result.
- Sudo policy may depend on the target's configuration.
- A failed check does not prove that sudo is completely unavailable.

Do not use discovered sudo permissions to execute unauthorized commands.

### 7.4 Privilege Review Table

| Account | Authentication | Root indicator | Sudo observation |
|---|---|---|---|
| `<lab_username>` | Success | Not identified | Not checked |
| `<lab_username>` | Success | Identified | Authorized sudo rules observed |

Use actual observations rather than assumptions.

---

## 8. Linux Host Inventory

NetExec's SSH protocol is primarily focused on SSH authentication and related access checks. It is not a full Linux asset-inventory framework.

Do not assume that SSH authentication automatically provides detailed information about:

- Distribution version
- Installed packages
- Running processes
- Open local ports
- User accounts
- File-system permissions
- Firewall configuration

When deeper inventory is required, use a separately authorized administrative inventory method.

### 8.1 Inventory Fields

| Field | Description |
|---|---|
| IP address | Network address of the system |
| Hostname | System hostname |
| SSH port | Port used by the SSH service |
| SSH banner | Server identification string |
| Operating system | Linux distribution and release |
| Account | Account used during assessment |
| Authentication method | Password or private key |
| Privilege level | Observed account privilege |
| Notes | Additional findings |

### 8.2 Authorized Manual Inventory

If the lab explicitly permits interactive SSH access, connect using the system's SSH client:

```bash
ssh "$SSH_USER@$SSH_TARGET"
```

For a custom port:

```bash
ssh -p "$SSH_PORT" "$SSH_USER@$SSH_TARGET"
```

Once authenticated, use only approved read-only inventory commands.

Identify the current account:

```bash
whoami
```

Identify the effective user ID and group information:

```bash
id
```

Identify the hostname:

```bash
hostname
```

Review distribution information:

```bash
cat /etc/os-release
```

Review kernel information:

```bash
uname -a
```

Review available disk space:

```bash
df -h
```

These commands are examples of low-impact inventory activities. Run them only when interactive access and system inspection are included in the authorization scope.

### 8.3 Inventory Record

```text
Target:
Hostname:
Operating System:
Kernel:
SSH Port:
SSH Banner:
Authenticated Account:
UID:
Groups:
Privilege Observations:
Assessment Notes:
```

---

## 9. Assess SSH Across Multiple Targets

NetExec supports target specifications that can be used for authorized multi-host assessments.

### 9.1 Single Target

```bash
nxc ssh <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 9.2 Authorized Target List

Create a target file:

```text
<authorized_target_01>
<authorized_target_02>
<authorized_target_03>
```

Save it as:

```text
ssh-targets.txt
```

Run the assessment:

```bash
nxc ssh ssh-targets.txt -u "$SSH_USER" -p "$SSH_PASS"
```

Use only hosts within the approved target list.

### 9.3 Control Assessment Impact

For a small lab, reduce concurrency when appropriate:

```bash
nxc ssh ssh-targets.txt \
  -t 5 \
  --timeout 10 \
  -u "$SSH_USER" \
  -p "$SSH_PASS"
```

The values are examples, not universal recommendations.

Avoid unnecessary authentication attempts, especially against production systems or accounts subject to lockout policies.

### 9.4 Build a Multi-Host Access Matrix

| Target | SSH Port | Authentication | Account | Privilege Indicator |
|---|---|---|---|---|
| `<authorized_target_01>` | 22 | Success | `<lab_username>` | Not identified |
| `<authorized_target_02>` | 22 | Failure | `<lab_username>` | Unknown |
| `<authorized_target_03>` | 2222 | Success | `<lab_username>` | Root indicator |

The table is illustrative.

---

## 10. SSH Security Configuration Review

A successful authentication test is only one part of an SSH assessment.

A broader security review should consider the SSH server configuration and the surrounding network controls.

### 10.1 Authentication Methods

Review whether the environment uses:

- Password authentication.
- Public-key authentication.
- Multi-factor authentication.
- Restricted administrative accounts.
- Centralized identity management.

Do not assume that a service banner reveals the complete authentication policy.

### 10.2 Root Login Policy

Direct root login can increase the impact of exposed credentials.

Review whether the organization has a justified administrative-access model.

Possible recommendations:

- Restrict direct root SSH login where appropriate.
- Use individual administrative accounts.
- Apply controlled privilege elevation.
- Maintain accountability through logging.

### 10.3 Password Authentication Policy

Password authentication is not automatically insecure.

Its risk depends on:

- Password quality.
- Account lockout controls.
- Multi-factor authentication.
- Network exposure.
- Monitoring.
- Rate limiting.
- Identity lifecycle management.

### 10.4 Network Exposure

Review:

- Whether SSH is reachable from unnecessary network segments.
- Whether management access is restricted.
- Whether custom ports are documented.
- Whether access is limited to approved administrator networks.

Changing the default SSH port alone is not a substitute for proper access controls.

### 10.5 Host Key Verification

SSH host keys help clients identify the server.

Unexpected host-key changes should be investigated rather than blindly accepted.

Possible explanations include:

- Server replacement.
- Legitimate key rotation.
- DNS or routing changes.
- Unexpected server identity changes.

---

## 11. Logging and Evidence Collection

Record the assessment commands and their results.

### 11.1 Save Authentication Results

```bash
nxc ssh "$SSH_TARGET" \
  -u "$SSH_USER" \
  -p "$SSH_PASS" \
  | tee linux-ssh-assessment/authentication/authentication-results.txt
```

### 11.2 Save Custom-Port Results

```bash
nxc ssh "$SSH_TARGET" \
  --port "$SSH_PORT" \
  | tee linux-ssh-assessment/discovery/custom-port-results.txt
```

### 11.3 Save Sudo Check Results

If supported:

```bash
nxc ssh "$SSH_TARGET" \
  -u "$SSH_USER" \
  -p "$SSH_PASS" \
  --sudo-check \
  | tee linux-ssh-assessment/privileges/sudo-check.txt
```

### 11.4 Evidence Index

| Evidence ID | Description | Source | Date |
|---|---|---|---|
| SSH-001 | SSH service identification | NetExec | `<date>` |
| SSH-002 | Authentication result | NetExec | `<date>` |
| SSH-003 | Privilege observation | NetExec | `<date>` |
| SSH-004 | OS inventory | Authorized SSH session | `<date>` |

### 11.5 Protect Evidence

- Do not store plaintext passwords in evidence files.
- Do not publish private keys.
- Restrict access to collected host information.
- Redact internal addresses when sharing reports externally.
- Follow the engagement's retention and deletion requirements.

---

## 12. Troubleshooting

### 12.1 SSH Connection Refused

Check:

```bash
nc -zv "$SSH_TARGET" 22
```

Possible causes:

- SSH service is stopped.
- SSH listens on a different port.
- Firewall rejects the connection.
- Target address is incorrect.

### 12.2 SSH Connection Timeout

Possible causes:

- Network routing issue.
- Firewall silently dropping traffic.
- Host unavailable.
- Network segmentation.

Check the approved network path and target availability.

### 12.3 Authentication Failed

Possible causes:

- Incorrect username.
- Incorrect password.
- Account disabled.
- Password authentication disabled.
- Public-key authentication required.
- Account restricted by SSH policy.

Verify the supplied credentials through the lab's approved process.

Do not respond by trying large password lists or repeatedly testing credentials.

### 12.4 Private-Key Authentication Failed

Possible causes:

- Incorrect private key.
- Wrong username.
- Public key not authorized on the server.
- Incorrect key format.
- Key permissions rejected by the SSH client.
- Encrypted key requires a passphrase.

Check the key path and permissions without exposing the private-key contents.

### 12.5 NetExec Does Not Recognize an Option

Check:

```bash
nxc ssh --help
```

Confirm:

```bash
nxc --version
```

An option documented for one release may not be available in another.

### 12.6 Authentication Succeeds but Root Is Not Identified

This is not necessarily an error.

The account may be a standard user or may have limited sudo permissions.

Review the account's documented authorization and use the supported sudo-check feature when appropriate.

---

## 13. Practical Exercises

### Exercise 1 — SSH Service Discovery

**Task:**

Identify SSH on one authorized Linux system.

```bash
nc -zv <authorized_target> 22
```

Then:

```bash
nxc ssh <authorized_target>
```

Record:

- Target address
- SSH port
- SSH banner
- Service availability

**Expected result:** SSH service identification record.

### Exercise 2 — Password Authentication

**Task:**

Validate the credentials supplied for the lab.

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Record the authentication result.

**Expected result:** Authentication evidence.

### Exercise 3 — Custom SSH Port

**Task:**

Assess a lab SSH service listening on a non-default port.

```bash
nxc ssh <authorized_target> --port 2222
```

**Expected result:** A custom-port service observation.

### Exercise 4 — Private-Key Authentication

**Task:**

Use an authorized private key.

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  --key-file "<authorized_private_key_path>"
```

Record:

- Key-based authentication result.
- Account used.
- Any relevant error message.

**Expected result:** Private-key authentication record.

### Exercise 5 — Sudo Privilege Review

**Task:**

Inspect the available SSH options.

```bash
nxc ssh --help
```

If supported, run:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --sudo-check
```

**Expected result:** Sudo-related privilege observation.

### Exercise 6 — Linux Host Inventory

**Task:**

If interactive SSH access is authorized, connect to the lab host:

```bash
ssh <lab_username>@<authorized_target>
```

Run:

```bash
whoami
id
hostname
cat /etc/os-release
uname -a
df -h
```

**Expected result:** A basic Linux host inventory.

### Exercise 7 — Multi-Host Assessment

**Task:**

Create a list containing only authorized lab targets.

```text
<authorized_target_01>
<authorized_target_02>
<authorized_target_03>
```

Run:

```bash
nxc ssh ssh-targets.txt \
  -t 5 \
  -u <lab_username> \
  -p '<lab_password>'
```

**Expected result:** A multi-host authentication and access matrix.

---

## 14. Assessment Report Template

```markdown
# Linux and SSH Assessment Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Authorized Scope:
- NetExec Version:

## 2. SSH Service Discovery

| Target | Port | SSH Banner | Status |
|---|---|---|---|

## 3. Authentication Results

| Target | Account | Method | Result |
|---|---|---|---|

## 4. Linux Host Inventory

| Target | Hostname | Distribution | Kernel |
|---|---|---|---|

## 5. Privilege Assessment

| Target | Account | Root Indicator | Sudo Observation |
|---|---|---|---|

## 6. SSH Configuration Review

- Authentication Methods:
- Root Login Policy:
- Network Exposure:
- Host Key Observations:
- Additional Notes:

## 7. Multi-Host Access Matrix

Attach the completed access matrix.

## 8. Findings

### Finding ID:
- Title:
- Affected Target:
- Evidence:
- Impact:
- Recommendation:
- Severity:

## 9. Conclusion

Summarize SSH exposure, authentication results,
account privileges, and security observations.
```

---

## 15. Best Practices

- Verify the authorized scope before connecting.
- Identify the correct SSH port.
- Use only supplied credentials and private keys.
- Avoid repeated failed authentication attempts.
- Protect private keys with restrictive permissions.
- Distinguish authentication success from root access.
- Review sudo privileges without executing unauthorized commands.
- Do not assume NetExec provides complete Linux inventory.
- Use authorized read-only commands for system identification.
- Document custom SSH ports.
- Verify unexpected host-key changes.
- Restrict SSH exposure to approved management networks.
- Protect collected system information.
- Record the NetExec version in the report.

---

## 16. Quick Reference Cheat Sheet

| Objective | Command |
|---|---|
| Check NetExec version | `nxc --version` |
| SSH options | `nxc ssh --help` |
| Check SSH service | `nxc ssh <target>` |
| Check TCP port | `nc -zv <target> 22` |
| Password authentication | `nxc ssh <target> -u <user> -p '<pass>'` |
| Custom SSH port | `nxc ssh <target> --port 2222` |
| Private-key authentication | `nxc ssh <target> -u <user> --key-file <key_path>` |
| Sudo check | `nxc ssh <target> -u <user> -p '<pass>' --sudo-check` |
| Multiple targets | `nxc ssh targets.txt -u <user> -p '<pass>'` |
| Reduce concurrency | `nxc ssh targets.txt -t 5 -u <user> -p '<pass>'` |
| Connect with SSH client | `ssh <user>@<target>` |
| Connect using custom port | `ssh -p 2222 <user>@<target>` |
| Identify current user | `whoami` |
| Identify UID and groups | `id` |
| Identify hostname | `hostname` |
| Identify Linux distribution | `cat /etc/os-release` |
| Identify kernel | `uname -a` |
| Review disk space | `df -h` |

---

## 17. Knowledge Check

1. What is SSH used for?
2. What is the default SSH port?
3. What is the difference between a public key and a private key?
4. What does an SSH service banner reveal?
5. What does `[+]` indicate in NetExec authentication output?
6. What does the SSH `Pwn3d!` indicator represent?
7. Why does successful authentication not automatically imply root access?
8. What is the purpose of sudo?
9. Why should private keys be protected?
10. How can a custom SSH port be specified in NetExec?
11. Why is NetExec SSH enumeration not a complete Linux inventory?
12. What information can `cat /etc/os-release` provide?
13. Why should SSH access be restricted to approved management networks?
14. Why should failed authentication attempts be limited?

### Completion Criteria

- [ ] NetExec version recorded.
- [ ] SSH service identified.
- [ ] SSH port verified.
- [ ] SSH banner recorded.
- [ ] Authorized password authentication tested.
- [ ] Private-key authentication reviewed where applicable.
- [ ] Root access indicator interpreted correctly.
- [ ] Sudo-check option reviewed.
- [ ] Linux inventory collected where authorized.
- [ ] Multi-host access matrix completed.
- [ ] Evidence stored securely.
- [ ] Assessment report completed.

---

## 18. References

- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — Using Credentials: https://www.netexec.wiki/getting-started/using-credentials
- NetExec — SSH Authentication: https://github.com/Pennyw0rth/NetExec/blob/main/ssh-protocol/authentication.md
- NetExec — SSH Protocol Source: https://github.com/Pennyw0rth/NetExec/tree/main/nxc/protocols/ssh
- NetExec — Official Wiki: https://www.netexec.wiki/
- OpenSSH — Manual Pages: https://www.openssh.com/manual.html

**Lab 22 Complete — Linux and SSH Assessment**

You have completed an SSH-focused Linux assessment covering service discovery, password and key authentication, account privileges, host inventory, and evidence collection.