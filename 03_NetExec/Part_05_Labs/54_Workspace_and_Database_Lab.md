# 54. Workspace and Database Lab

**Part:** Part 05 — Practical Labs  
**Module:** Workspace and Database Management  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Environment:** Authorized Isolated Lab

---

## 1. Overview

NetExec maintains a local database to organize information collected during network assessments.

As an assessment progresses, information can accumulate from multiple systems and protocols.

Without proper organization, it becomes difficult to distinguish findings from different environments.

NetExec addresses this through two main concepts:

- **Workspaces:** Separate assessment environments.
- **Protocol databases:** Store information associated with individual protocols.

The `nxcdb` utility provides an interactive interface for navigating and managing this information.

In this lesson, we will explore:

- Workspace organization.
- Protocol-specific databases.
- Host records.
- Share records.
- Group records.
- Credential relationships.
- Database navigation.
- Data export.
- Assessment reporting.
- Database security and retention.

**Authorization requirement:** Perform all practical exercises using your own isolated lab and authorized assessment data.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain NetExec workspace architecture.
2. Create and switch between workspaces.
3. Identify protocol-specific databases.
4. Navigate the `nxcdb` interface.
5. Inspect host records.
6. Inspect share records.
7. Inspect group records.
8. Understand relationships between database records.
9. Export assessment information.
10. Organize assessment findings.
11. Protect database files.
12. Prepare a structured database assessment report.

---

## 3. Understanding Workspace Architecture

### 3.1 What Is a Workspace?

A workspace is a logical environment used to separate assessment data.

For example, imagine conducting three different activities:

- A personal Windows lab.
- A university training environment.
- An authorized company assessment.

Keeping all three environments in one workspace would make information management difficult.

Instead, create separate workspaces.

```text
NetExec
   |
   +── default
   |
   +── academy_lab
   |
   +── university_lab
   |
   +── assessment_environment
```

Each workspace maintains its own protocol databases.

### 3.2 Default Workspace

NetExec uses a workspace named:

```text
default
```

When no other workspace is selected, NetExec uses this workspace.

### 3.3 Workspace Storage

The default workspace directory is:

```bash
~/.nxc/workspaces/
```

A conceptual directory structure:

```text
~/.nxc/
└── workspaces/
    ├── default/
    │   ├── smb.db
    │   ├── ldap.db
    │   ├── winrm.db
    │   └── mssql.db
    │
    └── academy_lab/
        ├── smb.db
        ├── ldap.db
        ├── winrm.db
        └── mssql.db
```

Only databases initialized or used in a workspace will necessarily exist.

The actual files depend on the installed NetExec version and protocols used.

---

## 4. Understanding Protocol Databases

NetExec maintains separate databases for supported protocols.

Examples include:

| Database | Purpose |
|---|---|
| `smb.db` | SMB-related information |
| `ldap.db` | LDAP-related information |
| `winrm.db` | WinRM-related information |
| `mssql.db` | MSSQL-related information |
| `rdp.db` | RDP-related information |
| `ssh.db` | SSH-related information |

The exact set depends on the installed release.

### 4.1 Why Separate Databases?

Protocol separation helps:

- Organize findings.
- Avoid mixing unrelated protocol records.
- Maintain protocol-specific database structures.
- Simplify database navigation.
- Support structured assessment reporting.

### 4.2 Database Technology

NetExec uses SQLite-backed protocol databases.

These database files are local assessment artifacts.

They should be protected because they can contain sensitive information.

---

## 5. Practical Exercise 1 — Inspect Workspace Storage

Start by inspecting the NetExec directory:

```bash
ls -la ~/.nxc/
```

Inspect the workspace directory:

```bash
ls -la ~/.nxc/workspaces/
```

Inspect the default workspace:

```bash
ls -la ~/.nxc/workspaces/default/
```

If the default workspace has been initialized, you may see protocol database files.

### Record Your Findings

| Property | Result |
|---|---|
| NetExec directory exists | |
| Workspace directory exists | |
| Default workspace exists | |
| Protocol database files | |
| Database file sizes | |

Do not publish database contents or sensitive records.

---

## 6. Practical Exercise 2 — Open the Database Interface

Launch:

```bash
nxcdb
```

You should enter an interactive prompt similar to:

```text
nxcdb (default) >
```

Display available commands:

```text
help
```

The documented command list includes:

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

Additional commands may be available.

### 6.1 Understand the Prompt

Consider:

```text
nxcdb (academy_lab)(smb) >
```

This identifies:

- Current workspace: `academy_lab`
- Current protocol database: `smb`

The prompt helps you understand which database you are currently accessing.

---

## 7. Practical Exercise 3 — Workspace Lifecycle

### 7.1 Create a Workspace

Inside `nxcdb`:

```text
workspace create academy_lab
```

Illustrative response:

```text
[*] Creating workspace 'academy_lab'
```

The active workspace should change.

### 7.2 List Workspaces

```text
workspace list
```

Example:

```text
[*] Enumerating Workspaces

default
==> academy_lab
```

The `==>` indicator identifies the active workspace.

### 7.3 Switch Workspaces

Switch to the default workspace:

```text
workspace default
```

Return to the academy workspace:

```text
workspace academy_lab
```

### 7.4 Why Workspace Separation Matters

Imagine collecting information from two independent lab networks.

```text
academy_lab
    |
    +── Windows training systems
    +── SMB findings
    +── LDAP findings

university_lab
    |
    +── University training systems
    +── Different credentials
    +── Different hosts
```

This separation reduces the possibility of mixing assessment findings.

---

## 8. Practical Exercise 4 — Navigate Protocol Databases

Inside `nxcdb`, select the SMB database:

```text
proto smb
```

The prompt should resemble:

```text
nxcdb (academy_lab)(smb) >
```

To return to the workspace-level prompt:

```text
back
```

Select LDAP:

```text
proto ldap
```

### Database Navigation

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
          |
          v
nxcdb (academy_lab)(ldap) >
```

Each protocol database has its own commands.

Use:

```text
help
```

after selecting a protocol to inspect the available commands.

---

## 9. Understanding Host Records

Host records represent systems identified during assessments.

A host record may contain information such as:

- IP address.
- Hostname.
- Domain.
- Operating system.
- Protocol-specific properties.

The exact fields depend on the protocol database.

### 9.1 Inspect Hosts

Select SMB:

```text
proto smb
```

Then:

```text
hosts
```

Illustrative output:

```text
ID   IP              Hostname     Domain       OS
1    192.168.56.50   WIN01        LAB.LOCAL    Windows
2    192.168.56.51   WIN02        LAB.LOCAL    Windows
```

This is fictional example data.

### 9.2 Why Host Records Matter

Host records help create an inventory of assessed systems.

They can answer questions such as:

- Which systems were identified?
- Which domains were observed?
- Which operating systems were detected?
- Which systems were associated with particular findings?

### 9.3 Host Inventory

Use the following table in your lab notes:

| IP Address | Hostname | Domain | Operating System |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## 10. Understanding Share Records

SMB shares are resources made available through the Server Message Block protocol.

A share may provide access to:

- Shared documents.
- Application files.
- Administrative resources.
- Department folders.
- Other network resources.

### 10.1 Inspect Shares

Inside the SMB database:

```text
shares
```

Illustrative output:

```text
ID   Host            Share       Remark
1    192.168.56.50   Public      Public files
2    192.168.56.50   Documents   Shared documents
3    192.168.56.51   Backup      Backup storage
```

This is fictional example data.

### 10.2 Understanding Share Permissions

Share records may contain information about access properties.

Important concepts include:

| Property | Meaning |
|---|---|
| Read | Whether reading is permitted |
| Write | Whether writing is permitted |
| Share name | Name of the SMB resource |
| Remark | Share description |
| Host | System providing the share |

The presence of a share does not automatically mean that every user can access it.

### 10.3 Share Inventory

| Host | Share | Read | Write | Description |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

---

## 11. Understanding Group Records

Active Directory and Windows environments use groups to organize accounts and permissions.

Groups can represent:

- Administrative roles.
- Department membership.
- Application access.
- Resource permissions.
- Organizational structures.

### 11.1 Inspect Groups

Inside a protocol database that supports group records:

```text
groups
```

The exact output and available group information depend on the protocol database and previously collected data.

Illustrative output:

```text
ID   Domain       Group Name
1    LAB.LOCAL    Domain Users
2    LAB.LOCAL    Domain Admins
3    LAB.LOCAL    IT Support
```

This is fictional example data.

### 11.2 Why Group Records Matter

Group information helps security professionals understand access organization.

For example, an account's group memberships may influence:

- System access.
- Administrative permissions.
- Application access.
- Resource authorization.

Group membership alone does not establish that a user has effective access to every resource.

### 11.3 Group Inventory

| Domain | Group Name | Assessment Notes |
|---|---|---|
| | | |
| | | |
| | | |

---

## 12. Understanding Database Relationships

Database records become more useful when considered together.

For example:

```text
Host
 |
 +── Share
 |
 +── User
 |
 +── Administrative Relationship
 |
 +── Protocol Findings
```

A host may be associated with several shares and users.

A user may be associated with multiple hosts.

A share may belong to one host but have multiple access relationships.

### 12.1 Conceptual Relationship Model

```text
+-------------+
|    Host     |
+-------------+
       |
       | 1:N
       |
       v
+-------------+
|    Share    |
+-------------+

+-------------+
|    User     |
+-------------+
       |
       | N:M
       |
       v
+-------------+
|    Host     |
+-------------+
```

This is a simplified conceptual model, not a complete representation of every NetExec database schema.

### 12.2 Why Relationships Matter

Consider these findings:

- A server has three SMB shares.
- One account has administrative access to that server.
- The server belongs to a particular domain.

Together, these findings provide more useful context than isolated records.

---

## 13. Practical Exercise 5 — Inspect Database Information

Complete the following tasks.

First, enter the SMB database:

```text
proto smb
```

Inspect hosts:

```text
hosts
```

Inspect shares:

```text
shares
```

Inspect groups if supported by the selected database:

```text
groups
```

Inspect credentials without copying secrets into your report:

```text
creds
```

### Record Your Findings

| Database Item | Number of Records |
|---|---:|
| Hosts | |
| Shares | |
| Groups | |
| Credentials | |

These counts are specific to your lab database.

---

## 14. Practical Exercise 6 — Export Database Information

NetExec provides an export command through `nxcdb`.

Inspect its syntax:

```text
help export
```

The documented general format is:

```text
export [creds|hosts|local_admins|shares|signing|keys] [simple|detailed|*] [filename]
```

Available options may vary by release.

### 14.1 Export Hosts

```text
export hosts simple hosts.csv
```

### 14.2 Export Detailed Hosts

```text
export hosts detailed hosts-detailed.csv
```

### 14.3 Export Shares

```text
export shares detailed shares.csv
```

### 14.4 Export Signing Information

The export interface also documents a host signing export mode:

```text
export hosts signing signing-hosts.txt
```

This export is intended to produce a list of IP addresses for hosts where signing is enabled.

### 14.5 Export Security Considerations

Exports may contain sensitive assessment information.

Before sharing an export:

1. Review its contents.
2. Remove credentials and secrets.
3. Remove unnecessary internal identifiers.
4. Verify that the recipient is authorized.
5. Store the file securely.

For this lab, focus on host and share exports.

---

## 15. Practical Exercise 7 — Build an Assessment Inventory

Use the information collected from your workspace to prepare a consolidated inventory.

### Host Inventory

| IP | Hostname | Domain | OS |
|---|---|---|---|
| | | | |

### Share Inventory

| Host | Share | Read | Write |
|---|---|---|---|
| | | | |

### Group Inventory

| Domain | Group | Notes |
|---|---|---|
| | | |

### Assessment Summary

```text
Assessment Name:
Workspace:
Assessment Date:

Total Hosts:
Total Shares:
Total Groups:

Important Findings:

Potential Risks:

Recommended Actions:
```

Do not include plaintext passwords, hashes, Kerberos tickets, or other authentication secrets.

---

## 16. Database Maintenance and Retention

Database maintenance is important when working with multiple assessments.

### 16.1 Clear Database

NetExec documents a `clear_database` command.

This operation can remove stored assessment information.

Do not run it against a workspace containing findings you need to preserve.

Before any destructive database operation:

- Confirm the current workspace.
- Confirm the selected protocol database.
- Preserve necessary evidence.
- Confirm that deletion is authorized.
- Verify that backups are available.

For this lesson, inspect the command through:

```text
help clear_database
```

Do not execute the clearing operation as part of the practical exercises.

### 16.2 Backup Considerations

A backup may contain the same sensitive information as the original database.

Protect backups with:

- Restricted filesystem permissions.
- Encrypted storage.
- Controlled access.
- Appropriate retention periods.

### 16.3 Database Lifecycle

```text
Create Workspace
       |
       v
Collect Assessment Data
       |
       v
Inspect Protocol Databases
       |
       v
Organize Findings
       |
       v
Export Approved Information
       |
       v
Prepare Assessment Report
       |
       v
Secure or Retire Assessment Data
```

---

## 17. Common Problems

### 17.1 Workspace Does Not Appear

Possible causes:

- Workspace creation failed.
- Incorrect workspace name.
- Different NetExec configuration directory.
- Different execution environment.

Inspect:

```text
workspace list
```

### 17.2 Protocol Database Is Empty

Possible causes:

- No assessment information has been collected.
- The wrong workspace is selected.
- The wrong protocol database is selected.
- The selected protocol has not been used.

### 17.3 Host Records Are Missing

Possible causes:

- The target was not successfully processed.
- The selected protocol did not store a host record.
- The current workspace is different.
- The database contains no relevant findings.

### 17.4 Export Fails

Possible causes:

- Invalid export syntax.
- Unsupported export type.
- Incorrect output path.
- Filesystem permissions.
- Database access problems.

Inspect:

```text
help export
```

### 17.5 Confusing Protocol Databases

Always check the prompt:

```text
nxcdb (academy_lab)(smb) >
```

This indicates the current workspace and protocol.

Use:

```text
back
```

to return to the workspace-level prompt.

---

## 18. Practical Exercises

Complete the following tasks in your isolated lab.

### Exercise 1 — Inspect Workspace Directory

```bash
ls -la ~/.nxc/workspaces/
```

Record available workspace names.

### Exercise 2 — Create an Assessment Workspace

```text
workspace create academy_lab
```

### Exercise 3 — Select SMB

```text
proto smb
```

### Exercise 4 — Inspect Hosts

```text
hosts
```

Record host metadata.

### Exercise 5 — Inspect Shares

```text
shares
```

Record share metadata.

### Exercise 6 — Inspect Groups

```text
groups
```

Record available group information.

### Exercise 7 — Inspect Database Commands

```text
help
```

Identify the commands supported by the selected database.

### Exercise 8 — Export Host Information

```text
export hosts simple hosts.csv
```

### Exercise 9 — Export Share Information

```text
export shares detailed shares.csv
```

### Exercise 10 — Prepare a Consolidated Report

Include:

- Workspace information.
- Protocol database information.
- Host inventory.
- Share inventory.
- Group inventory.
- Exported data.
- Security observations.
- Recommendations.

---

## 19. Knowledge Check

**Question 1**

What is the primary purpose of a workspace?

A. Increase network speed.  
B. Separate assessment information.  
C. Disable authentication.  
D. Change the target operating system.

**Question 2**

Where are NetExec workspaces stored by default?

A. `~/.nxc/workspaces/`  
B. `/etc/hosts/`  
C. `/var/cache/nxc/`  
D. `/tmp/workspaces/`

**Question 3**

Which command selects a protocol database?

A. `workspace smb`  
B. `proto smb`  
C. `database smb`  
D. `select smb`

**Question 4**

Which command returns to the workspace-level prompt?

A. `exit`  
B. `clear`  
C. `back`  
D. `reset`

**Question 5**

Which command displays stored host records?

A. `hosts`  
B. `users`  
C. `services`  
D. `workspace`

**Question 6**

Which command displays stored SMB share records?

A. `groups`  
B. `shares`  
C. `hosts`  
D. `proto`

**Question 7**

What does `export hosts simple hosts.csv` do?

A. Deletes host records.  
B. Exports host information in simple format.  
C. Creates a new workspace.  
D. Changes the active protocol.

**Question 8**

Why should database backups be protected?

A. They contain only public information.  
B. They may contain sensitive assessment data.  
C. They cannot be accessed by other users.  
D. They automatically delete credentials.

---

## 20. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Workspaces separate assessment information. |
| 2 | A | The default workspace directory is `~/.nxc/workspaces/`. |
| 3 | B | `proto smb` selects the SMB database. |
| 4 | C | `back` returns to the workspace-level prompt. |
| 5 | A | `hosts` displays host records. |
| 6 | B | `shares` displays share records. |
| 7 | B | The command exports host information in simple format. |
| 8 | B | Backups may contain sensitive information. |

---

## 21. Key Takeaways

1. Workspaces separate different assessment environments.
2. NetExec uses protocol-specific databases.
3. Workspace data is stored under `~/.nxc/workspaces/` by default.
4. `nxcdb` provides interactive database management.
5. `workspace create` creates a workspace.
6. `workspace list` displays available workspaces.
7. `proto` selects a protocol database.
8. `hosts` displays host records.
9. `shares` displays share records.
10. `groups` displays group records where supported.
11. `export` provides structured database exports.
12. Database backups and exports must be treated as sensitive information.

---

## 22. Next Lesson

**Lesson 55 — Output and Reporting Lab**

In the next lesson, we will focus on collecting, interpreting, and presenting NetExec results.

Topics will include:

- Console output interpretation.
- Verbose and debug output.
- Output file management.
- Structured reporting.
- Evidence organization.
- CSV exports.
- Assessment summaries.
- Sensitive information redaction.
- Professional reporting practices.

---

## 23. References

1. NetExec Official Wiki — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

2. NetExec Wiki Source — Database General Usage  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/database-general-usage.md

3. NetExec GitHub — Main Execution Workflow  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

4. NetExec GitHub — Official Repository  
   https://github.com/Pennyw0rth/NetExec

---

**NetExec Master Academy**  
*Organize Assessment Data. Understand Relationships. Report Findings Responsibly.*