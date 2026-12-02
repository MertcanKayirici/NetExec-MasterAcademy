# 19 - SSH Protocol

> **NetExec Master Academy — Course 19**

---

## 1. Introduction

Secure Shell (SSH) is a cryptographic network protocol used to establish secure connections between computers over an unsecured network.

SSH is widely used for remote system administration, command execution, file transfers, and secure communication.

It is commonly found on Linux and Unix-like systems, but it is also available on Windows through OpenSSH.

SSH provides:

- Encrypted remote communication
- Password-based authentication
- Public-key authentication
- Remote command execution
- Secure file transfers
- Server identity verification

NetExec supports SSH as one of its remote authentication and management protocols.

This lesson explains SSH fundamentals, architecture, authentication methods, host keys, network communication, and how NetExec interacts with SSH services.

All commands in this lesson are intended for authorized environments and isolated training labs.

---

## 2. What Is SSH?

SSH is a client-server protocol that establishes an encrypted communication channel between two systems.

It replaces older insecure remote access protocols such as Telnet.

SSH is commonly used for:

- Connecting to remote Linux servers
- Managing Unix-based systems
- Executing remote commands
- Transferring files
- Creating secure tunnels
- Automating administrative operations

### 2.1 Main Characteristics

| Characteristic | Description |
|---|---|
| Protocol | Secure Shell |
| Default Port | TCP 22 |
| Architecture | Client-server |
| Encryption | Supported |
| Authentication | Password and public key |
| Common Implementations | OpenSSH, Dropbear |

### 2.2 SSH Communication

A simplified SSH communication process:

```text
+----------------------+
|      SSH Client      |
+----------------------+
           |
           | TCP Connection
           |
           v
+----------------------+
|      SSH Server      |
+----------------------+
           |
           v
+----------------------+
|    Authentication   |
+----------------------+
           |
           v
+----------------------+
|   Secure Session     |
+----------------------+
           |
           v
+----------------------+
| Remote Operations    |
+----------------------+
```

The client establishes a connection, verifies the server identity, negotiates cryptographic parameters, and authenticates the user.

After successful authentication, the client can perform permitted remote operations.

---

## 3. SSH Architecture

SSH uses multiple protocol components to provide secure communication.

The SSH architecture is commonly divided into three protocol layers.

### 3.1 Transport Layer Protocol

The transport layer establishes a secure communication channel.

Its responsibilities include:

- Server authentication
- Key exchange
- Encryption negotiation
- Data integrity
- Optional compression

The transport layer protects communication against interception and modification.

### 3.2 User Authentication Protocol

The user authentication layer verifies the identity of the client user.

Common authentication methods include:

- Password authentication
- Public-key authentication
- Host-based authentication
- Keyboard-interactive authentication

The server determines which methods are available and permitted.

### 3.3 Connection Protocol

The connection protocol manages multiple logical channels over an established SSH connection.

These channels can support:

- Interactive terminal sessions
- Remote command execution
- Port forwarding
- File transfer subsystems

### 3.4 SSH Protocol Layers

```text
+-----------------------------+
|     SSH Connection Layer    |
|                             |
| Shell / Commands / Channels |
+-----------------------------+
|   SSH User Authentication   |
+-----------------------------+
|    SSH Transport Layer      |
+-----------------------------+
|          TCP/IP             |
+-----------------------------+
```

Each layer has a specific responsibility within the SSH communication process.

---

## 4. SSH Network Communication

SSH normally operates over TCP.

### 4.1 Default SSH Port

The default SSH port is:

```text
22/TCP
```

SSH servers can also be configured to listen on custom ports.

Example:

```text
Default:
192.0.2.10:22

Custom:
192.0.2.10:2222
```

Changing the default port does not replace the need for proper authentication and security controls.

### 4.2 SSH Connection Structure

A typical SSH endpoint uses the following format:

```text
ssh://<username>@<hostname>:<port>
```

Example:

```text
ssh://lab_user@192.0.2.10:22
```

### 4.3 SSH Server Identification

SSH servers provide an identification string during connection establishment.

Example:

```text
SSH-2.0-OpenSSH_9.2
```

This identifies the SSH protocol version and implementation information advertised by the server.

The banner can provide useful service information, but it should not be treated as definitive proof of the installed software version.

---

## 5. SSH Encryption and Key Exchange

SSH protects communication by negotiating cryptographic algorithms and establishing shared session keys.

### 5.1 Key Exchange

Key exchange allows the client and server to establish shared secret material without directly transmitting the resulting session key.

Common key exchange algorithms include:

- Curve25519-based exchange
- Diffie-Hellman key exchange
- Elliptic-curve Diffie-Hellman

The algorithms available depend on the SSH implementation and configuration.

### 5.2 Encryption Algorithms

After key exchange, SSH uses negotiated encryption algorithms to protect session traffic.

Examples include:

- AES
- ChaCha20

The selected algorithms depend on client and server compatibility and security configuration.

### 5.3 Data Integrity

SSH protects transmitted data against unauthorized modification.

Modern SSH implementations commonly use authenticated encryption or separate integrity mechanisms.

### 5.4 Security Negotiation

The client and server negotiate compatible algorithms during connection establishment.

Administrators should disable obsolete cryptographic algorithms and maintain supported SSH implementations.

---

## 6. SSH Authentication

SSH supports several authentication methods.

The server configuration determines which methods are available.

### 6.1 Password Authentication

Password authentication uses a username and password to verify the client identity.

Example:

```text
Username: lab_user
Password: <lab_password>
```

The client submits the password through the encrypted SSH connection.

Password authentication is simple to configure but requires strong password policies and appropriate access controls.

### 6.2 Public-Key Authentication

Public-key authentication uses a cryptographic key pair.

The key pair consists of:

| Key | Description |
|---|---|
| Private Key | Kept securely by the client |
| Public Key | Installed or authorized on the server |

The private key must remain secret.

The public key can be distributed to systems that should accept the corresponding identity.

### 6.3 Authentication Process

```text
+----------------------+
|     SSH Client       |
+----------------------+
           |
           | Authentication Request
           |
           v
+----------------------+
|     SSH Server       |
+----------------------+
           |
           v
+----------------------+
| Public Key Check     |
+----------------------+
           |
           v
+----------------------+
| Signature Validation |
+----------------------+
           |
           v
+----------------------+
| Authentication Result|
+----------------------+
```

The server verifies that the client can prove possession of the corresponding private key.

The private key itself is not sent to the server.

### 6.4 Passphrase-Protected Keys

A private key can be protected with a passphrase.

The passphrase protects the private key file at rest.

It is different from the account password used to authenticate to the remote server.

### 6.5 SSH Agent

An SSH agent can manage private keys and assist with authentication.

It allows users to use loaded keys without repeatedly entering their passphrases.

The use of SSH agents depends on client configuration and application support.

---

## 7. SSH Host Keys

SSH host keys are used to identify the server.

They allow clients to verify that they are connecting to the expected server.

### 7.1 Host Key Purpose

Host keys help protect against server impersonation and man-in-the-middle attacks.

The server presents its host key during connection establishment.

The client can compare the presented key with a previously trusted key.

### 7.2 known_hosts

SSH clients commonly store trusted server host keys in a file named:

```text
~/.ssh/known_hosts
```

This file contains previously encountered server identities.

### 7.3 First Connection

During the first connection to a server, the client may ask the user to verify the server's host key fingerprint.

The fingerprint should be checked through a trusted channel before accepting the key.

### 7.4 Host Key Changes

A host key warning can occur when:

- The server was rebuilt.
- The SSH host key was regenerated.
- The target address now belongs to another system.
- The connection is being intercepted.

Do not automatically ignore host key warnings.

Investigate the reason for the change and verify the server identity.

---

## 8. SSH Server Configuration

SSH server behavior is controlled through configuration files and service settings.

### 8.1 OpenSSH Server Configuration

On many Linux systems, the main server configuration file is:

```text
/etc/ssh/sshd_config
```

Common configuration directives include:

| Directive | Description |
|---|---|
| Port | Defines the listening port |
| PermitRootLogin | Controls root login |
| PasswordAuthentication | Controls password authentication |
| PubkeyAuthentication | Controls public-key authentication |
| AllowUsers | Restricts permitted usernames |
| AllowGroups | Restricts permitted groups |
| MaxAuthTries | Controls authentication attempts |

The exact behavior can depend on the OpenSSH version and additional configuration files.

### 8.2 Checking SSH Service Status

On systems using systemd:

```bash
systemctl status ssh
```

Some distributions use the service name `sshd`:

```bash
systemctl status sshd
```

### 8.3 Checking Listening Ports

Example:

```bash
ss -tlnp
```

This displays TCP listening sockets and associated process information when permissions allow.

### 8.4 Checking SSH Configuration

OpenSSH provides a configuration validation mode:

```bash
sshd -t
```

This checks the server configuration for syntax errors.

Configuration changes should be tested before restarting the SSH service.

---

## 9. SSH in NetExec

NetExec supports SSH as a protocol for testing authentication and performing supported remote operations.

The protocol is selected with:

```bash
nxc ssh
```

NetExec SSH functionality includes:

- Testing SSH credentials
- Connecting to custom SSH ports
- Executing remote commands
- Uploading files
- Downloading files

The available functionality depends on the installed NetExec version and target configuration.

### 9.1 Checking SSH Options

To inspect the available SSH options:

```bash
nxc ssh --help
```

Always check the installed version's help output before using protocol-specific options.

### 9.2 General Command Structure

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc ssh 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

NetExec attempts to establish an SSH connection and authenticate using the supplied credentials.

### 9.3 Understanding Authentication Results

Example output:

```text
SSH         192.0.2.10  22  SERVER01  [*] SSH-2.0-OpenSSH_9.2
SSH         192.0.2.10  22  SERVER01  [+] lab_user:LabPassword123!
```

The first line provides SSH service information.

The second line indicates successful authentication.

### 9.4 Pwn3d Indicator

NetExec can display a `(Pwn3d!)` indicator for SSH authentication results.

For SSH, this indicator is associated with root access.

A successful login by a non-root user does not automatically mean that the account has root privileges.

---

## 10. SSH Authentication with NetExec

NetExec supports password-based SSH authentication.

### 10.1 Password Authentication

General command structure:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc ssh 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

The supplied username and password are tested against the SSH service.

### 10.2 Custom SSH Port

The `--port` option specifies a custom SSH port.

Example:

```bash
nxc ssh 192.0.2.10 --port 2222 -u lab_user -p 'LabPassword123!'
```

Use the actual listening port configured on the authorized target.

### 10.3 Private-Key Authentication

NetExec supports private-key authentication through the `--key-file` option.

General command structure:

```bash
nxc ssh <authorized_target> -u <lab_username> --key-file <private_key_path> -p '<passphrase>'
```

For a private key without a passphrase, an empty password argument may be required:

```bash
nxc ssh 192.0.2.10 -u lab_user --key-file ./lab_key -p ''
```

The private key must be accessible to the local NetExec process.

Protect private key files and never include private keys in shared repositories or assessment reports.

### 10.4 Authentication Methods Comparison

| Method | Description |
|---|---|
| Password | Authenticates with an account password |
| Private Key | Uses a private key to prove identity |
| Passphrase-Protected Key | Uses a passphrase to unlock a private key |
| SSH Agent | Provides access to loaded keys when supported by the client |

---

## 11. SSH vs Other Remote Access Protocols

SSH is one of several technologies used for remote administration.

| Protocol | Common Port | Main Purpose |
|---|---:|---|
| SSH | 22 | Secure remote shell |
| Telnet | 23 | Unencrypted remote terminal |
| RDP | 3389 | Remote graphical desktop |
| WinRM | 5985 / 5986 | Windows remote management |
| SMB | 445 | File and resource sharing |

### 11.1 SSH vs Telnet

SSH encrypts communication.

Traditional Telnet does not provide equivalent transport encryption.

For remote administration, SSH is generally preferred over Telnet.

### 11.2 SSH vs RDP

SSH provides command-line and channel-based remote access.

RDP provides graphical desktop access.

### 11.3 SSH vs WinRM

SSH is widely used across Unix-like and other systems.

WinRM is integrated with Windows remote management and PowerShell Remoting.

Both can provide remote command execution, but their architectures and authentication mechanisms differ.

---

## 12. Common Errors and Troubleshooting

SSH connections can fail for several reasons.

| Error or Situation | Possible Explanation |
|---|---|
| Connection refused | SSH service is unavailable or port is incorrect |
| Connection timeout | Firewall or network connectivity issue |
| Permission denied | Invalid credentials or authentication method |
| Host key verification failed | Server identity does not match the trusted key |
| No matching algorithm | Client and server have incompatible algorithm configurations |
| Private key error | Invalid key format or inaccessible key file |
| Authentication method unavailable | Server does not permit the requested method |

### 12.1 Connection Refused

Check whether the SSH server is running and listening on the expected port.

Default port:

```text
22/TCP
```

### 12.2 Permission Denied

Verify:

- Username
- Password
- Private key
- Key passphrase
- Server authentication settings
- Account access restrictions

### 12.3 Host Key Verification Failure

Verify the server identity through a trusted channel.

Do not remove or replace trusted host key entries without understanding why the key changed.

### 12.4 Private Key Errors

Check:

- File path
- File permissions
- Key format
- Passphrase
- Compatibility with the installed NetExec version

### 12.5 Network Problems

Verify that:

- The target is reachable.
- The SSH service is running.
- The configured port is correct.
- Firewall rules permit the connection.

---

## 13. Security Considerations

SSH is an important remote administration service and should be configured securely.

### 13.1 Authentication Security

Recommended practices include:

- Prefer public-key authentication where appropriate.
- Use strong passwords when password authentication is enabled.
- Protect private keys with passphrases.
- Restrict access to authorized accounts.
- Disable unused authentication methods.

### 13.2 Root Access

Direct root login should be restricted according to administrative requirements.

Use dedicated administrative accounts and controlled privilege escalation where appropriate.

### 13.3 Host Key Verification

Always verify server host keys through a trusted mechanism.

Unexpected host key changes should be investigated.

### 13.4 Network Restrictions

Restrict SSH access to authorized networks and management systems.

Avoid unnecessary exposure of SSH services to untrusted networks.

### 13.5 Logging and Monitoring

SSH authentication and connection activity should be monitored.

Common Linux log locations include:

```text
/var/log/auth.log
/var/log/secure
```

The exact location depends on the operating system and logging configuration.

### 13.6 Private Key Protection

Private keys are sensitive authentication material.

Recommended practices:

- Store private keys securely.
- Use appropriate file permissions.
- Avoid committing keys to Git repositories.
- Rotate keys when exposure is suspected.
- Remove access for users who no longer require it.

---

## 14. Practical Exercises

Complete the following exercises in an authorized SSH lab.

### Exercise 1 — Identify SSH Ports

Identify the default SSH port.

Explain why an SSH server may listen on a custom port.

### Exercise 2 — Inspect the SSH Service

On a Linux lab system, run:

```bash
systemctl status ssh
```

If the service name differs, check:

```bash
systemctl status sshd
```

Record the service status.

### Exercise 3 — Inspect SSH Configuration

Review:

```text
/etc/ssh/sshd_config
```

Identify the configured:

- Port
- PasswordAuthentication
- PubkeyAuthentication
- PermitRootLogin

### Exercise 4 — Inspect Listening Ports

Run:

```bash
ss -tlnp
```

Identify whether the SSH service is listening.

### Exercise 5 — Test SSH Authentication

Use an authorized lab account:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Target address
- SSH port
- Server banner
- Authentication result

### Exercise 6 — Test a Custom Port

Use the configured lab SSH port:

```bash
nxc ssh <authorized_target> --port <lab_ssh_port> -u <lab_username> -p <lab_password>
```

Compare the result with the default-port connection.

### Exercise 7 — Inspect Private-Key Authentication

Use a dedicated lab private key:

```bash
nxc ssh <authorized_target> -u <lab_username> --key-file <private_key_path> -p '<key_passphrase>'
```

Explain the difference between the account password and the private-key passphrase.

### Exercise 8 — Verify Host Key Behavior

Connect to a lab SSH server using a standard SSH client.

Observe how the client handles a previously unknown server host key.

Explain why host key verification is important.

---

## 15. Knowledge Check

**1. What is SSH primarily used for?**

A) Database management  
B) Secure remote access  
C) File indexing  
D) Network routing  

**2. What is the default SSH TCP port?**

A) 21  
B) 22  
C) 23  
D) 445  

**3. Which SSH component handles user authentication?**

A) Transport Layer Protocol  
B) User Authentication Protocol  
C) Connection Protocol  
D) TCP Layer  

**4. What is the purpose of an SSH host key?**

A) Encrypt database records  
B) Identify the SSH server  
C) Store user passwords  
D) Assign IP addresses  

**5. Which file commonly stores trusted SSH server host keys?**

A) `/etc/passwd`  
B) `~/.ssh/known_hosts`  
C) `/etc/hosts`  
D) `~/.ssh/config`  

**6. Which NetExec option specifies a custom SSH port?**

A) `--port`  
B) `--shares`  
C) `--users`  
D) `--exec-method`  

**7. Which NetExec option specifies a private key file?**

A) `--key-file`  
B) `--certificate`  
C) `--hash`  
D) `--module`  

**8. What does `(Pwn3d!)` indicate for SSH in NetExec?**

A) The account is a domain administrator  
B) The account has root access  
C) The server has no firewall  
D) The SSH port is encrypted  

---

## 16. Key Takeaways

In this lesson, you learned:

- What Secure Shell is.
- How SSH client-server communication works.
- The three main SSH protocol layers.
- The default SSH TCP port.
- How SSH establishes encrypted communication.
- Password-based and public-key authentication.
- The difference between private keys and public keys.
- The purpose of SSH host keys and `known_hosts`.
- How OpenSSH server configuration works.
- How NetExec interacts with SSH services.
- How to authenticate using passwords and private keys.
- How to specify custom SSH ports.
- Common SSH connection and authentication problems.
- Important SSH security practices.

SSH is a fundamental remote access technology across modern infrastructure. Understanding its architecture, authentication, and server identity verification is essential for secure system administration and authorized security assessments.

---

## 17. Next Lesson

In the next lesson, we will study **RDP and Other Protocols**.

Topics will include:

- Remote Desktop Protocol fundamentals
- RDP architecture
- Default RDP port
- RDP authentication
- Network Level Authentication
- NetExec RDP protocol
- Overview of additional NetExec protocols
- Protocol selection and security considerations

---

## 18. References

- [NetExec — SSH Protocol](https://www.netexec.wiki/ssh-protocol)
- [NetExec — SSH Authentication](https://www.netexec.wiki/ssh-protocol/authentication)
- [NetExec — SSH Command Execution](https://www.netexec.wiki/ssh-protocol/command-execution)
- [NetExec — SSH File Transfers](https://www.netexec.wiki/ssh-protocol/get-and-put-files)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [OpenSSH — Manual Pages](https://www.openssh.com/manual.html)
- [OpenBSD — SSH Protocol Specifications](https://www.openssh.com/specs.html)
- [Microsoft Learn — Get Started with OpenSSH Server for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
- [Microsoft Learn — OpenSSH Firewall Troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/troubleshoot-openssh-windows-firewall-port22)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>