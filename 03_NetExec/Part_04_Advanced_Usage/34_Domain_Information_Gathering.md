# 34. Domain Information Gathering

**Academy:** NetExec Master Academy  
**Part:** 04 — Advanced Usage  
**Lesson:** 34 — Domain Information Gathering  
**Difficulty:** Advanced  
**Primary Protocol:** LDAP  
**Tool:** NetExec (`nxc`)

---

## 1. Overview

Domain Information Gathering is the process of collecting information about an Active Directory domain, its Domain Controllers, domain identifiers, DNS infrastructure, and trust relationships.

In an enterprise environment, Active Directory may contain multiple domains, organizational units, computers, users, and domain controllers. Understanding how these components relate to each other is essential for building an accurate picture of the directory environment.

NetExec provides LDAP enumeration capabilities that help identify important domain infrastructure.

This lesson focuses on:

- Identifying Active Directory domains.
- Understanding domain names and naming conventions.
- Understanding Domain SIDs.
- Discovering Domain Controllers.
- Understanding DNS-based Domain Controller discovery.
- Enumerating domain trust relationships.
- Interpreting trust direction and trust attributes.
- Combining domain information into a structured assessment.

All commands in this lesson are intended for authorized environments and controlled laboratories.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the relationship between a domain name, NetBIOS name, and Distinguished Name.
2. Understand the structure and importance of a Domain SID.
3. Identify Domain Controllers using LDAP enumeration.
4. Explain how DNS SRV records help locate Domain Controllers.
5. Use NetExec's `--dc-list` option.
6. Understand the basic structure of Active Directory trust relationships.
7. Interpret inbound, outbound, and bidirectional trust directions.
8. Recognize common domain discovery and DNS resolution problems.
9. Build a structured domain information gathering workflow.

---

## 3. Understanding Active Directory Domain Information

Before using NetExec, it is important to understand the information that describes an Active Directory domain.

### 3.1 Domain Name

An Active Directory domain commonly uses a DNS-style name.

Example:

```text
corp.example.local
```

This domain can contain multiple organizational units, users, groups, computers, and servers.

The domain name is used in several directory and authentication operations.

### 3.2 NetBIOS Domain Name

Active Directory environments may also have a shorter NetBIOS domain name.

Example:

```text
DNS Domain:      corp.example.local
NetBIOS Domain:  CORP
```

These names identify the same domain but serve different naming and compatibility purposes.

A user may therefore appear in a format such as:

```text
CORP\administrator
```

Or:

```text
administrator@corp.example.local
```

### 3.3 Distinguished Name (DN)

A Distinguished Name identifies an object within the LDAP directory hierarchy.

Example:

```text
DC=corp,DC=example,DC=local
```

This represents the domain naming context.

An organizational unit may have a DN such as:

```text
OU=IT,DC=corp,DC=example,DC=local
```

The DN provides the directory path to an object.

### 3.4 Naming Convention Comparison

| Identifier | Example | Purpose |
|---|---|---|
| DNS Domain | corp.example.local | DNS and domain naming |
| NetBIOS Domain | CORP | Legacy-compatible domain identification |
| Distinguished Name | DC=corp,DC=example,DC=local | LDAP directory hierarchy |
| User Principal Name | user@corp.example.local | User logon identity |

These identifiers are related, but they are not interchangeable.

---

## 4. Understanding Domain SID

### 4.1 What Is a SID?

A Security Identifier (SID) is a unique identifier assigned to a security principal or security group in Windows environments.

SIDs are used by Windows security mechanisms to identify accounts and control access to resources.

A SID commonly looks like this:

```text
S-1-5-21-1111111111-2222222222-3333333333-500
```

A SID contains several components:

| Component | Meaning |
|---|---|
| S | Identifies the value as a SID |
| 1 | SID revision |
| 5 | Identifier authority |
| 21 | Domain or local account authority |
| Remaining values | Identifier subauthorities |
| Final value | Relative Identifier (RID) |

### 4.2 Domain SID and RID

A Domain SID identifies the domain's security authority.

Individual accounts and groups within that domain have their own RIDs.

Example:

```text
Domain SID:
S-1-5-21-1111111111-2222222222-3333333333

Administrator:
S-1-5-21-1111111111-2222222222-3333333333-500

Domain Users:
S-1-5-21-1111111111-2222222222-3333333333-513
```

The domain SID is shared by domain security principals, while the RID distinguishes individual objects.

### 4.3 Common Domain RIDs

| RID | Common Object |
|---:|---|
| 500 | Built-in domain Administrator account |
| 501 | Built-in domain Guest account |
| 502 | krbtgt account |
| 512 | Domain Admins |
| 513 | Domain Users |
| 514 | Domain Guests |
| 515 | Domain Computers |
| 516 | Domain Controllers |
| 517 | Cert Publishers |
| 518 | Schema Admins |
| 519 | Enterprise Admins |
| 520 | Group Policy Creator Owners |

These are well-known RID assignments. Actual account names can be renamed, but the underlying SID remains the important identifier.

### 4.4 Why Domain SID Matters

Domain SID information helps administrators and security professionals:

- Identify the domain security authority.
- Distinguish domain accounts from accounts belonging to another domain.
- Understand the relationship between domain objects and their RIDs.
- Interpret security identifiers found in Windows access-control information.
- Understand domain-level group membership and security boundaries.

A Domain SID is not a password or authentication secret.

---

## 5. Domain Controller Discovery

### 5.1 What Is a Domain Controller?

A Domain Controller (DC) is a server that provides Active Directory domain services.

Domain Controllers are responsible for important operations such as:

- Processing domain authentication requests.
- Providing LDAP directory services.
- Maintaining Active Directory directory data.
- Participating in replication.
- Supporting Kerberos authentication.
- Providing domain-related DNS services when configured.

A domain can have multiple Domain Controllers.

Example:

```text
corp.example.local

DC01.corp.example.local
DC02.corp.example.local
DC03.corp.example.local
```

Each server may provide domain services, but their operational roles and configurations can differ.

### 5.2 Why Discover Domain Controllers?

Identifying Domain Controllers helps build an infrastructure inventory.

It allows you to understand:

- Which servers provide domain services.
- Which DNS names belong to domain infrastructure.
- Whether multiple DCs are available.
- Which server should be used for a controlled LDAP assessment.
- Whether DNS resolution is functioning correctly.

### 5.3 Domain Controller Identification Through LDAP

NetExec can identify Domain Controller computer accounts through LDAP attributes.

One important attribute is:

```text
primaryGroupID
```

The commonly used Domain Controllers group RID is:

```text
516
```

The computer accounts associated with this primary group can be used to identify Domain Controllers.

NetExec's current LDAP implementation uses this relationship when performing DC discovery.

---

## 6. DNS-Based Domain Controller Discovery

Active Directory uses DNS to help clients locate domain services.

DNS is therefore an important part of domain information gathering.

### 6.1 DNS A Records

An A record maps a hostname to an IPv4 address.

Example:

```text
DC01.corp.example.local -> 192.0.2.10
```

### 6.2 DNS AAAA Records

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
DC01.corp.example.local -> 2001:db8::10
```

### 6.3 DNS SRV Records

A Service (SRV) record identifies the hostname and port of a service.

Active Directory uses SRV records to advertise services such as LDAP and Kerberos.

An important Domain Controller discovery record is:

```text
_ldap._tcp.dc._msdcs.corp.example.local
```

This record identifies LDAP services offered by Domain Controllers.

Another example is:

```text
_kerberos._tcp.corp.example.local
```

This record identifies Kerberos services.

### 6.4 Why SRV Records Matter

A client does not need to know every Domain Controller hostname in advance.

It can query DNS for the appropriate service records and discover available servers.

The general discovery process looks like this:

```text
Active Directory Client
        |
        v
DNS SRV Query
        |
        v
Domain Controller Service Records
        |
        v
Domain Controller Hostnames
        |
        v
Hostname Resolution
        |
        v
Domain Controller IP Addresses
```

DNS failures can therefore affect domain discovery even when LDAP services are operational.

---

## 7. Using NetExec to Discover Domain Controllers

NetExec provides the `--dc-list` option for LDAP-based Domain Controller discovery.

### 7.1 Basic Command

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dc-list
```

Example:

```bash
nxc ldap 192.0.2.10 -u labuser -p 'LabPassword123!' --dc-list
```

The example uses a documentation-only address and fictional credentials.

### 7.2 Specifying a DNS Server

NetExec supports selecting a DNS server for DNS-based discovery.

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dns-server <dns_server_ip> --dc-list
```

Example:

```bash
nxc ldap 192.0.2.10 -u labuser -p 'LabPassword123!' --dns-server 192.0.2.53 --dc-list
```

This can be useful when the assessment environment has a dedicated internal DNS server.

### 7.3 DNS Timeout

A DNS timeout can be configured when network conditions require it.

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dns-timeout 5 --dc-list
```

The appropriate timeout depends on the environment.

### 7.4 DNS over TCP

NetExec also supports the DNS TCP option.

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dns-tcp --dc-list
```

DNS normally uses UDP for many queries, but TCP may be necessary in certain network configurations.

### 7.5 Understanding the Output

A successful discovery may identify:

```text
DC01.corp.example.local = 192.0.2.10
DC02.corp.example.local = 192.0.2.11
```

The exact output depends on the NetExec version and environment.

The important information is:

- Domain Controller hostname.
- Resolved IP address.
- Whether DNS resolution succeeded.
- Whether multiple Domain Controllers were identified.

---

## 8. Understanding Domain Trust Relationships

### 8.1 What Is a Domain Trust?

A domain trust is a relationship between Active Directory domains that allows authentication relationships to be established across domain boundaries.

For example:

```text
corp.example.local
        |
        | Trust
        |
research.example.local
```

Trust relationships do not mean that the two domains are identical.

Each domain maintains its own directory objects and security configuration.

### 8.2 Why Trust Relationships Matter

Trust relationships help organizations support:

- Access to resources across domains.
- Shared infrastructure.
- Multi-domain enterprise environments.
- Cross-domain authentication.
- Organizational or forest-level integration.

For security assessments, understanding trust relationships helps identify the boundaries between domains.

### 8.3 Trust Direction

Trust direction describes which domain accepts authentication from the other domain.

Consider two domains:

```text
Domain A
Domain B
```

The direction is interpreted from the perspective of the domain whose trust object is being examined.

| Direction | Meaning |
|---|---|
| Inbound | The current domain accepts authentication from the trusted domain |
| Outbound | The current domain allows its users to authenticate to the trusted domain |
| Bidirectional | Both domains accept authentication relationships with each other |
| Disabled | The trust is not active |

The direction should always be interpreted in its domain context. Do not assume that inbound and outbound refer to the same perspective when examining both sides of a trust.

### 8.4 Trust Type

Active Directory trust information includes a trust type.

Common values include:

| Value | Description |
|---:|---|
| 1 | Windows NT |
| 2 | Active Directory |
| 3 | Kerberos |
| 4 | Unknown |
| 5 | Azure Active Directory |

The exact types and behavior depend on the environment and implementation.

### 8.5 Trust Attributes

Trust attributes provide additional information about a trust relationship.

Examples include:

| Attribute Flag | Meaning |
|---:|---|
| 0x1 | Non-Transitive |
| 0x2 | Uplevel-Only |
| 0x4 | Quarantined Domain |
| 0x8 | Forest Transitive |
| 0x10 | Cross Organization |
| 0x20 | Within Forest |
| 0x40 | Treat as External |
| 0x80 | Uses RC4 Encryption |
| 0x200 | Cross Organization No TGT Delegation |
| 0x800 | Cross Organization Enable TGT Delegation |
| 0x2000 | PAM Trust |

These values are flags. Multiple flags can be present at the same time.

For example:

```text
0x20 | 0x8
```

This means more than one trust attribute is enabled.

A trust attribute should not be interpreted as a complete security assessment by itself.

---

## 9. Enumerating Domain Controllers and Trusts with NetExec

### 9.1 The --dc-list Option

The current NetExec LDAP implementation includes trust enumeration in the `--dc-list` workflow.

This is an important distinction: the older standalone trust enumeration documentation indicates that the functionality moved to `--dc-list`.

Command:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dc-list
```

The operation can provide information about:

1. Domain Controllers in the current domain.
2. Trusted domain entries.
3. Trust direction.
4. Trust type.
5. Trust attributes.
6. Domain Controllers discoverable through DNS in trusted Active Directory domains.

### 9.2 Understanding Trust Enumeration Output

A conceptual example:

```text
Enumerating Domain Controllers in current domain...

DC01.corp.example.local = 192.0.2.10

Enumerating Trusted Domains...

Processing trusted domain:
research.example.local

Trust type: Active Directory
Direction: Bidirectional
Trust Attributes: Within Forest

Found DC in trusted domain:
DC01.research.example.local
```

This is an illustrative output, not a guaranteed literal NetExec response.

### 9.3 What Should Be Recorded?

When documenting trust information, record:

- Current domain.
- Trusted domain name.
- NetBIOS name, if available.
- Trust direction.
- Trust type.
- Trust attributes.
- Whether trusted-domain DNS discovery succeeded.
- Discovered Domain Controller hostnames.

This produces a structured view of the domain environment.

---

## 10. Domain Trust vs. Local Group Membership

These two concepts are different and should not be confused.

### Domain Trust

A relationship between two domains.

Example:

```text
corp.example.local
        |
        | Trust
        |
research.example.local
```

### Local Group Membership

A user or group belonging to a local security group on a specific computer.

Example:

```text
WORKSTATION01
    |
    +-- Administrators
            |
            +-- CORP\IT-Admins
```

A domain trust does not automatically make every user from one domain an administrator in another domain.

Likewise, local group membership does not establish a domain trust.

Understanding this distinction is important when interpreting enumeration results.

---

## 11. Common Domain Discovery Problems

### 11.1 DNS Resolution Failure

Possible symptoms:

```text
NXDOMAIN
Connection timed out
No nameservers available
```

Potential causes:

- Incorrect DNS server.
- Missing DNS records.
- Network connectivity problems.
- Firewall restrictions.
- Incorrect domain configuration.

### 11.2 Domain Controller Hostname Cannot Be Resolved

LDAP may identify a Domain Controller computer account, but DNS resolution may fail.

This does not necessarily mean the Domain Controller is unavailable.

The directory information and DNS resolution are separate operations.

### 11.3 Incorrect Domain Context

A connection may use the wrong domain name or a DNS name that does not match the expected directory environment.

Verify:

- DNS domain name.
- NetBIOS domain name.
- LDAP naming context.
- Target Domain Controller.
- DNS server configuration.

### 11.4 Insufficient LDAP Permissions

Some directory information may not be accessible to every account.

A failed query does not automatically prove that an object does not exist.

Distinguish between:

- No matching objects.
- Insufficient access rights.
- LDAP connection failure.
- DNS resolution failure.
- Authentication failure.

### 11.5 Trust Enumeration Is Not Proof of Resource Access

Discovering a trust relationship does not prove that a particular account can access resources in the trusted domain.

Actual access depends on authentication, authorization, group membership, policies, and resource permissions.

---

## 12. Practical Domain Information Gathering Workflow

The following workflow combines the concepts from this lesson.

### Step 1 — Establish LDAP Connectivity

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password>
```

Confirm that the LDAP service is reachable and authentication succeeds.

### Step 2 — Identify the Domain Context

Record the domain information shown in the connection output.

Compare the DNS domain and NetBIOS domain where available.

### Step 3 — Discover Domain Controllers

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dc-list
```

Record discovered Domain Controller hostnames and IP addresses.

### Step 4 — Review DNS Configuration

If discovery fails, specify the intended DNS server:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dns-server <dns_server_ip> --dc-list
```

### Step 5 — Review Trust Relationships

Inspect the trust information returned by the same `--dc-list` operation.

Record trust direction, type, and attributes.

### Step 6 — Correlate the Results

Compare the discovered information with earlier enumeration results:

- Domain users.
- Domain groups.
- Organizational units.
- Computer accounts.
- Domain Controllers.
- Trust relationships.

### Step 7 — Create a Domain Inventory

Example:

| Category | Collected Information |
|---|---|
| DNS Domain | corp.example.local |
| NetBIOS Domain | CORP |
| Domain SID | S-1-5-21-... |
| Domain Controller | DC01.corp.example.local |
| DC Address | 192.0.2.10 |
| Trusted Domain | research.example.local |
| Trust Direction | Bidirectional |
| Trust Type | Active Directory |

Use only verified information in the final inventory.

---

## 13. Practical Exercises

### Exercise 1 — Identify Domain Naming

Given:

```text
DNS Domain:
corp.example.local

NetBIOS Domain:
CORP

Base DN:
DC=corp,DC=example,DC=local
```

Answer:

1. Which value is the DNS domain?
2. Which value is the NetBIOS domain?
3. Which value represents the LDAP naming context?

### Exercise 2 — Understand a Domain SID

Given:

```text
S-1-5-21-1111111111-2222222222-3333333333-512
```

Answer:

1. What is the Domain SID?
2. What is the RID?
3. Which well-known group commonly uses RID 512?

### Exercise 3 — Discover Domain Controllers

Use the following command in your authorized lab:

```bash
nxc ldap <authorized_target> -u <lab_username> -p <lab_password> --dc-list
```

Record:

- Discovered DC hostnames.
- Resolved IP addresses.
- DNS errors, if any.

### Exercise 4 — Understand DNS SRV Records

Given:

```text
_ldap._tcp.dc._msdcs.corp.example.local
```

Answer:

1. What service does this record help locate?
2. Why is this record useful in Active Directory?
3. What could happen if the DNS server cannot resolve it?

### Exercise 5 — Interpret Domain Trust

Given:

```text
Domain A:
corp.example.local

Domain B:
research.example.local

Trust Direction:
Bidirectional

Trust Type:
Active Directory
```

Answer:

1. What does bidirectional trust mean?
2. Does this automatically grant every user administrative privileges in both domains?
3. Why should trust direction be interpreted from the current domain's perspective?

### Exercise 6 — Build a Domain Inventory

Combine your findings from the previous exercises into a domain inventory.

Your report should contain:

- Domain name.
- NetBIOS name.
- Domain SID, if available.
- Domain Controller hostnames.
- Domain Controller IP addresses.
- DNS discovery status.
- Trusted domain names.
- Trust directions and types.

Do not include assumptions as confirmed findings.

---

## 14. Knowledge Check

**Question 1:** What does a Domain SID identify?

A. A DNS server  
B. A domain security authority  
C. An LDAP port  
D. A computer hostname  

**Question 2:** Which RID is commonly associated with Domain Admins?

A. 500  
B. 501  
C. 512  
D. 516  

**Question 3:** Which DNS record type helps clients discover LDAP services?

A. MX  
B. SRV  
C. TXT  
D. CAA  

**Question 4:** What does `primaryGroupID=516` commonly identify?

A. Domain Users  
B. Domain Admins  
C. Domain Controllers  
D. Domain Guests  

**Question 5:** Which NetExec LDAP option performs Domain Controller and trust discovery?

A. `--users`  
B. `--groups`  
C. `--dc-list`  
D. `--computers`  

**Question 6:** What does a bidirectional trust represent?

A. Both domains accept the relevant cross-domain authentication relationship  
B. Only Domain A trusts Domain B  
C. Only Domain B trusts Domain A  
D. Neither domain accepts authentication  

**Question 7:** Does discovering a trust prove that every account in the trusted domain can access every resource?

A. Yes  
B. No  

**Question 8:** What is the difference between a domain trust and local group membership?

A. They are identical concepts  
B. Trust relates domains; local group membership relates security principals to a local group  
C. Trust identifies DNS records  
D. Local group membership creates a domain  

---

## 15. Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | C |
| 5 | C |
| 6 | A |
| 7 | B |
| 8 | B |

### Exercise Answers

**Exercise 1**

1. `corp.example.local`
2. `CORP`
3. `DC=corp,DC=example,DC=local`

**Exercise 2**

1. `S-1-5-21-1111111111-2222222222-3333333333`
2. `512`
3. Domain Admins

**Exercise 3**

The exact results depend on the authorized lab environment.

**Exercise 4**

1. LDAP service discovery.
2. It helps clients locate Domain Controllers providing LDAP services.
3. Domain Controller discovery may fail even if the servers themselves are operational.

**Exercise 5**

1. Both domains accept the relevant cross-domain authentication relationship.
2. No. Resource access still depends on authorization and permissions.
3. Because trust direction is represented from the perspective of the domain being examined.

---

## 16. Key Takeaways

- Active Directory domains have multiple naming representations.
- Domain SIDs identify domain security authorities.
- RIDs distinguish security principals within a domain.
- Domain Controllers provide important Active Directory services.
- DNS SRV records help clients locate domain services.
- NetExec's LDAP `--dc-list` option discovers Domain Controllers and enumerates trust information.
- Trust direction, type, and attributes describe different aspects of a domain relationship.
- A trust relationship does not automatically grant resource access.
- Domain trust and local group membership are separate security concepts.
- Accurate domain inventories should distinguish verified findings from assumptions.

---

## 17. Next Lesson

**Lesson 35 — Workspaces and Database**

In the next lesson, we will explore how NetExec organizes collected information using workspaces and its internal database.

Topics will include:

- Workspace concepts.
- Database organization.
- Stored hosts and credentials.
- Database-backed enumeration results.
- Managing assessment data.
- Separating information between engagements.

---

## 18. References

1. NetExec Official Wiki — LDAP Protocol  
   https://www.netexec.wiki/

2. NetExec Official Source Code — LDAP Protocol Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/ldap.py

3. NetExec Wiki — Enumerate Domain Trusts  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/ldap-protocol/enumerate-trusts.md

4. NetExec Wiki — LDAP Authentication  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/ldap-protocol/authentication.md

5. Microsoft Learn — Active Directory Technical Documentation  
   https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/

6. Microsoft Open Specifications — Active Directory Technical Specifications  
   https://learn.microsoft.com/en-us/openspecs/windows_protocols/

---

**NetExec Master Academy**  
**Part 04 — Advanced Usage**  
**Lesson 34 — Domain Information Gathering**

*Learn the infrastructure. Understand the relationships. Document the evidence.*