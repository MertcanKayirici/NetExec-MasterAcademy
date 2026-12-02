# 04 - NetExec Architecture

> **NetExec Master Academy — Course 04**

---

## 1. Introduction

Understanding the internal architecture of NetExec is essential for learning how the framework processes commands, communicates with network services, loads modules, and stores assessment results.

NetExec is built around a modular architecture that separates command-line processing, protocol implementations, authentication, module execution, logging, and database management.

This architecture allows different network protocols to share a common command-line interface while maintaining their own protocol-specific functionality.

This lesson covers:

- NetExec architectural overview
- Application entry points
- Command-line processing
- Target parsing
- Protocol loading
- Connection lifecycle
- Authentication layer
- Module architecture
- Database integration
- Logging system
- Threading and execution flow
- Internal project structure

---

## 2. High-Level Architecture

NetExec can be understood as a collection of interconnected components.

Each component has a specific responsibility.

### Main Architectural Components

| Component | Responsibility |
|---|---|
| CLI | Receives user commands and arguments |
| Argument Parser | Processes command-line options |
| Target Parser | Processes target specifications |
| Protocol Loader | Loads the requested protocol implementation |
| Connection Layer | Manages network connections |
| Authentication Layer | Handles authentication methods |
| Module Loader | Discovers and loads modules |
| Database Layer | Stores assessment information |
| Logger | Displays and records execution results |
| Thread Executor | Coordinates concurrent target processing |

### Architecture Diagram

```text
                 USER COMMAND
                      |
                      v
              COMMAND-LINE CLI
                      |
                      v
               ARGUMENT PARSER
                      |
                      v
                TARGET PARSER
                      |
                      v
                PROTOCOL LOADER
                      |
                      v
             PROTOCOL IMPLEMENTATION
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      CONNECTION  AUTHENTICATION  MODULES
          |           |           |
          +-----------+-----------+
                      |
                      v
              RESULT PROCESSING
                      |
             +--------+--------+
             |                 |
             v                 v
          LOGGER           DATABASE
             |                 |
             v                 v
          TERMINAL         PERSISTENCE
```

This is a conceptual representation of the application architecture rather than a complete source-code execution trace.

---

## 3. Application Entry Points

NetExec provides command-line entry points that allow users to interact with the application.

The primary command is:

```bash
nxc
```

Another supported command name is:

```bash
netexec
```

The project also provides a database management interface:

```bash
nxcdb
```

### Main Entry Points

| Command | Purpose |
|---|---|
| `nxc` | Main NetExec interface |
| `netexec` | Alternative main executable |
| `nxcdb` | Database management interface |

The Python project configuration defines how these commands map to application functions.

The primary application entry point is associated with:

```text
nxc/netexec.py
```

The CLI argument handling is implemented in:

```text
nxc/cli.py
```

### Why Entry Points Matter

When a user executes:

```bash
nxc smb 192.168.1.10
```

The command is passed into the application through its CLI entry point.

The application then processes the arguments and initializes the components needed for the requested operation.

---

## 4. Command-Line Processing

The CLI is the interface between the user and NetExec's internal components.

It accepts parameters such as:

- Protocol selection
- Target specification
- Username
- Password
- Authentication options
- Module selection
- Output configuration
- Thread configuration

### General Command Structure

```bash
nxc <protocol> <target> [options]
```

Example:

```bash
nxc smb 192.168.1.10
```

The command contains three main elements:

| Element | Value | Description |
|---|---|---|
| Executable | `nxc` | Starts NetExec |
| Protocol | `smb` | Selects the SMB implementation |
| Target | `192.168.1.10` | Identifies the target |

### Argument Processing

The CLI processes the supplied arguments and makes them available to the application.

Conceptual flow:

```text
Command Input
     |
     v
Argument Parsing
     |
     v
Option Validation
     |
     v
Protocol Identification
     |
     v
Target Preparation
     |
     v
Execution Initialization
```

Protocol-specific options are handled by the corresponding protocol implementation.

For example:

```bash
nxc smb --help
```

Displays options associated with SMB.

---

## 5. Target Parsing

NetExec supports multiple target formats.

The target parser is responsible for preparing target information for further processing.

### Supported Target Examples

Single IP:

```bash
nxc smb 192.168.1.10
```

Network range:

```bash
nxc smb 192.168.1.0/24
```

IP range:

```bash
nxc smb 192.168.1.10-20
```

Target file:

```bash
nxc smb targets.txt
```

### Target Processing Flow

```text
Target Input
     |
     v
Target Parsing
     |
     v
Target Normalization
     |
     v
Target Collection
     |
     v
Execution Queue
```

The parsed targets are prepared for the application's execution process.

**Important:** Target parsing and target availability are separate concepts. A successfully parsed address does not guarantee that a remote service is reachable.

---

## 6. Protocol Loader

The protocol loader is responsible for selecting and loading the implementation associated with the requested protocol.

NetExec supports multiple network protocols through separate implementations.

### Protocol Examples

| Protocol | Implementation Directory |
|---|---|
| SMB | `nxc/protocols/smb/` |
| LDAP | `nxc/protocols/ldap/` |
| WinRM | `nxc/protocols/winrm/` |
| MSSQL | `nxc/protocols/mssql/` |
| SSH | `nxc/protocols/ssh/` |
| FTP | `nxc/protocols/ftp/` |
| RDP | `nxc/protocols/rdp/` |
| WMI | `nxc/protocols/wmi/` |
| NFS | `nxc/protocols/nfs/` |

The exact set of implementations can change between releases.

### Protocol Loading Concept

```text
User Selects Protocol
         |
         v
    Protocol Loader
         |
         v
  Locate Implementation
         |
         v
  Import Protocol Class
         |
         v
  Initialize Protocol
         |
         v
   Continue Execution
```

### Example

When the user executes:

```bash
nxc smb <target>
```

NetExec identifies SMB as the requested protocol and loads the corresponding implementation.

Similarly:

```bash
nxc ldap <target>
```

Selects the LDAP implementation.

### Why Protocol Separation Matters

Protocol separation provides several advantages:

- Independent protocol development.
- Protocol-specific authentication handling.
- Dedicated connection logic.
- Easier maintenance.
- Reusable application infrastructure.

---

## 7. Connection Layer

The connection layer manages communication with the selected network service.

It is responsible for preparing connections, collecting host information, handling authentication workflows, and cleaning up resources.

The shared connection functionality is primarily implemented in:

```text
nxc/connection.py
```

### Connection Lifecycle

NetExec's protocol implementations follow a defined lifecycle.

The important stages include:

| Stage | Method | Responsibility |
|---|---|---|
| Connection Setup | `create_conn_obj()` | Creates the protocol connection object |
| Host Enumeration | `enum_host_info()` | Collects host information |
| Host Information Output | `print_host_info()` | Displays discovered information |
| Authentication | Login methods | Handles authentication |
| Cleanup | `disconnect()` | Closes connections and releases resources |

The lifecycle is coordinated by:

```python
proto_flow()
```

### Conceptual Lifecycle Diagram

```text
          START
            |
            v
    CREATE CONNECTION
            |
            v
     ENUMERATE HOST
            |
            v
    PRINT HOST INFO
            |
            v
      AUTHENTICATION
            |
            v
      MODULE / ACTION
            |
            v
       DISCONNECT
            |
            v
           END
```

The exact execution path depends on the selected protocol, command options, and authentication result.

### Why the Connection Layer Matters

Separating connection management from protocol-specific operations makes the framework easier to maintain.

For example, SMB and LDAP require different communication mechanisms, but both can follow a shared lifecycle.

---

## 8. Authentication Layer

Authentication determines whether the supplied identity can be verified by the remote service.

NetExec supports multiple authentication approaches depending on the protocol.

### Authentication Methods

| Method | Description |
|---|---|
| Username and Password | Traditional credential-based authentication |
| NTLM Hash | Authentication using an NTLM hash where supported |
| Kerberos | Ticket-based authentication |
| Certificate | Certificate-based authentication where supported |

### Authentication Workflow

```text
      Authentication Request
                |
                v
       Credential Preparation
                |
                v
       Protocol Authentication
                |
         +------+------+
         |             |
         v             v
      Success        Failure
         |             |
         v             v
   Access Result   Failure Result
         |             |
         +------+------+
                |
                v
          Result Handling
```

Authentication is handled through protocol-specific login functionality.

Different protocols may implement different authentication mechanisms.

### Authentication vs Authorization

These terms must not be confused.

| Concept | Meaning |
|---|---|
| Authentication | Verifies an identity |
| Authorization | Determines permitted actions |
| Privilege | Defines the level of access |
| Session | Represents an established interaction |

Successful authentication does not automatically mean administrative access.

This distinction is especially important when assessing Windows environments.

---

## 9. Module Architecture

One of NetExec's most important architectural features is its module system.

Modules extend the functionality of the main application without requiring every feature to be implemented directly inside the protocol classes.

They can provide additional enumeration, assessment, and protocol-specific operations.

### Module Directory

```text
nxc/
└── modules/
    ├── example_module.py
    ├── firefox.py
    ├── maq.py
    └── ...
```

### Module Characteristics

A NetExec module generally defines a class named:

```python
NXCModule
```

The class provides information and methods required by the module loader.

### Important Module Attributes

| Attribute | Description |
|---|---|
| `name` | Module identifier |
| `description` | Module description |
| `supported_protocols` | Supported protocols |
| `category` | Module category |

### Module Lifecycle Methods

| Method | Responsibility |
|---|---|
| `options()` | Processes module-specific options |
| `on_login()` | Executes functionality after successful authentication |
| `on_admin_login()` | Executes functionality when administrative access is established |
| `on_request()` | Handles protocol request-related events |
| `on_shutdown()` | Performs module cleanup |

Not every module must implement every optional hook.

### Module Loading Process

```text
       Module Selection
              |
              v
         Module Loader
              |
              v
       Module Discovery
              |
              v
       Module Validation
              |
              v
       Module Initialization
              |
              v
       Option Processing
              |
              v
       Lifecycle Hooks
              |
              v
        Module Execution
```

### Module Selection Example

Display available modules:

```bash
nxc smb -L
```

Display module information:

```bash
nxc smb -M <module_name> --options
```

The module interface and available options can vary depending on the selected protocol and installed version.

### Why Modules Are Important

The module architecture allows NetExec to:

- Add functionality independently.
- Reuse protocol connections.
- Organize features by purpose.
- Support protocol-specific operations.
- Extend the application without redesigning the entire framework.

Detailed module usage will be covered in:

`13_SMB_Modules.md`

---

## 10. Database Architecture

NetExec includes a database system for storing information collected during assessments.

It automatically stores information such as credentials and other protocol-specific results.

### Database Characteristics

- SQLite-based storage.
- Separate databases for individual protocols.
- Workspace-based organization.
- Persistent assessment information.
- Database management through `nxcdb`.

### Database Concept

```text
              NETEXEC
                 |
                 v
          DATABASE SYSTEM
                 |
       +---------+---------+
       |         |         |
       v         v         v
      SMB       LDAP      MSSQL
       |         |         |
       v         v         v
    SQLite    SQLite    SQLite
```

This diagram illustrates the protocol-specific database organization.

### Database Location

By default, NetExec stores its data under:

```text
~/.nxc/
```

Workspace databases are stored under:

```text
~/.nxc/workspaces/
```

The actual storage directory can be changed through the application's environment configuration.

### Database CLI

NetExec provides a separate command:

```bash
nxcdb
```

This opens the database management interface.

Example:

```text
nxcdb (default) >
```

The database interface supports operations such as:

- Credential management.
- Host information.
- Share information.
- Group information.
- Data export.
- Workspace management.

### Database Architecture Benefits

| Benefit | Description |
|---|---|
| Persistence | Results remain available after execution |
| Organization | Different protocol data is separated |
| Workspace Isolation | Different engagements can be separated |
| Querying | Previously collected information can be inspected |
| Export | Information can be exported for reporting |

Database usage will be covered in detail in:

`21_Workspaces_and_Database.md`

---

## 11. Logging System

Logging provides information about application execution.

NetExec uses a structured logging system to display messages and execution results.

The logging implementation is associated with:

```text
nxc/logger.py
```

### Common Output Categories

| Category | Purpose |
|---|---|
| INFO | General information |
| SUCCESS | Successful operation |
| ERROR | Operation failure |
| FAIL | Failed operation |
| DEBUG | Detailed diagnostic information |

### Context-Aware Logging

NetExec uses logging components that can include contextual information such as:

- Target host.
- Port.
- Protocol.
- Execution status.
- Operation details.

### Conceptual Output

```text
[INFO]    Connecting to target
[INFO]    Protocol: SMB
[SUCCESS] Connection established
[INFO]    Authentication completed
[INFO]    Operation finished
```

The example above is illustrative, not an exact output transcript.

### Why Logging Matters

Logging helps security professionals:

- Understand execution progress.
- Identify connection problems.
- Diagnose authentication failures.
- Review assessment results.
- Maintain execution records.

Detailed logging and troubleshooting will be covered in:

`24_Logging_and_Troubleshooting.md`

---

## 12. Threading and Performance

NetExec supports concurrent processing to handle multiple targets efficiently.

Instead of processing every target sequentially, the application can use multiple worker threads.

### Sequential Execution

```text
Target 1
   |
   v
Target 2
   |
   v
Target 3
   |
   v
Target 4
```

Each target is processed after the previous operation completes.

### Concurrent Execution

```text
           Target Queue
                |
        +-------+-------+
        |       |       |
        v       v       v
      Worker  Worker  Worker
        1       2       3
        |       |       |
        v       v       v
     Target  Target  Target
        1       2       3
```

### Thread Executor

NetExec uses Python's concurrent execution facilities.

The application coordinates concurrent target processing through a thread executor.

### Performance Considerations

| Factor | Impact |
|---|---|
| Thread Count | Controls concurrency |
| Network Latency | Affects response time |
| Target Availability | Determines connection success |
| Service Response | Affects operation duration |
| Authentication Delays | Can slow down assessment |
| System Resources | Limits concurrent operations |

Thread configuration and performance optimization will be covered in:

`23_Threads_and_Performance.md`

---

## 13. Internal Project Structure

Understanding the repository structure helps developers and advanced users navigate the source code.

### Main Directory Structure

```text
NetExec/
│
├── nxc/
│   ├── __init__.py
│   ├── cli.py
│   ├── netexec.py
│   ├── connection.py
│   ├── logger.py
│   │
│   ├── protocols/
│   │   ├── smb/
│   │   ├── ldap/
│   │   ├── winrm/
│   │   ├── mssql/
│   │   ├── ssh/
│   │   ├── ftp/
│   │   ├── rdp/
│   │   ├── wmi/
│   │   └── nfs/
│   │
│   ├── modules/
│   │
│   ├── loaders/
│   │
│   ├── helpers/
│   │
│   ├── parsers/
│   │
│   └── data/
│
├── tests/
│
├── pyproject.toml
├── poetry.lock
├── Dockerfile
├── Makefile
├── README.md
└── LICENSE
```

This is a simplified representation of the repository. Individual files and directories may change between releases.

### Important Directories

| Directory | Purpose |
|---|---|
| `nxc/` | Main application package |
| `nxc/protocols/` | Protocol implementations |
| `nxc/modules/` | Additional modules |
| `nxc/loaders/` | Dynamic loading components |
| `nxc/helpers/` | Shared helper functionality |
| `nxc/parsers/` | Data parsing functionality |
| `nxc/data/` | Application data |
| `tests/` | Automated testing |

### Important Source Files

| File | Responsibility |
|---|---|
| `cli.py` | CLI argument processing |
| `netexec.py` | Main execution orchestration |
| `connection.py` | Shared connection lifecycle |
| `logger.py` | Logging infrastructure |
| `loaders/protocolloader.py` | Protocol loading |
| `loaders/moduleloader.py` | Module discovery and loading |

---

## 14. Complete Execution Workflow

Now we can combine the architectural components into a single conceptual execution flow.

Consider this command:

```bash
nxc smb <authorized_target>
```

### Execution Stages

**Stage 1 — Command Input**

The user executes the NetExec command.

**Stage 2 — CLI Processing**

The application receives and processes the command-line arguments.

**Stage 3 — Target Parsing**

The supplied target is interpreted and prepared.

**Stage 4 — Protocol Loading**

The SMB protocol implementation is loaded.

**Stage 5 — Connection Initialization**

The application prepares the SMB connection.

**Stage 6 — Host Enumeration**

The protocol implementation collects available host information.

**Stage 7 — Authentication**

If credentials or authentication options are supplied, the corresponding authentication workflow is processed.

**Stage 8 — Module Execution**

If a module is selected, the module loader initializes the requested module and its lifecycle hooks.

**Stage 9 — Result Processing**

The application processes the results.

**Stage 10 — Logging and Database**

Information is displayed and relevant data is persisted.

**Stage 11 — Cleanup**

The connection is closed and resources are released.

### Complete Architecture Flow

```text
                 USER
                  |
                  v
              nxc COMMAND
                  |
                  v
             CLI PROCESSING
                  |
                  v
             TARGET PARSING
                  |
                  v
             PROTOCOL LOADER
                  |
                  v
           PROTOCOL IMPLEMENTATION
                  |
                  v
          CONNECTION INITIALIZATION
                  |
                  v
            HOST ENUMERATION
                  |
                  v
             AUTHENTICATION
                  |
                  v
             MODULE SYSTEM
                  |
                  v
             RESULT HANDLING
                  |
          +-------+-------+
          |               |
          v               v
        LOGGER          DATABASE
          |               |
          v               v
       TERMINAL        PERSISTENCE
          |               |
          +-------+-------+
                  |
                  v
               CLEANUP
                  |
                  v
                 END
```

---

## 15. Practical Architecture Inspection

In this section, we will inspect the installed NetExec environment and its source repository.

These exercises are intended for local inspection and do not require connecting to remote systems.

### Exercise 1 — Locate NetExec

Linux:

```bash
which nxc
```

Windows:

```powershell
Get-Command nxc
```

### Exercise 2 — Inspect General Help

```bash
nxc --help
```

Identify:

- Global options.
- Available protocols.
- General command structure.

### Exercise 3 — Inspect Protocol Help

```bash
nxc smb --help
```

```bash
nxc ldap --help
```

Compare the options available to each protocol.

### Exercise 4 — Inspect Module Help

```bash
nxc smb -L
```

Review the available SMB modules.

### Exercise 5 — Inspect Database Interface

```bash
nxcdb
```

Inside the database shell:

```text
help
```

Exit:

```text
exit
```

### Exercise 6 — Inspect Source Code

Clone the official repository:

```bash
git clone https://github.com/Pennyw0rth/NetExec.git
```

Navigate into the project:

```bash
cd NetExec
```

Inspect the main source directories:

```bash
ls nxc/
```

```bash
ls nxc/protocols/
```

```bash
ls nxc/modules/
```

```bash
ls nxc/loaders/
```

---

## 16. Important Architectural Concepts

The following concepts are particularly important when understanding NetExec.

| Concept | Explanation |
|---|---|
| Modular Architecture | Functionality is separated into independent components |
| Dynamic Loading | Protocols and modules can be loaded when required |
| Protocol Abstraction | Common execution patterns are shared across protocols |
| Connection Lifecycle | Connection operations follow a defined sequence |
| Plugin System | Additional functionality is provided through modules |
| Persistence | Assessment information is stored in databases |
| Concurrent Execution | Multiple targets can be processed concurrently |
| Context-Aware Logging | Output can include protocol and target information |

---

## 17. Key Takeaways

After completing this lesson, you should understand:

- NetExec's high-level architecture.
- The purpose of its CLI entry points.
- How commands are processed.
- How targets are parsed.
- How protocol implementations are loaded.
- How the connection lifecycle works.
- How authentication is integrated.
- How modules extend functionality.
- How databases store assessment information.
- How logging works.
- How concurrent execution is organized.
- Where important source files are located.
- How the complete execution workflow operates.

---

## 18. Next Lesson

Now that we understand the internal architecture, we can examine how to construct NetExec commands correctly.

The next lesson focuses on command syntax, global options, protocol-specific arguments, parameter handling, and command composition.

**Next:** `05_Command_Structure.md`

---

## References

### Official NetExec Resources

- [NetExec GitHub Repository](https://github.com/Pennyw0rth/NetExec)
- [NetExec Official Documentation](https://www.netexec.wiki/)
- [NetExec Wiki Repository](https://github.com/Pennyw0rth/NetExec-Wiki)
- [Database General Usage](https://www.netexec.wiki/getting-started/database-general-usage)
- [Selecting and Using a Protocol](https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol)

### Source Code References

- `nxc/cli.py`
- `nxc/netexec.py`
- `nxc/connection.py`
- `nxc/logger.py`
- `nxc/loaders/protocolloader.py`
- `nxc/loaders/moduleloader.py`
- `nxc/protocols/`
- `nxc/modules/`

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>