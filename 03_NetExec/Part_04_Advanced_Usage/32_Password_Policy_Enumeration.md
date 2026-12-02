# Lesson 32 — Password Policy Enumeration

## 1. Overview

Password policies define the rules that govern how user passwords are created, maintained, and protected in Windows environments.

In Active Directory, password policies can control:

- Minimum password length
- Password complexity requirements
- Password history
- Minimum password age
- Maximum password age
- Account lockout thresholds
- Account lockout duration
- Lockout observation windows

Understanding these settings is an important part of an authorized security assessment.

NetExec provides an SMB enumeration option that retrieves the domain password policy.

This lesson explains how to use that option, interpret its output, and understand the security implications of different policy configurations.

> **Important:** This lesson focuses on reading and analyzing password policies. All practical exercises must be performed in an authorized lab.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of a Windows password policy.
2. Enumerate a domain password policy using NetExec.
3. Understand password complexity and password history.
4. Interpret minimum and maximum password age.
5. Understand account lockout settings.
6. Distinguish domain password policies from Fine-Grained Password Policies.
7. Identify potentially weak password policy configurations.
8. Document password policy findings in a security assessment.

---

## 3. Understanding Password Policies

A password policy is a collection of security settings that determines how passwords and account lockouts are managed.

In an Active Directory environment, the default domain password policy is generally configured through Group Policy.

Example:

```text
CORP.LOCAL
│
└── Default Domain Policy
    │
    ├── Password Policy
    │   ├── Minimum Password Length
    │   ├── Password Complexity
    │   ├── Password History
    │   ├── Minimum Password Age
    │   └── Maximum Password Age
    │
    └── Account Lockout Policy
        ├── Lockout Threshold
        ├── Lockout Duration
        └── Observation Window
```

These settings help administrators establish consistent authentication requirements.

However, a policy is only one part of account security. Password reuse, exposed credentials, MFA configuration, and authentication architecture also influence overall security.

---

## 4. Enumerating Domain Password Policies with NetExec

### 4.1 The `--pass-pol` Option

NetExec provides the following option:

```bash
--pass-pol
```

This option retrieves the domain password policy through SMB.

Basic syntax:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --pass-pol
```

Example:

```bash
nxc smb 192.0.2.10 -u lab_user -p '<lab_password>' --pass-pol
```

The address is an example documentation target. Replace it with an authorized lab system.

### 4.2 Understanding the Command

| Component | Description |
|---|---|
| `nxc` | NetExec executable |
| `smb` | Selects the SMB protocol |
| `<authorized_target>` | Authorized target or Domain Controller |
| `-u` | Username |
| `-p` | Password |
| `--pass-pol` | Retrieves domain password policy information |

### 4.3 Expected Information

The returned information can include:

- Domain name
- Minimum password length
- Password history length
- Maximum password age
- Minimum password age
- Password complexity flags
- Account lockout threshold
- Account lockout duration
- Lockout observation window
- Forced logoff information

The exact output depends on the domain configuration and NetExec version.

### 4.4 Anonymous Enumeration

Some environments may expose password policy information to anonymous SMB connections.

A controlled lab test can use:

```bash
nxc smb <authorized_target> -u '' -p '' --pass-pol
```

This does not guarantee successful enumeration.

Anonymous access is often restricted by Windows security settings and domain configuration.

Do not interpret a failed anonymous request as evidence that the domain has no password policy.

---

## 5. Minimum Password Length

Minimum password length determines the smallest number of characters permitted in a password.

Example:

```text
Minimum password length: 12
```

This indicates that passwords must contain at least 12 characters under the applicable policy.

### 5.1 Why Does It Matter?

Short passwords generally provide a smaller search space than longer passwords.

However, password length alone does not guarantee security.

A long password that is predictable or reused may still be vulnerable.

### 5.2 Security Assessment

When reviewing minimum password length, consider:

- Is the configured length appropriate?
- Are users encouraged to use unique passwords?
- Is MFA enabled?
- Are compromised passwords blocked?
- Are service accounts managed separately?

A policy should be evaluated as part of the broader authentication architecture.

---

## 6. Password Complexity

Password complexity controls whether passwords must satisfy specific character-category requirements.

Traditional Windows password complexity requirements consider categories such as:

1. Uppercase letters
2. Lowercase letters
3. Numbers
4. Special characters
5. Characters from other alphabetic systems

The Windows complexity requirement is not simply a rule requiring every password to contain all four common character categories.

### 6.1 Complexity Configuration

A simplified representation:

```text
Password Complexity: Enabled
```

or:

```text
Password Complexity: Disabled
```

The actual NetExec output may display password complexity as part of a group of password property flags.

### 6.2 Understanding Password Property Flags

NetExec interprets the domain's `pwdProperties` attribute and displays several policy flags.

The documented output includes:

| Flag | Meaning |
|---|---|
| Domain Password Complex | Password complexity requirement |
| Domain Password No Anon Change | Anonymous users cannot change passwords |
| Domain Password No Clear Change | Cleartext password change restriction |
| Domain Password Lockout Admins | Administrator lockout-related policy flag |
| Domain Password Store Cleartext | Store passwords using reversible encryption |
| Domain Refuse Password Change | Password change restriction flag |

These flags describe different password-related properties.

They should not all be interpreted as complexity settings.

### 6.3 Security Considerations

Review whether:

- Password complexity is enabled where required.
- Reversible password storage is disabled.
- Password changes are appropriately restricted.
- Password policies are consistent with organizational requirements.

Reversible password storage is particularly important because it weakens password protection and should generally remain disabled unless a documented compatibility requirement justifies it.

---

## 7. Password History

Password history controls how many previous passwords Windows remembers.

Example:

```text
Password history length: 24
```

This indicates that the system retains password history information to prevent users from immediately reusing previous passwords.

### 7.1 Why Is Password History Important?

Without password history restrictions, users may repeatedly reuse the same password.

For example:

```text
Password 1: ExamplePassword1
Password 2: ExamplePassword2
Password 3: ExamplePassword1
```

A suitable password history policy can prevent immediate reuse of previously used passwords.

### 7.2 Security Assessment

Review:

- Whether password history is enabled.
- How many previous passwords are remembered.
- Whether password changes are supported by a suitable policy.
- Whether password reuse is monitored through other security controls.

Password history should be considered together with password age and account security requirements.

---

## 8. Minimum and Maximum Password Age

Password age settings determine how long a password must or may remain unchanged.

### 8.1 Minimum Password Age

Minimum password age specifies the minimum period before a user can change a password again.

Example:

```text
Minimum password age: 1 day
```

This can prevent users from rapidly cycling through passwords to bypass password history restrictions.

### 8.2 Maximum Password Age

Maximum password age specifies how long a password may remain valid before a password change is required.

Example:

```text
Maximum password age: 90 days
```

This represents a traditional password expiration policy.

### 8.3 Important Modern Security Context

Frequent mandatory password changes are not automatically beneficial.

Current password security guidance generally favors:

- Long and unique passwords
- MFA
- Compromised-password detection
- Secure password storage
- Password changes when compromise is suspected

Password expiration requirements should be based on organizational policy and applicable security guidance.

---

## 9. Account Lockout Policy

Account lockout settings help protect accounts against repeated unsuccessful authentication attempts.

A domain lockout policy generally contains three important settings.

### 9.1 Account Lockout Threshold

The lockout threshold specifies how many failed authentication attempts are permitted before an account is locked.

Example:

```text
Account Lockout Threshold: 5
```

This means the configured threshold is five failed attempts.

A threshold of zero generally means that account lockout is disabled.

### 9.2 Account Lockout Duration

Lockout duration specifies how long an account remains locked before it can automatically become available again.

Example:

```text
Locked Account Duration: 30 minutes
```

Depending on the configuration, an administrator may also need to unlock the account.

### 9.3 Reset Account Lockout Counter

The observation window specifies how long Windows tracks unsuccessful attempts before resetting the failed-attempt counter.

Example:

```text
Reset Account Lockout Counter: 30 minutes
```

### 9.4 Example Policy

```text
Account Lockout Threshold: 5
Locked Account Duration: 30 minutes
Reset Account Lockout Counter: 30 minutes
```

This example describes a policy that locks an account after five failed attempts, keeps it locked for 30 minutes, and resets the failure counter after the configured observation window.

### 9.5 Security Trade-Offs

Account lockout policies involve balancing security and availability.

A very permissive threshold may allow repeated authentication attempts.

A very restrictive threshold may allow attackers to disrupt legitimate users by intentionally causing account lockouts.

A secure configuration should consider:

- Authentication monitoring
- MFA
- Smart lockout or equivalent protections where available
- Helpdesk recovery procedures
- Service account behavior
- Denial-of-service risks

---

## 10. Understanding Fine-Grained Password Policies

Active Directory supports Fine-Grained Password Policies (FGPP).

These policies allow administrators to apply different password and lockout settings to different users or groups.

### 10.1 Default Domain Password Policy

The default domain password policy provides the baseline password requirements for domain accounts that are not governed by a more specific applicable policy.

### 10.2 Fine-Grained Password Policies

A Fine-Grained Password Policy is represented by a Password Settings Object (PSO).

It can define:

- Minimum password length
- Password history
- Password complexity
- Minimum password age
- Maximum password age
- Lockout threshold
- Lockout duration
- Observation window

Example:

```text
CORP.LOCAL
│
├── Default Domain Password Policy
│
├── PSO: Administrators
│   ├── Minimum Length: 16
│   └── Lockout Threshold: 5
│
└── PSO: Service Accounts
    ├── Minimum Length: 24
    └── Custom Password Settings
```

The values above are illustrative only.

### 10.3 Why Does FGPP Matter?

A domain can have different password requirements for different groups of accounts.

For example:

- Administrative accounts may have stricter requirements.
- Service accounts may have dedicated password management rules.
- Certain privileged users may be assigned a separate policy.

Therefore, retrieving the default domain password policy does not necessarily reveal every effective password policy in the domain.

### 10.4 Important Distinction

NetExec's SMB `--pass-pol` option retrieves the domain password policy.

It should not be treated as a complete inventory of all Fine-Grained Password Policies or the effective policy applied to every individual account.

---

## 11. Interpreting NetExec Output

Consider the following illustrative output:

```text
Dumping password info for domain: CORP.LOCAL

Minimum password length: 12
Password history length: 24
Maximum password age: 90 days

Password Complexity Flags:
    Domain Password Complex: 1
    Domain Password No Anon Change: 1
    Domain Password No Clear Change: 1
    Domain Password Lockout Admins: 0
    Domain Password Store Cleartext: 0
    Domain Refuse Password Change: 0

Minimum password age: 1 day
Reset Account Lockout Counter: 30 minutes
Locked Account Duration: 30 minutes
Account Lockout Threshold: 5
```

This output is an educational example, not the result of a real scan.

### 11.1 Analysis

| Setting | Example Value | Interpretation |
|---|---:|---|
| Minimum password length | 12 | Passwords must meet a 12-character minimum |
| Password history length | 24 | Previous passwords are remembered |
| Maximum password age | 90 days | Traditional expiration interval |
| Password complexity | Enabled | Complexity requirement is active |
| Minimum password age | 1 day | Users must wait before changing again |
| Lockout threshold | 5 | Five failed attempts trigger lockout |
| Lockout duration | 30 minutes | Automatic lockout period |
| Observation window | 30 minutes | Failed-attempt counter reset period |
| Reversible encryption | Disabled | Reversible password storage is not enabled |

### 11.2 What Should Be Recorded?

For an assessment report, document:

1. Domain name.
2. Enumeration date and time.
3. NetExec version.
4. Minimum password length.
5. Password history.
6. Password complexity.
7. Password age settings.
8. Account lockout configuration.
9. Any relevant policy limitations.
10. Whether FGPP requires separate investigation.

---

## 12. Security Assessment Considerations

Password policy enumeration helps identify configuration weaknesses.

However, a single setting should not be treated as proof that an environment is secure or insecure.

### 12.1 Potential Findings

| Finding | Possible Security Impact |
|---|---|
| Very short minimum password length | Weak password resistance |
| Password complexity disabled | Reduced password composition requirements |
| Password history disabled | Password reuse may be easier |
| Reversible encryption enabled | Increased exposure of stored passwords |
| Lockout policy disabled | Repeated authentication attempts may be less restricted |
| Very high lockout threshold | More unsuccessful attempts may be allowed |
| Inconsistent FGPP configuration | Different accounts may have different protection levels |

### 12.2 Context Matters

A configuration must be evaluated according to:

- Organizational security requirements
- Account type
- MFA deployment
- Password management controls
- Service account dependencies
- Current Microsoft security guidance

Do not recommend arbitrary policy changes without considering operational impact.

---

## 13. Practical Enumeration Workflow

### Step 1 — Identify the SMB Target

```bash
nxc smb <authorized_target>
```

Confirm that the target is reachable.

### Step 2 — Authenticate

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>'
```

Verify the authentication result.

### Step 3 — Enumerate the Domain Password Policy

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --pass-pol
```

Record the returned settings.

### Step 4 — Analyze Password Requirements

Review:

- Minimum password length
- Password complexity
- Password history
- Password age

### Step 5 — Analyze Lockout Requirements

Review:

- Lockout threshold
- Lockout duration
- Observation window

### Step 6 — Identify Policy Scope

Determine whether the retrieved policy represents the default domain policy or whether the environment may use FGPP.

### Step 7 — Document Findings

Create a report containing:

```text
Password Policy Assessment
├── Domain Information
├── Minimum Password Length
├── Password Complexity
├── Password History
├── Password Age
├── Account Lockout Policy
├── Fine-Grained Policy Considerations
└── Security Recommendations
```

---

## 14. Practical Exercises

All exercises must be performed in your authorized Active Directory lab.

### Exercise 1 — Basic Password Policy Enumeration

Run:

```bash
nxc smb <authorized_target> -u <lab_username> -p '<lab_password>' --pass-pol
```

Tasks:

1. Identify the domain name.
2. Record the minimum password length.
3. Record password history.
4. Record password complexity.
5. Record maximum password age.

**Expected Result:** A documented summary of the domain password policy.

### Exercise 2 — Analyze Account Lockout Settings

Using the same output, identify:

1. Account lockout threshold.
2. Lockout duration.
3. Observation window.

Then explain how these three settings work together.

**Expected Result:** A short account lockout analysis.

### Exercise 3 — Review Password Complexity Flags

Identify the six password property flags displayed by NetExec.

Tasks:

1. Record each flag.
2. Identify which flag represents password complexity.
3. Identify which flag represents reversible password storage.
4. Explain why these flags represent different security properties.

**Expected Result:** A password property flag reference table.

### Exercise 4 — Evaluate an Example Policy

Analyze this fictional policy:

```text
Minimum password length: 8
Password history length: 2
Maximum password age: 180 days
Minimum password age: 0 days
Password complexity: Disabled

Account Lockout Threshold: 0
Locked Account Duration: 0
Reset Account Lockout Counter: 0
```

Tasks:

1. Identify potentially weak settings.
2. Explain the impact of disabling account lockout.
3. Explain why password history matters.
4. Propose improvements based on an appropriate security standard.

**Expected Result:** A short policy assessment with recommendations.

### Exercise 5 — Write a Password Policy Report

Perform the enumeration against your lab domain.

Create a report containing:

- Domain name
- Minimum password length
- Password history
- Complexity status
- Minimum and maximum password age
- Lockout threshold
- Lockout duration
- Observation window
- Potential weaknesses
- Recommendations

**Expected Result:** A structured password policy assessment report.

---

## 15. Knowledge Check

**Question 1**

Which NetExec option retrieves the domain password policy through SMB?

A. `--users`  
B. `--pass-pol`  
C. `--groups`  
D. `--shares`

**Question 2**

What does minimum password length define?

A. Maximum password age  
B. Minimum number of password characters  
C. Number of failed login attempts  
D. Password history size

**Question 3**

What does password history prevent?

A. Password expiration  
B. Immediate reuse of previously used passwords  
C. Account creation  
D. Domain authentication

**Question 4**

What does account lockout threshold define?

A. Number of previous passwords  
B. Number of failed attempts before account lockout  
C. Password minimum length  
D. Maximum password age

**Question 5**

What does the observation window control?

A. How long Windows tracks failed attempts before resetting the counter  
B. How long a password remains valid  
C. How long an account exists  
D. How long an SMB connection remains open

**Question 6**

What is a Fine-Grained Password Policy?

A. A policy that applies only to SMB shares  
B. A policy object that allows different password settings for selected users or groups  
C. A local firewall policy  
D. A DNS security setting

**Question 7**

Does `--pass-pol` provide a complete inventory of every effective Fine-Grained Password Policy?

A. Yes  
B. No

---

## 16. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B — `--pass-pol` |
| 2 | B — Minimum number of password characters |
| 3 | B — Prevents immediate password reuse |
| 4 | B — Failed attempts before account lockout |
| 5 | A — Failed-attempt observation period |
| 6 | B — Policy object for selected users or groups |
| 7 | B — No |

---

## 17. Key Takeaways

- Password policies define important authentication requirements in Windows environments.
- NetExec uses `--pass-pol` to retrieve domain password policy information through SMB.
- Minimum password length defines the minimum number of characters.
- Password history helps prevent immediate password reuse.
- Password age settings control when passwords may or must be changed.
- Account lockout threshold, duration, and observation window work together.
- Password property flags describe different security-related settings.
- Reversible password storage should generally remain disabled.
- Fine-Grained Password Policies allow different requirements for selected accounts or groups.
- The default domain password policy is not necessarily the effective policy for every account.
- Enumeration results must be interpreted in their organizational and technical context.

---

## 18. Next Lesson

**Lesson 33 — LDAP Enumeration Workflows**

In the next lesson, we will bring together the LDAP capabilities introduced earlier and build structured Active Directory enumeration workflows.

Topics will include:

- LDAP connection and authentication
- Domain information discovery
- User and group queries
- Organizational Units
- Directory attributes
- LDAP filters
- Practical enumeration workflows

---

## 19. References

1. NetExec Wiki — Enumerate Domain Password Policy  
   https://www.netexec.wiki/smb-protocol/enumeration/enumerate-domain-password-policy-1

2. NetExec Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

3. NetExec Source Code — LDAP Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

4. Microsoft Learn — Password Policy  
   https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-policy

5. Microsoft Learn — Account Lockout Policy  
   https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-policy

6. Microsoft Learn — Fine-Grained Password Policies  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/fine-grained-password-policies

---

**NetExec Master Academy**  
*Advanced Network Enumeration and Security Assessment*

**Part 04 — Advanced Usage**  
**Lesson 32 — Password Policy Enumeration**