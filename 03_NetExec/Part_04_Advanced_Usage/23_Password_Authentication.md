# 23. Password Authentication

## NetExec Master Academy
**Part 04 — Advanced Usage**

---

## 1. Overview

Password authentication is one of the most common authentication methods used by NetExec.

It allows an authorized security assessor to determine whether a supplied username and password combination can authenticate to a target system through a supported network protocol.

NetExec supports password authentication through:

- Individual usernames and passwords.
- Multiple username and password values.
- Username and password files.
- Domain and local authentication contexts.
- Stored credentials retrieved from its database.
- Controlled credential-pair testing.

Understanding how NetExec processes these inputs is essential. Incorrect assumptions about credential combinations can produce misleading results or unnecessary authentication attempts.

This lesson focuses on password-based authentication and controlled testing in authorized environments.

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Understand password authentication in NetExec.
2. Perform a basic authentication check.
3. Interpret successful and unsuccessful authentication results.
4. Understand how multiple credential values are processed.
5. Distinguish credential combinations from password spraying.
6. Understand the purpose of `--no-bruteforce`.
7. Recognize the purpose and limitations of `--continue-on-success`.
8. Understand authentication throttling with `--jitter`.
9. Identify common password authentication problems.
10. Apply safe password-testing practices.

## 3. Password Authentication Fundamentals

Password authentication verifies whether an account can authenticate using a supplied password.

The general NetExec syntax is:

```bash
nxc <protocol> <target(s)> -u <username> -p <password>
```

For example:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

The command contains four important elements:

| Element | Description |
|---|---|
| Protocol | Authentication protocol |
| Target | Authorized destination |
| Username | Account being tested |
| Password | Password supplied for authentication |

NetExec attempts authentication through the selected protocol.

The result depends on several factors:

- Whether the username exists.
- Whether the password is correct.
- Whether the account is enabled.
- Whether the account is permitted to authenticate through the selected protocol.
- Whether the target is reachable.
- Whether network or security policies block authentication.

A failed authentication does not necessarily mean that the password itself is incorrect.

## 4. Basic Password Authentication

### 4.1 SMB Authentication

SMB is commonly used for Windows authentication checks.

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

NetExec attempts to authenticate to the SMB service.

### 4.2 WinRM Authentication

WinRM supports password-based authentication:

```bash
nxc winrm <authorized_target> -u <lab_username> -p '<lab_password>'
```

A successful WinRM authentication can indicate that the account has access to the remote management service.

The actual permissions available to the account depend on the target's configuration.

### 4.3 MSSQL Authentication

NetExec also supports password authentication against Microsoft SQL Server:

```bash
nxc mssql <authorized_target> -u <lab_username> -p '<lab_password>'
```

MSSQL authentication can involve different authentication contexts and server configurations.

A successful database login does not automatically mean that the account has administrative privileges within SQL Server.

### 4.4 Protocol Differences

The same username and password may produce different results across protocols.

| Protocol | Typical service | Authentication context |
|---|---|---|
| SMB | Windows file sharing | Local or domain account |
| WinRM | Windows remote management | Account permitted to access WinRM |
| MSSQL | SQL Server | SQL or Windows authentication |
| SSH | Secure remote shell | System account |
| RDP | Remote Desktop | Windows account permitted to log in |

Always interpret authentication results in relation to the selected protocol.

## 5. Understanding Authentication Results

NetExec provides structured output to help interpret authentication attempts.

Consider these simplified examples.

### 5.1 Successful Authentication

```text
SMB  192.168.56.10  445  DC01  [+] LAB\analyst:<password>
```

The `+` indicator represents a successful authentication result.

The output also identifies the account context and target information.

### 5.2 Failed Authentication

```text
SMB  192.168.56.10  445  DC01  [-] LAB\analyst:<password>
```

The `-` indicator represents a failed authentication attempt.

Possible reasons include:

- Incorrect password.
- Incorrect username.
- Disabled account.
- Account restrictions.
- Authentication policy restrictions.

### 5.3 Valid Password but Authentication Failure

NetExec's SMB authentication documentation also describes a distinct result where the supplied password is valid but authentication cannot complete normally.

This can be represented by a different output color.

For example, an account may require a password change or be subject to another account-state restriction.

Do not interpret every unsuccessful authentication as proof that the password is incorrect.

### 5.4 The `Pwn3d!` Indicator

A successful authentication may include:

```text
(Pwn3d!)
```

This indicates that NetExec identified a level of access associated with code execution or elevated privileges for the selected protocol.

The exact meaning depends on the protocol.

For example:

- SMB: commonly indicates local administrative access.
- WinRM: indicates the ability to execute commands through the service.
- SSH: may indicate a root login.
- LDAP: the documentation uses protocol-specific privilege indicators.

**Important:** A successful login without `Pwn3d!` can still be useful. Authentication success and administrative privileges are different results.

## 6. Multiple Credential Values

NetExec can accept multiple usernames or passwords.

This behavior is important because different input combinations can produce different authentication workflows.

### 6.1 Multiple Password Values

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <password_1> <password_2>
```

This supplies one username and multiple password values.

NetExec can process the supplied password values as authentication candidates.

### 6.2 Multiple Usernames

Example:

```bash
nxc smb <authorized_target> -u <username_1> <username_2> -p <lab_password>
```

This supplies multiple usernames with one password value.

### 6.3 Credential Files

NetExec can read credential values from files.

Example username file:

```text
lab_user_01
lab_user_02
lab_user_03
```

Example password file:

```text
<lab_password_01>
<lab_password_02>
```

Example command:

```bash
nxc smb <authorized_target> -u ./users.txt -p ./passwords.txt
```

When files are supplied, the way NetExec processes the combinations becomes particularly important.

## 7. Credential Combination Modes

NetExec provides options that affect how username and password values are combined.

Two important concepts are:

- Brute-force-style combination testing.
- Non-brute-force credential pairing.

These modes should not be confused.

### 7.1 Default Combination Behavior

When multiple usernames and passwords are supplied, NetExec can test combinations across the provided values.

For example:

```text
Usernames:
user1
user2

Passwords:
pass1
pass2
```

The combination set can be represented as:

| Username | Password |
|---|---|
| user1 | pass1 |
| user1 | pass2 |
| user2 | pass1 |
| user2 | pass2 |

This is a combination-based approach.

In an authorized lab, understanding this behavior helps explain why a command may generate more authentication attempts than expected.

### 7.2 The `--no-bruteforce` Argument

NetExec provides `--no-bruteforce` to avoid testing every possible username/password combination when using credential files.

For example:

```bash
nxc smb <authorized_target> -u ./users.txt -p ./passwords.txt --no-bruteforce
```

Consider paired input data:

```text
Username file:
user1
user2

Password file:
pass1
pass2
```

With `--no-bruteforce`, the intended pairing is:

| Username | Password |
|---|---|
| user1 | pass1 |
| user2 | pass2 |

This is useful when a dataset already contains corresponding username and password entries.

**Important:** The two files must have the intended matching order. Incorrect ordering can associate a username with the wrong password.

### 7.3 When to Use Each Mode

| Situation | Relevant behavior |
|---|---|
| One username and one password | Basic authentication |
| Multiple values requiring combination testing | Default combination behavior |
| Existing username/password pairs | `--no-bruteforce` |
| Stored credentials | `-id` |

For this academy, all combination testing should remain restricted to small, explicitly authorized lab datasets.

## 8. Password Spraying and Brute Force

Password spraying and brute force are related but different testing approaches.

### 8.1 Brute Force

Brute force generally tests multiple password candidates against an account or accounts.

Conceptually:

```text
Account: user1

Password candidates:
pass1
pass2
pass3
```

The objective is to determine whether one of the supplied passwords authenticates successfully.

### 8.2 Password Spraying

Password spraying generally tests a limited password candidate against multiple accounts.

Conceptually:

```text
Password candidate:
<lab_password>

Accounts:
user1
user2
user3
```

The objective is to evaluate whether the selected password is used by any of the authorized accounts.

### 8.3 Key Differences

| Feature | Brute Force | Password Spraying |
|---|---|---|
| Main variable | Many passwords | Many accounts |
| Typical input | Password candidates | Username list |
| Authentication volume | Can become high | Depends on account count and testing scope |
| Main risk | Account lockout | Account lockout and security alerts |

Both techniques can generate authentication events and trigger defensive controls.

They must only be conducted under an approved testing plan.

## 9. The `--continue-on-success` Argument

NetExec provides the `--continue-on-success` argument.

By default, certain credential-testing workflows stop after a successful login is found.

The option changes that behavior by allowing the process to continue after a successful authentication.

Example syntax from the credential documentation:

```bash
nxc <protocol> <authorized_target> -u <lab_username> -p '<lab_password>' --continue-on-success
```

This option is particularly relevant when working with controlled credential datasets.

### Important Limitation

The NetExec documentation states that `--continue-on-success` is incompatible with command execution.

Do not assume that authentication testing and command execution can always be combined.

Use the option only when the assessment scope explicitly requires continued authentication-result collection.

## 10. Authentication Throttling

Authentication attempts can affect both the target system and the surrounding environment.

Potential consequences include:

- Account lockouts.
- Security alerts.
- Authentication service load.
- Network monitoring events.
- Temporary access restrictions.

NetExec provides `--jitter` to introduce randomized delays between authentication attempts.

### 10.1 Basic Syntax

```bash
nxc <protocol> <authorized_target> --jitter 3 -u <lab_username> -p '<lab_password>'
```

### 10.2 Randomized Interval

The documentation also describes interval-based syntax:

```bash
nxc <protocol> <authorized_target> --jitter 2-5 -u <lab_username> -p '<lab_password>'
```

This specifies a randomized delay interval.

A fixed interval can also be represented by equal bounds:

```bash
nxc <protocol> <authorized_target> --jitter 4-4 -u <lab_username> -p '<lab_password>'
```

### 10.3 Important Considerations

The NetExec documentation notes that authentication throttling operates on a per-host basis.

This matters when an assessment involves multiple targets.

Throttling is not a replacement for an approved testing rate, account-lockout policy, or monitoring plan.

Do not use randomized delays to evade defensive monitoring.

## 11. Common Password Authentication Problems

### 11.1 Incorrect Password

Possible cause:

- Typographical error.
- Incorrect credential source.
- Password changed after collection.

Recommended checks:

- Verify the authorized lab credentials.
- Check quoting and shell interpretation.
- Confirm that the account is enabled.

### 11.2 Incorrect Domain Context

A valid username and password may fail when supplied with the wrong domain context.

Review:

- Domain name.
- Username format.
- Whether the account is local or domain-based.
- The selected authentication option.

### 11.3 Account Restrictions

Authentication can fail because of:

- Account expiration.
- Disabled account.
- Password expiration.
- Required password change.
- Logon restrictions.
- Account lockout.

### 11.4 Protocol Restrictions

An account may authenticate through one protocol but not another.

For example, an account may be permitted to access SMB but not WinRM.

Always verify the service and account permissions separately.

### 11.5 Shell Interpretation

Special characters may be interpreted by the shell.

Use appropriate quoting:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Do not expose real passwords in shared terminal recordings or command logs.

## 12. Practical Exercises

All exercises must be performed in an isolated, authorized lab.

### Exercise 1 — Single Password Authentication

Construct an SMB authentication command using:

```text
Target: <authorized_target>
Username: <lab_username>
Password: <lab_password>
```

**Goal:** Understand basic password authentication.

### Exercise 2 — Interpret Authentication Output

Study the following simplified results:

```text
[+] LAB\analyst:<password>
[-] LAB\operator:<password>
```

Identify:

- Which authentication attempt succeeded?
- Which authentication attempt failed?
- Does the successful result automatically prove administrative access?

**Goal:** Interpret authentication results accurately.

### Exercise 3 — Credential File Structure

Create two small files:

```text
users.txt
passwords.txt
```

Populate them with synthetic lab credentials.

**Goal:** Understand how NetExec accepts credential files.

Do not test these files against systems outside the authorized lab.

### Exercise 4 — Credential Pairing

Create two matching datasets:

```text
users.txt:
lab_user_01
lab_user_02
```

```text
passwords.txt:
<lab_password_01>
<lab_password_02>
```

Inspect the behavior associated with `--no-bruteforce`.

**Goal:** Understand paired credential processing.

### Exercise 5 — Authentication Context

Compare these two command structures:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' -d <lab_domain>
```

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --local-auth
```

Explain the difference between their authentication contexts.

### Exercise 6 — Authentication Planning

Write a short assessment plan containing:

- Authorized target.
- Selected protocol.
- Approved test account.
- Approved credential source.
- Maximum permitted authentication attempts.
- Account-lockout considerations.
- Logging and reporting requirements.

**Goal:** Understand that authentication testing requires operational planning, not just command execution.

## 13. Knowledge Check

**Question 1**

What is the primary purpose of password authentication?

A. Discover network routes.  
B. Verify whether supplied credentials can authenticate.  
C. Enumerate open ports.  
D. Create a new user.

**Question 2**

Which argument supplies a plaintext password?

A. `-u`  
B. `-H`  
C. `-p`  
D. `-id`

**Question 3**

What does `--no-bruteforce` do when using username and password files?

A. Disables authentication.  
B. Avoids testing every possible username/password combination.  
C. Changes the target protocol.  
D. Deletes stored credentials.

**Question 4**

What is the primary difference between password spraying and brute force?

A. They are identical.  
B. Spraying generally tests a limited password across accounts; brute force tests multiple password candidates.  
C. Brute force only works with SMB.  
D. Spraying does not use authentication.

**Question 5**

What does `--continue-on-success` change?

A. It changes the target IP.  
B. It allows authentication testing to continue after a successful login.  
C. It disables credential storage.  
D. It changes the password.

**Question 6**

What is the purpose of `--jitter`?

A. Introduce delays between authentication attempts.  
B. Change the username.  
C. Enable hash authentication.  
D. Disable logging.

**Question 7**

Does a successful SMB authentication automatically mean that the account has administrative privileges?

A. Yes.  
B. No.

**Question 8**

Why might valid credentials fail on WinRM but succeed on SMB?

A. All protocols use identical permissions.  
B. The account may have different access permissions or restrictions for each service.  
C. NetExec cannot use passwords with WinRM.  
D. SMB does not require authentication.

**Question 9**

What does `Pwn3d!` generally indicate?

A. A DNS resolution failure.  
B. A protocol-specific indication of elevated access or code-execution capability.  
C. An incorrect password.  
D. A missing target.

**Question 10**

Why should authentication testing be planned carefully?

A. It can trigger account lockouts and security alerts.  
B. It always disables the target.  
C. It removes account permissions.  
D. It automatically changes passwords.

## 14. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Password authentication checks whether supplied credentials can authenticate. |
| 2 | C | `-p` supplies a plaintext password. |
| 3 | B | It avoids the default combination-testing behavior for file-based credential input. |
| 4 | B | Spraying and brute force differ in how password candidates and accounts are tested. |
| 5 | B | It allows testing to continue after successful authentication. |
| 6 | A | It introduces delays between authentication attempts. |
| 7 | B | Authentication success does not automatically establish administrative privileges. |
| 8 | B | Protocol-specific permissions and restrictions can differ. |
| 9 | B | The meaning is protocol-dependent and indicates elevated access or execution capability. |
| 10 | A | Authentication activity can trigger defensive controls and account lockouts. |

## 15. Key Takeaways

- NetExec supports password authentication across multiple protocols.
- The `-p` argument supplies plaintext passwords.
- Authentication results must be interpreted in context.
- A successful login does not automatically mean administrative access.
- Multiple credential values can produce different authentication workflows.
- `--no-bruteforce` avoids testing every possible combination when using credential files.
- Password spraying and brute force are different techniques.
- `--continue-on-success` changes the behavior after successful authentication.
- `--jitter` introduces delays between authentication attempts.
- Authentication testing must respect account-lockout policies and approved testing limits.

## 16. Next Lesson

**Lesson 24 — Hash Authentication**

In the next lesson, we will examine hash-based authentication, including NTLM hashes, LM:NT formatting, the `-H` argument, and the differences between plaintext password and hash-based authentication.

---

## 17. References

1. [NetExec Wiki — Using Credentials](https://www.netexec.wiki/getting-started/using-credentials)
2. [NetExec Wiki — SMB Authentication](https://www.netexec.wiki/smb-protocol/authentication)
3. [NetExec Wiki — Checking Credentials (Local)](https://www.netexec.wiki/smb-protocol/authentication/checking-credentials-local)
4. [NetExec Wiki — WinRM Authentication](https://www.netexec.wiki/winrm-protocol/authentication)
5. [NetExec Official Repository](https://github.com/Pennyw0rth/NetExec)

---

**NetExec Master Academy**  
*Advanced Network Security Assessment & Enumeration*  
**Part 04 — Advanced Usage**  
**Lesson 23 — Password Authentication**