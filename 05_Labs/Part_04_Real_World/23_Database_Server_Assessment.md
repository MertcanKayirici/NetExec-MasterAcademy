# Lab 23 — Database Server Assessment

## 1. Lab Overview

Database servers are critical components of modern infrastructure. They store application data, user information, business records, and operational metadata.

Microsoft SQL Server (MSSQL) is commonly deployed in Windows environments and may be integrated with Active Directory authentication.

NetExec provides an MSSQL protocol implementation that can identify SQL Server instances, validate authentication, inspect database information, and evaluate certain privilege indicators.

In this lab, you will assess authorized MSSQL servers using NetExec.

The focus is on:

- Service discovery.
- Authentication validation.
- SQL Server identification.
- Database enumeration.
- Login and privilege awareness.
- Encryption configuration.
- Evidence collection.
- Security recommendations.

**Scope restriction:** This lab is limited to authorized, non-destructive assessment. Do not modify databases, execute operating-system commands, extract sensitive records, or alter server configuration.

### Learning Objectives

By completing this lab, you will be able to:

- Identify MSSQL services.
- Verify SQL Server connectivity.
- Distinguish Windows and local SQL authentication.
- Validate authorized credentials.
- Identify SQL Server version and host information.
- Enumerate accessible databases.
- Inspect database tables where authorized.
- Understand the SQL Server `sysadmin` role.
- Review encryption-related observations.
- Document database server exposure and access boundaries.

---

## 2. MSSQL Fundamentals

### 2.1 What Is Microsoft SQL Server?

Microsoft SQL Server is a relational database management system developed by Microsoft.

It is used to:

- Store structured data.
- Execute SQL queries.
- Manage database users and permissions.
- Support enterprise applications.
- Provide transaction processing.
- Integrate with Windows authentication.

### 2.2 Important MSSQL Components

| Component | Description |
|---|---|
| SQL Server Instance | Running SQL Server database engine |
| Database | Logical container for database objects |
| Table | Stores structured records |
| View | Virtual representation of query results |
| Login | Server-level authentication identity |
| Database User | Identity within a specific database |
| Server Role | Defines server-level permissions |
| Database Role | Defines database-level permissions |
| SQL Authentication | Authentication using SQL Server credentials |
| Windows Authentication | Authentication using Windows identities |
| TDS | Tabular Data Stream protocol used by SQL Server |

### 2.3 Common MSSQL Ports

| Port | Purpose |
|---|---|
| 1433/TCP | Default SQL Server instance port |
| 1434/UDP | SQL Server Browser service discovery |
| Custom TCP port | Configurable SQL Server instance port |

Not every SQL Server instance listens on TCP port 1433.

Named instances may use dynamically assigned ports or administrator-configured static ports.

---

## 3. Prepare the Assessment Environment

### 3.1 Define Lab Variables

```bash
export MSSQL_TARGET="<authorized_target>"
export MSSQL_USER="<lab_username>"
export MSSQL_PASS="<lab_password>"
export DOMAIN="<lab_domain>"
```

For a custom port:

```bash
export MSSQL_PORT="1433"
```

Use only credentials explicitly supplied for the lab.

### 3.2 Verify NetExec

```bash
nxc --version
nxc --help
```

Inspect MSSQL-specific options:

```bash
nxc mssql --help
```

The MSSQL protocol has options that differ from SMB, LDAP, and SSH.

Do not assume that an option available in another protocol also exists in MSSQL.

Reference: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

### 3.3 Create an Assessment Workspace

```bash
mkdir -p mssql-assessment/{discovery,authentication,databases,privileges,encryption,evidence,reports}
```

Suggested structure:

```text
mssql-assessment/
├── discovery/
│   └── server-inventory.txt
├── authentication/
│   └── authentication-results.txt
├── databases/
│   ├── database-inventory.txt
│   └── table-inventory.txt
├── privileges/
│   └── privilege-observations.txt
├── encryption/
│   └── encryption-review.txt
├── evidence/
│   └── evidence-index.md
└── reports/
    └── final-report.md
```

---

## 4. Identify MSSQL Services

Start by determining whether the authorized target exposes an MSSQL service.

### 4.1 Check Network Connectivity

```bash
ping -c 3 "$MSSQL_TARGET"
```

A failed ping does not necessarily mean that the database server is unavailable.

### 4.2 Check the Default MSSQL Port

```bash
nc -zv "$MSSQL_TARGET" 1433
```

Possible results:

| Result | Meaning |
|---|---|
| Connection succeeded | TCP connection established |
| Connection refused | Target responded but the port is not accepting connections |
| Connection timed out | Connection did not complete |
| Network unreachable | Routing or network connectivity issue |

### 4.3 Identify the MSSQL Service with NetExec

```bash
nxc mssql "$MSSQL_TARGET"
```

NetExec can retrieve information about the SQL Server service.

Depending on the server response, the output may contain:

- Hostname
- Windows operating system information
- Domain name
- SQL Server version
- Encryption requirement information

Example:

```text
MSSQL  192.0.2.20  1433  SQLSERVER01
[*] Windows Server 2022
(name:SQLSERVER01)
(domain:example.local)
(EncryptionReq:True)
```

The example is illustrative.

### 4.4 Record Service Information

| Field | Observation |
|---|---|
| Target IP | `<authorized_target>` |
| Port | `<port>` |
| Hostname | `<authorized_hostname>` |
| Operating system | `<observed_os>` |
| Domain | `<lab_domain>` |
| SQL Server version | `<observed_version>` |
| Encryption requirement | `<observed_value>` |

### 4.5 Check a Custom Port

```bash
nxc mssql "$MSSQL_TARGET" --port "$MSSQL_PORT"
```

The equivalent TCP connectivity check:

```bash
nc -zv "$MSSQL_TARGET" "$MSSQL_PORT"
```

Use the port configured in the lab rather than assuming the default.

---

## 5. Understand MSSQL Authentication

NetExec supports two principal authentication contexts for MSSQL:

1. Windows authentication.
2. Local SQL authentication.

These authentication methods should not be confused.

### 5.1 Windows Authentication

Windows authentication uses a Windows identity.

Example:

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

When the SMB port is unavailable or the domain context must be specified explicitly:

```bash
nxc mssql "$MSSQL_TARGET" \
  -d "$DOMAIN" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

The exact authentication context depends on the target environment.

### 5.2 Local SQL Authentication

Local authentication uses a SQL Server login rather than a Windows domain identity.

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --local-auth
```

### 5.3 Authentication Comparison

| Authentication | Identity source | NetExec option |
|---|---|---|
| Windows authentication | Windows or Active Directory identity | Default behavior |
| Local SQL authentication | SQL Server login | `--local-auth` |

A Windows account and a SQL login may have different permissions, even when their usernames appear similar.

### 5.4 Validate Authorized Credentials

Run only the authentication test for the credentials supplied by the lab administrator.

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

For a SQL login:

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --local-auth
```

### 5.5 Interpret Authentication Results

| Result | Meaning |
|---|---|
| `[+]` | Authentication succeeded |
| `[-]` | Authentication failed |
| Login failed | SQL Server rejected the authentication attempt |
| Timeout | Connection or response did not complete |
| `Pwn3d!` | NetExec identified SQL Server `sysadmin` privileges |

**Important:** Successful authentication does not automatically mean the account has administrative database privileges.

NetExec's MSSQL implementation checks whether the authenticated account is a member of the `sysadmin` server role.

Reference: https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py

---

## 6. Enumerate SQL Server Information

After validating access, record the information available about the database server.

### 6.1 Identify the SQL Server Instance

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

Review the output for:

- Hostname.
- Operating system.
- Domain.
- SQL Server version.
- Port.
- Encryption requirement.

### 6.2 Understand SQL Server Versions

SQL Server version information helps identify the software generation.

Record the exact version information returned by NetExec.

Do not assume that a version number alone proves the server is vulnerable.

A proper vulnerability assessment must also consider:

- Installed cumulative updates.
- Security patches.
- Edition.
- Configuration.
- Exposed features.
- Network accessibility.

### 6.3 Server Inventory Template

| Property | Value |
|---|---|
| Hostname | `<authorized_hostname>` |
| IP address | `<authorized_target>` |
| SQL port | `<port>` |
| SQL Server version | `<version>` |
| Domain | `<lab_domain>` |
| Authentication tested | Windows / Local |
| Encryption requirement | True / False / Unknown |
| Assessment date | `<date>` |

---

## 7. Enumerate Databases

Database enumeration helps establish which databases are visible to the authenticated account.

### 7.1 List Available Databases

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --database
```

This operation requests the database inventory.

The output may include:

- Database name.
- Database owner.
- Number of databases returned.

Actual results depend on the account's permissions and SQL Server configuration.

### 7.2 Understand Common System Databases

| Database | Purpose |
|---|---|
| master | Server-level metadata and configuration |
| model | Template used when creating databases |
| msdb | SQL Server Agent and related information |
| tempdb | Temporary objects and operations |

These are standard SQL Server system databases.

Their presence is expected and should not automatically be reported as a security finding.

### 7.3 Document Database Inventory

| Database | Owner | Type | Notes |
|---|---|---|---|
| master | `<owner>` | System | Expected system database |
| msdb | `<owner>` | System | Expected system database |
| `<database_name>` | `<owner>` | User | Lab observation |

Do not access or export sensitive business records unless the engagement explicitly permits it.

---

## 8. Enumerate Database Tables

NetExec can enumerate tables in a specified database.

### 8.1 List Tables in a Database

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --database "<database_name>"
```

When a database name is supplied, NetExec attempts to enumerate its user tables.

### 8.2 Understand the Difference

| Command | Behavior |
|---|---|
| `--database` | Lists accessible databases |
| `--database <name>` | Lists user tables in the specified database |

### 8.3 Record Table Information

| Database | Table | Modification Date | Notes |
|---|---|---|---|
| `<database_name>` | `<table_name>` | `<date>` | Metadata only |

Table names may reveal application structure, but they do not automatically establish that the underlying data is accessible.

### 8.4 Permission Limitations

If table enumeration fails, possible causes include:

- Insufficient database permissions.
- Database does not exist.
- Database metadata is not visible.
- Query restrictions.
- SQL Server configuration.

A failed enumeration should be documented as an access limitation, not automatically as a vulnerability.

---

## 9. Review SQL Server Privileges

Database privileges determine what an authenticated account can do.

### 9.1 Understand Server Roles

| Server role | General purpose |
|---|---|
| sysadmin | Full control over the SQL Server instance |
| serveradmin | Server-wide configuration management |
| securityadmin | Security-related server administration |
| processadmin | Process management |
| setupadmin | Linked server and startup procedure management |
| bulkadmin | Bulk data loading permissions |
| diskadmin | Disk file management |
| dbcreator | Database creation and management |

The `sysadmin` role is particularly important because it grants extensive control over the SQL Server instance.

### 9.2 Interpret NetExec's Administrative Indicator

Example:

```text
[+] DOMAIN\user:******** (Pwn3d!)
```

In the MSSQL protocol, this indicator is associated with successful identification of `sysadmin` membership.

Without the indicator, do not assume that the account lacks all elevated privileges. It may have other powerful permissions that require separate review.

### 9.3 Understand Server-Level and Database-Level Permissions

| Permission scope | Example |
|---|---|
| Server-level | `sysadmin` |
| Database-level | `db_owner` |
| Object-level | SELECT on a specific table |

An account may have substantial access to one database without having administrative access to the entire SQL Server instance.

### 9.4 Privilege Assessment Record

| Account | Authentication | Server role observation | Database scope |
|---|---|---|---|
| `<lab_username>` | Success | Not identified | To be reviewed |
| `<lab_username>` | Success | `sysadmin` identified | Instance-level administrative access |

The examples are illustrative.

---

## 10. Review Encryption Configuration

SQL Server supports encryption for connections between clients and the database engine.

NetExec can report whether SQL Server requires encryption.

### 10.1 Understand EncryptionReq

Example:

```text
(EncryptionReq:True)
```

or:

```text
(EncryptionReq:False)
```

Interpretation:

| Value | Meaning |
|---|---|
| True | Server requires encryption |
| False | Server does not require encryption |

The exact interpretation should be checked against the SQL Server configuration and connection behavior.

### 10.2 Why Encryption Matters

Database traffic may contain:

- Authentication exchanges.
- SQL queries.
- Query results.
- Application data.

Without appropriate transport protection, network traffic may be exposed to interception under certain network conditions.

### 10.3 Encryption Configuration Concepts

SQL Server configuration includes:

| Setting | Purpose |
|---|---|
| Force Encryption | Requires encrypted client connections |
| Force Strict Encryption | Enforces strict TLS behavior in supported configurations |
| TLS certificate | Provides server identity and encryption material |

NetExec documentation describes the `EncryptionReq` output as an indicator of the server's encryption requirement.

Reference: https://www.netexec.wiki/mssql-protocol/enumeration/enumerating-encryption-settings

### 10.4 Assessment Recommendations

- Require encrypted database connections where appropriate.
- Use valid and trusted TLS certificates.
- Review client connection requirements.
- Monitor outdated TLS configurations.
- Avoid assuming that a single output field represents the complete TLS security posture.

---

## 11. Authentication and Access Boundaries

A database server may accept multiple types of identities.

Examples:

- Domain users.
- Domain service accounts.
- SQL logins.
- Application-specific database users.

### 11.1 Access Matrix

| Account | Authentication | Server access | Database visibility | Admin indicator |
|---|---|---|---|---|
| `<domain_user>` | Windows | Success | Limited | Not identified |
| `<sql_login>` | Local | Success | Multiple databases | Not identified |
| `<admin_account>` | Local | Success | Multiple databases | `sysadmin` identified |

The table is illustrative.

### 11.2 Questions to Ask

- Which authentication mechanism is accepted?
- Are domain credentials accepted?
- Are local SQL logins used?
- Which databases are visible?
- Does the account have server-level administrative privileges?
- Are permissions broader than the account's business purpose requires?
- Are connections encrypted?

### 11.3 Least Privilege

A database account should have only the permissions required for its application or operational function.

For example:

- A reporting account may require read-only access.
- An application account may require access to selected tables.
- A database administrator may require broader management permissions.

Avoid granting `sysadmin` to application accounts unless there is a documented and justified requirement.

---

## 12. Safe Multi-Host MSSQL Assessment

NetExec supports target lists for authorized assessments.

### 12.1 Create a Target List

```text
<authorized_target_01>
<authorized_target_02>
<authorized_target_03>
```

Save it as:

```text
mssql-targets.txt
```

### 12.2 Identify MSSQL Services

```bash
nxc mssql mssql-targets.txt
```

### 12.3 Validate an Authorized Credential

```bash
nxc mssql mssql-targets.txt \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

For an approved SQL login:

```bash
nxc mssql mssql-targets.txt \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --local-auth
```

### 12.4 Limit Assessment Impact

For a small lab, control concurrency:

```bash
nxc mssql mssql-targets.txt \
  -t 3 \
  --timeout 10
```

Use conservative values appropriate to the lab.

Do not test credential lists or perform password spraying unless explicitly authorized under a separate assessment scope.

### 12.5 Multi-Host Inventory

| Target | Port | SQL Version | Encryption | Authentication |
|---|---|---|---|---|
| `<authorized_target_01>` | 1433 | `<version>` | True | Success |
| `<authorized_target_02>` | 1433 | `<version>` | False | Not tested |
| `<authorized_target_03>` | Custom | `<version>` | Unknown | Failure |

Use only actual observations in the final report.

---

## 13. Troubleshooting

### 13.1 MSSQL Connection Failed

Check:

```bash
nc -zv "$MSSQL_TARGET" 1433
```

Possible causes:

- SQL Server service unavailable.
- Firewall restrictions.
- Incorrect port.
- Incorrect target address.
- Network segmentation.

### 13.2 Authentication Failed

Possible causes:

- Incorrect credentials.
- Incorrect authentication context.
- Windows authentication not accepted.
- SQL login disabled.
- Account disabled.
- Account restrictions.

For a supplied SQL login, confirm whether local authentication is required:

```bash
nxc mssql "$MSSQL_TARGET" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS" \
  --local-auth
```

Do not repeatedly test passwords against production accounts.

### 13.3 Domain Authentication Fails

When the SMB port is closed or the domain context is not inferred correctly, explicitly specify the domain:

```bash
nxc mssql "$MSSQL_TARGET" \
  -d "$DOMAIN" \
  -u "$MSSQL_USER" \
  -p "$MSSQL_PASS"
```

This is an authentication-context adjustment, not a password-guessing technique.

### 13.4 Database Enumeration Fails

Possible causes:

- Insufficient permissions.
- Database metadata visibility restrictions.
- Invalid database name.
- SQL query error.

Check whether basic authentication succeeds before investigating database-level permissions.

### 13.5 Encryption or TLS Issues

Possible causes:

- Server encryption requirements.
- Client TLS compatibility.
- Certificate trust problems.
- Server-side configuration.

Record the observed error and consult the SQL Server administrator.

### 13.6 NetExec Option Not Recognized

Check:

```bash
nxc mssql --help
```

Record the installed version:

```bash
nxc --version
```

Do not assume an option exists simply because it appears in an older cheat sheet.

---

## 14. Practical Exercises

### Exercise 1 — MSSQL Service Discovery

**Task:**

Identify an authorized SQL Server.

```bash
nxc mssql <authorized_target>
```

Record:

- IP address.
- Port.
- Hostname.
- SQL Server version.
- Domain.
- Encryption requirement.

**Expected result:** MSSQL service identification record.

### Exercise 2 — Authentication Context

**Task:**

Validate the Windows credentials supplied by the lab administrator.

```bash
nxc mssql <authorized_target> \
  -d <lab_domain> \
  -u <lab_username> \
  -p '<lab_password>'
```

Then explain the purpose of `--local-auth`.

**Expected result:** A clear distinction between Windows and local SQL authentication.

### Exercise 3 — Database Enumeration

**Task:**

List databases visible to the authorized account.

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --database
```

**Expected result:** Database inventory.

### Exercise 4 — Table Enumeration

**Task:**

Select a non-sensitive lab database and enumerate its tables.

```bash
nxc mssql <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --database "<database_name>"
```

**Expected result:** Table metadata inventory.

### Exercise 5 — Privilege Interpretation

**Task:**

Review the authentication output.

Answer:

- Was authentication successful?
- Was `sysadmin` identified?
- Does the account have any observed database visibility?
- What information is still unknown?

**Expected result:** A privilege assessment record.

### Exercise 6 — Encryption Review

**Task:**

Inspect the `EncryptionReq` value returned by NetExec.

Document:

- Observed value.
- Meaning.
- Potential security implications.
- Recommended verification steps.

**Expected result:** Encryption configuration observation.

### Exercise 7 — Multi-Host Assessment

**Task:**

Create an authorized target list and identify MSSQL services.

```bash
nxc mssql mssql-targets.txt
```

**Expected result:** A multi-host database service inventory.

---

## 15. Assessment Report Template

```markdown
# Database Server Assessment Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Authorized Scope:
- NetExec Version:

## 2. Server Inventory

| Target | Port | Hostname | SQL Version | Domain |
|---|---|---|---|---|

## 3. Authentication Assessment

| Account | Authentication Type | Result | Notes |
|---|---|---|---|

## 4. Database Inventory

| Database | Owner | Visibility |
|---|---|---|

## 5. Table Inventory

| Database | Table | Metadata |
|---|---|---|

## 6. Privilege Assessment

- Authenticated Accounts:
- sysadmin Indicator:
- Other Observed Permissions:
- Database-Level Access:

## 7. Encryption Review

- EncryptionReq:
- TLS Observations:
- Certificate Observations:
- Recommendations:

## 8. Findings

### Finding ID:
- Title:
- Affected Server:
- Evidence:
- Impact:
- Recommendation:
- Severity:

## 9. Conclusion

Summarize the database service exposure,
authentication model, access boundaries,
and relevant configuration observations.
```

---

## 16. Best Practices

- Confirm the authorized target scope.
- Identify the correct SQL Server port.
- Distinguish Windows and local SQL authentication.
- Use only supplied credentials.
- Avoid repeated failed authentication attempts.
- Do not confuse successful login with `sysadmin` access.
- Review database visibility separately from server-level permissions.
- Avoid reading sensitive application records.
- Prefer metadata-only enumeration.
- Review encryption requirements.
- Use valid and trusted TLS certificates.
- Avoid unnecessary concurrent requests.
- Record the exact NetExec version.
- Protect database names, usernames, and internal host information.
- Do not modify database configuration during this lab.

---

## 17. Quick Reference Cheat Sheet

| Objective | Command |
|---|---|
| MSSQL options | `nxc mssql --help` |
| Check service | `nxc mssql <target>` |
| Check TCP port | `nc -zv <target> 1433` |
| Windows authentication | `nxc mssql <target> -u <user> -p '<pass>'` |
| Specify domain | `nxc mssql <target> -d <domain> -u <user> -p '<pass>'` |
| Local SQL authentication | `nxc mssql <target> -u <user> -p '<pass>' --local-auth` |
| Custom port | `nxc mssql <target> --port <port>` |
| List databases | `nxc mssql <target> -u <user> -p '<pass>' --database` |
| List database tables | `nxc mssql <target> -u <user> -p '<pass>' --database <database_name>` |
| Multi-host discovery | `nxc mssql targets.txt` |
| Check version | `nxc --version` |

---

## 18. Knowledge Check

1. What is MSSQL?
2. What is the default MSSQL TCP port?
3. What is the purpose of the TDS protocol?
4. What is the difference between Windows authentication and local SQL authentication?
5. What does `--local-auth` do?
6. What does `--database` display?
7. What happens when a database name is supplied to `--database`?
8. What is the purpose of the `master` database?
9. What is the `sysadmin` server role?
10. What does NetExec's MSSQL `Pwn3d!` indicator represent?
11. Why is successful authentication different from administrative access?
12. What does `EncryptionReq:True` indicate?
13. Why should database permissions follow the principle of least privilege?
14. Why should sensitive records not be accessed unnecessarily during an assessment?

### Completion Criteria

- [ ] NetExec version recorded.
- [ ] MSSQL service identified.
- [ ] Port availability verified.
- [ ] SQL Server information recorded.
- [ ] Windows authentication understood.
- [ ] Local SQL authentication understood.
- [ ] Authorized credentials validated.
- [ ] Database inventory completed.
- [ ] Table metadata reviewed.
- [ ] `sysadmin` indicator interpreted.
- [ ] Encryption requirement reviewed.
- [ ] Multi-host inventory completed where applicable.
- [ ] Evidence stored securely.
- [ ] Assessment report completed.

---

## 19. References

- NetExec — Selecting and Using a Protocol: https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol
- NetExec — MSSQL Authentication: https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/mssql-protocol/authentication.md
- NetExec — Credential Usage: https://www.netexec.wiki/getting-started/using-credentials
- NetExec — MSSQL Encryption Settings: https://www.netexec.wiki/mssql-protocol/enumeration/enumerating-encryption-settings
- NetExec — MSSQL Protocol Implementation: https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/mssql.py
- Microsoft — SQL Server Documentation: https://learn.microsoft.com/en-us/sql/sql-server/
- Microsoft — Database Engine Security: https://learn.microsoft.com/en-us/sql/relational-databases/security/

**Lab 23 Complete — Database Server Assessment**

You have completed a structured MSSQL assessment covering service discovery, authentication, database visibility, privilege indicators, and encryption configuration.