# 49. MSSQL Connection Lab

**Part:** Part 05 — Practical Labs  
**Module:** MSSQL Connection  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** Microsoft SQL Server (MSSQL)  
**Environment:** Authorized Windows and SQL Server Lab

---

## 1. Overview

Microsoft SQL Server (MSSQL) is a relational database management system developed by Microsoft.

It is widely used in enterprise environments to store, process, and manage application data.

SQL Server can operate as a standalone database server or as part of a larger Windows infrastructure.

NetExec supports MSSQL connectivity and authentication testing.

In this lesson, we will explore:

- SQL Server fundamentals.
- MSSQL network connectivity.
- Default SQL Server ports.
- Windows Authentication.
- SQL Server Authentication.
- NetExec MSSQL connection testing.
- Authentication result interpretation.
- Basic SQL Server security observations.
- Common connection problems.

**Authorization requirement:** Perform all practical exercises only against your own SQL Server lab or systems explicitly included in your assessment scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of Microsoft SQL Server.
2. Identify common MSSQL network ports.
3. Understand the Tabular Data Stream (TDS) protocol.
4. Distinguish Windows Authentication from SQL Server Authentication.
5. Verify MSSQL network connectivity.
6. Test authorized MSSQL credentials using NetExec.
7. Understand the `--local-auth` option.
8. Interpret successful and unsuccessful authentication results.
9. Understand the meaning of `(Pwn3d!)` in MSSQL output.
10. Identify basic SQL Server security configuration concerns.
11. Troubleshoot common MSSQL connection problems.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Database server | Microsoft SQL Server |
| SQL service | Running and network-accessible |
| Network | Isolated lab network |
| Credentials | Approved lab account |
| SQL Server configuration | TCP connectivity enabled |

### 3.2 Example Configuration

```text
SQL Server:
IP: 192.168.56.30
Hostname: SQL-SERVER01
Domain: LAB.LOCAL

SQL Server:
TCP Port: 1433

Domain Account:
Username: labuser
Password: <lab_password>

SQL Account:
Username: lab_sql_user
Password: <lab_password>
```

These are fictional lab values.

### 3.3 Placeholders

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized SQL Server address |
| `<lab_username>` | Approved username |
| `<lab_password>` | Approved password |
| `<lab_domain>` | Active Directory domain |
| `<mssql_port>` | SQL Server TCP port |

---

## 4. Understanding Microsoft SQL Server

### 4.1 What Is MSSQL?

Microsoft SQL Server is a relational database management system.

It stores data in databases, which contain objects such as:

- Tables.
- Views.
- Stored procedures.
- Functions.
- Indexes.
- Schemas.

Example database structure:

```text
SQL Server
    |
    +-- Database: CompanyDB
    |       |
    |       +-- Tables
    |       |      |
    |       |      +-- Employees
    |       |      +-- Departments
    |       |
    |       +-- Views
    |       |
    |       +-- Stored Procedures
    |
    +-- Database: InventoryDB
    |
    +-- Database: ReportingDB
```

SQL Server is frequently used by enterprise applications, internal systems, reporting platforms, and business applications.

### 4.2 What Is TDS?

TDS stands for Tabular Data Stream.

It is the application-level protocol used by SQL Server clients and servers to exchange database requests and responses.

A simplified communication flow:

```text
Assessment Machine
        |
        | TCP Connection
        |
        v
SQL Server
        |
        | TDS Communication
        |
        v
Authentication
        |
        v
Database Session
```

NetExec uses MSSQL protocol support to communicate with SQL Server.

### 4.3 MSSQL and NetExec

The NetExec protocol selector is:

```bash
nxc mssql
```

Display available options:

```bash
nxc mssql --help
```

Protocol options can differ between NetExec versions.

Always verify the installed version's help output before using an option.

---

## 5. MSSQL Network Ports

### 5.1 Default TCP Port

SQL Server commonly uses:

| Port | Purpose |
|---:|---|
| 1433/TCP | Default SQL Server Database Engine port |
| 1434/UDP | SQL Server Browser service discovery |
| 1434/TCP | Commonly associated with SQL Server DAC when configured |

The Database Engine may use a different port, particularly for named instances or custom configurations.

Do not assume every SQL Server instance listens on TCP 1433.

### 5.2 Default vs. Dynamic Ports

SQL Server instances can use:

- A fixed TCP port.
- A dynamically assigned TCP port.

Named instances commonly use dynamic ports unless configured otherwise.

The SQL Server Browser service can help clients discover instance connection information.

### 5.3 Important Consideration

A reachable TCP port does not prove:

- The service is SQL Server.
- The SQL Server instance accepts your credentials.
- The account has database access.
- The account has administrative privileges.

These are separate assessment checks.

---

## 6. Understanding MSSQL Authentication

SQL Server supports different authentication approaches.

The two important categories for this lesson are Windows Authentication and SQL Server Authentication.

### 6.1 Windows Authentication

Windows Authentication uses Windows security identities.

Depending on the environment, authentication can involve:

- Active Directory domain accounts.
- Local Windows accounts.
- NTLM.
- Kerberos.

Example identity:

```text
LAB\labuser
```

The SQL Server configuration and account permissions determine whether the Windows identity can connect.

### 6.2 SQL Server Authentication

SQL Server Authentication uses SQL Server-managed login credentials.

Example:

```text
Username: lab_sql_user
Password: <lab_password>
```

These logins are managed by SQL Server rather than being ordinary Active Directory user accounts.

### 6.3 Authentication Comparison

| Feature | Windows Authentication | SQL Server Authentication |
|---|---|---|
| Identity source | Windows security identity | SQL Server login |
| Active Directory integration | Supported | Not required |
| Local SQL login | Not applicable | Supported |
| Credential management | Windows environment | SQL Server |
| NetExec context | Default MSSQL mode | `--local-auth` |

**Important:** In NetExec MSSQL terminology, `--local-auth` selects local SQL authentication rather than Windows authentication. It should not be confused with the local Windows account option used by other protocols.

---

## 7. Practical Exercise 1 — Verify NetExec

Check the installed version:

```bash
nxc --version
```

Display MSSQL-specific options:

```bash
nxc mssql --help
```

Identify:

- Default port behavior.
- Port override option.
- Authentication-related options.
- Timeout-related options.

Record your installed version.

---

## 8. Practical Exercise 2 — Verify MSSQL Connectivity

Check the default SQL Server port:

```bash
nc -zv <authorized_target> 1433
```

If your lab uses a custom port:

```bash
nc -zv <authorized_target> <mssql_port>
```

### Expected Interpretation

A successful TCP connection indicates that the port is reachable.

A failed connection may indicate:

- SQL Server is stopped.
- TCP/IP is disabled.
- Firewall restrictions.
- Incorrect port configuration.
- Network routing problems.
- Incorrect target address.

### Record Your Findings

| Field | Result |
|---|---|
| Target IP | |
| Target hostname | |
| SQL Server port | |
| TCP connectivity | |
| SQL Server instance | |
| Network restrictions | |

---

## 9. Practical Exercise 3 — Test Windows Authentication

NetExec uses Windows Authentication by default for MSSQL.

Basic command:

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>'
```

For a domain account:

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Example:

```bash
nxc mssql 192.168.56.30 \
  -u labuser \
  -p '<lab_password>' \
  -d LAB.LOCAL
```

### Why Specify the Domain?

NetExec may obtain domain information through SMB when SMB is available.

When SMB is closed, specifying the domain with `-d` provides the required Windows authentication context.

A closed SMB port does not necessarily mean MSSQL is unavailable.

### Illustrative Output

```text
MSSQL  192.168.56.30  1433  SQL-SERVER01
[+] LAB\labuser:<redacted>
```

The exact output depends on the server configuration and NetExec version.

---

## 10. Practical Exercise 4 — Test SQL Server Authentication

To use SQL Server-managed login credentials, add `--local-auth`.

Command:

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Example:

```bash
nxc mssql 192.168.56.30 \
  -u lab_sql_user \
  -p '<lab_password>' \
  --local-auth
```

### Important Difference

Without `--local-auth`, NetExec uses its default Windows Authentication mode.

With `--local-auth`, NetExec selects SQL Server Authentication.

The same username can exist in different identity systems. A Windows account and SQL Server login with identical names are not necessarily the same identity.

### Illustrative Output

```text
MSSQL  192.168.56.30  1433  SQL-SERVER01
[+] lab_sql_user:<redacted>
```

---

## 11. Practical Exercise 5 — Specify a Custom Port

A SQL Server instance may not use TCP 1433.

NetExec supports specifying another port with `--port`.

Example:

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --port <mssql_port>
```

For an authorized lab using port 1434/TCP:

```bash
nxc mssql 192.168.56.30 \
  -u lab_sql_user \
  -p '<lab_password>' \
  --local-auth \
  --port 1434
```

This example assumes that the SQL Server Database Engine is explicitly configured to listen on TCP 1434.

Do not assume that UDP 1434 is interchangeable with TCP 1434.

---

## 12. Understanding MSSQL Connection Results

NetExec output can contain several useful indicators.

### 12.1 Successful Authentication

An illustrative result:

```text
MSSQL  192.168.56.30  1433  SQL-SERVER01
[+] LAB\labuser:<redacted>
```

This indicates that the authentication attempt succeeded.

### 12.2 Administrative Access Indicator

An illustrative result:

```text
MSSQL  192.168.56.30  1433  SQL-SERVER01
[+] LAB\labuser:<redacted> (Pwn3d!)
```

For MSSQL, NetExec checks whether the authenticated login is a member of the SQL Server `sysadmin` server role.

The `(Pwn3d!)` indicator therefore identifies SQL Server sysadmin privileges in this protocol context.

It does not automatically prove that the account is:

- A Windows Administrator.
- A Domain Administrator.
- A member of every administrative group.
- An administrator on other SQL Server instances.

### 12.3 Authentication vs. SQL Server Authorization

| Concept | Meaning |
|---|---|
| Authentication | Verifies the login identity |
| Server-level authorization | Determines SQL Server server-role permissions |
| Database-level authorization | Determines access within a database |
| Object-level authorization | Determines access to specific database objects |

A successful login does not mean unrestricted database access.

---

## 13. Understanding SQL Server Roles

SQL Server has server-level roles and database-level roles.

### 13.1 Server-Level Roles

Examples include:

| Role | General Purpose |
|---|---|
| `sysadmin` | Full SQL Server administrative privileges |
| `serveradmin` | Server-wide configuration tasks |
| `securityadmin` | Security and login management |
| `processadmin` | Process and session management |
| `setupadmin` | Linked server and related configuration tasks |
| `bulkadmin` | Bulk data loading operations |

The exact capabilities of a role should be evaluated in the context of the SQL Server version and configuration.

### 13.2 Database-Level Roles

Examples include:

| Role | General Purpose |
|---|---|
| `db_owner` | Broad permissions within a database |
| `db_datareader` | Read access to user tables and views |
| `db_datawriter` | Write access to user tables and views |
| `db_ddladmin` | Data definition language operations |

A database-level role is not equivalent to SQL Server's `sysadmin` server role.

---

## 14. Practical Exercise 6 — Inspect SQL Server Configuration

On the Windows SQL Server lab machine, an authorized administrator can inspect the SQL Server service.

PowerShell:

```powershell
Get-Service -Name 'MSSQLSERVER'
```

For a named instance, the service name may differ.

Inspect SQL Server TCP configuration using SQL Server Configuration Manager.

Check:

- Whether TCP/IP is enabled.
- Which TCP port is configured.
- Whether dynamic ports are enabled.
- Whether the instance is listening on the expected interface.

### SQL Server Authentication Mode

SQL Server supports:

- Windows Authentication mode.
- Mixed Mode (SQL Server and Windows Authentication).

Inspect the authentication mode through SQL Server Management Studio or the SQL Server server configuration.

Do not change production authentication settings without explicit approval.

---

## 15. Practical Exercise 7 — Understand Encryption Settings

SQL Server can negotiate encryption during connection establishment.

NetExec may report an `EncryptionReq` value in host information.

Illustrative output:

```text
MSSQL  192.168.56.30  1433  SQL-SERVER01
[*] Windows Server 2022
    (name:SQL-SERVER01)
    (domain:LAB.LOCAL)
    (EncryptionReq:True)
```

The value provides information about the SQL Server encryption configuration detected during connection setup.

Important distinctions:

- Encryption can be negotiated during the TDS connection process.
- Force Encryption requires encrypted transport for connections.
- Force Strict Encryption uses stricter TLS connection behavior.
- Certificate trust and hostname validation remain important security considerations.

A value of `EncryptionReq:True` should be interpreted in the context of the NetExec version and SQL Server's negotiated encryption behavior.

### Why Does Encryption Matter?

Database traffic can contain:

- Authentication exchanges.
- SQL queries.
- Query results.
- Business data.

Appropriate encryption helps protect this communication from network interception.

---

## 16. Common Errors and Troubleshooting

### 16.1 Connection Refused

Possible causes:

- SQL Server service is stopped.
- TCP/IP is disabled.
- Wrong port.
- No listener on the target interface.

Check the SQL Server service and TCP/IP configuration.

### 16.2 Connection Timeout

Possible causes:

- Firewall restrictions.
- Network routing problems.
- Target unavailable.
- Incorrect port.

Verify network reachability and the configured listener.

### 16.3 Login Failed

Possible causes:

- Incorrect credentials.
- Incorrect authentication mode.
- Login disabled.
- Login not authorized to connect.
- Incorrect domain context.

Confirm the account type and SQL Server authentication configuration.

### 16.4 Domain Authentication Problems

Possible causes:

- Incorrect domain.
- SMB unavailable and domain not explicitly specified.
- Windows authentication restrictions.
- Incorrect account context.

For the domain context, verify the use of `-d <lab_domain>`.

### 16.5 SQL Authentication Not Available

Possible causes:

- SQL Server is configured for Windows Authentication only.
- The SQL login does not exist.
- The login is disabled.
- The credentials are incorrect.

Check the server's authentication mode and the approved lab login.

---

## 17. Security Considerations

SQL Server can contain sensitive business and organizational data.

Important security practices include:

1. Restrict database network exposure.
2. Avoid exposing SQL Server directly to untrusted networks.
3. Use strong authentication.
4. Apply least-privilege database permissions.
5. Avoid unnecessary `sysadmin` assignments.
6. Enable appropriate transport encryption.
7. Protect database credentials.
8. Monitor failed and successful authentication events.
9. Review server-level and database-level roles.
10. Audit SQL Server configuration.
11. Avoid collecting unnecessary database contents during assessments.
12. Protect exported assessment results.

---

## 18. Practical Exercises

Complete the following exercises in your isolated SQL Server lab.

### Exercise 1 — Check Connectivity

```bash
nc -zv <authorized_target> 1433
```

Record the result.

### Exercise 2 — Inspect NetExec MSSQL Options

```bash
nxc mssql --help
```

Identify the custom port option.

### Exercise 3 — Test Windows Authentication

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain>
```

Record the result.

### Exercise 4 — Test SQL Server Authentication

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --local-auth
```

Record the result.

### Exercise 5 — Compare Authentication Methods

Explain:

- Which account belongs to Active Directory?
- Which account is managed by SQL Server?
- Which authentication mode accepted each account?
- Why are the two account types different?

### Exercise 6 — Inspect SQL Server Configuration

On the Windows target, record:

- SQL Server service status.
- TCP/IP status.
- Configured TCP port.
- Authentication mode.
- Encryption configuration.

### Exercise 7 — Prepare an MSSQL Assessment Report

Include:

- Target IP and hostname.
- SQL Server port.
- Connection result.
- Authentication method.
- Authentication result.
- SQL Server role observations.
- Encryption observations.
- Troubleshooting findings.
- Security recommendations.

Do not include plaintext passwords in the report.

---

## 19. Knowledge Check

**Question 1**

What is Microsoft SQL Server?

A. A remote desktop protocol.  
B. A relational database management system.  
C. A network routing protocol.  
D. A file compression tool.

**Question 2**

Which port is the default SQL Server TCP port?

A. 389  
B. 445  
C. 1433  
D. 5985

**Question 3**

What does TDS stand for?

A. Tabular Data Stream.  
B. Transport Directory Service.  
C. Trusted Database Session.  
D. Terminal Data System.

**Question 4**

Which NetExec command selects the MSSQL protocol?

A. `nxc ldap`  
B. `nxc mssql`  
C. `nxc winrm`  
D. `nxc smb`

**Question 5**

What does `--local-auth` select for NetExec MSSQL?

A. Windows Authentication.  
B. SQL Server Authentication.  
C. LDAP Authentication.  
D. Kerberos-only authentication.

**Question 6**

What does `(Pwn3d!)` indicate in the MSSQL context?

A. The target is offline.  
B. The account has SQL Server `sysadmin` privileges.  
C. The account is a Domain Administrator.  
D. The SQL Server port is closed.

**Question 7**

Which SQL Server role provides full server-level administrative privileges?

A. `db_datareader`  
B. `db_datawriter`  
C. `sysadmin`  
D. `public`

**Question 8**

Does successful MSSQL authentication automatically mean the account can access every database?

A. Yes.  
B. No.

---

## 20. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | SQL Server is a relational database management system. |
| 2 | C | TCP 1433 is the default SQL Server port. |
| 3 | A | TDS means Tabular Data Stream. |
| 4 | B | `nxc mssql` selects the MSSQL protocol. |
| 5 | B | `--local-auth` selects SQL Server Authentication. |
| 6 | B | NetExec checks SQL Server `sysadmin` membership. |
| 7 | C | `sysadmin` is the full server-level administrative role. |
| 8 | B | Database access depends on assigned permissions. |

---

## 21. Key Takeaways

1. Microsoft SQL Server is a relational database management system.
2. TDS is the communication protocol used by SQL Server clients and servers.
3. TCP 1433 is the default SQL Server port.
4. SQL Server instances can use custom or dynamic ports.
5. NetExec uses `nxc mssql` for MSSQL communication.
6. Windows Authentication is the default NetExec MSSQL authentication mode.
7. `--local-auth` selects SQL Server Authentication.
8. `-d` specifies the Windows domain context.
9. `--port` allows a custom MSSQL TCP port.
10. `(Pwn3d!)` indicates SQL Server `sysadmin` privileges in this protocol context.
11. Authentication and database authorization are different concepts.
12. SQL Server encryption and role configuration are important security considerations.

---

## 22. Next Lesson

**Lesson 50 — SSH Connection Lab**

In the next lesson, we will investigate Secure Shell (SSH) connections using NetExec.

Topics will include:

- SSH fundamentals.
- Default SSH port.
- Password authentication.
- Private-key authentication.
- NetExec SSH connectivity.
- Linux and Windows SSH environments.
- Authentication result interpretation.
- Common SSH connection problems.

---

## 23. References

1. NetExec Official Wiki — MSSQL Authentication  
   https://www.netexec.wiki/mssql-protocol/authentication

2. NetExec Official Wiki — MSSQL Protocol  
   https://www.netexec.wiki/mssql-protocol

3. NetExec Official Wiki — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

4. NetExec Official Wiki — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

5. NetExec GitHub — MSSQL Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py

6. Microsoft Learn — SQL Server Database Engine  
   https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-server-to-listen-on-a-specific-tcp-port

7. Microsoft Learn — SQL Server Authentication  
   https://learn.microsoft.com/en-us/sql/relational-databases/security/choose-an-authentication-mode

8. Microsoft Learn — SQL Server Encryption  
   https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-sql-server-encryption

---

**NetExec Master Academy**  
*Understand Database Access. Evaluate Permissions. Assess Responsibly.*