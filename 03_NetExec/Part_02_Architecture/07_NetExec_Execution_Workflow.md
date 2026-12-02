# 07. NetExec Execution Workflow

## 1. Overview

NetExec uses a structured execution workflow to process network assessment commands.

The workflow connects several responsibilities:

- Command-line argument processing.
- Target preparation.
- Protocol loading.
- Database initialization.
- Concurrent target execution.
- Connection establishment.
- Host information collection.
- Authentication.
- Command and module execution.
- Result handling.
- Connection cleanup.

Understanding this workflow helps explain how NetExec operates during real-world assessments.

In this lesson, we will examine three perspectives:

1. The overall application workflow.
2. The per-target connection workflow.
3. The complete assessment workflow.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain NetExec's overall execution workflow.
- Identify the responsibilities of its main execution stages.
- Understand how multiple targets are processed.
- Explain how the protocol execution lifecycle works.
- Understand where authentication and modules fit into the workflow.
- Interpret successful and unsuccessful execution paths.
- Trace a command through the relevant source-code components.
- Design a structured NetExec assessment workflow.

## 3. The Overall Execution Workflow

The execution workflow begins when NetExec receives a command.

Consider the following conceptual example:

```bash
nxc smb <authorized_target> -u <lab_username> -p <lab_password>
```

The application processes this command through several stages.

### 3.1 High-Level Workflow

```text
                  USER COMMAND
                       |
                       v
                  main()
                       |
                       v
                gen_cli_args()
                       |
                       v
               Argument Validation
                       |
                       v
                process_targets()
                       |
                       v
                ProtocolLoader
                       |
                       v
               Protocol Selection
                       |
                       v
                Database Setup
                       |
                       v
                 Module Setup
                       |
                       v
                  start_run()
                       |
                       v
               ThreadPoolExecutor
                       |
                       v
              Target Execution
                       |
                       v
              Connection Lifecycle
                       |
                       v
               Result Processing
                       |
                       v
                Resource Cleanup
```

This diagram represents the main application flow found in `nxc/netexec.py`.

Not every command uses every optional stage. For example, module preparation is relevant when a module is requested.

## 4. Stage 1 — Application Initialization

NetExec begins execution through its main entry point.

Source file:

```text
nxc/netexec.py
```

The main function is:

```python
def main():
    ...
```

During initialization, NetExec prepares the application environment.

Responsibilities include:

- Signal handling.
- First-run setup.
- Command-line argument generation.
- Logging configuration.
- Version and environment information.
- Validation of required options.

The first-run setup is handled through the application's initialization functionality.

The command-line arguments are generated through:

```python
args, version_info = gen_cli_args()
```

This provides the configuration required by the rest of the execution process.

## 5. Stage 2 — Argument Validation

Before processing targets, NetExec checks important command requirements.

For example, a protocol must be selected.

```python
if not args.protocol:
    exit(1)
```

Other checks depend on the selected options.

Examples include:

- SSH key authentication requirements.
- Kerberos cache configuration.
- Database credential identifiers.
- Protocol-specific command requirements.

The purpose of this stage is to prevent invalid configurations from reaching the execution stage.

### Example

```bash
nxc smb --help
```

Displays the available SMB options.

A user should understand the selected protocol's options before starting an assessment.

## 6. Stage 3 — Target Processing

NetExec processes target input through:

```python
targets = process_targets(args)
```

The target parser prepares the target collection used by the execution system.

Examples of supported target formats include:

| Target Type | Example |
|---|---|
| Hostname | `<authorized_hostname>` |
| IPv4 address | `<authorized_ipv4>` |
| CIDR network | `<authorized_network_cidr>` |
| IP range | `<authorized_ip_range>` |
| Target file | `<authorized_targets_file>` |

Conceptually:

```text
               Target Input
                    |
                    v
              process_targets()
                    |
                    v
              Target Collection
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Host A    Host B    Host C
```

The resulting target collection is passed to the execution stage.

Only targets included in the authorized assessment scope should be processed.

## 7. Stage 4 — Protocol Loading

NetExec uses the protocol loader to identify and load the selected protocol implementation.

The relevant source-code component is:

```text
nxc/loaders/protocolloader.py
```

The main execution code performs protocol discovery and loading.

Conceptually:

```python
p_loader = ProtocolLoader()

protocol_path = p_loader.get_protocols()[args.protocol]["path"]

protocol_object = getattr(
    p_loader.load_protocol(protocol_path),
    args.protocol
)
```

This process identifies the selected protocol and retrieves its implementation.

For example:

```bash
nxc smb <authorized_target>
```

Selects the SMB implementation.

```bash
nxc ldap <authorized_target>
```

Selects the LDAP implementation.

The selected protocol determines which connection and operation behavior will be used later.

## 8. Stage 5 — Database Initialization

After loading the protocol, NetExec prepares its associated database implementation.

The application identifies the database path for the selected protocol.

Conceptually:

```python
protocol_db_path = p_loader.get_protocols()[args.protocol]["dbpath"]

protocol_db_object = p_loader.load_protocol(
    protocol_db_path
).database
```

It then creates the database engine and initializes the protocol database.

```python
db_engine = create_db_engine(db_path)

db = protocol_db_object(db_engine)
```

The database provides persistent storage for supported assessment information.

The selected workspace determines where the corresponding database is located.

A simplified structure:

```text
               Workspace
                   |
                   v
             Protocol Selection
                   |
                   v
             Database Path
                   |
                   v
              Database Engine
                   |
                   v
             Protocol Database
```

## 9. Stage 6 — Module Preparation

If the user requests modules, NetExec prepares them before starting target execution.

The module loader is located in:

```text
nxc/loaders/moduleloader.py
```

The application checks whether requested modules exist and whether their configuration is valid.

Conceptually:

```text
              Module Arguments
                     |
                     v
                ModuleLoader
                     |
                     v
               Module Validation
                     |
             +-------+-------+
             |               |
             v               v
           Valid           Invalid
             |               |
             v               v
       Prepare Module    Stop or Report
             |
             v
       Protocol Object
```

This preparation stage helps detect module-related problems before the application starts processing targets.

If no module is requested, this stage may be skipped.

## 10. Stage 7 — Starting Target Execution

The main execution function delegates target processing to:

```python
asyncio.run(start_run(protocol_object, args, db, targets))
```

The `start_run()` function manages the execution of the target collection.

Its implementation uses:

```python
ThreadPoolExecutor
```

The purpose is to process multiple targets concurrently.

### 10.1 Thread Pool Execution

Conceptual example:

```text
                  start_run()
                       |
                       v
               ThreadPoolExecutor
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Worker 1     Worker 2     Worker 3
          |            |            |
          v            v            v
        Host A       Host B       Host C
```

Each worker executes the selected protocol implementation for its assigned target.

The number of workers is controlled by the configured thread count.

Example:

```bash
nxc smb <authorized_targets_file> --threads 5
```

This configures the thread pool to use up to five workers.

The actual number of simultaneously active tasks depends on the number of targets and available execution capacity.

### 10.2 Why Concurrency Matters

Concurrency allows NetExec to process multiple targets without waiting for every target to finish sequentially.

However, increasing the number of threads can also increase:

- CPU usage.
- Memory consumption.
- Network traffic.
- Connection pressure.
- Authentication activity.

A suitable thread count should reflect the size and limitations of the authorized environment.

## 11. Stage 8 — Per-Target Connection Lifecycle

Each target is processed through the selected protocol implementation.

The shared connection lifecycle is defined in:

```text
nxc/connection.py
```

The constructor initializes connection state and prepares target information.

A simplified conceptual sequence:

```text
             Target Received
                    |
                    v
              __init__()
                    |
                    v
               resolver()
                    |
                    v
              proto_flow()
                    |
                    v
           create_conn_obj()
                    |
                    v
             enum_host_info()
                    |
                    v
            print_host_info()
                    |
                    v
                 login()
                    |
                    v
            call_cmd_args()
                    |
                    v
              disconnect()
```

This sequence is based on the current shared lifecycle implementation.

Protocol-specific classes provide the implementation of the relevant methods.

### 11.1 Target Resolution

Before a connection is established, NetExec needs usable address information.

The connection implementation uses:

```python
def resolver(self, target):
    ...
```

This functionality handles target address resolution.

It can use DNS information to determine the appropriate address.

For example:

```text
          Hostname
              |
              v
         DNS Resolution
              |
       +------+------+
       |             |
       v             v
     IPv4          IPv6
       |             |
       +------+------+
              |
              v
        Resolved Address
```

If resolution fails, the connection process cannot proceed normally.

### 11.2 Connection Object Creation

The next important method is:

```python
def create_conn_obj(self):
    ...
```

This method is implemented by protocol-specific classes.

For example, an SMB implementation creates the connection object required for SMB communication.

An SSH implementation uses its own connection mechanism.

The shared connection lifecycle does not require every protocol to use the same network library or connection technique.

### 11.3 Host Information Collection

Once the connection object has been created, the lifecycle continues with:

```python
self.enum_host_info()
```

The protocol implementation can collect information about the remote service or system.

The next step is:

```python
self.print_host_info()
```

This presents the collected host information through the application's output system.

The information available depends on the selected protocol.

## 12. Stage 9 — Authentication

After host information handling, the lifecycle attempts authentication.

The shared connection implementation uses:

```python
if self.login() or (
    self.username == ""
    and self.password == ""
    and self.protocol != "mssql"
    and not self.certificate_auth
):
    self.call_cmd_args()
```

This is an important part of the execution lifecycle.

It shows that command argument execution depends on the authentication result or the applicable no-credential condition.

### 12.1 Credential Processing

Credentials can originate from several supported sources:

- Command-line arguments.
- Credential files.
- Previously stored database credentials.
- Kerberos authentication material.
- Certificate authentication configuration.
- SSH key configuration.

The `login()` method coordinates credential preparation and authentication attempts.

The selected protocol determines how authentication is performed.

### 12.2 Authentication Outcomes

```text
                login()
                   |
          +--------+--------+
          |                 |
          v                 v
       Success           Failure
          |                 |
          v                 v
    Continue Eligible   Skip Auth-Dependent
    Operations          Operations
```

A failed authentication does not necessarily mean that the target connection itself failed.

A service can be reachable while rejecting the supplied credentials.

This distinction is important during troubleshooting.

## 13. Stage 10 — Command Argument Execution

After the required authentication condition is satisfied, NetExec calls:

```python
self.call_cmd_args()
```

This method examines the parsed command arguments.

It identifies methods on the connection object that correspond to enabled arguments and invokes the applicable methods.

Conceptually:

```text
              Parsed Arguments
                     |
                     v
               call_cmd_args()
                     |
                     v
             Enabled Operations
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Method A   Method B   Method C
```

This design allows protocol implementations to expose functionality through methods associated with command-line options.

The exact methods invoked depend on the selected protocol and the arguments supplied.

## 14. Stage 11 — Module Callbacks

Modules are loaded and initialized through the module-loading functionality.

The connection implementation includes:

```python
def call_modules(self):
    ...
```

This method creates a module context and invokes supported callbacks.

Two important callbacks are:

```python
on_login(context, connection)
```

and:

```python
on_admin_login(context, connection)
```

The second callback is conditional on administrative privileges and on the module implementing it.

Conceptually:

```text
              Successful Login
                     |
                     v
               call_modules()
                     |
                     v
                on_login()
                     |
                     v
            Administrative Check
                     |
              +------+------+
              |             |
              v             v
             Yes            No
              |             |
              v             v
        on_admin_login    Continue
              |
              v
         Module Results
```

Not every module defines both callbacks.

The actual behavior depends on the module's implementation and the protocol lifecycle.

## 15. Stage 12 — Result Handling

During execution, NetExec produces information about the operation.

Examples include:

- Host information.
- Connection status.
- Authentication results.
- Enumeration results.
- Module output.
- Errors and exceptions.

The logging system presents information to the user.

The database stores supported assessment information for later review.

Conceptually:

```text
                Execution Results
                        |
                        v
                 Result Handling
                        |
             +----------+----------+
             |                     |
             v                     v
         Logging                Database
             |                     |
             v                     v
       Terminal Output       Persistent Data
```

Not every terminal message is stored in the database.

The exact information persisted depends on the implementation and operation.

## 16. Stage 13 — Cleanup and Resource Management

The connection constructor uses a `finally` block to perform cleanup.

The shared implementation includes:

```python
finally:
    self.logger.debug(f"Closing connection to: {target}")

    with contextlib.suppress(Exception):
        self.conn.close()
```

This is important because cleanup is attempted even when an exception occurs during the connection lifecycle.

The database engine is also disposed after the main execution completes:

```python
try:
    asyncio.run(start_run(protocol_object, args, db, targets))
finally:
    db_engine.dispose()
```

There are therefore different cleanup responsibilities:

| Resource | Cleanup Responsibility |
|---|---|
| Protocol connection | Closes the connection |
| Database engine | Disposes database resources |
| Execution workers | Managed by the thread pool context |
| Logging and application state | Managed by application lifecycle |

Resource management helps maintain predictable behavior during repeated assessments.

## 17. Complete Workflow Example

Now combine the previous stages into one authorized lab scenario.

### Scenario

You have an isolated lab environment containing three Windows machines.

Your goal is to check SMB connectivity and authentication using a dedicated lab account.

### Step 1 — Prepare the Targets

Create an authorized target file:

```text
<authorized_target_1>
<authorized_target_2>
<authorized_target_3>
```

### Step 2 — Inspect Available Options

```bash
nxc smb --help
```

Review the available SMB options.

### Step 3 — Execute the Lab Command

```bash
nxc smb <authorized_targets_file> -u <lab_username> -p <lab_password> --threads 3
```

### Step 4 — Understand the Execution

The command follows this conceptual sequence:

```text
Target File
    |
    v
Argument Processing
    |
    v
Target Parsing
    |
    v
SMB Protocol Loading
    |
    v
SMB Database Initialization
    |
    v
Thread Pool
    |
    +---------------------+
    |                     |
    v                     v
 Target 1              Target 2
    |                     |
    v                     v
 SMB Connection        SMB Connection
    |                     |
    v                     v
 Host Information      Host Information
    |                     |
    v                     v
 Authentication        Authentication
    |                     |
    v                     v
 Result Handling       Result Handling
    |                     |
    +----------+----------+
               |
               v
         Target 3 Processed
               |
               v
         Final Execution
               |
               v
          Resource Cleanup
```

The diagram illustrates the relationship between target concurrency and per-target execution.

The actual scheduling order is not guaranteed.

### Step 5 — Review the Results

Review:

- Which targets were reachable.
- Which targets returned SMB information.
- Which authentication attempts succeeded.
- Which targets produced errors.
- Whether the results were stored in the selected workspace.

### Step 6 — Document the Assessment

Record:

- Assessment scope.
- Target list.
- Selected protocol.
- Authentication method.
- Thread configuration.
- Results.
- Errors.
- Follow-up actions.

## 18. Common Execution Problems

Understanding the workflow makes troubleshooting more systematic.

| Problem | Possible Stage | What to Check |
|---|---|---|
| Invalid command | Argument processing | Protocol and command options |
| Target not recognized | Target processing | Target format |
| DNS resolution failure | Target resolution | Hostname and DNS configuration |
| Connection refused | Connection creation | Service availability and port |
| Authentication failure | Login | Credentials and authentication method |
| Module not found | Module preparation | Module name and installation |
| Permission denied | Operation execution | Account privileges |
| Database error | Database initialization | Workspace and database state |
| Unexpected exception | Multiple stages | Debug logs and exception details |

### 18.1 Troubleshooting Strategy

Use a stage-based approach:

1. Verify the command syntax.
2. Verify the target input.
3. Check name resolution.
4. Check whether the service is reachable.
5. Verify the selected protocol.
6. Review authentication configuration.
7. Check required permissions.
8. Inspect module configuration.
9. Review application logs.
10. Verify database and workspace state.

Avoid changing multiple settings simultaneously. Isolate the failing stage first.

## 19. Practical Exercises

### Exercise 1 — Trace the Main Workflow

Open:

```text
nxc/netexec.py
```

Find:

```python
def main():
```

Identify the order of these operations:

- `gen_cli_args()`
- `process_targets(args)`
- `ProtocolLoader()`
- `create_db_engine()`
- `start_run()`

Write a short explanation of why each operation is necessary.

### Exercise 2 — Analyze the Connection Lifecycle

Open:

```text
nxc/connection.py
```

Find:

```python
def proto_flow(self):
```

Identify the sequence of:

- `proto_logger()`
- `create_conn_obj()`
- `enum_host_info()`
- `print_host_info()`
- `login()`
- `call_cmd_args()`

Explain why `call_cmd_args()` is conditional.

### Exercise 3 — Understand Concurrent Execution

Find:

```python
def start_run(protocol_obj, args, db, targets):
```

Identify:

1. Where the thread pool is created.
2. How the worker count is configured.
3. How individual targets are submitted.
4. How worker results are collected.
5. How exceptions from workers are handled.

### Exercise 4 — Understand Module Execution

Find:

```python
def call_modules(self):
```

Answer:

1. How are modules iterated?
2. What is the purpose of the module context?
3. When is `on_login()` called?
4. Under which condition is `on_admin_login()` called?

### Exercise 5 — Design an Assessment Workflow

Create a workflow for an authorized lab containing:

- Three Windows hosts.
- One SMB assessment.
- One dedicated lab account.
- A separate workspace.
- A documented result report.

Your workflow should include preparation, execution, verification, and reporting.

## 20. Knowledge Check

### Question 1

Which function generates NetExec's command-line arguments?

A. `gen_cli_args()`  
B. `create_db_engine()`  
C. `disconnect()`  
D. `call_modules()`

### Question 2

Which function prepares the supplied targets?

A. `print_host_info()`  
B. `process_targets()`  
C. `login()`  
D. `proto_logger()`

### Question 3

Which component loads the selected protocol implementation?

A. `ProtocolLoader`  
B. `ThreadPoolExecutor`  
C. `Context`  
D. `NXCAdapter`

### Question 4

What is the purpose of `start_run()`?

A. To create documentation  
B. To manage target execution  
C. To remove workspaces  
D. To generate credentials  

### Question 5

What does `ThreadPoolExecutor` provide?

A. Concurrent task execution  
B. DNS record creation  
C. Credential encryption  
D. Module documentation  

### Question 6

Which method coordinates the per-target protocol lifecycle?

A. `proto_flow()`  
B. `process_targets()`  
C. `main()`  
D. `gen_cli_args()`

### Question 7

What happens after `create_conn_obj()` succeeds in the shared lifecycle?

A. Host information collection begins  
B. NetExec always exits  
C. The database is deleted  
D. The target list is regenerated  

### Question 8

When is `on_admin_login()` called?

A. Whenever a target is supplied  
B. When administrative privileges are present and the module implements the callback  
C. Before protocol selection  
D. During argument parsing  

### Question 9

Why does the connection constructor use a `finally` block?

A. To guarantee an attempt at connection cleanup  
B. To change authentication methods  
C. To load additional modules  
D. To select a workspace  

### Question 10

What is the purpose of `db_engine.dispose()`?

A. To release database engine resources  
B. To close every network service on the target  
C. To remove all assessment results  
D. To reset the command-line arguments  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | A |

## 21. Key Takeaways

- NetExec begins execution through its main entry point.
- Command-line arguments are generated and validated before target execution.
- `process_targets()` prepares the target collection.
- `ProtocolLoader` identifies and loads the selected protocol.
- The database is initialized for the selected workspace and protocol.
- Modules are prepared when requested.
- `start_run()` coordinates target execution.
- `ThreadPoolExecutor` supports concurrent processing.
- Each target follows the shared connection lifecycle.
- `proto_flow()` coordinates connection setup, host information, authentication, and command execution.
- Modules can respond to login and administrative login events.
- Results are handled through logging and persistent storage.
- Connection and database resources are cleaned up at the appropriate lifecycle boundaries.

## 22. Next Lesson

**Lesson 08 — Understanding NetExec Protocols**

In the next lesson, we will move from the general execution workflow to the protocol layer.

We will examine why NetExec supports multiple protocols, how protocol implementations differ, and how to choose the appropriate protocol for different network assessment tasks.

## 23. References

1. NetExec Official GitHub Repository  
   https://github.com/Pennyw0rth/NetExec

2. Main Execution Logic — `nxc/netexec.py`  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/netexec.py

3. Shared Connection Lifecycle — `nxc/connection.py`  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/connection.py

4. Protocol Loader  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/loaders

5. NetExec Protocol Implementations  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/protocols

6. NetExec Module Implementations  
   https://github.com/Pennyw0rth/NetExec/tree/main/nxc/modules

7. NetExec Development Guidelines — `AGENTS.md`  
   https://github.com/Pennyw0rth/NetExec/blob/main/AGENTS.md

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>