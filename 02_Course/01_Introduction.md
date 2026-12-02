# 01 - Introduction to NetExec

> **NetExec Master Academy — Course 01**

---

## 1. Introduction

**NetExec (NXC)** is an open-source network service assessment tool designed to automate security assessments across large networks.

It provides security professionals with a unified command-line interface for network enumeration, authentication testing, service interaction, and authorized remote administration.

NetExec is particularly useful when assessing Windows environments and Active Directory infrastructures, where multiple services and authentication mechanisms need to be evaluated.

NetExec is the community-driven successor to CrackMapExec (CME), continuing its development with additional features, protocol support, and improvements.

**Official Repository:** https://github.com/Pennyw0rth/NetExec

**Official Documentation:** https://www.netexec.wiki/

---

## 2. What Is NetExec?

NetExec is a modular network assessment framework that allows security professionals to interact with different network services through a consistent command structure.

Instead of using separate tools for every protocol, NetExec provides a centralized interface for performing multiple assessment tasks.

Its primary capabilities include:

- Network service enumeration
- Authentication testing
- Credential validation
- SMB share enumeration
- Active Directory information gathering
- Remote command execution in authorized environments
- Protocol-specific module execution
- Output collection and assessment reporting

NetExec is not simply a port scanner. It focuses on interacting with discovered network services and evaluating their security configurations.

---

## 3. History of NetExec

NetExec evolved from the CrackMapExec project.

| Project | Description |
|---|---|
| CrackMapExec | Original project created by byt3bl33d3r |
| CrackMapExec Community | Community development and maintenance |
| NetExec | Community-driven continuation under a new project name |

In September 2023, the previous maintainer stepped away from the CrackMapExec project.

The active contributors continued development under the NetExec name, establishing a community-driven project.

The goal was to improve collaboration, maintain the codebase, and continue expanding its capabilities.

**Important:** NetExec and CrackMapExec share historical roots and similar command concepts, but they should not be treated as identical versions.

---

## 4. Why NetExec?

Modern enterprise networks contain multiple systems, services, authentication mechanisms, and security configurations.

Manually assessing each service with separate tools can increase complexity and consume valuable time.

NetExec addresses this problem by providing a unified interface.

### Key Advantages

| Feature | Description |
|---|---|
| Multi-Protocol Support | Interacts with multiple network services |
| Automation | Automates repetitive assessment tasks |
| Authentication Testing | Evaluates authentication configurations |
| Enumeration | Collects information from accessible services |
| Modular Architecture | Supports protocol-specific modules |
| Active Development | Community-driven development |
| Structured Output | Provides organized assessment results |

### Typical Use Cases

1. Identifying accessible network services.
2. Enumerating SMB shares and permissions.
3. Assessing authentication configurations.
4. Gathering Active Directory information.
5. Evaluating remote administration services.
6. Performing authorized security assessments.

---

## 5. Supported Protocols

NetExec supports multiple protocols, each providing different capabilities.

| Protocol | Full Name | Primary Purpose |
|---|---|---|
| SMB | Server Message Block | File sharing and Windows enumeration |
| LDAP | Lightweight Directory Access Protocol | Directory information and Active Directory enumeration |
| WinRM | Windows Remote Management | Windows remote administration |
| MSSQL | Microsoft SQL Server | Database service assessment |
| SSH | Secure Shell | Secure remote administration |
| FTP | File Transfer Protocol | File transfer service assessment |
| RDP | Remote Desktop Protocol | Remote desktop service assessment |
| WMI | Windows Management Instrumentation | Windows system management |
| NFS | Network File System | Network file sharing |
| VNC | Virtual Network Computing | Remote desktop access |

> Protocol availability and individual capabilities depend on the installed NetExec version.

---

## 6. NetExec and Active Directory

One of NetExec's most important application areas is Active Directory security assessment.

Active Directory (AD) is a directory service used in Windows domain environments to manage users, computers, groups, authentication, and access permissions.

NetExec can interact with several services commonly found in Active Directory environments.

### Important Active Directory Components

| Component | Description |
|---|---|
| Domain Controller | Central server managing domain services |
| Domain Users | Accounts registered in the domain |
| Domain Groups | Collections of domain accounts |
| SMB | File sharing and Windows network communication |
| LDAP | Directory queries and information retrieval |
| Kerberos | Network authentication protocol |
| NTLM | Microsoft authentication mechanism |
| WinRM | Remote Windows management |

### Example Assessment Areas

- Identifying domain information.
- Enumerating domain users and groups.
- Reviewing accessible network shares.
- Evaluating authentication configurations.
- Identifying exposed remote administration services.
- Reviewing account permissions.

These activities help security professionals understand the security posture of an Active Directory environment.

---

## 7. NetExec vs. Traditional Network Scanning

NetExec and Nmap serve different purposes.

Although both are useful during network assessments, their primary objectives are different.

| Capability | Nmap | NetExec |
|---|---|---|
| Host Discovery | Yes | Target-dependent |
| Port Scanning | Primary capability | Not its primary purpose |
| Service Detection | Yes | Protocol interaction |
| Authentication Testing | Limited | Core capability |
| SMB Enumeration | Basic scripting support | Extensive protocol-specific functionality |
| Active Directory Assessment | NSE scripts | Specialized protocol workflows |
| Remote Execution | Not its primary purpose | Supported protocols and permissions dependent |
| Modular Operations | NSE | NetExec modules |

### How They Work Together

A typical authorized assessment may follow this workflow:

```text
Network Discovery
       |
       v
   Nmap Scanning
       |
       v
Service Identification
       |
       v
   NetExec
       |
       v
Protocol Enumeration
       |
       v
Authentication Assessment
       |
       v
Security Findings
       |
       v
    Reporting
```

Nmap helps identify network services, while NetExec provides additional capabilities for interacting with supported services.

---

## 8. Understanding NetExec Terminology

Before using NetExec, it is important to understand some common terms.

| Term | Meaning |
|---|---|
| Target | System or network being assessed |
| Protocol | Communication method used by a service |
| Credential | Username and authentication information |
| Authentication | Process of verifying an identity |
| Enumeration | Collecting information from a system |
| Domain | Logical administrative environment |
| Module | Additional functionality for a specific task |
| Share | Network-accessible file resource |
| Hash | Cryptographic representation used in authentication mechanisms |
| Execution | Running an operation on a remote system |

These concepts will be explored in more detail throughout the academy.

---

## 9. Basic NetExec Command Concept

NetExec uses a protocol-oriented command structure.

### General Syntax

```bash
nxc <protocol> <target> [options]
```

Where:

| Parameter | Description |
|---|---|
| `nxc` | NetExec command-line executable |
| `<protocol>` | Protocol to interact with |
| `<target>` | IP address, hostname, or supported target specification |
| `[options]` | Additional configuration and operation parameters |

### Example

Display the general help information:

```bash
nxc --help
```

Display protocol-specific help:

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

```bash
nxc winrm --help
```

These commands introduce the command-line interface without interacting with remote systems.

---

## 10. Security and Responsible Usage

NetExec is a powerful security assessment tool. Some operations can affect remote systems, expose sensitive information, or execute commands.

All academy exercises must be performed in controlled environments.

### Rules

- Only assess systems you own or have explicit authorization to test.
- Use isolated virtual machines for practical exercises.
- Never test credentials against unauthorized systems.
- Protect collected credentials and assessment data.
- Avoid disruptive operations on production systems.
- Document all activities and findings.

The purpose of this academy is to develop practical network security assessment skills responsibly.

---

## 11. What You Will Learn

Throughout NetExec Master Academy, you will progress through the following subjects:

| Stage | Topics |
|---|---|
| Fundamentals | Installation, architecture, and command structure |
| Authentication | Credentials and authentication mechanisms |
| SMB | Enumeration, authentication, execution, and modules |
| LDAP | Directory services and domain enumeration |
| WinRM | Remote management and execution |
| MSSQL | Database service assessment |
| SSH | Remote access assessment |
| Other Protocols | RDP and additional supported services |
| Advanced Usage | Workspaces, databases, performance, and reporting |
| Practical Assessment | Real-world workflows and authorized testing |

---

## 12. Key Takeaways

By completing this introduction, you should understand:

- What NetExec is and what it is designed to do.
- Its relationship with CrackMapExec.
- Why NetExec is useful in network security assessments.
- Which network protocols it supports.
- How it interacts with Active Directory environments.
- How NetExec differs from Nmap.
- The basic structure of a NetExec command.

---

## 13. Next Lesson

In the next lesson, we will explore the networking and domain concepts required to understand NetExec's operations.

**Next:** `02_Network_and_Domain_Basics.md`

---

## References

- [NetExec Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Documentation](https://www.netexec.wiki/)
- [Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [Nmap Official Documentation](https://nmap.org/book/man.html)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>