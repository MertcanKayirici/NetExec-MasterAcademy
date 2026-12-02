# 50. SSH Connection Lab

**Part:** Part 05 — Practical Labs  
**Module:** SSH Connection  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** Secure Shell (SSH)  
**Environment:** Authorized Linux and Unix Lab

---

## 1. Overview

Secure Shell (SSH) is a cryptographic network protocol used to establish secure remote connections between computers.

It is commonly used to administer Linux and Unix-based systems.

SSH provides:

- Encrypted remote sessions.
- User authentication.
- Remote command execution.
- Secure file transfer capabilities through related tools and protocols.
- Port forwarding and tunneling.

NetExec supports SSH connectivity and authentication testing through its `ssh` protocol.

In this lesson, we will explore SSH connectivity, password authentication, private-key authentication, custom ports, and permission assessment.

**Authorization requirement:** Perform all exercises only against systems you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of SSH.
2. Identify the default SSH port.
3. Understand SSH client-server communication.
4. Understand password-based authentication.
5. Understand public-key authentication.
6. Test SSH connectivity using NetExec.
7. Authenticate using an approved password.
8. Authenticate using an approved private key.
9. Specify a custom SSH port.
10. Interpret successful and unsuccessful authentication results.
11. Understand the distinction between SSH access and root privileges.
12. Identify basic SSH security configuration issues.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Target machine | Linux or Unix-based system |
| SSH service | OpenSSH or compatible SSH server |
| Network | Isolated lab network |
| Credentials | Approved lab account |
| Optional | Private SSH key |

### 3.2 Example Configuration

```text
Target:
IP: 192.168.56.40
Hostname: LINUX-SERVER01

SSH:
Default Port: 22

Lab Account:
Username: labuser
Password: <lab_password>

Private Key:
Path: ./lab_id_rsa
Passphrase: <key_passphrase>
```

These values are fictional examples.

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized SSH target |
| `<lab_username>` | Approved username |
| `<lab_password>` | Approved account password |
| `<ssh_port>` | SSH TCP port |
| `<private_key_path>` | Approved private-key file |
| `<key_passphrase>` | Private-key passphrase, if required |

---

## 4. Understanding SSH

### 4.1 What Is SSH?

SSH stands for Secure Shell.

It provides encrypted communication between a client and a remote server.

A typical SSH connection looks like this:

```text
Assessment Machine
        |
        | SSH Connection
        |
        v
SSH Server
        |
        v
Authentication
        |
        v
User Session
        |
        v
Remote System
```

The SSH server validates the client's authentication method before granting access.

### 4.2 SSH Client and Server

| Component | Role |
|---|---|
| SSH Client | Initiates the connection |
| SSH Server | Accepts and manages connections |
| SSH Key Pair | Supports public-key authentication |
| SSH Host Key | Helps the client verify the server's identity |

SSH uses cryptographic algorithms to protect the connection.

### 4.3 SSH Default Port

The default SSH TCP port is:

```text
22/TCP
```

However, administrators can configure SSH to listen on another port.

A custom port does not change the SSH protocol itself.

---

## 5. Understanding SSH Authentication

SSH supports multiple authentication methods.

Two common methods are password authentication and public-key authentication.

### 5.1 Password Authentication

The client authenticates using an account name and password.

Example:

```text
Username: labuser
Password: <lab_password>
```

The SSH server checks whether the account and password are valid and whether the account is permitted to log in through SSH.

Password authentication may be disabled by server policy.

### 5.2 Public-Key Authentication

Public-key authentication uses a cryptographic key pair.

The pair contains:

- Private key.
- Public key.

The private key remains with the client.

The public key is installed or authorized on the server.

Simplified structure:

```text
Client
  |
  +-- Private Key
  |
  +-- Authentication Request
          |
          v
      SSH Server
          |
          +-- Authorized Public Key
          |
          +-- Verification
          |
          v
      Authentication Result
```

The private key should never be shared with other users.

### 5.3 Password vs. Public-Key Authentication

| Feature | Password | Public Key |
|---|---|---|
| Authentication material | Password | Private key |
| Server configuration | Password authentication enabled | Public key authorized |
| Key pair required | No | Yes |
| Passphrase | Not applicable | Optional private-key protection |
| Common usage | Interactive access | Administrative and automated access |

A private-key passphrase protects the private key file. It is not the same as the remote account password.

---

## 6. Practical Exercise 1 — Verify NetExec

Check the installed version:

```bash
nxc --version
```

Display SSH-specific options:

```bash
nxc ssh --help
```

Identify:

- Username option.
- Password option.
- Private-key option.
- Port option.
- SSH timeout option.
- Sudo-check option.

Record the NetExec version used in your lab.

---

## 7. Practical Exercise 2 — Verify SSH Connectivity

Check whether the default SSH port is reachable:

```bash
nc -zv <authorized_target> 22
```

A successful connection indicates that TCP port 22 is reachable.

It does not prove that authentication will succeed.

### Check SSH Service Information

NetExec can identify the SSH service when connecting to an accessible SSH server:

```bash
nxc ssh <authorized_target>
```

Illustrative output:

```text
SSH  192.168.56.40  22  192.168.56.40
[*] SSH-2.0-OpenSSH_9.x
```

The server banner can provide information about the SSH implementation.

However, a banner alone does not prove that a particular version is vulnerable.

### Record Your Findings

| Field | Result |
|---|---|
| Target IP | |
| SSH port | |
| Port reachable | |
| SSH banner | |
| SSH server implementation | |

---

## 8. Practical Exercise 3 — Password Authentication

Use NetExec to test an approved SSH account.

Command:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Example:

```bash
nxc ssh 192.168.56.40 \
  -u labuser \
  -p '<lab_password>'
```

### Illustrative Successful Output

```text
SSH  192.168.56.40  22  192.168.56.40
[*] SSH-2.0-OpenSSH_9.x

SSH  192.168.56.40  22  192.168.56.40
[+] labuser:<redacted> - shell access!
```

The exact output depends on the NetExec version and target configuration.

### Understanding the Result

A successful authentication indicates that the server accepted the supplied credentials and granted SSH access.

It does not automatically mean that the account has root privileges.

---

## 9. Practical Exercise 4 — Custom SSH Port

SSH servers can use ports other than 22.

NetExec supports custom ports through `--port`.

Command:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --port <ssh_port>
```

Example:

```bash
nxc ssh 192.168.56.40 \
  -u labuser \
  -p '<lab_password>' \
  --port 2222
```

This example assumes the lab SSH server is configured to listen on TCP 2222.

### Why Use a Custom Port?

Administrators may change the default port for operational or network-management reasons.

However, changing the SSH port is not a substitute for:

- Strong authentication.
- Firewall restrictions.
- Key management.
- Access control.
- Security monitoring.

---

## 10. Practical Exercise 5 — Private-Key Authentication

NetExec supports private-key authentication using `--key-file`.

First, identify the approved private-key file:

```text
./lab_id_rsa
```

Use the key with NetExec:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<key_passphrase>' \
  --key-file <private_key_path>
```

If the private key has no passphrase, NetExec still requires the password argument. Supply an empty value:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '' \
  --key-file <private_key_path>
```

Example:

```bash
nxc ssh 192.168.56.40 \
  -u labuser \
  -p '' \
  --key-file ./lab_id_rsa
```

### Important Considerations

- The private key must be accessible to the assessment machine.
- The corresponding public key must be authorized on the target.
- A passphrase-protected private key requires its passphrase.
- The account must be permitted to use SSH.
- The private key must remain confidential.

Do not upload private keys to repositories or public file-sharing services.

---

## 11. Practical Exercise 6 — Understand SSH Timeouts

NetExec supports an SSH connection timeout through `--ssh-timeout`.

Example:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --ssh-timeout 20
```

The timeout controls how long the SSH connection attempt may wait.

A timeout can help when a lab system responds slowly.

It does not fix:

- Incorrect credentials.
- Firewall restrictions.
- Missing SSH listeners.
- Authentication policy problems.

---

## 12. Practical Exercise 7 — Understand Sudo Privileges

Successful SSH authentication does not automatically mean that a user can perform administrative operations.

Linux systems commonly use `sudo` to delegate administrative permissions.

NetExec provides a `--sudo-check` option for assessing sudo privileges.

Example:

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --sudo-check
```

The installed version's help output should be checked for the available `--sudo-check-method` values.

### Understanding Sudo

A Linux user may have:

- No sudo permissions.
- Limited sudo permissions.
- Permission to run specific administrative commands.
- Broad administrative permissions.

Do not equate SSH access with root access.

### Privilege Concepts

| Identity or Permission | Meaning |
|---|---|
| Regular user | Standard account |
| Sudo-enabled user | Can execute permitted commands with elevated privileges |
| Root | Full administrative identity on the Linux system |

The effective permissions depend on the server's sudo configuration.

---

## 13. Understanding SSH Results

NetExec output should be interpreted carefully.

| Output | Interpretation |
|---|---|
| SSH banner | Server responded and identified its SSH implementation |
| `[+]` | Authentication succeeded |
| `shell access!` | SSH session or shell access is available |
| Authentication failed | Credentials or authentication method were rejected |
| Connection timeout | Connection did not complete in time |
| Connection refused | No accepting listener or connection rejection |
| Permission denied | Authentication or access was denied |

### SSH Access vs. Root Access

Consider the following:

```text
Account: labuser
SSH Authentication: Successful
Sudo Access: Limited
Root Access: Not established
```

This account has SSH access, but it should not be described as a root account.

Always report the actual permissions observed.

---

## 14. Common SSH Configuration Issues

### 14.1 SSH Service Is Not Running

On the Linux lab target:

```bash
sudo systemctl status ssh
```

Some distributions use the service name `sshd`:

```bash
sudo systemctl status sshd
```

### 14.2 SSH Port Is Not Reachable

Check the configured listener:

```bash
sudo ss -tlnp | grep ssh
```

Possible causes:

- SSH service stopped.
- Incorrect port.
- Firewall restrictions.
- Incorrect network interface binding.

### 14.3 Password Authentication Is Disabled

An administrator can inspect the SSH server configuration:

```bash
sudo sshd -T | grep passwordauthentication
```

The effective configuration may be affected by included configuration files and policy settings.

### 14.4 Public-Key Authentication Fails

Possible causes:

- Incorrect private key.
- Corresponding public key is not authorized.
- Incorrect file permissions.
- Incorrect account.
- Key algorithm or server policy restrictions.
- Private-key passphrase mismatch.

Check the public-key configuration on the lab target.

### 14.5 Permission Denied

Possible causes:

- Incorrect credentials.
- Account not allowed to log in through SSH.
- Authentication method disabled.
- SSH access restricted by server policy.
- Account restrictions.

Verify the configuration with the lab administrator.

---

## 15. Security Considerations

SSH is an important administrative service and should be configured carefully.

Recommended practices:

1. Use strong authentication.
2. Prefer public-key authentication where appropriate.
3. Protect private keys with suitable permissions and passphrases.
4. Restrict SSH access through firewall rules.
5. Disable unused authentication methods.
6. Review privileged account access.
7. Apply least-privilege sudo policies.
8. Monitor authentication logs.
9. Keep OpenSSH updated.
10. Avoid exposing SSH unnecessarily to untrusted networks.
11. Protect credentials and private-key material.
12. Document authorized remote access.

Changing the default SSH port alone does not provide meaningful protection against weak authentication or vulnerable server configurations.

---

## 16. Practical Exercises

Complete the following tasks in your isolated Linux lab.

### Exercise 1 — Check SSH Connectivity

```bash
nc -zv <authorized_target> 22
```

Record whether TCP port 22 is reachable.

### Exercise 2 — Identify SSH Service

```bash
nxc ssh <authorized_target>
```

Record the server banner.

### Exercise 3 — Test Password Authentication

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

Record the authentication result.

### Exercise 4 — Test a Custom Port

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --port <ssh_port>
```

Record the result.

### Exercise 5 — Test Private-Key Authentication

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '' \
  --key-file <private_key_path>
```

Use this example only if the private key has no passphrase.

### Exercise 6 — Inspect Sudo Permissions

```bash
nxc ssh <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --sudo-check
```

Record the result without attempting privilege escalation.

### Exercise 7 — Prepare an SSH Assessment Report

Include:

- Target IP and hostname.
- SSH port.
- SSH banner.
- Authentication method.
- Authentication result.
- Shell access result.
- Sudo permission observations.
- Configuration issues.
- Security recommendations.

Never include plaintext passwords or private-key contents.

---

## 17. Knowledge Check

**Question 1**

What does SSH stand for?

A. Secure Shell  
B. System Service Handler  
C. Secure Server Host  
D. Shell Security Header

**Question 2**

Which TCP port is the default SSH port?

A. 21  
B. 22  
C. 80  
D. 445

**Question 3**

What is the purpose of an SSH private key?

A. It stores the server's public IP address.  
B. It is used as private authentication material.  
C. It replaces the SSH server.  
D. It disables encryption.

**Question 4**

Where is the corresponding public key commonly stored for user authentication?

A. In the user's authorized keys configuration on the server.  
B. In the system DNS records.  
C. In the firewall rules.  
D. In the SSH server banner.

**Question 5**

Which NetExec option specifies a private-key file?

A. `--port`  
B. `--key-file`  
C. `--ssh-timeout`  
D. `--sudo-check`

**Question 6**

Which option selects a custom SSH port?

A. `--port`  
B. `--key-file`  
C. `--sudo-check`  
D. `--domain`

**Question 7**

Does successful SSH authentication automatically mean the account has root privileges?

A. Yes.  
B. No.

**Question 8**

What does `--sudo-check` assess?

A. DNS configuration.  
B. Sudo permissions.  
C. SSH encryption algorithms.  
D. Network routing.

---

## 18. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | A | SSH means Secure Shell. |
| 2 | B | TCP 22 is the default SSH port. |
| 3 | B | The private key is private authentication material. |
| 4 | A | The server stores the authorized public key for the account. |
| 5 | B | `--key-file` specifies the private-key file. |
| 6 | A | `--port` selects the SSH port. |
| 7 | B | SSH access does not automatically imply root privileges. |
| 8 | B | `--sudo-check` assesses sudo permissions. |

---

## 19. Key Takeaways

1. SSH provides encrypted remote communication.
2. TCP 22 is the default SSH port.
3. NetExec uses `nxc ssh` for SSH connectivity.
4. Password authentication uses an account password.
5. Public-key authentication uses a cryptographic key pair.
6. `--key-file` specifies the private-key file.
7. NetExec requires the `-p` argument when using a private key, even when its value is empty.
8. `--port` specifies a custom SSH port.
9. `--ssh-timeout` controls connection timeout behavior.
10. `--sudo-check` assesses sudo privileges.
11. Successful SSH authentication does not automatically imply root access.
12. Private keys and credentials must be protected.

---

## 20. Next Lesson

**Lesson 51 — RDP Enumeration Lab**

In the next lesson, we will investigate Remote Desktop Protocol (RDP).

Topics will include:

- RDP fundamentals.
- Default RDP port.
- RDP service discovery.
- Authentication testing.
- NetExec RDP usage.
- Remote desktop access interpretation.
- Common RDP connection failures.
- RDP security considerations.

---

## 21. References

1. NetExec Official Wiki — SSH Authentication  
   https://www.netexec.wiki/ssh-protocol/authentication

2. NetExec Official Wiki — SSH Protocol  
   https://www.netexec.wiki/ssh-protocol

3. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

4. NetExec Official Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

5. NetExec GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

6. OpenSSH Manual — sshd  
   https://man.openbsd.org/sshd

7. OpenSSH Manual — sshd_config  
   https://man.openbsd.org/sshd_config

8. OpenSSH Manual — ssh  
   https://man.openbsd.org/ssh

---

**NetExec Master Academy**  
*Understand Remote Access. Verify Identity. Assess Responsibly.*