# 06. How NetExec Works

## 1. Overview

NetExec processes commands through a sequence of coordinated operations.

When a user executes a command, NetExec must interpret the arguments, identify the requested protocol, process the targets, initialize the appropriate protocol implementation, establish connections, perform the requested operations, and handle the results.

Understanding this execution process makes it easier to:

- Understand what happens after a command is submitted.
- Identify where an operation fails.
- Understand how authentication is performed.
- Follow the relationship between protocol implementations and modules.
- Interpret NetExec's output.
- Explore the source code more effectively.

This lesson examines the execution lifecycle from command submission to connection cleanup.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain how NetExec starts processing a command.
- Describe how arguments and targets are processed.
- Understand protocol loading and initialization.
- Explain how connections are established.
- Describe the authentication and operation stages.
- Understand how modules participate in execution.
- Explain how results are handled.
- Identify the responsibilities of important source-code files.

## 3. The Complete Execution Process

A NetExec command passes through several stages.

The following diagram illustrates a simplified execution sequence:

```text
                  USER COMMAND
                       |
                       v
                 CLI ARGUMENTS
                       |
                       v
                ARGUMENT PARSING
                       |
                       v
                INPUT VALIDATION
                       |
                       v
                TARGET PROCESSING
                       |
                       v
                PROTOCOL LOADING
                       |
                       v
                DATABASE INITIALIZATION
                       |
                       v
                 EXECUTION START
                       |
                       v
              TARGET CONNECTION
                       |
                       v
              HOST INFORMATION
                       |
                       v
                AUTHENTICATION
                       |
                       v
              REQUESTED OPERATION
                       |
                       v
                RESULT HANDLING
                       |
                       v
               CONNECTION CLEANUP
```

This is a conceptual overview. Some operations are protocol-dependent, and individual implementations may perform additional steps or organize them differently.

## 4. Stage 1 — Command Submission

The process begins when the user enters a command.

Example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

NetExec receives the command through its command-line interface.

At this point, the application needs to identify:

- The selected protocol.
- The requested targets.
- The supplied credentials.
- Optional execution settings.
- Requested modules, if any.

The CLI provides the input required by the subsequent execution stages.

## 5. Stage 2 — Argument Parsing

NetExec parses the command-line arguments and prepares the configuration used during execution.

Important information includes:

| Argument Category | Example | Purpose |
|---|---|---|
| Protocol | `smb` | Selects the protocol |
| Target | `<authorized_target>` | Identifies the target |
| Username | `-u` | Supplies the username |
| Password | `-p` | Supplies the password |
| Module | `-M` | Selects a module |
| Threads | `--threads` | Controls concurrent execution |
| Workspace | `--workspace` | Selects the working database workspace |

The exact available options depend on the selected protocol and NetExec version.

### 5.1 Input Validation

Before execution begins, NetExec checks important command requirements.

Examples include:

- A protocol must be selected.
- Required arguments must be present.
- Requested modules must exist.
- Some protocol-specific authentication requirements must be satisfied.
- Credential references must be processed correctly.

An invalid command may terminate before any network connection is attempted.

For example:

```bash
nxc --help
```

Displays general command information.

```bash
nxc smb --help
```

Displays SMB-specific options.

## 6. Stage 3 — Target Processing

NetExec prepares the targets supplied by the user.

Supported target formats include:

- Hostnames.
- Individual IP addresses.
- CIDR networks.
- IP ranges.
- Files containing target lists.
- Combinations of supported target formats.

Examples:

```bash
nxc smb <authorized_target>
```

```bash
nxc smb <authorized_network_cidr>
```

```bash
nxc smb <authorized_targets_file>
```

Target processing converts the supplied input into the targets that will be handled during execution.

A simplified representation:

```text
             User Target Input
                     |
                     v
              Target Processing
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Host A     Host B     Host C
          |          |          |
          v          v          v
       Execution  Execution  Execution
```

Each target is handled through the selected protocol implementation.

## 7. Stage 4 — Protocol Loading

After target processing, NetExec identifies the implementation associated with the selected protocol.

For example:

```bash
nxc smb <authorized_target>
```

Selects the SMB implementation.

```bash
nxc ldap <authorized_target>
```

Selects the LDAP implementation.

The protocol loader is responsible for locating and loading the appropriate implementation.

The main source-code file involved in command execution is:

```text
nxc/
└── netexec.py
```

The protocol implementations are organized under:

```text
nxc/
└── protocols/
    ├── smb.py
    ├── ldap.py
    ├── winrm.py
    ├── mssql.py
    ├── ssh.py
    └── rdp.py
```

This separation allows NetExec to select the implementation required by the user's command.

## 8. Stage 5 — Database Initialization

NetExec initializes the database associated with the selected workspace and protocol.

The database supports persistent assessment information.

For example, a command using SMB operates with the corresponding SMB database implementation.

Conceptually:

```text
               NetExec Command
                      |
                      v
               Workspace Selection
                      |
                      v
               Protocol Selection
                      |
                      v
                Database Loading
                      |
                      v
               Database Connection
```

The database can support the organization of information such as:

- Hosts.
- Credentials.
- Shares.
- Other protocol-specific assessment information.

The exact data collected depends on the protocol and operation.

## 9. Stage 6 — Execution Start

Once the required initialization has been completed, NetExec starts processing the targets.

The main execution logic uses a thread pool to manage target processing.

This allows multiple targets to be handled concurrently, depending on the configured thread count.

Example:

```bash
nxc smb <authorized_targets_file> --threads 5
```

This configures a maximum of five worker threads for the target execution process.

Conceptual representation:

```text
                NetExec Execution
                        |
                        v
                 Thread Pool
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Worker 1      Worker 2      Worker 3
          |             |             |
          v             v             v
        Host A        Host B        Host C
```

Concurrency can improve performance when processing multiple targets.

However, increasing the thread count also increases resource usage and may affect network stability.

## 10. Stage 7 — Connection Creation

For each target, NetExec initializes the selected protocol implementation.

The connection lifecycle is organized around the base connection implementation.

Important source file:

```text
nxc/connection.py
```

The connection initialization process includes target resolution and preparation of connection-related information.

Important responsibilities include:

| Method | Responsibility |
|---|---|
| `__init__()` | Initializes connection state and prepares target information |
| `resolver()` | Resolves target address information |
| `proto_flow()` | Coordinates the protocol execution lifecycle |
| `create_conn_obj()` | Creates the protocol-specific connection object |
| `disconnect()` | Provides protocol-specific cleanup behavior |

The exact implementation of connection creation depends on the selected protocol.

For example, SMB and SSH require different connection mechanisms.

## 11. Stage 8 — Host Information Collection

After a connection object has been created successfully, the protocol implementation can collect host information.

The base lifecycle identifies two important methods:

```python
def enum_host_info(self):
    pass

def print_host_info(self):
    pass
```

These are base implementation methods intended to be implemented or overridden by protocol-specific classes.

Their responsibilities are:

| Method | Responsibility |
|---|---|
| `enum_host_info()` | Collects available host information |
| `print_host_info()` | Presents host information |

For example, SMB may collect information about the remote Windows environment.

SSH may collect information about the remote SSH service and its version.

Not every protocol provides the same host information.

## 12. Stage 9 — Authentication

Authentication determines whether the supplied credentials can establish an authenticated session.

NetExec supports different authentication methods depending on the protocol.

Examples include:

- Username and password.
- NTLM hashes.
- Kerberos authentication.
- SSH key authentication.
- Certificate-based authentication where supported.

The base connection implementation defines authentication-related methods such as:

```python
def kerberos_login(self, domain, username, password="", ntlm_hash="", aesKey="", kdcHost="", useCache=False):
    pass

def plaintext_login(self, username, password):
    pass

def hash_login(self, domain, username, ntlm_hash):
    pass
```

These methods represent shared authentication interfaces. Their actual behavior is implemented according to the protocol.

### 12.1 Authentication Results

Authentication can produce different outcomes.

```text
              Authentication
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Success     Failure    Error
          |          |          |
          v          v          v
      Continue    Report     Handle
      Operation   Failure    Exception
```

A successful login does not automatically grant administrative privileges.

NetExec may perform additional checks to determine the permissions associated with the authenticated account.

### 12.2 Authentication vs. Authorization

These concepts must not be confused.

| Authentication | Authorization |
|---|---|
| Determines identity | Determines permissions |
| Verifies credentials | Evaluates access rights |
| Answers: Who are you? | Answers: What can you do? |

For example, a user may successfully authenticate to an SMB service but still lack permission to access a particular administrative resource.

## 13. Stage 10 — Requested Operations

After the required connection and authentication stages, NetExec can perform the requested operation.

Depending on the command, this may include:

- Enumeration.
- Information collection.
- Share discovery.
- User and group information collection.
- Remote management operations.
- Module execution.

Not every operation requires the same authentication level.

Some information may be available without credentials, while other operations require authenticated access or specific privileges.

The protocol implementation determines which operations are available.

## 14. Stage 11 — Module Execution

Modules extend the operations available through NetExec.

A user can select a module using the module option.

Example syntax:

```bash
nxc <protocol> <authorized_target> -M <module_name>
```

Module loading and execution are integrated into the protocol lifecycle.

A module may define callbacks such as:

```python
class NXCModule:

    name = "example module"
    description = "Example module"
    supported_protocols = []

    def options(self, context, module_options):
        pass

    def on_login(self, context, connection):
        pass
```

This is a simplified structural example.

### 14.1 Module Lifecycle

A conceptual module lifecycle:

```text
               Module Selection
                      |
                      v
                 Module Loading
                      |
                      v
               Option Processing
                      |
                      v
              Protocol Execution
                      |
                      v
              Authentication Event
                      |
                      v
               Module Callback
                      |
                      v
                Module Results
```

The actual callback sequence depends on the module and the protocol lifecycle.

For example, a module implementing `on_login()` can perform its defined behavior after a successful login event.

Modules should only be used in authorized environments and with their documented protocol requirements.

## 15. Stage 12 — Result Processing

After an operation completes, NetExec handles the resulting information.

Results may include:

- Successful connections.
- Failed connections.
- Authentication results.
- Host information.
- Enumeration output.
- Module results.
- Error messages.

NetExec uses its logging and output infrastructure to communicate these results.

A simplified result flow:

```text
              Operation Result
                      |
                      v
               Result Handling
                      |
          +-----------+-----------+
          |                       |
          v                       v
     Terminal Output         Database Storage
          |                       |
          v                       v
      User Review             Later Analysis
```

Not every message or result is necessarily stored in the database.

The terminal output and persistent database serve different purposes.

## 16. Stage 13 — Connection Cleanup

After processing a target, NetExec must clean up the connection and release resources.

The base connection implementation includes cleanup handling in its connection lifecycle.

The protocol implementation may provide its own `disconnect()` behavior.

Connection cleanup is important because it helps prevent:

- Unnecessary open connections.
- Resource exhaustion.
- Unreleased network sessions.
- Inconsistent execution state.

The connection lifecycle also handles exceptions so that unexpected failures can be reported.

A simplified lifecycle:

```text
             Connection Created
                     |
                     v
              Operation Starts
                     |
                     v
              Operation Ends
                     |
                     v
              Cleanup Process
                     |
                     v
              Connection Closed
```

## 17. Following the Source Code

Understanding the execution process becomes easier when you know where to look in the NetExec repository.

Important files:

| Source File | Main Responsibility |
|---|---|
| `nxc/netexec.py` | Main command execution and initialization |
| `nxc/connection.py` | Shared connection lifecycle |
| `nxc/protocols/smb.py` | SMB implementation |
| `nxc/protocols/ldap.py` | LDAP implementation |
| `nxc/protocols/ssh.py` | SSH implementation |
| `nxc/loaders/protocolloader.py` | Protocol loading |
| `nxc/loaders/moduleloader.py` | Module loading |
| `nxc/modules/` | Module implementations |
| `nxc/database.py` | Database-related functionality |

Source-code organization can change between releases. Always inspect the repository version you are studying rather than assuming that every historical implementation has the same structure.

### 17.1 Important Methods to Recognize

The following methods are particularly useful when exploring protocol implementations:

```python
proto_logger()
create_conn_obj()
enum_host_info()
print_host_info()
check_if_admin()
plaintext_login()
hash_login()
kerberos_login()
disconnect()
proto_flow()
```

You do not need to understand every implementation immediately.

Start by identifying where each responsibility is handled.

## 18. Practical Exercises

### Exercise 1 — Explore the Main Entry Point

Open:

```text
nxc/netexec.py
```

Find the `main()` function.

Identify:

1. Where command-line arguments are obtained.
2. Where targets are processed.
3. Where the protocol implementation is loaded.
4. Where the database is initialized.
5. Where execution is started.

### Exercise 2 — Explore the Connection Lifecycle

Open:

```text
nxc/connection.py
```

Find:

```python
def proto_flow(self):
```

Identify the lifecycle methods called from this method.

Write down the order in which they appear in the current repository version.

### Exercise 3 — Compare Protocol Implementations

Open:

```text
nxc/protocols/smb.py
```

Then:

```text
nxc/protocols/ssh.py
```

Compare:

- Connection creation.
- Host information collection.
- Authentication.
- Cleanup.

Explain which responsibilities are shared conceptually and which are protocol-specific.

### Exercise 4 — Explore a Module

Open:

```text
nxc/modules/example_module.py
```

Identify:

1. The `NXCModule` class.
2. The module metadata.
3. The `options()` method.
4. The `on_login()` callback.

Explain how a module interacts with the protocol execution lifecycle.

### Exercise 5 — Draw the Execution Flow

Create your own diagram showing:

```text
Command
  |
Argument Processing
  |
Target Processing
  |
Protocol Loading
  |
Connection
  |
Authentication
  |
Operation
  |
Result
  |
Cleanup
```

Add the module system and database layer to the appropriate positions.

## 19. Knowledge Check

### Question 1

Which file contains the main command execution logic?

A. `nxc/netexec.py`  
B. `nxc/modules/example_module.py`  
C. `README.md`  
D. `nxc/database.py`

### Question 2

What is the purpose of target processing?

A. To format terminal output  
B. To prepare supplied targets for execution  
C. To create modules  
D. To authenticate users  

### Question 3

Which method coordinates the protocol connection lifecycle?

A. `options()`  
B. `proto_flow()`  
C. `main_help()`  
D. `print_banner()`

### Question 4

What is the responsibility of `create_conn_obj()`?

A. Creating a protocol-specific connection object  
B. Exporting database records  
C. Formatting a report  
D. Parsing README files  

### Question 5

What happens after a connection object is successfully created?

A. NetExec immediately exits  
B. The protocol lifecycle can continue with host information collection  
C. The workspace is deleted  
D. The CLI is restarted  

### Question 6

What is the difference between authentication and authorization?

A. They are identical  
B. Authentication verifies identity; authorization determines permissions  
C. Authentication stores output; authorization closes connections  
D. Authorization selects the protocol  

### Question 7

What is the purpose of the module system?

A. To extend protocol operations  
B. To replace the CLI  
C. To remove the database  
D. To disable authentication  

### Question 8

Why is connection cleanup important?

A. It changes the target IP address  
B. It releases resources and closes connections  
C. It installs additional protocols  
D. It modifies credentials  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | B |
| 4 | A |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |

## 20. Key Takeaways

- NetExec processes commands through a coordinated execution lifecycle.
- Argument parsing prepares the configuration required for execution.
- Target processing prepares systems for protocol operations.
- Protocol loaders select the appropriate implementation.
- Database initialization provides persistent assessment storage.
- Thread pools support concurrent target processing.
- The connection lifecycle coordinates protocol-specific operations.
- Authentication verifies credentials, while authorization determines permissions.
- Modules extend the functionality of protocol implementations.
- Result handling presents and stores supported information.
- Connection cleanup releases resources and closes sessions.
- Source-code exploration is an important part of understanding NetExec.

## 21. Next Lesson

**Lesson 07 — NetExec Execution Workflow**

In the next lesson, we will examine the execution workflow from a more practical perspective.

We will connect the command structure, target processing, protocol selection, authentication, enumeration, module execution, and result handling into complete workflows.

## 22. References

1. NetExec Official GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

2. Main Execution Logic — `nxc/netexec.py`  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

3. Connection Lifecycle — `nxc/connection.py`  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py

4. NetExec Protocol Implementations  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/protocols

5. NetExec Module Example  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/modules/example_module.py

6. NetExec Development Guidelines — `AGENTS.md`  
   https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md

7. NetExec Wiki — Target Formats  
   https://github.com/Pennyw0rth/NetExec-Wiki/blob/main/getting-started/target-formats.md

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>