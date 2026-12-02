# 53. Credential Management Lab

**Part:** Part 05 — Practical Labs  
**Module:** Credential Management  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Environment:** Authorized Isolated Lab

---

## 1. Overview

Credentials are one of the most important components of network security assessments.

During an authorized assessment, security professionals may work with different authentication materials, including:

- Usernames.
- Passwords.
- NTLM hashes.
- Kerberos-related credentials.
- Certificates.
- Other authentication artifacts.

NetExec provides credential management functionality through its command-line interface and built-in database.

It can automatically store authentication information and other collected data in its local database.

The `nxcdb` utility provides an interactive interface for managing and inspecting this information.

In this lesson, we will examine:

- Credential types.
- Credential input methods.
- Credential database storage.
- Credential IDs.
- The `nxcdb` interface.
- Workspace separation.
- Protocol-specific databases.
- Credential inspection.
- Database export.
- Secure credential handling.

**Authorization requirement:** Use only credentials explicitly provided for your lab or assessment. Never use this lesson to test credentials against systems outside your authorized scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain credential management in NetExec.
2. Identify common credential types.
3. Understand how NetExec stores authentication information.
4. Understand credential IDs.
5. Use the `-id` argument.
6. Open the `nxcdb` interface.
7. List available database commands.
8. Inspect stored credentials.
9. Understand protocol-specific databases.
10. Create and switch workspaces.
11. Export database information.
12. Protect sensitive credential data.

---

## 3. Understanding Credentials

### 3.1 What Is a Credential?

A credential is information used to establish or verify an identity.

For example:

```text
Username: <lab_username>
Password: <lab_password>
Domain: <lab_domain>
```

Credentials can be used to authenticate against different services.

### 3.2 Common Credential Types

| Credential Type | Description |
|---|---|
| Username | Identifies an account |
| Plaintext password | Password in readable form |
| NTLM hash | Hash-based authentication material |
| AES key | Key material used in Kerberos authentication |
| Certificate | Cryptographic identity credential |
| Kerberos ticket | Authentication ticket |
| Credential cache | Stored authentication context |

Not every credential type is supported identically by every protocol.

### 3.3 Authentication vs. Authorization

These concepts are different.

**Authentication:** Determines whether an identity can successfully authenticate.

**Authorization:** Determines what the authenticated identity is allowed to do.

For example:

```text
Valid Credentials
       |
       v
Authentication Successful
       |
       v
Authorization Evaluation
       |
       v
Allowed or Denied Access
```

A successful login does not automatically mean administrator privileges.

---

## 4. Understanding NetExec Credential Storage

NetExec automatically stores used and collected credentials, together with other information, in its local database.

The database is initialized during the first run.

An important characteristic is that NetExec maintains separate protocol databases.

For example:

```text
~/.nxc/
    |
    +── workspaces/
           |
           +── default/
           |      |
           |      +── smb.db
           |      +── ldap.db
           |      +── winrm.db
           |
           +── assessment_lab/
                  |
                  +── smb.db
                  +── ldap.db
```

This is a conceptual representation of the workspace organization.

The exact database files depend on which protocols have been used.

### 4.1 Default Storage Location

NetExec stores workspace databases under:

```bash
~/.nxc/workspaces/
```

This directory should be treated as sensitive.

It may contain:

- Usernames.
- Passwords.
- Hashes.
- Host information.
- Share information.
- Domain information.
- Other assessment findings.

### 4.2 Why Does NetExec Use Separate Databases?

Protocol-specific databases help organize information.

For example:

- SMB findings remain in the SMB database.
- LDAP findings remain in the LDAP database.
- WinRM findings remain in the WinRM database.

This makes protocol-specific information easier to inspect.

---

## 5. Practical Exercise 1 — Verify NetExec Database Initialization

Run a basic authorized lab command:

```bash
nxc smb <authorized_target>
```

This can initialize the NetExec database if it has not already been created.

Inspect the workspace directory:

```bash
ls -la ~/.nxc/
```

Inspect available workspaces:

```bash
ls -la ~/.nxc/workspaces/
```

Do not publish the contents of this directory.

### Record Your Findings

| Property | Result |
|---|---|
| NetExec installed | |
| Database initialized | |
| Workspace directory exists | |
| Default workspace exists | |
| Protocol database created | |

---

## 6. Practical Exercise 2 — Understand Credential Input

NetExec accepts credentials through different command-line arguments.

### 6.1 Username and Password

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

### 6.2 NTLM Hash

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -H <NT_HASH>
```

### 6.3 Domain Context

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

### 6.4 Local Authentication

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

These examples demonstrate individual authentication methods. Use only your assigned lab credentials.

### 6.5 Special Characters

Passwords containing shell-special characters should be quoted.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

The quotes help prevent the shell from interpreting special characters as shell syntax.

For credentials beginning with a dash, NetExec documentation describes using the long argument form:

```bash
nxc smb <authorized_target> \
  -u='<lab_username>' \
  -p='<lab_password>'
```

---

## 7. Practical Exercise 3 — Understand Credential IDs

NetExec assigns identifiers to stored credentials.

A credential ID allows you to reference an existing database entry instead of repeatedly entering the same authentication material.

General syntax:

```bash
nxc <protocol> <target> -id <credential_id>
```

Example:

```bash
nxc smb <authorized_target> -id <credential_id>
```

The credential ID must already exist in the selected database.

### Multiple Credential IDs

NetExec also supports specifying multiple credential IDs:

```bash
nxc smb <authorized_target> -id <credential_id_1> <credential_id_2>
```

Use only the specific credentials approved for the assessment.

### Why Use Credential IDs?

Credential IDs can:

- Reduce repeated command-line input.
- Simplify authorized lab workflows.
- Reference credentials already stored in the database.
- Help organize assessment information.

**Security note:** A credential ID is not a security token or replacement for protecting the underlying database. Anyone with sufficient access to the database may be able to inspect its contents.

---

## 8. Practical Exercise 4 — Open the NetExec Database Interface

NetExec provides a secondary command-line utility named:

```bash
nxcdb
```

Start the interactive interface:

```bash
nxcdb
```

An example prompt:

```text
nxcdb (default) >
```

The prompt identifies the current workspace.

### 8.1 Display Available Commands

Inside `nxcdb`, run:

```text
help
```

The official documentation lists commands such as:

```text
clear_database
creds
dpapi
exit
export
groups
help
hosts
shares
wcc
```

Additional commands may also be available depending on the installed version.

### 8.2 Understand the Interface

The interface provides commands for interacting with the local database.

For example:

| Command | Purpose |
|---|---|
| `help` | Display available commands |
| `creds` | Inspect stored credentials |
| `hosts` | Inspect stored hosts |
| `shares` | Inspect stored shares |
| `groups` | Inspect stored groups |
| `export` | Export supported database information |
| `exit` | Leave the interface |

Use `help <topic>` to inspect available command syntax.

---

## 9. Practical Exercise 5 — Inspect Stored Credentials

Inside `nxcdb`, execute:

```text
creds
```

This displays credential records stored in the active protocol database.

The exact output depends on the database contents and NetExec version.

An illustrative output:

```text
ID    Domain       Username       Type
1     LAB.LOCAL    labuser        plaintext
2     LAB.LOCAL    testuser       hash
```

This is fictional sample data.

### 9.1 Credential Information

When reviewing the results, identify:

- Credential ID.
- Domain.
- Username.
- Credential type.
- Associated assessment context.

Do not copy plaintext passwords or hashes into reports.

### 9.2 Filter Credential Types

The database interface supports credential inspection by type in applicable versions.

For example:

```text
creds plaintext
```

Or:

```text
creds hash
```

Check the installed version's help output for exact filtering syntax.

### 9.3 Why Is This Important?

Credential records can help organize information gathered during an authorized assessment.

However, the database may contain sensitive authentication material.

Access should be restricted to authorized personnel.

---

## 10. Practical Exercise 6 — Use Credential Records

After identifying an approved credential ID, you can reference it through NetExec.

Exit the database interface:

```text
exit
```

Then use the credential ID:

```bash
nxc smb <authorized_target> -id <credential_id>
```

This instructs NetExec to retrieve the corresponding credential from its backend database.

### Important Considerations

Before using a stored credential:

1. Confirm that it belongs to the current assessment.
2. Confirm that the credential is still authorized for use.
3. Confirm the correct workspace.
4. Confirm the protocol context.
5. Avoid exposing the credential in command history or logs.

Do not assume that a credential validated against one system is valid or authorized for every other system.

---

## 11. Practical Exercise 7 — Understand Workspaces

Workspaces allow separate assessment environments to maintain separate databases.

For example:

```text
NetExec
   |
   +── default
   |
   +── internal_lab
   |
   +── client_assessment
   |
   +── training_environment
```

This separation helps prevent unrelated assessment information from being mixed.

### 11.1 Create a Workspace

Inside `nxcdb`:

```text
workspace create academy_lab
```

An illustrative response:

```text
[*] Creating workspace 'academy_lab'
```

The prompt should reflect the selected workspace.

### 11.2 List Workspaces

```text
workspace list
```

Example:

```text
[*] Enumerating Workspaces

default
==> academy_lab
```

### 11.3 Switch Workspaces

```text
workspace default
```

To switch back:

```text
workspace academy_lab
```

### 11.4 Why Are Workspaces Important?

Workspaces provide logical separation for:

- Different lab environments.
- Different clients.
- Different assessment engagements.
- Different training exercises.

They also help reduce accidental mixing of sensitive data.

---

## 12. Practical Exercise 8 — Select a Protocol Database

Each protocol has its own database within the selected workspace.

Inside `nxcdb`, select SMB:

```text
proto smb
```

The prompt changes to something similar to:

```text
nxcdb (academy_lab)(smb) >
```

You are now interacting with the SMB database in the selected workspace.

To return to the workspace-level prompt:

```text
back
```

You can then select another protocol:

```text
proto ldap
```

### Example Database Navigation

```text
nxcdb (academy_lab) >
        |
        v
proto smb
        |
        v
nxcdb (academy_lab)(smb) >
        |
        v
back
        |
        v
nxcdb (academy_lab) >
        |
        v
proto ldap
```

This separation is useful when investigating protocol-specific findings.

---

## 13. Practical Exercise 9 — Export Database Information

NetExec supports exporting information from its database.

Inside `nxcdb`, inspect the export help:

```text
help export
```

The documented export structure includes:

```text
export [creds|hosts|local_admins|shares|signing|keys] [simple|detailed|*] [filename]
```

Available export types and formatting options depend on the selected data type.

### 13.1 Export Host Information

Example:

```text
export hosts simple hosts.csv
```

### 13.2 Export Detailed Host Information

```text
export hosts detailed hosts-detailed.csv
```

### 13.3 Export Share Information

```text
export shares detailed shares.csv
```

### 13.4 Export Credential Information

The documentation also provides credential export functionality.

However, credential exports can contain sensitive authentication material.

For this academy exercise, do not export plaintext passwords, hashes, or other secrets.

Instead, prepare a sanitized inventory containing only:

- Credential ID.
- Username.
- Domain.
- Credential type.
- Validation status.

Do not distribute raw credential exports.

---

## 14. Credential Security

Credential databases are sensitive assessment artifacts.

A compromised database can expose information that may allow unauthorized access to other systems.

### 14.1 Recommended Practices

1. Use separate workspaces for separate assessments.
2. Restrict access to the NetExec configuration directory.
3. Never commit credential databases to Git.
4. Never upload raw credential databases to public storage.
5. Avoid storing plaintext credentials unnecessarily.
6. Encrypt sensitive assessment backups.
7. Remove temporary assessment data according to retention policies.
8. Protect exported files.
9. Avoid sharing terminal output containing secrets.
10. Keep credentials within the approved assessment scope.

### 14.2 Protecting the Workspace Directory

Inspect directory permissions:

```bash
ls -ld ~/.nxc
```

Inspect workspace permissions:

```bash
ls -ld ~/.nxc/workspaces
```

The directory should not be accessible to unauthorized local users.

### 14.3 Git Protection

If your project directory contains assessment files, add appropriate exclusions:

```gitignore
.nxc/
*.db
*.sqlite
*.sqlite3
*credentials*
*secrets*
```

These patterns should be adapted to your project's directory structure.

A `.gitignore` file does not remove files that have already been committed.

---

## 15. Troubleshooting

### 15.1 `nxcdb: command not found`

Possible causes:

- NetExec installation is incomplete.
- The executable directory is not in `PATH`.
- The virtual environment is not activated.

Check:

```bash
which nxc
which nxcdb
```

### 15.2 Credential ID Not Found

Possible causes:

- Incorrect credential ID.
- Wrong workspace.
- Wrong protocol database.
- Credential record does not exist.

Inspect:

```text
workspace list
```

Then select the correct workspace and protocol database.

### 15.3 Empty Credential Database

Possible causes:

- No credentials have been stored.
- You are using a new workspace.
- You selected a different protocol database.
- The authentication information was not successfully stored.

### 15.4 Workspace Confusion

Check the current prompt.

For example:

```text
nxcdb (academy_lab)(smb) >
```

This identifies both the workspace and protocol database.

### 15.5 Database Permission Problems

Possible causes:

- Incorrect filesystem permissions.
- Another process holding a database lock.
- Damaged database files.
- Storage problems.

Do not delete or overwrite database files as an initial troubleshooting step.

Preserve assessment data and investigate the underlying issue.

---

## 16. Practical Exercises

Complete these tasks in your isolated lab.

### Exercise 1 — Initialize the Database

```bash
nxc smb <authorized_target>
```

Inspect:

```bash
ls -la ~/.nxc/workspaces/
```

### Exercise 2 — Open the Database Interface

```bash
nxcdb
```

Display:

```text
help
```

### Exercise 3 — Create a Workspace

```text
workspace create academy_lab
```

### Exercise 4 — Inspect Workspaces

```text
workspace list
```

### Exercise 5 — Select SMB Database

```text
proto smb
```

### Exercise 6 — Inspect Credentials

```text
creds
```

Record only non-secret metadata.

### Exercise 7 — Inspect Hosts

```text
hosts
```

Record the available host information.

### Exercise 8 — Return to Workspace Level

```text
back
```

### Exercise 9 — Export Host Information

```text
proto smb
export hosts simple hosts.csv
```

Verify that the exported file contains only information approved for your lab report.

### Exercise 10 — Prepare a Credential Management Report

Include:

- Workspace name.
- Protocol database.
- Number of credential records.
- Credential types.
- Credential IDs.
- Associated domains.
- Security considerations.
- Exported non-secret findings.

Do not include plaintext passwords, hashes, tickets, or other authentication secrets.

---

## 17. Knowledge Check

**Question 1**

What is the purpose of NetExec's `nxcdb` utility?

A. Install NetExec.  
B. Interact with NetExec's backend database.  
C. Configure Windows Firewall.  
D. Start an RDP session.

**Question 2**

Where are NetExec workspaces stored by default?

A. `/etc/netexec/`  
B. `~/.nxc/workspaces/`  
C. `/var/log/netexec/`  
D. `/tmp/nxc/`

**Question 3**

Which argument references stored credential IDs?

A. `-id`  
B. `-u`  
C. `-p`  
D. `-d`

**Question 4**

Why does NetExec maintain protocol-specific databases?

A. To disable authentication.  
B. To separate protocol-related assessment information.  
C. To replace the workspace system.  
D. To prevent all credential storage.

**Question 5**

Which command creates a workspace in `nxcdb`?

A. `workspace list`  
B. `workspace create academy_lab`  
C. `proto smb`  
D. `creds`

**Question 6**

Which command selects the SMB database?

A. `proto smb`  
B. `workspace smb`  
C. `database smb`  
D. `select smb`

**Question 7**

Why should credential databases be protected?

A. They contain no sensitive information.  
B. They may contain passwords, hashes, and other sensitive assessment data.  
C. They are public configuration files.  
D. They only contain application names.

**Question 8**

Does successful authentication against one target automatically authorize using that credential against every other target?

A. Yes.  
B. No.

---

## 18. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | `nxcdb` provides database interaction. |
| 2 | B | Workspaces are stored under `~/.nxc/workspaces/`. |
| 3 | A | `-id` references stored credential IDs. |
| 4 | B | Protocol databases separate collected information. |
| 5 | B | `workspace create` creates a workspace. |
| 6 | A | `proto smb` selects the SMB database. |
| 7 | B | Credential databases can contain sensitive authentication material. |
| 8 | B | Authorization scope must be respected independently. |

---

## 19. Key Takeaways

1. NetExec stores authentication and assessment information in a local database.
2. `nxcdb` provides an interactive database interface.
3. Credential IDs allow stored credentials to be referenced using `-id`.
4. NetExec maintains protocol-specific databases.
5. Workspaces separate different assessments.
6. `workspace create` creates a new workspace.
7. `workspace list` displays available workspaces.
8. `proto smb` selects the SMB database.
9. `creds` displays stored credential records.
10. `export` supports exporting database information.
11. Credential databases must be protected as sensitive assessment data.
12. Database organization is an important part of professional security assessment workflows.

---

## 20. Next Lesson

**Lesson 54 — Workspace and Database Lab**

In the next lesson, we will focus more deeply on NetExec workspace organization and database operations.

Topics will include:

- Workspace lifecycle.
- Protocol database navigation.
- Host records.
- Share records.
- Group records.
- Credential relationships.
- Database inspection.
- Export workflows.
- Assessment data organization.
- Database security and retention.

---

## 21. References

1. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

2. NetExec Official Wiki — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

3. NetExec GitHub — Connection and Credential Handling  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py

4. NetExec GitHub — Official Repository  
   https://github.com/Pennyw0rth/NetExec

---

**NetExec Master Academy**  
*Manage Credentials. Organize Evidence. Protect Sensitive Data.*