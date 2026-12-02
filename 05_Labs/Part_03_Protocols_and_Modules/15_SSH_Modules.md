# Lab 15 — SSH Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** SSH  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand SSH assessment through NetExec, inspect available SSH modules, test authorized authentication, and perform basic Linux remote system enumeration.

---

## 1. Lab Objectives

Secure Shell (SSH) is a network protocol used to establish encrypted connections to remote systems.

It is commonly used for:

- Remote Linux administration.
- Secure command execution.
- Remote server management.
- File transfer.
- Infrastructure automation.
- Access to Unix-like systems.

NetExec supports SSH authentication and remote command execution.

In this lab, you will learn how to:

- Understand SSH fundamentals.
- Identify common SSH ports.
- Check SSH service availability.
- Authenticate using authorized credentials.
- Understand password and key-based authentication.
- Discover available SSH modules.
- Inspect module-specific options.
- Execute basic Linux commands.
- Identify remote system information.
- Interpret authentication results.
- Document SSH assessment findings.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| SSH fundamentals | Understand SSH architecture |
| Service discovery | Identify SSH endpoints |
| Authentication | Test authorized credentials |
| Key-based authentication | Understand private-key access |
| Module discovery | Identify available SSH modules |
| Command execution | Run harmless Linux commands |
| System enumeration | Collect basic system information |
| Reporting | Produce an SSH assessment report |

---

## 2. SSH Fundamentals

SSH provides an encrypted communication channel between a client and a remote server.

The protocol typically uses TCP port 22.

### SSH Architecture

```text
                 Assessment Machine
                         |
                         v
                      NetExec
                         |
                         v
                     SSH Client
                         |
                         v
                   Encrypted Channel
                         |
                         v
                    SSH Server
                         |
                         v
                   Authentication
                         |
                         v
                  Remote Shell / Session
                         |
                         v
                  Command Execution
```

### Common SSH Components

| Component | Description |
|---|---|
| SSH Client | Initiates the connection |
| SSH Server | Accepts remote connections |
| SSH Key Pair | Public and private authentication keys |
| Private Key | Secret key held by the client |
| Public Key | Key installed or authorized on the server |
| SSH Daemon (`sshd`) | Server-side SSH service |
| SSH Configuration | Controls server and authentication behavior |

### Common SSH Port

| Port | Protocol | Description |
|---:|---|---|
| 22 | TCP | Default SSH port |
| Custom | TCP | Administrator-configured SSH port |

A server may use a non-default port. Always verify the actual service configuration.

---

## 3. SSH Authentication Methods

SSH supports multiple authentication mechanisms.

### 3.1 Password Authentication

The user provides a username and password.

Example:

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

### 3.2 Public-Key Authentication

Public-key authentication uses a cryptographic key pair.

The client holds the private key, while the corresponding public key is authorized on the remote server.

Conceptually:

```text
Client                              SSH Server
  |                                     |
  |------ Authentication Request ----->|
  |                                     |
  |<----- Public-Key Challenge ---------|
  |                                     |
  |------ Cryptographic Proof -------->|
  |                                     |
  |<--------- Authentication ----------|
```

NetExec releases may expose private-key authentication through protocol-specific options.

Inspect the installed version before using a key:

```bash
nxc ssh --help
```

If the installed version exposes a private-key option, use the exact syntax documented by that version.

Do not place private-key contents directly into command-line arguments.

### 3.3 Authentication Comparison

| Method | Credential | Main Consideration |
|---|---|---|
| Password | Username and password | Password policy and account security |
| Public key | Private key and authorized public key | Private-key protection |
| Keyboard-interactive | Server-defined authentication prompts | Server configuration |

### Important Security Considerations

- Never share private keys.
- Do not upload private keys to public repositories.
- Protect private keys with appropriate file permissions.
- Use passphrases where appropriate.
- Remove access for compromised or retired keys.
- Prefer managed and auditable authentication practices.

---

## 4. SSH Service Discovery

Before attempting authentication, identify whether the target exposes an SSH service.

### 4.1 Check the Default SSH Port

```bash
nc -vz <authorized_target> 22
```

### 4.2 Check a Custom SSH Port

```bash
nc -vz <authorized_target> <custom_ssh_port>
```

### 4.3 Inspect the SSH Service

```bash
nmap -sV -p 22 <authorized_target>
```

This can help identify:

- Whether the port is open.
- Whether an SSH service responds.
- The SSH software or version information exposed by the service.

### 4.4 Inspect the SSH Banner

```bash
nc <authorized_target> 22
```

A reachable SSH service may return an identification banner.

Example:

```text
SSH-2.0-OpenSSH_9.x
```

This is illustrative output. Actual banners depend on the server implementation and configuration.

### Discovery Checklist

```text
[ ] Target identified.
[ ] TCP 22 checked.
[ ] Custom port checked if applicable.
[ ] SSH service response recorded.
[ ] SSH banner inspected.
[ ] Network accessibility confirmed.
```

---

## 5. Basic NetExec SSH Usage

NetExec uses the `ssh` protocol selector.

### 5.1 Check NetExec Version

```bash
nxc --version
```

### 5.2 Display SSH Help

```bash
nxc ssh --help
```

This is the primary reference for the installed version's SSH options.

### 5.3 Basic Connection

```bash
nxc ssh <authorized_target>
```

This attempts to interact with the target through NetExec's SSH implementation.

### 5.4 Password Authentication

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

### 5.5 Specify a Custom Port

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--port <custom_ssh_port>
```

Verify that `--port` is supported by the installed release.

### 5.6 Specify Multiple Targets

For an authorized lab range:

```bash
nxc ssh <authorized_target_range> \
-u <lab_username> \
-p '<lab_password>'
```

Use only the target range explicitly included in your assessment scope.

### Basic Command Structure

```text
nxc ssh <target> [protocol options] [authentication options]
```

---

## 6. Understanding SSH Authentication Results

An SSH authentication result indicates whether the server accepted the supplied authentication credentials.

However, successful authentication does not automatically imply root access.

### Example Output

```text
SSH  192.0.2.30  22  LINUX-SERVER
[+] labuser:********
```

This is illustrative output.

### Understanding `Pwn3d!`

NetExec may display `Pwn3d!` when its SSH implementation identifies the authenticated account as having elevated privileges according to its checks.

Do not interpret this status as proof that every administrative operation is available.

### Result Interpretation

| Result | Interpretation |
|---|---|
| Connection failed | SSH endpoint could not be reached |
| Authentication failed | Server rejected the credentials |
| Authentication successful | Credentials were accepted |
| `Pwn3d!` | NetExec identified elevated capability according to its SSH checks |
| Command execution failed | Authentication may have succeeded, but execution was unsuccessful |

### Important Distinction

**Authentication:** Can the account establish an SSH session?

**Authorization:** Which operations can the account perform?

**Privilege level:** What permissions does the account have on the remote operating system?

These are separate assessment questions.

---

## 7. SSH Module Discovery

NetExec provides a shared module interface, but module availability depends on the installed version and protocol compatibility.

### 7.1 List SSH Modules

```bash
nxc ssh -L
```

### 7.2 Inspect a Listed Module

```bash
nxc ssh -M <module_name> --options
```

### 7.3 Execute a Module

For an authorized module:

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### 7.4 Supply Module Options

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

### Module Discovery Workflow

```text
Display SSH Help
       |
       v
List SSH Modules
       |
       v
Identify Available Modules
       |
       v
Inspect Module Options
       |
       v
Review Module Behavior
       |
       v
Execute Approved Module
       |
       v
Document Results
```

### Important Module Rules

- Use `nxc ssh -L` to inspect the available module catalogue.
- Do not assume that all NetExec modules support SSH.
- Inspect module-specific options before execution.
- Review module behavior and possible side effects.
- Record the NetExec version used during discovery.

An empty module list does not mean SSH is unsupported. SSH protocol functionality can exist independently of additional modules.

---

## 8. Built-in SSH Functionality vs Modules

The SSH protocol implementation provides functionality beyond the module system.

These concepts must remain separate.

| Functionality | Category | Purpose |
|---|---|---|
| Password authentication | Protocol functionality | Authenticate using a password |
| Key-based authentication | Authentication functionality | Authenticate using a private key |
| Port selection | Protocol option | Connect to a custom SSH port |
| Remote command execution | Protocol functionality | Execute commands on the remote host |
| `-L` | Module interface | List available modules |
| `-M` | Module interface | Select a module |
| `-o` | Module interface | Supply module-specific options |

### Verify Installed Functionality

```bash
nxc ssh --help
```

Do not assume that an option available in SMB or WinRM is also available in SSH.

---

## 9. Remote Linux Command Execution

NetExec supports remote command execution through its SSH protocol implementation.

Only execute commands on systems explicitly included in your authorized assessment scope.

### 9.1 Check the Current Identity

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami"
```

### 9.2 Check the Hostname

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "hostname"
```

### 9.3 Identify the Current User and Groups

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "id"
```

### 9.4 Inspect the Operating System

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "uname -a"
```

### 9.5 Inspect Linux Distribution Information

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "cat /etc/os-release"
```

### 9.6 Inspect the Current Directory

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "pwd"
```

### 9.7 Inspect Disk Usage

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "df -h"
```

### Command Reference

| Command | Purpose |
|---|---|
| `whoami` | Identify current user |
| `hostname` | Identify hostname |
| `id` | Display user and group identifiers |
| `uname -a` | Display kernel and system information |
| `cat /etc/os-release` | Identify Linux distribution |
| `pwd` | Display current directory |
| `df -h` | Display filesystem usage |

Verify the command-execution option in the installed release with `nxc ssh --help`.

---

## 10. Linux User and Privilege Context

Understanding the remote account is an important part of SSH assessment.

A successful login does not necessarily provide administrative privileges.

### 10.1 Identify User and Group Information

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "id"
```

Example output:

```text
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser)
```

Illustrative output only.

### 10.2 Check Whether the Account Is Root

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "id -u"
```

Typical interpretation:

| UID | Meaning |
|---:|---|
| 0 | Root |
| Greater than 0 | Non-root user |

### 10.3 Check Sudo Availability

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "command -v sudo"
```

This only checks whether the `sudo` executable is available in the command environment. It does not prove that the account is authorized to use it.

### 10.4 Inspect Current Groups

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "groups"
```

### Assessment Considerations

Record:

- Current username.
- UID and GID.
- Supplementary groups.
- Whether the account is root.
- Whether sudo is installed.
- Any access restrictions.

Do not attempt privilege escalation as part of this basic enumeration lab.

---

## 11. SSH Host Key Verification

SSH servers identify themselves through host keys.

The client can use these keys to detect unexpected server identity changes.

### Why Host Keys Matter

Host keys help protect against:

- Server impersonation.
- Man-in-the-middle attacks.
- Unexpected server identity changes.

### Known Hosts

SSH clients commonly maintain trusted host keys in:

```text
~/.ssh/known_hosts
```

### Security Considerations

- Verify host keys through a trusted channel.
- Investigate unexpected host key changes.
- Do not blindly accept unknown host keys in production.
- Avoid disabling host key verification as a routine workaround.

### Assessment Questions

1. Is the server identity verified?
2. Is the host key trusted?
3. Has the key changed unexpectedly?
4. Are obsolete host keys removed?
5. Is host key management documented?

---

## 12. SSH Key Management

Public-key authentication is widely used in Linux infrastructure.

### Key Pair Structure

```text
SSH Key Pair
    |
    +---- Private Key
    |       |
    |       +---- Stored securely on client
    |
    +---- Public Key
            |
            +---- Authorized on SSH server
```

### Common Files

| File | Description |
|---|---|
| `id_ed25519` | Common Ed25519 private-key filename |
| `id_ed25519.pub` | Corresponding public key |
| `id_rsa` | RSA private-key filename |
| `id_rsa.pub` | Corresponding public key |
| `authorized_keys` | Authorized public keys for an account |
| `known_hosts` | Previously trusted SSH host keys |
| `config` | Client-side SSH configuration |

These are common filenames, not mandatory names.

### Private-Key Protection

Recommended practices:

- Restrict access to private-key files.
- Use passphrases where appropriate.
- Rotate compromised keys.
- Remove unused authorized keys.
- Avoid sharing private keys between unrelated users.
- Store keys in approved secret-management systems.

### NetExec Key Authentication

Inspect the installed SSH options:

```bash
nxc ssh --help
```

If the installed release provides a private-key argument, follow its documented syntax.

Record the option name and accepted key format in your lab notes.

---

## 13. SSH Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | SSH service unavailable | Check the SSH daemon |
| Timeout | Firewall or routing issue | Verify network connectivity |
| Authentication failed | Incorrect credentials | Verify authorized lab credentials |
| Permission denied | Account not permitted | Review SSH access configuration |
| Custom port failure | Incorrect port | Verify the configured listener |
| Private-key authentication fails | Incorrect key or format | Inspect key configuration |
| Host key warning | Server identity changed | Verify the host key |
| Command execution fails | Remote command or shell restriction | Review account configuration |
| Module unavailable | No compatible module listed | Check the installed version |
| Command option rejected | Unsupported option or syntax | Inspect protocol help |

### Diagnostic Commands

```bash
nxc ssh --help
```

```bash
nc -vz <authorized_target> 22
```

```bash
ssh -v <lab_username>@<authorized_target>
```

The OpenSSH verbose command can help diagnose connection and authentication problems independently of NetExec.

### Troubleshooting Workflow

```text
Connection Failure
       |
       v
Check Target and Port
       |
       v
Check SSH Service
       |
       v
Check Authentication Method
       |
       v
Check Account Authorization
       |
       v
Check Command Execution
       |
       v
Document the Root Cause
```

---

## 14. SSH Security Recommendations

| Risk | Recommended Action |
|---|---|
| SSH exposed to unnecessary networks | Restrict access through firewall rules |
| Weak passwords | Enforce strong authentication policies |
| Unprotected private keys | Apply strict file permissions and secret management |
| Unused SSH accounts | Disable or remove unnecessary accounts |
| Excessive root login access | Restrict direct root login |
| Unnecessary password authentication | Evaluate key-based authentication |
| Untrusted host keys | Verify host identity |
| Excessive sudo privileges | Apply least privilege |
| Outdated SSH software | Maintain supported software versions |
| Unrestricted SSH access | Apply network segmentation and access controls |

### Assessment Principles

1. Verify the target is in scope.
2. Use authorized credentials.
3. Prefer harmless read-only commands.
4. Do not attempt privilege escalation.
5. Protect private keys.
6. Verify host identity.
7. Review account permissions separately from authentication.
8. Record evidence and remediation recommendations.

---

## 15. Practical Exercises

All exercises must be performed against an isolated Linux lab or explicitly authorized targets.

### Exercise 01 — Identify SSH Service

**Objective:** Check whether the default SSH port is reachable.

```bash
nc -vz <authorized_target> 22
```

Record:

```text
Target:
Port:
Connection Status:
SSH Banner:
Notes:
```

### Exercise 02 — Inspect SSH Protocol Options

**Objective:** Understand the installed NetExec SSH options.

```bash
nxc ssh --help
```

Record:

- Authentication options.
- Port configuration.
- Key-related options.
- Command execution options.
- Module-related options.

### Exercise 03 — Discover SSH Modules

**Objective:** Identify available SSH modules.

```bash
nxc ssh -L
```

Record:

```text
NetExec Version:
Module Count:
Module Names:
Available Options:
Observations:
```

If no modules are listed, record that result.

### Exercise 04 — Test Authorized Authentication

**Objective:** Verify an authorized lab account.

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

Record:

- Authentication result.
- Target hostname.
- Account name.
- SSH port.
- Additional status information.

### Exercise 05 — Verify Remote Identity

**Objective:** Identify the authenticated Linux user.

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami"
```

Record the returned identity.

### Exercise 06 — Identify the Operating System

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "cat /etc/os-release"
```

Record:

- Distribution name.
- Distribution version.
- Relevant identification information.

### Exercise 07 — Inspect User Permissions

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "id"
```

Record:

- UID.
- GID.
- Supplementary groups.
- Privilege context.

### Exercise 08 — Inspect System Information

```bash
nxc ssh <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "uname -a"
```

Record:

- Kernel name.
- Kernel version.
- Architecture.
- Host information.

### Exercise 09 — Inspect a Module

Select a module discovered in Exercise 03.

```bash
nxc ssh -M <module_name> --options
```

Document:

- Module purpose.
- Required options.
- Permission requirements.
- Potential side effects.
- Whether the module is suitable for the lab.

Do not execute modules that perform unapproved changes.

### Exercise 10 — Build an SSH Inventory

| Category | Result |
|---|---|
| Target | |
| Hostname | |
| SSH Port | |
| SSH Service | |
| Authentication Method | |
| Authentication Result | |
| Username | |
| UID | |
| GID | |
| Groups | |
| Operating System | |
| Kernel Version | |
| Module Availability | |
| Access Limitations | |

---

## 16. SSH Assessment Report

Use the following template to document your findings.

```markdown
# SSH Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target:
- Scope:
- Assessor:

## Service Discovery

- SSH Port:
- Service Status:
- SSH Banner:
- SSH Software:
- Custom Port:

## Authentication

- Username:
- Authentication Method:
- Authentication Result:
- Host Key Verification:
- Additional Status:

## Module Discovery

- Module Listing:
- Available Modules:
- Module Inspected:
- Module Options:
- Potential Side Effects:

## Remote System Information

- Hostname:
- Operating System:
- Distribution Version:
- Kernel Version:
- Architecture:

## Account Information

- Username:
- UID:
- GID:
- Supplementary Groups:
- Root Account:
- Sudo Availability:

## Command Execution

| Command | Purpose | Result |
|---|---|---|
| whoami | Current identity | |
| hostname | Host identification | |
| id | User and group information | |
| uname -a | System information | |
| cat /etc/os-release | Distribution information | |

## Findings

### Finding 01

- Observation:
- Evidence:
- Security Impact:
- Recommendation:

## Limitations

- Network Restrictions:
- Authentication Restrictions:
- Account Restrictions:
- Module Limitations:

## Conclusion

Summarize SSH availability, authentication, account permissions,
remote system information, and security observations.
```

---

## 17. Quick Reference

| Task | Command |
|---|---|
| Check version | `nxc --version` |
| SSH help | `nxc ssh --help` |
| Basic connection | `nxc ssh <target>` |
| Password authentication | `nxc ssh <target> -u <user> -p '<pass>'` |
| Custom port | `nxc ssh <target> -u <user> -p '<pass>' --port <port>` |
| List modules | `nxc ssh -L` |
| Inspect module | `nxc ssh -M <module> --options` |
| Execute module | `nxc ssh <target> -u <user> -p '<pass>' -M <module>` |
| Check identity | `-x "whoami"` |
| Check hostname | `-x "hostname"` |
| Check user groups | `-x "id"` |
| Check operating system | `-x "cat /etc/os-release"` |
| Check kernel | `-x "uname -a"` |
| Check SSH port | `nc -vz <target> 22` |
| OpenSSH diagnostics | `ssh -v <user>@<target>` |

---

## 18. Lab Completion Checklist

```text
[ ] Understand SSH fundamentals.
[ ] Understand SSH client and server architecture.
[ ] Identify the default SSH port.
[ ] Check SSH service availability.
[ ] Inspect the SSH service banner.
[ ] Display NetExec SSH help.
[ ] Understand password authentication.
[ ] Understand public-key authentication.
[ ] Understand private-key protection.
[ ] Test authorized SSH authentication.
[ ] Discover available SSH modules.
[ ] Inspect a module's options.
[ ] Distinguish modules from protocol functionality.
[ ] Execute a harmless remote command.
[ ] Identify the remote Linux user.
[ ] Inspect user and group information.
[ ] Identify the operating system.
[ ] Understand host key verification.
[ ] Document assessment results.
[ ] Complete the knowledge check.
```

---

## 19. Knowledge Check

1. What is SSH?
2. Which TCP port is commonly used by SSH?
3. What is the purpose of the SSH server daemon?
4. What is the difference between password and public-key authentication?
5. What is a private key?
6. Why should private keys be protected?
7. What is the purpose of `known_hosts`?
8. Which NetExec protocol selector is used for SSH?
9. How do you display SSH protocol help?
10. How do you list available SSH modules?
11. Does an empty module list mean SSH is unsupported?
12. What is the difference between authentication and authorization?
13. What does `whoami` reveal?
14. What does the Linux `id` command display?
15. What does UID 0 represent?
16. Does the availability of `sudo` prove that a user has sudo privileges?
17. Why is host key verification important?
18. Why should remote command execution be restricted?
19. What should be inspected before executing an SSH module?
20. What information belongs in an SSH assessment report?

---

## 20. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Modules](https://www.netexec.wiki/getting-started/using-modules)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [OpenSSH Manual Pages](https://www.openssh.com/manual.html)
- [OpenSSH Project](https://www.openssh.com/)
- [Ubuntu — OpenSSH Server Documentation](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
- [Red Hat — Configuring OpenSSH](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)

---

**Lab 15 Complete — SSH Modules**

**Next Lab:** `16_RDP_Modules.md`

The next lab introduces Remote Desktop Protocol (RDP), including Windows remote desktop connectivity, authentication checks, module discovery, and basic remote access assessment.