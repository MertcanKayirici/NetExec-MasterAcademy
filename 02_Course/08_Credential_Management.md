# 08 - Credential Management

> **NetExec Master Academy — Course 08**

---

## 1. Introduction

Credentials are used by NetExec to authenticate to remote systems.

NetExec supports different credential types and authentication methods depending on the selected protocol.

Credentials can be provided through:

- Username and password
- NTLM hashes
- Credential files
- Stored credential IDs
- Kerberos authentication
- Kerberos ticket caches
- Certificate-based authentication

General command structure:

```bash
nxc <protocol> <target(s)> -u <username> -p <password>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Here, `<authorized_target>` represents a system that you are explicitly authorized to assess in your lab environment.

**Lesson objective:** Understand how credentials are provided, stored, managed, and protected when using NetExec.

---

## 2. Username and Password Authentication

The most common authentication method is using a username and password.

NetExec provides two main arguments:

| Argument | Description |
|---|---|
| `-u` | Specifies the username |
| `-p` | Specifies the password |

General syntax:

```bash
nxc <protocol> <target(s)> -u <username> -p <password>
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

### Special Characters in Credentials

Passwords may contain special characters that can be interpreted by the shell.

For example:

```text
Example!Password
```

Use single quotes when providing passwords containing special characters:

```bash
nxc smb <authorized_target> -u <lab_username> -p 'Example!Password'
```

### Credentials Beginning with a Dash

Credentials beginning with a dash (`-`) can cause argument-parsing problems.

NetExec documentation describes using the long argument format with an equals sign (`=`) to avoid this issue.

Example:

```bash
nxc smb <authorized_target> -u='-lab_username' -p='-lab_password'
```

### Important Considerations

- Use the correct username and password.
- Pay attention to special characters.
- Use appropriate quotation marks.
- Avoid exposing passwords in terminal screenshots.
- Do not store real credentials in public repositories.

---

## 3. Domain and Local Credentials

Windows environments commonly use two different account contexts:

- Domain accounts
- Local accounts

Understanding this distinction is important when authenticating to Windows systems.

### 3.1 Domain Accounts

A domain account is managed by Active Directory.

A domain username can be represented using the following format:

```text
DOMAIN\username
```

Example:

```bash
nxc smb <authorized_target> -u '<LAB_DOMAIN>\<lab_username>' -p '<lab_password>'
```

NetExec also supports specifying the domain separately using the `-d` argument.

Example:

```bash
nxc smb <authorized_target> -d <LAB_DOMAIN> -u <lab_username> -p '<lab_password>'
```

### 3.2 Local Accounts

A local account belongs to an individual Windows computer rather than being managed by Active Directory.

NetExec provides the `--local-auth` argument to specify local authentication.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

### 3.3 Domain vs Local Authentication

| Feature | Domain Account | Local Account |
|---|---|---|
| Account management | Active Directory | Individual computer |
| Authentication context | Domain | Local machine |
| Typical scope | Domain environment | Specific computer |
| NetExec option | `-d <domain>` | `--local-auth` |

### Important Considerations

- Domain and local accounts are not interchangeable.
- The same username can exist in different account contexts.
- Successful authentication does not automatically indicate administrative privileges.
- Account permissions depend on the target system and its security configuration.

---

## 4. NTLM Hash Authentication

NetExec supports authentication using NTLM hashes.

Instead of providing a plaintext password, the user can provide an NTLM hash using the `-H` argument.

General syntax:

```bash
nxc <protocol> <target(s)> -u <username> -H <NTLM_HASH>
```

### NTLM Hash Structure

An NTLM hash representation can contain two values:

```text
LM_HASH:NT_HASH
```

The components are:

- `LM_HASH`: LM hash value.
- `NT_HASH`: NT hash value.

A commonly used representation for an unavailable LM hash is:

```text
aad3b435b51404eeaad3b435b51404ee
```

### 4.1 Full Hash Format

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -H '<LM_HASH>:<NT_HASH>'
```

### 4.2 NT Hash Only

NetExec also supports providing only the NT hash.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -H '<NT_HASH>'
```

### Password vs NTLM Hash

| Feature | Password | NTLM Hash |
|---|---|---|
| Argument | `-p` | `-H` |
| Input type | Plaintext password | NTLM hash |
| Authentication | Password-based | Hash-based |
| Sensitive information | Yes | Yes |

**Important:** An NTLM hash is sensitive authentication material. Protect it in the same way as a password.

---

## 5. Credential Files

NetExec supports reading credential information from files.

This can help organize credentials used in controlled laboratory environments.

Credential files may contain:

- Usernames
- Passwords
- NTLM hashes

### 5.1 Username File

Example `lab_users.txt`:

```text
lab_user_01
lab_user_02
lab_user_03
```

A username file can be supplied using `-u`.

Example:

```bash
nxc smb <authorized_target> -u lab_users.txt -p '<lab_password>'
```

### 5.2 Password File

Example `lab_passwords.txt`:

```text
<lab_password_01>
<lab_password_02>
<lab_password_03>
```

A password file can be supplied using `-p`.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p lab_passwords.txt
```

### 5.3 NTLM Hash File

Example `lab_hashes.txt`:

```text
<NTLM_HASH_01>
<NTLM_HASH_02>
<NTLM_HASH_03>
```

A hash file can be supplied using `-H`.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -H lab_hashes.txt
```

### 5.4 Credential File Structure

A recommended directory structure:

```text
NetExec-Lab/
│
├── credentials/
│   ├── lab_users.txt
│   ├── lab_passwords.txt
│   └── lab_hashes.txt
│
├── targets/
│   └── targets.txt
│
└── notes/
    └── credential-notes.md
```

### Credential Files vs Target Files

| File Type | Purpose |
|---|---|
| Target file | Contains systems to connect to |
| Username file | Contains usernames |
| Password file | Contains passwords |
| Hash file | Contains NTLM hashes |

### Important Considerations

- Keep credential files inside the authorized lab environment.
- Use only designated test credentials.
- Protect files containing passwords and hashes.
- Do not upload credential files to public repositories.
- Do not confuse credential files with target files.

---

## 6. Credential Pairing

When username and password files are supplied together, NetExec supports different credential-processing behaviors.

Understanding how credentials are associated is important when working with multiple accounts.

### Default Credential Combination

When multiple usernames and passwords are supplied through files, NetExec can process the provided values using its default combination behavior.

### No-Bruteforce Option

The `--no-bruteforce` argument changes how username and password values are paired.

This is useful when each username is associated with a corresponding password or hash.

Example:

```bash
nxc smb <authorized_target> -u lab_users.txt -p lab_passwords.txt --no-bruteforce
```

For hash files:

```bash
nxc smb <authorized_target> -u lab_users.txt -H lab_hashes.txt --no-bruteforce
```

### Credential Pairing Example

Consider the following laboratory data:

`lab_credentials.txt`:

```text
lab_user_01 -> <lab_password_01>
lab_user_02 -> <lab_password_02>
lab_user_03 -> <lab_password_03>
```

The purpose of this structure is to maintain the relationship between each test account and its assigned credential.

### Important Considerations

- Verify which username belongs to each password.
- Keep credential records organized.
- Avoid unintended combinations.
- Respect account lockout policies.
- Use only explicitly authorized test accounts.

---

## 7. Kerberos Authentication

Kerberos is a network authentication protocol commonly used in Active Directory environments.

NetExec supports Kerberos authentication.

There are two main approaches:

- Using a password or hash for Kerberos authentication.
- Using an existing Kerberos ticket cache.

### 7.1 Password-Based Kerberos Authentication

The `-k` argument enables Kerberos authentication.

Example:

```bash
nxc smb <authorized_hostname> -u <lab_username> -p '<lab_password>' -k
```

NetExec handles the required Kerberos ticket operations when using supported credentials.

### 7.2 Existing Kerberos Ticket Cache

NetExec can also use an existing Kerberos ticket cache.

The `KRB5CCNAME` environment variable identifies the ticket-cache file.

Example:

```bash
export KRB5CCNAME=/path/to/lab_ticket.ccache
```

Then use:

```bash
nxc smb <authorized_hostname> --use-kcache
```

### Kerberos Authentication Flow

```text
User Credentials
       |
       v
Key Distribution Center
       |
       v
Ticket Granting Ticket
       |
       v
Service Ticket
       |
       v
Target Service
       |
       v
Authentication
```

### Important Considerations

- Kerberos authentication depends on correct domain configuration.
- Hostname and DNS information are important.
- The KDC must be reachable.
- Ticket-cache files contain sensitive authentication information.
- Protect ticket files from unauthorized access.

---

## 8. Certificate-Based Authentication

NetExec also supports certificate-based authentication for supported protocols and environments.

Certificate inputs documented by NetExec include:

- PFX certificate files
- PFX files with passwords
- Base64-encoded PFX certificates
- PEM certificate and key files

### 8.1 PFX Certificate

Example:

```bash
nxc smb <authorized_target> --pfx-cert <lab_certificate.pfx> -u <lab_username>
```

### 8.2 Password-Protected PFX

Example:

```bash
nxc smb <authorized_target> --pfx-cert <lab_certificate.pfx> --pfx-pass '<certificate_password>' -u <lab_username>
```

### 8.3 Base64-Encoded PFX

Example:

```bash
nxc smb <authorized_target> --pfx-base64 <base64_certificate> -u <lab_username>
```

### 8.4 PEM Certificate and Key

Example:

```bash
nxc smb <authorized_target> --pem-cert <lab_certificate.pem> --pem-key <lab_key.pem> -u <lab_username>
```

### Important Considerations

- Certificate authentication depends on the target environment.
- The certificate must be valid for the intended authentication process.
- Private keys must be protected.
- Certificate files should not be committed to public repositories.
- Consult the selected protocol documentation for supported certificate options.

---

## 9. Credential Management with the NetExec Database

NetExec includes a database system that stores credentials and other collected information.

The database is initialized during the first run.

Each protocol has its own database, and workspaces can be used to separate different engagements.

### 9.1 NetExec Database Location

NetExec stores workspaces and their associated databases in:

```text
~/.nxc/workspaces
```

### 9.2 Opening the Database Shell

NetExec provides the `nxcdb` command for interacting with the database.

Start the database shell:

```bash
nxcdb
```

Example output:

```text
nxcdb (default) >
```

### 9.3 Listing Database Commands

Use:

```text
help
```

The database shell displays available commands.

Depending on the selected protocol database, available commands may include:

```text
clear_database
creds
dpapi
export
groups
hosts
shares
wcc
```

### 9.4 Credential IDs

NetExec can retrieve previously stored credentials using their database IDs.

The `-id` argument accepts a credential ID or multiple credential IDs.

General syntax:

```bash
nxc <protocol> <target(s)> -id <credential_id>
```

Example:

```bash
nxc smb <authorized_target> -id <LAB_CREDENTIAL_ID>
```

This avoids repeatedly entering the same credential information.

### 9.5 Credential Database

The `creds` command is available in the NetExec database shell.

To inspect the available credential-related database commands, use:

```text
help creds
```

The available operations depend on the installed NetExec version and the selected protocol database.

### Important Considerations

- Credentials are stored in the NetExec database.
- Each protocol has its own database.
- Credential IDs refer to stored database entries.
- The selected workspace determines which engagement data is available.
- Database files should be treated as sensitive information.

---

## 10. Workspace Management

NetExec supports workspaces to separate data collected during different engagements.

The default workspace is named:

```text
default
```

Once a workspace is selected, NetExec stores the relevant information in that workspace.

### 10.1 Listing Workspaces

Inside `nxcdb`, use:

```text
workspace list
```

### 10.2 Creating a Workspace

Example:

```text
workspace create academy_lab
```

### 10.3 Switching Workspaces

Use:

```text
workspace academy_lab
```

The database prompt should indicate the selected workspace:

```text
nxcdb (academy_lab) >
```

### 10.4 Returning to the Default Workspace

Use:

```text
workspace default
```

### 10.5 Selecting a Protocol Database

To access the SMB database:

```text
proto smb
```

Example prompt:

```text
nxcdb (academy_lab)(smb) >
```

To return to the workspace-level prompt:

```text
back
```

### Recommended Workspace Structure

```text
NetExec Workspaces/
│
├── default/
│
├── academy_lab/
│   ├── SMB Database
│   ├── LDAP Database
│   └── Other Protocol Databases
│
└── test_environment/
    ├── SMB Database
    ├── LDAP Database
    └── Other Protocol Databases
```

This is a logical representation of workspace separation, not the exact physical database directory structure.

### Workspace Best Practices

- Use separate workspaces for different engagements.
- Keep laboratory data separate from real assessment data.
- Verify the active workspace before using stored credentials.
- Protect the workspace directory.
- Avoid unnecessary credential duplication.

---

## 11. Credential Security Best Practices

Credentials are sensitive information and must be handled carefully.

Poor credential management can expose systems even when the original assessment is authorized.

### 11.1 Protect Plaintext Passwords

Avoid exposing real passwords directly in shared terminal sessions, screenshots, or documentation.

Command-line arguments may also be visible through shell history or process inspection.

Use approved secret-management procedures whenever possible.

### 11.2 Protect Credential Files

On Linux, file permissions can restrict access to credential files.

Example:

```bash
chmod 600 lab_credentials.txt
```

This grants read and write permissions to the file owner.

### 11.3 Protect NTLM Hashes

NTLM hashes are sensitive authentication material.

Do not assume that a hash is harmless simply because it is not a plaintext password.

### 11.4 Protect Kerberos Tickets

Ticket-cache files can contain authentication material.

Avoid sharing ticket files or storing them in publicly accessible directories.

### 11.5 Protect the NetExec Database

The NetExec database may contain:

- Credentials
- Hosts
- Shares
- Groups
- Other collected information

Protect the following directory:

```text
~/.nxc/workspaces
```

### 11.6 Use Separate Workspaces

Separate workspaces help prevent data from different engagements from becoming mixed.

### 11.7 Follow Account Lockout Policies

Repeated failed authentication attempts can trigger account lockout policies.

Before performing authentication tests:

- Understand the laboratory's account lockout policy.
- Use designated test accounts.
- Avoid unnecessary failed attempts.
- Stop if unexpected account lockout behavior occurs.

---

## 12. Common Credential Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| Authentication failed | Incorrect username or password | Verify the supplied credentials |
| Invalid credential format | Incorrect argument format | Check `-u`, `-p`, and `-H` usage |
| Special-character password fails | Shell interpretation | Use appropriate quotation marks |
| Credential begins with a dash | Argument parsing issue | Use the long argument format |
| Domain authentication fails | Incorrect domain context | Check the domain value |
| Local authentication fails | Incorrect account context | Review `--local-auth` usage |
| NTLM authentication fails | Incorrect hash format | Verify the supplied hash |
| Credential ID not found | Credential is not available in the selected database | Check the active workspace |
| Kerberos authentication fails | Incorrect domain, hostname, or ticket | Check DNS and Kerberos configuration |
| Ticket cache not found | Incorrect cache path | Verify `KRB5CCNAME` |
| Database information is missing | Different workspace or protocol database | Check the active database context |

### Troubleshooting Approach

```text
Authentication Error
        |
        v
Check Username and Password
        |
        v
Check Domain or Local Context
        |
        v
Check Credential Format
        |
        v
Check Workspace and Database
        |
        v
Check Kerberos Configuration
        |
        v
Review Protocol Documentation
```

---

## 13. Practical Exercises

Perform these exercises only in your own authorized lab environment.

### Exercise 1 — Username and Password

Construct an SMB authentication command using:

- An authorized laboratory target.
- A laboratory username.
- A laboratory password.

Explain the purpose of `-u` and `-p`.

### Exercise 2 — Domain and Local Authentication

Write two separate commands:

1. One using a domain account.
2. One using a local account.

Explain the difference between `-d` and `--local-auth`.

### Exercise 3 — NTLM Hash Format

Construct two example commands:

1. One using the full `LM:NT` format.
2. One using only an NT hash.

Explain the difference between the two formats.

### Exercise 4 — Credential Files

Create the following files:

```text
lab_users.txt
lab_passwords.txt
lab_hashes.txt
```

Add only placeholder or designated laboratory credentials.

Explain the purpose of each file.

### Exercise 5 — Credential Pairing

Explain the purpose of `--no-bruteforce`.

Construct a documentation example showing how username and password files can be supplied with this option.

### Exercise 6 — Kerberos Authentication

Write the commands required to:

1. Enable Kerberos authentication using `-k`.
2. Set the `KRB5CCNAME` environment variable.
3. Use an existing ticket cache with `--use-kcache`.

Explain why hostname and DNS configuration are important.

### Exercise 7 — Database and Credential IDs

Open the NetExec database shell.

Complete the following tasks:

1. List available workspaces.
2. Create a workspace named `academy_lab`.
3. Switch to the new workspace.
4. Open the SMB protocol database.
5. Display the available database commands.
6. Explain the purpose of the `-id` argument.

### Exercise 8 — Credential Security

Explain why the following files must be protected:

- Password files
- NTLM hash files
- Kerberos ticket caches
- NetExec workspace databases

---

## 14. Knowledge Check

1. Which argument specifies a username?
2. Which argument specifies a password?
3. Which argument is used for NTLM hash authentication?
4. What is the difference between a domain account and a local account?
5. What does `--local-auth` do?
6. What is the purpose of `--no-bruteforce`?
7. Which argument enables Kerberos authentication?
8. Which environment variable identifies a Kerberos ticket cache?
9. What does the `-id` argument do?
10. Which command opens the NetExec database shell?
11. Where are NetExec workspaces stored?
12. Why should credential files and database directories be protected?

---

## 15. Key Takeaways

After completing this lesson, you should be able to:

- Provide usernames and passwords to NetExec.
- Understand special-character handling in credentials.
- Distinguish between domain and local authentication.
- Use NTLM hashes in supported formats.
- Understand credential file structures.
- Explain credential pairing behavior.
- Understand Kerberos authentication and ticket caches.
- Recognize certificate-based authentication options.
- Understand credential storage in the NetExec database.
- Use credential IDs.
- Create and manage workspaces.
- Apply secure credential management practices.

---

## 16. Next Lesson

We have learned how credentials are provided and managed in NetExec.

Now we will examine the SMB protocol and understand how it works in Windows network environments.

**Next:** `09_SMB_Protocol.md`

---

## References

- [NetExec Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
- [NetExec Wiki — Using Kerberos](https://www.netexec.wiki/getting-started/using-kerberos)
- [NetExec Wiki — Using Certificates](https://www.netexec.wiki/getting-started/using-certificates)
- [NetExec Wiki — Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
- [NetExec Wiki — SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)

---

&lt;p align="center"&gt;
  &lt;strong&gt;NETEXEC MASTER ACADEMY&lt;/strong&gt;&lt;br&gt;
  Learn • Enumerate • Assess • Improve
&lt;/p&gt;