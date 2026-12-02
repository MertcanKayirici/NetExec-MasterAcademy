# Quiz 01 — Fundamentals

## NetExec Master Academy

**Part:** 01 — Fundamentals  
**Difficulty:** Beginner  
**Question Count:** 30  
**Question Type:** Multiple Choice  
**Recommended Time:** 35–45 minutes  
**Passing Score:** 70%

---

## Instructions

- Select the single best answer for each question.
- Each question has four possible answers.
- Only one answer is correct.
- Each correct answer is worth one point.
- No negative marking is applied.
- Complete the quiz before consulting the answer key.

**Important:** These questions evaluate fundamental NetExec knowledge and responsible assessment practices.

---

# Section 1 — NetExec Fundamentals

### Question 1

What is NetExec primarily designed for?

A. Developing desktop applications  
B. Assessing network services and environments  
C. Managing database backups  
D. Creating operating system images  

### Question 2

Which command is commonly used to display NetExec's general help information?

A. `nxc --help`  
B. `nxc --install`  
C. `nxc --start`  
D. `nxc --config`  

### Question 3

Which command displays the installed NetExec version?

A. `nxc --status`  
B. `nxc --version`  
C. `nxc --update-info`  
D. `nxc -v-all`  

### Question 4

What does the protocol argument specify in a basic NetExec command?

A. The operating system of the local machine  
B. The type of service or protocol to assess  
C. The output file format  
D. The user's permission level  

### Question 5

Which of the following is a valid general NetExec command structure?

A. `nxc <protocol> <target> [options]`  
B. `nxc <username> <protocol> <password>`  
C. `nxc <output> <target> <protocol>`  
D. `nxc <target> install <protocol>`  

---

# Section 2 — Installation and Environment

### Question 6

Why should NetExec be installed in an isolated Python environment when possible?

A. To increase network bandwidth  
B. To prevent dependency conflicts with other Python projects  
C. To disable Python package management  
D. To bypass operating system security controls  

### Question 7

Which command is commonly used to create a Python virtual environment?

A. `python -m venv .venv`  
B. `python --create-package .venv`  
C. `pip install venv --system`  
D. `nxc --venv create`  

### Question 8

What is the purpose of activating a Python virtual environment?

A. To connect to a remote server  
B. To use the environment's isolated Python and installed packages  
C. To automatically update NetExec  
D. To enable administrator privileges  

### Question 9

After installation, what is a useful first verification step?

A. Immediately scan an entire network  
B. Check the installed version and available help options  
C. Delete the Python environment  
D. Disable the firewall  

### Question 10

Why can NetExec command-line options differ between installations?

A. NetExec never uses command-line arguments  
B. Different releases may introduce, modify, or remove functionality  
C. Every operating system uses completely different protocols  
D. Command-line options are randomly generated  

---

# Section 3 — Target Specification

### Question 11

Which example represents an individual target?

A. `<authorized_target>`  
B. `<lab_username>`  
C. `<lab_password>`  
D. `<module_name>`  

### Question 12

Which format commonly represents an IPv4 address range using CIDR notation?

A. `192.168.1.0/24`  
B. `192.168.1.0:24`  
C. `192.168.1.0-24`  
D. `192.168.1.0\24`  

### Question 13

What is the primary benefit of using a target file?

A. It automatically grants administrator access  
B. It allows multiple targets to be supplied in an organized manner  
C. It disables authentication requirements  
D. It guarantees every target is reachable  

### Question 14

What should be verified before supplying a target range to NetExec?

A. Whether the target range is within the authorized assessment scope  
B. Whether the range contains public DNS servers  
C. Whether the local computer has administrator privileges  
D. Whether the range has exactly 256 addresses  

### Question 15

A target is supplied using a hostname instead of an IP address. What may be required for successful connection?

A. Working name resolution and network connectivity  
B. A new Python installation  
C. A different operating system  
D. A local database server  

---

# Section 4 — Authentication Fundamentals

### Question 16

Which options are commonly used to provide a username and password?

A. `-u` and `-p`  
B. `-t` and `-r`  
C. `-o` and `-L`  
D. `-v` and `-h`  

### Question 17

What does the `-d` option commonly represent in NetExec authentication commands?

A. Database output  
B. Domain information  
C. Debugging mode  
D. Destination port  

### Question 18

Why should credentials not be hardcoded into scripts or committed to Git repositories?

A. They increase network latency  
B. They can expose sensitive authentication information  
C. They prevent JSON parsing  
D. They disable protocol enumeration  

### Question 19

What is the purpose of a local authentication option when supported by a protocol?

A. To authenticate using an account local to the target rather than domain authentication  
B. To disable authentication entirely  
C. To create a new domain account  
D. To change the target IP address  

### Question 20

What is the safest approach when testing authentication in a laboratory?

A. Use approved test accounts and follow the defined authentication policy  
B. Try unlimited password combinations  
C. Reuse credentials found on unrelated systems  
D. Ignore account lockout policies  

---

# Section 5 — Command Interpretation

### Question 21

Consider the following command:

```bash
nxc smb <authorized_target>
```

What is its general purpose?

A. Perform an SMB assessment against the specified target without explicitly supplying credentials  
B. Install an SMB server  
C. Create a new Windows user  
D. Modify the target's firewall configuration  

### Question 22

What does a successful network connection indicate?

A. Every service on the target is secure  
B. The specified service was reachable and responded sufficiently for the connection attempt  
C. The current account is automatically an administrator  
D. The target has no security vulnerabilities  

### Question 23

Why is it important to distinguish authentication success from administrative privileges?

A. Successful authentication does not necessarily grant administrative permissions  
B. Every authenticated user is automatically an administrator  
C. Authentication is unrelated to access control  
D. Administrative privileges are determined only by IP address  

### Question 24

What should you do if a NetExec command returns an unexpected error?

A. Immediately repeat the command against a larger target range  
B. Check the syntax, installed version, connectivity, and relevant error output  
C. Delete the operating system  
D. Assume the target is compromised  

### Question 25

What is the main purpose of command output interpretation?

A. To determine what the tool actually observed  
B. To make every command appear successful  
C. To hide unsuccessful operations  
D. To replace evidence with assumptions  

---

# Section 6 — Practical Scenarios

### Question 26

You have permission to assess one SMB server in an isolated laboratory.

Which target specification is most appropriate?

A. An explicitly authorized individual target  
B. The entire organization-wide address space  
C. A randomly selected public IP range  
D. Every device visible on the internet  

### Question 27

Your NetExec installation works, but a command-line option from an older tutorial is rejected.

What should you do first?

A. Assume the target is blocking the command  
B. Inspect the installed version's protocol-specific help output  
C. Disable the local firewall  
D. Reinstall the operating system  

### Question 28

A command authenticates successfully, but you cannot perform an administrative operation.

What is the most reasonable explanation?

A. Authentication succeeded, but the account may lack the required permissions  
B. NetExec automatically grants administrator access  
C. The target must be running Linux  
D. The network connection is necessarily broken  

### Question 29

You are preparing a laboratory report. Which information is most useful to include?

A. Assessment scope, tool version, commands, observations, evidence, and limitations  
B. Only the target's IP address  
C. Only the commands that succeeded  
D. Unverified assumptions about the target  

### Question 30

Which statement best describes responsible NetExec usage?

A. Run every available operation against any reachable system  
B. Use the tool only within authorized scope, understand its impact, and document results accurately  
C. Avoid checking command output  
D. Treat successful authentication as proof of a security vulnerability  

---

# Score Calculation

| Correct Answers | Result |
|---|---|
| 27–30 | Excellent |
| 24–26 | Very Good |
| 21–23 | Good |
| 18–20 | Needs Improvement |
| 0–17 | Review Recommended |

**Passing Score:** 21/30 (70%)

---

# Review Recommendations

After completing the quiz:

- Review questions you answered incorrectly.
- Revisit the corresponding Fundamentals lessons.
- Practice the relevant commands in an authorized environment.
- Verify command syntax using your installed NetExec version.
- Complete the quiz again if necessary.

---

# Completion Record

```text
Quiz: 01 — Fundamentals

Student:
Date:
Correct Answers:
Incorrect Answers:
Score:
Result:

Topics to Review:
1.
2.
3.
```

**End of Quiz 01 — Fundamentals**