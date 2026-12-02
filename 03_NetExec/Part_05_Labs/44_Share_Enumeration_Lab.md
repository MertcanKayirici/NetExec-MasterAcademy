# 44. Share Enumeration Lab

**Part:** Part 05 — Practical Labs  
**Module:** SMB Share Enumeration  
**Level:** Intermediate  
**Tool:** NetExec (NXC)  
**Protocol:** SMB  
**Environment:** Authorized Windows Lab

---

## 1. Overview

In the previous lesson, we learned how to identify SMB shares and examine their reported access permissions.

In this lesson, we will take the next step: inspecting the directory structure and file metadata exposed through an accessible SMB share.

SMB share enumeration can help security professionals understand:

- Which directories are exposed.
- Which files are visible to an authenticated account.
- How the share is organized.
- Whether sensitive-looking filenames are exposed.
- Whether access restrictions are correctly configured.

NetExec provides directory listing and spidering capabilities for this purpose.

This lesson focuses on controlled metadata discovery. It does not require downloading, modifying, deleting, or executing files.

**Authorization requirement:** Perform every exercise only against systems and shares explicitly included in your assessment scope.

---

## 2. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the difference between share enumeration and directory enumeration.
2. List the contents of an SMB share.
3. Inspect a specific directory.
4. Use NetExec's `--dir` option.
5. Use the `--spider` option for controlled discovery.
6. Limit recursive enumeration using depth settings.
7. Understand filename and content pattern matching.
8. Interpret access-denied and missing-path errors.
9. Document exposed file metadata safely.

---

## 3. Lab Environment

### 3.1 Required Components

| Component | Description |
|---|---|
| Assessment machine | Linux with NetExec |
| Target | Authorized Windows VM |
| Network | Isolated lab network |
| SMB service | Enabled |
| Account | Approved lab account |
| Share | Readable lab share |

### 3.2 Example Configuration

```text
Target IP:       192.168.56.20
Hostname:        WINLAB01
Domain:          LAB.LOCAL
Username:        labuser
Share:           Public
SMB Port:        445
```

Use these placeholders:

| Placeholder | Meaning |
|---|---|
| `<authorized_target>` | Authorized Windows target |
| `<lab_username>` | Approved lab username |
| `<lab_password>` | Approved lab password |
| `<lab_domain>` | Domain name |
| `<share_name>` | Approved SMB share |
| `<directory_path>` | Directory inside the share |

### 3.3 Verify the Previous Lesson

Before continuing, enumerate the shares:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

Identify one share that is reported as readable.

For the following exercises, use only that approved share.

---

## 4. Core Concepts

### 4.1 Share Enumeration vs. Directory Enumeration

These operations answer different questions.

**Share enumeration:**

> Which SMB shares are available, and what access does my account have?

Example:

```text
Public       READ
Shared       READ,WRITE
IPC$         READ
```

**Directory enumeration:**

> What files and directories are visible inside a particular share?

Example:

```text
Public/
├── Documents/
├── Reports/
├── Images/
└── README.txt
```

The relationship can be represented as:

```text
SMB Service
    |
    v
Share Enumeration
    |
    v
Identify Readable Share
    |
    v
Directory Enumeration
    |
    v
File and Folder Metadata
    |
    v
Assessment Report
```

### 4.2 Directory Structure

An SMB share may contain nested directories.

For example:

```text
Public/
├── Documents/
│   ├── Policies/
│   └── Guides/
├── Reports/
│   ├── Annual/
│   └── Monthly/
└── README.txt
```

Understanding this structure helps identify where resources are located without opening or downloading their contents.

### 4.3 File Metadata

File metadata can include:

- Filename.
- File extension.
- File size.
- Directory location.
- Last modification information, when available.

Metadata is useful because it provides information about the organization and potential sensitivity of exposed resources.

However, a filename alone does not prove that a file contains sensitive information.

For example:

```text
backup_2026.zip
```

The name suggests a backup archive, but its actual contents and sensitivity cannot be established from the filename alone.

### 4.4 Recursive Enumeration

Recursive enumeration means examining a directory and its subdirectories.

Example:

```text
Public/
├── Documents/
│   ├── Policies/
│   │   └── policy.pdf
│   └── Guides/
│       └── guide.pdf
└── Reports/
    └── annual.pdf
```

A recursive scan can discover files several directory levels below the share root.

Large directory trees may generate substantial SMB traffic. Always limit the scope and depth of an assessment.

---

## 5. Practical Exercise 1 — List the Root Directory

NetExec provides the `--dir` option to list the contents of a path.

First, inspect the SMB help:

```bash
nxc smb --help
```

Then run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --dir
```

The default directory path is the root of the selected SMB share context, according to the installed NetExec version and command configuration.

For an explicit share and directory, use the appropriate share-selection and directory arguments supported by your installed version.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --share <share_name> \
  --dir
```

Illustrative output:

```text
Directory: Public

Name                  Type
----                  ----
Documents             Directory
Reports               Directory
Images                Directory
README.txt            File
```

The exact output format depends on the NetExec version and target.

### Record Your Findings

| Field | Value |
|---|---|
| Target | |
| Share | |
| Directory | |
| Number of directories | |
| Number of files | |
| Access result | |

---

## 6. Practical Exercise 2 — Inspect a Specific Directory

After identifying a directory, inspect it separately.

For example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --share <share_name> \
  --dir <directory_path>
```

Example directory:

```text
Documents
```

The purpose is to examine the structure of an approved directory without accessing unrelated shares.

Illustrative structure:

```text
Documents/
├── Policies/
├── Guides/
├── Templates/
└── README.txt
```

### Important

Directory names are not universal. Use names discovered in your own lab rather than assuming that a target contains the example directories.

If your installed version handles directory arguments differently, consult:

```bash
nxc smb --help
```

---

## 7. Practical Exercise 3 — Understand SMB Spidering

NetExec also supports SMB spidering.

Spidering means traversing directories to discover files and folders.

The basic option is:

```text
--spider <share>
```

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name>
```

The command examines the specified share using the available permissions.

### 7.1 Important Spider Options

| Option | Purpose |
|---|---|
| `--spider` | Selects an SMB share to spider |
| `--spider-folder` | Selects the starting directory |
| `--depth` | Limits recursive depth |
| `--exclude-dirs` | Excludes specified directories |
| `--only-files` | Limits results to files |
| `--silent` | Reduces displayed spider output |
| `--pattern` | Matches specified patterns |
| `--regex` | Uses regular expressions for matching |
| `--content` | Enables file-content searching |

The availability and exact behavior of options should be checked against the installed NetExec version.

### 7.2 Limit the Search Depth

Recursive enumeration can become expensive on large shares.

Use a depth limit:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --depth 2
```

A limited depth helps keep the assessment focused.

For an introductory lab, start with a shallow depth rather than scanning an entire directory tree.

### 7.3 Select a Starting Folder

Use `--spider-folder` to select a starting directory:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --spider-folder <directory_path> \
  --depth 2
```

This is useful when the assessment scope includes only a particular directory.

---

## 8. Practical Exercise 4 — Match Filenames

Pattern matching can help identify files by name.

For example, a lab may contain:

```text
README.txt
Inventory.xlsx
Policy.pdf
Archive.zip
```

A controlled search for a specific filename pattern can be performed using:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --pattern '*.pdf'
```

This example searches for filenames matching the supplied pattern.

You can inspect the available syntax with:

```bash
nxc smb --help
```

### Why Use Filename Filtering?

It can help identify:

- Documentation files.
- Reports.
- Backup archives.
- Configuration files.
- Application resources.

Remember that a matching filename is not evidence that the file itself is sensitive or vulnerable.

---

## 9. Practical Exercise 5 — Exclude Unnecessary Directories

Some directories may contain large amounts of data or resources outside the intended scope.

NetExec provides `--exclude-dirs` for excluding directories during spidering.

Example:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --exclude-dirs '<excluded_directory>'
```

Use this when:

- A directory is explicitly outside the assessment scope.
- A directory contains irrelevant data.
- The lab administrator asks you to avoid a particular location.

Exclusion is a useful scope-management technique.

---

## 10. Understanding Content Searching

NetExec supports the `--content` option for searching file contents during SMB spidering.

This is different from filename matching.

**Filename matching:**

```text
Find files named according to a pattern.
```

**Content searching:**

```text
Search inside accessible files for matching content.
```

Content searching can create additional file-read activity and may expose sensitive information.

For this lesson, understand the capability conceptually. Do not search for passwords, private keys, tokens, or personal information in real systems.

If content searching is explicitly approved in a synthetic lab, use only instructor-created test files containing fictional data.

### Example Synthetic Lab File

```text
Project: DemoApplication
Environment: Training
Owner: LabTeam
Classification: PUBLIC
```

This is safe training content that can be used to understand the distinction between filename and content searches.

---

## 11. Common Errors and Troubleshooting

### 11.1 STATUS_ACCESS_DENIED

Example:

```text
STATUS_ACCESS_DENIED
```

Possible explanations:

- The account lacks permission.
- The directory has additional NTFS restrictions.
- The requested operation is not allowed.
- The share or directory has an access policy.

Recommended action:

1. Record the affected path.
2. Verify the account context.
3. Check the share permissions.
4. Ask the lab administrator to verify NTFS permissions.
5. Do not attempt to bypass the restriction.

### 11.2 STATUS_OBJECT_PATH_NOT_FOUND

This indicates that the requested directory path could not be found.

Possible causes:

- Incorrect directory name.
- Incorrect path.
- Directory was renamed.
- Directory does not exist.

Recommended action:

Verify the directory name using the results of the previous enumeration step.

### 11.3 Empty Directory

An empty result may indicate:

- The directory contains no files.
- The account cannot see its contents.
- The requested path is not the expected location.
- The directory listing returned no entries.

Do not automatically interpret an empty result as a technical failure.

### 11.4 Connection Failure

Possible causes:

- Target unavailable.
- SMB port 445 unreachable.
- Firewall restrictions.
- Network configuration problems.
- SMB service unavailable.

Check connectivity:

```bash
nc -zv <authorized_target> 445
```

---

## 12. Operational Security and Data Handling

SMB enumeration can expose information that should not be collected unnecessarily.

Follow these principles:

### 12.1 Minimize Collection

Only inspect the directories necessary to answer the assessment question.

### 12.2 Avoid Unnecessary File Access

Directory and metadata enumeration should be sufficient for this lab.

Do not download files simply because they are visible.

### 12.3 Protect Sensitive Information

Do not place the following in public reports or repositories:

- Passwords.
- Authentication tokens.
- Private keys.
- Personal information.
- Confidential business documents.

### 12.4 Limit Enumeration Depth

Use a small depth limit and a clearly defined starting directory.

### 12.5 Preserve the Original Environment

Do not modify, rename, or delete remote files during enumeration.

---

## 13. Practical Exercises

Complete these exercises in your authorized Windows lab.

### Exercise 1 — Verify Share Access

Run:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --shares
```

Identify one readable share.

### Exercise 2 — List Directory Contents

Use the discovered share:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --share <share_name> \
  --dir
```

Record the visible directory entries.

### Exercise 3 — Inspect a Subdirectory

Choose a directory discovered in Exercise 2.

Inspect it using the appropriate `--dir` syntax supported by your installed version.

Record its visible contents.

### Exercise 4 — Controlled Spidering

Run a shallow spider operation:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --depth 1
```

Record:

- Starting share.
- Enumeration depth.
- Number of visible directories.
- Number of visible files.
- Any access restrictions.

### Exercise 5 — Filename Filtering

Use a synthetic lab share containing instructor-created files.

Search for a harmless file extension:

```bash
nxc smb <authorized_target> \
  -u <lab_username> \
  -p '<lab_password>' \
  --spider <share_name> \
  --pattern '*.pdf'
```

Compare the filtered results with the unfiltered directory listing.

### Exercise 6 — Prepare a Report

Create a short report containing:

- Target information.
- Share name.
- Starting directory.
- Enumeration depth.
- Visible directory structure.
- Relevant file metadata.
- Access restrictions.
- Recommended remediation, if necessary.

Do not include confidential file contents.

---

## 14. Knowledge Check

**Question 1**

What is the main difference between share enumeration and directory enumeration?

A. They are identical operations.  
B. Share enumeration identifies SMB shares; directory enumeration inspects their contents.  
C. Directory enumeration checks passwords.  
D. Share enumeration modifies files.

**Question 2**

Which NetExec option is used to select an SMB share for spidering?

A. `--users`  
B. `--spider`  
C. `--groups`  
D. `--sessions`

**Question 3**

What is the purpose of `--depth`?

A. To increase password complexity.  
B. To limit recursive enumeration depth.  
C. To disable SMB.  
D. To change account permissions.

**Question 4**

What does `--pattern` help identify?

A. Matching filenames or paths.  
B. Domain controllers.  
C. Password hashes.  
D. Network routes.

**Question 5**

What does `STATUS_ACCESS_DENIED` indicate?

A. The requested operation was permitted.  
B. The account or operation lacks the required access.  
C. The target is necessarily offline.  
D. The file has been deleted.

**Question 6**

Why should enumeration depth be limited?

A. To make passwords stronger.  
B. To reduce unnecessary traversal and network activity.  
C. To enable administrative privileges.  
D. To bypass NTFS permissions.

---

## 15. Answer Key

| Question | Correct Answer | Explanation |
|---|---|---|
| 1 | B | Share enumeration identifies resources; directory enumeration examines their structure. |
| 2 | B | `--spider` selects the share to enumerate recursively. |
| 3 | B | `--depth` limits recursive depth. |
| 4 | A | Patterns help match filenames and paths. |
| 5 | B | Access was denied for the requested operation. |
| 6 | B | Depth limits help control scope and network activity. |

---

## 16. Key Takeaways

1. Share enumeration identifies available SMB resources.
2. Directory enumeration examines the contents of an accessible share.
3. NetExec provides `--dir` for directory listing.
4. NetExec provides `--spider` for recursive discovery.
5. `--depth` helps control enumeration scope.
6. `--spider-folder` selects a starting directory.
7. `--exclude-dirs` excludes specified directories.
8. `--pattern` and `--regex` support matching.
9. `--content` enables content searching and should be used only when explicitly authorized.
10. Metadata discovery does not require downloading files.
11. Access-denied responses should be documented, not bypassed.
12. Always minimize collection and protect sensitive information.

---

## 17. Next Lesson

**Lesson 45 — User Enumeration Lab**

In the next lesson, we will examine Windows user enumeration through SMB.

Topics will include:

- Domain user enumeration.
- User account information.
- Understanding RIDs.
- Local and domain account distinctions.
- Interpreting enumeration results.
- Documenting identity-related findings.

---

## 18. References

1. NetExec Official Wiki — SMB Enumeration  
   https://www.netexec.wiki/smb-protocol/enumeration

2. NetExec SMB Protocol Source Code  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/smb.py

3. NetExec Spider Plus Module Source  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/spider_plus.py

4. NetExec Official Wiki — Using Modules  
   https://www.netexec.wiki/getting-started/using-modules

5. NetExec GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

---

**NetExec Master Academy**  
*Understand the Share. Inspect the Structure. Assess Responsibly.*