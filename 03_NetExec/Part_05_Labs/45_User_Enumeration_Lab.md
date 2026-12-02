# 45. User Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** SMB User Enumeration  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** SMB  
**Environment:** Authorized Windows Lab

---

## 1. Overview

User enumeration is the process of identifying user accounts and collecting account-related information from a Windows system or Active Directory environment.

In Windows networks, user information can help administrators and security assessors understand:

- Which user accounts exist.
- Which accounts belong to a domain.
- Which accounts are local to a computer.
- How users are identified internally.
- Which accounts are enabled or disabled, when that information is exposed.
- How account information is organized.

NetExec supports SMB-based user enumeration through options such as `--users`.

It also supports RID-based enumeration, which uses Windows Relative Identifiers to resolve account and group identities.

This lesson focuses on understanding these mechanisms and using them within an authorized lab.

**Scope:** Do not enumerate accounts outside your approved environment or use discovered usernames for password guessing or authentication attacks.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain Windows user accounts.
2. Distinguish domain users from local users.
3. Understand Security Identifiers (SIDs).
4. Explain Relative Identifiers (RIDs).
5. Enumerate domain users with NetExec.
6. Interpret user enumeration output.
7. Understand RID-based account discovery.
8. Recognize common enumeration errors.
9. Document user enumeration findings safely.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Target machine | Authorized Windows Server or workstation |
| Domain | Isolated Active Directory lab |
| SMB service | Enabled |
| Account | Approved lab account |
| Credentials | Known lab credentials |

### 3.2 Example Configuration

```text
Target IP:       192.168.56.20
Hostname:        WINLAB01
Domain:          LAB.LOCAL
Username:        labuser
SMB Port:        445
```

Use the following placeholders:

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Lab domain |

### 3.3 Verify NetExec

```bash
nxc --version
```

Display SMB-specific options:

```bash
nxc smb --help
```

---

## 4. Core Concepts

### 4.1 What Is a Windows User Account?

A Windows user account represents an identity that can authenticate to a Windows system.

An account may belong to:

- A local computer.
- An Active Directory domain.
- A service or application.
- A managed identity context.

For example:

```text
LAB\alice
WINLAB01\administrator
```

These identities belong to different account authorities.

### 4.2 Domain Users

A domain user is managed through Active Directory.

Example:

```text
LAB.LOCAL\alice
```

Domain accounts can be used across domain-joined computers, subject to authentication policies and permissions.

Their account information is maintained by the domain infrastructure.

### 4.3 Local Users

A local user is managed by an individual Windows computer.

Example:

```text
WINLAB01\administrator
```

Local accounts are generally stored in the computer's Security Account Manager (SAM) database.

A local account on one computer is not automatically the same identity as an account with the same username on another computer.

### 4.4 Domain vs. Local Accounts

| Feature | Domain User | Local User |
|---|---|---|
| Managed by | Active Directory | Individual Windows computer |
| Account database | Active Directory | Local SAM |
| Scope | Domain environment | Individual computer |
| Example | `LAB\alice` | `WINLAB01\alice` |
| Administration | Domain administrators | Local administrators |

The username alone does not establish which identity is being used.

Always consider the account authority.

---

## 5. Understanding SID and RID

### 5.1 What Is a SID?

A Security Identifier (SID) is a unique identifier assigned to a Windows security principal.

A security principal can be:

- A user.
- A group.
- A computer account.

Example:

```text
S-1-5-21-111111111-222222222-333333333-1105
```

This is an illustrative SID.

Windows uses SIDs internally to identify security principals and evaluate access permissions.

### 5.2 SID Structure

A simplified SID structure:

```text
S-1-5-21-111111111-222222222-333333333-1105
| | |  |                                  |
| | |  |                                  +-- RID
| | |  +------------------------------------- Domain or machine identifier
| | +---------------------------------------- Identifier authority
| +------------------------------------------ SID revision
+-------------------------------------------- SID prefix
```

The final component is commonly the Relative Identifier (RID).

### 5.3 What Is a RID?

A Relative Identifier is the final component of a SID.

It identifies a security principal within a particular account authority.

Example:

```text
SID:
S-1-5-21-111111111-222222222-333333333-1105

RID:
1105
```

The RID is not globally unique by itself.

Two different domains can have accounts with the same RID because the complete SID includes the domain identifier.

### 5.4 Well-Known RIDs

Some Windows account and group identities have commonly recognized RIDs.

| RID | Common Identity |
|---:|---|
| 500 | Built-in Administrator account |
| 501 | Built-in Guest account |
| 502 | krbtgt account in a domain |
| 512 | Domain Admins group |
| 513 | Domain Users group |
| 514 | Domain Guests group |

These are well-known examples, not a complete list.

**Important:** A RID identifies an account or group identity; it does not prove that the account is enabled or that it has a particular effective permission.

---

## 6. Practical Exercise 1 — Enumerate Domain Users

NetExec provides the `--users` option for domain user enumeration.

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users
```

For an explicitly specified domain:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  -d <lab_domain> \
  --users
```

### Illustrative Output

```text
SMB  192.168.56.20  445  WINLAB01
LAB.LOCAL\alice
LAB.LOCAL\bob
LAB.LOCAL\charlie
LAB.LOCAL\labuser
```

Actual output depends on the account, target configuration, permissions, and NetExec version.

### What Should You Observe?

Record:

- Usernames.
- Domain context.
- Any returned account metadata.
- Whether enumeration completed successfully.
- Any access-related errors.

### Important

The `--users` option is for domain user enumeration.

Do not automatically interpret it as a complete listing of every local account on the target computer.

---

## 7. Practical Exercise 2 — Query a Specific Domain User

NetExec can accept a specific user argument for the `--users` option.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users <known_lab_user>
```

This can be useful when you need to inspect a particular known lab account rather than enumerate the entire available user set.

The amount of information returned depends on the target and permissions.

Record the returned information without collecting unrelated personal data.

---

## 8. Practical Exercise 3 — Understand RID-Based Enumeration

Windows account identities include RIDs.

NetExec supports the `--rid-brute` option to enumerate identities by resolving RIDs.

This is useful for understanding how account identifiers relate to domain users and groups.

For a bounded, instructor-controlled lab, the option accepts a maximum RID argument.

Example syntax:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --rid-brute <lab_max_rid>
```

Use only a small, explicitly approved range configured by the lab instructor.

Do not use this capability against external systems or expand the range beyond the assigned exercise.

### 8.1 What Happens Conceptually?

The process can be represented as:

```text
Authorized Windows Target
          |
          v
RID Resolution Requests
          |
          v
Windows Account Authority
          |
          v
SID Resolution
          |
          v
Account or Group Identity
          |
          v
Enumeration Results
```

The important concept is that a RID is resolved in the context of an account authority.

### 8.2 RID Enumeration vs. User Enumeration

| Feature | `--users` | `--rid-brute` |
|---|---|---|
| Purpose | Domain user enumeration | RID-based identity discovery |
| Mechanism | Domain user enumeration | RID resolution |
| Output | User account information | Resolved account and group identities |
| Scope | Domain users | Identities within the selected authority |
| Considerations | Requires appropriate access | Depends on RID resolution access |

RID-based enumeration may expose both users and groups.

It should not be interpreted as a guaranteed complete inventory of every account.

---

## 9. Practical Exercise 4 — Interpret Enumeration Results

Consider the following illustrative output:

```text
Name             RID
----             ---
Administrator    500
Guest            501
krbtgt           502
alice            1105
bob              1106
Domain Admins    512
Domain Users     513
```

Interpretation:

| Name | RID | Identity Type |
|---|---:|---|
| Administrator | 500 | Built-in account |
| Guest | 501 | Built-in account |
| krbtgt | 502 | Domain service account |
| alice | 1105 | Domain user |
| bob | 1106 | Domain user |
| Domain Admins | 512 | Domain group |
| Domain Users | 513 | Domain group |

The output is illustrative. The actual accounts and returned metadata depend on the lab.

### Important Observations

- RIDs identify different types of security principals.
- Not every resolved identity is a user.
- Group identities may also appear.
- The same RID can exist in different account authorities.
- Account status and effective privileges require separate verification.

---

## 10. Common Errors and Troubleshooting

### 10.1 STATUS_ACCESS_DENIED

Possible causes:

- The account lacks the required enumeration permission.
- Remote account information access is restricted.
- Security policies restrict the relevant interface.

Recommended response:

1. Verify authentication.
2. Confirm the target is within scope.
3. Check the account's assigned permissions.
4. Ask the lab administrator to review the relevant policy.
5. Do not attempt to bypass the restriction.

### 10.2 No Users Returned

Possible causes:

- The wrong target was selected.
- The target is not a domain controller.
- The authentication context is incorrect.
- The account cannot query domain user information.
- The target limits enumeration.

An empty result does not prove that no users exist.

### 10.3 RID Resolution Failure

Possible causes:

- The relevant RPC or SAMR operations are restricted.
- The account lacks the required access.
- Network connectivity is incomplete.
- The target does not expose the expected account authority.

Record the failure and investigate the permitted configuration.

### 10.4 Incorrect Domain Context

A local account and a domain account can share the same username.

Verify whether the intended identity is:

```text
LAB\labuser
```

or:

```text
WINLAB01\labuser
```

A mismatch can cause authentication or enumeration problems.

---

## 11. Security and Privacy Considerations

User enumeration can expose organizational identity information.

Treat enumeration results as sensitive assessment data.

Follow these principles:

1. Enumerate only authorized systems.
2. Do not collect unnecessary personal information.
3. Do not publish account inventories.
4. Do not use discovered usernames for password guessing.
5. Avoid exporting large user lists unless explicitly required.
6. Protect reports containing identity information.
7. Do not interpret a discovered account as evidence of a vulnerability by itself.

A professional assessment should explain why the information matters rather than simply listing usernames.

---

## 12. Practical Exercises

Complete these exercises in your authorized Windows lab.

### Exercise 1 — Domain User Enumeration

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users
```

Record the returned account information.

### Exercise 2 — Specific User Query

Choose an instructor-provided test account:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --users <known_lab_user>
```

Compare the result with Exercise 1.

### Exercise 3 — SID and RID Analysis

Given:

```text
S-1-5-21-111111111-222222222-333333333-1105
```

Identify:

- SID prefix.
- Account authority component.
- RID.

### Exercise 4 — RID Conceptual Analysis

Given:

```text
Administrator: 500
Guest:         501
krbtgt:        502
Domain Admins: 512
Domain Users:  513
```

Identify which entries represent accounts and which represent groups.

### Exercise 5 — Prepare a User Enumeration Report

Create a report with:

- Target hostname.
- Target IP.
- Domain name.
- Enumeration method.
- Returned account information.
- Relevant security observations.
- Limitations and access restrictions.

Redact unnecessary identity information before sharing the report.

---

## 13. Knowledge Check

**Question 1**

What does SID stand for?

A. Security Information Directory  
B. Security Identifier  
C. System Identity Database  
D. Service Identification Domain

**Question 2**

What does RID represent?

A. Relative Identifier  
B. Remote Identity Database  
C. Registry Information Directory  
D. Resource Internet Domain

**Question 3**

Which NetExec option enumerates domain users?

A. `--shares`  
B. `--users`  
C. `--sessions`  
D. `--disks`

**Question 4**

What is the commonly recognized RID of the built-in Administrator account?

A. 501  
B. 502  
C. 500  
D. 513

**Question 5**

Which RID commonly identifies the Domain Users group?

A. 500  
B. 501  
C. 512  
D. 513

**Question 6**

Does the same RID necessarily identify the same account across different domains?

A. Yes.  
B. No.

**Question 7**

What does `--rid-brute` do conceptually?

A. Changes account passwords.  
B. Resolves account identities through RID enumeration.  
C. Creates domain users.  
D. Disables user accounts.

---

## 14. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | SID means Security Identifier. |
| 2 | A | RID means Relative Identifier. |
| 3 | B | `--users` performs domain user enumeration. |
| 4 | C | RID 500 commonly identifies the built-in Administrator account. |
| 5 | D | RID 513 commonly identifies Domain Users. |
| 6 | B | A RID must be interpreted within its account authority. |
| 7 | B | RID enumeration resolves account and group identities. |

---

## 15. Key Takeaways

1. Windows uses SIDs to identify security principals.
2. A SID contains an account authority component and a RID.
3. A RID is not globally unique by itself.
4. Domain accounts and local accounts belong to different authorities.
5. NetExec uses `--users` for domain user enumeration.
6. NetExec supports RID-based enumeration through `--rid-brute`.
7. RID resolution may identify users and groups.
8. Enumeration results depend on permissions and target configuration.
9. User enumeration alone does not establish account compromise.
10. Identity information must be handled responsibly.

---

## 16. Next Lesson

**Lesson 46 — Group Enumeration Lab**

In the next lesson, we will examine Windows security groups and their relationship with user accounts.

Topics will include:

- Domain group enumeration.
- Local group enumeration.
- Group membership.
- Built-in Windows groups.
- Administrative group concepts.
- Interpreting group enumeration results.
- Documenting privilege-related findings.

---

## 17. References

1. NetExec Official Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec Official Wiki — Enumerate Domain Users  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/smb-protocol/enumeration/enumerate-domain-users.md

3. NetExec Official Wiki — Enumerate Users by RID  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/smb-protocol/enumeration/enumerate-users-by-bruteforcing-rid.md

4. NetExec Official Repository  
   https://github.com/Pennyw0rth/NetExec

5. Microsoft Learn — Security Identifiers  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers

---

**NetExec Master Academy**  
*Understand the Identity. Analyze the Structure. Assess Responsibly.*