# 03 - NetExec Installation

> **NetExec Master Academy — Course 03**

---

## 1. Introduction

Before using NetExec, we need to prepare an environment that can run the tool reliably.

NetExec is a Python-based security assessment tool. It can be installed using Python package management tools, directly from its official GitHub repository, or through a standalone Windows executable.

This lesson covers installation methods, dependencies, environment configuration, verification, updates, and common installation problems.

### Installation Methods

| Method | Platform | Description |
|---|---|---|
| pipx | Linux | Recommended installation method |
| pipx | Windows | Python-based installation |
| Git Repository | Linux / Windows | Install directly from source repository |
| Standalone Binary | Windows | Run the prebuilt executable |
| Python ZipApp | Supported platforms | Run a packaged Python application |

**Official Repository:** https://github.com/Pennyw0rth/NetExec

---

## 2. System Requirements

Before installation, make sure the required software is available.

### 2.1 Basic Requirements

| Requirement | Purpose |
|---|---|
| Python | Runtime environment |
| pip | Python package installer |
| pipx | Isolated Python application installation |
| Git | Retrieve NetExec from GitHub |
| Internet Connection | Download packages and dependencies |
| Terminal | Execute commands |

On Windows, additional build tools may be required when installing from source.

### 2.2 Recommended Environment

For this academy, Linux is the primary learning environment.

Recommended setup:

- Kali Linux or Ubuntu
- Python 3
- pipx
- Git
- Terminal access

Windows users can also install NetExec using the official installation instructions.

---

## 3. Understanding pipx

`pipx` is a Python application installer that creates isolated virtual environments for command-line applications.

Unlike installing Python packages globally, pipx keeps each application and its dependencies separate.

### Why Use pipx?

- Prevents dependency conflicts.
- Keeps Python applications isolated.
- Makes application updates easier.
- Provides executable commands through PATH.
- Avoids unnecessary global Python package installations.

### pip vs pipx

| Feature | pip | pipx |
|---|---|---|
| Package installation | Yes | Yes |
| Application isolation | Depends on environment | Automatic |
| Global Python environment | Can modify it | Avoids modifying it |
| CLI application management | Manual | Designed for it |
| Dependency separation | Not automatic | Yes |

For NetExec, pipx is the recommended installation approach in the official project documentation.

---

## 4. Installation on Linux

The official NetExec repository provides a straightforward installation method for Linux.

### 4.1 Update Package Lists

On Debian-based distributions:

```bash
sudo apt update
```

### 4.2 Install Required Packages

Install pipx and Git:

```bash
sudo apt install pipx git -y
```

Verify Git:

```bash
git --version
```

Verify pipx:

```bash
pipx --version
```

### 4.3 Configure pipx

Run:

```bash
pipx ensurepath
```

This configures the executable directory in your PATH.

Restart the terminal if necessary.

### 4.4 Install NetExec

Install directly from the official repository:

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

pipx will:

1. Retrieve the repository.
2. Prepare an isolated Python environment.
3. Install NetExec and its dependencies.
4. Create the executable command.

### 4.5 Verify Installation

Run:

```bash
nxc --help
```

You should see the NetExec command-line help information.

Check the installed version:

```bash
nxc --version
```

The output should display the installed NetExec version.

---

## 5. Installation on Kali Linux

Kali Linux is a Debian-based distribution commonly used for penetration testing and security research.

The Linux installation method also applies to Kali.

### Step 1: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install Dependencies

```bash
sudo apt install pipx git python3 -y
```

### Step 3: Configure pipx

```bash
pipx ensurepath
```

### Step 4: Install NetExec

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Step 5: Verify

```bash
nxc --help
```

```bash
nxc --version
```

### Installation Checklist

- [ ] Python is installed.
- [ ] Git is installed.
- [ ] pipx is installed.
- [ ] PATH is configured.
- [ ] NetExec installation completed.
- [ ] `nxc --help` works.
- [ ] Version information is displayed.

---

## 6. Installation on Ubuntu

Ubuntu follows the same general installation procedure.

### Step 1: Update Package Lists

```bash
sudo apt update
```

### Step 2: Install Dependencies

```bash
sudo apt install python3 python3-pip pipx git -y
```

### Step 3: Configure pipx

```bash
pipx ensurepath
```

### Step 4: Install NetExec

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Step 5: Verify Installation

```bash
nxc --help
```

```bash
nxc --version
```

**Note:** Package availability can vary between Ubuntu releases. If a package cannot be found through APT, consult the official pipx installation instructions.

---

## 7. Installation on Windows

NetExec supports Windows installation through Python and pipx.

The official documentation also provides a standalone executable option.

### 7.1 Prerequisites

For the Python-based installation, prepare:

- Python
- Git
- Rust
- Visual C++ Build Tools
- pipx

Official downloads:

| Software | Website |
|---|---|
| Python | https://www.python.org/downloads/windows/ |
| Git | https://git-scm.com/download/win |
| Rust | https://www.rust-lang.org/tools/install |
| Visual C++ Build Tools | https://visualstudio.microsoft.com/visual-cpp-build-tools/ |

Git and Rust are required for the documented source installation workflow. Build tools may be needed for native dependencies.

### 7.2 Verify Python

Open PowerShell:

```powershell
python --version
```

Verify pip:

```powershell
python -m pip --version
```

### 7.3 Install pipx

```powershell
python -m pip install pipx
```

### 7.4 Configure PATH

```powershell
python -m pipx ensurepath
```

Restart PowerShell after configuring PATH.

### 7.5 Install NetExec

```powershell
python -m pipx install git+https://github.com/Pennyw0rth/NetExec
```

### 7.6 Verify Installation

```powershell
NetExec
```

Depending on the installation and command aliases, the executable may also be available as:

```powershell
nxc --help
```

---

## 8. Windows Standalone Installation

Windows users who do not want to prepare a Python development environment can use the official standalone executable.

### Installation Steps

1. Open the official NetExec GitHub repository.
2. Navigate to the Releases section.
3. Download the latest Windows binary.
4. Extract the downloaded archive.
5. Open a terminal in the extracted directory.
6. Execute the binary.

Official repository:

https://github.com/Pennyw0rth/NetExec/releases

**Important:** Download executables only from the official project release page. Verify the release information before running downloaded files.

---

## 9. Python Virtual Environment Installation

A Python virtual environment provides an isolated environment for Python packages.

Although pipx is preferred for installing NetExec as a command-line application, understanding virtual environments is useful when working with the source code.

### 9.1 Create a Virtual Environment

```bash
python3 -m venv netexec-env
```

### 9.2 Activate the Environment

Linux:

```bash
source netexec-env/bin/activate
```

Windows:

```powershell
netexec-env\Scripts\activate
```

### 9.3 Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 9.4 Deactivate the Environment

```bash
deactivate
```

**Note:** This section explains Python environment management. It is not a replacement for the official pipx installation procedure.

---

## 10. Installation from Source

Developers may want to inspect, modify, or contribute to NetExec.

For this purpose, the official GitHub repository can be cloned locally.

### 10.1 Clone the Repository

```bash
git clone https://github.com/Pennyw0rth/NetExec.git
```

### 10.2 Navigate to the Project

```bash
cd NetExec
```

### 10.3 Inspect Repository Files

```bash
ls -la
```

Important project files include:

| File | Purpose |
|---|---|
| `README.md` | Project overview |
| `pyproject.toml` | Python project configuration and dependencies |
| `poetry.lock` | Locked dependency versions |
| `Dockerfile` | Container build instructions |
| `Makefile` | Project automation commands |
| `nxc/` | Main application source code |
| `tests/` | Automated tests |

### 10.4 Install from the Local Repository

For ordinary use, pipx can install directly from the cloned repository:

```bash
pipx install .
```

Run the command from the repository root.

For development work, follow the development instructions in the official repository rather than modifying the isolated production installation.

---

## 11. Updating NetExec

NetExec is actively maintained. Keeping the installation updated helps ensure access to recent fixes and improvements.

### 11.1 Update pipx Installation

```bash
pipx upgrade netexec
```

### 11.2 Reinstall from the Latest GitHub Repository

```bash
pipx install --force git+https://github.com/Pennyw0rth/NetExec
```

### 11.3 Verify the Updated Version

```bash
nxc --version
```

### 11.4 Check Installed pipx Applications

```bash
pipx list
```

This displays applications installed through pipx.

---

## 12. Uninstalling NetExec

If you need to remove NetExec:

```bash
pipx uninstall netexec
```

Verify the remaining pipx applications:

```bash
pipx list
```

Uninstalling NetExec through pipx removes its managed application environment.

It does not automatically remove every separately installed system dependency.

---

## 13. Troubleshooting

Installation problems can occur because of missing dependencies, incorrect PATH configuration, incompatible Python versions, or build failures.

### Problem 1: `nxc: command not found`

Possible cause:

The executable directory is not included in PATH.

Solution:

```bash
pipx ensurepath
```

Restart the terminal.

Check the executable location:

```bash
which nxc
```

### Problem 2: `pipx: command not found`

Possible cause:

pipx is not installed or its executable directory is missing from PATH.

On Debian-based Linux:

```bash
sudo apt install pipx -y
```

Then:

```bash
pipx ensurepath
```

### Problem 3: Git Is Not Installed

Error example:

```text
git: command not found
```

Solution:

```bash
sudo apt install git -y
```

### Problem 4: Python Dependency Installation Fails

Possible causes:

- Unsupported Python version.
- Missing system development dependencies.
- Native extension compilation failure.
- Package repository or network problems.

Recommended checks:

```bash
python3 --version
```

```bash
python3 -m pip --version
```

```bash
git --version
```

Review the complete installation error before attempting to install additional dependencies.

### Problem 5: Windows Long Path Error

Some Windows installation operations can encounter path-length limitations.

The official Windows installation documentation describes enabling Windows long paths through the registry.

An administrator can enable the setting with:

```powershell
REG ADD "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
```

Restart the system when required.

**Warning:** Registry changes should only be performed when necessary and with appropriate administrative privileges.

### Problem 6: Permission Errors

Avoid solving Python installation problems by repeatedly using `sudo pip`.

For application installation, prefer pipx and its isolated environment.

---

## 14. Installation Verification

After installation, perform a final verification.

### 14.1 Check NetExec

```bash
nxc --help
```

### 14.2 Check Version

```bash
nxc --version
```

### 14.3 Check pipx

```bash
pipx list
```

### 14.4 Check Executable Location

Linux:

```bash
which nxc
```

Windows:

```powershell
Get-Command nxc
```

### 14.5 Inspect Available Protocols

```bash
nxc --help
```

Review the available protocol choices and global command-line options.

### Expected Result

A successful installation should provide:

- A working NetExec executable.
- Access to the general help output.
- Version information.
- Access to protocol-specific help.
- A correctly configured Python application environment.

---

## 15. Best Practices

Follow these practices when maintaining a NetExec installation:

1. Prefer pipx for normal Linux installations.
2. Use the official NetExec repository as the installation source.
3. Avoid modifying system-managed Python packages unnecessarily.
4. Keep Python and installation dependencies maintained.
5. Verify the executable after every installation or upgrade.
6. Avoid mixing multiple NetExec installations without understanding PATH precedence.
7. Keep a record of the installed NetExec version.
8. Use a dedicated development environment when modifying source code.
9. Review official release notes before major updates.

---

## 16. Practical Exercise

### Exercise 1 — Environment Verification

Check whether the following tools are installed:

```bash
python3 --version
```

```bash
git --version
```

```bash
pipx --version
```

### Exercise 2 — NetExec Installation

Install NetExec using pipx:

```bash
pipx install git+https://github.com/Pennyw0rth/NetExec
```

### Exercise 3 — Installation Verification

Execute:

```bash
nxc --help
```

```bash
nxc --version
```

### Exercise 4 — Protocol Help

Inspect SMB help:

```bash
nxc smb --help
```

Inspect LDAP help:

```bash
nxc ldap --help
```

Inspect WinRM help:

```bash
nxc winrm --help
```

### Exercise 5 — Installation Documentation

Record the following information:

| Item | Your Result |
|---|---|
| Operating System | |
| Python Version | |
| pipx Version | |
| NetExec Version | |
| Installation Method | |
| Installation Status | |

---

## 17. Key Takeaways

After completing this lesson, you should understand:

- NetExec installation requirements.
- The purpose of Python and pipx.
- How to install NetExec on Linux.
- How to install NetExec on Kali Linux and Ubuntu.
- How to install NetExec on Windows.
- How to use the standalone Windows executable.
- How to clone the official repository.
- How to update and uninstall NetExec.
- How to troubleshoot common installation errors.
- How to verify a successful installation.

---

## 18. Next Lesson

Now that NetExec is installed, we can begin examining how the application works internally.

In the next lesson, we will explore its architecture, application components, protocol implementations, modules, and internal organization.

**Next:** `04_NetExec_Architecture.md`

---

## References

### Official NetExec Resources

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Documentation](https://www.netexec.wiki/)
- [Installation on Unix](https://www.netexec.wiki/getting-started/installation/installation-on-unix)
- [Installation on Windows](https://www.netexec.wiki/getting-started/installation/installation-on-windows)

### Python Resources

- [Python Official Website](https://www.python.org/)
- [Python Virtual Environments](https://docs.python.org/3/library/venv.html)
- [pip Documentation](https://pip.pypa.io/en/stable/)
- [pipx Documentation](https://pipx.pypa.io/stable/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>