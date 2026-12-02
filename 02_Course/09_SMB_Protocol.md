# 09 - SMB Protocol

> **NetExec Master Academy — Course 09**

---

## 1. Introduction

SMB (Server Message Block) is a network communication protocol primarily used for sharing files, folders, printers, and other resources between systems.

SMB is widely used in Windows environments and plays an important role in Active Directory networks.

NetExec uses the SMB protocol to communicate with Windows systems and perform various assessment operations.

SMB can be used for:

- Identifying SMB-enabled hosts.
- Discovering shared folders.
- Accessing remote files and directories.
- Authenticating domain and local accounts.
- Enumerating Windows systems.
- Interacting with remote resources.
- Performing authorized security assessments.

General NetExec command structure:

```bash
nxc smb <target(s)> [options]
```

Example:

```bash
nxc smb <authorized_target>
```

Here, `<authorized_target>` represents a Windows system that you are explicitly authorized to assess.

**Lesson objective:** Understand the SMB protocol, its architecture, communication process, ports, dialects, and its role in NetExec.

---

## 2. What Is SMB?

SMB is a client-server protocol that allows systems to access shared resources over a network.

A client sends requests to an SMB server, and the server responds according to the requested operation and the client's permissions.

For example, a Windows workstation can access a shared folder located on another Windows server.

### Basic SMB Communication

```text
Client Computer
       |
       | SMB Request
       v
SMB Server
       |
       | Authentication
       v
Access Control
       |
       v
Shared Resource
       |
       | SMB Response
       v
Client Computer
```

### SMB Use Cases

| Use Case | Description |
|---|---|
| File Sharing | Accessing files over a network |
| Folder Sharing | Accessing remote directories |
| Printer Sharing | Using network printers |
| Authentication | Verifying user identity |
| Remote Resource Access | Interacting with shared resources |
| File Management | Reading, creating, and modifying files |

SMB is commonly used in Windows networks but is also supported by other operating systems.

---

## 3. SMB Ports

SMB commonly uses TCP port `445`.

Older SMB environments may also use NetBIOS over TCP/IP.

| Port | Protocol | Description |
|---|---|---|
| 445 | TCP | Direct-hosted SMB |
| 139 | TCP | SMB over NetBIOS Session Service |
| 137 | UDP | NetBIOS Name Service |
| 138 | UDP | NetBIOS Datagram Service |

### 3.1 TCP Port 445

Modern Windows environments commonly use TCP port `445` for SMB communication.

Example:

```text
Client
  |
  v
192.0.2.10:445
  |
  v
SMB Service
```

### 3.2 TCP Port 139

Older Windows networking environments may use TCP port `139`.

This port provides SMB communication over NetBIOS Session Service.

### 3.3 Checking SMB Connectivity

NetExec can be used to identify SMB-enabled hosts.

Example:

```bash
nxc smb <authorized_target>
```

The command attempts to establish an SMB connection to the specified target.

### Important Considerations

- TCP port `445` is the primary SMB port in modern Windows environments.
- TCP port `139` may be present in older configurations.
- A reachable port does not automatically mean authentication will succeed.
- Firewall rules can affect SMB connectivity.
- SMB should not be exposed unnecessarily to untrusted networks.

---

## 4. SMB Versions and Dialects

SMB has evolved through multiple versions.

Each version introduces changes to protocol functionality, security, and performance.

These versions are commonly referred to as SMB dialects.

### 4.1 SMB1

SMB1 is the oldest major SMB dialect.

It was widely used in older Windows environments.

However, SMB1 has significant security limitations and should generally be disabled unless a specific compatibility requirement exists.

### 4.2 SMB2

SMB2 introduced major improvements over SMB1.

These improvements include:

- Reduced protocol overhead.
- Improved performance.
- Better command structure.
- More efficient network communication.
- Improved scalability.

### 4.3 SMB3

SMB3 introduced additional security and performance improvements.

Important features include:

- SMB encryption.
- Improved security mechanisms.
- Multichannel support.
- Enhanced performance.
- Improved reliability.

### SMB Dialect Comparison

| SMB Version | Description | Security |
|---|---|---|
| SMB1 | Legacy protocol version | Outdated |
| SMB2 | Improved protocol architecture | Improved |
| SMB3 | Modern protocol with additional security features | Enhanced |

### Important Considerations

- SMB1 should be avoided when possible.
- SMB2 and SMB3 provide significant improvements over SMB1.
- The client and server negotiate a mutually supported dialect.
- The negotiated dialect depends on the capabilities and configuration of both systems.

---

## 5. SMB Architecture

SMB follows a client-server architecture.

The client requests access to a remote resource, while the server processes the request and returns a response.

### 5.1 SMB Client

The SMB client initiates communication.

Typical responsibilities include:

- Connecting to an SMB server.
- Negotiating an SMB dialect.
- Establishing a session.
- Requesting access to shares.
- Performing file operations.

### 5.2 SMB Server

The SMB server provides shared resources.

Typical responsibilities include:

- Accepting SMB connections.
- Negotiating protocol settings.
- Authenticating users.
- Enforcing access permissions.
- Providing access to shared resources.

### 5.3 SMB Shared Resources

A shared resource is a file, directory, or another resource made available over the network.

Examples:

```text
\\SERVER01\Shared
\\SERVER01\Documents
\\SERVER01\Public
```

The general UNC path format is:

```text
\\server_name\share_name
```

Where:

- `server_name`: Name of the remote system.
- `share_name`: Name of the shared resource.

### SMB Architecture Diagram

```text
+----------------------+
|      SMB Client      |
|                      |
|  Windows Workstation|
+----------+-----------+
           |
           | TCP 445
           |
           v
+----------------------+
|      SMB Server      |
|                      |
|  Authentication     |
|  Session Management |
|  Share Management   |
+----------+-----------+
           |
           v
+----------------------+
|   Shared Resources   |
|                      |
|  Files               |
|  Folders              |
|  Printers             |
+----------------------+
```

---

## 6. SMB Communication Process

Before a client can access an SMB share, several communication stages may occur.

The exact exchange depends on the SMB dialect, security configuration, and requested operation.

### 6.1 Connection Establishment

The client establishes a network connection to the SMB server.

Modern SMB commonly uses TCP port `445`.

### 6.2 Protocol Negotiation

The client and server negotiate an SMB dialect supported by both systems.

For example:

```text
Client SMB Capabilities
          |
          v
Server SMB Capabilities
          |
          v
Dialect Negotiation
          |
          v
Selected SMB Dialect
```

### 6.3 Session Setup

The client establishes an SMB session.

Authentication information is processed during this stage.

### 6.4 Tree Connect

After establishing a session, the client can connect to a shared resource.

This operation is known as a Tree Connect.

### 6.5 File Operations

Once access is granted, the client can perform permitted operations.

Examples include:

- Opening files.
- Reading files.
- Writing files.
- Creating directories.
- Listing directory contents.
- Closing file handles.

### Simplified SMB Communication Flow

```text
SMB Client
    |
    v
TCP Connection
    |
    v
Protocol Negotiation
    |
    v
Session Setup
    |
    v
Authentication
    |
    v
Tree Connect
    |
    v
File Operations
    |
    v
Session Termination
```

---

## 7. SMB Authentication and Authorization

Authentication and authorization are two important concepts in SMB.

### 7.1 Authentication

Authentication verifies the identity of a user or computer.

For example, a user may provide:

- Username and password.
- NTLM authentication material.
- Kerberos tickets.

### 7.2 Authorization

Authorization determines which resources the authenticated identity can access.

For example:

A user may successfully authenticate but still be unable to access a particular shared folder.

### Authentication vs Authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Determine permissions |
| Main Question | Who are you? | What can you access? |
| Example | Username and password | Read or write permission |
| Result | Authenticated identity | Granted or denied access |

### 7.3 Share Permissions

SMB shares can have different access permissions.

Common permission categories include:

| Permission | Description |
|---|---|
| READ | Allows reading accessible content |
| WRITE | Allows writing or modifying content |
| READ,WRITE | Allows both reading and writing |

The effective access to a resource can also depend on the underlying file-system permissions.

### Important Considerations

- Authentication success does not guarantee share access.
- Share permissions and file-system permissions both matter.
- Different accounts may have different access levels.
- Administrative privileges should not be assumed.

---

## 8. SMB Security Features

SMB includes several security mechanisms designed to protect network communication.

### 8.1 SMB Signing

SMB signing uses cryptographic signatures to help protect SMB messages against tampering.

It helps provide message integrity and protection against certain relay-related scenarios.

Whether signing is required depends on the server and client configuration.

### 8.2 SMB Encryption

SMB encryption protects SMB data in transit.

It is available in supported SMB dialects and configurations.

Encryption can help protect sensitive information exchanged between SMB clients and servers.

### 8.3 SMB Authentication Security

SMB supports authentication mechanisms such as NTLM and Kerberos.

The selected mechanism depends on the environment and configuration.

### 8.4 SMB Security Comparison

| Security Feature | Purpose |
|---|---|
| SMB Signing | Protects message integrity |
| SMB Encryption | Protects data in transit |
| NTLM | Challenge-response authentication |
| Kerberos | Ticket-based authentication |
| Access Control | Restricts resource access |

### Important Considerations

- Prefer modern SMB dialects.
- Disable SMB1 when it is not required.
- Require SMB signing according to security policy.
- Enable SMB encryption where appropriate.
- Restrict access to SMB services.
- Review share permissions regularly.

---

## 9. SMB in NetExec

NetExec provides an SMB protocol implementation for interacting with Windows systems.

The SMB protocol is selected using:

```bash
nxc smb <target(s)>
```

NetExec can use SMB for:

- Host identification.
- Authentication testing.
- Share enumeration.
- User enumeration.
- Group enumeration.
- Security configuration checks.
- Authorized remote operations.

### 9.1 Basic SMB Connection

Example:

```bash
nxc smb <authorized_target>
```

This command attempts to connect to the specified SMB service.

### 9.2 SMB with Credentials

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

This command attempts SMB authentication using the supplied laboratory credentials.

### 9.3 SMB Help

To display SMB-specific options:

```bash
nxc smb --help
```

This displays the options supported by the installed NetExec version.

### 9.4 Available SMB Modules

NetExec provides modules that extend SMB functionality.

To list available modules:

```bash
nxc smb -L
```

To inspect the options of a specific module:

```bash
nxc smb -M <module_name> --options
```

Module behavior and available options depend on the installed NetExec version.

### Important Considerations

- SMB functionality is selected through the `smb` protocol argument.
- Protocol-specific options may differ from global options.
- Not every SMB operation is available without authentication.
- Always check the installed version's help output.

---

## 10. SMB Output Information

NetExec can display information about an SMB-enabled target.

Example output structure:

```text
SMB  192.0.2.10  445  SERVER01  [*] Windows Server
```

The exact output depends on the target and the installed NetExec version.

Common information fields include:

| Field | Description |
|---|---|
| Protocol | Selected protocol |
| Address | Target IP address |
| Port | SMB service port |
| Hostname | Remote system name |
| Operating System | Detected operating system information |
| Domain | Domain information when available |
| Signing | SMB signing status |
| SMBv1 | SMB1 support status |

### Example Output

```text
SMB  192.0.2.10  445  SERVER01
[*] Windows Server
(name:SERVER01)
(domain:LAB)
(signing:True)
(SMBv1:False)
```

This is an illustrative output format. Actual fields and values can vary.

### Important Considerations

- SMB signing status provides information about the server's configuration.
- SMB1 status indicates whether the legacy dialect is supported.
- Detected operating system information may be incomplete.
- Output should be interpreted in the context of the target environment.

---

## 11. SMB vs Other Protocols

NetExec supports multiple network protocols.

Each protocol provides different capabilities and communicates with different services.

| Protocol | Common Port | Primary Purpose |
|---|---:|---|
| SMB | 445 | Windows file and resource sharing |
| LDAP | 389 | Directory services |
| LDAPS | 636 | Secure LDAP communication |
| WinRM | 5985 | Windows remote management |
| SSH | 22 | Secure remote shell |
| MSSQL | 1433 | Microsoft SQL Server |
| RDP | 3389 | Remote desktop access |
| FTP | 21 | File transfer |

### SMB vs LDAP

| SMB | LDAP |
|---|---|
| File and resource sharing | Directory information access |
| Commonly uses port 445 | Commonly uses port 389 |
| Provides access to shared resources | Provides access to directory objects |
| Can support remote operations | Primarily directory-focused |

### SMB vs WinRM

| SMB | WinRM |
|---|---|
| File and resource sharing | Remote management |
| Commonly uses port 445 | Commonly uses port 5985 |
| Supports share access | Supports remote command and management operations |
| Windows network service | Windows remote management service |

Understanding these differences helps select the correct protocol for an assessment.

---

## 12. Common SMB Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Connection refused | SMB service is unavailable or port is closed | Check TCP port 445 |
| Connection timeout | Network filtering or unreachable target | Check network connectivity |
| Authentication failed | Incorrect credentials | Verify username and password |
| Access denied | Insufficient permissions | Review account and share permissions |
| SMB dialect negotiation failed | Incompatible SMB versions or configuration | Review client and server dialect support |
| DNS resolution failed | Hostname cannot be resolved | Check DNS configuration |
| SMB signing issue | Signing configuration mismatch | Review SMB signing requirements |
| Share unavailable | Incorrect share name or inaccessible resource | Verify the share configuration |

### Troubleshooting Approach

```text
SMB Connection Error
        |
        v
Check Target Address
        |
        v
Check TCP Port 445
        |
        v
Check SMB Service
        |
        v
Check SMB Dialect
        |
        v
Check Authentication
        |
        v
Check Share Permissions
```

---

## 13. Practical Exercises

Perform these exercises only in your own authorized lab environment.

### Exercise 1 — Understanding SMB

Explain:

- What SMB is.
- Why Windows systems use SMB.
- What a client does.
- What a server does.

### Exercise 2 — SMB Ports

Identify the purpose of the following ports:

```text
445/TCP
139/TCP
137/UDP
138/UDP
```

Explain why TCP port `445` is commonly associated with modern SMB communication.

### Exercise 3 — SMB Versions

Compare the following SMB versions:

```text
SMB1
SMB2
SMB3
```

Explain why SMB1 is generally discouraged.

### Exercise 4 — SMB Communication

Describe the following communication stages:

1. Connection establishment.
2. Protocol negotiation.
3. Session setup.
4. Authentication.
5. Tree Connect.
6. File operations.

### Exercise 5 — Basic NetExec SMB Connection

Use the following command structure with an authorized laboratory target:

```bash
nxc smb <authorized_target>
```

Identify the information displayed in the output.

### Exercise 6 — SMB Help

Run:

```bash
nxc smb --help
```

Identify:

- Authentication options.
- Target-related options.
- Enumeration options.
- Module-related options.

### Exercise 7 — SMB Security

Explain the purpose of:

- SMB Signing.
- SMB Encryption.
- NTLM.
- Kerberos.

### Exercise 8 — Authentication vs Authorization

Explain why a successful SMB login does not automatically provide access to every shared resource.

---

## 14. Knowledge Check

1. What does SMB stand for?
2. What is the primary purpose of SMB?
3. Which TCP port is commonly used by modern SMB?
4. What is the difference between SMB1, SMB2, and SMB3?
5. What is the purpose of SMB dialect negotiation?
6. What is a UNC path?
7. What is the difference between authentication and authorization?
8. What is SMB Signing used for?
9. What is SMB Encryption used for?
10. Which NetExec command selects the SMB protocol?
11. Which command displays SMB-specific help?
12. Why should SMB1 generally be disabled?

---

## 15. Key Takeaways

After completing this lesson, you should be able to:

- Explain the purpose of the SMB protocol.
- Understand the SMB client-server architecture.
- Identify common SMB ports.
- Distinguish between SMB dialects.
- Understand the SMB communication process.
- Explain authentication and authorization.
- Understand SMB shares and UNC paths.
- Identify important SMB security features.
- Use NetExec to connect to an SMB service.
- Interpret basic SMB output information.
- Recognize common SMB connection problems.

---

## 16. Next Lesson

We have learned the fundamentals of the SMB protocol.

Now we will examine how NetExec can enumerate SMB-enabled systems and retrieve information about their configuration and available resources.

**Next:** `10_SMB_Enumeration.md`

---

## References

- [Microsoft Learn — Microsoft SMB Protocol and CIFS Protocol Overview](https://learn.microsoft.com/en-us/windows/desktop/FileIO/microsoft-smb-protocol-and-cifs-protocol-overview)
- [Microsoft Learn — SMB File Sharing Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [NetExec Wiki — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec Wiki — SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

---

&lt;p align="center"&gt;
  &lt;strong&gt;NETEXEC MASTER ACADEMY&lt;/strong&gt;&lt;br&gt;
  Learn • Enumerate • Assess • Improve
&lt;/p&gt;