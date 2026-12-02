# Lab 01 — Lab Environment

**Version:** 1.0

**Document Type:** Practical Lab Guide

**Language:** English

**Difficulty Level:** Beginner

**Compatible With:** NetExec 1.x (verify commands against your installed version)

**Lab Section:** Part 01 — Basic Usage

---

## Description

This lab establishes the virtualized environment required for the practical exercises in NetExec Master Academy.

Before using NetExec for network enumeration, authentication validation, protocol assessment, or module execution, learners must understand how to prepare an isolated testing environment.

The lab covers virtualization, network configuration, attacker and target machines, IP addressing, service availability, lab credentials, connectivity verification, and troubleshooting.

It is designed to provide a consistent environment for the remaining practical exercises.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Lab Objectives

The purpose of this lab is to prepare a controlled environment for learning and practicing NetExec.

### Learning Objectives

By completing this lab, you should understand how to:

- Build an isolated virtual network.
- Prepare an attacker machine.
- Configure Windows and Linux target machines.
- Assign and verify IP addresses.
- Identify network services and ports.
- Verify connectivity between virtual machines.
- Prepare dedicated lab accounts.
- Understand the relationship between NetExec protocols and target services.
- Document the lab environment.

### Lab Requirements

| Requirement | Description |
|---|---|
| Virtualization Software | VirtualBox, VMware, or another supported platform |
| Attacker OS | Kali Linux or Ubuntu |
| Windows Target | Windows 10, Windows 11, or Windows Server |
| Linux Target | Ubuntu Server or Debian |
| Network | Isolated virtual network |
| NetExec | Installed in a later lab |
| Network Tools | Nmap, ping, ip, ss |
| Administrative Access | Required for VM and target configuration |

---

# 2. Lab Architecture

The lab uses an isolated virtual network containing an attacker machine and multiple target systems.

### Recommended Network Topology

```text
                       HOST COMPUTER
                             |
                    VIRTUALIZATION LAYER
                             |
                      NETEXEC-LAB
                    192.168.56.0/24
                             |
          +------------------+------------------+
          |                  |                  |
          |                  |                  |
      ATTACKER          WINDOWS CLIENT      WINDOWS SERVER
       KALI                 WIN-CLIENT         WIN-SERVER
   192.168.56.10         192.168.56.20      192.168.56.30
          |                  |                  |
          |                  |             AD DS / DNS
          |                  |             SMB / LDAP
          |                  |             Kerberos
          |                  |             WinRM
          |                  |
          |                  |
          +------------------+
                             |
                        LINUX TARGET
                        LINUX-TARGET
                        192.168.56.40
                             |
                         SSH SERVICE
```

This is a conceptual topology. Actual network addresses depend on the virtualization platform and local configuration.

### Machine Roles

| Machine | Role | Main Purpose |
|---|---|---|
| Kali Linux | Attacker | Runs NetExec and assessment tools |
| Windows Client | Target | SMB and Windows authentication exercises |
| Windows Server | Domain Controller | Active Directory and LDAP exercises |
| Linux Server | Target | SSH and Linux authentication exercises |

### Network Design

| Parameter | Example |
|---|---|
| Network Name | `NetExec-Lab` |
| Network Type | Host-only / Internal |
| Network Address | `192.168.56.0/24` |
| Subnet Mask | `255.255.255.0` |
| Attacker IP | `192.168.56.10` |
| Windows Client IP | `192.168.56.20` |
| Windows Server IP | `192.168.56.30` |
| Linux Target IP | `192.168.56.40` |

### Important Notes

- All lab machines should use the same intended virtual network.
- Vulnerable targets should not be exposed to public networks.
- Bridged networking should be avoided for intentionally vulnerable systems.
- Use NAT only when controlled internet access is required.
- Verify network isolation before performing practical exercises.

---

# 3. Virtualization Network Configuration

Virtualization software allows multiple operating systems to communicate inside a controlled environment.

Common options include:

| Platform | Description |
|---|---|
| VirtualBox | Desktop virtualization platform |
| VMware Workstation | Desktop virtualization platform |
| Hyper-V | Microsoft virtualization platform |
| KVM | Linux kernel-based virtualization |

### Network Modes

| Network Mode | Description | Recommended Usage |
|---|---|---|
| NAT | VM accesses external networks through host networking | Installation and updates |
| Bridged | VM connects directly to the physical network | Generally avoid for vulnerable targets |
| Host-only | Communication between host and connected VMs | Isolated lab exercises |
| Internal Network | Communication only between VMs on the same virtual network | Strong isolation |

### Recommended Configuration

For this academy, use:

```text
Network Name: NetExec-Lab
Network Type: Internal Network
Network Range: 192.168.56.0/24
```

Alternatively, Host-only networking can be used when host-to-VM access is required.

### Network Configuration Checklist

- [ ] Create a dedicated virtual network.
- [ ] Attach the attacker machine.
- [ ] Attach the Windows target machines.
- [ ] Attach the Linux target.
- [ ] Verify that all intended machines use the same network.
- [ ] Confirm that vulnerable targets are not exposed to public networks.
- [ ] Record the assigned IP addresses.

---

# 4. Attacker Machine Preparation

The attacker machine is the primary system used to execute NetExec commands.

### Recommended Operating Systems

| Operating System | Description |
|---|---|
| Kali Linux | Security-focused Linux distribution |
| Ubuntu | General-purpose Linux distribution |
| Debian | Stable Linux distribution |

Kali Linux is recommended for learners who want a preconfigured security testing environment.

Ubuntu and Debian are also suitable when the required dependencies and tools are installed.

### Required Tools

| Tool | Purpose |
|---|---|
| NetExec | Network service assessment |
| Python 3 | Runtime environment |
| pipx | Isolated Python application installation |
| Git | Repository management |
| Nmap | Network discovery and service identification |
| ping | Basic connectivity verification |
| ip | Network interface inspection |
| ss | Socket and listening-port inspection |

### Verify Operating System

```bash
cat /etc/os-release
```

### Verify Python

```bash
python3 --version
```

### Verify pip

```bash
python3 -m pip --version
```

### Verify Git

```bash
git --version
```

### Verify Nmap

```bash
nmap --version
```

### Verify Network Interfaces

```bash
ip address
```

### Verify Routing Table

```bash
ip route
```

### Expected Result

The attacker machine should have:

- A supported Linux operating system.
- Python 3 available.
- Git installed.
- Network connectivity to the lab subnet.
- Access to the intended virtual network interface.

NetExec installation and verification will be covered in Lab 02.

---

# 5. Windows Target Preparation

Windows targets provide the environment for SMB, LDAP, WinRM, RDP, and other Windows-related exercises.

### Recommended Windows Targets

| Target | Operating System | Purpose |
|---|---|---|
| WIN-CLIENT | Windows 10 / 11 | Local authentication and SMB |
| WIN-SERVER | Windows Server 2019 or later | Active Directory and domain services |

### Recommended Configuration

| Component | Purpose |
|---|---|
| SMB | Windows file sharing |
| Local Users | Local authentication exercises |
| Local Groups | Group enumeration |
| Shared Folders | Share enumeration |
| Windows Firewall | Network access control |
| WinRM | Remote management exercises |
| Active Directory | Domain enumeration exercises |

### Verify Windows Hostname

```powershell
hostname
```

### Verify IP Configuration

```powershell
ipconfig /all
```

### Display Network Configuration

```powershell
Get-NetIPConfiguration
```

### Display Listening TCP Ports

```powershell
Get-NetTCPConnection -State Listen
```

### Verify SMB Configuration

```powershell
Get-SmbServerConfiguration
```

### Verify SMB Shares

```powershell
Get-SmbShare
```

### Verify Windows Firewall Profiles

```powershell
Get-NetFirewallProfile
```

### Important Notes

- Configure Windows services according to the specific lab requirements.
- Do not disable the firewall globally as a general troubleshooting method.
- Create dedicated lab accounts.
- Do not use personal or production credentials.
- Enable only the services required for each exercise.

---

# 6. Linux Target Preparation

The Linux target provides an environment for SSH-related NetExec exercises.

### Recommended Operating Systems

| Operating System | Purpose |
|---|---|
| Ubuntu Server | SSH assessment |
| Debian Server | SSH assessment |
| Other Linux distributions | Additional protocol exercises |

### Recommended Configuration

| Component | Purpose |
|---|---|
| OpenSSH Server | Remote SSH access |
| Lab User | Dedicated authentication account |
| Network Interface | Lab network communication |
| Firewall | Restrict access to authorized lab systems |

### Verify Hostname

```bash
hostname
```

### Verify IP Address

```bash
ip address
```

### Verify Routing

```bash
ip route
```

### Check SSH Service

```bash
systemctl status ssh
```

On distributions using a different service name, inspect the corresponding OpenSSH service.

### Check Listening Ports

```bash
ss -tulpen
```

### Verify SSH Port

```bash
ss -tulpen | grep ':22'
```

### Important Notes

- SSH must be installed and configured before SSH exercises.
- Use a dedicated lab account.
- Prefer key-based authentication where appropriate.
- Restrict SSH access to the lab network.
- Never expose private keys in the academy repository.

---

# 7. IP Addressing and Network Configuration

Every machine participating in a lab must have a valid address within the intended network.

### Example Addressing Scheme

| Machine | Hostname | IP Address |
|---|---|---|
| Attacker | `kali-lab` | `192.168.56.10` |
| Windows Client | `win-client` | `192.168.56.20` |
| Windows Server | `win-server` | `192.168.56.30` |
| Linux Target | `linux-target` | `192.168.56.40` |

### Example Domain Configuration

| Parameter | Example |
|---|---|
| Domain Name | `lab.local` |
| NetBIOS Name | `LAB` |
| Domain Controller | `win-server.lab.local` |
| Domain Controller IP | `192.168.56.30` |
| DNS Server | `192.168.56.30` |

These are documentation examples. Configure your own domain and addresses consistently.

### Linux Network Commands

Display interfaces:

```bash
ip address
```

Display routes:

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

### Windows Network Commands

Display network configuration:

```powershell
ipconfig /all
```

Display routes:

```powershell
route print
```

Display DNS configuration:

```powershell
Get-DnsClientServerAddress
```

### Network Verification

From the attacker machine:

```bash
ping -c 4 192.168.56.20
```

```bash
ping -c 4 192.168.56.30
```

```bash
ping -c 4 192.168.56.40
```

### Expected Result

The attacker machine should be able to communicate with the intended lab targets.

A failed ping does not always indicate that a target is offline. ICMP traffic may be blocked by firewall rules.

---

# 8. Network Service and Port Reference

NetExec uses protocol-specific connections to communicate with target services.

Understanding common service ports helps learners select the correct protocol.

### Common Network Ports

| Port | Protocol | Service |
|---:|---|---|
| 21 | TCP | FTP |
| 22 | TCP | SSH |
| 53 | TCP/UDP | DNS |
| 88 | TCP/UDP | Kerberos |
| 135 | TCP | MSRPC |
| 139 | TCP | NetBIOS Session Service |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 636 | TCP | LDAPS |
| 1433 | TCP | MSSQL |
| 2049 | TCP/UDP | NFS |
| 3389 | TCP | RDP |
| 5900 | TCP | VNC |
| 5985 | TCP | WinRM HTTP |
| 5986 | TCP | WinRM HTTPS |

### Protocol-to-Port Mapping

| NetExec Protocol | Default Port | Target Type |
|---|---:|---|
| SMB | 445 | Windows |
| LDAP | 389 | Active Directory |
| WinRM | 5985 | Windows |
| MSSQL | 1433 | SQL Server |
| SSH | 22 | Linux / Unix |
| FTP | 21 | FTP Server |
| WMI | 135 | Windows |
| RDP | 3389 | Windows |
| VNC | 5900 | Remote Desktop |
| NFS | 2049 | Linux / Unix |

Default ports may be changed by administrators. Some protocols require additional services or dynamic ports.

### Service Identification with Nmap

Scan common lab ports on an authorized target:

```bash
nmap -sV -p 22,88,389,445,636,1433,3389,5985,5986 <authorized_target>
```

Scan the dedicated lab subnet:

```bash
nmap -sV -p 22,445,3389,5985,5986 <authorized_target_range>
```

### Example Service Identification

```text
PORT     STATE SERVICE
22/tcp   open  ssh
445/tcp  open  microsoft-ds
3389/tcp open  ms-wbt-server
```

### Interpretation

| Result | Meaning |
|---|---|
| Open | A service is accepting connections |
| Closed | The host is reachable but no service is listening on that port |
| Filtered | A firewall or network device prevents a definitive result |
| Open\|Filtered | The scanner cannot determine whether the port is open or filtered |

A reachable port does not guarantee successful authentication.

---

# 9. Lab Credentials and Accounts

Dedicated accounts are required for authentication and enumeration exercises.

Do not use personal accounts, production credentials, or reused passwords.

### Recommended Lab Accounts

| Account | Purpose |
|---|---|
| `lab_user` | Basic authentication |
| `lab_admin` | Controlled administrative exercises |
| `domain_user` | Active Directory exercises |
| `linux_user` | SSH exercises |
| `sql_user` | MSSQL exercises |

### Credential Types

| Credential Type | Description |
|---|---|
| Username | Account identifier |
| Password | Password-based authentication |
| NTLM Hash | NTLM authentication material |
| Kerberos Ticket | Kerberos authentication material |
| AES Key | Kerberos encryption key |

### Documentation Placeholders

Use the following placeholders in academy examples:

```text
<lab_username>
<lab_password>
<lab_domain>
<NT_HASH>
<AES_KEY>
<authorized_target>
<domain_controller_fqdn>
```

### Credential Security Rules

- Never commit real passwords to Git.
- Never publish NTLM hashes.
- Protect Kerberos ticket caches.
- Restrict access to credential files.
- Use dedicated lab accounts.
- Avoid storing secrets in command history.
- Remove temporary credentials when no longer required.

---

# 10. Lab Network Verification

Before using NetExec, verify that the attacker and target machines can communicate.

### Step 1 — Identify Attacker IP

```bash
ip address
```

### Step 2 — Identify Target IP

On Windows:

```powershell
ipconfig
```

On Linux:

```bash
ip address
```

### Step 3 — Test Connectivity

```bash
ping -c 4 <authorized_target>
```

### Step 4 — Inspect Routing

```bash
ip route
```

### Step 5 — Check DNS Resolution

```bash
nslookup <authorized_hostname>
```

### Step 6 — Identify Services

```bash
nmap -sV -p 22,445,389,1433,3389,5985,5986 <authorized_target>
```

### Verification Workflow

```text
Identify Attacker Interface
          |
          v
Identify Target IP
          |
          v
Verify Subnet Configuration
          |
          v
Check Routing
          |
          v
Test Connectivity
          |
          v
Check DNS Resolution
          |
          v
Identify Required Services
          |
          v
Document Lab Configuration
```

---

# 11. NetExec Preparation

NetExec will be installed and tested in the next lab.

For now, verify that the attacker machine has the required prerequisites.

### Required Commands

```bash
python3 --version
```

```bash
git --version
```

```bash
nmap --version
```

```bash
ip address
```

### NetExec Installation Status

At this stage, NetExec does not need to be installed yet.

The installation process will be covered in:

**Lab 02 — NetExec Installation**

### Expected Preparation State

| Component | Expected Status |
|---|---|
| Attacker OS | Ready |
| Python 3 | Available |
| Git | Available |
| Nmap | Available |
| Lab Network | Configured |
| Windows Target | Connected |
| Linux Target | Connected |
| Lab Credentials | Prepared |
| NetExec | Installed in Lab 02 |

---

# 12. Troubleshooting

### Common Environment Problems

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No IP address | Incorrect virtual network adapter | Verify VM network configuration |
| Ping fails | Firewall or network isolation | Check routing and firewall rules |
| Target unreachable | Incorrect target address | Verify target IP |
| DNS resolution fails | Incorrect DNS server | Check DNS configuration |
| SMB unavailable | SMB service disabled | Verify Windows SMB configuration |
| LDAP unavailable | Domain services not configured | Verify Active Directory |
| WinRM unavailable | WinRM not enabled | Verify Windows Remote Management |
| SSH unavailable | SSH service not running | Check OpenSSH service |
| MSSQL unavailable | SQL Server service not running | Verify SQL Server |
| Nmap reports filtered | Firewall filtering traffic | Review authorized lab firewall rules |

### Linux Diagnostic Commands

```bash
ip address
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

```bash
ss -tulpen
```

```bash
systemctl status ssh
```

### Windows Diagnostic Commands

```powershell
ipconfig /all
```

```powershell
route print
```

```powershell
Get-NetIPConfiguration
```

```powershell
Get-NetTCPConnection -State Listen
```

```powershell
Get-NetFirewallProfile
```

### Troubleshooting Workflow

```text
Connection Failure
       |
       v
Check Target IP
       |
       v
Check Network Adapter
       |
       v
Check Routing
       |
       v
Check Firewall
       |
       v
Check Service Status
       |
       v
Check DNS if Hostname Is Used
       |
       v
Retest Connectivity
```

### Important Notes

- Do not assume every connection failure is caused by authentication.
- Check network connectivity before debugging NetExec.
- A service may be available even if ICMP is blocked.
- Verify the actual service port instead of assuming its default.
- Avoid disabling security controls globally.

---

# 13. Lab Environment Documentation

Maintain a record of the lab configuration.

### Example Environment Record

| Field | Example |
|---|---|
| Lab Name | NetExec-Lab |
| Network Range | 192.168.56.0/24 |
| Attacker | Kali Linux |
| Attacker IP | 192.168.56.10 |
| Windows Client | WIN-CLIENT |
| Windows Client IP | 192.168.56.20 |
| Windows Server | WIN-SERVER |
| Windows Server IP | 192.168.56.30 |
| Linux Target | LINUX-TARGET |
| Linux Target IP | 192.168.56.40 |
| Domain | lab.local |
| Domain Controller | win-server.lab.local |

### Recommended Directory Structure

```text
NetExec-Lab/
│
├── configuration/
│   ├── network-topology.md
│   ├── target-inventory.md
│   └── service-inventory.md
│
├── credentials/
│   └── README.md
│
├── evidence/
│   ├── network/
│   ├── enumeration/
│   └── screenshots/
│
└── reports/
    └── lab-notes.md
```

Do not commit actual credentials or sensitive assessment evidence to a public repository.

---

# 14. Security Best Practices

- Use isolated virtual networks.
- Test only authorized systems.
- Keep vulnerable machines disconnected from public networks.
- Use dedicated lab credentials.
- Avoid production account usage.
- Enable only required services.
- Prefer read-only verification during initial preparation.
- Keep operating systems and virtualization software updated.
- Take VM snapshots before changing configurations.
- Document network addresses and service configurations.
- Protect collected evidence and authentication material.

### Snapshot Recommendation

Create snapshots at important milestones:

| Snapshot | Purpose |
|---|---|
| Initial Installation | Clean operating system state |
| Network Configured | Working virtual network |
| Services Configured | Lab services enabled |
| Lab Ready | Environment prepared for NetExec |

Snapshots make it easier to restore the lab after configuration mistakes.

---

# 15. Lab Completion Checklist

### Virtualization

- [ ] Virtualization software is installed.
- [ ] Dedicated lab network is created.
- [ ] Attacker machine is connected.
- [ ] Windows targets are connected.
- [ ] Linux target is connected.
- [ ] Vulnerable targets are isolated.

### Attacker Machine

- [ ] Linux operating system is operational.
- [ ] Python 3 is available.
- [ ] Git is installed.
- [ ] Nmap is installed.
- [ ] Network interfaces are verified.

### Target Machines

- [ ] Windows target is operational.
- [ ] Linux target is operational.
- [ ] Required services are configured.
- [ ] Lab accounts are prepared.
- [ ] Target IP addresses are documented.

### Network

- [ ] IP addresses are verified.
- [ ] Subnet configuration is correct.
- [ ] Routing is checked.
- [ ] Connectivity is tested.
- [ ] DNS configuration is verified where required.
- [ ] Required service ports are identified.

### Security

- [ ] Only authorized targets are included.
- [ ] Production credentials are not used.
- [ ] Sensitive files are protected.
- [ ] Network isolation is verified.
- [ ] Initial VM snapshots are created.

---

# 16. Lab Summary

This lab established the foundation for all upcoming NetExec practical exercises.

The learner should now understand:

| Topic | Result |
|---|---|
| Virtualization | Understands the lab infrastructure |
| Network Isolation | Knows how to separate lab traffic |
| Attacker Machine | Understands the role of the testing system |
| Windows Targets | Understands Windows lab requirements |
| Linux Targets | Understands SSH lab requirements |
| IP Addressing | Can identify target addresses |
| Network Services | Understands common protocol ports |
| Credentials | Knows how to prepare dedicated lab accounts |
| Troubleshooting | Can perform basic network diagnostics |

---

# 17. Next Lab

## Lab 02 — NetExec Installation

The next lab focuses on installing and validating NetExec.

Topics include:

- NetExec installation requirements.
- Python and pipx preparation.
- Installation on Kali Linux.
- Installation on Ubuntu and Debian.
- Installation from the official GitHub repository.
- Version verification.
- Protocol availability.
- Installation troubleshooting.
- Environment validation.

---

# References

- NetExec Documentation: https://www.netexec.wiki/
- NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
- Kali Linux Documentation: https://www.kali.org/docs/
- Ubuntu Server Documentation: https://documentation.ubuntu.com/server/
- Microsoft Learn — Windows Server: https://learn.microsoft.com/windows-server/
- Nmap Reference Guide: https://nmap.org/book/man.html
- VirtualBox Documentation: https://www.virtualbox.org/wiki/Documentation
- VMware Documentation: https://docs.vmware.com/

---

# Document Information

| Field | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 05 — Labs |
| Part | Part 01 — Basic Usage |
| Lab Number | 01 |
| Document | Lab Environment |
| Version | 1.0 |
| Difficulty | Beginner |
| Type | Practical Lab Guide |
| Status | Initial Version |

---

**NetExec Master Academy**

*Learn. Practice. Validate. Document.*

**Authorized Lab Use Only.**