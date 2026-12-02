# 10 - SMB Enumeration

> **NetExec Master Academy — Course 10**

---

## 1. Introduction

SMB enumeration is the process of collecting information from systems that expose the Server Message Block (SMB) protocol.

During an assessment, SMB enumeration can help identify:

- Available SMB hosts.
- SMB service information.
- Shared folders and their permissions.
- Domain users.
- Domain groups.
- Local groups.
- Domain password policies.
- Logged-on users.
- SMB security configurations.

NetExec provides several enumeration options through its SMB protocol implementation.

General command structure:

```bash
nxc smb <authorized_target> [options]
```

Example:

```bash
nxc smb <authorized_target>
```

Here, `<authorized_target>` represents a system that you are explicitly authorized to assess in your lab environment.

**Lesson objective:** Understand SMB enumeration techniques and learn how to collect and interpret information using NetExec.

---

## 2. Basic SMB Enumeration

The first step is identifying systems that expose the SMB service.

NetExec can connect to an SMB target and display basic information about the remote system.

General syntax:

```bash
nxc smb <authorized_target>
```

Example:

```bash
nxc smb 192.0.2.10
```

`192.0.2.10` belongs to the TEST-NET-1 address range reserved for documentation and examples. It is not a real lab target.

### Information Returned

Depending on the target and the available information, NetExec may display:

| Information | Description |
|---|---|
| Hostname | Name of the remote machine |
| Domain | Domain or workgroup information |
| Operating System | Operating system information |
| SMB Version | SMB protocol version |
| Signing | SMB signing configuration |
| SMB Status | Connection and service information |

### Enumerating Multiple Hosts

NetExec can also check multiple SMB targets.

Example:

```bash
nxc smb 192.0.2.0/24
```

This command attempts to identify SMB services on the specified network range.

### Use Cases

- Identifying SMB-enabled systems.
- Collecting basic host information.
- Identifying domain-joined machines.
- Preparing a list of systems for further assessment.

---

## 3. Null Session Enumeration

A null session is an SMB connection that does not provide a username or password.

Some Windows configurations may allow anonymous access to specific information.

General syntax:

```bash
nxc smb <authorized_target> -u '' -p ''
```

Example:

```bash
nxc smb 192.0.2.10 -u '' -p ''
```

In this command:

- `-u ''`: Specifies an empty username.
- `-p ''`: Specifies an empty password.

### Null Session with Enumeration Options

If anonymous access is permitted, certain enumeration operations may be available.

Examples:

```bash
nxc smb <authorized_target> -u '' -p '' --shares
```

```bash
nxc smb <authorized_target> -u '' -p '' --users
```

```bash
nxc smb <authorized_target> -u '' -p '' --groups
```

```bash
nxc smb <authorized_target> -u '' -p '' --pass-pol
```

The available information depends on the remote system's security configuration and permissions.

### Important Considerations

- A null session does not automatically provide access to all SMB resources.
- Modern Windows environments commonly restrict anonymous enumeration.
- A failed null session does not mean that SMB is unavailable.
- Anonymous access should be evaluated as a security configuration issue.

---

## 4. Guest Logon Enumeration

Guest logon is different from a null session.

A null session uses an empty username and password, while guest access may involve the remote system mapping a connection to its Guest account.

NetExec can test whether a target accepts guest authentication.

Example:

```bash
nxc smb <authorized_target> -u 'guest' -p ''
```

The exact result depends on the target's account configuration and SMB security policy.

### Null Session vs Guest Logon

| Feature | Null Session | Guest Logon |
|---|---|---|
| Username | Empty | Guest account |
| Password | Empty | May be empty |
| Authentication | Anonymous connection | Guest account authentication |
| Permissions | Depends on anonymous access policy | Depends on Guest account permissions |
| Security impact | May expose anonymous information | May expose resources through Guest access |

### Important Considerations

- Guest access may be disabled by default.
- Guest access does not necessarily provide access to shared folders.
- Successful authentication does not imply administrative privileges.
- Guest access should be reviewed according to the organization's security policy.

---

## 5. SMB Signing Enumeration

SMB signing is a security mechanism that helps protect SMB communication against message tampering and certain relay-based attacks.

NetExec can identify hosts that do not require SMB signing.

General syntax:

```bash
nxc smb <authorized_target> --gen-relay-list <output_file>
```

Example:

```bash
nxc smb 192.0.2.0/24 --gen-relay-list smb-signing-not-required.txt
```

This option generates a file containing hosts identified as not requiring SMB signing.

### Understanding SMB Signing

SMB signing uses cryptographic signatures to help verify the integrity of SMB messages.

A simplified comparison:

| Configuration | Description |
|---|---|
| Signing Required | SMB signing is mandatory |
| Signing Not Required | SMB signing is not mandatory |
| Signing Supported | The system supports signing, but it may not be mandatory |

### Security Considerations

SMB signing configuration is important when evaluating Windows network security.

A system that does not require SMB signing may have an increased exposure to certain SMB relay scenarios.

However:

- Signing not required does not automatically mean that the system is vulnerable.
- Other security controls may affect the actual risk.
- The finding must be evaluated within the network's authentication and security configuration.

---

## 6. SMB Share Enumeration

An SMB share is a network resource that allows users to access shared files, folders, or other resources.

Share enumeration identifies available SMB shares and evaluates the permissions of the supplied account.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

The `--shares` option enumerates available shares and their accessible permissions.

### Share Access Levels

NetExec can identify whether the supplied account has read or write access to a share.

| Permission | Description |
|---|---|
| READ | The account can read accessible share contents |
| WRITE | The account can write to the share |
| READ,WRITE | The account has both read and write access |
| NO ACCESS | The account cannot access the share |

### Filtering Shares

NetExec supports filtering shares by access permissions.

Read and write access:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares READ,WRITE
```

Read access:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares READ
```

Write access:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares WRITE
```

### Common SMB Shares

| Share | Description |
|---|---|
| ADMIN$ | Administrative share associated with the Windows directory |
| C$ | Administrative share associated with the C: drive |
| IPC$ | Share used for inter-process communication |
| NETLOGON | Domain logon scripts and related resources |
| SYSVOL | Domain policy and related shared files |

Not every Windows system exposes every share to every user.

### Important Considerations

- Share visibility does not guarantee access.
- Read permission does not imply write permission.
- Administrative shares generally require appropriate privileges.
- Share permissions and file system permissions both affect effective access.
- Do not modify or download data unless explicitly authorized.

---

## 7. Domain User Enumeration

Domain user enumeration collects information about user accounts in an Active Directory environment.

NetExec provides the `--users` option for domain user enumeration.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Depending on permissions and the target configuration, NetExec may return information such as:

- Username.
- User description.
- Account status.
- Account-related information.

### Understanding Domain Users

A domain user is an account managed by Active Directory.

Domain users can authenticate to domain resources according to their assigned permissions.

Example domain structure:

```text
EXAMPLE.LOCAL
      |
      ├── Administrator
      |
      ├── User01
      |
      ├── User02
      |
      └── ServiceAccount
```

### Why User Enumeration Matters

User information helps administrators and security assessors understand:

- Account organization.
- Naming conventions.
- Account descriptions.
- Potentially unnecessary or outdated accounts.
- The overall structure of the domain.

### Important Considerations

- User enumeration results depend on available permissions.
- Not every account returned by enumeration is enabled.
- Usernames should be treated as sensitive organizational information.
- Do not use discovered accounts for unauthorized authentication attempts.

---

## 8. Domain Group Enumeration

Active Directory groups organize users and other security principals.

Groups simplify permission management by allowing permissions to be assigned to a collection of accounts.

NetExec provides the `--groups` option for domain group enumeration.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups
```

### Common Active Directory Groups

| Group | Description |
|---|---|
| Domain Admins | Administrative group for the domain |
| Domain Users | Standard domain user group |
| Domain Computers | Group containing domain computer accounts |
| Enterprise Admins | Administrative group across an Active Directory forest |
| Domain Controllers | Group associated with domain controller computer accounts |

The exact groups available depend on the Active Directory environment.

### Understanding Group Membership

Group membership determines how permissions and access rights may be assigned.

Simplified example:

```text
EXAMPLE.LOCAL
      |
      ├── Domain Admins
      |       ├── Admin01
      |       └── Admin02
      |
      ├── Domain Users
      |       ├── User01
      |       └── User02
      |
      └── IT Support
              ├── Support01
              └── Support02
```

### Use Cases

- Understanding domain organization.
- Reviewing administrative group membership.
- Identifying group naming conventions.
- Auditing access control structures.

---

## 9. Local Group Enumeration

Local groups are groups managed by an individual Windows machine rather than by the domain as a whole.

NetExec provides the `--local-groups` option for local group enumeration.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-groups
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-groups
```

### Common Windows Local Groups

| Group | Description |
|---|---|
| Administrators | Local administrative group |
| Users | Standard local user group |
| Guests | Local guest group |
| Remote Desktop Users | Group associated with Remote Desktop access |
| Backup Operators | Group associated with backup-related privileges |

### Domain Groups vs Local Groups

| Feature | Domain Groups | Local Groups |
|---|---|---|
| Management | Active Directory | Individual Windows machine |
| Scope | Domain or directory environment | Local computer |
| Membership | Domain security principals | Local and domain security principals |
| Example | Domain Admins | Administrators |

### Important Considerations

- Local group membership may differ between machines.
- A domain account can be a member of a local group.
- Membership in the local Administrators group generally provides elevated privileges on that machine.
- Group membership should be reviewed according to the organization's access control policy.

---

## 10. Domain Password Policy Enumeration

A domain password policy defines rules for passwords used by domain accounts.

NetExec provides the `--pass-pol` option for domain password policy enumeration.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol
```

### Common Password Policy Settings

| Setting | Description |
|---|---|
| Minimum Password Length | Minimum number of characters required |
| Password History | Number of previous passwords remembered |
| Maximum Password Age | Maximum period before a password expires |
| Minimum Password Age | Minimum period before a password can be changed again |
| Lockout Threshold | Number of failed attempts before account lockout |
| Lockout Duration | How long an account remains locked |
| Password Complexity | Rules concerning password composition |

### Why Password Policy Enumeration Matters

Password policies are important for evaluating account security.

An assessment may identify:

- Weak minimum password length requirements.
- Missing password history restrictions.
- Excessive password expiration periods.
- Inappropriate account lockout settings.
- Inconsistent password policy configuration.

### Important Considerations

- Password policies may differ between domain and fine-grained password policy configurations.
- A domain policy result does not necessarily describe every user's effective password policy.
- Account lockout settings must be interpreted carefully.
- Never perform password guessing or authentication testing without explicit authorization.

---

## 11. Logged-On User Enumeration

Logged-on user enumeration identifies user accounts associated with a remote Windows system.

NetExec provides options for collecting logged-on user information.

One documented method uses the Workstation Service.

General syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --loggedon-users
```

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --loggedon-users
```

### Remote Registry Session Enumeration

NetExec also documents the `--reg-sessions` option.

This method uses the Remote Registry Service to identify user profiles currently loaded in the `HKEY_USERS` registry hive.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --reg-sessions
```

### Understanding the Difference

These methods do not necessarily return the same information.

| Option | Information |
|---|---|
| `--loggedon-users` | Logged-on user information collected through the Workstation Service |
| `--reg-sessions` | User profiles currently loaded in the registry |

A user profile being loaded does not necessarily mean that the user has an active interactive session.

### Important Considerations

- These operations may require local administrative privileges.
- Remote service availability affects the results.
- Returned user information should be handled as sensitive data.
- Enumeration does not grant permission to impersonate or access another user's session.

---

## 12. SMB Enumeration Workflow

SMB enumeration is more effective when performed in a structured order.

A basic assessment workflow can be organized as follows:

```text
Identify SMB Hosts
        |
        v
Collect Host Information
        |
        v
Review SMB Signing
        |
        v
Check Anonymous and Guest Access
        |
        v
Enumerate Available Shares
        |
        v
Review Share Permissions
        |
        v
Enumerate Domain Users
        |
        v
Enumerate Domain and Local Groups
        |
        v
Review Password Policy
        |
        v
Document Findings
```

### Example Enumeration Commands

The following commands demonstrate common SMB enumeration operations.

Basic host information:

```bash
nxc smb <authorized_target>
```

Share enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

Domain user enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Domain group enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Local group enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-groups
```

Password policy enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol
```

Logged-on user enumeration:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --loggedon-users
```

These commands are separate enumeration operations. Their availability depends on the target configuration and the permissions of the supplied account.

---

## 13. Common SMB Enumeration Errors

| Error | Possible Cause | Recommended Check |
|---|---|---|
| SMB connection failed | SMB service is unavailable | Verify SMB service availability |
| Authentication failed | Invalid credentials | Check the supplied account |
| Access denied | Insufficient permissions | Review account privileges |
| No shares returned | Share enumeration is restricted | Review the account and SMB configuration |
| Null session rejected | Anonymous access is disabled | Check the target's security policy |
| User enumeration failed | Required permissions are unavailable | Review domain permissions |
| Group enumeration failed | Access to group information is restricted | Verify account permissions |
| Password policy unavailable | Policy information cannot be retrieved | Review authentication and domain configuration |
| Logged-on user enumeration failed | Required privileges or services are unavailable | Check local privileges and remote service availability |

### Troubleshooting Approach

```text
Enumeration Error
       |
       v
Check Target Connectivity
       |
       v
Check SMB Service
       |
       v
Verify Authentication
       |
       v
Review Account Permissions
       |
       v
Check Remote Service Availability
       |
       v
Review NetExec Output
```

---

## 14. Practical Exercises

Perform these exercises only in your own authorized lab environment.

### Exercise 1 — Basic SMB Enumeration

Execute a basic SMB connection check against a lab machine.

```bash
nxc smb <authorized_target>
```

Questions:

- Which hostname is returned?
- Is domain information available?
- Which SMB security information is displayed?

### Exercise 2 — Null Session Check

Construct a null session command.

```bash
nxc smb <authorized_target> -u '' -p ''
```

Questions:

- What is a null session?
- How is it different from guest authentication?
- Does the target allow anonymous access?

### Exercise 3 — Share Enumeration

Use an authorized lab account to enumerate SMB shares.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --shares
```

Questions:

- Which shares are visible?
- Which shares provide READ access?
- Which shares provide WRITE access?
- Why is share visibility different from share accessibility?

### Exercise 4 — Domain User Enumeration

Enumerate domain users in your lab environment.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --users
```

Questions:

- Which user accounts are returned?
- What information is available for each account?
- Why should account information be handled carefully?

### Exercise 5 — Group Enumeration

Enumerate domain groups.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --groups
```

Then enumerate local groups:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --local-groups
```

Questions:

- What is the difference between domain and local groups?
- Which administrative groups are visible?
- Why is group membership important?

### Exercise 6 — Password Policy Review

Retrieve the domain password policy.

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password> --pass-pol
```

Questions:

- What is the minimum password length?
- Is account lockout configured?
- Why should password policy settings be reviewed?

### Exercise 7 — Enumeration Report

Create a short report containing:

- Target hostname.
- Operating system information.
- SMB signing configuration.
- Available shares.
- Share permissions.
- Domain users.
- Domain groups.
- Local groups.
- Password policy findings.

Use only information collected from your authorized lab environment.

---

## 15. Knowledge Check

1. What is SMB enumeration?
2. Which NetExec command performs basic SMB host identification?
3. What is a null session?
4. What is the difference between null session and guest authentication?
5. Which option enumerates SMB shares?
6. What do READ and WRITE permissions represent?
7. Which option enumerates domain users?
8. Which option enumerates domain groups?
9. What is the difference between domain groups and local groups?
10. Which option retrieves domain password policy information?
11. What is the difference between `--loggedon-users` and `--reg-sessions`?
12. Why does successful SMB authentication not guarantee administrative privileges?
13. Why should enumeration results be documented?

---

## 16. Key Takeaways

After completing this lesson, you should be able to:

- Understand the purpose of SMB enumeration.
- Identify SMB-enabled hosts.
- Collect basic SMB host information.
- Understand null session authentication.
- Distinguish guest access from anonymous access.
- Identify SMB signing configuration.
- Enumerate SMB shares.
- Interpret share access permissions.
- Enumerate domain users.
- Enumerate domain groups.
- Enumerate local groups.
- Retrieve domain password policy information.
- Understand logged-on user enumeration.
- Interpret common SMB enumeration errors.
- Organize SMB enumeration into a structured workflow.
- Document findings within an authorized assessment.

---

## 17. Next Lesson

We have learned how to identify SMB hosts and collect information through SMB enumeration.

Now we will examine how authentication works specifically within the SMB protocol and how NetExec handles SMB authentication.

**Next:** `11_SMB_Authentication.md`

---

## References

- [NetExec Wiki — SMB Enumeration](https://www.netexec.wiki/smb-protocol/enumeration)
- [NetExec Wiki — Enumerate Shares and Access](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-shares-and-access)
- [NetExec Wiki — Enumerate Logged-On Users](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-logged-on-users-wkssvc)
- [NetExec Wiki — Logged-On Users with Remote Registry](https://www.netexec.wiki/smb-protocol/enumeration/enumerate-logged-on-users-winreg)
- [NetExec Wiki — SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
- [Microsoft Learn — Server Message Block Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Kali Linux Tools — NetExec](https://www.kali.org/tools/netexec/)

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>