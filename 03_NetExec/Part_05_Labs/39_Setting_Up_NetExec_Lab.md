# Lesson 39 — Setting Up NetExec Lab

**Part:** 05 — Practical Labs  
**Level:** Beginner to Intermediate  
**Tool:** NetExec (NXC)  
**Focus:** Laboratory Design, Installation, Configuration, Verification

---

## 1. Overview

Before performing practical NetExec exercises, we need a controlled laboratory environment.

A laboratory allows us to study network protocols, authentication, enumeration, and service behavior without interacting with systems outside our authorization.

In this lesson, we will:

1. Design an isolated laboratory.
2. Prepare a Linux environment.
3. Install NetExec.
4. Verify the installation.
5. Understand NetExec's configuration directory.
6. Prepare target machines.
7. Test basic network connectivity.
8. Create a dedicated assessment workspace.

### Laboratory philosophy

Our laboratory will use virtual machines and an isolated virtual network.

The recommended architecture is:

- Linux machine: NetExec operator environment.
- Windows Server: Active Directory Domain Controller.
- Windows Client: Domain member machine.
- Optional Linux Server: SSH and additional protocol testing.

<escape>All</escape> machines should remain inside the authorized laboratory network.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain the purpose of an isolated security laboratory.
- Understand the relationship between operator and target machines.
- Prepare a Linux environment for NetExec.
- Install NetExec using an appropriate installation method.
- Verify the installed version and available protocols.
- Locate NetExec's configuration directory.
- Understand basic network connectivity requirements.
- Prepare an initial laboratory workspace.
- Identify common installation and environment problems.

---

## 3. Laboratory Architecture

### 3.1 Recommended architecture

Our initial laboratory will contain three primary components.

| Machine | Role | Operating System |
|---|---|---|
| Operator | Runs NetExec | Kali Linux or Ubuntu |
| Server | Active Directory Domain Controller | Windows Server |
| Client | Domain-joined workstation | Windows 10/11 |

An optional fourth machine can be used for Linux protocol exercises.

### 3.2 Architecture diagram

```text
              ISOLATED LAB NETWORK
                 192.168.56.0/24
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
    +-----------+  +-------------+  +-------------+
    |  Linux    |  | Windows     |  | Windows     |
    | Operator  |  | Server      |  | Client      |
    |           |  |             |  |             |
    | NetExec   |  | AD / DNS    |  | Domain      |
    | NXC       |  | Domain      |  | Member      |
    +-----------+  | Controller  |  +-------------+
                   +-------------+
```

The example network is a planning reference. Your actual addresses depend on your virtualization platform and network configuration.

### 3.3 Why isolation matters

An isolated network helps prevent accidental interaction with:

- Public IP addresses.
- Personal devices.
- Office networks.
- University networks.
- Unrelated virtual machines.
- Systems outside the approved assessment scope.

For the initial exercises, use a host-only or internal virtual network.

Avoid using bridged networking for the target machines unless there is a specific, authorized reason.

### 3.4 Virtualization options

You can use:

- Oracle VirtualBox.
- VMware Workstation.
- Hyper-V.

The important requirement is the ability to create an isolated network connecting the laboratory machines.

---

## 4. Preparing the Operator Environment

NetExec is primarily used from a Linux environment in this academy.

Recommended choices:

- Kali Linux.
- Ubuntu.
- Another supported Debian-based Linux distribution.

If you are using Windows with WSL2, Ubuntu can serve as your Linux operator environment. However, remember that WSL networking and virtual-machine networking may require additional configuration.

### Step 1: Open the Linux terminal

Check the operating system:

```bash
cat /etc/os-release
```

Check the current user:

```bash
whoami
```

Check the architecture:

```bash
uname -m
```

Check the Python version:

```bash
python3 --version
```

### Step 2: Update package information

On Ubuntu or Kali:

```bash
sudo apt update
```

Optionally install available updates:

```bash
sudo apt upgrade
```

### Step 3: Install basic dependencies

```bash
sudo apt install -y python3 python3-pip pipx git
```

Check the installed tools:

```bash
python3 --version
pipx --version
git --version
```

**Why pipx?**

NetExec is a Python application with multiple dependencies.

Installing it through pipx gives it an isolated Python environment instead of mixing its dependencies with the operating system's Python packages.

This is particularly important on modern Debian-based systems that enforce externally managed Python environments.

---

## 5. Installing NetExec

There are multiple installation methods.

The appropriate method depends on your Linux distribution and whether you want a distribution-managed package or the latest upstream project version.

### 5.1 Method A — Kali Linux package manager

On Kali Linux, NetExec is available through APT.

Update package information:

```bash
sudo apt update
```

Install NetExec:

```bash
sudo apt install -y netexec
```

Verify:

```bash
nxc --version
```

Check the help menu:

```bash
nxc --help
```

This method uses the version packaged by the Kali distribution.

### 5.2 Method B — pipx installation

The official NetExec installation documentation recommends pipx for Unix environments.

Install the required packages:

```bash
sudo apt install -y pipx git
```

Configure the executable path:

```bash
pipx ensurepath
```

Install NetExec from the official repository:

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

After installation, open a new terminal session if necessary.

Verify:

```bash
nxc --version
```

Also check:

```bash
nxc --help
```

And:

```bash
nxcdb
```

The `nxcdb` command should open the database interface.

### 5.3 Which method should you choose?

| Installation method | Best use |
|---|---|
| APT | Kali or another distribution with an available package |
| pipx | Isolated installation from the upstream repository |
| Development installation | Working on NetExec source code |

For this academy, use one primary installation method per operator environment.

Avoid installing multiple copies without understanding which executable is being used.

### 5.4 Important installation note

NetExec's Unix installation documentation recommends Rust because some dependencies may require compilation.

If installation fails with a Rust-related dependency build error, install Rust using the official Rust installation instructions:

https://www.rust-lang.org/tools/install

If an error mentions `Python.h`, verify that the appropriate Python development headers are installed for your distribution.

Do not immediately force an installation through system Python or bypass package-manager protections.

---

## 6. Verifying the Installation

After installation, verify the tool before moving on to network testing.

### Step 1: Check the executable

```bash
which nxc
```

Depending on the installation method, the command may resolve to a different location.

### Step 2: Check the version

```bash
nxc --version
```

### Step 3: Review the main help menu

```bash
nxc --help
```

### Step 4: Review protocol availability

The help menu should display the protocol commands supported by the installed version.

Common protocols include:

| Protocol | Purpose |
|---|---|
| SMB | Windows file sharing |
| LDAP | Directory services |
| WinRM | Windows Remote Management |
| MSSQL | Microsoft SQL Server |
| SSH | Secure Shell |
| RDP | Remote Desktop Protocol |
| VNC | Remote desktop service |
| NFS | Network File System |
| FTP | File Transfer Protocol |

The exact list can change between versions and packages.

### Step 5: Check protocol-specific help

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

```bash
nxc winrm --help
```

This confirms that the executable can load its protocol interfaces.

### Step 6: Verify the database interface

```bash
nxcdb
```

Use its help menu to review available commands.

**Expected result:** NetExec and its database interface are available from the terminal.

---

## 7. Understanding NetExec's Configuration Directory

NetExec maintains a home directory for configuration and other operational data.

The default directory is:

```text
~/.nxc/
```

The configuration file is:

```text
~/.nxc/nxc.conf
```

The directory can contain configuration and data generated during normal use.

### Step 1: Check whether the directory exists

```bash
ls -la ~/.nxc/
```

If it has not been created yet, it may appear after NetExec performs its initial setup or execution.

### Step 2: Locate the configuration file

```bash
ls -l ~/.nxc/nxc.conf
```

### Step 3: Inspect the configuration file

```bash
cat ~/.nxc/nxc.conf
```

Do not modify settings without understanding their purpose.

### Step 4: Understand NXC_PATH

NetExec supports changing its data directory through the `NXC_PATH` environment variable.

Example:

```bash
export NXC_PATH="$HOME/netexec-data"
```

This changes the directory used by NetExec for its operational data.

To inspect the variable:

```bash
echo "$NXC_PATH"
```

For this academy, the default directory is sufficient unless a later exercise requires a separate data location.

---

## 8. Preparing the Laboratory Network

The next step is ensuring that the operator and target machines can communicate.

### 8.1 Choose a virtual network

Configure a host-only or internal network.

Example planning configuration:

| Machine | Example IP |
|---|---|
| Linux Operator | 192.168.56.10 |
| Windows Server | 192.168.56.20 |
| Windows Client | 192.168.56.30 |

These are illustrative addresses, not automatically assigned addresses.

### 8.2 Check the operator IP address

```bash
ip addr
```

Or:

```bash
hostname -I
```

Identify the interface connected to the isolated laboratory network.

### 8.3 Check routing

```bash
ip route
```

Confirm that the expected laboratory network is reachable through the correct interface.

### 8.4 Test basic connectivity

After the target machines have been configured and started:

```bash
ping <authorized_target>
```

For example, if the laboratory server uses the example address:

```bash
ping 192.168.56.20
```

A successful ping indicates that ICMP communication is working.

However, a failed ping does not necessarily mean that the target is unavailable. ICMP may be blocked by the host firewall or network configuration.

### 8.5 Understand service connectivity

Different protocols use different network services.

Common default ports include:

| Protocol | Default Port |
|---|---:|
| SMB | TCP 445 |
| LDAP | TCP/UDP 389 |
| LDAPS | TCP 636 |
| WinRM HTTP | TCP 5985 |
| WinRM HTTPS | TCP 5986 |
| MSSQL | TCP 1433 |
| SSH | TCP 22 |
| RDP | TCP 3389 |
| VNC | Commonly TCP 5900 |

These are default ports. Actual service configurations may differ.

---

## 9. Preparing the Windows Target Machines

NetExec needs target services to communicate with.

For this academy, the primary Windows laboratory will eventually include an Active Directory environment.

### 9.1 Windows Server

The Windows Server machine will act as the Domain Controller.

Its future responsibilities include:

- Active Directory Domain Services.
- DNS.
- Domain user management.
- Domain group management.
- Computer account management.
- LDAP directory services.

Do not configure the entire domain in this lesson. We will prepare it in a later laboratory exercise.

### 9.2 Windows Client

The Windows Client machine will represent a domain-joined workstation.

It will be used to study:

- SMB services.
- Domain authentication.
- Local and domain accounts.
- Windows network enumeration.
- Remote management services where explicitly enabled.

### 9.3 Optional Linux Server

An additional Linux virtual machine can be used for SSH exercises.

It can later provide a controlled target for:

- SSH authentication.
- SSH service availability.
- Linux account access.
- Protocol-specific troubleshooting.

### 9.4 Snapshot strategy

Before making significant changes to virtual machines, create a snapshot.

Recommended snapshot points:

1. Clean operating system installation.
2. Network configuration completed.
3. Domain Controller configured.
4. Domain Client joined.
5. Laboratory fully prepared.

Snapshots make it easier to return to a known state when an exercise changes the environment.

---

## 10. First NetExec Laboratory Test

At this point, NetExec should be installed and the laboratory network should be prepared.

We can perform a basic test against an authorized target.

### Step 1: Confirm the target address

Use the address assigned to the Windows laboratory machine.

### Step 2: Run a basic SMB connection check

```bash
nxc smb <authorized_target>
```

### Step 3: Interpret the result

Possible outcomes:

| Result | Meaning |
|---|---|
| Host responds and SMB information appears | SMB communication succeeded |
| Connection timeout | The connection did not complete within the expected time |
| Connection refused | The service is not accepting the connection |
| Host unreachable | Network connectivity may be unavailable |
| Name resolution error | The hostname could not be resolved |

Do not assume that every failed connection is an installation problem.

The issue may be related to:

- Virtual network configuration.
- Windows firewall settings.
- SMB service availability.
- Incorrect target address.
- DNS configuration.

### Step 4: Review the output

Record:

- Target address.
- Hostname, if identified.
- Domain or workgroup information, if available.
- Operating system information, if available.
- Connection result.
- Error messages.

Do not attempt authentication or additional enumeration until the basic service connection is understood.

---

## 11. Creating the Academy Workspace

NetExec's database interface helps separate assessment data.

We will create a dedicated workspace for this academy.

### Step 1: Open the database interface

```bash
nxcdb
```

### Step 2: Create the workspace

Inside the interface:

```text
workspace create netexec_master_academy
```

### Step 3: List available workspaces

```text
workspace list
```

### Step 4: Select the academy workspace

```text
workspace netexec_master_academy
```

### Step 5: Review the database help

```text
help
```

### Important

Database commands may vary between versions.

If a command is not recognized, use the interface's help output instead of assuming that the syntax from another version is valid.

### Expected result

You now have a dedicated workspace for the upcoming practical exercises.

---

## 12. Common Installation and Environment Problems

### Problem 1 — `nxc: command not found`

Possible cause:

The executable directory is not included in the shell's PATH.

Check:

```bash
echo "$PATH"
```

For pipx installations:

```bash
pipx ensurepath
```

Open a new terminal session and try again.

### Problem 2 — `pipx: command not found`

Install pipx:

```bash
sudo apt install pipx
```

Then:

```bash
pipx --version
```

### Problem 3 — `externally-managed-environment`

This usually means that the operating system protects its managed Python environment.

Use pipx for the application installation rather than forcing a system-wide pip installation.

### Problem 4 — Rust dependency compilation failure

Check whether Rust is installed:

```bash
rustc --version
```

Check Cargo:

```bash
cargo --version
```

If either command is unavailable, follow the official Rust installation procedure.

### Problem 5 — `Python.h: No such file or directory`

The required Python development headers may be missing.

Install the appropriate development package for the Python version used by your distribution.

For Debian-based systems, the package is commonly:

```bash
sudo apt install python3-dev
```

### Problem 6 — NetExec cannot reach the Windows machine

Check:

1. Whether both virtual machines are running.
2. Whether they use the same isolated virtual network.
3. Whether the target IP address is correct.
4. Whether the target service is running.
5. Whether the firewall permits the required traffic.
6. Whether routing is configured correctly.

### Problem 7 — `nxcdb` cannot be found

Check whether NetExec was installed successfully and whether the installation method exposes the database executable.

For pipx:

```bash
pipx list
```

If the application is missing, review the installation output and reinstall only after diagnosing the problem.

---

## 13. Practical Exercises

Complete these exercises in your laboratory.

### Exercise 1 — Environment Inventory

Record the following:

| Item | Your Result |
|---|---|
| Operating System | |
| Python Version | |
| NetExec Version | |
| Installation Method | |
| NetExec Executable Path | |
| Database Interface | |

### Exercise 2 — Installation Verification

Run:

```bash
nxc --version
```

```bash
nxc --help
```

```bash
nxc smb --help
```

```bash
nxcdb
```

Explain what each command verifies.

### Exercise 3 — Network Preparation

1. Create an isolated virtual network.
2. Connect the Linux operator machine.
3. Connect a Windows laboratory machine.
4. Identify their IP addresses.
5. Verify basic connectivity.
6. Document any network problems.

### Exercise 4 — Configuration Inspection

Inspect:

```bash
ls -la ~/.nxc/
```

If the configuration file exists, inspect:

```bash
cat ~/.nxc/nxc.conf
```

Explain the purpose of the NetExec home directory.

### Exercise 5 — Workspace Creation

Create:

```text
netexec_master_academy
```

Verify that it appears in the workspace list.

### Exercise 6 — First SMB Connection

After configuring an authorized Windows SMB target:

```bash
nxc smb <authorized_target>
```

Record the output and explain whether the service connection succeeded.

---

## 14. Knowledge Check

**Question 1:** What is the primary purpose of an isolated laboratory?

A. To increase internet bandwidth.  
B. To prevent accidental interaction with unauthorized systems.  
C. To disable authentication.  
D. To replace the operating system.

**Question 2:** Which installation tool is recommended by NetExec's Unix installation documentation?

A. pipx  
B. npm  
C. Composer  
D. NuGet

**Question 3:** What is the default NetExec configuration directory?

A. `/etc/netexec/`  
B. `~/.nxc/`  
C. `/var/netexec/`  
D. `/tmp/nxc/`

**Question 4:** Which command displays the NetExec version?

A. `nxc -vversion`  
B. `nxc --version`  
C. `nxc version --all`  
D. `nxc /version`

**Question 5:** What does a successful ping establish?

A. SMB authentication succeeded.  
B. Administrator privileges are available.  
C. ICMP communication succeeded.  
D. LDAP enumeration is complete.

**Question 6:** What is the purpose of a NetExec workspace?

A. To separate assessment data.  
B. To change a Windows password.  
C. To configure DNS automatically.  
D. To install Python.

**Question 7:** Which default TCP port is associated with SMB?

A. 22  
B. 3389  
C. 445  
D. 1433

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | C |
| 6 | A |
| 7 | C |

---

## 16. Key Takeaways

- NetExec should be used in a controlled, authorized environment.
- An isolated virtual network is the foundation of the academy laboratory.
- Linux is the primary operator environment in this course.
- pipx provides an isolated installation for Python applications.
- APT is also an option on distributions that package NetExec.
- The installed version should be verified before following command examples.
- NetExec stores its default configuration and operational data under `~/.nxc/`.
- Basic connectivity and service availability are separate concepts.
- Workspaces help keep assessment data organized.
- Virtual machine snapshots make laboratory recovery easier.

---

## 17. Next Lesson

**Lesson 40 — First NetExec Connection**

In the next lesson, we will establish our first controlled NetExec connection.

We will study:

- Target identification.
- Basic protocol selection.
- SMB connection testing.
- Connection output.
- Host information.
- Common connection errors.
- Recording the first successful laboratory result.

---

## 18. References

1. NetExec Official Documentation — Installation on Unix: https://www.netexec.wiki/getting-started/installation/installation-on-unix
2. NetExec Official Documentation — Installation on Windows: https://www.netexec.wiki/getting-started/installation/installation-on-windows
3. NetExec Official Documentation — Post Installation Setup: https://www.netexec.wiki/getting-started/installation/setting-up-tab-completion
4. NetExec GitHub Repository: https://github.com/Pennyw0rth/NetExec
5. Kali Linux Tools — NetExec: https://www.kali.org/tools/netexec/
6. Kali Linux Documentation — Installing Python Applications via pipx: https://www.kali.org/docs/general-use/python3-external-packages/
7. Rust Official Installation Guide: https://www.rust-lang.org/tools/install

---

**NetExec Master Academy**  
**Part 05 — Practical Labs**  
**Lesson 39 — Setting Up NetExec Lab**

*Build the lab. Verify the environment. Understand every connection.*