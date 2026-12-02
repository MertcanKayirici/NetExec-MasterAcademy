# 22. Credential Handling

## NetExec Master Academy
**Part 04 — Advanced Usage**

---

## 1. Overview

Credentials are a fundamental part of network security assessments. NetExec supports several ways to provide authentication information, including usernames, passwords, credential files, hashes, and credentials stored in its internal database.

Understanding credential handling is important for:

- Selecting the correct authentication context.
- Working with domain and local accounts.
- Reusing previously collected credentials.
- Organizing credentials across different assessment environments.
- Avoiding accidental exposure of sensitive information.

This lesson focuses on credential management and authentication input. Password spraying and brute-force workflows are covered separately in Lesson 23.

> **Authorization requirement:** Only use credentials against systems and environments for which you have explicit permission.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Understand how NetExec accepts authentication credentials.
2. Use the `-u` and `-p` arguments.
3. Provide credentials through files.
4. Understand domain authentication with `-d`.
5. Distinguish domain authentication from local authentication.
6. Understand the purpose of the `-H` hash argument.
7. Retrieve credentials using database credential IDs.
8. Recognize common credential-handling mistakes.
9. Apply basic credential security practices.

## 3. Understanding Credential Handling

NetExec separates the target, protocol, and authentication information.

The general command structure is:

```bash
nxc <protocol> <target(s)> -u <username> -p <password>
```

| Component | Purpose |
|---|---|
| `nxc` | NetExec command-line executable |
| `<protocol>` | Target protocol, such as SMB or WinRM |
| `<target(s)>` | Authorized target system or systems |
| `-u` | Username |
| `-p` | Password |

For example, using placeholders in an authorized lab:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

NetExec attempts to authenticate using the supplied credentials through the selected protocol.

**Important distinction:** Successful authentication does not automatically mean that the account has administrative privileges or permission to perform every operation.

## 4. Username and Password Arguments

### 4.1 The `-u` Argument

The `-u` argument specifies the username.

```bash
nxc smb <authorized_target> -u <lab_username>
```

A username can also include a domain:

```bash
nxc smb <authorized_target> -u '<lab_domain>\<lab_username>'
```

The domain-qualified format can be useful when working with multiple authentication contexts.

### 4.2 The `-p` Argument

The `-p` argument specifies the password.

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Single quotes are useful when a password contains shell-sensitive characters.

For example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<password_with_special_characters>'
```

The quotes are interpreted by the shell. They are not normally part of the password passed to NetExec.

### 4.3 Credentials Beginning With a Dash

A credential beginning with `-` can be interpreted as a command-line option.

The NetExec documentation describes using the long argument form with `=` to avoid this parsing problem:

```bash
nxc smb <authorized_target> -u='-lab_username' -p='-lab_password'
```

This is a command-line parsing consideration rather than an authentication feature.

## 5. Using Multiple Credentials

NetExec can accept multiple usernames or passwords.

The following examples demonstrate the input format only. They are not instructions to perform password spraying or brute-force attacks.

### 5.1 Multiple Usernames

```bash
nxc smb <authorized_target> -u <username_1> <username_2>
```

### 5.2 Multiple Password Values

```bash
nxc smb <authorized_target> -u <lab_username> -p <password_1> <password_2>
```

When multiple values are provided, NetExec processes them according to its credential-handling logic.

Do not assume that multiple values represent paired credentials. The relationship between usernames and passwords depends on the selected input format and options.

### 5.3 Credential Files

NetExec can read usernames and passwords from files.

Example username file:

```text
lab_user_01
lab_user_02
lab_user_03
```

Example password file:

```text
<lab_password_01>
<lab_password_02>
```

Using these files:

```bash
nxc smb <authorized_target> -u ./users.txt -p ./passwords.txt
```

The `-u` and `-p` arguments can therefore receive file paths instead of individual values.

**Security note:** Credential files must be protected. Do not place real passwords in publicly accessible repositories, shared folders, or unencrypted project archives.

## 6. Domain Authentication

Active Directory environments commonly contain domain accounts and local accounts.

The `-d` argument specifies the domain context for authentication.

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -d <lab_domain>
```

Conceptually:

```text
Domain:   LAB
Username: analyst
Password: <lab_password>
```

The authentication context is associated with the specified domain.

### 6.1 Domain-Qualified Usernames

A domain can also be included directly in the username:

```bash
nxc smb <authorized_target> -u '<lab_domain>\<lab_username>' -p '<lab_password>'
```

These approaches communicate domain information in different parts of the command.

### 6.2 Multi-Domain Environments

An organization may contain multiple domains or trust relationships.

For example:

```text
DOMAIN_A\analyst
DOMAIN_B\operator
```

NetExec's credential documentation describes using domain-qualified usernames in credential files.

When working in a multi-domain environment, keep credentials clearly associated with their originating domain. Do not assume that a username is globally unique.

## 7. Local Authentication

Not every Windows account belongs to an Active Directory domain.

A Windows machine can also have local user accounts.

NetExec provides the `--local-auth` argument for attempting authentication against local accounts.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

### 7.1 Domain Authentication vs. Local Authentication

| Feature | Domain Authentication | Local Authentication |
|---|---|---|
| Account location | Active Directory domain | Individual computer |
| Authentication context | Domain | Target machine |
| Typical account | `DOMAIN\user` | `COMPUTER\user` |
| NetExec option | `-d <domain>` | `--local-auth` |

Consider this example:

```text
Domain account:
CORP\analyst

Local account:
WORKSTATION01\administrator
```

Although both accounts may have the same username, they are not necessarily the same identity.

### 7.2 Why This Difference Matters

Suppose an authorized assessment includes three Windows computers:

```text
PC-01
PC-02
PC-03
```

Each computer might have a local account named `administrator`.

Those accounts can have different passwords and permissions.

Using `--local-auth` tells NetExec to attempt local authentication rather than treating the supplied identity as a domain account.

**Remember:** A successful local login on one computer does not prove that the same credentials work on another computer.

## 8. Hash-Based Credential Input

NetExec also supports hash-based authentication for compatible protocols.

The `-H` argument supplies a hash instead of a plaintext password.

General structure:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NTLM_HASH>
```

A hash can also be supplied in an LM:NT format:

```bash
nxc smb <authorized_target> -u <lab_username> -H '<LM_HASH>:<NT_HASH>'
```

### 8.1 Password vs. Hash Authentication

| Authentication input | Argument | Description |
|---|---|---|
| Plaintext password | `-p` | Supplies a password |
| Hash | `-H` | Supplies a supported password hash |

Hash authentication is protocol-dependent. Not every protocol or authentication mechanism accepts the same credential types.

### 8.2 Local Hash Authentication

The local authentication option can also be used with hash-based authentication:

```bash
nxc smb <authorized_target> -u <lab_username> -H <NTLM_HASH> --local-auth
```

The detailed mechanics and security implications of hash authentication are covered in Lesson 24 — Hash Authentication.

## 9. Credential Database Integration

NetExec automatically maintains a local database for information collected during its operations.

This includes credentials used or obtained during an assessment.

The database is organized by protocol, and workspaces can be used to separate assessment environments.

### 9.1 Credential IDs

NetExec assigns identifiers to credentials stored in its database.

Instead of manually entering the same credentials repeatedly, you can reference a stored credential using `-id`.

General structure:

```bash
nxc <protocol> <target(s)> -id <credential_id>
```

Example:

```bash
nxc smb <authorized_target> -id <credential_id>
```

The credential ID tells NetExec to retrieve the corresponding credential information from its database.

The documentation also supports supplying multiple credential IDs.

### 9.2 Why Credential IDs Are Useful

Consider an authorized assessment where you have already stored several credentials.

Without database integration:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

With a stored credential:

```bash
nxc smb <authorized_target> -id <credential_id>
```

This reduces repeated command-line input and helps maintain an organized assessment workflow.

### 9.3 Credential Database and Workspaces

NetExec uses workspaces to separate assessment data.

For example:

```text
default
├── Assessment_A
├── Assessment_B
└── Assessment_C
```

Each workspace maintains its associated data and databases.

The default workspace and its related databases are stored under:

```text
~/.nxc/workspaces
```

The `nxcdb` utility provides an interactive interface for working with the database.

Start it with:

```bash
nxcdb
```

The interface provides commands for navigating workspaces, selecting protocol databases, and managing stored information.

Example workspace operations:

```text
workspace list
workspace create <workspace_name>
workspace <workspace_name>
```

Example protocol selection:

```text
proto smb
```

The available commands can be inspected from the interactive interface:

```text
help
```

**Important:** The database may contain sensitive authentication material. Protect the workspace directory and its backups as carefully as you protect the original credentials.

## 10. Common Credential-Handling Mistakes

### 10.1 Incorrect Quoting

Incorrect:

```bash
nxc smb <authorized_target> -u <lab_username> -p <password_with_special_characters>
```

A shell may interpret special characters before NetExec receives the value.

Better:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### 10.2 Confusing Domain and Local Accounts

A local account and a domain account can share the same username.

Do not assume they represent the same identity.

Use the appropriate authentication context.

### 10.3 Exposing Passwords in Command History

Commands entered directly into a terminal may be saved in shell history.

For example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

The password may remain visible in places such as:

- Shell history.
- Terminal logs.
- Process arguments.
- Screen recordings.
- Shared command transcripts.

Treat command-line credentials as potentially exposed.

### 10.4 Storing Credentials in Git Repositories

Never commit real credentials or credential databases to Git.

Avoid:

```text
project/
├── credentials.txt
├── passwords.txt
├── workspace.db
└── scripts/
```

Use protected storage, appropriate access permissions, and repository exclusion rules.

### 10.5 Assuming Authentication Means Authorization

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

A successful login does not automatically grant administrative privileges.

Always interpret NetExec output in the context of the protocol and the permissions of the authenticated account.

## 11. Credential Security Best Practices

Use the following practices during authorized security assessments:

1. Use dedicated lab or assessment accounts whenever possible.
2. Avoid placing plaintext passwords directly in scripts.
3. Protect credential files with restrictive filesystem permissions.
4. Never upload credential files or database contents to public repositories.
5. Separate assessment data using workspaces.
6. Avoid sharing terminal logs containing sensitive authentication information.
7. Remove temporary credential files when they are no longer required.
8. Protect database backups and exported credentials.
9. Use only credentials explicitly authorized for the assessment.
10. Follow the organization's credential-retention and data-handling policies.

Example Linux permission command:

```bash
chmod 600 ./credentials.txt
```

This restricts access to the file to its owner.

To exclude sensitive files from Git, consider:

```gitignore
credentials.txt
passwords.txt
*.db
*.sqlite
.env
```

Review exclusion rules carefully. Do not assume that adding a file to `.gitignore` removes it from Git history if it was already committed.

## 12. Practical Exercises

All exercises must be performed in an authorized lab environment.

### Exercise 1 — Basic Credential Input

Construct a NetExec command using:

- Protocol: SMB
- Target: `<authorized_target>`
- Username: `<lab_username>`
- Password: `<lab_password>`

**Goal:** Understand the relationship between the protocol, target, username, and password arguments.

### Exercise 2 — Special Characters

Construct a command using a password containing special characters.

**Goal:** Apply appropriate shell quoting.

### Exercise 3 — Domain Authentication

Construct a command using:

```text
Domain: LAB
Username: analyst
```

**Goal:** Use the `-d` argument correctly.

### Exercise 4 — Local Authentication

Construct an SMB authentication command using:

```text
Username: local_admin
Authentication context: Local machine
```

**Goal:** Apply `--local-auth`.

### Exercise 5 — Credential File Structure

Create a sample file named `users.txt`:

```text
lab_user_01
lab_user_02
lab_user_03
```

Create a separate sample file named `passwords.txt` using non-sensitive lab placeholders.

**Goal:** Understand how NetExec accepts file paths through `-u` and `-p`.

Do not perform password spraying as part of this exercise.

### Exercise 6 — Credential Database

Start the NetExec database interface:

```bash
nxcdb
```

Explore the available help and workspace commands.

**Goal:** Understand how NetExec organizes assessment data and how credential IDs fit into the workflow.

## 13. Knowledge Check

Answer the following questions before checking the answer key.

**Question 1**

Which argument specifies a username?

A. `-p`  
B. `-u`  
C. `-H`  
D. `-d`

**Question 2**

Which argument specifies a plaintext password?

A. `-p`  
B. `-u`  
C. `-id`  
D. `--local-auth`

**Question 3**

What is the purpose of `-d`?

A. Select a database  
B. Specify a domain  
C. Select a target file  
D. Enable debugging

**Question 4**

What does `--local-auth` indicate?

A. Use Kerberos authentication  
B. Authenticate using a local account context  
C. Disable authentication  
D. Export credentials

**Question 5**

Which argument supplies a hash?

A. `-p`  
B. `-u`  
C. `-H`  
D. `-id`

**Question 6**

What does `-id` allow NetExec to do?

A. Select a target IP  
B. Retrieve stored credentials by database ID  
C. Create a new user  
D. Change a workspace

**Question 7**

Where are NetExec workspace databases stored by default?

A. `/etc/nxc/`  
B. `/tmp/nxc/`  
C. `~/.nxc/workspaces`  
D. `/var/log/nxc/`

**Question 8**

Does successful authentication automatically mean that a user has administrative privileges?

A. Yes  
B. No

**Question 9**

Why should credential files be protected?

A. They may contain sensitive authentication information.  
B. They automatically disable NetExec.  
C. They prevent network discovery.  
D. They replace the target specification.

**Question 10**

What is the difference between authentication and authorization?

A. They are identical concepts.  
B. Authentication identifies an account; authorization determines what it can access.  
C. Authentication selects a protocol; authorization selects a target.  
D. Authorization is only relevant to Linux.

## 14. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | `-u` specifies the username. |
| 2 | A | `-p` specifies the password. |
| 3 | B | `-d` specifies the domain context. |
| 4 | B | `--local-auth` attempts local account authentication. |
| 5 | C | `-H` supplies a hash. |
| 6 | B | `-id` retrieves credentials from the database. |
| 7 | C | This is the default workspace directory. |
| 8 | B | Authentication does not automatically grant administrative privileges. |
| 9 | A | Credential files can expose sensitive information. |
| 10 | B | Authentication establishes identity; authorization determines permissions. |

## 15. Key Takeaways

- NetExec supports multiple credential input methods.
- `-u` specifies usernames.
- `-p` specifies plaintext passwords.
- `-H` supplies supported password hashes.
- `-d` specifies a domain context.
- `--local-auth` is used for local account authentication.
- Credential files can be used instead of manually entering individual values.
- `-id` allows stored credentials to be reused through the database.
- `nxcdb` provides an interactive interface for database and workspace management.
- Authentication and authorization are different security concepts.
- Credentials and workspace databases must be protected as sensitive information.

## 16. Next Lesson

**Lesson 23 — Password Authentication**

In the next lesson, we will examine password authentication in greater depth, including how NetExec handles authentication attempts, how credential combinations are processed, and the security considerations surrounding password-based testing.

---

## 17. References

1. [NetExec Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
2. [NetExec Wiki — Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
3. [NetExec Wiki — Checking Credentials (Local)](https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local)
4. [NetExec Official Repository](https://github.com/Pennyw0rth/NetExec)
5. [NetExec Wiki Source — Using Credentials](https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/using-credentials.md)

---

**NetExec Master Academy**  
*Advanced Network Security Assessment & Enumeration*  
**Part 04 — Advanced Usage**  
**Lesson 22 — Credential Handling**