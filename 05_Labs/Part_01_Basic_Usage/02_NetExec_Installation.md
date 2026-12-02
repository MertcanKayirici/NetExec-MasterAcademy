# Lab 02 — NetExec Installation

**Version:** 1.0

**Document Type:** Practical Installation Guide

**Language:** English

**Difficulty Level:** Beginner

**Compatible With:** Linux / Kali Linux / Ubuntu / Debian / WSL 2

**Installation Method:** pipx / APT / Source Installation

**Lab Section:** Part 01 — Basic Usage

---

## Description

This lab covers the installation and initial configuration of NetExec.

NetExec is a network service assessment tool designed to automate security assessment tasks across multiple network protocols.

It supports protocols such as SMB, LDAP, WinRM, MSSQL, SSH, FTP, RDP, WMI, VNC, and NFS.

The recommended installation method on Unix-like systems is `pipx`. It provides an isolated Python environment for NetExec and makes its command-line applications available system-wide.

This lab covers:

- Installing system dependencies.
- Preparing Python and pipx.
- Installing NetExec through pipx.
- Installing NetExec through distribution packages.
- Installing from the GitHub repository.
- Verifying the installation.
- Understanding executable names.
- Updating and removing NetExec.
- Troubleshooting common installation errors.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Installation Objectives

### Learning Objectives

By completing this lab, you should understand how to:

- Identify the required installation dependencies.
- Install NetExec on Kali Linux.
- Install NetExec on Ubuntu and Debian.
- Configure pipx.
- Install NetExec from the official repository.
- Verify the installed version.
- Identify available protocol commands.
- Update an existing installation.
- Diagnose common Python dependency errors.

### Installation Requirements

| Requirement | Description |
|---|---|
| Operating System | Kali Linux, Ubuntu, Debian, or WSL 2 |
| Python | Python 3 |
| pipx | Isolated Python application installer |
| Git | Repository access |
| Rust | Required for certain dependency builds |
| Internet | Required for package and repository downloads |
| Permissions | Administrative permissions for system packages |

### Recommended Installation Method

| Method | Recommendation | Description |
|---|---|---|
| pipx | Recommended | Isolated Python environment |
| APT | Recommended on Kali | Distribution-managed package |
| Git + pipx | Recommended for latest repository version | Installs directly from GitHub |
| Source + UV | Development | Local source installation |
| Poetry | Development | Project dependency management |
| Precompiled Binary | Alternative | Standalone executable |

For this academy, the primary installation method will be **pipx**.

---

# 2. Understanding NetExec Installation

NetExec is distributed as a Python application.

Its dependencies may include Python packages that require native compilation. This is why the installation environment must be prepared correctly.

### Installation Architecture

```text
                 OPERATING SYSTEM
                        |
                        v
                  PYTHON 3
                        |
                        v
                     PIPX
                        |
                        v
              ISOLATED PYTHON ENV
                        |
                        v
                    NETEXEC
                        |
             +----------+----------+
             |          |          |
             v          v          v
            NXC       NETEXEC     NXCDB
          COMMAND     COMMAND    DATABASE
```

### Important Components

| Component | Purpose |
|---|---|
| Python | Runtime environment |
| pipx | Installs Python applications in isolated environments |
| Git | Downloads source code from Git repositories |
| Rust | Compiles certain native dependencies |
| NetExec | Main network assessment application |
| nxcdb | NetExec database interface |

### Why Use pipx?

Installing NetExec directly into the system Python environment can create dependency conflicts with operating system packages.

pipx avoids many of these problems by creating a dedicated virtual environment for each installed application.

Advantages:

- Isolated dependencies.
- Easier application updates.
- Cleaner Python environment.
- System-wide command availability.
- Easier removal and reinstallation.

---

# 3. Installing System Dependencies

Before installing NetExec, prepare the operating system.

The following commands use Debian-based distributions.

### Step 1 — Update Package Lists

```bash
sudo apt update
```

### Step 2 — Upgrade Installed Packages

```bash
sudo apt upgrade
```

### Step 3 — Install Required Packages

```bash
sudo apt install -y python3 python3-pip pipx git
```

### Package Reference

| Package | Purpose |
|---|---|
| python3 | Python runtime |
| python3-pip | Python package installer |
| pipx | Isolated Python application installation |
| git | Repository management |

### Step 4 — Verify Installed Packages

```bash
python3 --version
```

```bash
python3 -m pip --version
```

```bash
pipx --version
```

```bash
git --version
```

### Expected Result

All commands should return version information without errors.

---

# 4. Preparing pipx

pipx is the recommended installation manager for NetExec on Unix-like systems.

### Step 1 — Verify pipx

```bash
pipx --version
```

### Step 2 — Configure PATH

```bash
pipx ensurepath
```

This command configures the user environment so that applications installed by pipx can be executed from the terminal.

### Step 3 — Reload the Shell

Close and reopen the terminal, or reload the appropriate shell configuration.

For Bash:

```bash
source ~/.bashrc
```

For Zsh:

```bash
source ~/.zshrc
```

### Step 4 — Inspect pipx Environment

```bash
pipx environment
```

### Important Directories

| Directory | Purpose |
|---|---|
| `~/.local/bin` | Executable commands |
| `~/.local/share/pipx/venvs` | Isolated application environments |
| pipx shared environment | Shared pipx-managed dependencies |

Exact paths can differ depending on the operating system and pipx configuration.

---

# 5. Installing NetExec with pipx

This is the primary installation procedure for this academy.

### Installation Command

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Installation Process

```text
Execute pipx install
        |
        v
Download NetExec Repository
        |
        v
Prepare Python Environment
        |
        v
Install Dependencies
        |
        v
Build Required Components
        |
        v
Register Executable Commands
        |
        v
Installation Complete
```

### Expected Result

pipx should report that NetExec has been installed successfully.

### Verify Installation

```bash
NetExec --version
```

You can also check:

```bash
nxc --version
```

Depending on the installation and distribution, command aliases may differ. Use the executable commands exposed by your installed version.

### Check Installed Applications

```bash
pipx list
```

### Expected Output Structure

```text
venvs are in /home/<lab_username>/.local/share/pipx/venvs
apps are exposed on your $PATH

package netexec
    - nxc
    - NetExec
```

The exact output and exposed command names may vary between versions.

---

# 6. Installing NetExec on Kali Linux

Kali Linux provides a distribution-managed NetExec package.

This is a convenient installation method when using the version maintained by the Kali package repositories.

### Step 1 — Update Package Lists

```bash
sudo apt update
```

### Step 2 — Install NetExec

```bash
sudo apt install netexec
```

### Step 3 — Verify Installation

```bash
netexec --version
```

### Step 4 — Check Help Output

```bash
netexec --help
```

### Step 5 — Check Available Commands

```bash
command -v netexec
```

```bash
command -v nxc
```

### APT Installation vs pipx

| Feature | APT | pipx |
|---|---|---|
| Package management | Kali repositories | Python application environment |
| Dependency isolation | Distribution-managed | Isolated environment |
| Updates | APT | pipx |
| Installation source | Kali package repository | NetExec GitHub repository |
| Recommended use | Kali-managed installation | Independent Python installation |

### APT Update

```bash
sudo apt update
sudo apt upgrade netexec
```

### Important Notes

- APT and pipx may install different NetExec versions.
- Avoid maintaining multiple installations unless you intentionally need them.
- Check which executable is being used when multiple installation methods are present.

---

# 7. Installing NetExec on Ubuntu and Debian

Ubuntu and Debian can use the same pipx installation workflow.

### Step 1 — Update the System

```bash
sudo apt update
```

### Step 2 — Install Dependencies

```bash
sudo apt install -y python3 python3-pip pipx git
```

### Step 3 — Configure pipx

```bash
pipx ensurepath
```

### Step 4 — Restart the Terminal

Open a new shell session.

### Step 5 — Install NetExec

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Step 6 — Verify

```bash
nxc --version
```

```bash
nxc --help
```

### Ubuntu / Debian Installation Checklist

- [ ] Python 3 installed.
- [ ] pipx installed.
- [ ] Git installed.
- [ ] pipx PATH configured.
- [ ] NetExec installed.
- [ ] Version command works.
- [ ] Help output is available.

---

# 8. Installing NetExec on WSL 2

Windows Subsystem for Linux allows Linux distributions to run inside Windows.

NetExec can be installed inside a supported WSL Linux distribution using the same Unix installation procedure.

### Step 1 — Check WSL Version

Run this command in Windows PowerShell:

```powershell
wsl --list --verbose
```

### Step 2 — Start the Linux Distribution

```powershell
wsl
```

### Step 3 — Verify Linux Distribution

Inside WSL:

```bash
cat /etc/os-release
```

### Step 4 — Update Packages

```bash
sudo apt update
```

### Step 5 — Install Dependencies

```bash
sudo apt install -y python3 python3-pip pipx git
```

### Step 6 — Configure pipx

```bash
pipx ensurepath
```

Restart the WSL shell or reload the relevant shell configuration.

### Step 7 — Install NetExec

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Step 8 — Verify

```bash
nxc --version
```

```bash
nxc --help
```

### WSL Networking Notes

| Component | Consideration |
|---|---|
| WSL Network | Must be able to reach the authorized lab subnet |
| Virtual Machines | Must use compatible virtual networking |
| DNS | Hostname resolution must work where required |
| Firewall | Windows and Linux firewall rules may affect connectivity |
| VPN | May change routing and DNS behavior |

A successful NetExec installation does not guarantee that WSL can reach every virtual machine.

Network connectivity must be verified separately.

---

# 9. Installing Build Dependencies

Some NetExec dependencies may require native compilation.

Rust is recommended by the official Unix installation documentation to help prevent dependency build failures.

### Install Rust

Use the official Rust installation process:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Follow the installer instructions.

### Reload Shell Environment

```bash
source ~/.bashrc
```

### Verify Rust

```bash
rustc --version
```

### Verify Cargo

```bash
cargo --version
```

### Why Is Rust Required?

Some Python packages include native components that must be compiled during installation.

When a compatible prebuilt wheel is unavailable, the installation process may need a compiler toolchain.

### Additional Build Dependencies

On Debian-based distributions, Python development headers may be needed.

```bash
sudo apt install -y python3-dev build-essential
```

Other native dependencies can be required depending on the distribution and Python version.

### Common Build Requirements

| Dependency | Purpose |
|---|---|
| Rust | Native Rust dependency compilation |
| Cargo | Rust package build system |
| python3-dev | Python development headers |
| build-essential | Compiler and build tools |
| Git | Source repository access |

---

# 10. Installing from the GitHub Repository

Installing from the repository is useful when you want to inspect the source code or work with a local copy.

### Official Repository

https://github.com/Pennyw0rth/NetExec

### Step 1 — Clone Repository

```bash
git clone https://github.com/Pennyw0rth/NetExec.git
```

### Step 2 — Enter Project Directory

```bash
cd NetExec
```

### Step 3 — Inspect Repository

```bash
ls -la
```

### Step 4 — Inspect Project Documentation

```bash
cat README.md
```

### Step 5 — Install with UV

The official Unix documentation describes UV as a development installation option.

Install UV through pipx:

```bash
pipx install uv
```

Then install the local project:

```bash
uv tool install .
```

### Step 6 — Run NetExec

```bash
uv run netexec
```

### Source Installation Structure

```text
NetExec/
│
├── nxc/
├── tests/
├── docs/
├── pyproject.toml
├── README.md
├── LICENSE
└── ...
```

The exact repository structure may change between releases.

### When Should You Use Source Installation?

| Scenario | Recommended Method |
|---|---|
| Normal lab usage | pipx |
| Kali managed environment | APT |
| Source code inspection | Git clone |
| Development | UV |
| Dependency debugging | Local source environment |

---

# 11. Post-Installation Verification

A successful package installation should be followed by command and environment verification.

### 11.1 Verify Version

```bash
nxc --version
```

### 11.2 Verify General Help

```bash
nxc --help
```

### 11.3 Verify Executable Location

```bash
command -v nxc
```

```bash
which nxc
```

### 11.4 Verify pipx Installation

```bash
pipx list
```

### 11.5 Verify NetExec Database Command

```bash
nxcdb
```

Use the database command's help output to inspect available workspace operations.

### 11.6 Verify Protocol Availability

```bash
nxc --help
```

Look for the available protocol choices.

Common protocols include:

| Protocol | Description |
|---|---|
| SMB | Windows file sharing |
| LDAP | Directory services |
| WinRM | Windows remote management |
| MSSQL | Microsoft SQL Server |
| SSH | Secure Shell |
| FTP | File Transfer Protocol |
| RDP | Remote Desktop Protocol |
| WMI | Windows Management Instrumentation |
| VNC | Virtual Network Computing |
| NFS | Network File System |

The available protocol list can change between versions and builds.

### Installation Verification Checklist

| Test | Expected Result |
|---|---|
| `nxc --version` | Version information |
| `nxc --help` | Command-line help |
| `command -v nxc` | Executable path |
| `pipx list` | Installed package entry |
| `nxcdb` | Database interface starts |

---

# 12. Understanding NetExec Executable Names

NetExec installations may expose multiple command names.

### Common Command Names

| Command | Description |
|---|---|
| `nxc` | Common short command |
| `netexec` | Main application command |
| `NetExec` | Command name shown in installation documentation |
| `nxcdb` | Database management interface |

### Verify Available Commands

```bash
command -v nxc
```

```bash
command -v netexec
```

```bash
command -v NetExec
```

```bash
command -v nxcdb
```

### Inspect Executable Version

```bash
nxc --version
```

### Important Notes

- Do not assume every installation exposes every alias.
- Linux command names are case-sensitive.
- A missing command may indicate a PATH problem rather than a failed installation.
- Multiple installation methods may cause command resolution conflicts.

---

# 13. Updating NetExec

NetExec should be updated periodically to obtain bug fixes, improvements, and compatibility changes.

The update procedure depends on the installation method.

### 13.1 Update pipx Installation

```bash
pipx upgrade netexec
```

### 13.2 Reinstall from the Repository

```bash
pipx reinstall netexec
```

The official documentation describes this as a way to force a fresh installation from the repository.

### 13.3 Update APT Installation

```bash
sudo apt update
```

```bash
sudo apt upgrade netexec
```

### Update Comparison

| Installation Method | Update Command |
|---|---|
| pipx | `pipx upgrade netexec` |
| pipx fresh reinstall | `pipx reinstall netexec` |
| APT | `sudo apt upgrade netexec` |
| Local source | Pull repository changes and update dependencies |

### Check Version After Updating

```bash
nxc --version
```

### Best Practices

- Record the installed version.
- Avoid updating in the middle of an important lab exercise.
- Keep a known-good VM snapshot.
- Review release notes when changing versions.
- Revalidate commands after major updates.

---

# 14. Removing NetExec

If you need to remove NetExec, use the package manager that installed it.

### 14.1 Remove pipx Installation

```bash
pipx uninstall netexec
```

### 14.2 Remove APT Installation

```bash
sudo apt remove netexec
```

To remove package configuration files as well:

```bash
sudo apt purge netexec
```

### 14.3 Remove Local Repository

If you cloned the repository manually, remove the local directory only when it is no longer needed.

### Installation Removal Comparison

| Installation Method | Removal Method |
|---|---|
| pipx | `pipx uninstall netexec` |
| APT | `sudo apt remove netexec` |
| Local Git clone | Remove local project directory |

### Important Notes

Removing the NetExec application does not necessarily remove its configuration, database, logs, or collected data.

NetExec commonly stores user data under:

```text
~/.nxc/
```

Inspect this directory before removing anything.

Do not delete evidence or assessment data unless you are certain it is no longer required.

---

# 15. Troubleshooting

## 15.1 Command Not Found

**Error:**

```text
nxc: command not found
```

**Possible Causes:**

- pipx executable directory is not in PATH.
- Shell configuration has not been reloaded.
- Installation failed.
- Different command alias is available.

**Diagnostic Commands:**

```bash
pipx list
```

```bash
pipx environment
```

```bash
echo "$PATH"
```

**Suggested Actions:**

```bash
pipx ensurepath
```

Restart the terminal and check again.

---

## 15.2 Rust Build Failure

**Example Error:**

```text
Failed building wheel
```

or:

```text
error: can't find Rust compiler
```

**Possible Cause:**

A dependency requires Rust compilation.

**Suggested Actions:**

Install Rust using the official installer:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Reload the shell:

```bash
source ~/.bashrc
```

Verify:

```bash
rustc --version
```

Retry the NetExec installation after resolving the dependency issue.

---

## 15.3 Missing Python Headers

**Example Error:**

```text
fatal error: Python.h: No such file or directory
```

**Possible Cause:**

Python development headers are missing.

**Suggested Action:**

```bash
sudo apt install python3-dev
```

Then retry the installation.

---

## 15.4 Git Command Not Found

**Error:**

```text
git: command not found
```

**Suggested Action:**

```bash
sudo apt install git
```

Verify:

```bash
git --version
```

---

## 15.5 pipx Command Not Found

**Error:**

```text
pipx: command not found
```

**Suggested Action:**

```bash
sudo apt install pipx
```

Then:

```bash
pipx ensurepath
```

Restart the shell.

---

## 15.6 Python Environment Errors

**Possible Causes:**

- Incompatible Python environment.
- Missing development packages.
- Conflicting package installations.
- Unsupported dependency versions.

**Diagnostic Commands:**

```bash
python3 --version
```

```bash
python3 -m pip --version
```

```bash
pipx list
```

**Suggested Actions:**

- Use a supported Python version.
- Prefer pipx for application installation.
- Avoid forcing packages into the system Python environment.
- Review the original installation error before changing dependencies.

---

## 15.7 Permission Errors

**Example Error:**

```text
Permission denied
```

**Possible Causes:**

- Incorrect directory permissions.
- Installation attempted in a protected directory.
- Incorrect ownership of pipx directories.

**Suggested Actions:**

Inspect the installation environment:

```bash
pipx environment
```

Check the user:

```bash
whoami
```

Avoid running pipx as root unless a specific environment requires it.

---

## 15.8 Multiple NetExec Installations

**Problem:**

Different commands may launch different NetExec versions.

**Diagnostic Commands:**

```bash
which -a nxc
```

```bash
which -a netexec
```

```bash
pipx list
```

**Suggested Actions:**

- Identify the active executable.
- Identify how each version was installed.
- Avoid unnecessary duplicate installations.
- Use the intended package manager for updates and removal.

---

## 15.9 Installation Troubleshooting Matrix

| Problem | Likely Cause | Resolution |
|---|---|---|
| `nxc: command not found` | PATH issue | Run `pipx ensurepath` |
| Rust compiler missing | Missing Rust | Install Rust |
| `Python.h` missing | Missing Python headers | Install `python3-dev` |
| Git not found | Missing Git | Install Git |
| pipx not found | Missing pipx | Install pipx |
| Dependency build failure | Native build requirements | Inspect error and install required build tools |
| Permission denied | Directory permissions | Inspect user and directory ownership |
| Wrong version | Duplicate installations | Inspect executable paths |
| Repository download failure | Network or Git issue | Verify connectivity and repository access |

---

# 16. Installation Best Practices

### Environment Management

- Use pipx for an isolated Python application installation.
- Keep Python and pipx updated.
- Install build tools only when required.
- Avoid unnecessary global Python package installations.
- Use the appropriate package manager for updates.

### Version Management

- Record the installed NetExec version.
- Keep a stable lab environment.
- Avoid uncontrolled updates during exercises.
- Verify the executable after every update.

### Security

- Download NetExec from the official repository or trusted distribution repositories.
- Avoid unofficial modified packages.
- Review installation scripts before executing them.
- Do not run unknown binaries with administrative privileges.
- Keep the attacker environment separated from production systems.

### Academy Standard

For the remaining practical labs, use a consistent NetExec installation method wherever possible.

Recommended:

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

If using Kali's distribution package, record that installation method in the lab environment documentation.

---

# 17. Installation Quick Reference

### Dependencies

```bash
sudo apt update
sudo apt install -y python3 python3-pip pipx git
```

### pipx Configuration

```bash
pipx ensurepath
```

### NetExec Installation

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Kali APT Installation

```bash
sudo apt update
sudo apt install netexec
```

### Version Verification

```bash
nxc --version
```

### Help

```bash
nxc --help
```

### Installed Applications

```bash
pipx list
```

### Update

```bash
pipx upgrade netexec
```

### Reinstall

```bash
pipx reinstall netexec
```

### Uninstall

```bash
pipx uninstall netexec
```

### Executable Location

```bash
command -v nxc
```

---

# 18. Lab Completion Checklist

### System Preparation

- [ ] Python 3 installed.
- [ ] Git installed.
- [ ] pipx installed.
- [ ] pipx PATH configured.
- [ ] Required build dependencies installed if needed.

### NetExec Installation

- [ ] NetExec installed successfully.
- [ ] Installation method documented.
- [ ] Version command works.
- [ ] Help command works.
- [ ] Executable path identified.
- [ ] No unresolved installation errors.

### Environment Verification

- [ ] pipx package list inspected.
- [ ] Available protocol commands inspected.
- [ ] nxcdb availability checked.
- [ ] Duplicate installations checked.
- [ ] Installed version recorded.

---

# 19. Lab Summary

This lab covered the installation and initial validation of NetExec.

| Topic | Result |
|---|---|
| Python Preparation | Understands Python requirements |
| pipx | Understands isolated application installation |
| Kali Installation | Understands APT installation |
| Ubuntu / Debian | Understands pipx installation |
| WSL 2 | Understands Linux installation inside Windows |
| Rust | Understands native dependency compilation |
| GitHub | Understands repository-based installation |
| Verification | Can validate installed commands |
| Updates | Can update NetExec |
| Troubleshooting | Can diagnose common installation problems |

At the end of this lab, NetExec should be installed and ready for basic command-line exercises.

---

# 20. Next Lab

## Lab 03 — Basic Connection

The next lab introduces the basic NetExec connection workflow.

Topics include:

- NetExec command structure.
- Protocol selection.
- Target identification.
- Basic SMB connection checks.
- Connection result interpretation.
- Host availability verification.
- Common connection errors.
- Basic assessment workflow.

The practical exercises will use only authorized targets inside the isolated NetExec lab environment.

---

# References

- NetExec Official Documentation — Unix Installation: https://www.netexec.wiki/getting-started/installation/installation-on-unix
- NetExec Official GitHub Repository: https://github.com/Pennyw0rth/NetExec
- NetExec Post-Installation Setup: https://www.netexec.wiki/getting-started/installation/setting-up-tab-completion
- Kali Linux NetExec Package: https://www.kali.org/tools/netexec/
- pipx Documentation: https://pipx.pypa.io/
- Python Documentation: https://docs.python.org/3/
- Rust Installation: https://www.rust-lang.org/tools/install
- Git Documentation: https://git-scm.com/doc

---

# Document Information

| Field | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 05 — Labs |
| Part | Part 01 — Basic Usage |
| Lab Number | 02 |
| Document | NetExec Installation |
| Version | 1.0 |
| Difficulty | Beginner |
| Type | Practical Installation Guide |
| Status | Initial Version |

---

**NetExec Master Academy**

*Learn. Practice. Validate. Document.*

**Authorized Lab Use Only.**