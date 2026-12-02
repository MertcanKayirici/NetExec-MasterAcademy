# 35. Workspaces and Database

**Academy:** NetExec Master Academy  
**Part:** 04 — Advanced Usage  
**Lesson:** 35 — Workspaces and Database  
**Difficulty:** Advanced  
**Primary Tool:** NetExec Database (`nxcdb`)

---

## 1. Overview

NetExec automatically stores information collected during assessments in a local database.

Instead of losing collected information when a terminal session ends, NetExec maintains records that can be accessed in later sessions.

The database can store information such as:

- Hosts.
- Credentials.
- Shares.
- Groups.
- Protocol-specific enumeration results.
- Other information collected during assessments.

NetExec also supports workspaces, which allow assessment data to be separated into different environments.

For example, an operator might maintain separate workspaces for:

```text
default
company_a
company_b
training_lab
internal_assessment
```

This separation helps prevent information from different engagements from being mixed together.

NetExec provides a secondary command-line utility called `nxcdb` for interacting with its database.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain why NetExec uses a local database.
2. Understand the purpose of workspaces.
3. Locate the default workspace directory.
4. Launch the `nxcdb` interactive shell.
5. Create, list, and switch workspaces.
6. Navigate between protocol-specific databases.
7. Understand the basic database commands.
8. Export collected information.
9. Reuse stored credentials through database IDs.
10. Protect sensitive assessment information.

---

## 3. Understanding the NetExec Database

### 3.1 Why Does NetExec Use a Database?

During an assessment, an operator may collect information from multiple hosts and protocols.

Without persistent storage, this information would need to be manually recorded after every operation.

NetExec solves this problem by storing collected information in a local database.

Example workflow:

```text
Initial Enumeration
        |
        v
NetExec Database
        |
        v
Stored Hosts and Credentials
        |
        v
Additional Enumeration
        |
        v
Updated Database
        |
        v
Export and Reporting
```

The database allows information to remain available between terminal sessions.

### 3.2 Automatic Information Storage

NetExec automatically creates its database during its initial execution.

The database can store information collected through different protocols.

For example:

```text
SMB Enumeration
      |
      v
SMB Database

LDAP Enumeration
      |
      v
LDAP Database

MSSQL Enumeration
      |
      v
MSSQL Database
```

Each protocol has its own database.

This separation helps organize collected information according to the protocol used.

### 3.3 Default Storage Location

NetExec stores workspace data under:

```bash
~/.nxc/workspaces/
```

A conceptual directory structure:

```text
~/.nxc/
│
├── nxc.conf
│
├── workspaces/
│   │
│   ├── default/
│   │   ├── smb.db
│   │   ├── ldap.db
│   │   ├── winrm.db
│   │   └── mssql.db
│   │
│   ├── training_lab/
│   │   ├── smb.db
│   │   ├── ldap.db
│   │   └── winrm.db
│   │
│   └── company_a/
│       ├── smb.db
│       └── ldap.db
```

This is a conceptual example. The actual files present depend on which protocols have been used.

---

## 4. Understanding Workspaces

### 4.1 What Is a Workspace?

A workspace is a separate environment for organizing NetExec assessment data.

Each workspace maintains its own protocol databases.

For example:

```text
NetExec
   |
   +-- default
   |
   +-- training_lab
   |
   +-- company_a
   |
   +-- company_b
```

If you perform enumeration in `training_lab`, its collected information is stored separately from `company_a`.

### 4.2 Why Use Separate Workspaces?

Workspaces are useful when:

- Working on multiple authorized assessments.
- Maintaining separate training environments.
- Organizing different projects.
- Keeping historical assessment results separate.
- Avoiding accidental mixing of credentials and host information.

A good practice is to create one workspace for each assessment or laboratory environment.

### 4.3 Default Workspace

NetExec initially uses a workspace named:

```text
default
```

If no other workspace is selected, information is stored there.

For organized assessments, create a dedicated workspace instead of placing everything in `default`.

---

## 5. Working with nxcdb

### 5.1 Launching the Database Shell

Start the interactive database shell:

```bash
nxcdb
```

A typical prompt looks like:

```text
nxcdb (default) >
```

This indicates that the active workspace is `default`.

### 5.2 Getting Help

Inside the database shell:

```text
help
```

The help system displays available database commands.

You can also request information about a specific command:

```text
help export
```

Available commands depend on the selected protocol database and NetExec version.

### 5.3 Understanding the Prompt

Example:

```text
nxcdb (training_lab)(smb) >
```

This prompt contains two important pieces of information:

| Component | Meaning |
|---|---|
| `training_lab` | Active workspace |
| `smb` | Active protocol database |

If the protocol is not displayed, you are operating at the workspace level.

---

## 6. Workspace Management

### 6.1 Creating a Workspace

Inside `nxcdb`:

```text
workspace create training_lab
```

Expected conceptual result:

```text
[*] Creating workspace 'training_lab'
```

The prompt changes to:

```text
nxcdb (training_lab) >
```

### 6.2 Listing Workspaces

Use:

```text
workspace list
```

Example:

```text
[*] Enumerating Workspaces

default
==> training_lab
company_a
```

The arrow indicates the currently selected workspace.

### 6.3 Switching Workspaces

To switch to an existing workspace:

```text
workspace company_a
```

To return to the default workspace:

```text
workspace default
```

### 6.4 Important Workspace Rule

Before running an assessment, verify the active workspace.

For example:

```text
nxcdb (company_a) >
```

Do not assume that the correct workspace is selected simply because it was used in a previous terminal session.

---

## 7. Protocol-Specific Databases

### 7.1 Accessing a Protocol Database

Use the `proto` command:

```text
proto smb
```

The prompt changes:

```text
nxcdb (training_lab)(smb) >
```

You are now interacting with the SMB database belonging to the `training_lab` workspace.

### 7.2 Available Protocol Databases

Examples include:

```text
proto smb
proto ldap
proto winrm
proto mssql
proto ssh
```

The available protocol databases depend on the installed NetExec version and collected data.

### 7.3 Switching Protocol Databases

To leave the current protocol database:

```text
back
```

Then select another protocol:

```text
proto ldap
```

Example:

```text
nxcdb (training_lab)(smb) > back

nxcdb (training_lab) > proto ldap

nxcdb (training_lab)(ldap) >
```

### 7.4 Protocol Separation

A workspace can contain multiple protocol databases.

For example:

```text
training_lab/
│
├── smb.db
├── ldap.db
├── winrm.db
└── mssql.db
```

Information collected through SMB is not automatically displayed as if it were part of the LDAP database.

Always select the appropriate protocol database before querying its records.

---

## 8. Querying Database Information

The `nxcdb` shell provides commands for viewing stored information.

Common command categories include:

| Command | Purpose |
|---|---|
| `hosts` | View stored hosts |
| `creds` | View stored credentials |
| `groups` | View stored groups |
| `shares` | View stored shares |
| `help` | Display available commands |
| `export` | Export selected database information |
| `workspace` | Manage workspaces |
| `proto` | Select a protocol database |

The exact command availability depends on the selected protocol.

### 8.1 Viewing Hosts

After selecting the SMB database:

```text
proto smb
```

Run:

```text
hosts
```

This displays host information collected by NetExec.

Possible information includes:

- IP addresses.
- Hostnames.
- Domain information.
- Operating system information.
- SMB-related properties.

### 8.2 Viewing Credentials

Run:

```text
creds
```

The database displays stored credential records.

Depending on the available information, records may include:

- Username.
- Domain.
- Password or hash.
- Credential type.
- Database identifier.

Treat this information as sensitive.

### 8.3 Viewing Shares

Inside the SMB database:

```text
shares
```

This displays share information previously collected through SMB enumeration.

The results can help organize findings about accessible network shares.

### 8.4 Viewing Groups

Where supported by the selected database:

```text
groups
```

This displays stored group information.

For protocol-specific command availability, consult:

```text
help
```

---

## 9. Reusing Stored Credentials

NetExec can reuse credentials stored in its database.

Instead of manually entering the same username and password repeatedly, an operator can reference a credential using its database ID.

### 9.1 Understanding Credential IDs

A stored credential may have an identifier:

```text
ID: 3
Username: labuser
Domain: CORP
Credential Type: plaintext
```

The identifier is used to reference that database record.

### 9.2 Using the -id Option

Example:

```bash
nxc smb <authorized_target> -id <credential_id>
```

Example with a fictional database ID:

```bash
nxc smb 192.0.2.10 -id 3
```

NetExec retrieves the referenced credential from its backend database.

### 9.3 Multiple Credential IDs

The `-id` option can also accept multiple credential IDs.

The exact syntax should be checked against the installed version:

```bash
nxc smb -h
```

### 9.4 Why Credential Reuse Matters

Database-backed credential references can:

- Reduce repetitive command input.
- Simplify laboratory workflows.
- Avoid manually copying long credential strings.
- Make it easier to manage multiple stored credentials.

Credential IDs are local database references. They are not credentials that can be transferred independently to another machine.

---

## 10. Exporting Database Information

NetExec supports exporting collected information into files.

This is useful for reporting, analysis, and maintaining assessment records.

### 10.1 Understanding Export Syntax

A documented export format is:

```text
export [creds|hosts|local_admins|shares|signing|keys] [simple|detailed|*] [filename]
```

The available categories depend on the current version and database.

### 10.2 Exporting Shares

Example:

```text
export shares detailed shares_report.csv
```

This exports detailed share information.

### 10.3 Exporting Hosts

Example:

```text
export hosts detailed hosts_report.csv
```

### 10.4 Exporting Credentials

Example:

```text
export creds detailed credentials_report.csv
```

Credential exports may contain highly sensitive information.

Only export them when necessary and when explicitly permitted by the assessment rules.

### 10.5 Simple and Detailed Formats

The export command supports different output formats.

| Format | Purpose |
|---|---|
| `simple` | Simplified information |
| `detailed` | More comprehensive information |

Some categories support additional format options.

For example, host signing information can be exported using the documented `signing` format.

### 10.6 Checking Export Options

Before exporting:

```text
help export
```

Always verify the accepted syntax in the installed version.

---

## 11. Managing Workspaces Outside the Interactive Shell

Recent NetExec versions also provide command-line options for workspace management.

### 11.1 Display Current Workspace

```bash
nxcdb --get-workspace
```

Short form:

```bash
nxcdb -gw
```

### 11.2 Create a Workspace

```bash
nxcdb --create-workspace training_lab
```

Short form:

```bash
nxcdb -cw training_lab
```

### 11.3 Select a Workspace

```bash
nxcdb --set-workspace training_lab
```

Short form:

```bash
nxcdb -sw training_lab
```

These options are useful for automation and scripted laboratory preparation.

Always verify the selected workspace before running NetExec commands.

---

## 12. Protecting Database Information

NetExec's database can contain sensitive assessment information.

Examples include:

- Passwords.
- NT hashes.
- Usernames.
- Hostnames.
- Domain information.
- Share information.
- Other collected security data.

### 12.1 Database Security

Recommended practices:

1. Restrict access to the NetExec configuration directory.
2. Do not upload databases to public repositories.
3. Avoid sharing credential exports.
4. Keep separate workspaces for different engagements.
5. Protect backups and exported files.
6. Remove sensitive temporary files according to the assessment's retention policy.

### 12.2 Database Location

The default workspace directory is:

```bash
~/.nxc/workspaces/
```

You can inspect the directory structure with:

```bash
find ~/.nxc/workspaces -maxdepth 2 -type f
```

Do not modify database files manually unless you understand the consequences.

### 12.3 Important Distinction

Deleting a workspace database is not the same as clearing the terminal history.

Database deletion can permanently remove collected assessment information.

Always verify the target workspace and retain any required evidence before performing destructive maintenance.

---

## 13. Practical Workflow

The following workflow demonstrates how to organize a laboratory assessment.

### Step 1 — Open the Database Shell

```bash
nxcdb
```

### Step 2 — Create a Dedicated Workspace

```text
workspace create training_lab
```

### Step 3 — Select the SMB Database

```text
proto smb
```

### Step 4 — Run Authorized Enumeration

In another terminal:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

NetExec stores the collected information in the active workspace's SMB database.

### Step 5 — Return to nxcdb

```text
hosts
```

Review the stored host information.

### Step 6 — Review Credentials

```text
creds
```

Review the stored credential records.

### Step 7 — Review Shares

```text
shares
```

### Step 8 — Export the Findings

```text
export hosts detailed hosts_report.csv
```

```text
export shares detailed shares_report.csv
```

### Step 9 — Verify the Workspace

```text
workspace list
```

Confirm that the results belong to `training_lab`.

### Step 10 — Finish the Assessment

Keep the required findings and protect sensitive database files according to your retention policy.

---

## 14. Practical Exercises

### Exercise 1 — Open nxcdb

Run:

```bash
nxcdb
```

Answer:

1. What is the default workspace?
2. What does the prompt represent?
3. Which command displays available commands?

### Exercise 2 — Create a Workspace

Create:

```text
workspace create netexec_practice
```

Then:

```text
workspace list
```

Answer:

1. Was the workspace created?
2. Which workspace is currently active?
3. Why should each assessment have its own workspace?

### Exercise 3 — Switch Protocol Databases

Run:

```text
proto smb
```

Then:

```text
back
proto ldap
```

Answer:

1. What changed in the prompt?
2. What does the `back` command do?
3. Why does NetExec separate protocol databases?

### Exercise 4 — Inspect Stored Information

Inside an appropriate protocol database, execute:

```text
hosts
creds
help
```

Answer:

1. Which command displays hosts?
2. Which command displays stored credentials?
3. Why should credential output be protected?

### Exercise 5 — Export Information

Run:

```text
help export
```

Then, if your laboratory has collected host information:

```text
export hosts detailed hosts_report.csv
```

Answer:

1. What is the purpose of the export command?
2. What is the difference between simple and detailed output?
3. Why should credential exports be handled carefully?

### Exercise 6 — Command-Line Workspace Management

Execute:

```bash
nxcdb --get-workspace
```

Then create a workspace:

```bash
nxcdb --create-workspace automation_lab
```

Finally, select it:

```bash
nxcdb --set-workspace automation_lab
```

Answer:

1. What does `--get-workspace` do?
2. What does `--create-workspace` do?
3. What does `--set-workspace` do?

---

## 15. Knowledge Check

**Question 1:** What is the main purpose of a NetExec workspace?

A. Increase network speed  
B. Separate assessment data  
C. Change authentication methods  
D. Disable protocol databases  

**Question 2:** Where are NetExec workspaces stored by default?

A. `/etc/netexec/`  
B. `/tmp/nxc/`  
C. `~/.nxc/workspaces/`  
D. `/var/log/netexec/`  

**Question 3:** Which utility provides an interactive database shell?

A. `nxc`  
B. `nxcdb`  
C. `ldapdb`  
D. `smbdb`  

**Question 4:** Which command creates a workspace inside nxcdb?

A. `workspace create training_lab`  
B. `workspace add training_lab`  
C. `create database training_lab`  
D. `new training_lab`  

**Question 5:** Which command selects the SMB database?

A. `database smb`  
B. `select smb`  
C. `proto smb`  
D. `use smb`  

**Question 6:** What does `back` do inside a protocol database?

A. Deletes the database  
B. Returns to the workspace-level prompt  
C. Closes NetExec  
D. Exports the database  

**Question 7:** What does the `creds` command display?

A. DNS records  
B. Stored credentials  
C. Domain Controllers  
D. Operating system versions  

**Question 8:** What does the `-id` option allow?

A. Reuse a stored credential by its database ID  
B. Create a new workspace  
C. Delete stored hosts  
D. Export shares  

**Question 9:** Why should workspaces be separated between engagements?

A. To reduce CPU usage  
B. To avoid mixing assessment information  
C. To disable authentication  
D. To remove protocol support  

**Question 10:** Which command displays export help?

A. `help database`  
B. `help export`  
C. `export help`  
D. `nxc export`  

---

## 16. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | A |
| 5 | C |
| 6 | B |
| 7 | B |
| 8 | A |
| 9 | B |
| 10 | B |

---

## 17. Key Takeaways

- NetExec automatically stores collected information in a local database.
- Each protocol maintains its own database.
- Workspaces separate information between assessments.
- The default workspace is named `default`.
- `nxcdb` provides an interactive database interface.
- `workspace create` creates a new workspace.
- `workspace list` displays available workspaces.
- `proto` selects a protocol database.
- `hosts`, `creds`, `groups`, and `shares` provide access to stored information where supported.
- The `-id` option allows stored credentials to be reused.
- Database exports help organize assessment findings.
- Workspace databases and exported credentials must be protected.

---

## 18. Next Lesson

**Lesson 36 — Output Formatting**

In the next lesson, we will explore how NetExec presents, logs, and organizes command output.

Topics will include:

- Terminal output interpretation.
- Verbose output.
- Debug output.
- Custom log files.
- Progress display.
- Structured assessment records.
- Reporting considerations.

---

## 19. References

1. NetExec Official Wiki — Database General Usage  
   https://www.netexec.wiki/getting-started/database-general-usage

2. NetExec Official GitHub Wiki — Database General Usage  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/database-general-usage.md

3. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

4. NetExec Source Code  
   https://github.com/Pennyw0rth/NetExec

5. Kali Linux Tools — NetExec  
   https://www.kali.org/tools/netexec/

---

**NetExec Master Academy**  
**Part 04 — Advanced Usage**  
**Lesson 35 — Workspaces and Database**

*Organize the evidence. Protect the data. Maintain assessment integrity.*