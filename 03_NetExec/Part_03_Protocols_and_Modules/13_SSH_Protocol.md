# 13. SSH Protocol

## 1. Overview

Secure Shell (SSH) is a network protocol used to establish secure remote connections between computers.

It provides encrypted communication over an otherwise untrusted network.

SSH is commonly used for:

- Remote server administration.
- Secure command execution.
- Remote terminal access.
- Secure file transfers.
- Automated system management.
- Network device administration.
- Secure tunneling.

SSH is widely used in Linux and Unix environments, but it is also available on Windows systems.

From a security assessment perspective, SSH is important because valid credentials or authorized private keys may provide remote access to a system.

NetExec includes an SSH implementation that supports connectivity testing, authentication, command execution, and additional remote operations.

This lesson explains SSH architecture, connection establishment, authentication, cryptographic keys, host verification, and NetExec integration.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what SSH is and why it is used.
- Understand the SSH client-server architecture.
- Identify the default SSH port.
- Understand the three major SSH protocol components.
- Explain SSH key exchange.
- Distinguish server host keys from user authentication keys.
- Understand password and public-key authentication.
- Explain the SSH connection lifecycle.
- Understand host key verification.
- Identify common SSH security risks.
- Use NetExec to assess SSH services in an authorized lab.

## 3. What Is SSH?

SSH stands for **Secure Shell**.

It is a cryptographic network protocol designed for secure remote login and other network services.

SSH provides three important security properties:

1. Confidentiality.
2. Integrity.
3. Authentication.

### 3.1 Confidentiality

Confidentiality protects transmitted information from unauthorized parties.

SSH encrypts communication after the secure transport has been established.

This prevents passive observers from reading the contents of the session.

### 3.2 Integrity

Integrity helps ensure that transmitted data has not been modified during communication.

SSH uses cryptographic integrity protection as part of its transport protocol.

### 3.3 Authentication

Authentication verifies the identity of the communicating parties.

SSH uses two distinct authentication concepts:

- Server authentication: The client verifies the SSH server.
- User authentication: The server verifies the connecting user.

These processes serve different purposes.

## 4. SSH Client-Server Architecture

SSH follows a client-server architecture.

The client initiates a connection to an SSH server.

The server listens for incoming connections and processes authentication requests.

```text id="5p0xqv"
                  SSH CLIENT
                       |
                       |
                 TCP CONNECTION
                       |
                       v
                  SSH SERVER
                       |
                       |
               PROTOCOL NEGOTIATION
                       |
                       v
                 KEY EXCHANGE
                       |
                       v
             USER AUTHENTICATION
                       |
                       v
                SECURE SESSION
                       |
                       v
              REMOTE OPERATIONS
```

### 4.1 SSH Client

The SSH client initiates connections.

Common SSH clients include:

- OpenSSH.
- PuTTY.
- Windows OpenSSH Client.
- Paramiko-based applications.

A typical Linux connection:

```bash
ssh <lab_username>@<authorized_target>
```

### 4.2 SSH Server

The SSH server accepts incoming connections.

On OpenSSH systems, the server component is commonly called `sshd`.

It is responsible for:

- Accepting connections.
- Negotiating cryptographic algorithms.
- Presenting its host key.
- Authenticating users.
- Creating sessions.
- Processing authorized requests.

### 4.3 SSH Network Port

SSH commonly uses TCP port `22`.

| Port | Protocol | Purpose |
|---|---|---|
| TCP 22 | SSH | Standard SSH communication |

Administrators can configure SSH to listen on a different port.

For example:

```text
SSH Server: 192.0.2.10
Port: 2222
```

A custom port does not change the SSH protocol itself.

## 5. SSH Protocol Architecture

SSH Protocol Version 2 consists of three major components.

These components work together to establish and maintain secure communication.

### 5.1 Transport Layer Protocol

The transport layer provides:

- Server authentication.
- Confidentiality.
- Integrity.
- Key exchange.
- Cryptographic algorithm negotiation.

It establishes the secure communication channel.

### 5.2 User Authentication Protocol

The user authentication protocol verifies the identity of the connecting user.

Supported authentication methods may include:

- Password authentication.
- Public-key authentication.
- Keyboard-interactive authentication.
- Host-based authentication.
- GSSAPI-based authentication.

The available methods depend on client and server configuration.

### 5.3 Connection Protocol

The connection protocol manages logical communication channels inside the encrypted SSH connection.

It supports operations such as:

- Interactive terminal sessions.
- Remote command execution.
- Port forwarding.
- Subsystem requests.
- Multiple logical channels.

### 5.4 Three-Component Overview

```text id="g7h3l0"
                SSH PROTOCOL
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      TRANSPORT    USER AUTH   CONNECTION
        LAYER      PROTOCOL     PROTOCOL
          |           |           |
          v           v           v
      Encryption   Identity    Sessions
      Integrity    Verification Channels
      Key Exchange Credentials  Forwarding
      Host Auth
```

Understanding these components helps explain why SSH can securely support several different remote operations through one connection.

## 6. SSH Connection Establishment

An SSH connection involves multiple stages.

A simplified SSH connection lifecycle:

```text id="2g0p1e"
                 SSH CLIENT
                      |
                      v
                TCP CONNECTION
                      |
                      v
             VERSION IDENTIFICATION
                      |
                      v
             ALGORITHM NEGOTIATION
                      |
                      v
                KEY EXCHANGE
                      |
                      v
             SERVER HOST KEY CHECK
                      |
                      v
            ENCRYPTED TRANSPORT READY
                      |
                      v
             USER AUTHENTICATION
                      |
                      v
               CHANNEL REQUEST
                      |
                      v
                REMOTE SESSION
```

### 6.1 TCP Connection

The client establishes a TCP connection to the SSH server.

The default destination port is TCP 22.

### 6.2 Version Identification

The client and server exchange identification strings.

An example server identification string:

```text
SSH-2.0-OpenSSH_9.6
```

This indicates the SSH protocol version and may include server implementation information.

The implementation banner can provide useful service identification information.

However, a banner alone does not reliably establish the exact software version or patch status.

### 6.3 Algorithm Negotiation

The client and server negotiate supported cryptographic algorithms.

These include:

- Key exchange algorithms.
- Host key algorithms.
- Encryption algorithms.
- Message authentication algorithms.
- Compression algorithms.

The selected algorithms determine how the secure transport is established.

### 6.4 Key Exchange

The client and server perform a key exchange.

This establishes shared cryptographic session material.

The private session keys are not simply transmitted across the network.

### 6.5 Host Verification

The client verifies the server's host key.

This helps ensure that the client is communicating with the expected server.

### 6.6 User Authentication

After establishing the secure transport, the client authenticates the user.

The authentication mechanism depends on the server's configuration.

### 6.7 Session Establishment

After successful authentication, the client can request a session.

Examples include:

- Interactive shell.
- Remote command.
- File transfer subsystem.
- Port forwarding.

## 7. SSH Cryptography

SSH uses multiple cryptographic mechanisms.

Each mechanism has a specific responsibility.

### 7.1 Asymmetric Cryptography

Asymmetric cryptography uses a key pair:

- Public key.
- Private key.

The public key can be shared.

The private key must remain secret.

SSH uses public-key cryptography in server authentication and user authentication mechanisms.

### 7.2 Symmetric Encryption

Symmetric encryption uses a shared secret key to encrypt and decrypt data.

After key exchange, SSH commonly uses symmetric encryption for session communication.

Examples of encryption algorithms supported by modern SSH implementations may include:

- AES-128-CTR.
- AES-256-CTR.
- AES-GCM.
- ChaCha20-Poly1305.

The exact available algorithms depend on the SSH implementation and its configuration.

### 7.3 Key Exchange

Key exchange allows the client and server to establish shared session secrets.

Common modern key exchange approaches include:

- Curve25519-based key exchange.
- Diffie-Hellman.
- Elliptic Curve Diffie-Hellman.

### 7.4 Message Integrity

SSH protects message integrity using authenticated encryption or separate message authentication mechanisms, depending on the negotiated algorithms.

The purpose is to detect unauthorized modification of transmitted data.

## 8. SSH Host Keys

A host key identifies an SSH server.

It is used by clients to verify the server's identity.

Host keys are different from user authentication keys.

### 8.1 Server Host Key

The server holds a private host key.

The corresponding public key is presented during the SSH connection process.

The client uses this information to verify the server.

### 8.2 Known Hosts

OpenSSH stores previously accepted server host keys in a known-hosts file.

Common locations:

```text
~/.ssh/known_hosts
```

System-wide:

```text
/etc/ssh/ssh_known_hosts
```

When connecting to a server for the first time, the client may ask the user to verify its host key fingerprint.

### 8.3 Host Key Verification

Example:

```text
The authenticity of host '192.0.2.10' can't be established.

ED25519 key fingerprint is SHA256:...
```

The user should verify the fingerprint through a trusted source before accepting it.

### 8.4 Host Key Changes

If a server's host key changes, the client may display a warning.

Possible explanations include:

- The server was reinstalled.
- Host keys were regenerated.
- The server was replaced.
- The connection is being intercepted.
- DNS or network routing points to a different system.

A host key warning should not be ignored without investigation.

## 9. SSH Authentication

SSH supports multiple user authentication mechanisms.

The two most commonly discussed methods are:

1. Password authentication.
2. Public-key authentication.

### 9.1 Password Authentication

Password authentication uses a username and password.

Example:

```bash
ssh <lab_username>@<authorized_target>
```

The server evaluates the supplied credentials.

Advantages:

- Simple to configure.
- Easy for interactive access.
- Compatible with many SSH clients.

Security considerations:

- Weak passwords can be guessed.
- Password reuse increases risk.
- Password-based access may be targeted by automated login attempts.

### 9.2 Public-Key Authentication

Public-key authentication uses a public/private key pair.

The client proves possession of the private key without sending the private key to the server.

The server checks whether the corresponding public key is authorized for the account.

Typical files:

```text
~/.ssh/
├── id_ed25519
├── id_ed25519.pub
└── authorized_keys
```

- `id_ed25519`: Private key.
- `id_ed25519.pub`: Public key.
- `authorized_keys`: Public keys permitted to authenticate to the account.

### 9.3 Public-Key Authentication Process

```text id="m5gk70"
                  SSH CLIENT
                       |
                       v
              REQUEST PUBLIC-KEY
                AUTHENTICATION
                       |
                       v
                  SSH SERVER
                       |
                       v
             CHECK AUTHORIZED KEYS
                       |
                       v
             CHALLENGE / SIGNATURE
                 VERIFICATION
                       |
              +--------+--------+
              |                 |
              v                 v
           SUCCESS            FAILURE
              |                 |
              v                 v
         SSH SESSION          REJECT
```

The client proves possession of the private key through a cryptographic signature.

The private key is not transmitted to the server.

### 9.4 Generate an SSH Key Pair

A modern example using Ed25519:

```bash
ssh-keygen -t ed25519 -C "lab-user"
```

The command generates a public/private key pair.

Protect the private key with an appropriate passphrase.

### 9.5 Install a Public Key

On systems using OpenSSH, the public key can be installed into the user's authorized keys file.

A common utility is:

```bash
ssh-copy-id <lab_username>@<authorized_target>
```

This operation requires an authorized account and appropriate access to the target.

### 9.6 Connect Using a Private Key

```bash
ssh -i ~/.ssh/id_ed25519 <lab_username>@<authorized_target>
```

The `-i` option specifies the identity file.

### 9.7 Password vs. Public-Key Authentication

| Feature | Password | Public Key |
|---|---|---|
| Authentication Material | Password | Key pair |
| Private Key Required | No | Yes |
| Password Guessing Exposure | Possible | Not applicable to the key itself |
| Key Management | Password management | Key generation and distribution |
| Automation | Possible | Commonly used |
| Passphrase Protection | Not applicable to key | Can protect private key |

Public-key authentication is generally preferred for automated and administrative access when keys are properly managed.

## 10. SSH Sessions and Channels

SSH supports multiple logical channels within one encrypted connection.

A channel represents a particular type of communication.

Examples:

- Interactive terminal.
- Remote command.
- File transfer.
- Port forwarding.

### 10.1 Interactive Shell

An interactive shell provides a remote terminal.

Example:

```bash
ssh <lab_username>@<authorized_target>
```

The user can interact with the remote system through the terminal.

### 10.2 Remote Command Execution

SSH can execute a command without opening an interactive shell.

Example:

```bash
ssh <lab_username>@<authorized_target> "hostname"
```

The command is executed on the remote system, and the output is returned to the client.

### 10.3 File Transfer

SSH supports secure file transfer through related protocols and utilities.

Common tools include:

- SCP.
- SFTP.

Example using SCP:

```bash
scp local.txt <lab_username>@<authorized_target>:/tmp/
```

This copies a local file to the authorized remote system.

## 11. SSH Security Considerations

SSH is designed to provide secure remote communication.

However, insecure configuration and weak credential management can still expose systems.

### 11.1 Weak Passwords

Weak passwords can increase the risk of unauthorized access.

Recommendations:

- Enforce strong passwords.
- Use unique credentials.
- Prefer public-key authentication where appropriate.
- Monitor authentication failures.

### 11.2 Root Login

Allowing direct root login can increase the impact of credential compromise.

Recommendation:

- Disable direct root login where practical.
- Use named administrative accounts.
- Apply privilege escalation through controlled mechanisms.
- Monitor privileged access.

### 11.3 Weak Cryptographic Algorithms

Older SSH configurations may allow outdated algorithms.

Recommendations:

- Disable obsolete algorithms.
- Use supported modern cryptographic algorithms.
- Keep SSH implementations updated.
- Review server cryptographic configuration.

### 11.4 Private Key Exposure

A compromised private key may allow unauthorized access to systems where its public key is trusted.

Recommendations:

- Protect private keys.
- Use passphrases.
- Restrict key permissions.
- Rotate compromised keys.
- Remove unused public keys from authorized_keys.

### 11.5 Host Key Verification

Ignoring host key warnings can expose users to impersonation and man-in-the-middle attacks.

Recommendations:

- Verify fingerprints.
- Maintain known-hosts information.
- Investigate unexpected host key changes.
- Avoid disabling host verification in normal administrative workflows.

### 11.6 Excessive SSH Access

Unnecessary SSH access increases the attack surface.

Recommendations:

- Restrict SSH to trusted networks.
- Apply firewall rules.
- Limit allowed users.
- Monitor access logs.
- Review authorized keys regularly.

## 12. How NetExec Interacts with SSH

NetExec provides an SSH-specific implementation.

The implementation is located in:

```text
nxc/
└── protocols/
    └── ssh.py
```

The SSH implementation supports operations such as:

- SSH service identification.
- Authentication testing.
- Password-based authentication.
- Private-key authentication.
- Remote command execution.
- File transfer operations.
- Sudo permission checks.

The standard command structure is:

```bash
nxc ssh <authorized_target> [options]
```

### 12.1 View SSH Options

```bash
nxc ssh --help
```

This displays the available SSH-specific options.

### 12.2 Basic SSH Connection

```bash
nxc ssh <authorized_target>
```

This attempts to communicate with the SSH service.

The output may include an SSH server identification banner.

### 12.3 Test Password Authentication

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

This attempts to authenticate using the supplied credentials.

### 12.4 Specify a Custom Port

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --port 2222
```

Use the actual configured SSH port of the authorized lab system.

### 12.5 Authenticate Using a Private Key

```bash
nxc ssh <authorized_target> -u <lab_username> --key-file <lab_private_key>
```

This specifies a private-key file for authentication.

If the private key is protected with a passphrase, the corresponding passphrase option may be required.

Check the installed version's help output for the exact supported syntax.

### 12.6 Execute a Remote Command

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

This requests remote command execution.

Another example:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

The returned output helps identify the account context used for execution.

### 12.7 Check Sudo Permissions

NetExec provides an SSH sudo-checking option.

Example:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --sudo-check
```

This checks whether the authenticated account has sudo-related privileges.

The result depends on the target configuration and the selected checking method.

### 12.8 File Operations

NetExec supports SSH file transfer operations.

Upload a lab file:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --put-file ./lab.txt /tmp/lab.txt
```

Download a permitted remote file:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --get-file /tmp/lab.txt ./lab-copy.txt
```

Only transfer files explicitly included in the authorized exercise.

## 13. NetExec SSH Assessment Workflow

A structured SSH assessment can follow these stages:

```text id="p8y0a5"
                TARGET SYSTEM
                      |
                      v
               IDENTIFY SSH SERVICE
                      |
                      v
                CHECK SSH PORT
                      |
                      v
             REVIEW SERVER BANNER
                      |
                      v
              TEST AUTHENTICATION
                      |
                      v
              VERIFY ACCOUNT ACCESS
                      |
                      v
          VALIDATE AUTHORIZED COMMAND
                      |
                      v
              REVIEW SUDO ACCESS
                      |
                      v
              DOCUMENT RESULTS
```

Each stage provides different information.

| Stage | Objective |
|---|---|
| Service Identification | Identify the SSH service |
| Port Check | Determine the listening port |
| Banner Review | Collect available implementation information |
| Authentication | Verify supplied credentials |
| Account Validation | Identify the remote account |
| Command Validation | Confirm authorized execution |
| Sudo Review | Understand privilege configuration |
| Reporting | Document findings |

## 14. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify an SSH Service

Run:

```bash
nxc ssh <authorized_target>
```

Record:

1. Whether the SSH service is reachable.
2. The listening port.
3. The server identification banner.
4. Any connection errors.

### Exercise 2 — Test Password Authentication

Run:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

- Whether authentication succeeds.
- The authenticated account.
- Whether remote execution capability is indicated.
- Any returned server information.

### Exercise 3 — Test Public-Key Authentication

Generate a key pair:

```bash
ssh-keygen -t ed25519 -C "lab-user"
```

Install the public key on the lab server.

Then test authentication using:

```bash
nxc ssh <authorized_target> -u <lab_username> --key-file <lab_private_key>
```

Document:

- Whether key authentication succeeds.
- Whether the private key requires a passphrase.
- Whether the server accepts the key.

### Exercise 4 — Execute a Remote Command

Run:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> -x "hostname"
```

Then:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> -x "whoami"
```

Compare the results.

Explain why the account identity matters when evaluating remote command execution.

### Exercise 5 — Review Sudo Permissions

Run:

```bash
nxc ssh <authorized_target> -u <lab_username> -p <lab_password> --sudo-check
```

Document:

- Whether sudo access is detected.
- Whether additional authentication is required.
- Which privilege configuration is relevant.

### Exercise 6 — Inspect SSH Server Configuration

On the authorized Linux lab server, inspect:

```bash
sudo sshd -T
```

Review the effective SSH server configuration.

Pay particular attention to:

- `port`
- `permitrootlogin`
- `passwordauthentication`
- `pubkeyauthentication`
- `allowusers`
- `maxauthtries`

Record the security implications of the configuration.

### Exercise 7 — Prepare an SSH Security Report

Create a short report containing:

- SSH service information.
- Listening port.
- Server identification.
- Authentication methods.
- Host key verification status.
- Account permissions.
- Sudo configuration.
- Security recommendations.

## 15. Knowledge Check

### Question 1

What does SSH stand for?

A. Secure Shell  
B. Server Security Handler  
C. System Session Host  
D. Secure Service Hub  

### Question 2

Which TCP port is commonly used by SSH?

A. 21  
B. 22  
C. 445  
D. 5985  

### Question 3

How many major components make up the SSH Protocol Version 2 architecture?

A. One  
B. Two  
C. Three  
D. Five  

### Question 4

What is the primary purpose of the SSH Transport Layer Protocol?

A. Database management  
B. Secure transport, server authentication, confidentiality, and integrity  
C. User account creation  
D. File system management  

### Question 5

What is an SSH host key used for?

A. Identifying and verifying the SSH server  
B. Storing database passwords  
C. Creating user accounts  
D. Encrypting files at rest  

### Question 6

Which file commonly stores OpenSSH user public keys permitted for login?

A. `/etc/passwd`  
B. `~/.ssh/authorized_keys`  
C. `/etc/hosts`  
D. `~/.bashrc`  

### Question 7

Which file commonly stores previously accepted SSH server host keys?

A. `~/.ssh/known_hosts`  
B. `~/.ssh/id_rsa`  
C. `/etc/shadow`  
D. `/etc/fstab`  

### Question 8

Which command generates an Ed25519 SSH key pair?

A. `ssh-keygen -t ed25519`  
B. `ssh-connect -t ed25519`  
C. `ssh-auth --generate`  
D. `ssh-server --key`  

### Question 9

Which NetExec option specifies a private-key file for SSH authentication?

A. `--key-file`  
B. `--shares`  
C. `--groups`  
D. `--local-auth`  

### Question 10

Which NetExec option checks sudo-related privileges over SSH?

A. `--sudo-check`  
B. `--users`  
C. `--port-check`  
D. `--query`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | A |
| 9 | A |
| 10 | A |

## 16. Key Takeaways

- SSH is a secure protocol for remote access and network communication.
- SSH commonly uses TCP port 22.
- SSH Protocol Version 2 has three major components: Transport Layer, User Authentication, and Connection Protocol.
- The transport layer establishes secure communication.
- Host keys help clients verify SSH servers.
- User authentication verifies the connecting account.
- SSH supports password and public-key authentication.
- Public-key authentication uses a public/private key pair.
- The private key must remain protected.
- SSH supports interactive sessions, remote command execution, and file transfer.
- NetExec can test SSH authentication and perform authorized remote operations.
- SSH security depends on correct authentication, key management, cryptographic configuration, and access controls.

## 17. Next Lesson

**Lesson 14 — RDP Protocol**

In the next lesson, we will examine Remote Desktop Protocol (RDP).

Topics will include:

- RDP fundamentals.
- Client-server architecture.
- Default network ports.
- Remote desktop sessions.
- Authentication.
- Network Level Authentication.
- Encryption and security.
- NetExec's RDP implementation.

## 18. References

1. NetExec Official Documentation — SSH Protocol  
   https://www.netexec.wiki/ssh-protocol

2. NetExec Official Documentation — SSH Authentication  
   https://www.netexec.wiki/ssh-protocol/authentication

3. NetExec Official Documentation — SSH Command Execution  
   https://www.netexec.wiki/ssh-protocol/command-execution

4. NetExec Official GitHub Repository — SSH Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ssh.py

5. NetExec Official Documentation — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

6. RFC 4251 — The Secure Shell (SSH) Protocol Architecture  
   https://www.rfc-editor.org/rfc/rfc4251

7. RFC 4252 — The Secure Shell (SSH) Authentication Protocol  
   https://www.rfc-editor.org/rfc/rfc4252

8. RFC 4253 — The Secure Shell (SSH) Transport Layer Protocol  
   https://www.rfc-editor.org/rfc/rfc4253

9. RFC 4254 — The Secure Shell (SSH) Connection Protocol  
   https://www.rfc-editor.org/rfc/rfc4254

10. OpenSSH — Specifications  
    https://www.openssh.org/specs.html

11. OpenBSD — OpenSSH Client Manual  
    https://man.openbsd.org/ssh

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>