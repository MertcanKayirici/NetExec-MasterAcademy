# 19. MSSQL Modules

## 1. Overview

Microsoft SQL Server (MSSQL) is a relational database management system widely used in enterprise environments.

NetExec supports MSSQL as one of its network protocol implementations. It provides functionality for authentication, database enumeration, SQL query execution, and other database-related operations.

NetExec also supports a module framework that can extend protocol functionality.

MSSQL modules allow security professionals to perform specialized operations during authorized database security assessments.

This lesson explores:

- MSSQL module architecture.
- Discovering available MSSQL modules.
- Inspecting module options.
- Executing authorized modules.
- Understanding SQL Server permissions.
- Built-in MSSQL functionality versus modules.
- Module output and troubleshooting.

> **Lab restriction:** Perform all exercises only against SQL Server instances you own or have explicit permission to assess.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

- Explain how MSSQL modules work.
- Discover available MSSQL modules.
- Inspect module-specific options.
- Execute a module against an authorized SQL Server.
- Understand the difference between SQL queries and modules.
- Explain SQL Server authentication methods.
- Identify important database permissions.
- Interpret module execution results.
- Troubleshoot common MSSQL module problems.

---

## 3. Understanding MSSQL Modules

### 3.1 What Is an MSSQL Module?

An MSSQL module is an extension that provides specialized functionality through NetExec's MSSQL protocol implementation.

The module framework allows functionality to be separated into reusable components.

Depending on the installed version, modules may support tasks such as:

- Database security assessment.
- Permission analysis.
- Configuration inspection.
- Specialized SQL Server enumeration.

Module availability is version-dependent.

### 3.2 Built-in MSSQL Features vs. Modules

Not every MSSQL operation requires a module.

NetExec already provides built-in functionality through its MSSQL protocol implementation.

| Component | Purpose |
|---|---|
| MSSQL authentication | Connects to SQL Server using supported credentials |
| SQL query execution | Executes SQL statements |
| Database enumeration | Retrieves database-related information |
| MSSQL modules | Extend functionality with specialized operations |
| Protocol options | Configure the MSSQL connection and operations |

For example, executing a SQL query using `-q` is a built-in protocol feature, not a module.

### 3.3 MSSQL Module Architecture

A simplified execution flow:

```text
              NetExec CLI
                  |
                  v
            MSSQL Protocol
                  |
                  v
          SQL Server Connection
                  |
                  v
           Authentication
                  |
                  v
           Module Selection
                  |
                  v
           Module Execution
                  |
                  v
            SQL Server
                  |
                  v
          Result Processing
                  |
                  v
             CLI Output
```

The module operates through the MSSQL protocol implementation.

Its capabilities depend on the permissions of the authenticated SQL Server principal and the module's own requirements.

---

## 4. Discovering MSSQL Modules

### 4.1 List Available Modules

Use:

```bash
nxc mssql -L
```

This displays the MSSQL modules available in your installed NetExec environment.

The list can change between releases.

Do not assume that every module available under SMB or LDAP is also available under MSSQL.

### 4.2 Inspect Module Options

Before running a module, inspect its supported options:

```bash
nxc mssql -M <module_name> --options
```

This helps identify:

- Required parameters.
- Optional parameters.
- Expected values.
- Module-specific configuration.

Always use the exact module name returned by your installation.

### 4.3 Check Protocol Capabilities

To inspect built-in MSSQL options:

```bash
nxc mssql --help
```

This is useful when determining whether a task can be performed directly through the protocol rather than through a module.

---

## 5. Executing MSSQL Modules

### 5.1 Basic Module Execution

General command structure:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_name>
```

Command components:

| Argument | Description |
|---|---|
| `mssql` | Selects the MSSQL protocol |
| `<authorized_target>` | Authorized SQL Server address |
| `-u` | Username |
| `-p` | Password |
| `-M` | Module selection |

### 5.2 Supplying Module Options

Some modules require additional configuration.

Use `-o`:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_name> \
-o KEY=value
```

The accepted option names depend on the selected module.

Inspect the options before execution.

### 5.3 Multiple Modules

NetExec supports specifying multiple modules with separate `-M` arguments.

General structure:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-M <module_one> \
-M <module_two>
```

For controlled assessments, executing modules individually often makes it easier to understand which operation produced each result.

---

## 6. Built-in MSSQL Operations

Understanding built-in functionality is important because it prevents confusing protocol features with modules.

### 6.1 SQL Query Execution

NetExec provides the `-q` argument for executing SQL queries.

Example:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-q "SELECT @@VERSION"
```

This retrieves SQL Server version information.

Another read-only example:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-q "SELECT name FROM sys.databases"
```

This retrieves database names visible to the authenticated account.

### 6.2 Understanding Query Permissions

A successful SQL Server connection does not guarantee access to every database.

The authenticated principal may have different permissions depending on:

- Server-level roles.
- Database-level roles.
- Object-level permissions.
- Ownership.
- Explicit grants and denials.

A user might be able to connect to SQL Server but lack permission to read a particular database.

### 6.3 SQL Server Version Information

A basic version query:

```sql
SELECT @@VERSION;
```

This can help identify:

- SQL Server product information.
- Version details.
- Build information.
- Operating system information exposed by the server.

Version identification is useful during authorized security assessments and configuration reviews.

---

## 7. MSSQL Authentication

SQL Server environments can support different authentication mechanisms.

### 7.1 SQL Server Authentication

SQL Server Authentication uses SQL Server-managed login credentials.

Example command structure:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
--local-auth
```

The exact behavior of authentication options should be checked against the installed NetExec version and server configuration.

### 7.2 Windows Authentication

Windows Authentication uses Windows or domain identity information.

Depending on the environment and NetExec version, domain authentication may be supported through the relevant protocol options.

Example:

```bash
nxc mssql <authorized_target> \
-d <lab_domain> \
-u <lab_username> \
-p <lab_password>
```

### 7.3 Authentication vs. Authorization

These are separate concepts.

**Authentication:** Determines whether the supplied identity is accepted.

**Authorization:** Determines which operations that identity is permitted to perform.

A successful login does not automatically grant:

- Database administrator privileges.
- Access to every database.
- Permission to execute administrative procedures.
- Permission to modify server configuration.

---

## 8. SQL Server Permissions and Security

### 8.1 Server-Level Roles

SQL Server includes server-level roles that define administrative permissions.

One particularly important role is:

`sysadmin`

Members of this role have extensive administrative privileges within the SQL Server instance.

Other server-level roles provide more limited administrative capabilities.

### 8.2 Database-Level Roles

Database-level roles control permissions within individual databases.

Examples include:

- `db_owner`
- `db_datareader`
- `db_datawriter`
- `db_ddladmin`

Their permissions differ.

For example:

| Role | General Purpose |
|---|---|
| `db_owner` | Broad control over a database |
| `db_datareader` | Read data from user tables and views |
| `db_datawriter` | Modify data in user tables and views |
| `db_ddladmin` | Execute supported data definition operations |

The effective permissions of a user may also be affected by explicit grants and denials.

### 8.3 Least Privilege

SQL Server accounts should receive only the permissions necessary for their intended tasks.

During an assessment, record excessive permissions and configuration risks without making unauthorized changes.

### 8.4 Dangerous Administrative Capabilities

Some SQL Server features can interact with the underlying operating system.

For example, `xp_cmdshell` can execute operating-system commands when enabled and appropriately authorized.

This capability should be treated as highly sensitive.

For this academy lesson, focus on identifying its configuration and understanding the security implications rather than enabling it or executing operating-system commands.

---

## 9. Understanding MSSQL Module Output

Consider this hypothetical output:

```text
MSSQL 10.10.10.30 1433 SQL01 [*] Connecting
MSSQL 10.10.10.30 1433 SQL01 [+] Authentication successful
MSSQL 10.10.10.30 1433 SQL01 [*] Executing module
MSSQL 10.10.10.30 1433 SQL01 [+] Module completed
```

This illustrates a successful authentication and module execution workflow.

Now consider:

```text
MSSQL 10.10.10.30 1433 SQL01 [+] Authentication successful
MSSQL 10.10.10.30 1433 SQL01 [-] Insufficient permissions
```

This indicates that authentication succeeded but the requested operation was not authorized.

When reviewing output, record:

1. Target address.
2. SQL Server port.
3. Authentication method.
4. Account identity.
5. Module name.
6. Module options.
7. Execution status.
8. Error details.

Never include plaintext credentials in assessment reports.

---

## 10. Troubleshooting MSSQL Modules

### 10.1 Module Not Found

Possible causes:

- Incorrect module name.
- Module not available in the installed release.
- Module belongs to another protocol.
- Module is not installed or loaded correctly.

Recommended check:

```bash
nxc mssql -L
```

### 10.2 Invalid Module Options

Possible causes:

- Incorrect option name.
- Missing required value.
- Unsupported option.
- Incorrect value format.

Recommended check:

```bash
nxc mssql -M <module_name> --options
```

### 10.3 Authentication Failure

Possible causes:

- Incorrect credentials.
- Incorrect authentication mode.
- SQL Server authentication disabled.
- Domain authentication mismatch.
- Server security policy restrictions.

Verify the account type and server authentication configuration.

### 10.4 Insufficient Permissions

Possible causes:

- Missing server-level privileges.
- Missing database-level permissions.
- Restricted access to system objects.
- Administrative functionality disabled.

Review the authenticated principal's permissions.

Do not attempt to bypass access restrictions.

### 10.5 Connection Failure

Possible causes:

- SQL Server service unavailable.
- Incorrect target address.
- Firewall restrictions.
- Incorrect TCP port.
- SQL Server not configured for remote connections.

The conventional default MSSQL TCP port is `1433`, but SQL Server can use other ports.

---

## 11. Practical Exercises

All exercises must be performed in an authorized lab.

### Exercise 1: Discover MSSQL Modules

Run:

```bash
nxc mssql -L
```

Tasks:

1. Record the available modules.
2. Identify three module names if available.
3. Read their descriptions.
4. Determine which operations they support.
5. If the list is empty, document that result rather than assuming a module exists.

### Exercise 2: Inspect Module Options

Select a non-destructive module from the installed list.

Run:

```bash
nxc mssql -M <module_name> --options
```

Tasks:

1. Record the available options.
2. Identify required parameters.
3. Explain the purpose of each option.
4. Determine whether the module requires special permissions.

### Exercise 3: Authenticate to an Authorized SQL Server

Run:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password>
```

Tasks:

1. Record the authentication result.
2. Identify the SQL Server endpoint.
3. Determine whether the account was accepted.
4. Explain why authentication does not guarantee database administrator access.

### Exercise 4: Execute a Read-Only Query

Run:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-q "SELECT @@VERSION"
```

Tasks:

1. Record the returned version information.
2. Explain the purpose of `@@VERSION`.
3. Determine whether the account can execute the query.
4. Compare query execution with module execution.

### Exercise 5: Understand Database Visibility

Run this read-only query:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p <lab_password> \
-q "SELECT name FROM sys.databases"
```

Tasks:

1. Record the visible database names.
2. Explain why different accounts may see different information.
3. Identify the difference between server access and database access.

### Exercise 6: Research MSSQL Module Architecture

Using the official NetExec source repository:

1. Locate the MSSQL protocol implementation.
2. Find the module directory.
3. Identify an MSSQL-specific module, if one exists in your version.
4. Read its source code.
5. Document its purpose and required options.

---

## 12. Knowledge Check

**Question 1:** Which command lists available MSSQL modules?

A. `nxc smb -L`  
B. `nxc mssql -L`  
C. `nxc ldap --users`  
D. `nxc mssql -q`

**Question 2:** Which argument selects a module?

A. `-u`  
B. `-p`  
C. `-M`  
D. `-q`

**Question 3:** What does `-q` do?

A. Lists modules  
B. Executes an SQL query  
C. Changes the target port  
D. Displays credentials

**Question 4:** What does `sysadmin` represent?

A. A database table  
B. A server-level administrative role  
C. A network protocol  
D. A SQL query

**Question 5:** Does successful MSSQL authentication guarantee access to every database?

A. Yes  
B. No

**Question 6:** Which port is conventionally associated with MSSQL?

A. 22  
B. 445  
C. 1433  
D. 5985

**Question 7:** What is the difference between `-q` and `-M`?

A. They are identical  
B. `-q` executes SQL queries; `-M` selects a module  
C. `-M` authenticates users  
D. `-q` lists modules

---

## 13. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | C |
| 7 | B |

---

## 14. Key Takeaways

- NetExec supports MSSQL through a dedicated protocol implementation.
- `nxc mssql -L` lists available MSSQL modules.
- `nxc mssql -M <module_name> --options` inspects module options.
- `-M` selects a module.
- `-o` supplies module-specific options.
- `-q` executes SQL queries through built-in functionality.
- SQL queries and modules are different mechanisms.
- Authentication and authorization must be evaluated separately.
- SQL Server permissions exist at server and database levels.
- The `sysadmin` role provides extensive server-level privileges.
- MSSQL modules are version-dependent.
- Always inspect your installed module list instead of assuming a module exists.

---

## 15. Next Lesson

**Lesson 20 — Module Development**

In the next lesson, we will explore:

- NetExec's module architecture.
- The `NXCModule` class.
- Module initialization.
- Module options.
- Module lifecycle methods.
- Logging and output.
- Developing a basic custom module.
- Testing and debugging modules.

---

## 16. References

1. NetExec Official Documentation — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

2. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

3. NetExec GitHub Repository — MSSQL Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py

4. NetExec GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

5. Microsoft Learn — SQL Server Security  
   https://learn.microsoft.com/en-us/sql/relational-databases/security/

6. Microsoft Learn — Server-Level Roles  
   https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/server-level-roles

7. Microsoft Learn — Database-Level Roles  
   https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles

---

**NetExec Master Academy**  
*Understand the protocol. Master the tool. Practice responsibly.*