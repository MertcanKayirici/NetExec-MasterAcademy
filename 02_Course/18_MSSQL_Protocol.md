# 18 - MSSQL Protocol

> **NetExec Master Academy — Course 18**

---

## 1. Introduction

Microsoft SQL Server (MSSQL) is a relational database management system developed by Microsoft.

It is widely used in enterprise environments to store, manage, and process structured data.

MSSQL provides database services for applications, business systems, reporting platforms, and enterprise infrastructure.

NetExec supports MSSQL as one of its remote protocols.

This lesson explains MSSQL fundamentals, database architecture, network communication, authentication methods, permissions, and how NetExec interacts with SQL Server.

All commands in this lesson are intended for authorized environments and isolated training labs.

---

## 2. What Is Microsoft SQL Server?

Microsoft SQL Server is a database management system that stores information in structured databases.

It uses Transact-SQL (T-SQL) as its primary query language.

SQL Server provides functionality for:

- Database creation and management
- Table and record management
- Query execution
- User authentication
- Permission management
- Transaction processing
- Backup and recovery
- Database administration

### 2.1 Main Components

| Component | Description |
|---|---|
| Database Engine | Core service responsible for storing and processing data |
| SQL Server Agent | Automates scheduled administrative tasks |
| SQL Server Browser | Helps clients discover SQL Server instances and their ports |
| SQL Server Management Studio | Graphical administration and query tool |
| Transact-SQL | SQL Server's database query language |

### 2.2 SQL Server Architecture

A simplified SQL Server architecture:

```text
+----------------------+
|    Client Tools      |
|                      |
| SSMS / Applications  |
| NetExec              |
+----------------------+
           |
           | TCP/IP
           |
           v
+----------------------+
|   SQL Server Engine  |
+----------------------+
           |
           v
+----------------------+
|      Database        |
|                      |
| Tables               |
| Views                |
| Procedures           |
| Functions            |
+----------------------+
           |
           v
+----------------------+
|   Database Storage   |
+----------------------+
```

Clients communicate with the SQL Server Database Engine to authenticate, execute queries, and retrieve results.

---

## 3. MSSQL Network Communication

SQL Server supports several network protocols, including:

- TCP/IP
- Named Pipes
- Shared Memory

For remote database communication, TCP/IP is commonly used.

### 3.1 Default MSSQL Port

The default TCP port for a SQL Server default instance is:

```text
1433/TCP
```

However, SQL Server can use custom ports.

Named instances frequently use dynamic ports unless they are configured with a fixed port.

### 3.2 Common SQL Server Ports

| Port | Protocol | Description |
|---|---|---|
| 1433 | TCP | Default Database Engine port |
| 1434 | UDP | SQL Server Browser discovery |
| Custom | TCP | Configured SQL Server instance port |

The actual listening port depends on the SQL Server configuration.

### 3.3 Default Instance and Named Instance

SQL Server supports default instances and named instances.

| Instance Type | Description |
|---|---|
| Default Instance | The primary SQL Server instance on a computer |
| Named Instance | An additional SQL Server instance identified by a specific name |

Example:

```text
Default Instance:
SQLSERVER01

Named Instance:
SQLSERVER01\SQLEXPRESS
```

Named instances can use dynamic TCP ports.

SQL Server Browser can help clients discover the port associated with a named instance.

### 3.4 Checking Network Configuration

Administrators can inspect SQL Server network settings through SQL Server Configuration Manager.

Important settings include:

- TCP/IP enabled or disabled
- Listening IP addresses
- TCP port configuration
- Dynamic port configuration
- SQL Server Browser service status

---

## 4. MSSQL Authentication

SQL Server supports different authentication methods.

The authentication method determines how a client proves its identity to the database server.

### 4.1 Windows Authentication

Windows Authentication uses Windows security identities.

It can authenticate users through domain accounts or local Windows accounts.

In Active Directory environments, Kerberos or NTLM may be used depending on the connection and configuration.

Example identity:

```text
EXAMPLE\lab_user
```

Windows Authentication is commonly used in domain-integrated enterprise environments.

### 4.2 SQL Server Authentication

SQL Server Authentication uses accounts managed directly by SQL Server.

These accounts are known as SQL logins.

Example:

```text
Username: sql_admin
Password: <lab_password>
```

SQL Server Authentication is commonly associated with Mixed Mode authentication.

### 4.3 Authentication Modes

SQL Server supports two main authentication modes.

| Mode | Description |
|---|---|
| Windows Authentication Mode | Uses Windows authentication only |
| Mixed Mode | Supports both Windows Authentication and SQL Server Authentication |

Mixed Mode must be enabled when SQL Server logins are required.

### 4.4 Authentication Comparison

| Feature | Windows Authentication | SQL Server Authentication |
|---|---|---|
| Identity Source | Windows | SQL Server |
| Domain Integration | Supported | Not required |
| SQL Login Required | No | Yes |
| Common Usage | Enterprise environments | Application and database-specific accounts |

### 4.5 Authentication in NetExec

NetExec supports Windows and local SQL Server authentication.

Windows authentication is the default method.

Local SQL authentication can be selected with:

```bash
--local-auth
```

The distinction is important when testing credentials against a SQL Server instance.

---

## 5. SQL Server Databases

A SQL Server instance can contain multiple databases.

Each database can contain its own objects and data.

### 5.1 System Databases

SQL Server includes several system databases.

| Database | Description |
|---|---|
| master | Stores system-level configuration and instance information |
| model | Template used when creating new databases |
| msdb | Stores information used by SQL Server Agent and other features |
| tempdb | Stores temporary objects and intermediate data |

These databases are important for SQL Server operation.

### 5.2 User Databases

User databases contain application-specific information.

Example:

```text
SQL Server Instance
|
+-- master
|
+-- model
|
+-- msdb
|
+-- tempdb
|
+-- ApplicationDB
|
+-- ReportingDB
```

The names and number of user databases depend on the environment.

### 5.3 Database Objects

A database can contain different types of objects.

| Object | Description |
|---|---|
| Tables | Store structured records |
| Views | Represent saved queries |
| Stored Procedures | Store executable SQL logic |
| Functions | Return calculated values or tables |
| Triggers | Execute in response to defined database events |
| Schemas | Organize database objects |

Understanding these objects is important when reviewing database structure.

---

## 6. SQL Server Permissions

SQL Server uses a permission system to control access to server and database resources.

A login authenticates to the SQL Server instance.

A database user represents an identity inside a particular database.

These concepts are related but are not identical.

### 6.1 Logins and Users

| Concept | Description |
|---|---|
| Login | Instance-level authentication identity |
| Database User | Database-level security identity |
| Server Role | Collection of server-level permissions |
| Database Role | Collection of database-level permissions |

A login can be mapped to users in one or more databases.

### 6.2 Server Roles

SQL Server provides fixed server roles for administrative permissions.

Common roles include:

| Role | Description |
|---|---|
| sysadmin | Full administrative control over the SQL Server instance |
| serveradmin | Manages server-wide configuration |
| securityadmin | Manages logins and server-level permissions |
| processadmin | Manages SQL Server processes |
| setupadmin | Manages linked servers and some configuration operations |
| bulkadmin | Performs bulk insert operations |
| diskadmin | Manages disk files |
| dbcreator | Creates, alters, drops, and restores databases |

The `sysadmin` role is the highest built-in server role.

### 6.3 Database Roles

Database roles control permissions inside individual databases.

Common roles include:

| Role | Description |
|---|---|
| db_owner | Full database-level permissions |
| db_datareader | Reads data from user tables and views |
| db_datawriter | Modifies data in user tables and views |
| db_ddladmin | Executes supported Data Definition Language operations |
| db_securityadmin | Manages database permissions and role membership |
| public | Default database role for database users |

Membership in a database role does not automatically grant equivalent server-level permissions.

### 6.4 Permission Evaluation

When evaluating an account, distinguish between:

- Authentication success
- Server-level permissions
- Database-level permissions
- Role membership
- Object-level permissions

A successful login does not necessarily provide administrative access.

---

## 7. Transact-SQL Fundamentals

Transact-SQL (T-SQL) is the language used to communicate with SQL Server.

It extends standard SQL with Microsoft-specific functionality.

### 7.1 Basic Query Structure

General structure:

```sql
SELECT column_name
FROM table_name;
```

Example:

```sql
SELECT name
FROM sys.databases;
```

This query retrieves database names from the SQL Server system catalog.

### 7.2 Retrieving the Current Login

Example:

```sql
SELECT SYSTEM_USER;
```

This returns the login identity associated with the current SQL Server session.

### 7.3 Retrieving the Current Database

Example:

```sql
SELECT DB_NAME();
```

This returns the name of the current database context.

### 7.4 Checking Server Information

Example:

```sql
SELECT @@SERVERNAME;
```

This returns the configured SQL Server instance name.

### 7.5 Checking Server Version

Example:

```sql
SELECT @@VERSION;
```

This returns SQL Server version and environment information.

---

## 8. MSSQL in NetExec

NetExec supports the `mssql` protocol for interacting with Microsoft SQL Server.

The protocol can be selected with:

```bash
nxc mssql
```

NetExec provides functionality for:

- Testing SQL Server authentication
- Using Windows authentication
- Using local SQL authentication
- Executing SQL queries
- Retrieving database information
- Performing supported database enumeration
- Executing authorized operating system commands when the required configuration and permissions are available

### 8.1 Checking MSSQL Options

To display the options available in the installed version:

```bash
nxc mssql --help
```

Protocol-specific options can change between releases.

Always inspect the installed version's help output before using less common options.

### 8.2 General Command Structure

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc mssql 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

NetExec attempts to authenticate to the SQL Server service.

### 8.3 Specify a Custom Port

The `--port` option can be used when SQL Server listens on a non-default port.

Example:

```bash
nxc mssql 192.0.2.10 --port 1435 -u lab_user -p 'LabPassword123!'
```

Use the actual configured port of the authorized SQL Server instance.

---

## 9. Windows Authentication with NetExec

Windows Authentication is the default authentication method for NetExec MSSQL.

It uses Windows credentials to authenticate to the SQL Server instance.

### 9.1 General Command Structure

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password>
```

Example:

```bash
nxc mssql 192.0.2.10 -u lab_user -p 'LabPassword123!'
```

### 9.2 Specifying the Domain

The `-d` option can specify the Windows domain.

Example:

```bash
nxc mssql 192.0.2.10 -u lab_user -p 'LabPassword123!' -d EXAMPLE
```

This is useful when the domain needs to be specified explicitly.

For environments where SMB is unavailable, explicitly providing the domain can help avoid relying on SMB-based domain discovery.

### 9.3 Understanding the Result

Example output:

```text
MSSQL       192.0.2.10  1433  SQL01  [+] EXAMPLE\lab_user:LabPassword123!
```

The output indicates that the supplied Windows identity was accepted by SQL Server.

Further permission checks may be required to determine the account's database capabilities.

---

## 10. SQL Server Authentication with NetExec

SQL Server Authentication uses SQL logins rather than Windows identities.

NetExec supports this authentication method through the `--local-auth` option.

### 10.1 General Command Structure

```bash
nxc mssql <authorized_target> -u <sql_username> -p <sql_password> --local-auth
```

Example:

```bash
nxc mssql 192.0.2.10 -u sql_admin -p 'LabPassword123!' --local-auth
```

### 10.2 Understanding Local Authentication

The `--local-auth` option tells NetExec to use SQL Server-local authentication.

It does not mean that the connection must originate from the SQL Server computer.

The client can connect remotely while authenticating with a SQL Server login.

### 10.3 Authentication Comparison

```text
Windows Authentication
        |
        v
Windows Identity
        |
        v
SQL Server

SQL Server Authentication
        |
        v
SQL Login
        |
        v
SQL Server
```

The authentication method should match the target's configured authentication mode.

---

## 11. Common Errors and Troubleshooting

MSSQL connections can fail for several reasons.

| Error or Situation | Possible Explanation |
|---|---|
| Login failed | Invalid credentials or authentication configuration |
| Connection refused | SQL Server listener is unavailable |
| Connection timeout | Firewall or network issue |
| Port mismatch | Incorrect SQL Server port |
| Login not permitted | Account is not authorized to connect |
| Database access denied | Login lacks required database permissions |
| Server not found | Incorrect hostname or instance information |
| SQL Server Browser unavailable | Named instance discovery may fail |

### 11.1 Authentication Problems

Verify:

- Username
- Password
- Authentication method
- Domain
- SQL Server authentication mode

### 11.2 Connection Problems

Check whether the SQL Server service is listening on the expected TCP port.

The default instance commonly uses:

```text
1433/TCP
```

Named instances may use dynamic or custom ports.

### 11.3 Permission Problems

A login may successfully authenticate but lack access to a requested database.

Check server-level login permissions and database-level user mappings.

### 11.4 SQL Server Browser Problems

When connecting to named instances, SQL Server Browser may help clients discover the correct port.

If discovery is unavailable, an explicitly configured TCP port may be required.

---

## 12. Security Considerations

SQL Server contains sensitive application and business information.

Its security configuration should be reviewed carefully.

### 12.1 Authentication Security

Recommended practices:

- Prefer Windows Authentication when appropriate for the environment.
- Use strong SQL Server passwords.
- Disable unused SQL logins.
- Restrict access to administrative accounts.
- Monitor failed login attempts.

### 12.2 Permission Management

Follow the principle of least privilege.

Avoid unnecessary membership in:

- `sysadmin`
- `securityadmin`
- `db_owner`

Grant only the permissions required for each account's responsibilities.

### 12.3 Network Security

SQL Server should not be exposed to untrusted networks unnecessarily.

Recommended practices include:

- Restricting TCP access to authorized systems.
- Using appropriate firewall rules.
- Avoiding direct public exposure of database services.
- Using encrypted connections.
- Monitoring SQL Server network activity.

### 12.4 Sensitive Database Information

Database names, schema information, account details, and query results may contain sensitive information.

Store collected assessment data securely and include only relevant findings in reports.

---

## 13. Practical Exercises

Complete the following exercises in an authorized SQL Server lab.

### Exercise 1 — Identify MSSQL Ports

Identify the default TCP port for a SQL Server default instance.

Explain why named instances may use different ports.

### Exercise 2 — Inspect SQL Server Authentication

Determine whether the lab instance uses:

- Windows Authentication
- SQL Server Authentication
- Mixed Mode

Document the configured authentication mode.

### Exercise 3 — Test Windows Authentication

Run:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

Record the authentication result.

### Exercise 4 — Test SQL Server Authentication

Run:

```bash
nxc mssql <authorized_target> -u <sql_username> -p <sql_password> --local-auth
```

Compare the result with Windows Authentication.

### Exercise 5 — Inspect SQL Server Information

Using an authorized SQL query environment, execute:

```sql
SELECT @@SERVERNAME;
```

Then execute:

```sql
SELECT @@VERSION;
```

Record the returned information.

### Exercise 6 — List Databases

Execute:

```sql
SELECT name
FROM sys.databases;
```

Identify the system databases and any user databases.

### Exercise 7 — Inspect Current Identity

Execute:

```sql
SELECT SYSTEM_USER;
```

Compare the result with the credentials used for authentication.

### Exercise 8 — Inspect Permissions

In the lab environment, review the current login's server roles and database role memberships.

Explain the difference between server-level and database-level permissions.

---

## 14. Knowledge Check

**1. What is Microsoft SQL Server?**

A) A remote desktop protocol  
B) A relational database management system  
C) A file transfer protocol  
D) A network routing service  

**2. What is the default TCP port of a SQL Server default instance?**

A) 445  
B) 3389  
C) 1433  
D) 5985  

**3. Which UDP port is commonly used by SQL Server Browser?**

A) 1434  
B) 1433  
C) 53  
D) 389  

**4. Which SQL Server mode supports both Windows and SQL Server Authentication?**

A) Windows Authentication Mode  
B) Mixed Mode  
C) Local Mode  
D) Restricted Mode  

**5. Which NetExec option selects local SQL Server authentication?**

A) `-d`  
B) `-k`  
C) `--local-auth`  
D) `--shares`  

**6. What does the `sysadmin` server role provide?**

A) Read-only database access  
B) Full administrative control over the SQL Server instance  
C) Access to one database only  
D) Permission to view SQL logs only  

**7. What does `SELECT SYSTEM_USER` return?**

A) SQL Server version  
B) Current database name  
C) Current login identity  
D) Database table count  

**8. Does successful authentication automatically grant access to every database?**

A) Yes  
B) No  

---

## 15. Key Takeaways

In this lesson, you learned:

- What Microsoft SQL Server is.
- The main components of SQL Server architecture.
- How SQL Server communicates over the network.
- The default MSSQL TCP port and SQL Server Browser port.
- The difference between default and named instances.
- Windows Authentication and SQL Server Authentication.
- SQL Server databases and system databases.
- The difference between logins, users, and roles.
- Basic Transact-SQL queries.
- How NetExec selects the MSSQL protocol.
- How to authenticate with Windows and SQL Server credentials.
- Common MSSQL connection and authentication problems.

MSSQL is an important enterprise database technology. Understanding its authentication model, permissions, and network configuration is essential for database administration and authorized security assessments.

---

## 16. Next Lesson

In the next lesson, we will study **SSH Protocol**.

Topics will include:

- Introduction to Secure Shell
- SSH architecture
- SSH ports and connections
- Password authentication
- Public-key authentication
- SSH host keys
- SSH security
- NetExec SSH protocol basics

---

## 17. References

- [NetExec — MSSQL Protocol](https://www.netexec.wiki/mssql-protocol)
- [NetExec — MSSQL Authentication](https://www.netexec.wiki/mssql-protocol/authentication)
- [NetExec — MSSQL Command Execution](https://www.netexec.wiki/mssql-protocol/mssql-command)
- [NetExec — Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)
- [Microsoft Learn — Connect to the SQL Server Database Engine](https://learn.microsoft.com/en-us/sql/sql-server/connect-to-database-engine)
- [Microsoft Learn — SQL Server Network Configuration](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-network-configuration)
- [Microsoft Learn — Configure the Windows Firewall to Allow SQL Server Access](https://learn.microsoft.com/en-us/sql/sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access)
- [Microsoft Learn — SQL Server Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/security-center-for-sql-server-database-engine-and-azure-sql-database)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>