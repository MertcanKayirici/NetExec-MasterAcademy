# Lab 14 — MSSQL Modules

> **NetExec Master Academy**  
> **Part:** 03 — Protocols and Modules  
> **Protocol:** MSSQL  
> **Level:** Intermediate  
> **Tool:** NetExec (`nxc`)  
> **Objective:** Understand Microsoft SQL Server assessment through NetExec, inspect available MSSQL modules, test authorized authentication, perform basic SQL enumeration, and document database security observations.

---

## 1. Lab Objectives

Microsoft SQL Server (MSSQL) is a relational database management system developed by Microsoft.

NetExec provides an MSSQL protocol implementation that can be used to assess SQL Server connectivity, authentication, database access, and selected administrative capabilities.

In this lab, you will learn how to:

- Understand MSSQL fundamentals.
- Identify common SQL Server ports.
- Check MSSQL service availability.
- Authenticate using Windows or local SQL authentication.
- Discover available MSSQL modules.
- Inspect module-specific options.
- Execute basic SQL queries.
- Enumerate accessible databases.
- Understand SQL Server permissions.
- Interpret authentication and execution results.
- Document an MSSQL assessment.

### Expected Outcomes

| Objective | Expected Result |
|---|---|
| MSSQL fundamentals | Understand SQL Server |
| Service discovery | Identify SQL Server endpoints |
| Authentication | Test authorized credentials |
| Module discovery | List available modules |
| SQL execution | Execute read-only queries |
| Database enumeration | Identify accessible databases |
| Permission analysis | Understand account privileges |
| Reporting | Produce an MSSQL assessment report |

---

## 2. MSSQL Fundamentals

Microsoft SQL Server is commonly used in enterprise environments for:

- Business applications.
- Financial systems.
- Enterprise resource planning (ERP).
- Customer relationship management (CRM).
- Application backends.
- Data warehouses.
- Reporting systems.

### MSSQL Architecture

```text
                  Assessment Machine
                         |
                         v
                      NetExec
                         |
                         v
                    MSSQL Protocol
                         |
                         v
                  SQL Server Endpoint
                         |
                         v
                  Authentication Layer
                         |
                         v
                   Database Engine
                         |
              +----------+----------+
              |                     |
              v                     v
          Databases             SQL Queries
              |                     |
              v                     v
          Tables / Views       Query Results
```

### Common MSSQL Port

| Port | Protocol | Description |
|---:|---|---|
| 1433 | TCP | Default SQL Server Database Engine port |
| 1434 | UDP | Commonly used by SQL Server Browser |
| Custom | TCP | Configurable SQL Server instance port |

Important:

- Port 1433 is the default TCP port for a default SQL Server instance.
- Named instances may use dynamic or explicitly configured ports.
- SQL Server Browser commonly uses UDP 1434.
- Administrators can configure non-default ports.

Do not assume every SQL Server instance uses port 1433.

---

## 3. MSSQL Authentication Models

SQL Server supports different authentication mechanisms.

### 3.1 Windows Authentication

Windows Authentication uses Windows security identities.

Depending on the environment, authentication may involve:

- NTLM.
- Kerberos.
- Domain accounts.
- Integrated Windows authentication.

Example:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-d <lab_domain>
```

When SMB is unavailable, explicitly specifying the domain can provide NetExec with the required domain context.

### 3.2 Local Authentication

NetExec supports local authentication through the `--local-auth` option.

Example:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--local-auth
```

This is useful when assessing local SQL Server authentication accounts, such as an authorized SQL login.

### 3.3 Authentication Comparison

| Authentication | Identity Source | Example |
|---|---|---|
| Windows Authentication | Windows or domain identity | Domain account |
| Local Authentication | Local SQL authentication context | SQL login |

The exact authentication configuration depends on SQL Server settings.

### Important Distinction

A valid Windows account does not automatically have permission to access SQL Server.

Similarly, successful SQL authentication does not automatically provide administrative database privileges.

---

## 4. MSSQL Service Discovery

Before authentication, identify whether the SQL Server endpoint is reachable.

### 4.1 Check the Default TCP Port

```bash
nc -vz <authorized_target> 1433
```

### 4.2 Check a Custom TCP Port

```bash
nc -vz <authorized_target> <custom_mssql_port>
```

### 4.3 Inspect the Endpoint

```bash
nmap -sV -p 1433 <authorized_target>
```

For an explicitly authorized lab, this can help identify the service and version information exposed by the endpoint.

### Discovery Checklist

```text
[ ] Target identified.
[ ] TCP 1433 checked.
[ ] Custom port checked if applicable.
[ ] Service response recorded.
[ ] SQL Server version information recorded if available.
[ ] Network accessibility confirmed.
```

---

## 5. Basic NetExec MSSQL Usage

NetExec uses the `mssql` protocol selector.

### 5.1 Check NetExec Version

```bash
nxc --version
```

### 5.2 Display MSSQL Help

```bash
nxc mssql --help
```

### 5.3 Basic Connection

```bash
nxc mssql <authorized_target>
```

This performs a basic protocol connection attempt.

### 5.4 Authenticated Connection

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

### 5.5 Specify a Domain

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-d <lab_domain>
```

### 5.6 Local Authentication

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--local-auth
```

### 5.7 Specify a Custom Port

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--port <custom_mssql_port>
```

Check the installed version's help output before relying on a particular option.

---

## 6. Understanding MSSQL Authentication Results

A successful authentication result means SQL Server accepted the supplied credentials.

It does not necessarily mean that the account can:

- Read every database.
- Modify database objects.
- Create new databases.
- Execute operating system commands.
- Access linked servers.
- Manage SQL Server configuration.

### Example Output

```text
MSSQL  192.0.2.20  1433  SQL-SERVER
[+] CORP\labuser:********
```

Illustrative output only.

### Understanding `Pwn3d!`

NetExec may append `Pwn3d!` when it identifies the relevant administrative or command-execution capability for the protocol.

For MSSQL, interpret this status in the context of the actual permission checks performed by the installed version.

Do not treat a successful login as proof of unrestricted database or operating-system access.

### Result Interpretation

| Result | Meaning |
|---|---|
| Connection failure | SQL Server endpoint could not be reached |
| Authentication failure | Credentials were rejected |
| Authentication successful | SQL Server accepted the identity |
| Database access denied | The identity lacks required database permissions |
| `Pwn3d!` | NetExec identified elevated capability according to its MSSQL checks |

---

## 7. MSSQL Module Discovery

NetExec uses a shared module interface.

However, module availability depends on the installed release and the protocol support implemented by each module.

### 7.1 List MSSQL Modules

```bash
nxc mssql -L
```

### 7.2 Inspect a Listed Module

```bash
nxc mssql -M <module_name> --options
```

### 7.3 Execute a Module

For an authorized module and target:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### 7.4 Supply Module Options

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

### Module Discovery Workflow

```text
Display MSSQL Help
        |
        v
List MSSQL Modules
        |
        v
Identify Available Modules
        |
        v
Inspect Module Options
        |
        v
Review Module Behavior
        |
        v
Run Approved Lab Module
        |
        v
Record Results
```

### Important Module Rules

- Use `nxc mssql -L` to discover modules.
- Use `--options` to inspect a specific module.
- Do not assume that every NetExec module supports MSSQL.
- Do not copy module names from an unrelated protocol.
- Verify module availability in the installed release.
- Review the module's behavior before execution.

---

## 8. Built-in MSSQL Functionality vs Modules

MSSQL provides protocol-specific functionality in addition to the common module system.

These should not be confused.

| Functionality | Category | Purpose |
|---|---|---|
| `--local-auth` | Protocol option | Use local authentication |
| `--port` | Protocol option | Specify an endpoint port |
| `--rid-brute` | Protocol option | Enumerate account-related RID information |
| `-q` | SQL query execution | Execute a SQL query |
| `-x` | Command execution | Execute a Windows command through supported SQL Server functionality |
| `-X` | PowerShell execution | Execute PowerShell through supported functionality |
| `-M` | Module selection | Execute a discovered module |

Availability and exact behavior should be verified with:

```bash
nxc mssql --help
```

### Key Concept

`-M` does not execute an arbitrary SQL statement.

For SQL queries, use the query option supported by the installed MSSQL protocol implementation.

---

## 9. Executing SQL Queries

NetExec supports SQL query execution using the `-q` option.

Only execute queries against authorized databases.

### 9.1 Basic Query

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT 1;"
```

Expected logical result:

```text
1
```

### 9.2 Identify the SQL Server Version

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT @@VERSION;"
```

This returns SQL Server version information.

### 9.3 Identify the Current SQL Login

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT SYSTEM_USER;"
```

### 9.4 Identify the Current Database

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT DB_NAME();"
```

### 9.5 Check the Current Database User

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT USER_NAME();"
```

### Query Reference

| Query | Purpose |
|---|---|
| `SELECT 1;` | Test SQL query execution |
| `SELECT @@VERSION;` | Identify SQL Server version |
| `SELECT SYSTEM_USER;` | Identify current login |
| `SELECT DB_NAME();` | Identify current database |
| `SELECT USER_NAME();` | Identify current database user |

---

## 10. Database Enumeration

SQL Server contains system databases and user-created databases.

### 10.1 List Database Names

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT name FROM sys.databases;"
```

### Common System Databases

| Database | Description |
|---|---|
| master | Instance-level system information |
| model | Template for new databases |
| msdb | SQL Server Agent and related information |
| tempdb | Temporary database operations |

User databases are created for application and business data.

### 10.2 Inspect the Current Database

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT DB_NAME() AS CurrentDatabase;"
```

### 10.3 List Tables in the Current Database

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE = 'BASE TABLE';"
```

This query lists base tables visible through the current database context.

### 10.4 List Views

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.VIEWS;"
```

### 10.5 Inspect Table Columns

Replace `<table_name>` with a table name from the authorized lab database.

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT COLUMN_NAME, DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME = '<table_name>';"
```

### Enumeration Workflow

```text
Authenticate
    |
    v
Identify Current Database
    |
    v
List Accessible Databases
    |
    v
Identify Relevant Database
    |
    v
List Tables and Views
    |
    v
Inspect Column Metadata
    |
    v
Document Permissions and Findings
```

### Scope Reminder

Database enumeration should be limited to approved metadata and test data.

Do not retrieve personal, financial, or confidential production records unless explicitly authorized and necessary for the assessment.

---

## 11. SQL Server Permissions

SQL Server uses a permission system to control access to database resources and server-level operations.

### Common Server Roles

| Role | General Purpose |
|---|---|
| sysadmin | Full SQL Server administrative privileges |
| serveradmin | Server-wide configuration management |
| securityadmin | Security and login management |
| processadmin | Process management |
| setupadmin | Linked-server and startup procedure management |
| bulkadmin | Bulk data import capabilities |
| diskadmin | Disk-file management |

Actual permissions should be evaluated through effective permissions and role membership rather than inferred from a username.

### 11.1 Identify Server Role Membership

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT IS_SRVROLEMEMBER('sysadmin') AS IsSysAdmin;"
```

Interpretation:

| Result | Meaning |
|---|---|
| 1 | Current login is a member of the role |
| 0 | Current login is not a member |
| NULL | Role or membership evaluation could not be determined |

### 11.2 Identify the Current Login

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT SYSTEM_USER AS CurrentLogin;"
```

### 11.3 Review Database Permissions

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT * FROM fn_my_permissions(NULL, 'SERVER');"
```

This query requests the permissions available to the current login at the server scope.

### Permission Assessment Checklist

```text
[ ] Current login identified.
[ ] Current database identified.
[ ] Server role membership checked.
[ ] Server-level permissions reviewed.
[ ] Database access reviewed.
[ ] Excessive permissions documented.
```

---

## 12. RID Enumeration

NetExec provides an MSSQL protocol option for RID-based enumeration.

First inspect the installed version:

```bash
nxc mssql --help
```

If the option is available, an authorized lab example is:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--rid-brute
```

Some versions may accept an explicit upper limit:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
--rid-brute <limit>
```

### Purpose

RID enumeration can help identify account-related information exposed through the SQL Server environment.

### Operational Considerations

- Use a small, controlled range in a lab.
- Avoid unnecessary enumeration against production systems.
- Record the range and output.
- Verify the installed version's syntax.
- Treat returned identities as assessment data.

---

## 13. SQL Server Command Execution

NetExec can provide operating-system command execution through supported SQL Server functionality.

This is a privileged operation and must only be tested in an explicitly authorized lab.

### Important Concept: `xp_cmdshell`

`xp_cmdshell` is a SQL Server extended stored procedure that can execute operating-system commands.

Its availability and permissions depend on SQL Server configuration.

Do not enable it merely to test whether command execution is possible.

### 13.1 Understand the Execution Options

| Option | Purpose |
|---|---|
| `-q` | Execute SQL query |
| `-x` | Execute Windows command through supported MSSQL functionality |
| `-X` | Execute PowerShell through supported functionality |

### 13.2 Harmless Command Execution Test

Only if the lab administrator has explicitly enabled and approved this capability:

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-x "whoami"
```

### 13.3 PowerShell Test

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-X '$PSVersionTable'
```

### Important Security Notes

- SQL authentication is not equivalent to operating-system command execution.
- `xp_cmdshell` may be disabled.
- SQL Server permissions can restrict its use.
- Command execution may run under a service or configured proxy account.
- Avoid enabling privileged features without explicit authorization.

For this academy, the objective is to understand the capability and its security implications, not to modify a production SQL Server configuration.

---

## 14. MSSQL Module Assessment

MSSQL modules can provide additional assessment functionality.

The exact catalogue changes between NetExec releases.

### Module Discovery

```bash
nxc mssql -L
```

### Module Inspection

```bash
nxc mssql -M <module_name> --options
```

### Module Execution

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name>
```

### Module Execution with Options

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-M <module_name> \
-o KEY=value
```

### Module Review Table

| Review Item | Question |
|---|---|
| Module name | Is it listed by the installed version? |
| Description | What does the module do? |
| Required permissions | What access does it require? |
| Module options | Which parameters are mandatory? |
| Side effects | Does it modify server or database state? |
| Output | What information does it return? |
| Cleanup | Does it create temporary objects or files? |

### Module Safety

Before executing a module:

1. Confirm that the target is in scope.
2. Read the module description.
3. Inspect its options.
4. Understand its required permissions.
5. Identify potential side effects.
6. Obtain approval for any state-changing operation.
7. Record its output.

Do not execute a module simply because it appears in the module list.

---

## 15. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | SQL Server is not listening | Check the service and port |
| Timeout | Firewall or routing restriction | Verify network connectivity |
| Authentication failure | Incorrect credentials | Verify authorized lab credentials |
| Domain authentication failure | Incorrect domain context | Check domain and DNS configuration |
| Local authentication failure | Incorrect SQL login context | Review authentication configuration |
| Login successful but query denied | Insufficient database permissions | Review effective permissions |
| Database not visible | Restricted database access | Check database visibility and permissions |
| Query syntax error | Invalid SQL statement | Validate the query |
| Command execution fails | Feature disabled or insufficient permissions | Review SQL Server configuration |
| Module unavailable | Module does not support MSSQL or is absent in this release | Inspect the module catalogue |
| Custom port failure | Incorrect endpoint configuration | Verify the SQL Server listener port |

### Diagnostic Commands

```bash
nxc mssql --help
```

```bash
nc -vz <authorized_target> 1433
```

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT 1;"
```

### Troubleshooting Workflow

```text
Connection Failure
       |
       v
Check Network and Port
       |
       v
Check SQL Server Listener
       |
       v
Check Authentication
       |
       v
Check Database Permissions
       |
       v
Check Query Syntax
       |
       v
Record the Root Cause
```

---

## 16. Security Recommendations

| Risk | Recommended Action |
|---|---|
| SQL Server exposed to unnecessary networks | Restrict inbound access |
| Weak SQL authentication configuration | Apply strong authentication policies |
| Excessive `sysadmin` membership | Apply least privilege |
| Unnecessary `xp_cmdshell` availability | Disable when not required |
| Excessive database permissions | Review effective permissions |
| Unnecessary database visibility | Apply appropriate access controls |
| Unmanaged SQL logins | Review login inventory |
| Unencrypted or improperly configured connections | Review encryption requirements |
| Exposed database service accounts | Use managed service identities where appropriate |
| Unnecessary linked-server privileges | Review linked-server security mappings |

### Assessment Principles

1. Verify the target is in scope.
2. Use authorized credentials.
3. Prefer read-only queries during initial enumeration.
4. Avoid retrieving unnecessary sensitive records.
5. Do not enable privileged SQL features without approval.
6. Review permissions separately from authentication.
7. Record all state-changing operations.
8. Include evidence and remediation recommendations.

---

## 17. Practical Exercises

All exercises must be performed against an isolated SQL Server lab or explicitly authorized targets.

### Exercise 01 — Identify MSSQL Service

**Objective:** Check whether the default SQL Server port is reachable.

```bash
nc -vz <authorized_target> 1433
```

Record:

```text
Target:
Port:
Connection Status:
Additional Notes:
```

### Exercise 02 — Inspect Protocol Options

**Objective:** Understand the installed MSSQL protocol options.

```bash
nxc mssql --help
```

Record:

- Authentication options.
- Port configuration.
- Query execution options.
- Module-related options.
- Additional protocol functionality.

### Exercise 03 — Discover Modules

**Objective:** Identify modules available for MSSQL.

```bash
nxc mssql -L
```

Record:

```text
NetExec Version:
Module Count:
Module Names:
MSSQL Compatibility:
Notes:
```

### Exercise 04 — Test Authentication

**Objective:** Authenticate with an authorized lab account.

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>'
```

Record:

- Authentication result.
- Target hostname.
- SQL Server port.
- Account context.
- Additional privilege indicators.

### Exercise 05 — Execute a Basic Query

**Objective:** Verify read-only SQL query execution.

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT 1;"
```

Expected logical result:

```text
1
```

### Exercise 06 — Identify SQL Server Version

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT @@VERSION;"
```

Record the returned version information.

### Exercise 07 — Enumerate Databases

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT name FROM sys.databases;"
```

Record the accessible database names.

### Exercise 08 — Inspect Database Metadata

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT TABLE_SCHEMA, TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE = 'BASE TABLE';"
```

Record the visible table metadata.

### Exercise 09 — Review Server Role Membership

```bash
nxc mssql <authorized_target> \
-u <lab_username> \
-p '<lab_password>' \
-q "SELECT IS_SRVROLEMEMBER('sysadmin') AS IsSysAdmin;"
```

Explain the returned value.

### Exercise 10 — Inspect a Module

Choose a module discovered in Exercise 03.

```bash
nxc mssql -M <module_name> --options
```

Document:

- Purpose.
- Required options.
- Permission requirements.
- Potential side effects.
- Whether it is suitable for the lab.

Do not execute a module that performs an unapproved state-changing action.

---

## 18. MSSQL Assessment Report

Use the following template to document the results.

```markdown
# MSSQL Assessment Report

## Assessment Information

- Date:
- NetExec Version:
- Target:
- Scope:
- Assessor:

## Service Discovery

- SQL Server Host:
- Port:
- Service Status:
- SQL Server Version:

## Authentication

- Authentication Type:
- Username:
- Domain:
- Authentication Result:
- Privilege Indicators:

## Module Discovery

- Module Listing:
- Available Modules:
- Module Inspected:
- Module Options:
- Potential Side Effects:

## Database Enumeration

| Database | Accessible | Notes |
|---|---|---|
| master | | |
| model | | |
| msdb | | |
| tempdb | | |
| User Database | | |

## Query Results

| Query | Result |
|---|---|
| SELECT 1 | |
| SELECT @@VERSION | |
| SELECT SYSTEM_USER | |
| SELECT DB_NAME() | |

## Permission Assessment

- Current Login:
- Current Database:
- sysadmin Membership:
- Server Permissions:
- Database Permissions:

## Command Execution

- Capability Tested:
- Result:
- Execution Context:
- Configuration Notes:

## Findings

### Finding 01

- Observation:
- Evidence:
- Impact:
- Recommendation:

## Limitations

- Network Restrictions:
- Authentication Restrictions:
- Database Restrictions:
- Module Limitations:

## Conclusion

Summarize SQL Server exposure, authentication, database access,
permissions, and security observations.
```

---

## 19. Quick Reference

| Task | Command |
|---|---|
| Check version | `nxc --version` |
| MSSQL help | `nxc mssql --help` |
| Basic connection | `nxc mssql <target>` |
| Authentication | `nxc mssql <target> -u <user> -p '<pass>'` |
| Specify domain | `nxc mssql <target> -u <user> -p '<pass>' -d <domain>` |
| Local authentication | `nxc mssql <target> -u <user> -p '<pass>' --local-auth` |
| Custom port | `nxc mssql <target> --port <port>` |
| List modules | `nxc mssql -L` |
| Inspect module | `nxc mssql -M <module> --options` |
| Execute SQL query | `nxc mssql <target> -u <user> -p '<pass>' -q "SELECT 1;"` |
| SQL Server version | `-q "SELECT @@VERSION;"` |
| Current login | `-q "SELECT SYSTEM_USER;"` |
| Current database | `-q "SELECT DB_NAME();"` |
| List databases | `-q "SELECT name FROM sys.databases;"` |
| Check sysadmin | `-q "SELECT IS_SRVROLEMEMBER('sysadmin');"` |
| Check TCP port | `nc -vz <target> 1433` |

---

## 20. Lab Completion Checklist

```text
[ ] Understand MSSQL fundamentals.
[ ] Understand SQL Server authentication models.
[ ] Identify common MSSQL ports.
[ ] Check SQL Server service availability.
[ ] Display MSSQL protocol help.
[ ] Test authorized authentication.
[ ] Distinguish Windows and local authentication.
[ ] Discover MSSQL modules.
[ ] Inspect a module's options.
[ ] Understand protocol options vs modules.
[ ] Execute a basic SQL query.
[ ] Identify the SQL Server version.
[ ] Enumerate accessible databases.
[ ] Inspect database metadata.
[ ] Review server role membership.
[ ] Understand xp_cmdshell implications.
[ ] Document assessment results.
[ ] Complete the knowledge check.
```

---

## 21. Knowledge Check

1. What is Microsoft SQL Server?
2. Which TCP port is commonly used by SQL Server?
3. What is SQL Server Browser used for?
4. What is the difference between Windows Authentication and local SQL authentication?
5. Which NetExec protocol selector is used for SQL Server?
6. How do you list available MSSQL modules?
7. What is the purpose of `--options`?
8. What is the difference between `-M` and `-q`?
9. Which query returns the SQL Server version?
10. Which query identifies the current login?
11. What are the four common system databases?
12. What does `IS_SRVROLEMEMBER` evaluate?
13. What does membership in `sysadmin` generally imply?
14. What is `xp_cmdshell`?
15. Why should `xp_cmdshell` be restricted?
16. Does successful SQL authentication guarantee operating-system command execution?
17. Why should database enumeration be scoped?
18. What should be reviewed before executing an MSSQL module?
19. What is the difference between authentication and authorization?
20. Which findings should be included in an MSSQL assessment report?

---

## 22. References

- [NetExec Documentation](https://www.netexec.wiki/)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [NetExec — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec — MSSQL Authentication](https://www.netexec.wiki/mssql-protocol/authentication)
- [NetExec — MSSQL Command Execution](https://www.netexec.wiki/mssql-protocol/mssql-command)
- [NetExec — MSSQL Linked Servers](https://www.netexec.wiki/mssql-protocol/mssql-linked-servers)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [Microsoft Learn — SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Microsoft Learn — SQL Server Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/security-center-for-sql-server-database-engine-and-azure-sql-database)
- [Microsoft Learn — xp_cmdshell Server Configuration Option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/xp-cmdshell-server-configuration-option)

---

**Lab 14 Complete — MSSQL Modules**

**Next Lab:** `15_SSH_Modules.md`

The next lab introduces SSH through NetExec, including Linux remote access, authentication methods, module discovery, and basic remote system assessment.