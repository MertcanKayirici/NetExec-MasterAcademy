# 02 - What Is NetExec?

> **NetExec Master Academy — Part 01: Introduction**

---

## 1. Overview

NetExec is an open-source network security assessment framework that provides a unified interface for interacting with different network services.

It is designed to help security professionals perform authentication checks, information gathering, enumeration, and authorized remote operations across multiple systems.

NetExec combines protocol-specific functionality with a consistent command-line interface.

This allows users to interact with different services without having to use an entirely separate tool for every operation.

For example, NetExec can communicate with:

- SMB services on Windows systems.
- LDAP services in Active Directory environments.
- WinRM services for Windows remote management.
- MSSQL database services.
- SSH services on Linux and Unix systems.

Each protocol has its own implementation, available options, and operational capabilities.

NetExec should therefore be understood as a collection of protocol-specific capabilities exposed through a common command-line interface.

---

## 2. Learning Objectives

After completing this lesson, you will be able to:

- Define NetExec from a technical perspective.
- Understand its role as a network security assessment framework.
- Explain its protocol-based architecture.
- Identify its main functional components.
- Understand how targets and credentials are supplied.
- Distinguish protocols from modules.
- Understand the role of NetExec's database and workspace functionality.
- Compare NetExec with traditional single-purpose network tools.
- Recognize the limitations of its capabilities.

---

## 3. Understanding NetExec

NetExec is not simply a command that checks whether a remote computer is reachable.

It is a tool designed to interact with network services and perform operations based on the capabilities of those services.

A network service exposes functionality through a specific protocol.

For example:

- SMB provides file and printer sharing functionality.
- LDAP provides access to directory information.
- WinRM provides remote management functionality.
- MSSQL provides access to Microsoft SQL Server services.
- SSH provides secure remote access to systems.

NetExec implements protocol-specific interactions and makes them accessible through a common interface.

### 3.1 NetExec as an Assessment Tool

A security assessment often requires several different activities.

These may include:

1. Identifying accessible services.
2. Establishing connections.
3. Testing authorized credentials.
4. Collecting available information.
5. Reviewing access permissions.
6. Performing approved operations.
7. Recording and analyzing results.

NetExec can support several of these activities through its protocol implementations.

### 3.2 NetExec as a Unified Interface

Consider the following commands:

```bash
nxc smb <authorized_target>
```

```bash
nxc ldap <authorized_target>
```

```bash
nxc winrm <authorized_target>
```

Although these commands interact with different services, their general structure remains consistent.

The protocol determines how NetExec communicates with the target.

This is one of the most important design characteristics of the tool.

---

## 4. Core Components of NetExec

NetExec provides several functional components that work together.

The main concepts are:

| Component | Responsibility |
|---|---|
| Command-Line Interface | Receives commands, targets, and options |
| Protocol Implementations | Handle communication with specific network services |
| Authentication Handling | Processes supported authentication methods |
| Enumeration Functions | Collect information exposed by network services |
| Module System | Provides additional protocol-specific functionality |
| Database | Stores assessment information |
| Workspace Management | Organizes information into separate assessment contexts |
| Output Handling | Displays operation results and supports logging |

These components are related, but they do not all perform the same role.

### 4.1 Command-Line Interface

The command-line interface is the main interaction point between the user and NetExec.

Users provide:

- A protocol.
- One or more targets.
- Authentication information when required.
- Additional options.
- Optional module selections.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

The command specifies an SMB operation using laboratory credentials.

### 4.2 Protocol Implementations

Protocols define how NetExec communicates with different services.

Each protocol implementation contains functionality appropriate for that service.

For example:

| Protocol | Example Functionality |
|---|---|
| SMB | Share enumeration and SMB authentication |
| LDAP | Directory information queries |
| WinRM | Windows remote management |
| MSSQL | Database service interaction |
| SSH | Secure remote system interaction |

Protocol implementations are not interchangeable.

An SMB-specific option should not automatically be expected to work with LDAP or SSH.

### 4.3 Authentication Handling

NetExec supports multiple authentication methods depending on the protocol.

Examples include:

- Username and password.
- NTLM hash authentication where supported.
- Kerberos authentication where supported.
- Domain account authentication.
- Local account authentication.

Authentication handling determines how supplied credentials are used when communicating with a service.

A successful authentication does not automatically mean that every operation is permitted.

### 4.4 Module System

Modules extend the functionality available through a protocol.

They provide additional operations that are not necessarily part of the basic protocol command.

For example, an SMB module may perform an additional information-gathering task.

Modules are selected through protocol-specific command options.

The exact modules and their requirements depend on the installed NetExec version.

### 4.5 Database and Workspaces

NetExec includes database functionality for storing and organizing collected assessment information.

Workspaces provide a way to separate data from different assessments or laboratory environments.

This becomes particularly useful when working with multiple targets and repeated assessment activities.

Database functionality is covered in detail later in this academy.

---

## 5. How NetExec Organizes Operations

NetExec uses a protocol-oriented command structure.

The general structure is:

```bash
nxc <protocol> <target> [options]
```

Each part has a specific purpose.

| Element | Purpose |
|---|---|
| `nxc` | Starts the NetExec command-line application |
| `<protocol>` | Selects the service implementation |
| `<target>` | Defines the destination system or systems |
| `[options]` | Controls authentication and additional operations |

### 5.1 Protocol Selection

The protocol determines which implementation NetExec uses.

Example:

```bash
nxc smb <authorized_target>
```

This selects SMB.

```bash
nxc ldap <authorized_target>
```

This selects LDAP.

### 5.2 Target Selection

A target identifies the system or systems against which an operation will be performed.

Depending on the protocol, NetExec can accept individual targets and supported target lists or ranges.

Example:

```bash
nxc smb <authorized_target>
```

More advanced target specification is covered in Lesson 21.

### 5.3 Authentication Parameters

Authentication parameters provide the credentials required for an operation.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Credentials should only be used against authorized laboratory or assessment systems.

Authentication methods are examined in detail in Lessons 22–27.

---

## 6. Protocols and Modules: Understanding the Difference

Protocols and modules are two important concepts in NetExec.

They are related, but they represent different levels of functionality.

### 6.1 What Is a Protocol?

A protocol is the communication method used to interact with a network service.

Examples:

- SMB
- LDAP
- WinRM
- MSSQL
- SSH

Selecting a protocol determines the type of service NetExec will communicate with.

### 6.2 What Is a Module?

A module is an additional functionality available through a supported protocol.

Modules extend the operations that can be performed.

For example, SMB provides the communication foundation, while an SMB module can provide an additional assessment operation.

### 6.3 Comparison

| Protocol | Module |
|---|---|
| Defines the communication implementation | Extends available functionality |
| Determines the service being accessed | Performs a specific additional operation |
| Selected as part of the main command | Selected through module-related options |
| Examples: SMB, LDAP, SSH | Examples: protocol-specific assessment modules |

### 6.4 Conceptual Example

```text
              NetExec
                 |
        Protocol Selection
                 |
          +------+------+
          |      |      |
         SMB    LDAP   SSH
          |
      SMB Features
          |
      Module System
          |
   Additional Operations
```

The diagram represents the conceptual relationship between protocols and modules.

The actual available functionality depends on the protocol implementation and installed modules.

---

## 7. NetExec Compared with Single-Purpose Tools

Network security assessments often involve multiple tools.

Some tools focus on a particular task, while NetExec provides several capabilities through one interface.

| Tool or Category | Primary Focus |
|---|---|
| Nmap | Network discovery and service scanning |
| Wireshark | Network traffic analysis |
| NetExec | Protocol-based authentication, enumeration, and assessment operations |
| LDAP Utilities | Directory service queries |
| SSH Clients | Secure remote access |
| Database Clients | Database interaction |

These tools are not direct replacements for one another.

Each has a different purpose and can be useful at different stages of an assessment.

### 7.1 NetExec and Nmap

Nmap is primarily used to discover hosts, identify open ports, and detect network services.

NetExec focuses on interacting with supported services after their accessibility and protocol requirements have been established.

A simplified relationship is:

```text
Network Discovery
       |
       v
Service Identification
       |
       v
NetExec Protocol Selection
       |
       v
Authentication and Enumeration
       |
       v
Assessment Results
```

Nmap and NetExec can therefore complement each other in an authorized network assessment.

### 7.2 NetExec and Manual Protocol Clients

Manual clients are useful for understanding and testing individual protocols.

NetExec provides a more unified interface for performing supported assessment operations across multiple targets.

However, a dedicated protocol client may expose functionality that NetExec does not implement.

NetExec should not be considered a complete replacement for every protocol-specific utility.

---

## 8. Where NetExec Fits in Network Security

NetExec can be used at different stages of an authorized security assessment.

### 8.1 Service Validation

After identifying a service, an assessor may use NetExec to determine whether the service can be reached and interacted with.

### 8.2 Authentication Assessment

NetExec can test approved credentials against supported services.

The results can help assess authentication behavior and identify potential access configuration problems.

### 8.3 Information Gathering

Accessible services may expose useful information.

Depending on the protocol and permissions, NetExec can collect information such as:

- SMB shares.
- Domain users.
- Domain groups.
- Computer information.
- Session information.
- Password policy information.

### 8.4 Authorized Remote Operations

Some protocols support remote operations through NetExec.

These operations may require valid credentials, specific permissions, and appropriate service configuration.

They should only be performed when explicitly included in the assessment scope.

### 8.5 Reporting

Collected information can be reviewed, organized, and documented as part of the assessment process.

The results should be validated before being included in a final report.

---

## 9. Important Limitations

Understanding what NetExec does is only part of learning the tool.

It is equally important to understand what it does not guarantee.

### 9.1 Protocol Support Does Not Guarantee Access

A protocol being supported by NetExec does not mean that every target exposes that service.

The target must have the relevant service available and reachable.

### 9.2 Authentication Does Not Guarantee Permissions

Successful authentication confirms that the supplied credentials were accepted.

It does not automatically provide administrative privileges or unrestricted access.

### 9.3 Features Differ Between Protocols

Different protocols provide different capabilities.

For example, SMB enumeration options are not necessarily available through SSH.

Always inspect protocol-specific help.

### 9.4 Network Conditions Affect Results

Firewalls, routing, service configuration, authentication restrictions, and network interruptions can affect the outcome of an operation.

A failed connection does not necessarily indicate invalid credentials.

### 9.5 Version Compatibility Matters

NetExec is actively developed.

Commands, options, modules, and protocol implementations can change between releases.

Verify the available functionality in your installed version.

---

## 10. Practical Exercises

Complete the following exercises in an authorized laboratory environment.

### Exercise 1 — Identify Core Components

Identify the purpose of the following NetExec components:

1. Command-Line Interface
2. Protocol Implementations
3. Authentication Handling
4. Module System
5. Database
6. Workspace Management

Write one or two sentences explaining each component.

### Exercise 2 — Compare Protocol Commands

Inspect the help output for the following protocols:

```bash
nxc smb --help
nxc ldap --help
nxc winrm --help
```

Identify:

- One option that is specific to SMB.
- One option that is specific to LDAP.
- One option that is specific to WinRM.

Record your findings.

### Exercise 3 — Understand the Command Structure

Analyze the following command:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Identify:

1. The executable.
2. The selected protocol.
3. The target.
4. The username parameter.
5. The password parameter.

### Exercise 4 — Protocol or Module?

Classify the following terms:

| Term | Classification |
|---|---|
| SMB | Protocol |
| LDAP | Protocol |
| SSH | Protocol |
| SMB module | Module |
| LDAP module | Module |

Explain why protocols and modules serve different purposes.

---

## 11. Knowledge Check

**1. What is NetExec?**

A. A network cable testing utility

B. A protocol-based network security assessment tool

C. A database management system

D. A graphical network monitoring application

**2. What determines how NetExec communicates with a network service?**

A. The selected protocol

B. The terminal theme

C. The operating system wallpaper

D. The workspace name

**3. What is the primary purpose of a module?**

A. Replace the operating system

B. Extend protocol-specific functionality

C. Change the target IP address automatically

D. Install network drivers

**4. Does successful authentication automatically grant administrative privileges?**

A. Yes, always

B. No, authentication and authorization are different

C. Only when using SMB

D. Only when using LDAP

**5. Which statement best describes the relationship between Nmap and NetExec?**

A. They perform exactly the same operations.

B. Nmap focuses on network discovery and service detection, while NetExec provides protocol-based assessment functionality.

C. NetExec is a replacement for Wireshark.

D. Nmap is a module inside NetExec.

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |

---

## 12. Key Takeaways

- NetExec provides a unified interface for interacting with supported network services.
- It uses protocol-specific implementations.
- Protocol selection determines how communication with a service is performed.
- Authentication handling supports different methods depending on the protocol.
- Modules extend the functionality available through protocols.
- Database and workspace functionality help organize assessment information.
- NetExec complements tools such as Nmap rather than replacing every network utility.
- Successful authentication does not automatically grant administrative permissions.
- Protocol capabilities and available options can differ between implementations.
- All operations must remain within an authorized assessment scope.

---

## 13. Next Lesson

In the next lesson, we will examine why NetExec was created and the problems its development aimed to address.

**Next Lesson: 03 — Why NetExec Was Created**

The lesson will explore the motivation behind the project, the challenges associated with network assessment workflows, and the reasons for developing a unified tool.

---

## 14. References

- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Wiki](https://www.netexec.wiki/)
- [NetExec Protocol Documentation](https://www.netexec.wiki/)
- [Nmap Official Documentation](https://nmap.org/book/man.html)
- [Kali Linux NetExec Documentation](https://www.kali.org/tools/netexec/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>