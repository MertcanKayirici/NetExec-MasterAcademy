# 21 - Workspaces and Database

> **NetExec Master Academy — Course 21**

---

## 1. Introduction

NetExec automatically stores information collected during its operations in a local database.

This database allows users to preserve assessment results and review previously collected information without repeating every operation.

NetExec also supports workspaces, which help separate different engagements, penetration tests, and laboratory environments.

The database system provides several important capabilities:

- Persistent storage of collected information
- Credential management
- Host information storage
- Protocol-specific data organization
- Workspace separation
- Database queries
- Result exporting

NetExec provides a separate command-line interface called `nxcdb` for interacting with its database.

This lesson explains how workspaces are organized, how the database works, and how to manage stored assessment information.

All examples are intended for authorized environments.

---

## 2. NetExec Database Fundamentals

NetExec creates its database structure during its initial execution.

It automatically stores credentials used or collected by NetExec, along with other information produced during supported operations.

### 2.1 Purpose of the Database

The database provides persistent storage for assessment information.

Without persistent storage, users would need to manually record and organize many results.

The database makes it possible to:

- Review previously discovered hosts.
- Retrieve stored credentials.
- Examine collected shares and groups.
- Separate information by protocol.
- Export collected information.
- Continue an assessment across multiple sessions.

### 2.2 Automatic Data Storage

NetExec automatically stores supported information during its operations.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

The operation can generate information that NetExec stores in the appropriate database.

The exact records depend on the protocol and the operation performed.

### 2.3 Database Architecture

NetExec organizes its databases by workspace and protocol.

A simplified representation:

```text
NetExec
   |
   +--- Workspace: default
   |       |
   |       +--- SMB Database
   |       +--- LDAP Database
   |       +--- SSH Database
   |       +--- RDP Database
   |       +--- Other Protocol Databases
   |
   +--- Workspace: lab
   |       |
   |       +--- SMB Database
   |       +--- LDAP Database
   |       +--- SSH Database
   |       +--- RDP Database
   |       +--- Other Protocol Databases
   |
   +--- Workspace: engagement_01
           |
           +--- SMB Database
           +--- LDAP Database
           +--- Other Protocol Databases
```

Each workspace maintains its own protocol-specific database information.

This organization helps prevent unrelated assessment data from being mixed together.

---

## 3. Workspace Fundamentals

A workspace is an isolated storage context used to organize NetExec assessment data.

The default workspace is named:

```text
default
```

When a workspace is selected, NetExec operations use that workspace for database storage.

### 3.1 Why Use Workspaces?

Workspaces are useful when working with multiple environments.

For example:

| Workspace | Purpose |
|---|---|
| default | General testing |
| lab | Personal training environment |
| client_a | Authorized assessment for Client A |
| client_b | Authorized assessment for Client B |
| internal_test | Internal infrastructure assessment |

Each workspace keeps its own database information.

### 3.2 Workspace Isolation

Consider two separate assessments:

```text
Workspace: client_a
    |
    +--- Hosts
    +--- Credentials
    +--- Shares

Workspace: client_b
    |
    +--- Hosts
    +--- Credentials
    +--- Shares
```

Information collected in one workspace is not automatically combined with the other workspace.

This is important because assessment databases can contain sensitive information.

### 3.3 Workspace Storage Location

By default, NetExec stores workspaces and their associated databases under:

```text
~/.nxc/workspaces
```

This directory contains the workspace database files.

The location may differ when NetExec is configured to use a different application data directory.

### 3.4 Important Security Consideration

Workspace databases can contain:

- Usernames
- Passwords
- Password hashes
- Hostnames
- IP addresses
- Share information
- Other collected assessment data

Treat the entire workspace directory as sensitive information.

---

## 4. The nxcdb Interface

NetExec provides a secondary command-line utility called `nxcdb`.

It is used to interact with the database.

### 4.1 Starting nxcdb

To open the database interface:

```bash
nxcdb
```

Example output:

```text
nxcdb (default) >
```

The prompt indicates the currently selected workspace.

### 4.2 Understanding the Prompt

When a protocol database is selected, the prompt includes both the workspace and protocol.

Example:

```text
nxcdb (default)(smb) >
```

This means:

| Component | Meaning |
|---|---|
| default | Current workspace |
| smb | Current protocol database |

The prompt changes when the selected workspace or protocol changes.

### 4.3 Getting Help

Inside the `nxcdb` interface, use:

```text
help
```

The command displays available database commands.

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

Additional commands may also be available.

The command list can change between NetExec versions.

### 4.4 Help for Specific Commands

To inspect a particular command:

```text
help <command>
```

Example:

```text
help export
```

Always consult the installed version's help output before relying on a command's exact syntax.

---

## 5. Creating and Managing Workspaces

Workspace management is performed through the `nxcdb` interface.

### 5.1 Creating a Workspace

General command structure:

```text
workspace create <workspace_name>
```

Example:

```text
workspace create lab
```

Example output:

```text
[*] Creating workspace 'lab'
nxcdb (lab) >
```

The newly created workspace becomes the active workspace.

### 5.2 Listing Workspaces

To display available workspaces:

```text
workspace list
```

Example output:

```text
[*] Enumerating Workspaces

default
==> lab
```

The active workspace is indicated in the output.

### 5.3 Switching Workspaces

To switch to an existing workspace:

```text
workspace <workspace_name>
```

Example:

```text
workspace default
```

The prompt changes:

```text
nxcdb (default) >
```

### 5.4 Workspace Management Summary

| Operation | Command |
|---|---|
| Create workspace | `workspace create <name>` |
| List workspaces | `workspace list` |
| Switch workspace | `workspace <name>` |

### 5.5 Workspace Naming Recommendations

Use names that describe the purpose of the assessment.

Examples:

```text
lab
internal_assessment
client_a
client_b
training_environment
```

Avoid using ambiguous names when managing multiple engagements.

---

## 6. Protocol-Specific Databases

NetExec maintains separate databases for individual protocols.

This means that database information is organized according to the protocol that collected it.

### 6.1 Selecting a Protocol Database

Use the following command:

```text
proto <protocol>
```

Example:

```text
proto smb
```

The prompt changes:

```text
nxcdb (lab)(smb) >
```

The interface is now operating within the SMB database of the `lab` workspace.

### 6.2 Switching Protocol Databases

To leave the current protocol database:

```text
back
```

Example:

```text
nxcdb (lab)(smb) > back
nxcdb (lab) >
```

Another protocol can then be selected:

```text
proto ldap
```

The prompt becomes:

```text
nxcdb (lab)(ldap) >
```

### 6.3 Protocol Selection Examples

| Protocol | Database Selection |
|---|---|
| SMB | `proto smb` |
| LDAP | `proto ldap` |
| SSH | `proto ssh` |
| RDP | `proto rdp` |
| MSSQL | `proto mssql` |
| WinRM | `proto winrm` |

Use protocol names supported by the installed NetExec version.

### 6.4 Protocol-Specific Commands

Each protocol database can provide its own set of commands.

To inspect the available commands:

```text
help
```

The available records and operations depend on the selected protocol.

---

## 7. Working with Stored Hosts

The `hosts` command displays host information stored in the selected protocol database.

### 7.1 Listing Hosts

Example:

```text
nxcdb (lab)(smb) > hosts
```

The command displays stored host records.

Depending on the protocol and collected information, these records can include system identification and network-related details.

### 7.2 Why Host Records Matter

Host records help organize discovered systems.

They can be useful for:

- Reviewing previously discovered targets
- Identifying systems already assessed
- Maintaining an inventory
- Supporting assessment reporting
- Avoiding unnecessary repeated discovery

### 7.3 Host Information

The information available depends on the protocol and the operations previously performed.

Do not assume that every host record contains the same fields.

### 7.4 Host Review Workflow

```text
nxcdb
   |
   v
workspace lab
   |
   v
proto smb
   |
   v
hosts
   |
   v
Review Stored Hosts
```

---

## 8. Working with Stored Credentials

The `creds` command displays credentials stored in the selected protocol database.

### 8.1 Listing Credentials

Example:

```text
nxcdb (lab)(smb) > creds
```

The command displays available stored credential records.

Depending on the protocol and collection method, the database can contain different types of authentication information.

### 8.2 Credential Information

Stored credential information may include:

- Username
- Password
- Password hash
- Domain information
- Credential identifiers
- Other protocol-specific attributes

The exact fields depend on the database schema and the information collected.

### 8.3 Credential IDs

NetExec supports using stored credential identifiers with the `-id` option.

This allows a previously stored credential to be referenced without manually entering its complete value.

General command structure:

```bash
nxc <protocol> <authorized_target> -id <credential_id>
```

Example:

```bash
nxc smb <authorized_target> -id <credential_id>
```

The credential identifier must exist in the relevant database context.

### 8.4 Credential Management Considerations

Credential records are particularly sensitive.

Recommended practices:

- Restrict access to workspace databases.
- Avoid sharing raw database files.
- Do not include passwords or hashes in public reports.
- Use separate workspaces for separate engagements.
- Remove stored assessment data according to the applicable retention policy.

---

## 9. Other Database Commands

The `nxcdb` interface provides additional commands for reviewing collected information.

The exact command behavior can depend on the selected protocol.

### 9.1 Groups

The `groups` command can display group information stored in the database.

Example:

```text
nxcdb (lab)(smb) > groups
```

Group records can help organize information about users and access relationships.

### 9.2 Shares

The `shares` command displays stored share information.

Example:

```text
nxcdb (lab)(smb) > shares
```

Share information can help identify previously discovered network resources.

### 9.3 DPAPI

The database interface also provides a `dpapi` command.

Its availability is related to DPAPI information stored during supported operations.

The command's exact syntax and available operations should be inspected through:

```text
help dpapi
```

### 9.4 WCC

The `wcc` command is included in the documented database command list.

Its specific functionality should be checked in the installed version:

```text
help wcc
```

### 9.5 Command Summary

| Command | Purpose |
|---|---|
| `hosts` | Review stored host information |
| `creds` | Review stored credentials |
| `groups` | Review stored group information |
| `shares` | Review stored share information |
| `dpapi` | Access supported DPAPI database functionality |
| `wcc` | Access the command's version-specific functionality |
| `help` | Display available commands |

---

## 10. Exporting Database Information

NetExec supports exporting information from its database.

Exporting allows collected information to be used in external reporting and analysis workflows.

### 10.1 General Export Structure

The documented export command follows this general structure:

```text
export <data_type> <format> <filename>
```

Example:

```text
export shares detailed shares.csv
```

This exports stored share information to a CSV file.

### 10.2 Supported Export Categories

The documented export categories include:

| Category | Description |
|---|---|
| creds | Stored credentials |
| hosts | Stored host information |
| local_admins | Local administrator relationships |
| shares | Stored share information |
| signing | SMB signing-related host information |
| keys | Stored key information |

Availability depends on the selected database and NetExec version.

### 10.3 Export Formats

The documented export interface supports:

```text
simple
detailed
*
```

The `*` option can be used where supported by the export command.

Host exports also support a `signing` option for exporting the IP addresses of hosts where signing is enabled.

Key exports use a different argument structure.

### 10.4 Checking Export Help

To inspect the current export syntax:

```text
help export
```

Example documented syntax:

```text
export [creds|hosts|local_admins|shares|signing|keys] [simple|detailed|*] [filename]
```

For key exports:

```text
export keys [all|id] [filename]
```

### 10.5 Export Examples

Export stored credentials:

```text
export creds detailed credentials.csv
```

Export stored hosts:

```text
export hosts detailed hosts.csv
```

Export stored shares:

```text
export shares detailed shares.csv
```

Export SMB signing information:

```text
export hosts signing signing_hosts.txt
```

These examples should be used only within the appropriate database context.

### 10.6 Export Security

Exported files may contain sensitive information.

Before exporting:

- Confirm that the export is authorized.
- Store files in a protected location.
- Avoid exposing credentials in reports.
- Apply appropriate file permissions.
- Follow the engagement's data retention requirements.

---

## 11. Database Maintenance

Database maintenance is important when working with long-running assessments.

### 11.1 Database Initialization

NetExec initializes its database structure during its first run.

The database is then reused for subsequent operations.

### 11.2 Database Schema

A database schema defines how information is structured and stored.

NetExec versions may introduce database schema changes.

When upgrading NetExec, an older database may become incompatible with the installed version.

### 11.3 Schema Mismatch

A schema mismatch can produce database-related errors.

Possible causes include:

- A database created by an older NetExec version
- Incompatible database structures
- Interrupted database operations
- An installation or migration problem

### 11.4 Safe Maintenance Procedure

If a database error occurs:

1. Record the error message.
2. Check the installed NetExec version.
3. Identify the affected workspace and protocol database.
4. Back up the existing database before making changes.
5. Consult the current NetExec documentation and project issue tracker.
6. Restore or recreate the database only after considering the value of its existing records.

Do not delete the entire workspace directory as an initial troubleshooting step.

### 11.5 Database Backup

The workspace directory should be included in an appropriate backup strategy when assessment records must be retained.

A backup should be protected with the same security controls as the original database.

---

## 12. Practical Database Workflow

A structured workflow helps maintain organized assessment records.

### 12.1 Creating a Dedicated Workspace

Start the database interface:

```bash
nxcdb
```

Create a workspace:

```text
workspace create lab
```

Select the SMB database:

```text
proto smb
```

### 12.2 Collecting Information

Run an authorized NetExec operation in another terminal:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

NetExec stores supported information in the active workspace.

### 12.3 Reviewing Stored Information

Return to the database interface:

```text
hosts
```

Review stored credentials:

```text
creds
```

Review available shares:

```text
shares
```

### 12.4 Exporting Results

Export relevant information:

```text
export hosts detailed hosts.csv
```

### 12.5 Complete Workflow

```text
+----------------------+
| Start nxcdb          |
+----------------------+
           |
           v
+----------------------+
| Create Workspace     |
+----------------------+
           |
           v
+----------------------+
| Select Protocol DB   |
+----------------------+
           |
           v
+----------------------+
| Run NetExec Tasks    |
+----------------------+
           |
           v
+----------------------+
| Review Stored Data   |
+----------------------+
           |
           v
+----------------------+
| Export Results       |
+----------------------+
           |
           v
+----------------------+
| Secure Assessment    |
| Records              |
+----------------------+
```

---

## 13. Best Practices

Database organization should be part of the assessment workflow.

### 13.1 Use Separate Workspaces

Create a dedicated workspace for each independent engagement or training environment.

This reduces accidental mixing of assessment information.

### 13.2 Use Descriptive Names

Choose workspace names that identify their purpose.

For example:

```text
training_lab
internal_assessment
client_a
client_b
```

### 13.3 Review Stored Data Regularly

Review database contents to understand what has already been collected.

Avoid assuming that an empty result means an operation was never performed. Check the selected workspace and protocol database first.

### 13.4 Protect Credentials

Credential databases should be treated as sensitive security assets.

Restrict filesystem access and avoid unnecessary exports.

### 13.5 Keep Backups

Before performing database maintenance or upgrades, back up important workspace data.

### 13.6 Verify the Active Context

Before reviewing or exporting information, confirm:

- The selected workspace
- The selected protocol database
- The intended export category
- The destination filename

### 13.7 Verify Version-Specific Commands

NetExec evolves over time.

Use:

```text
help
```

And:

```text
help <command>
```

to verify the available database commands in the installed version.

---

## 14. Common Errors and Troubleshooting

| Error or Situation | Possible Explanation |
|---|---|
| No hosts displayed | Wrong workspace or protocol database |
| Credentials not visible | Credential record was not stored in the selected database |
| Workspace not found | Workspace name is incorrect or unavailable |
| Export command fails | Incorrect syntax or unsupported export category |
| Database schema mismatch | Database structure is incompatible with the installed version |
| Database access error | Filesystem permissions or database access problem |
| nxcdb command not found | NetExec installation or PATH issue |
| Missing protocol records | Data was collected under another protocol database |

### 14.1 No Results in Database

Check the current workspace:

```text
workspace list
```

Switch to the expected workspace:

```text
workspace <workspace_name>
```

Then select the appropriate protocol:

```text
proto <protocol>
```

### 14.2 Export Failure

Inspect the export help:

```text
help export
```

Verify the category, format, and output filename.

### 14.3 Database Schema Errors

Do not immediately remove database files.

First, back up the affected database and check for known compatibility issues in the NetExec documentation or project issue tracker.

### 14.4 nxcdb Not Found

Check whether NetExec is correctly installed and whether the executable is available in the system PATH.

Verify:

```bash
nxc --version
```

And:

```bash
nxcdb
```

---

## 15. Practical Exercises

Complete the following exercises in an authorized lab.

### Exercise 1 — Open the Database

Start the database interface:

```bash
nxcdb
```

Record the default workspace shown in the prompt.

### Exercise 2 — Display Available Commands

Run:

```text
help
```

List the documented database commands.

### Exercise 3 — Create a Workspace

Create a workspace named:

```text
training_lab
```

Command:

```text
workspace create training_lab
```

Verify that the prompt changes.

### Exercise 4 — List Workspaces

Run:

```text
workspace list
```

Identify the active workspace.

### Exercise 5 — Switch Workspaces

Switch to the default workspace:

```text
workspace default
```

Then return to:

```text
workspace training_lab
```

### Exercise 6 — Select a Protocol Database

Select SMB:

```text
proto smb
```

Record the complete database prompt.

### Exercise 7 — Review Stored Hosts

Run:

```text
hosts
```

Explain what information the command displays.

### Exercise 8 — Review Stored Credentials

Run:

```text
creds
```

Explain why the output must be protected.

### Exercise 9 — Review Shares

Run:

```text
shares
```

Identify the stored share information available in the lab.

### Exercise 10 — Export Information

Inspect the export help:

```text
help export
```

Export stored host information:

```text
export hosts detailed hosts.csv
```

Verify that the output file was created.

### Exercise 11 — Switch Protocol Databases

Return to the workspace level:

```text
back
```

Select LDAP:

```text
proto ldap
```

Observe how the prompt changes.

### Exercise 12 — Explain Workspace Isolation

Create two separate workspaces and explain why their assessment records should not be mixed.

---

## 16. Knowledge Check

**1. What is the main purpose of a NetExec workspace?**

A) Change network interfaces  
B) Separate assessment data  
C) Encrypt network traffic  
D) Install additional protocols  

**2. What is the default workspace name?**

A) main  
B) root  
C) default  
D) primary  

**3. Which command opens the NetExec database interface?**

A) `nxcdb`  
B) `nxc --database`  
C) `nxc --workspace`  
D) `nxc shell`  

**4. Which command creates a workspace?**

A) `workspace add`  
B) `workspace create`  
C) `workspace newdb`  
D) `database create`  

**5. Which command lists available workspaces?**

A) `workspace list`  
B) `hosts`  
C) `creds`  
D) `proto list`  

**6. Which command selects the SMB database?**

A) `smb database`  
B) `proto smb`  
C) `database smb`  
D) `workspace smb`  

**7. Which command displays stored credentials?**

A) `hosts`  
B) `shares`  
C) `creds`  
D) `groups`  

**8. Which command is used to export database information?**

A) `save`  
B) `export`  
C) `download`  
D) `write`  

**9. Where are NetExec workspaces stored by default?**

A) `/etc/netexec`  
B) `~/.nxc/workspaces`  
C) `/var/log/nxc`  
D) `/tmp/netexec`  

**10. Why should workspace databases be protected?**

A) They contain only temporary cache files  
B) They can contain sensitive credentials and assessment information  
C) They automatically expose network ports  
D) They replace system authentication  

---

## 17. Key Takeaways

In this lesson, you learned:

- How NetExec stores collected information.
- The purpose of the NetExec database.
- How workspaces separate different assessments.
- Where workspace databases are stored by default.
- How to start and use `nxcdb`.
- How to create, list, and switch workspaces.
- How to select protocol-specific databases.
- How to review stored hosts and credentials.
- How to inspect groups and shares.
- How to export database information.
- How to recognize database schema problems.
- How to protect sensitive assessment records.
- How to organize a repeatable database workflow.

The NetExec database is an important part of the tool's workflow. Proper workspace organization makes assessment results easier to manage, review, and report while reducing the risk of mixing sensitive information.

---

## 18. Next Lesson

In the next lesson, we will study **Output and Reporting**.

Topics will include:

- Understanding NetExec output
- Status indicators
- Successful and failed authentication results
- Interpreting collected information
- Output formatting
- File-based output
- Exported assessment data
- Reporting structure
- Evidence management
- Secure report handling

---

## 19. References

- [NetExec — Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — Official GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec — Official Wiki](https://www.netexec.wiki/)
- [SQLite — Official Documentation](https://www.sqlite.org/docs.html)
- [SQLite — Database File Format](https://www.sqlite.org/fileformat.html)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>