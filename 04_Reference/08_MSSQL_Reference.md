# NetExec MSSQL Protocol Reference

## 1. Overview

Microsoft SQL Server (MSSQL) is a relational database management system developed by Microsoft.

It is widely used in enterprise environments for storing, managing, and processing structured data.

NetExec provides MSSQL functionality for authorized database security assessments.

This reference covers:

- MSSQL connectivity
- SQL Server authentication
- Windows authentication
- Local SQL authentication
- NTLM hash authentication
- Database enumeration
- Table enumeration
- SQL query execution
- Server privilege identification
- RID enumeration
- Linked server discovery
- Command execution capabilities
- Database security assessment

**Protocol command:**

```bash
nxc mssql <target> [options]
```

**Default port:** TCP 1433

---

## 2. MSSQL Protocol Basics

### 2.1 Common MSSQL Ports

| Port | Service | Description |
|---|---|---|
| 1433/TCP | MSSQL | Default SQL Server instance |
| 1434/UDP | SQL Server Browser | Instance discovery |
| Dynamic TCP | MSSQL | Named instances may use dynamic ports |
| Custom TCP | MSSQL | Administratively configured SQL Server ports |

### 2.2 SQL Server Architecture

| Component | Description |
|---|---|
| SQL Server Instance | Running database engine |
| Database | Logical container for database objects |
| Table | Stores structured records |
| Schema | Organizes database objects |
| Login | Server-level authentication identity |
| Database User | Database-level security identity |
| Server Role | Server-level permissions |
| Database Role | Database-level permissions |
| Linked Server | Connection to another external data source or SQL Server |

### 2.3 Important SQL Server Databases

| Database | Purpose |
|---|---|
| `master` | Server configuration and metadata |
| `model` | Template for newly created databases |
| `msdb` | SQL Server Agent and management information |
| `tempdb` | Temporary objects and internal operations |

---

## 3. Basic MSSQL Commands

### 3.1 Display MSSQL Help

```bash
nxc mssql --help
```

### 3.2 Basic Connectivity Check

```bash
nxc mssql <authorized_target>
```

### 3.3 Check Multiple Authorized Targets

```bash
nxc mssql <authorized_target_range>
```

### 3.4 Read Targets from a File

```bash
nxc mssql targets.txt
```

### 3.5 Specify a Port

```bash
nxc mssql <authorized_target> \
    --port <port_number>
```

Example:

```bash
nxc mssql <authorized_target> \
    --port 1433
```

### 3.6 Verbose Output

```bash
nxc mssql <authorized_target> --verbose
```

### 3.7 Debug Output

```bash
nxc mssql <authorized_target> --debug
```

---

## 4. MSSQL Authentication

NetExec supports Windows authentication and local SQL authentication.

These authentication contexts must be distinguished when assessing SQL Server access.

### 4.1 Windows Authentication

Windows authentication uses a Windows account.

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.2 Domain Authentication

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain>
```

Specifying the domain is particularly useful when SMB is unavailable and NetExec cannot retrieve domain information through an initial SMB connection.

### 4.3 Local SQL Authentication

Use `--local-auth` to select local SQL authentication.

```bash
nxc mssql <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -p '<lab_password>'
```

### 4.4 NTLM Hash Authentication

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -H <NT_HASH>
```

### 4.5 Authentication Options

| Option | Description |
|---|---|
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--local-auth` | Use local SQL authentication |
| `--port` | Specify MSSQL port |
| `-id` | Use credentials stored in the NetExec database |

### 4.6 Authentication Considerations

- Windows authentication uses Windows account credentials.
- Local authentication uses SQL Server login credentials.
- SQL Server authentication must be enabled and configured for local SQL logins.
- A valid SQL login does not automatically have database administrator privileges.
- Authentication success and `sysadmin` membership are separate conditions.

---

## 5. MSSQL Host Information

### 5.1 Overview

NetExec can retrieve information about the SQL Server instance during connection and authentication.

Depending on the target, information may include:

| Field | Description |
|---|---|
| Hostname | SQL Server hostname |
| Domain | Windows domain |
| Operating System | Reported server OS |
| SQL Server Version | SQL Server version information |
| SQL Server Edition | SQL Server edition |
| Encryption | Connection encryption information |
| Instance | SQL Server instance information |
| Authentication Result | Login result |

### 5.2 Example Output

```text
MSSQL 192.0.2.10 1433 SERVER01
[*] Windows Server
    (name:SERVER01)
    (domain:LAB)
    (EncryptionReq:False)
```

The output is illustrative. Actual fields vary by NetExec version and target configuration.

### 5.3 Encryption Information

The `EncryptionReq` field indicates information about the SQL Server encryption negotiation.

Do not interpret this field as a complete assessment of TLS certificate validity or the security of every connection.

---

## 6. SQL Server Privilege Identification

### 6.1 Overview

NetExec checks whether the authenticated SQL Server login belongs to the `sysadmin` fixed server role.

This is an important distinction when reviewing database access.

### 6.2 Check Successful Authentication

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'
```

### 6.3 Understanding Pwn3d!

Example:

```text
MSSQL 192.0.2.10 1433 SERVER01
[+] LAB\administrator:******** (Pwn3d!)
```

For MSSQL, `(Pwn3d!)` indicates that the account has been identified as a member of the SQL Server `sysadmin` role.

It does not automatically mean that the Windows account is a Domain Admin.

### 6.4 SQL Server Roles

| Role | Description |
|---|---|
| `sysadmin` | Full SQL Server administrative privileges |
| `serveradmin` | Server-wide configuration management |
| `securityadmin` | Login and permission management |
| `processadmin` | Process management |
| `setupadmin` | Linked server and setup-related management |
| `bulkadmin` | Bulk operation permissions |
| `diskadmin` | Disk file management |
| `dbcreator` | Database creation and management |

### 6.5 Verify Server Role Membership

An authorized SQL query can check the current login:

```sql
SELECT IS_SRVROLEMEMBER('sysadmin') AS IsSysadmin;
```

Interpretation:

| Result | Meaning |
|---|---|
| `1` | Member of the role |
| `0` | Not a member |
| `NULL` | Membership could not be determined |

---

## 7. SQL Query Execution

### 7.1 Overview

NetExec provides the `-q` option for executing SQL queries.

This is one of the primary MSSQL protocol features.

### 7.2 Basic Query Syntax

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q '<sql_query>'
```

### 7.3 Display Current SQL Login

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT SYSTEM_USER;'
```

### 7.4 Display Current Database

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT DB_NAME();'
```

### 7.5 Display SQL Server Version

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT @@VERSION;'
```

### 7.6 Display Server Name

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT @@SERVERNAME;'
```

### 7.7 Display Current Login Privileges

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT IS_SRVROLEMEMBER('sysadmin');"
```

### 7.8 Query Options

| Option | Description |
|---|---|
| `-q` | Execute an SQL query |
| `-u` | Username |
| `-p` | Password |
| `-H` | NTLM hash |
| `-d` | Domain |
| `--local-auth` | Local SQL authentication |

---

## 8. Database Enumeration

### 8.1 Overview

Database enumeration identifies databases available on a SQL Server instance.

This helps understand the server's data organization and the permissions available to the authenticated login.

### 8.2 List Databases

The following query lists database names and owners:

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT name, SUSER_SNAME(owner_sid) AS owner FROM sys.databases ORDER BY name;"
```

### 8.3 List Databases Using the System View

```sql
SELECT name
FROM sys.databases
ORDER BY name;
```

### 8.4 Database Information

| Field | Description |
|---|---|
| `name` | Database name |
| `database_id` | Database identifier |
| `create_date` | Database creation date |
| `state_desc` | Database state |
| `compatibility_level` | Compatibility level |
| `owner_sid` | Database owner SID |

### 8.5 Database Access

A database appearing in `sys.databases` does not automatically mean that the current login can read every object inside it.

Check database-specific permissions separately.

---

## 9. Table Enumeration

### 9.1 Overview

Tables store structured information inside a database.

The `sys.tables` catalog view can be used to enumerate user tables.

### 9.2 List Tables in the Current Database

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT name FROM sys.tables ORDER BY name;"
```

### 9.3 List Tables in a Specific Database

```sql
USE [<database_name>];

SELECT
    SCHEMA_NAME(schema_id) AS SchemaName,
    name AS TableName
FROM sys.tables
ORDER BY SchemaName, TableName;
```

### 9.4 List Table Columns

```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    COLUMN_NAME,
    DATA_TYPE
FROM INFORMATION_SCHEMA.COLUMNS
ORDER BY TABLE_SCHEMA, TABLE_NAME, ORDINAL_POSITION;
```

### 9.5 Important Catalog Views

| View | Description |
|---|---|
| `sys.databases` | Database metadata |
| `sys.tables` | User table metadata |
| `sys.columns` | Column metadata |
| `sys.schemas` | Schema metadata |
| `sys.objects` | Database objects |
| `sys.server_principals` | Server-level security principals |
| `sys.database_principals` | Database-level security principals |
| `sys.server_role_members` | Server role membership |
| `sys.database_role_members` | Database role membership |

Metadata visibility depends on the authenticated login's permissions.

---

## 10. Login and User Enumeration

### 10.1 List Server Logins

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT name, type_desc, is_disabled FROM sys.server_principals ORDER BY name;"
```

### 10.2 List Database Users

```sql
SELECT
    name,
    type_desc,
    authentication_type_desc
FROM sys.database_principals
ORDER BY name;
```

### 10.3 List Server Role Members

```sql
SELECT
    member_principal.name AS LoginName,
    role_principal.name AS ServerRole
FROM sys.server_role_members AS role_members
JOIN sys.server_principals AS role_principal
    ON role_members.role_principal_id = role_principal.principal_id
JOIN sys.server_principals AS member_principal
    ON role_members.member_principal_id = member_principal.principal_id
ORDER BY LoginName, ServerRole;
```

### 10.4 Important Distinctions

| Object | Scope |
|---|---|
| SQL Login | SQL Server instance |
| Database User | Individual database |
| Server Role | SQL Server instance |
| Database Role | Individual database |
| Windows Group Login | Windows security principal mapped to SQL Server |

---

## 11. RID Enumeration

### 11.1 Overview

NetExec supports RID enumeration through MSSQL.

RID enumeration uses SQL Server functionality to resolve domain SIDs into account and group names.

### 11.2 Basic Syntax

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --rid-brute <maximum_rid>
```

### 11.3 Example

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --rid-brute 1000
```

### 11.4 Important Notes

- RID enumeration relies on SQL Server query permissions.
- The server must be able to resolve the relevant domain SID.
- Results depend on the domain and SQL Server environment.
- RID enumeration is not guaranteed to work on standalone SQL Server installations.

---

## 12. MSSQL Linked Servers

### 12.1 Overview

A linked server allows one SQL Server instance to communicate with another server or external data source.

Linked servers can provide access to remote databases.

Security assessments should review:

- Linked server configuration
- Login mappings
- Security context delegation
- Remote permissions
- Provider configuration

### 12.2 Enumerate Linked Servers

NetExec provides the `enum_links` module.

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -M enum_links
```

### 12.3 Linked Server Assessment

Review the following SQL Server metadata:

```sql
SELECT
    name,
    product,
    provider,
    data_source,
    is_linked
FROM sys.servers
WHERE is_linked = 1;
```

### 12.4 Important Security Considerations

- A linked server does not automatically grant access to remote data.
- Login mappings determine the remote security context.
- Remote server permissions must be evaluated separately.
- Cross-domain connections may introduce additional trust considerations.

---

## 13. MSSQL Command Execution

### 13.1 Overview

NetExec supports Windows command execution through SQL Server when the required SQL Server configuration and permissions are available.

The MSSQL protocol supports:

- `-x` for Windows command execution
- `-X` for PowerShell command execution

The `xp_cmdshell` feature is commonly involved in this execution path.

### 13.2 Windows Command Execution

```bash
nxc mssql <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -x "hostname"
```

### 13.3 PowerShell Execution

```bash
nxc mssql <authorized_target> \
    -u <lab_admin_username> \
    -p '<lab_password>' \
    -X "Get-ComputerInfo"
```

### 13.4 Check xp_cmdshell Configuration

```sql
SELECT
    name,
    value,
    value_in_use
FROM sys.configurations
WHERE name = 'xp_cmdshell';
```

### 13.5 Security Considerations

- `xp_cmdshell` is disabled by default in many SQL Server configurations.
- Enabling it changes server security configuration.
- Execution typically requires elevated SQL Server permissions.
- Commands may execute under a SQL Server service account or a configured proxy account.
- SQL Server `sysadmin` membership and Windows local administrator privileges are not equivalent.

Only use remote command execution in an explicitly authorized environment.

---

## 14. MSSQL Upload and Download

### 14.1 Overview

NetExec provides MSSQL-related file transfer capabilities through supported command execution functionality.

File operations depend on:

- SQL Server configuration
- Execution permissions
- Service account permissions
- File system access
- NetExec version

### 14.2 Check Available Options

```bash
nxc mssql --help
```

### 14.3 File Transfer Considerations

Before performing file operations, verify:

1. The target is included in the authorized scope.
2. The SQL Server service account has the required file system permissions.
3. The destination is approved.
4. The operation does not overwrite production data.
5. Transferred evidence is stored securely.

Exact transfer options and behavior should be verified against the installed NetExec version.

---

## 15. Database Hash Assessment

### 15.1 Overview

SQL Server stores password-related metadata for SQL logins.

Authorized security assessments may need to evaluate password hash storage and configuration.

### 15.2 Security Review

Review:

- SQL Server authentication mode
- SQL login configuration
- Password policy enforcement
- Login permissions
- Disabled accounts
- Server role membership

### 15.3 Credential Protection

Database authentication material must be treated as sensitive information.

Do not store extracted password hashes in public repositories or unprotected files.

Use the installed NetExec help and official module documentation to verify the availability and behavior of database hash collection features.

---

## 16. MSSQL Modules

### 16.1 Overview

NetExec supports protocol-specific modules.

Modules provide additional functionality beyond basic authentication and query execution.

### 16.2 List Available MSSQL Modules

```bash
nxc mssql -L
```

### 16.3 Inspect Module Options

```bash
nxc mssql -M <module_name> --options
```

### 16.4 Execute a Module

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -M <module_name>
```

### 16.5 Important MSSQL Modules

| Module | Purpose |
|---|---|
| `enum_links` | Enumerate configured linked servers |
| `link_query` | Execute a query against a linked server |
| `link_xpcmd` | Execute commands through a linked server |
| `link_enable_cmdshell` | Manage xp_cmdshell configuration on a linked server |

Module names and behavior may change between releases.

Always verify the installed module list and inspect module options before execution.

---

## 17. Output and Logging

### 17.1 Save Results to a Log

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    --log mssql-assessment.log
```

### 17.2 Save SQL Query Output

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT name FROM sys.databases;" \
    | tee databases.txt
```

### 17.3 Append Results

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q "SELECT @@VERSION;" \
    | tee -a mssql-assessment.txt
```

### 17.4 Evidence Checklist

Record:

- Target IP
- SQL Server port
- SQL Server hostname
- SQL Server version
- SQL Server edition
- Authentication method
- Account used
- Authentication result
- `sysadmin` membership
- Accessible databases
- Database roles
- Linked server configuration
- Encryption information
- Assessment timestamp
- NetExec version

---

## 18. Common MSSQL Workflows

### Workflow 1: Identify MSSQL Services

```bash
nxc mssql <authorized_target_range>
```

Purpose:

- Identify reachable MSSQL services.
- Review SQL Server host information.

### Workflow 2: Verify Authorized Credentials

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -d <lab_domain>
```

Purpose:

- Validate Windows authentication.
- Identify the associated domain context.

### Workflow 3: Review Local SQL Authentication

```bash
nxc mssql <authorized_target> \
    --local-auth \
    -u <lab_username> \
    -p '<lab_password>'
```

Purpose:

- Test an approved local SQL login.

### Workflow 4: Identify SQL Server Version

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT @@VERSION;'
```

Purpose:

- Identify the SQL Server version.

### Workflow 5: Enumerate Databases

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT name FROM sys.databases;'
```

Purpose:

- Review database names.

### Workflow 6: Review Linked Servers

```bash
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -M enum_links
```

Purpose:

- Identify configured linked servers.

---

## 19. MSSQL Command Quick Reference

| Task | Command |
|---|---|
| Help | `nxc mssql --help` |
| Basic connectivity | `nxc mssql <target>` |
| Specify port | `--port <port>` |
| Password authentication | `-u <user> -p <password>` |
| Domain authentication | `-d <domain>` |
| Local SQL authentication | `--local-auth` |
| NTLM hash | `-u <user> -H <hash>` |
| SQL query | `-q '<query>'` |
| Windows command | `-x "<command>"` |
| PowerShell command | `-X "<command>"` |
| RID enumeration | `--rid-brute <maximum_rid>` |
| List modules | `-L` |
| Inspect module | `-M <module> --options` |
| Execute module | `-M <module>` |
| Suppress output | `--no-output` |
| Save log | `--log <file>` |
| Verbose output | `--verbose` |
| Debug output | `--debug` |

---

## 20. MSSQL Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection timeout | Network or firewall issue | Verify TCP 1433 or configured port |
| Connection refused | SQL Server service unavailable | Verify SQL Server service |
| Authentication failure | Invalid credentials | Verify login and authentication mode |
| Windows authentication failure | Incorrect domain context | Specify `-d <lab_domain>` |
| Local authentication failure | SQL authentication unavailable | Review SQL Server authentication configuration |
| Access denied | Insufficient SQL permissions | Review server and database roles |
| Query failure | Invalid SQL syntax or permissions | Validate query and object access |
| No databases returned | Metadata visibility restrictions | Review SQL permissions |
| RID enumeration failure | SID resolution unavailable | Verify domain context and query permissions |
| Command execution failure | xp_cmdshell unavailable or insufficient privileges | Review SQL Server configuration and permissions |
| Linked server failure | Invalid mapping or remote access | Review linked server security configuration |
| Encryption error | TLS negotiation issue | Review SQL Server encryption configuration |

### Diagnostic Commands

```bash
# Check NetExec version
nxc --version

# Display MSSQL options
nxc mssql --help

# Test connectivity
nxc mssql <authorized_target>

# Test authentication
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>'

# Check SQL Server version
nxc mssql <authorized_target> \
    -u <lab_username> \
    -p '<lab_password>' \
    -q 'SELECT @@VERSION;'

# Enable debug output
nxc mssql <authorized_target> --debug
```

---

## 21. Best Practices

1. Verify the MSSQL service and port before authentication testing.
2. Distinguish Windows authentication from local SQL authentication.
3. Specify the domain when required.
4. Check `sysadmin` membership separately from authentication success.
5. Enumerate databases before reviewing database objects.
6. Review server roles and database roles separately.
7. Evaluate linked server configurations.
8. Review SQL Server encryption settings.
9. Avoid unnecessary access to production data.
10. Do not enable `xp_cmdshell` without explicit authorization.
11. Treat database credentials and password hashes as sensitive.
12. Protect SQL query output and assessment logs.
13. Review module behavior before execution.
14. Verify command availability against the installed NetExec version.
15. Include SQL Server configuration and permission findings in the final assessment.

---

## 22. References

### Official NetExec Documentation

- [MSSQL Protocol](https://www.netexec.wiki/mssql-protocol)
- [MSSQL Authentication](https://www.netexec.wiki/mssql-protocol/authentication)
- [MSSQL Enumeration](https://www.netexec.wiki/mssql-protocol/enumeration)
- [MSSQL Command Execution](https://www.netexec.wiki/mssql-protocol/mssql-command)
- [MSSQL Linked Servers](https://www.netexec.wiki/mssql-protocol/mssql-linked-servers)
- [MSSQL Privilege Escalation](https://www.netexec.wiki/mssql-protocol/mssql-priv-esc)

### Source Code

- [NetExec MSSQL Implementation](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

### Microsoft Documentation

- [SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [SQL Server Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/)
- [Server-Level Roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/server-level-roles)
- [SQL Server System Catalog Views](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/catalog-views-transact-sql)

---

## 23. Document Information

| Property | Value |
|---|---|
| Academy | NetExec Master Academy |
| Section | 04 - Reference |
| Document | 08 - MSSQL Reference |
| Document Type | Protocol Command Reference |
| Language | English |
| Protocol | MSSQL |
| Default Port | TCP 1433 |
| Status | Reference Document |

---

**NetExec Master Academy**  
*Practical Network Security and Active Directory Assessment*