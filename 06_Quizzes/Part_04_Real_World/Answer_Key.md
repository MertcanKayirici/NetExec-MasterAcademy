# Answer Key — Quiz 04: Real-World NetExec Assessment

## NetExec Master Academy

**Part:** 04 — Real World  
**Related Quiz:** `Quiz_04.md`  
**Question Count:** 35  
**Passing Score:** 70%

---

## 1. Answer Summary

| Question | Correct Answer | Topic |
|---:|:---:|---|
| 01 | B | Assessment Scope |
| 02 | A | SMB Target Specification |
| 03 | B | Service Reachability |
| 04 | B | Connection Documentation |
| 05 | B | Network Segmentation |
| 06 | A | Active Directory |
| 07 | B | LDAP |
| 08 | B | LDAP Authentication Context |
| 09 | A | LDAP Troubleshooting |
| 10 | A | Group Enumeration |
| 11 | B | SMB Authentication |
| 12 | B | Privilege Scope |
| 13 | A | Share Permissions |
| 14 | A | Finding Correlation |
| 15 | B | Access Restrictions |
| 16 | B | SSH |
| 17 | B | SSH Authentication |
| 18 | A | SSH Authorization |
| 19 | B | Service Configuration |
| 20 | B | SSH Reporting |
| 21 | A | MSSQL Assessment |
| 22 | B | MSSQL Authentication |
| 23 | A | SQL Server Roles |
| 24 | A | Encryption Requirement |
| 25 | A | Database Permissions |
| 26 | A | WinRM Access |
| 27 | A | Multi-Protocol Enumeration |
| 28 | A | Protocol Differences |
| 29 | B | Assessment Reporting |
| 30 | B | Service Availability |
| 31 | B | Assessment Methodology |
| 32 | A | Finding Correlation |
| 33 | A | Account Permissions |
| 34 | A | Professional Reporting |
| 35 | B | Responsible Assessment |

---

## 2. Detailed Explanations

### Section 1 — Internal Network Assessment

**Question 1 — B**

An assessment must begin with a clearly defined and authorized scope.

The analyst should understand:

- Which IP addresses and ranges are approved.
- Which protocols may be tested.
- Which accounts may be used.
- Which activities are restricted.
- Which testing windows apply.

Running commands before confirming scope can result in unauthorized activity.

**Question 2 — A**

The general NetExec syntax for SMB target enumeration is:

```bash
nxc smb <authorized_target_range>
```

The protocol selector is `smb`, followed by the approved target or target range.

**Question 3 — B**

A successful SMB connection indicates that the service is reachable under the tested conditions.

It does not prove that the analyst has administrative privileges or access to every share.

**Question 4 — B**

Unsuccessful connections are also assessment evidence.

They may indicate:

- Network filtering.
- Service unavailability.
- Authentication restrictions.
- Connection timeouts.
- Routing problems.

These observations help explain the limitations of the assessment.

**Question 5 — B**

Targets should be organized according to their approved network segments and scope boundaries.

This improves traceability and helps prevent accidental testing outside the authorized range.

---

### Section 2 — Active Directory Enumeration

**Question 6 — A**

Active Directory enumeration helps analysts understand directory objects and relationships.

Typical objects include users, groups, computers, and organizational units.

**Question 7 — B**

LDAP is a primary protocol used to access directory information.

It is particularly relevant when examining Active Directory objects.

**Question 8 — B**

The identity used for LDAP binding can influence the information returned by directory queries.

Directory ACLs may restrict access to specific objects or attributes.

**Question 9 — A**

An incomplete LDAP result should be investigated rather than interpreted as proof that additional objects do not exist.

Important factors include:

- Bind identity.
- Search base.
- Search scope.
- Directory ACLs.
- Requested attributes.
- Query parameters.

**Question 10 — A**

Group membership helps explain how permissions and access relationships are organized.

However, not every group is privileged. The actual permissions assigned to a group must be evaluated.

---

### Section 3 — Windows Domain Assessment

**Question 11 — B**

Successful SMB authentication confirms that the supplied credentials were accepted in the tested SMB context.

It does not establish domain administrator membership.

**Question 12 — B**

Local administrative privileges and domain administrative privileges have different security scopes.

An account may have administrative permissions on one computer without having administrative permissions throughout the domain.

**Question 13 — A**

SMB access depends on resource permissions.

Share permissions and underlying filesystem permissions can differ between computers and resources.

**Question 14 — A**

Correlating SMB and LDAP information helps analysts connect host-level observations with directory information.

For example, computer objects and domain information may help explain the systems observed during SMB enumeration.

**Question 15 — B**

Both successful authentication and denied resource access should be documented.

This distinction prevents an authentication result from being incorrectly presented as proof of unrestricted access.

---

### Section 4 — Linux and SSH Assessment

**Question 16 — B**

SSH provides secure remote command-line access and is widely used on Linux and Unix-like systems.

**Question 17 — B**

Successful SSH authentication confirms that the service accepted the tested authentication method.

It does not prove that the account has root privileges.

**Question 18 — A**

Authentication and authorization are separate.

An authenticated SSH user remains subject to account permissions, filesystem permissions, and system policies.

**Question 19 — B**

Different services can have different configurations and authentication requirements.

SMB availability does not imply SSH availability.

**Question 20 — B**

A useful SSH assessment record should include the target, service result, authentication context, observed permissions, and any relevant limitations.

---

### Section 5 — Database Server Assessment

**Question 21 — A**

The analyst should first establish service reachability and understand the available authentication context.

Further assessment should be based on approved objectives and permissions.

**Question 22 — B**

Successful MSSQL authentication confirms that the tested authentication was accepted.

It does not prove membership in the SQL Server `sysadmin` role.

**Question 23 — A**

SQL Server role membership helps determine which operations a login may perform.

The `sysadmin` role provides extensive server-level administrative privileges.

**Question 24 — A**

`EncryptionReq` indicates whether SQL Server requires encryption for connections.

It should not be treated as a complete assessment of TLS configuration, certificate validation, or encryption at rest.

**Question 25 — A**

A successful connection does not guarantee access to every database.

Database permissions and server-level authorization determine which resources the account can access.

---

### Section 6 — Multi-Protocol Assessment

**Question 26 — A**

SMB and WinRM have separate service configurations and access requirements.

If SMB authentication succeeds but WinRM access fails, investigate:

- WinRM service availability.
- Listener configuration.
- Authentication requirements.
- Account permissions.
- Network filtering.

**Question 27 — A**

Multi-protocol enumeration provides different perspectives on the same environment.

It can help analysts understand service exposure, account behavior, and access boundaries.

**Question 28 — A**

Different protocols may apply different authentication and authorization rules.

Therefore, different results for the same identity are not necessarily contradictory.

**Question 29 — B**

A structured report should organize observations by target, protocol, authentication context, and permissions.

This makes results easier to compare and validate.

**Question 30 — B**

If SMB and MSSQL are reachable but SSH is not, the correct conclusion is that the tested services have different availability or reachability conditions.

This does not establish that the host is secure or compromised.

---

### Section 7 — Full Assessment and Reporting

**Question 31 — B**

A full assessment should begin with:

1. Scope definition.
2. Assessment objectives.
3. Target organization.
4. Protocol selection.
5. Authentication planning.
6. Risk and impact considerations.

Only then should protocol-specific checks be performed.

**Question 32 — A**

Individual observations may be incomplete without context.

Correlating findings helps analysts distinguish isolated events from meaningful relationships.

**Question 33 — A**

Successful authentication across several hosts does not establish identical permissions.

The analyst should evaluate the account's actual access and privileges on each system.

**Question 34 — A**

A professional assessment report should include:

- Scope.
- Methodology.
- Evidence.
- Findings.
- Limitations.
- Risk interpretation.
- Recommendations.

The report should distinguish confirmed observations from assumptions.

**Question 35 — B**

A responsible assessment must remain authorized, scoped, evidence-based, and proportionate.

The objective is to produce reliable security findings while avoiding unnecessary operational impact.

---

## 3. Scoring Guide

| Score | Correct Answers | Result |
|---|---:|---|
| 90–100% | 32–35 | Excellent |
| 80–89% | 28–31 | Very Good |
| 70–79% | 25–27 | Passed |
| 60–69% | 21–24 | Needs Improvement |
| Below 60% | 0–20 | Review Required |

**Passing requirement:** At least 25 correct answers out of 35.

---

## 4. Recommended Review by Topic

| Topic | Questions | Review Focus |
|---|---|---|
| Internal Network Assessment | 1–5 | Scope, reachability, segmentation |
| Active Directory | 6–10 | LDAP, directory objects, group membership |
| Windows Domain Assessment | 11–15 | Authentication and permissions |
| Linux and SSH | 16–20 | SSH access and authorization |
| Database Assessment | 21–25 | MSSQL authentication and roles |
| Multi-Protocol Assessment | 26–30 | Protocol differences and correlation |
| Full Assessment | 31–35 | Methodology, evidence, reporting |

---

## 5. Student Result Record

```text
NetExec Master Academy
Quiz 04 — Real-World NetExec Assessment

Student:
Date:

Total Questions: 35
Correct Answers:
Incorrect Answers:
Final Score:

Result: PASS / FAIL

Topics Requiring Review:
1.
2.
3.

Instructor Notes:
```

---

## 6. Completion Criteria

The student successfully completes Quiz 04 when:

- At least 70% of questions are answered correctly.
- Assessment scope and target boundaries are understood.
- Active Directory and LDAP findings can be interpreted.
- Windows and Linux authentication results are distinguished from authorization.
- MSSQL connection results and role privileges are understood.
- Multi-protocol observations can be correlated.
- Findings can be documented with sufficient evidence and limitations.

**End of Answer Key — Quiz 04: Real-World NetExec Assessment**