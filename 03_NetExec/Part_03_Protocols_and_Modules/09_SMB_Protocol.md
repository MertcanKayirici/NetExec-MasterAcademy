# 09. SMB Protocol

## 1. Overview

Server Message Block (SMB) is a network communication protocol primarily used for sharing files, directories, printers, and other resources between systems.

SMB is especially important in Windows environments because it provides access to shared network resources and supports several Windows network operations.

NetExec includes an extensive SMB implementation that allows security professionals to assess SMB services, review authentication behavior, enumerate shared resources, and collect information from authorized systems.

Understanding SMB is essential before studying NetExec's SMB enumeration and authentication capabilities.

This lesson focuses on SMB fundamentals, protocol versions, communication, authentication, shares, permissions, and security mechanisms.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what SMB is and how it works.
- Understand the client-server communication model.
- Identify important SMB versions and dialects.
- Understand common SMB ports.
- Explain the SMB connection lifecycle.
- Distinguish between authentication and authorization.
- Understand SMB shares and permissions.
- Explain SMB signing and encryption.
- Identify important SMB security considerations.
- Understand how NetExec interacts with SMB services.

## 3. What Is SMB?

SMB stands for **Server Message Block**.

It is a network protocol that allows clients to access resources provided by remote servers.

Common SMB resources include:

- Shared directories.
- Files.
- Printers.
- Named pipes.
- Other network services.

SMB follows a client-server communication model.

A client sends requests to an SMB server, and the server responds according to the requested operation and the client's permissions.

### 3.1 Client-Server Architecture

```text
                 SMB CLIENT
                     |
                     |
                SMB REQUEST
                     |
                     v
              NETWORK CONNECTION
                     |
                     v
                 SMB SERVER
                     |
                     |
              REQUEST PROCESSING
                     |
                     v
               SMB RESPONSE
                     |
                     v
                 SMB CLIENT
```

Example:

A user wants to access a shared directory on a Windows server.

1. The client establishes communication with the server.
2. The client and server negotiate an SMB dialect.
3. The client establishes an SMB session.
4. Authentication is performed when required.
5. The client connects to an available share.
6. The server evaluates access permissions.
7. The requested operation is processed.

The exact sequence depends on the SMB version, authentication configuration, and requested operation.

## 4. SMB Versions and Dialects

SMB has evolved through multiple versions.

Each version introduced improvements to performance, compatibility, and security.

A specific version of SMB is commonly referred to as a **dialect**.

The client and server negotiate a dialect that both systems support.

### 4.1 SMB1

SMB1 is the oldest major SMB generation.

It was designed for older network environments and has several security and performance limitations.

Characteristics:

- Legacy protocol generation.
- Limited security capabilities compared with modern SMB.
- Associated with older Windows environments.
- Vulnerable to several historical security problems.

SMB1 should generally be disabled unless a specific legacy requirement makes it necessary.

### 4.2 SMB2

SMB2 introduced major improvements over SMB1.

Characteristics:

- Reduced protocol overhead.
- Improved performance.
- Better request handling.
- Improved scalability.
- Stronger security mechanisms.

SMB2 is commonly associated with Windows Vista and Windows Server 2008 and later systems.

### 4.3 SMB3

SMB3 introduced additional performance and security improvements.

Important capabilities include:

- SMB encryption.
- Improved signing algorithms.
- SMB Multichannel.
- Improved availability.
- Better support for modern infrastructure.

SMB3 is used in modern Windows environments.

### 4.4 SMB 3.1.1

SMB 3.1.1 introduced additional security improvements.

Important features include:

- Pre-authentication integrity.
- Improved dialect negotiation security.
- Additional encryption and signing capabilities.

### 4.5 Version Comparison

| Version | General Characteristics |
|---|---|
| SMB1 | Legacy protocol with limited modern security |
| SMB2 | Improved performance and request handling |
| SMB3 | Encryption and additional performance features |
| SMB 3.1.1 | Enhanced negotiation and authentication protection |

The availability of a particular feature depends on the SMB dialect and the operating systems on both sides of the connection.

## 5. SMB Network Ports

SMB commonly uses TCP port `445`.

Historically, SMB also operated through NetBIOS over TCP/IP.

Important ports:

| Port | Protocol | Purpose |
|---|---|---|
| TCP 445 | SMB over TCP | Modern direct-hosted SMB |
| TCP 139 | NetBIOS Session Service | Legacy SMB transport |
| UDP 137 | NetBIOS Name Service | Name resolution |
| UDP 138 | NetBIOS Datagram Service | NetBIOS datagram communication |

Modern Windows environments generally use TCP port 445 for direct-hosted SMB.

### 5.1 Why Port 445 Matters

When assessing a Windows network, TCP port 445 is an important service to identify.

An accessible port does not automatically mean that authentication will succeed or that shared resources are accessible.

Different security controls can restrict SMB access.

### 5.2 Basic Service Identification

On an authorized lab machine, NetExec can be used to inspect SMB:

```bash
nxc smb <authorized_target>
```

This command attempts to communicate with the SMB service and collect available information.

## 6. SMB Communication Process

SMB communication involves several stages.

A simplified SMB2/SMB3 communication sequence is:

```text
             SMB CLIENT
                  |
                  v
           TCP CONNECTION
                  |
                  v
          DIALECT NEGOTIATION
                  |
                  v
            SESSION SETUP
                  |
                  v
            AUTHENTICATION
                  |
                  v
            TREE CONNECT
                  |
                  v
           SHARE ACCESS
                  |
                  v
          FILE OPERATIONS
                  |
                  v
          TREE DISCONNECT
                  |
                  v
           SESSION LOGOFF
```

Each stage has a specific purpose.

### 6.1 TCP Connection

The client establishes a network connection to the SMB server.

For direct-hosted SMB, the typical destination is TCP port 445.

### 6.2 Dialect Negotiation

The client and server determine which SMB dialect they can use.

For example:

- SMB 2.0.2.
- SMB 2.1.
- SMB 3.0.
- SMB 3.0.2.
- SMB 3.1.1.

The negotiated dialect determines which protocol capabilities are available.

### 6.3 Session Setup

The client establishes an SMB session.

The session setup process includes authentication-related communication.

### 6.4 Authentication

The server evaluates the authentication information supplied by the client.

Depending on the environment, this may involve NTLM or Kerberos authentication.

### 6.5 Tree Connect

After establishing a session, the client can connect to a shared resource.

SMB uses the concept of a tree connection to associate a session with a share.

For example:

```text
\\SERVER\SharedFolder
```

Here:

- `SERVER` is the server name.
- `SharedFolder` is the share name.

### 6.6 File Operations

After connecting to a share, the client can perform permitted operations.

Examples include:

- Listing directories.
- Reading files.
- Writing files.
- Creating directories.
- Deleting files.

The server evaluates permissions before allowing operations.

### 6.7 Session Cleanup

When communication is finished, the client can disconnect from the share and terminate the SMB session.

## 7. SMB Authentication

Authentication determines whether a user can establish an authenticated session with the SMB server.

SMB authentication is an important part of Windows network security.

Common authentication mechanisms include:

- NTLM.
- Kerberos.
- Guest access, where enabled.
- Other authentication configurations supported by the environment.

### 7.1 NTLM Authentication

NTLM is an authentication protocol used in Windows environments.

It uses a challenge-response mechanism.

A simplified representation:

```text
             SMB CLIENT
                  |
                  v
          Authentication Request
                  |
                  v
              SMB SERVER
                  |
                  v
               Challenge
                  |
                  v
             SMB CLIENT
                  |
                  v
          Challenge Response
                  |
                  v
              SMB SERVER
                  |
                  v
          Authentication Result
```

The password itself is not transmitted as plain text during the standard NTLM challenge-response process.

NTLM has security limitations compared with modern authentication approaches and should be evaluated in the context of the organization's security requirements.

### 7.2 Kerberos Authentication

Kerberos is a ticket-based authentication protocol commonly used in Active Directory environments.

It relies on a trusted Key Distribution Center (KDC).

A simplified representation:

```text
               CLIENT
                  |
                  v
                 KDC
                  |
                  v
           Ticket Granting Ticket
                  |
                  v
             Service Ticket
                  |
                  v
             SMB SERVER
                  |
                  v
          Authenticated Session
```

Kerberos reduces the need to send reusable passwords directly to individual services.

Its correct operation depends on factors such as domain configuration, DNS, time synchronization, and service principal names.

### 7.3 NTLM vs. Kerberos

| Feature | NTLM | Kerberos |
|---|---|---|
| Authentication Model | Challenge-response | Ticket-based |
| Main Environment | Windows | Active Directory |
| Central KDC | Not required | Required |
| Service Tickets | No | Yes |
| Mutual Authentication | Limited compared with Kerberos | Supported |
| Common Usage | Local and compatibility scenarios | Domain authentication |

The selected authentication method depends on the environment and the client's configuration.

## 8. SMB Shares

An SMB share is a resource made available to network clients.

Shares can represent:

- Directories.
- Disk volumes.
- Printer resources.
- Administrative resources.

A typical SMB share path looks like:

```text
\\SERVER\ShareName
```

### 8.1 Common Windows Shares

| Share | General Purpose |
|---|---|
| `C$` | Administrative access to the C: drive |
| `ADMIN$` | Administrative access to the Windows directory |
| `IPC$` | Inter-process communication |
| `SYSVOL` | Domain policy and script distribution |
| `NETLOGON` | Domain logon scripts and related resources |

Administrative shares are normally restricted to appropriately privileged accounts.

`SYSVOL` and `NETLOGON` are particularly important in Active Directory environments.

### 8.2 Share Enumeration

Share enumeration identifies the resources exposed by an SMB server.

With authorized lab credentials:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

The command requests information about accessible SMB shares.

The results depend on the account's permissions and the server configuration.

## 9. SMB Permissions

SMB access control determines which operations a user can perform on a shared resource.

Two permission layers are particularly important in Windows:

1. Share permissions.
2. NTFS permissions.

### 9.1 Share Permissions

Share permissions control access through the network share.

Common permission levels include:

| Permission | General Meaning |
|---|---|
| Read | View and read permitted content |
| Change | Read, create, modify, and delete content |
| Full Control | Includes the ability to change permissions |

### 9.2 NTFS Permissions

NTFS permissions are applied to files and directories on the underlying file system.

Common permissions include:

- Read.
- Write.
- Modify.
- Read and Execute.
- List Folder Contents.
- Full Control.

### 9.3 Effective Access

When a user accesses a file through SMB, both share permissions and NTFS permissions can affect the result.

A simplified rule:

```text
             SMB SHARE ACCESS
                    |
                    v
              SHARE PERMISSIONS
                    |
                    v
              NTFS PERMISSIONS
                    |
                    v
              EFFECTIVE ACCESS
```

For typical network access, the effective permissions are constrained by the permissions granted at both levels.

A user may have permission to connect to a share but still be unable to read or modify a specific file.

## 10. SMB Signing

SMB signing is a security mechanism that protects SMB messages against tampering.

It adds a cryptographic signature to SMB messages.

The signature is generated using session-related cryptographic material.

### 10.1 Why SMB Signing Matters

SMB signing helps provide:

- Message integrity.
- Protection against message modification.
- Protection against certain relay and man-in-the-middle scenarios.

A simplified representation:

```text
             SMB CLIENT
                  |
                  v
            Signed Message
                  |
                  v
              NETWORK
                  |
                  v
             SMB SERVER
                  |
                  v
          Signature Verification
                  |
          +-------+-------+
          |               |
          v               v
       Valid           Invalid
          |               |
          v               v
      Process         Reject or
      Message         Fail
```

### 10.2 SMB Signing and NetExec

NetExec can identify SMB signing requirements during SMB assessment.

Example:

```bash
nxc smb <authorized_target>
```

The output may indicate whether SMB signing is required.

This information is useful when evaluating SMB security configuration.

### 10.3 Security Considerations

SMB signing requirements can reduce exposure to certain relay attacks.

However, signing is not a replacement for:

- Strong authentication.
- Appropriate access controls.
- Network segmentation.
- Secure service configuration.

## 11. SMB Encryption

SMB encryption protects SMB data in transit.

It is available in SMB 3.0 and later.

Unlike signing, which protects message integrity, encryption protects the confidentiality of SMB data.

### 11.1 Signing vs. Encryption

| Feature | SMB Signing | SMB Encryption |
|---|---|---|
| Main Purpose | Integrity | Confidentiality |
| Detects Message Tampering | Yes | Provides integrity protection as part of authenticated encryption |
| Protects Data from Eavesdropping | No, not by itself | Yes |
| SMB Version | SMB 2.x and 3.x | SMB 3.0 and later |

Both features are important, but they solve different security problems.

### 11.2 Encryption Example

```text
              SMB CLIENT
                   |
                   v
             Encrypted Data
                   |
                   v
                NETWORK
                   |
                   v
              SMB SERVER
                   |
                   v
             Decryption
                   |
                   v
             Data Processing
```

Encryption helps prevent unauthorized parties from reading SMB traffic in transit.

## 12. SMB Security Risks

SMB is a critical service in many Windows networks.

Misconfiguration can expose sensitive information and increase the attack surface.

Important security concerns include:

### 12.1 SMB1 Enabled

Legacy SMB1 support can introduce unnecessary security risks.

Recommendation:

- Disable SMB1 where it is not required.
- Upgrade legacy systems.
- Monitor systems that still depend on SMB1.

### 12.2 Weak Authentication

Weak passwords and outdated authentication mechanisms can increase the risk of unauthorized access.

Recommendation:

- Enforce strong password policies.
- Prefer Kerberos where appropriate.
- Restrict legacy authentication.
- Monitor authentication failures.

### 12.3 Excessive Share Permissions

Overly permissive shares may expose sensitive files.

Recommendation:

- Review share permissions.
- Review NTFS permissions.
- Apply least privilege.
- Remove unnecessary access.

### 12.4 Guest Access

Guest access can expose resources without normal user authentication.

Recommendation:

- Disable guest access where unnecessary.
- Review anonymous and guest configurations.
- Monitor unexpected access.

### 12.5 SMB Signing Not Required

If signing is not required, certain network attack scenarios may become easier.

Recommendation:

- Require signing where appropriate.
- Evaluate compatibility requirements.
- Monitor signing configuration.

### 12.6 Unencrypted SMB Traffic

SMB signing does not encrypt data.

Sensitive SMB traffic may therefore remain readable to parties with access to the network traffic.

Recommendation:

- Enable SMB encryption for appropriate shares or connections.
- Protect network paths.
- Avoid exposing SMB to untrusted networks.

## 13. How NetExec Interacts with SMB

NetExec provides an SMB-specific implementation.

The implementation is located in:

```text
nxc/
└── protocols/
    └── smb.py
```

The SMB implementation handles protocol-specific functionality such as:

- Connection creation.
- Host information collection.
- Authentication.
- Share enumeration.
- Session-related operations.
- SMB-specific command handling.
- Module integration.

NetExec uses a common command structure:

```bash
nxc smb <authorized_target> [options]
```

### 13.1 Basic SMB Connection

```bash
nxc smb <authorized_target>
```

This attempts to connect to the SMB service and collect available information.

### 13.2 SMB Connection with Credentials

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

This attempts authentication using the supplied lab credentials.

### 13.3 SMB Help

```bash
nxc smb --help
```

This displays SMB-specific command-line options.

### 13.4 SMB Signing Assessment

```bash
nxc smb <authorized_target>
```

Review the returned information for the SMB signing status.

### 13.5 Share Enumeration

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

This requests information about available shares and the account's access.

## 14. SMB Architecture Summary

The following diagram connects the SMB concepts discussed in this lesson.

```text
                   NETEXEC
                      |
                      v
                 SMB Command
                      |
                      v
               SMB Implementation
                      |
                      v
                TCP Connection
                      |
                      v
             SMB Dialect Negotiation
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
               Share Permissions
                      |
                      v
                File Operations
                      |
                      v
               Result Processing
```

This illustrates how the network protocol and NetExec's implementation work together.

## 15. Practical Exercises

All exercises must be performed in an isolated environment or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify an SMB Service

Run:

```bash
nxc smb <authorized_target>
```

Record:

1. Whether the SMB service is reachable.
2. The server operating system information, if available.
3. The SMB dialect information, if reported.
4. Whether SMB signing is required.

### Exercise 2 — Review SMB Authentication

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Record:

1. Whether authentication succeeds.
2. Which account is being evaluated.
3. Whether administrative access is indicated.
4. What additional information is returned.

### Exercise 3 — Enumerate Shares

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

Record:

- Share names.
- Share types, if displayed.
- Read permissions.
- Write permissions.
- Shares that are inaccessible.

Do not access or modify files outside the approved lab exercise.

### Exercise 4 — Compare SMB Security Settings

Inspect the SMB configuration of your lab server.

Review:

- SMB1 availability.
- SMB2/SMB3 support.
- SMB signing requirements.
- SMB encryption settings.
- Guest access configuration.

Write a short report describing the security implications of each setting.

### Exercise 5 — Explain the SMB Lifecycle

Draw a diagram that includes:

1. TCP connection.
2. Dialect negotiation.
3. Session setup.
4. Authentication.
5. Tree connect.
6. Share access.
7. File operations.
8. Session cleanup.

Explain the responsibility of each stage.

## 16. Knowledge Check

### Question 1

What does SMB stand for?

A. Secure Management Bridge  
B. Server Message Block  
C. System Management Backend  
D. Shared Memory Bus  

### Question 2

Which TCP port is commonly used by modern direct-hosted SMB?

A. 22  
B. 80  
C. 445  
D. 3389  

### Question 3

What is an SMB dialect?

A. A specific version of the SMB protocol  
B. A Windows user account  
C. A type of firewall rule  
D. A network adapter  

### Question 4

Which SMB generation introduced encryption capabilities?

A. SMB1  
B. SMB2 only  
C. SMB3  
D. NetBIOS  

### Question 5

What is the purpose of SMB dialect negotiation?

A. To create Windows users  
B. To select a mutually supported SMB version  
C. To delete network shares  
D. To assign IP addresses  

### Question 6

What does an SMB tree connection represent?

A. A connection between an SMB session and a shared resource  
B. A DNS record  
C. A Windows process  
D. A database workspace  

### Question 7

What is the primary purpose of SMB signing?

A. Data compression  
B. Message integrity  
C. File encryption at rest  
D. Network address translation  

### Question 8

What is the primary purpose of SMB encryption?

A. Protecting data confidentiality in transit  
B. Creating user accounts  
C. Increasing password length  
D. Resolving DNS names  

### Question 9

Which permissions affect access to files through an SMB share?

A. Only DNS permissions  
B. Share permissions and NTFS permissions  
C. Only firewall permissions  
D. Only local administrator settings  

### Question 10

Which command requests SMB share enumeration?

A. `nxc ssh <authorized_target> --shares`  
B. `nxc smb <authorized_target> --shares`  
C. `nxc ldap <authorized_target> --shares`  
D. `nxc ftp <authorized_target> --shares`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

## 17. Key Takeaways

- SMB is a network protocol used for file and resource sharing.
- SMB follows a client-server communication model.
- Modern direct-hosted SMB commonly uses TCP port 445.
- SMB versions are represented by dialects.
- SMB2 and SMB3 introduced significant improvements over SMB1.
- SMB communication includes dialect negotiation, session setup, and tree connections.
- Authentication verifies the identity of the connecting user.
- Authorization determines which resources and operations are permitted.
- SMB shares expose network resources.
- Share permissions and NTFS permissions both affect effective access.
- SMB signing protects message integrity.
- SMB encryption protects data confidentiality in transit.
- NetExec provides an extensive SMB implementation for authorized assessments.

## 18. Next Lesson

**Lesson 10 — LDAP Protocol**

In the next lesson, we will examine LDAP in greater technical detail.

Topics will include:

- LDAP fundamentals.
- Directory services.
- LDAP communication.
- Distinguished Names.
- Directory structure.
- Authentication.
- Active Directory integration.
- NetExec's LDAP implementation.

## 19. References

1. NetExec Official Documentation — SMB Protocol  
   https://www.netexec.wiki/smb-protocol

2. NetExec Official Documentation — SMB Authentication  
   https://www.netexec.wiki/smb-protocol/authentication

3. NetExec Official Documentation — Enumerate Shares and Access  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access

4. NetExec Official GitHub Repository — SMB Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py

5. Microsoft Learn — Microsoft SMB Protocol and CIFS Protocol Overview  
   https://learn.microsoft.com/en-us/windows/desktop/FileIO/microsoft-smb-protocol-and-cifs-protocol-overview

6. Microsoft Learn — SMB Features in Windows and Windows Server  
   https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-feature-descriptions

7. Microsoft Learn — Overview of SMB Signing  
   https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/overview-server-message-block-signing

8. Microsoft Learn — SMB Protocol Authentication  
   https://learn.microsoft.com/en-us/windows/win32/fileio/microsoft-smb-protocol-authentication

9. Microsoft Learn — SMB File Services  
   https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/smb-file-services

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>