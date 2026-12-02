# 12. MSSQL Protocol

## 1. Overview

Microsoft SQL Server (MSSQL) is a relational database management system developed by Microsoft.

It is widely used in enterprise environments to store, organize, retrieve, and manage structured data.

SQL Server provides database services to applications, administrators, and other systems over local and network connections.

From a security assessment perspective, MSSQL is important because database services may contain sensitive business information, user records, application data, and authentication-related information.

NetExec includes an MSSQL implementation that allows security professionals to assess SQL Server connectivity, test authentication, enumerate database information, and perform authorized database operations.

This lesson covers SQL Server fundamentals, the Tabular Data Stream protocol, network ports, authentication methods, database permissions, and NetExec integration.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain what Microsoft SQL Server is.
- Understand the relationship between MSSQL and TDS.
- Identify common SQL Server network ports.
- Understand SQL Server instances.
- Explain SQL Server authentication methods.
- Distinguish Windows Authentication from SQL Authentication.
- Understand databases, schemas, logins, and users.
- Identify important SQL Server permissions.
- Understand SQL Server encryption and security configuration.
- Use NetExec to assess MSSQL services.
- Perform basic database enumeration in an authorized lab.

## 3. What Is Microsoft SQL Server?

Microsoft SQL Server is a relational database management system (RDBMS).

It stores data in structured tables and allows users and applications to interact with that data through SQL.

Common SQL Server use cases include:

- Enterprise applications.
- Financial systems.
- Inventory management.
- Customer relationship management.
- Reporting systems.
- Authentication and identity-related applications.
- Business intelligence platforms.

### 3.1 Relational Database Structure

A relational database organizes information into tables.

For example, an application may contain a database with the following tables:

```text
                  COMPANY_DB
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Users       Products      Orders
          |            |            |
          v            v            v
       User Data   Product Data  Order Data
```

Each table contains rows and columns.

Example:

**Users Table**

| UserID | Username | Department |
|---|---|---|
| 1 | alice | IT |
| 2 | bob | Finance |
| 3 | charlie | HR |

Applications use SQL queries to retrieve and manipulate this information.

## 4. SQL Server Architecture

SQL Server consists of several components that work together.

Important concepts include:

- Database Engine.
- SQL Server instances.
- Databases.
- Schemas.
- Logins.
- Database users.
- SQL Server Agent.
- System databases.

### 4.1 Database Engine

The Database Engine is the core SQL Server component.

It processes SQL statements, manages data storage, handles transactions, and enforces permissions.

Its responsibilities include:

- Query processing.
- Data storage.
- Transaction management.
- Authentication and authorization.
- Concurrency management.
- Database recovery.

### 4.2 SQL Server Instances

An SQL Server instance is an installation of the Database Engine with its own configuration and databases.

A Windows system can host multiple SQL Server instances.

Two common instance types are:

**Default Instance**

The default instance is normally accessed using the server name alone.

Example:

```text
SQLSERVER01
```

**Named Instance**

A named instance has an additional instance name.

Example:

```text
SQLSERVER01\SQLEXPRESS
```

Named instances may use dynamically assigned TCP ports.

The SQL Server Browser service can help clients discover the port associated with a named instance.

### 4.3 SQL Server System Databases

SQL Server creates several system databases.

| Database | Purpose |
|---|---|
| master | Stores instance-level configuration and metadata |
| model | Template used when creating new databases |
| msdb | Stores information used by SQL Server Agent and other features |
| tempdb | Stores temporary objects and intermediate data |

These databases are important when understanding SQL Server architecture.

## 5. TDS Protocol

SQL Server commonly uses the **Tabular Data Stream (TDS)** protocol for client-server communication.

TDS defines how SQL Server clients and servers exchange requests, responses, authentication information, and query results.

A simplified communication model:

```text
              SQL CLIENT
                  |
                  v
             SQL REQUEST
                  |
                  v
                 TDS
                  |
                  v
             NETWORK
                  |
                  v
             SQL SERVER
                  |
                  v
          QUERY PROCESSING
                  |
                  v
             TDS RESPONSE
                  |
                  v
              SQL CLIENT
```

### 5.1 What TDS Handles

TDS supports communication related to:

- Connection establishment.
- Authentication.
- SQL batch requests.
- Remote procedure calls.
- Query results.
- Error messages.
- Transaction-related communication.

TDS also supports negotiation of encryption behavior and authentication-related capabilities.

### 5.2 TDS and NetExec

NetExec uses SQL Server communication functionality to interact with MSSQL services.

Its implementation is located in:

```text
nxc/
└── protocols/
    └── mssql.py
```

The implementation handles protocol-specific operations such as:

- Establishing SQL Server connections.
- Authentication.
- Database enumeration.
- SQL query execution.
- MSSQL-specific module integration.

## 6. MSSQL Network Ports

SQL Server commonly uses TCP port `1433` for its default Database Engine instance.

However, the actual port depends on the instance configuration.

Important ports:

| Port | Protocol | Purpose |
|---|---|---|
| TCP 1433 | TDS over TCP | Default SQL Server Database Engine port |
| UDP 1434 | SQL Server Browser | Instance discovery and connection information |
| TCP 4022 | SQL Server Service Broker | Common example of a Service Broker endpoint port |

### 6.1 TCP 1433

TCP port 1433 is the standard default port for a default SQL Server instance.

Example:

```text
SQLSERVER01:1433
```

The port can be changed by an administrator.

### 6.2 UDP 1434

SQL Server Browser uses UDP port 1434 to provide information about SQL Server instances.

It helps clients discover the network endpoint associated with a named instance.

### 6.3 Dynamic Ports

Named instances commonly use dynamic ports.

The SQL Server service selects an available port when it starts.

As a result, the port may change between service restarts.

For predictable network access, administrators can configure a fixed port.

### 6.4 Identifying MSSQL Services

In an authorized lab:

```bash
nxc mssql <authorized_target>
```

This attempts to communicate with the SQL Server service.

A successful connection may reveal information such as:

- Service availability.
- SQL Server version information.
- Host information.
- Authentication-related details.

The information returned depends on the server configuration.

## 7. SQL Server Authentication

SQL Server supports different authentication methods.

The two main authentication approaches are:

1. Windows Authentication.
2. SQL Server Authentication.

These methods determine how a client proves its identity to SQL Server.

### 7.1 Windows Authentication

Windows Authentication uses Windows security identities.

Depending on the environment, authentication may involve:

- Kerberos.
- NTLM.
- Windows Security Support Provider Interface (SSPI).

In domain environments, Windows Authentication commonly integrates with Active Directory.

Advantages include:

- Centralized identity management.
- Integration with Windows security.
- Support for domain authentication.
- Reduced need to maintain separate SQL passwords.

### 7.2 SQL Server Authentication

SQL Server Authentication uses SQL Server-specific login credentials.

A SQL login is managed by SQL Server rather than relying directly on a Windows account.

Example:

```text
Username: sql_admin
Password: <lab_password>
```

SQL Server evaluates the supplied credentials against its configured login information.

### 7.3 Authentication Comparison

| Feature | Windows Authentication | SQL Server Authentication |
|---|---|---|
| Identity Source | Windows security identity | SQL Server login |
| Active Directory Integration | Supported | Not required |
| Kerberos | Supported | Not the SQL login mechanism |
| NTLM | Supported through Windows authentication mechanisms | Not the SQL login mechanism |
| Separate SQL Password | Not normally required | Required |
| Common Usage | Domain environments | Applications and standalone SQL access |

### 7.4 Mixed Mode Authentication

SQL Server can be configured to support both Windows Authentication and SQL Server Authentication.

This is commonly called **Mixed Mode Authentication**.

It allows both authentication approaches to be used.

The actual authentication methods available depend on the server configuration.

## 8. SQL Server Logins and Database Users

An important distinction in SQL Server is the difference between a login and a database user.

### 8.1 SQL Server Login

A login is a server-level security principal.

It allows an identity to authenticate to the SQL Server instance.

Examples:

- Windows domain account.
- Windows group.
- SQL Server login.

### 8.2 Database User

A database user is a database-level security principal.

It determines what an identity can access inside a particular database.

A login may be mapped to database users in one or more databases.

### 8.3 Login-to-User Relationship

```text
               SQL SERVER INSTANCE
                       |
                       v
                  SERVER LOGIN
                       |
             +---------+---------+
             |                   |
             v                   v
          DATABASE A          DATABASE B
             |                   |
             v                   v
         DATABASE USER       DATABASE USER
             |                   |
             v                   v
         OBJECT ACCESS       OBJECT ACCESS
```

Authentication occurs at the server level.

Database access is controlled through database users, roles, and permissions.

A valid login does not automatically provide access to every database.

## 9. SQL Server Permissions

SQL Server uses a permission system to control access to server and database resources.

Permissions determine which operations an identity can perform.

### 9.1 Server-Level Permissions

Server-level permissions apply to the SQL Server instance.

Examples include:

- CONNECT SQL.
- ALTER ANY LOGIN.
- VIEW SERVER STATE.
- CONTROL SERVER.

These permissions have different security implications.

### 9.2 Database-Level Permissions

Database-level permissions apply to a specific database.

Examples include:

- CONNECT.
- SELECT.
- INSERT.
- UPDATE.
- DELETE.
- ALTER.
- CONTROL.

### 9.3 Database Roles

Roles group permissions and simplify access management.

Common SQL Server roles include:

| Role | General Purpose |
|---|---|
| db_owner | Full control over a database |
| db_datareader | Read data from user tables and views |
| db_datawriter | Modify data in user tables |
| db_ddladmin | Execute supported data definition language operations |
| public | Default database role |

### 9.4 The sysadmin Role

The `sysadmin` fixed server role is particularly important.

Members of this role have unrestricted administrative access to the SQL Server instance.

A sysadmin can perform almost all server-level operations.

An account with database access should not automatically be considered a SQL Server administrator.

Always distinguish between:

- Successful authentication.
- Database access.
- Elevated database permissions.
- Server-level administrative privileges.

## 10. SQL Server Encryption

SQL Server supports encryption mechanisms to protect communication and stored data.

Two important concepts are:

- Encryption in transit.
- Encryption at rest.

### 10.1 Encryption in Transit

SQL Server can use TLS to protect network communication between clients and the Database Engine.

Depending on configuration, encryption may be required or negotiated.

Important configuration concepts include:

- Force Encryption.
- Server certificates.
- TLS configuration.
- Client certificate validation.

### 10.2 Encryption at Rest

SQL Server supports Transparent Data Encryption (TDE).

TDE protects database files and transaction log files by encrypting them at rest.

It does not replace transport encryption.

### 10.3 TDE vs. TLS

| Feature | TLS | TDE |
|---|---|---|
| Protection | Data in transit | Database files at rest |
| Main Purpose | Network confidentiality | Storage confidentiality |
| Scope | Client-server communication | Database storage |
| Replaces the Other | No | No |

### 10.4 SQL Server Security Configuration

Administrators should review:

- Network encryption.
- Certificate configuration.
- Authentication mode.
- Login permissions.
- Database permissions.
- Public network exposure.
- SQL Server service accounts.

## 11. How NetExec Interacts with MSSQL

NetExec provides an MSSQL-specific implementation.

The command structure is:

```bash
nxc mssql <authorized_target> [options]
```

The MSSQL protocol implementation supports several assessment activities.

These include:

- SQL Server connectivity testing.
- Authentication testing.
- Database enumeration.
- SQL query execution.
- MSSQL-specific module operations.

### 11.1 View MSSQL Options

```bash
nxc mssql --help
```

This displays the available MSSQL-specific options.

### 11.2 Basic MSSQL Connection

```bash
nxc mssql <authorized_target>
```

This attempts to communicate with the SQL Server service.

### 11.3 Windows Authentication

NetExec uses Windows authentication by default for MSSQL.

Example:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

This attempts to authenticate using the supplied Windows identity.

In some environments, NetExec can obtain domain context through other accessible services.

Providing the domain explicitly is useful when that context is not available.

### 11.4 Local SQL Authentication

To use SQL Server-specific credentials, specify:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth
```

The `--local-auth` option selects local SQL Server authentication.

This is different from Windows domain authentication.

### 11.5 Specify a Port

For a SQL Server instance using a non-default port:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth --port 1433
```

Replace the example port with the actual configured port.

### 11.6 Execute a SQL Query

NetExec supports SQL query execution through the `-q` option.

Example:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth -q "SELECT @@VERSION;"
```

This requests the SQL Server version information.

Another example:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth -q "SELECT name FROM sys.databases;"
```

This retrieves database names visible to the authenticated account.

### 11.7 Enumerate Databases

A database enumeration query:

```sql
SELECT name
FROM sys.databases;
```

The result depends on the permissions of the current SQL Server login.

Some database metadata may not be visible to low-privileged accounts.

### 11.8 Review Current Login

```sql
SELECT SYSTEM_USER;
```

This returns the current login identity.

To inspect the current database user:

```sql
SELECT USER_NAME();
```

These queries help distinguish the server login from the database-level user context.

## 12. MSSQL Enumeration Workflow

A structured MSSQL assessment can follow this sequence:

```text
               TARGET SYSTEM
                     |
                     v
             IDENTIFY MSSQL PORT
                     |
                     v
             CONNECT TO SQL SERVER
                     |
                     v
             IDENTIFY SQL INSTANCE
                     |
                     v
             TEST AUTHENTICATION
                     |
                     v
             REVIEW LOGIN IDENTITY
                     |
                     v
             ENUMERATE DATABASES
                     |
                     v
             REVIEW PERMISSIONS
                     |
                     v
             EXECUTE AUTHORIZED QUERY
                     |
                     v
             DOCUMENT RESULTS
```

Each stage provides different information.

| Stage | Objective |
|---|---|
| Service Identification | Determine whether MSSQL is available |
| Connection | Establish communication |
| Instance Identification | Identify the SQL Server instance |
| Authentication | Verify supplied credentials |
| Login Review | Identify the authenticated principal |
| Database Enumeration | Identify visible databases |
| Permission Review | Understand the account's capabilities |
| Query Validation | Confirm authorized SQL operations |
| Reporting | Document findings |

## 13. MSSQL Security Considerations

SQL Server often stores sensitive organizational information.

Misconfiguration can expose databases and business-critical data.

### 13.1 Weak SQL Credentials

Weak SQL passwords can increase the risk of unauthorized database access.

Recommendations:

- Enforce strong password policies.
- Disable unnecessary SQL logins.
- Use centralized identity management where appropriate.
- Monitor authentication failures.

### 13.2 Excessive Permissions

An account may have more privileges than required.

Recommendations:

- Apply least privilege.
- Review server roles.
- Review database roles.
- Audit sensitive permissions.
- Avoid granting sysadmin unnecessarily.

### 13.3 Exposed SQL Server Ports

Exposing SQL Server directly to untrusted networks increases attack surface.

Recommendations:

- Restrict TCP access to trusted application and administration systems.
- Apply firewall rules.
- Avoid unnecessary public exposure.
- Monitor connection attempts.

### 13.4 Unencrypted Communication

SQL Server connections should use appropriate encryption.

Recommendations:

- Configure TLS.
- Use trusted certificates.
- Evaluate Force Encryption.
- Validate certificate identity.

### 13.5 Excessive Service Account Privileges

SQL Server services run under Windows service identities.

Excessive privileges assigned to those identities can increase the impact of a compromise.

Recommendations:

- Use dedicated service accounts.
- Apply least privilege.
- Avoid unnecessary local administrator membership.
- Review service account permissions.

### 13.6 Dangerous Extended Procedures

SQL Server includes extended procedures and features that can interact with the underlying operating system.

One example is `xp_cmdshell`.

It can execute operating-system commands from SQL Server when enabled and appropriately authorized.

It should remain disabled unless a documented business requirement justifies its use.

## 14. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify an MSSQL Service

Run:

```bash
nxc mssql <authorized_target>
```

Record:

1. Whether the service is reachable.
2. Which port is responding.
3. Available SQL Server version information.
4. Any returned instance information.

### Exercise 2 — Test Windows Authentication

Run:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> -d <lab_domain>
```

Record:

- Whether authentication succeeds.
- The account identity.
- Any returned server information.
- Whether additional permissions are indicated.

### Exercise 3 — Test SQL Authentication

Run:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth
```

Compare the results with Windows Authentication.

Explain why the two methods use different identity sources.

### Exercise 4 — Enumerate Databases

Run:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth -q "SELECT name FROM sys.databases;"
```

Record:

- Database names.
- Which databases are visible.
- Any permission-related limitations.

### Exercise 5 — Identify the Current Login

Run:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth -q "SELECT SYSTEM_USER;"
```

Then:

```bash
nxc mssql <authorized_target> -u <lab_username> -p <lab_password> --local-auth -q "SELECT USER_NAME();"
```

Compare the results.

Explain the difference between the SQL Server login and the database user.

### Exercise 6 — Review Database Permissions

In your lab SQL Server, inspect the permissions assigned to your test account.

Review:

- Server roles.
- Database roles.
- Database permissions.
- Whether the account belongs to sysadmin.

Document the principle of least privilege using your results.

### Exercise 7 — Prepare an MSSQL Assessment Report

Create a short report containing:

- SQL Server service information.
- Network port.
- Authentication method.
- Login identity.
- Visible databases.
- Permission information.
- Encryption configuration.
- Security recommendations.

## 15. Knowledge Check

### Question 1

What does MSSQL refer to?

A. Microsoft SQL Server  
B. Microsoft System Security Layer  
C. Managed Server Query Language  
D. Multi-System Service Layer  

### Question 2

Which protocol is commonly used for SQL Server client-server communication?

A. SMB  
B. TDS  
C. LDAP  
D. FTP  

### Question 3

What is the default TCP port for a default SQL Server instance?

A. 1433  
B. 445  
C. 5985  
D. 3389  

### Question 4

What is the purpose of UDP port 1434?

A. LDAP authentication  
B. SQL Server Browser and instance discovery  
C. SMB file sharing  
D. Remote PowerShell  

### Question 5

What is Mixed Mode Authentication?

A. Only Windows Authentication  
B. Only SQL Server Authentication  
C. Both Windows and SQL Server Authentication  
D. Anonymous database access  

### Question 6

What is the difference between a login and a database user?

A. They are always identical.  
B. A login is server-level, while a database user is database-level.  
C. A database user controls network ports.  
D. A login is only used for backups.  

### Question 7

Which SQL Server role provides unrestricted instance-level administrative privileges?

A. public  
B. db_datareader  
C. sysadmin  
D. db_datawriter  

### Question 8

What does TDE primarily protect?

A. Data in network transit  
B. Database files at rest  
C. User passwords in PowerShell  
D. Firewall rules  

### Question 9

Which NetExec option selects local SQL Server authentication?

A. `--local-auth`  
B. `--shares`  
C. `--users`  
D. `--groups`  

### Question 10

Which NetExec option is used to execute a SQL query?

A. `-x`  
B. `-q`  
C. `-M`  
D. `-H`  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | C |
| 6 | B |
| 7 | C |
| 8 | B |
| 9 | A |
| 10 | B |

## 16. Key Takeaways

- Microsoft SQL Server is a relational database management system.
- SQL Server commonly uses TDS for client-server communication.
- TCP port 1433 is the default port for a default instance.
- UDP port 1434 is associated with SQL Server Browser.
- Named instances may use dynamic ports.
- SQL Server supports Windows Authentication and SQL Server Authentication.
- Mixed Mode allows both authentication methods.
- A login is a server-level security principal.
- A database user is a database-level security principal.
- SQL Server roles and permissions determine what an authenticated identity can do.
- TLS protects network communication.
- TDE protects database files at rest.
- NetExec supports MSSQL connectivity, authentication testing, enumeration, and SQL queries.
- A successful authentication does not automatically mean that the account has administrative privileges.

## 17. Next Lesson

**Lesson 13 — SSH Protocol**

In the next lesson, we will examine Secure Shell (SSH).

Topics will include:

- SSH fundamentals.
- Client-server architecture.
- SSH network ports.
- SSH key authentication.
- Password authentication.
- Host key verification.
- SSH sessions.
- NetExec's SSH implementation.

## 18. References

1. NetExec Official Documentation — MSSQL Protocol  
   https://www.netexec.wiki/mssql-protocol

2. NetExec Official Documentation — MSSQL Authentication  
   https://www.netexec.wiki/mssql-protocol/authentication

3. NetExec Official Documentation — MSSQL Enumeration  
   https://www.netexec.wiki/mssql-protocol/enumeration

4. NetExec Official Documentation — MSSQL Command Execution  
   https://www.netexec.wiki/mssql-protocol/mssql-command

5. NetExec Official GitHub Repository — MSSQL Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py

6. Microsoft Learn — Server Network Configuration  
   https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-network-configuration

7. Microsoft Learn — Connect to the SQL Server Database Engine  
   https://learn.microsoft.com/en-us/sql/sql-server/connect-to-database-engine

8. Microsoft Learn — Configure the Windows Firewall to Allow SQL Server Access  
   https://learn.microsoft.com/en-us/sql/sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access

9. Microsoft Learn — SQL Server Authentication  
   https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/choose-an-authentication-mode

10. Microsoft Learn — SQL Server Encryption  
    https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/sql-server-encryption

11. Microsoft Open Specifications — Tabular Data Stream Protocol  
    https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-tds/

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>