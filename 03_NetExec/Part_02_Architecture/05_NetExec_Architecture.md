# 05. NetExec Architecture

## 1. Overview

NetExec is a modular network assessment tool designed to interact with different network services through a unified command-line interface.

Its architecture separates common execution responsibilities from protocol-specific behavior. This allows users to work with different protocols while maintaining a consistent command structure.

Understanding the architecture is important because it explains how NetExec processes commands, establishes connections, handles authentication, executes operations, loads modules, and manages results.

This lesson examines the architecture conceptually and introduces the main components involved in a NetExec operation.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain the high-level architecture of NetExec.
- Identify the responsibilities of its main components.
- Understand how command-line arguments move through the application.
- Explain the relationship between protocol implementations and shared connection logic.
- Understand where authentication, enumeration, and modules fit into the architecture.
- Distinguish between execution flow and application architecture.
- Describe how NetExec organizes output and persistent data.

## 3. What Does Architecture Mean in NetExec?

Software architecture describes how an application's components are organized and how they interact.

In NetExec, architecture answers several important questions:

- Where does command processing begin?
- How is a protocol selected?
- How are targets and credentials handled?
- Which component establishes the connection?
- How are protocol-specific operations performed?
- When are modules executed?
- How are results displayed and stored?

NetExec uses a modular architecture with protocol-specific implementations and shared infrastructure.

A simplified representation is:

```text
                  NETEXEC
                     |
                     v
             Command-Line Interface
                     |
                     v
              Argument Processing
                     |
                     v
              Protocol Selection
                     |
                     v
              Target Processing
                     |
                     v
             Connection Management
                     |
          +----------+----------+
          |          |          |
          v          v          v
         SMB        LDAP       SSH
          |          |          |
          v          v          v
      Protocol   Protocol   Protocol
      Operations Operations Operations
          |          |          |
          +----------+----------+
                     |
                     v
             Result Processing
                     |
          +----------+----------+
          |                     |
          v                     v
       Terminal              Database
        Output              Persistence
```

This diagram represents the conceptual organization of the application. It is not a literal source-code call graph.

## 4. Main Architectural Components

### 4.1 Command-Line Interface

The command-line interface is the entry point through which users interact with NetExec.

Users provide:

- A protocol.
- One or more targets.
- Authentication information.
- Protocol-specific options.
- Optional module configuration.
- Output-related settings.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

In this command:

| Element | Purpose |
|---|---|
| `nxc` | Starts NetExec |
| `smb` | Selects the SMB protocol |
| `<authorized_target>` | Specifies the authorized target |
| `-u` | Supplies a username |
| `-p` | Supplies a password |

The CLI provides a consistent interface while allowing each protocol to expose its own options.

### 4.2 Argument Processing

After the user enters a command, NetExec must interpret its arguments.

Argument processing determines:

- Which protocol is requested.
- Which target or targets should be processed.
- Which authentication options were supplied.
- Which protocol-specific settings are enabled.
- Whether a module was requested.
- Which execution options should be applied.

NetExec supports general command-line options as well as protocol-specific options.

For example:

```bash
nxc --help
```

Displays general command information and available protocols.

```bash
nxc smb --help
```

Displays options associated with SMB.

The distinction is important: not every protocol supports the same functionality or options.

### 4.3 Protocol Selection

The protocol layer determines how NetExec communicates with the target service.

Examples of supported protocols include:

- SMB
- LDAP
- SSH
- WinRM
- MSSQL
- RDP
- FTP
- WMI
- VNC
- NFS

Each protocol has its own communication requirements, authentication mechanisms, and supported operations.

For example:

| Protocol | Typical purpose |
|---|---|
| SMB | Windows file sharing and related enumeration |
| LDAP | Directory service queries |
| SSH | Secure remote system access |
| WinRM | Windows remote management |
| MSSQL | Microsoft SQL Server interaction |
| RDP | Remote desktop service interaction |

Although the command structure is similar, the underlying protocol implementation differs.

### 4.4 Target Processing

Target processing determines which systems NetExec will attempt to contact.

Targets can be supplied in different ways depending on the supported command options.

Examples:

```bash
nxc smb <authorized_target>
```

```bash
nxc smb <authorized_target_range>
```

```bash
nxc smb <authorized_targets_file>
```

Target processing is an important architectural responsibility because it connects user input with the connection-management layer.

A target may represent a single host or multiple hosts.

For every exercise in this academy, use only systems explicitly included in your authorized lab scope.

### 4.5 Connection Management

Connection management handles the lifecycle of a connection to a target.

At a conceptual level, this includes:

1. Preparing the connection.
2. Creating the protocol connection object.
3. Establishing communication.
4. Collecting available host information.
5. Performing authentication.
6. Dispatching requested operations.
7. Closing the connection.

NetExec's shared connection lifecycle is an important part of its architecture.

The repository's development guidance identifies several lifecycle responsibilities:

| Lifecycle method | Responsibility |
|---|---|
| `create_conn_obj()` | Creates the protocol connection object |
| `enum_host_info()` | Collects host information |
| `print_host_info()` | Displays host information |
| Login methods | Handle authentication |
| `disconnect()` | Cleans up the connection |

The shared `proto_flow()` method controls the lifecycle sequence and dispatches command arguments and modules.

This separation helps keep protocol-specific connection behavior in the appropriate implementation.

### 4.6 Protocol Implementations

Protocol implementations contain the functionality required to communicate with individual network services.

For example, SMB and LDAP do not use the same communication mechanisms.

Their implementations must account for differences in:

- Connection establishment.
- Authentication.
- Request and response formats.
- Available information.
- Supported operations.
- Session cleanup.

A simplified conceptual structure looks like this:

```text
                  Shared Connection Logic
                           |
                           v
                       proto_flow()
                           |
           +---------------+---------------+
           |               |               |
           v               v               v
          SMB             LDAP            SSH
           |               |               |
           v               v               v
      SMB Operations  LDAP Operations  SSH Operations
           |               |               |
           v               v               v
      SMB Results     LDAP Results     SSH Results
```

The shared lifecycle provides common execution organization, while each protocol implementation handles its own technical requirements.

### 4.7 Authentication Layer

Authentication is responsible for handling the credentials and authentication methods required by the selected protocol.

Depending on the protocol and its capabilities, authentication may involve:

- Username and password.
- NTLM authentication.
- Kerberos authentication.
- NTLM hashes.
- SSH keys.
- Other protocol-specific authentication mechanisms.

Authentication is not identical across every protocol.

For example:

```text
             Authentication Request
                      |
                      v
              Selected Protocol
                      |
                      v
             Protocol Authentication
                      |
              +-------+-------+
              |               |
              v               v
           Success           Failure
              |               |
              v               v
        Continue Flow     Report Result
```

A successful authentication does not automatically mean that every operation is permitted.

Authorization and privileges still determine what the authenticated account can access.

### 4.8 Module System

Modules extend NetExec's functionality.

Instead of implementing every specialized operation directly in the main command flow, NetExec provides a module system for additional protocol-related tasks.

Modules can perform activities such as:

- Enumeration.
- Information collection.
- Security assessment.
- Protocol-specific operations.

The module system is connected to the protocol execution lifecycle.

At a high level:

```text
              NetExec Command
                     |
                     v
              Protocol Selection
                     |
                     v
               Authentication
                     |
                     v
                Module Loader
                     |
                     v
              Module Initialization
                     |
                     v
                Module Execution
                     |
                     v
                Module Results
```

A module may define:

| Component | Responsibility |
|---|---|
| `name` | Identifies the module |
| `description` | Explains its purpose |
| `category` | Classifies its functionality |
| `supported_protocols` | Identifies compatible protocols |
| `options()` | Processes module-specific options |
| `on_login()` | Defines behavior after successful login |
| `on_admin_login()` | Defines behavior after administrative login, when implemented |

Not every module uses every available lifecycle callback.

Modules should only be used with protocols and environments they support.

### 4.9 Output and Result Handling

After an operation completes, NetExec processes and presents its results.

Depending on the operation, results may include:

- Connection status.
- Authentication status.
- Host information.
- Enumeration data.
- Module output.
- Error messages.

The terminal provides immediate feedback.

Persistent information can also be stored through NetExec's database and workspace functionality.

It is useful to distinguish between two responsibilities:

| Component | Purpose |
|---|---|
| Output handling | Presents information to the user |
| Database handling | Persists supported information for later use |

These responsibilities are related, but they are not the same thing.

### 4.10 Workspace and Database Layer

NetExec provides workspace functionality for organizing assessment data.

The database layer supports the persistence and retrieval of information collected during operations.

Conceptually:

```text
                 NetExec Operation
                         |
                         v
                  Collected Data
                         |
                         v
                  Database Layer
                         |
                         v
                    Workspace
                         |
             +-----------+-----------+
             |                       |
             v                       v
        Stored Results         Later Review
```

Workspaces help separate assessment data into different working environments.

The exact information stored depends on the protocol and the operation being performed.

## 5. How the Components Work Together

Consider a basic SMB authentication operation against an authorized lab machine.

Command:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

The conceptual processing sequence is:

**Step 1 — Command Entry**

The user starts NetExec and provides an SMB command.

**Step 2 — Argument Processing**

NetExec interprets the protocol, target, username, and password arguments.

**Step 3 — Protocol Selection**

The SMB implementation is selected.

**Step 4 — Target Processing**

The specified target is prepared for connection.

**Step 5 — Connection Creation**

The SMB connection object is created.

**Step 6 — Host Information Collection**

Available host information is collected and processed.

**Step 7 — Authentication**

The supplied credentials are evaluated through the SMB authentication process.

**Step 8 — Result Processing**

The authentication result is handled.

**Step 9 — Output and Persistence**

Relevant information is displayed and supported data may be stored.

**Step 10 — Cleanup**

The connection is closed and resources are released.

Simplified sequence:

```text
User
 |
 v
CLI
 |
 v
Argument Processing
 |
 v
SMB Selection
 |
 v
Target Processing
 |
 v
Connection Creation
 |
 v
Host Information
 |
 v
Authentication
 |
 v
Result Processing
 |
 +-------> Terminal Output
 |
 +-------> Database
 |
 v
Disconnect
```

This example illustrates the relationship between architectural components. The exact internal execution details can vary according to the protocol and requested operation.

## 6. Architecture vs. Execution Workflow

These two concepts are related, but they answer different questions.

| Architecture | Execution Workflow |
|---|---|
| Describes how components are organized | Describes the order of operations |
| Focuses on responsibilities | Focuses on execution steps |
| Explains component relationships | Explains what happens during a command |
| Relatively stable conceptual structure | Depends on the requested operation |

For example:

- The protocol implementation is an architectural component.
- Selecting SMB and establishing an SMB connection are execution steps.

Understanding this distinction makes it easier to study the source code and troubleshoot unexpected behavior.

## 7. Why NetExec Uses a Modular Architecture

A modular architecture provides several advantages.

### 7.1 Protocol Separation

Each protocol can implement its own communication behavior without forcing all protocols to use identical logic.

### 7.2 Shared Responsibilities

Common lifecycle responsibilities can be organized through shared connection infrastructure.

### 7.3 Extensibility

New protocol functionality and modules can be added without redesigning the entire application.

### 7.4 Maintainability

Separating protocol-specific behavior makes it easier to locate and maintain relevant functionality.

### 7.5 Consistent User Experience

Users can interact with multiple protocols through a familiar command-line structure.

## 8. Practical Exercises

These exercises use command help and conceptual analysis. They do not require connecting to external systems.

### Exercise 1 — Identify the CLI Layer

Run:

```bash
nxc --help
```

Answer:

1. Where are the available protocols displayed?
2. What is the purpose of general command-line options?
3. Why does NetExec need argument processing?

### Exercise 2 — Compare Protocol Interfaces

Run:

```bash
nxc smb --help
```

Then:

```bash
nxc ldap --help
```

Answer:

1. Do both protocols expose identical options?
2. Which options appear to be protocol-specific?
3. Why would a shared command-line interface still need separate protocol implementations?

### Exercise 3 — Trace a Command

Analyze:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

Write down the responsibilities of these components:

- CLI
- Argument processing
- Protocol selection
- Target processing
- Connection management
- Authentication
- Output handling

### Exercise 4 — Module Architecture

Explain the difference between:

- A protocol implementation.
- A module.
- A connection lifecycle method.

Give one example of the responsibility of each.

## 9. Knowledge Check

### Question 1

What is the primary purpose of NetExec's architecture?

A. To replace network protocols  
B. To organize application components and their responsibilities  
C. To store every command in a text file  
D. To eliminate authentication  

### Question 2

Which component determines how NetExec communicates with a selected service?

A. Protocol implementation  
B. Terminal theme  
C. README file  
D. Operating system desktop  

### Question 3

What is the responsibility of `create_conn_obj()`?

A. Creating a protocol connection object  
B. Generating a report  
C. Installing NetExec  
D. Selecting a workspace name  

### Question 4

What does `proto_flow()` coordinate?

A. Only terminal colors  
B. The protocol connection lifecycle and dispatch of arguments and modules  
C. Operating system updates  
D. Package installation  

### Question 5

What is the main purpose of the module system?

A. Replacing all protocol implementations  
B. Extending NetExec with additional functionality  
C. Managing the operating system  
D. Removing command-line options  

### Question 6

Why are protocol implementations separated?

A. Because all protocols use identical communication mechanisms  
B. Because each protocol has different technical requirements  
C. Because NetExec cannot support multiple protocols  
D. Because databases cannot store protocol information  

### Question 7

What is the difference between output handling and database handling?

A. They are always identical  
B. Output presents information, while database handling persists supported information  
C. Output creates credentials  
D. Database handling selects network protocols  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | B |

## 10. Key Takeaways

- NetExec uses a modular architecture.
- The CLI provides the main user interaction interface.
- Argument processing interprets command options.
- Protocol selection determines which implementation handles the operation.
- Target processing prepares the requested systems.
- Shared connection infrastructure organizes common lifecycle responsibilities.
- Protocol implementations handle protocol-specific behavior.
- Authentication and authorization are separate concepts.
- Modules extend the application's functionality.
- Output and database components have different responsibilities.
- Workspaces help organize persistent assessment data.

## 11. Next Lesson

**Lesson 06 — How NetExec Works**

In the next lesson, we will move from architectural components to a more detailed execution-level explanation.

We will examine how a command travels through NetExec, how the connection lifecycle is coordinated, and how protocol operations and modules participate in execution.

## 12. References

1. NetExec Official GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

2. NetExec Official Documentation — Selecting and Using a Protocol  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

3. NetExec Repository — AGENTS.md  
   https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md

4. NetExec Source Code  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>