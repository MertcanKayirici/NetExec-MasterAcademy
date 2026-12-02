# 02 - Network and Domain Basics

> **NetExec Master Academy — Course 02**

---

## 1. Introduction

Before working with NetExec, it is important to understand how computer networks communicate and how Windows domain environments are organized.

NetExec interacts with network services such as SMB, LDAP, WinRM, MSSQL, and SSH. Each service operates through specific communication protocols, ports, authentication mechanisms, and access controls.

Understanding these concepts makes it easier to interpret NetExec results and identify security-related configurations.

This lesson covers:

- Network fundamentals
- IP addressing
- Subnets and CIDR notation
- TCP and UDP
- Network ports
- DNS resolution
- Hostnames and FQDN
- Windows workgroups and domains
- Active Directory architecture
- Domain Controllers
- Kerberos and NTLM
- Common network services used by NetExec

---

## 2. Network Fundamentals

A computer network is a collection of interconnected devices that communicate and share resources.

During a network security assessment, systems are identified by their network addresses and accessed through services exposed on those systems.

### 2.1 Common Network Components

| Component | Description |
|---|---|
| Host | A device connected to a network |
| Server | A system providing network services |
| Client | A system requesting services |
| Router | Forwards traffic between networks |
| Switch | Connects devices within a local network |
| Firewall | Controls network traffic |
| DNS Server | Resolves domain names into IP addresses |
| Gateway | Provides access to other networks |

### 2.2 Client-Server Communication

Most network services follow a client-server communication model.

Example:

```text
+-------------+          +-------------+
|   Client    |          |   Server    |
|             |          |             |
| 10.10.10.5  |          | 10.10.10.20 |
+-------------+          +-------------+
       |                         |
       |   Network Request       |
       |------------------------>|
       |                         |
       |   Server Response       |
       |<------------------------|
       |                         |
```

The client initiates a connection to a service running on the server.

NetExec acts as a client when connecting to supported network services.

---

## 3. IP Addressing

An IP address identifies a network interface within an IP network.

There are two primary versions of IP addressing:

- IPv4
- IPv6

### 3.1 IPv4

IPv4 addresses consist of 32 bits, represented as four decimal octets.

Example:

```text
192.168.1.100
```

Each octet represents 8 bits and has a decimal range from 0 to 255.

Other examples:

```text
10.10.10.5
172.16.1.20
192.168.56.101
```

### 3.2 Private IPv4 Address Ranges

Private IP addresses are commonly used inside local networks.

| Range | CIDR | Address Range |
|---|---|---|
| Class A Private | 10.0.0.0/8 | 10.0.0.0 - 10.255.255.255 |
| Class B Private | 172.16.0.0/12 | 172.16.0.0 - 172.31.255.255 |
| Class C Private | 192.168.0.0/16 | 192.168.0.0 - 192.168.255.255 |

These addresses are not directly routable over the public internet.

### 3.3 IPv6

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8::10
```

IPv6 provides a significantly larger address space than IPv4.

NetExec supports IPv6 through its global `-6` option where applicable.

Example:

```bash
nxc -6 smb <target>
```

---

## 4. Subnets and CIDR Notation

A subnet is a logical division of an IP network.

CIDR (Classless Inter-Domain Routing) notation specifies how many bits of an IP address belong to the network portion.

Example:

```text
192.168.1.0/24
```

The `/24` indicates that the first 24 bits represent the network portion.

### 4.1 Common CIDR Ranges

| CIDR | Subnet Mask | Total Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /30 | 255.255.255.252 | 4 |

The number of usable host addresses depends on the subnet type and reserved addresses.

### 4.2 Understanding a Network Range

Example:

```text
192.168.1.0/24
```

This network includes:

```text
Network Address:   192.168.1.0
First Host:        192.168.1.1
Last Host:         192.168.1.254
Broadcast:         192.168.1.255
```

### 4.3 NetExec Target Notation

NetExec accepts different target specifications depending on the protocol.

Examples:

```bash
nxc smb 192.168.1.10
```

Single IP address.

```bash
nxc smb 192.168.1.0/24
```

CIDR network range.

```bash
nxc smb 192.168.1.10-20
```

IP range notation.

```bash
nxc smb targets.txt
```

Target list stored in a file.

**Important:** Target formats and their supported behavior should be checked against the installed NetExec version and protocol.

---

## 5. TCP and UDP

TCP and UDP are transport-layer protocols used to exchange data between network applications.

### 5.1 TCP (Transmission Control Protocol)

TCP is connection-oriented.

It establishes a connection before transmitting application data and provides mechanisms for reliable, ordered delivery.

Common characteristics:

- Connection-oriented communication
- Reliable data transmission
- Ordered packet delivery
- Error detection and retransmission
- Flow control

Examples of services commonly using TCP:

- SMB
- SSH
- LDAP
- WinRM
- MSSQL
- RDP

### 5.2 TCP Three-Way Handshake

TCP connections are established through a three-way handshake.

```text
Client                         Server
  |                               |
  |----------- SYN -------------->|
  |                               |
  |<--------- SYN/ACK -------------|
  |                               |
  |----------- ACK -------------->|
  |                               |
  |       Connection Established  |
```

The three steps are:

1. SYN: Client requests a connection.
2. SYN-ACK: Server acknowledges the request.
3. ACK: Client confirms the connection.

### 5.3 UDP (User Datagram Protocol)

UDP is connectionless.

It sends datagrams without establishing a TCP-style connection.

Common characteristics:

- No connection establishment
- No built-in retransmission
- No guaranteed delivery
- Lower protocol overhead
- Useful for latency-sensitive communication

Examples:

- DNS queries commonly use UDP.
- DHCP uses UDP.
- Kerberos commonly uses UDP or TCP depending on message size and implementation.

### 5.4 TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Yes | No built-in guarantee |
| Ordering | Guaranteed by protocol | Not guaranteed |
| Retransmission | Supported | Not built in |
| Overhead | Higher | Lower |
| Typical Usage | SMB, SSH, HTTPS | DNS, DHCP |

---

## 6. Network Ports

A port identifies a particular service endpoint on a host.

IP addresses identify network interfaces, while port numbers help identify the application service receiving the traffic.

TCP and UDP each have their own port namespaces.

### 6.1 Common Ports Used in Network Assessments

| Port | Protocol | Service | Transport |
|---:|---|---|---|
| 21 | FTP | File Transfer Protocol | TCP |
| 22 | SSH | Secure Shell | TCP |
| 53 | DNS | Domain Name System | TCP/UDP |
| 80 | HTTP | Hypertext Transfer Protocol | TCP |
| 88 | Kerberos | Authentication | TCP/UDP |
| 111 | RPCbind | Remote Procedure Call | TCP/UDP |
| 135 | MSRPC | Microsoft RPC Endpoint Mapper | TCP |
| 139 | NetBIOS-SSN | NetBIOS Session Service | TCP |
| 389 | LDAP | Lightweight Directory Access Protocol | TCP/UDP |
| 443 | HTTPS | Secure HTTP | TCP |
| 445 | SMB | Server Message Block | TCP |
| 464 | Kerberos Password Change | Password Operations | TCP/UDP |
| 636 | LDAPS | LDAP over TLS | TCP |
| 1433 | MSSQL | Microsoft SQL Server | TCP |
| 3268 | Global Catalog | Active Directory | TCP |
| 3269 | Global Catalog SSL | Active Directory over TLS | TCP |
| 3389 | RDP | Remote Desktop Protocol | TCP/UDP |
| 5985 | WinRM | Windows Remote Management HTTP | TCP |
| 5986 | WinRM | Windows Remote Management HTTPS | TCP |
| 5900 | VNC | Virtual Network Computing | TCP |

**Note:** These are common default ports. Actual service configurations may use different ports.

### 6.2 Why Ports Matter for NetExec

NetExec interacts with specific services rather than simply checking whether a host exists.

For example:

```text
Target: 192.168.1.10

Port 445  -> SMB
Port 389  -> LDAP
Port 5985 -> WinRM
Port 1433 -> MSSQL
Port 22   -> SSH
```

Identifying the service helps determine which NetExec protocol should be used.

---

## 7. DNS (Domain Name System)

DNS translates domain names and hostnames into IP addresses.

Instead of remembering an IP address, administrators can use readable names to access systems.

Example:

```text
dc01.corp.local
```

May resolve to:

```text
192.168.1.10
```

### 7.1 Common DNS Record Types

| Record | Description |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Alias for another hostname |
| MX | Mail server information |
| NS | Authoritative name server |
| PTR | Reverse DNS lookup |
| SRV | Identifies services and their locations |
| TXT | Text-based DNS information |

### 7.2 DNS SRV Records in Active Directory

Active Directory uses DNS SRV records to help clients locate domain services.

An important example is:

```text
_ldap._tcp.dc._msdcs.corp.local
```

This record helps locate LDAP-enabled Domain Controllers for the domain.

Kerberos service discovery also uses DNS SRV records.

Example:

```text
_kerberos._tcp.corp.local
```

### 7.3 DNS Lookup Commands

Linux:

```bash
nslookup dc01.corp.local
```

```bash
dig dc01.corp.local
```

```bash
host dc01.corp.local
```

Windows:

```powershell
nslookup dc01.corp.local
```

Display DNS configuration:

```powershell
ipconfig /all
```

### 7.4 NetExec DNS Configuration

NetExec provides global DNS-related options.

Display general help:

```bash
nxc --help
```

Specify a DNS server:

```bash
nxc --dns-server 192.168.1.10 smb <target>
```

Use TCP for DNS queries:

```bash
nxc --dns-tcp smb <target>
```

Set DNS timeout:

```bash
nxc --dns-timeout 10 smb <target>
```

DNS configuration is especially important when working with Active Directory and Kerberos authentication.

---

## 8. Hostnames and FQDN

A hostname identifies a device within a network.

Example:

```text
DC01
```

An FQDN (Fully Qualified Domain Name) provides the complete DNS name of a system.

Example:

```text
dc01.corp.local
```

### 8.1 Hostname vs FQDN

| Type | Example |
|---|---|
| Hostname | DC01 |
| Domain | corp.local |
| FQDN | dc01.corp.local |

### 8.2 Why FQDN Matters

Some authentication mechanisms rely on hostnames and service names.

Kerberos, for example, uses Service Principal Names (SPNs) to identify services.

Using an IP address instead of the expected hostname can cause authentication problems in some Kerberos workflows.

For domain-based assessments, ensure that the relevant hostnames resolve correctly.

---

## 9. Workgroup vs Domain

Windows systems can operate in either workgroup-based or domain-based environments.

### 9.1 Workgroup

A workgroup is a decentralized network organization.

Each computer manages its own local accounts and security settings.

Characteristics:

- No centralized domain authentication.
- Local user accounts.
- Independent security administration.
- Suitable for smaller environments.

Example:

```text
WORKGROUP
   |
   +-- PC01
   |
   +-- PC02
   |
   +-- PC03
```

### 9.2 Domain

A Windows domain provides centralized identity and resource management.

Domain accounts, groups, computers, and policies are managed through Active Directory Domain Services.

Characteristics:

- Centralized authentication.
- Centralized account management.
- Group Policy support.
- Domain-based resource access.
- Domain Controllers.

Example:

```text
              CORP.LOCAL
                   |
          +--------+--------+
          |                 |
       DC01                DC02
          |                 |
          +--------+--------+
                   |
             Domain Network
                   |
        +----------+----------+
        |          |          |
       PC01       PC02      SERVER01
```

### 9.3 Workgroup vs Domain

| Feature | Workgroup | Domain |
|---|---|---|
| Authentication | Local accounts | Centralized domain accounts |
| Management | Individual systems | Centralized |
| Domain Controller | Not required | Required for AD DS domain authentication |
| Group Policy | Local policy | Domain and local policies |
| Scalability | Smaller environments | Enterprise environments |

---

## 10. Active Directory Fundamentals

Active Directory Domain Services (AD DS) is Microsoft's directory service for managing network resources in Windows domain environments.

It stores information about:

- Users
- Computers
- Groups
- Organizational Units
- Domain resources
- Security-related directory objects

### 10.1 Active Directory Components

| Component | Description |
|---|---|
| Domain | Logical administrative boundary |
| Forest | Collection of one or more domains sharing a common AD structure |
| Tree | Hierarchical arrangement of domains |
| Domain Controller | Server hosting AD DS and providing domain services |
| Organizational Unit | Container used to organize directory objects |
| User | Identity account |
| Group | Collection of security principals |
| Group Policy | Centralized configuration management |
| Global Catalog | Directory service providing forest-wide searchable information |

### 10.2 Domain

A domain is a logical administrative unit.

Example:

```text
corp.local
```

It contains domain users, computers, groups, and other directory objects.

### 10.3 Forest

A forest is the top-level logical structure in Active Directory.

It can contain multiple domains that share a common schema, configuration, and trust infrastructure.

Example:

```text
                 CORP.LOCAL
                      |
             +--------+--------+
             |                 |
          IT.CORP.LOCAL    SALES.CORP.LOCAL
```

### 10.4 Organizational Units (OU)

An OU is a container used to organize objects within a domain.

Example:

```text
CORP.LOCAL
    |
    +-- Users
    |     |
    |     +-- Administrator
    |     +-- John
    |
    +-- Computers
    |     |
    |     +-- PC01
    |     +-- PC02
    |
    +-- Servers
          |
          +-- FILE01
          +-- WEB01
```

OUs can also be used to apply Group Policy settings.

### 10.5 Domain Controller (DC)

A Domain Controller is a Windows Server running Active Directory Domain Services.

Its responsibilities include:

- Domain authentication.
- Directory queries.
- User and computer account management.
- Kerberos Key Distribution Center services.
- Group Policy support.
- Domain replication.

A Domain Controller is an important target for authorized Active Directory security assessments.

---

## 11. Active Directory Authentication

Authentication is the process of verifying the identity of a user or system.

Windows domain environments commonly use Kerberos and NTLM authentication mechanisms.

### 11.1 Kerberos

Kerberos is a network authentication protocol based on tickets.

In Active Directory environments, the Domain Controller provides Key Distribution Center (KDC) services.

Kerberos commonly uses port 88.

### Kerberos Components

| Component | Description |
|---|---|
| Client | User or system requesting authentication |
| KDC | Key Distribution Center |
| AS | Authentication Service |
| TGS | Ticket Granting Service |
| TGT | Ticket Granting Ticket |
| Service Ticket | Ticket used to access a particular service |
| SPN | Service Principal Name |

### Kerberos Authentication Flow

```text
       Client
          |
          | 1. Authentication Request
          v
         KDC
          |
          | 2. TGT Issued
          v
       Client
          |
          | 3. Service Ticket Request
          v
         KDC
          |
          | 4. Service Ticket Issued
          v
       Client
          |
          | 5. Access Service
          v
       Server
```

The simplified process:

1. The client requests authentication from the KDC.
2. The Authentication Service issues a TGT.
3. The client requests a service ticket.
4. The KDC issues the service ticket.
5. The client presents the ticket to the target service.

### 11.2 NTLM

NTLM is a Microsoft authentication protocol that uses a challenge-response mechanism.

Unlike Kerberos, NTLM does not use the same ticket-based authentication model.

NTLM may be encountered in environments where:

- Kerberos is unavailable.
- Systems use local accounts.
- Legacy authentication is required.
- Integrated Windows authentication falls back to NTLM.

### 11.3 Kerberos vs NTLM

| Feature | Kerberos | NTLM |
|---|---|---|
| Authentication Model | Ticket-based | Challenge-response |
| Domain Controller | KDC required for domain ticket issuance | Domain validation can involve a DC |
| Mutual Authentication | Supported | Limited compared with Kerberos |
| Service Identification | SPN | No equivalent ticket-based SPN workflow |
| Typical Port | 88 | No single dedicated NTLM port |

### 11.4 Why This Matters for NetExec

NetExec supports different authentication methods depending on the protocol.

For example, credentials can be supplied using:

- Username and password.
- NTLM hash.
- Kerberos authentication.
- Certificates where supported.

The exact options vary by protocol and version.

Authentication methods will be covered in detail in:

- `07_Authentication_Basics.md`
- `08_Credential_Management.md`

---

## 12. Common Windows Network Services

Windows environments expose different services for file sharing, directory access, remote management, and database communication.

Understanding these services is essential for choosing the appropriate NetExec protocol.

### 12.1 SMB

SMB (Server Message Block) is a network protocol used for file and printer sharing.

Common port:

```text
TCP/445
```

Typical uses:

- File sharing.
- Remote resource access.
- Windows administrative shares.
- Named pipes.

NetExec protocol:

```bash
nxc smb <target>
```

### 12.2 LDAP

LDAP (Lightweight Directory Access Protocol) is used to access and query directory services.

Common ports:

```text
TCP/389
TCP/636
```

Typical uses:

- Directory queries.
- User enumeration.
- Group enumeration.
- Computer object discovery.

NetExec protocol:

```bash
nxc ldap <target>
```

### 12.3 WinRM

WinRM (Windows Remote Management) is Microsoft's remote management implementation.

Common ports:

```text
TCP/5985
TCP/5986
```

Typical uses:

- Remote administration.
- PowerShell Remoting.
- System management.

NetExec protocol:

```bash
nxc winrm <target>
```

### 12.4 MSSQL

Microsoft SQL Server is a relational database management system.

Common default port:

```text
TCP/1433
```

Typical uses:

- Database access.
- SQL queries.
- Database administration.

NetExec protocol:

```bash
nxc mssql <target>
```

### 12.5 SSH

SSH provides encrypted remote access to systems.

Common default port:

```text
TCP/22
```

NetExec protocol:

```bash
nxc ssh <target>
```

### 12.6 RDP

RDP provides graphical remote desktop access to Windows systems.

Common default port:

```text
TCP/3389
```

NetExec protocol:

```bash
nxc rdp <target>
```

---

## 13. Network Information Gathering

Before using NetExec, it is useful to understand the local network configuration.

The following commands help identify network interfaces, routes, DNS configuration, and connectivity.

### 13.1 Linux Commands

Display IP addresses:

```bash
ip addr
```

Display routing table:

```bash
ip route
```

Display DNS configuration:

```bash
cat /etc/resolv.conf
```

Display hostname:

```bash
hostname
```

Display fully qualified hostname:

```bash
hostname -f
```

Check connectivity:

```bash
ping -c 4 192.168.1.10
```

Check DNS resolution:

```bash
getent hosts dc01.corp.local
```

### 13.2 Windows Commands

Display network configuration:

```powershell
ipconfig /all
```

Display routing table:

```powershell
route print
```

Display hostname:

```powershell
hostname
```

Display domain membership:

```powershell
systeminfo
```

Display DNS cache:

```powershell
ipconfig /displaydns
```

Display current user:

```powershell
whoami
```

Display domain information:

```powershell
whoami /fqdn
```

---

## 14. NetExec Protocol Selection

NetExec provides a unified interface for supported network protocols.

The protocol determines which service implementation and associated options will be used.

### General Syntax

```bash
nxc <protocol> <target> [options]
```

### Examples

SMB:

```bash
nxc smb <target>
```

LDAP:

```bash
nxc ldap <target>
```

WinRM:

```bash
nxc winrm <target>
```

MSSQL:

```bash
nxc mssql <target>
```

SSH:

```bash
nxc ssh <target>
```

Display available protocols and general options:

```bash
nxc --help
```

Display protocol-specific options:

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

**Important:** The existence of an open port does not automatically mean that authentication or remote access will succeed.

---

## 15. Common Misconceptions

### Misconception 1: An Open Port Means the System Is Vulnerable

Incorrect.

An open port indicates that a service is accepting connections. It does not automatically indicate a vulnerability.

### Misconception 2: An IP Address Identifies a Specific Service

Incorrect.

An IP address identifies a network interface. Ports identify individual service endpoints.

### Misconception 3: Every Windows System Belongs to a Domain

Incorrect.

Windows systems can operate independently in workgroup environments or participate in domain environments.

### Misconception 4: Successful Authentication Means Administrator Access

Incorrect.

Authentication confirms identity. Authorization determines what that identity is allowed to do.

### Misconception 5: Kerberos Only Uses TCP

Incorrect.

Kerberos can use both UDP and TCP, depending on the implementation and communication requirements.

### Misconception 6: DNS Is Only Used for Website Names

Incorrect.

DNS is also essential for Active Directory service discovery, domain controller location, and Kerberos-related operations.

---

## 16. Key Takeaways

After completing this lesson, you should understand:

- Basic network communication.
- IPv4 and IPv6 addressing.
- Private IP ranges.
- Subnetting and CIDR notation.
- TCP and UDP differences.
- Common network service ports.
- DNS resolution and SRV records.
- Hostnames and FQDN.
- Workgroups and Windows domains.
- Active Directory architecture.
- Domain Controllers and Organizational Units.
- Kerberos and NTLM authentication.
- The network services supported by NetExec.
- Basic Linux and Windows network information commands.

---

## 17. Next Lesson

Now that you understand network communication and Windows domain fundamentals, the next step is preparing your environment.

In the next lesson, we will cover NetExec installation methods, dependencies, environment preparation, and installation verification.

**Next:** `03_NetExec_Installation.md`

---

## References

### NetExec Documentation

- [NetExec Official Documentation](https://www.netexec.wiki/)
- [Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Microsoft Documentation

- [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [SMB Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-overview)
- [Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/portal)

### Network References

- [RFC 9293 - Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 768 - User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 1035 - Domain Names](https://www.rfc-editor.org/rfc/rfc1035)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>