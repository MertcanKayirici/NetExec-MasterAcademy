# 15. VNC and NFS Protocols

## 1. Overview

This lesson covers two additional network protocols supported by NetExec:

- **VNC (Virtual Network Computing):** Provides graphical remote desktop access.
- **NFS (Network File System):** Provides network-based file system sharing.

Although both protocols enable remote access to resources, they serve different purposes.

VNC allows users to view and interact with a remote graphical desktop.

NFS allows systems to access remote directories and files as if they were part of a local file system.

From a security assessment perspective, these protocols introduce different risks:

- VNC may expose graphical sessions through weak or missing authentication.
- NFS may expose sensitive files through incorrectly configured exports and permissions.

NetExec provides protocol-specific functionality for both services.

This lesson examines their architecture, authentication, network communication, security considerations, and practical NetExec usage.

## 2. Learning Objectives

By the end of this lesson, you will be able to:

- Explain the purpose of VNC and NFS.
- Understand the VNC client-server architecture.
- Identify the Remote Framebuffer protocol.
- Understand VNC authentication and security types.
- Identify common VNC ports.
- Understand the NFS client-server architecture.
- Distinguish NFSv3 from NFSv4.
- Explain NFS exports and mount operations.
- Understand UID and GID mapping.
- Identify common NFS permission risks.
- Use NetExec to enumerate VNC and NFS services.
- Understand NetExec screenshot and NFS file operation capabilities.

## 3. VNC Fundamentals

VNC stands for **Virtual Network Computing**.

It is a remote desktop technology that allows a user to view and interact with another computer through a network connection.

VNC is based on the Remote Framebuffer (RFB) protocol.

The RFB protocol provides a mechanism for transmitting graphical information from a remote server to a client.

VNC is commonly used for:

- Remote desktop administration.
- Technical support.
- Accessing Linux graphical environments.
- Managing remote workstations.
- Accessing virtual machines.
- Remote system monitoring.

### 3.1 VNC Characteristics

| Characteristic | Description |
|---|---|
| Protocol | Remote Framebuffer (RFB) |
| Architecture | Client-server |
| Default Port | TCP 5900 |
| Display-Based Ports | Commonly 5900 + display number |
| Authentication | Depends on implementation |
| Main Purpose | Remote graphical access |
| Common Platforms | Linux, Windows, macOS |

Different VNC implementations may support different authentication and encryption mechanisms.

### 3.2 VNC Client

The VNC client connects to a remote VNC server.

Common VNC clients include:

- TigerVNC Viewer.
- RealVNC Viewer.
- TightVNC Viewer.
- Remmina.

A client typically receives graphical updates and sends keyboard and mouse input.

### 3.3 VNC Server

The VNC server provides access to a graphical desktop.

It is responsible for:

- Accepting incoming connections.
- Negotiating RFB capabilities.
- Selecting an authentication mechanism.
- Sending screen updates.
- Receiving keyboard and mouse input.

## 4. VNC Architecture

VNC follows a client-server architecture.

The client establishes a connection to the server and negotiates the RFB protocol.

```text id="7x3p2m"
                  VNC CLIENT
                       |
                       |
                  TCP CONNECTION
                       |
                       v
                  VNC SERVER
                       |
                       |
                 RFB HANDSHAKE
                       |
                       v
              SECURITY NEGOTIATION
                       |
                       v
                AUTHENTICATION
                       |
                       v
              GRAPHICAL SESSION
                       |
             +---------+---------+
             |                   |
             v                   v
        SCREEN UPDATES      USER INPUT
             |                   |
             +---------+---------+
                       |
                       v
                REMOTE DESKTOP
```

### 4.1 Remote Framebuffer Protocol

RFB is the underlying protocol used by VNC.

It communicates graphical information between the server and client.

Its responsibilities include:

- Protocol version negotiation.
- Security type negotiation.
- Authentication.
- Pixel format negotiation.
- Screen updates.
- Keyboard input.
- Pointer input.

The server sends graphical updates to the client.

The client sends user input to the server.

### 4.2 RFB Version Negotiation

During connection establishment, the client and server exchange RFB version strings.

Example:

```text id="7a8b9c"
RFB 003.008
```

This represents RFB protocol version 3.8.

The version information helps the client and server determine which protocol behavior they can use.

A version banner alone does not establish whether a server is vulnerable or securely configured.

## 5. VNC Network Ports

VNC commonly uses TCP port 5900.

Traditional VNC implementations may use display-based port numbering.

| Display | Common TCP Port |
|---|---:|
| `:0` | 5900 |
| `:1` | 5901 |
| `:2` | 5902 |
| `:3` | 5903 |

For example:

```text id="f7d2a1"
VNC Server: 192.0.2.30
Display: :1
Port: 5901
```

Some implementations use custom ports or additional services.

Always verify the actual listening port.

## 6. VNC Connection Establishment

A simplified VNC connection process:

```text id="9d4e2f"
                   VNC CLIENT
                        |
                        v
                 TCP CONNECTION
                        |
                        v
                RFB VERSION EXCHANGE
                        |
                        v
              SECURITY TYPE NEGOTIATION
                        |
                        v
                 AUTHENTICATION
                        |
                        v
              INITIALIZATION MESSAGE
                        |
                        v
               PIXEL FORMAT SETUP
                        |
                        v
                GRAPHICAL UPDATES
                        |
                        v
                 REMOTE INPUT
```

### 6.1 TCP Connection

The client connects to the VNC server.

The default port is TCP 5900.

### 6.2 RFB Version Exchange

The client and server exchange RFB version information.

This establishes the protocol version used for the session.

### 6.3 Security Type Negotiation

The server advertises supported security types.

The client selects a compatible mechanism.

Examples include:

- None.
- VNC Authentication.
- TLS-based security mechanisms supported by particular implementations.

The available security types depend on the RFB version and VNC server implementation.

### 6.4 Authentication

The selected authentication mechanism is used to verify the client.

If authentication succeeds, the connection proceeds.

### 6.5 Desktop Initialization

The server sends information about the remote desktop.

This includes information such as:

- Framebuffer dimensions.
- Pixel format.
- Desktop name.

### 6.6 Graphical Communication

The server sends screen updates.

The client sends keyboard and pointer events.

This allows the user to interact with the remote desktop.

## 7. VNC Authentication

VNC authentication varies by implementation.

Some servers support password-based authentication, while others provide additional security mechanisms.

### 7.1 No Authentication

Some VNC servers may allow connections without authentication.

This is represented by the RFB security type named `None`.

A server that permits unauthenticated access may expose its graphical desktop to anyone who can reach the service.

This is a serious security configuration issue.

### 7.2 VNC Authentication

Traditional VNC Authentication uses a challenge-response mechanism.

At a high level:

1. The server generates a random challenge.
2. The client processes the challenge using the configured password.
3. The client sends the resulting response.
4. The server verifies the response.

The traditional VNC Authentication mechanism has important cryptographic limitations.

In particular, its legacy password processing uses only the first eight password characters.

It should not be treated as equivalent to modern password-based authentication protocols.

### 7.3 Modern Security Mechanisms

Some VNC implementations support stronger security options.

These may include:

- TLS encryption.
- Stronger authentication mechanisms.
- Certificate-based authentication.
- Additional access controls.

The exact capabilities depend on the implementation.

### 7.4 VNC Security Comparison

| Configuration | Security Consideration |
|---|---|
| No Authentication | Anyone with network access may connect |
| Traditional VNC Authentication | Uses an older challenge-response mechanism |
| TLS-Protected VNC | Protects communication in transit |
| Strong Authentication | Improves identity verification |
| Network-Restricted VNC | Reduces exposure to unauthorized clients |

## 8. VNC Security Risks

### 8.1 Unauthenticated Desktop Access

An unauthenticated VNC service may expose the complete graphical desktop.

Potential consequences include:

- Unauthorized desktop viewing.
- Access to open applications.
- Exposure of sensitive information.
- Unauthorized interaction with the system.

Recommendations:

- Require authentication.
- Restrict network access.
- Disable unnecessary VNC services.
- Monitor remote desktop connections.

### 8.2 Weak Authentication

Weak or outdated authentication mechanisms may increase the risk of unauthorized access.

Recommendations:

- Use modern authentication options.
- Avoid relying on legacy VNC Authentication alone.
- Use unique credentials.
- Restrict access through network controls.

### 8.3 Unencrypted Communication

Some VNC configurations do not encrypt the entire communication channel.

Depending on the implementation, sensitive information may be exposed to network observers.

Recommendations:

- Use TLS-protected configurations.
- Use secure tunnels where appropriate.
- Avoid exposing VNC directly to untrusted networks.

### 8.4 Excessive Network Exposure

VNC services should not be accessible from networks that do not require remote desktop access.

Recommendations:

- Restrict access through firewalls.
- Use VPN connectivity.
- Apply source IP restrictions.
- Monitor connection attempts.

## 9. How NetExec Interacts with VNC

NetExec includes a VNC protocol implementation.

The implementation is located in:

```text id="b3d2c4"
nxc/
└── protocols/
    └── vnc.py
```

The implementation uses the `aardwolf` library for VNC communication.

NetExec's VNC functionality includes:

- RFB service identification.
- RFB version detection.
- Security type detection.
- Authentication testing.
- No-authentication detection.
- Screenshot collection.

Unlike protocols such as SMB or WinRM, VNC does not provide the same general-purpose command execution capabilities through NetExec.

### 9.1 View VNC Options

```bash id="a2c4e6"
nxc vnc --help
```

This displays the VNC-specific options supported by the installed version.

### 9.2 Basic VNC Service Identification

```bash id="c5d7e9"
nxc vnc <authorized_target>
```

This attempts to identify the VNC service.

The output may contain:

- RFB version.
- Security type information.
- No-authentication status.

### 9.3 Test VNC Password Authentication

```bash id="d8f0a2"
nxc vnc <authorized_target> -p <lab_password>
```

VNC authentication is password-oriented.

The exact authentication behavior depends on the server's supported security types.

### 9.4 Specify a Custom Port

```bash id="e1a3c5"
nxc vnc <authorized_target> --port 5901 -p <lab_password>
```

Use the actual VNC port configured on the authorized lab server.

### 9.5 Capture a Screenshot

NetExec supports screenshot collection from an accessible VNC desktop.

Example:

```bash id="f4b6d8"
nxc vnc <authorized_target> -p <lab_password> --screenshot
```

The screenshot is saved in NetExec's screenshot directory.

The implementation uses a configurable screen collection delay.

Check the installed version's help output for the corresponding timing option.

Only capture desktops included in the assessment authorization.

### 9.6 Understanding No-Authentication Detection

NetExec performs an RFB handshake and examines the security types advertised by the server.

If the server advertises the `None` security type, NetExec can identify that unauthenticated access may be supported.

This is a security finding that should be investigated.

It does not automatically mean that every VNC operation or desktop session is accessible in every configuration.

## 10. NFS Fundamentals

NFS stands for **Network File System**.

It is a network protocol that allows a client to access files and directories stored on a remote server.

NFS is commonly used in Linux and Unix environments.

It is designed to make remote file systems accessible through a directory structure.

Common use cases include:

- Shared storage.
- Centralized file repositories.
- Application data storage.
- Virtualization environments.
- Linux server infrastructure.
- Shared development directories.

### 10.1 NFS Characteristics

| Characteristic | Description |
|---|---|
| Protocol | Network File System |
| Architecture | Client-server |
| Default NFS Port | TCP/UDP 2049 |
| RPC Portmapper | Commonly TCP/UDP 111 |
| Common Platforms | Linux and Unix |
| Main Purpose | Remote file system access |
| Permissions | UID, GID, export rules, filesystem permissions |

NFS behavior differs between protocol versions.

### 10.2 NFS Client

The NFS client requests access to a remote file system.

It can:

- Discover available exports.
- Mount remote directories.
- Read permitted files.
- Write permitted files.
- Access directories.
- Unmount remote file systems.

### 10.3 NFS Server

The NFS server provides exported directories.

It controls which clients can access each export and which operations are permitted.

The server uses export configuration and filesystem permissions to control access.

## 11. NFS Architecture

NFS follows a client-server architecture.

```text id="g7i9k1"
                  NFS CLIENT
                       |
                       |
                RPC COMMUNICATION
                       |
                       v
                  NFS SERVER
                       |
                       |
                 EXPORT DISCOVERY
                       |
                       v
                 MOUNT REQUEST
                       |
                       v
               FILESYSTEM ACCESS
                       |
             +---------+---------+
             |                   |
             v                   v
          READ FILES         WRITE FILES
             |                   |
             +---------+---------+
                       |
                       v
                REMOTE STORAGE
```

### 11.1 Remote Procedure Call (RPC)

NFS uses Remote Procedure Call mechanisms.

RPC allows a client to request operations from a remote service.

For example:

- Listing directories.
- Reading files.
- Writing files.
- Retrieving file attributes.
- Mounting exports.

### 11.2 Portmapper and RPCbind

RPC services may use dynamically assigned ports.

The portmapper or rpcbind service helps clients discover the network ports associated with RPC services.

The common port is:

| Port | Protocol | Purpose |
|---|---|---|
| 111 | TCP/UDP | Portmapper / rpcbind |

### 11.3 NFS Service Port

NFS commonly uses port 2049.

| Port | Protocol | Purpose |
|---|---|---|
| 2049 | TCP/UDP | NFS service |

The actual transport and port configuration depend on the NFS version and server configuration.

NFSv3 commonly uses additional RPC services, which may use dynamically assigned ports.

NFSv4 generally uses TCP port 2049 and does not require the separate MOUNT protocol for normal client access.

## 12. NFS Versions

Two important NFS versions are NFSv3 and NFSv4.

### 12.1 NFSv3

NFSv3 is a widely deployed version of the protocol.

Important characteristics:

- Uses RPC-based communication.
- Uses the separate MOUNT protocol.
- Commonly relies on UID and GID values for identity mapping.
- May require additional RPC services and ports.
- Supports file access operations and export management.

NFSv3 does not provide the same integrated security architecture as NFSv4.

### 12.2 NFSv4

NFSv4 introduces improvements to the protocol.

Important characteristics:

- Uses TCP port 2049 by default.
- Integrates file system operations more closely.
- Supports stateful operations.
- Provides improved locking mechanisms.
- Supports stronger authentication and security integration.
- Uses a more unified namespace model.

NFSv4.1 and later versions introduce additional capabilities.

### 12.3 NFS Version Comparison

| Feature | NFSv3 | NFSv4 |
|---|---|---|
| Common Default Port | 2049 | 2049 |
| RPC Portmapper Discovery | Commonly required | Not required for normal NFSv4 access |
| MOUNT Protocol | Separate protocol | Integrated namespace access |
| Stateful Operation | Mostly stateless | Stateful |
| UID/GID Mapping | Commonly numeric | Supports additional identity mapping |
| Security Extensions | More limited | Stronger integrated options |

### 12.4 NetExec NFS Support

An important implementation detail:

NetExec's current NFS implementation uses the `pyNfsClient` library and performs its NFS file operations through NFSv3.

It can discover registered NFS versions, but its NFSv3-specific operations should not be interpreted as full NFSv4 support.

Always verify the capabilities of the installed NetExec version.

## 13. NFS Exports

An NFS export is a directory made available to remote clients.

For example:

```text id="h3j5l7"
/srv/nfs/
├── public/
├── development/
└── backups/
```

A server may export these directories:

```text id="k5m7n9"
/srv/nfs/public
/srv/nfs/development
/srv/nfs/backups
```

Each export can have its own access restrictions.

### 13.1 Export Configuration

On Linux systems, NFS export configuration is commonly stored in:

```text id="m7o9q1"
/etc/exports
```

Example:

```text id="n9p1r3"
/srv/nfs/public 192.0.2.0/24(ro,sync)
/srv/nfs/development 192.0.2.10(rw,sync)
```

This example defines:

- A read-only export for a network.
- A read-write export for a specific client.

The exact behavior depends on the NFS server configuration.

### 13.2 Common Export Options

| Option | Description |
|---|---|
| `ro` | Read-only access |
| `rw` | Read-write access |
| `sync` | Replies after changes are committed to stable storage |
| `async` | Allows replies before changes are committed |
| `root_squash` | Maps remote root requests to an anonymous identity |
| `no_root_squash` | Does not apply root squashing |
| `all_squash` | Maps all client identities to an anonymous identity |
| `anonuid` | Specifies anonymous UID |
| `anongid` | Specifies anonymous GID |

### 13.3 Root Squashing

Root squashing is an important NFS security control.

When enabled, remote requests from UID 0 are mapped to an anonymous user.

This helps prevent a remote root user from automatically receiving root-level access to exported files.

### 13.4 No Root Squashing

The `no_root_squash` option disables this mapping.

A client accessing the export as UID 0 may retain root-level identity for filesystem permission checks.

This can create serious security risks if the export is accessible to untrusted clients.

## 14. NFS UID and GID Mapping

Traditional NFSv3 environments commonly use numeric user and group identifiers.

- UID: User Identifier.
- GID: Group Identifier.

The server evaluates access using the identity information supplied by the client and its own filesystem permissions.

### 14.1 UID Example

Consider the following user:

```text id="p1r3t5"
Username: labuser
UID: 1001
GID: 1001
```

If the client and server use compatible UID/GID mappings, the remote user may receive the expected permissions.

### 14.2 Identity Mapping Problems

Problems can occur when the same numeric UID represents different users on different systems.

For example:

```text id="r3t5v7"
CLIENT:
UID 1001 = labuser

SERVER:
UID 1001 = backupadmin
```

The numeric identity is the same, but the usernames differ.

This can cause unexpected permission behavior.

### 14.3 UID Spoofing

In environments where the server trusts client-supplied numeric identities, a client may attempt to use another UID.

If the export configuration and filesystem permissions are weak, this may allow unintended access.

NFS security assessments should therefore examine:

- Export restrictions.
- UID/GID handling.
- Root squashing.
- Anonymous access.
- Filesystem permissions.

## 15. NFS Mount Operations

Mounting makes a remote NFS export accessible through a local directory.

Example:

```bash id="t5v7x9"
sudo mount -t nfs <authorized_target>:/srv/nfs/public /mnt/nfs
```

The remote export becomes accessible under:

```text id="v7x9z1"
/mnt/nfs
```

### 15.1 View Mounted File Systems

```bash id="x9z1b3"
mount
```

Or:

```bash id="z1b3d5"
findmnt
```

### 15.2 Unmount an NFS Share

```bash id="b3d5f7"
sudo umount /mnt/nfs
```

Mounting and unmounting are normal administrative operations.

They should be performed only against authorized systems.

## 16. NFS Security Risks

### 16.1 Excessively Permissive Exports

An export may be accessible to a wider network than necessary.

Recommendations:

- Restrict exports to trusted clients.
- Use read-only access when possible.
- Review export configuration regularly.
- Avoid unnecessary wildcard access.

### 16.2 No Root Squashing

Disabling root squashing can expose privileged filesystem operations.

Recommendations:

- Enable root squashing where appropriate.
- Avoid `no_root_squash` unless a documented requirement exists.
- Restrict access to trusted administrative clients.

### 16.3 Anonymous Access

Anonymous access may expose files without meaningful user authentication.

Recommendations:

- Review anonymous identity mappings.
- Restrict export access.
- Avoid exposing sensitive directories.
- Monitor access to shared storage.

### 16.4 Incorrect UID/GID Mapping

Inconsistent numeric identity mappings may create unintended access.

Recommendations:

- Maintain consistent identity management.
- Review UID/GID assignments.
- Use appropriate NFSv4 identity mapping where supported.
- Avoid trusting arbitrary client identities.

### 16.5 Sensitive File Exposure

Poorly configured exports may expose:

- Configuration files.
- Application secrets.
- Backup files.
- SSH private keys.
- Database backups.
- User documents.

Recommendations:

- Apply least-privilege filesystem permissions.
- Separate sensitive data from public exports.
- Review file access permissions.
- Monitor file access.

### 16.6 Network Exposure

NFS services should be restricted to trusted networks.

Recommendations:

- Restrict RPC and NFS ports.
- Use firewall rules.
- Avoid direct exposure to untrusted networks.
- Consider stronger authentication and transport security mechanisms supported by the environment.

## 17. How NetExec Interacts with NFS

NetExec includes an NFS-specific implementation.

The implementation is located in:

```text id="d5f7h9"
nxc/
└── protocols/
    ├── nfs.py
    └── nfs/
        ├── __init__.py
        ├── db_navigator.py
        └── proto_args.py
```

NetExec uses the `pyNfsClient` library for NFS communication.

Its NFS functionality includes:

- Portmapper communication.
- NFS version discovery.
- Export enumeration.
- Share permission checks.
- Recursive directory enumeration.
- File reading.
- File downloading.
- File uploading.
- File permission changes.
- Root filesystem exposure checks.

The implementation primarily performs file operations through NFSv3.

### 17.1 View NFS Options

```bash id="f7h9j1"
nxc nfs --help
```

This displays the NFS-specific options supported by the installed version.

### 17.2 Basic NFS Discovery

```bash id="h9j1l3"
nxc nfs <authorized_target>
```

This attempts to communicate with the NFS-related RPC services.

NetExec can identify available NFS versions and collect service information.

### 17.3 Specify a Portmapper Port

```bash id="j1l3n5"
nxc nfs <authorized_target> --port 111
```

The `--port` option specifies the NFS portmapper port.

This is not the same as directly selecting the NFS data service port.

### 17.4 Enumerate NFS Shares

```bash id="l3n5p7"
nxc nfs <authorized_target> --shares
```

This enumerates available NFS exports.

The output may include:

- Export path.
- Access list.
- UID information.
- Read permissions.
- Write permissions.
- Execute permissions.
- Storage usage.

### 17.5 Enumerate Share Contents

```bash id="n5p7r9"
nxc nfs <authorized_target> --enum-shares
```

This recursively enumerates exposed shares.

The default recursion depth is 3.

A custom depth can be specified:

```bash id="p7r9t1"
nxc nfs <authorized_target> --enum-shares 2
```

The depth controls how far the directory enumeration proceeds.

### 17.6 List a Share

Specify the export:

```bash id="r9t1v3"
nxc nfs <authorized_target> --share <lab_export> --ls
```

The `--ls` option lists files in the specified NFS share.

A path can also be supplied:

```bash id="t1v3x5"
nxc nfs <authorized_target> --share <lab_export> --ls /documents
```

### 17.7 Read a File

NetExec supports displaying the contents of an accessible NFS file.

Example:

```bash id="v3x5z7"
nxc nfs <authorized_target> --share <lab_export> --cat /documents/readme.txt
```

This operation reads the selected remote file.

Only inspect files explicitly included in the authorized assessment scope.

### 17.8 Download a File

```bash id="x5z7b9"
nxc nfs <authorized_target> --share <lab_export> --get-file /documents/readme.txt ./readme-copy.txt
```

The command downloads the remote file to the local destination.

### 17.9 Upload a File

```bash id="z7b9d1"
nxc nfs <authorized_target> --share <lab_export> --put-file ./lab.txt /uploads/lab.txt
```

This uploads the local file to the specified remote location.

The current implementation applies mode `777` to files uploaded through this option.

This is an important operational detail.

Avoid using the option on production systems or sensitive directories without an explicit authorization and cleanup plan.

### 17.10 Change File Permissions

NetExec supports changing permissions on an accessible remote NFS file.

Example:

```bash id="b9d1f3"
nxc nfs <authorized_target> --share <lab_export> --chmod 644 /uploads/lab.txt
```

The permission value is supplied in octal-style notation.

Only change permissions on files created for the authorized lab.

### 17.11 Root Filesystem Exposure Detection

NetExec performs a root filesystem exposure check during its NFSv3 discovery workflow.

The check evaluates whether an exported share can provide access to the server's root filesystem through file handle operations.

The result is reported as root escape information.

Important distinctions:

- This is an NFS configuration and exposure check.
- It is not the same as obtaining an interactive shell.
- A positive result indicates potentially serious filesystem exposure.
- Any further access must remain within the authorized assessment scope.

## 18. VNC and NFS Comparison

VNC and NFS provide different types of remote access.

| Feature | VNC | NFS |
|---|---|---|
| Main Purpose | Remote graphical desktop | Remote file system |
| Architecture | Client-server | Client-server |
| Default Port | TCP 5900 | TCP/UDP 2049 |
| Discovery | RFB handshake | RPC / NFS discovery |
| Authentication | Implementation-dependent | Export and identity-based access |
| Main Resource | Desktop session | Files and directories |
| NetExec Enumeration | RFB information | Exports and permissions |
| NetExec File Operations | Not supported | Read and write |
| NetExec Screenshot | Supported | Not applicable |
| Main Security Risk | Unauthorized desktop access | Unauthorized file access |

## 19. NetExec Assessment Workflows

### 19.1 VNC Assessment Workflow

```text id="d1f3h5"
                  TARGET SYSTEM
                       |
                       v
                 IDENTIFY VNC
                       |
                       v
                  CHECK PORT
                       |
                       v
                 RFB HANDSHAKE
                       |
                       v
             IDENTIFY SECURITY TYPES
                       |
                       v
              REVIEW AUTHENTICATION
                       |
                       v
             VALIDATE AUTHORIZED ACCESS
                       |
                       v
                CAPTURE SCREENSHOT
                       |
                       v
                DOCUMENT RESULTS
```

### 19.2 NFS Assessment Workflow

```text id="f3h5j7"
                  TARGET SYSTEM
                       |
                       v
                IDENTIFY RPCBIND
                       |
                       v
               DISCOVER NFS VERSIONS
                       |
                       v
                ENUMERATE EXPORTS
                       |
                       v
              REVIEW ACCESS RESTRICTIONS
                       |
                       v
               ENUMERATE PERMISSIONS
                       |
                       v
                REVIEW FILE CONTENTS
                       |
                       v
              VALIDATE WRITE ACCESS
                       |
                       v
                DOCUMENT RESULTS
```

## 20. Practical Exercises

All exercises must be performed in an isolated lab or against systems explicitly included in your authorized assessment scope.

### Exercise 1 — Identify a VNC Service

Run:

```bash id="h5j7l9"
nxc vnc <authorized_target>
```

Record:

1. Whether the VNC service is reachable.
2. The RFB version.
3. Available security types.
4. Whether no-authentication access is indicated.

### Exercise 2 — Test VNC Authentication

Run:

```bash id="j7l9n1"
nxc vnc <authorized_target> -p <lab_password>
```

Record:

- Whether authentication succeeds.
- Any returned protocol information.
- Whether a graphical session is available.

### Exercise 3 — Capture a VNC Screenshot

Run:

```bash id="l9n1p3"
nxc vnc <authorized_target> -p <lab_password> --screenshot
```

Verify:

- Whether the screenshot was generated.
- Where it was saved.
- Whether it contains the expected lab desktop.

### Exercise 4 — Identify NFS Services

Run:

```bash id="n1p3r5"
nxc nfs <authorized_target>
```

Record:

- Portmapper information.
- Supported NFS versions.
- Root filesystem exposure result.
- Any connection errors.

### Exercise 5 — Enumerate NFS Exports

Run:

```bash id="p3r5t7"
nxc nfs <authorized_target> --shares
```

Create a table containing:

| Export | Read | Write | Execute | Access Range |
|---|---|---|---|---|
| `/lab/public` | Yes/No | Yes/No | Yes/No | Lab network |
| `/lab/private` | Yes/No | Yes/No | Yes/No | Lab client |

Replace the example values with actual observations.

### Exercise 6 — Enumerate Share Contents

Run:

```bash id="r5t7v9"
nxc nfs <authorized_target> --enum-shares 2
```

Record:

- Available directories.
- Available files.
- File sizes.
- UID information.
- Permission information.

### Exercise 7 — Read an Authorized Lab File

Run:

```bash id="t7v9x1"
nxc nfs <authorized_target> --share <lab_export> --cat /readme.txt
```

Explain how NFS permissions affect file access.

### Exercise 8 — Test File Download and Upload

Create a harmless local file:

```bash
echo "NetExec NFS Lab" > lab.txt
```

Upload it:

```bash
nxc nfs <authorized_target> --share <lab_export> --put-file ./lab.txt /uploads/lab.txt
```

Download it:

```bash
nxc nfs <authorized_target> --share <lab_export> --get-file /uploads/lab.txt ./downloaded.txt
```

Compare the local and downloaded files.

Document the permissions applied to the uploaded file.

### Exercise 9 — Review NFS Export Security

On the authorized Linux NFS server, inspect:

```bash
cat /etc/exports
```

Review:

- Exported directories.
- Allowed client networks.
- Read-only and read-write options.
- Root squashing.
- Anonymous identity configuration.

Explain which configuration changes would improve security.

### Exercise 10 — Prepare a Combined Assessment Report

Create two sections:

**VNC Findings**

- RFB version.
- Security types.
- Authentication status.
- Screenshot result.
- Security recommendations.

**NFS Findings**

- Supported NFS versions.
- Export list.
- Access restrictions.
- Read/write permissions.
- UID/GID observations.
- Root filesystem exposure result.
- Security recommendations.

## 21. Knowledge Check

### Question 1

What does VNC stand for?

A. Virtual Network Computing  
B. Visual Network Control  
C. Virtual Node Communication  
D. Verified Network Connection  

### Question 2

Which protocol is used by VNC for remote framebuffer communication?

A. SMB  
B. RFB  
C. TDS  
D. LDAP  

### Question 3

Which TCP port is commonly used by VNC display `:0`?

A. 22  
B. 111  
C. 5900  
D. 2049  

### Question 4

What does the RFB security type `None` indicate?

A. The server requires Kerberos  
B. The server supports a connection without authentication  
C. The server uses NFSv4  
D. The server requires a private key  

### Question 5

What does NFS stand for?

A. Network File System  
B. Network Firewall Service  
C. Native File Security  
D. Network Forwarding System  

### Question 6

Which port is commonly used by the NFS service?

A. 21  
B. 22  
C. 111  
D. 2049  

### Question 7

What is the common purpose of port 111 in NFS environments?

A. SSH authentication  
B. RPC portmapper or rpcbind  
C. RDP sessions  
D. VNC screenshots  

### Question 8

What does `root_squash` do?

A. Maps remote root requests to an anonymous identity  
B. Grants root access to every client  
C. Disables all file permissions  
D. Enables anonymous desktop access  

### Question 9

Which NetExec option enumerates NFS exports?

A. `--shares`  
B. `--screenshot`  
C. `--sessions`  
D. `--groups`  

### Question 10

Which NetExec option downloads a remote NFS file?

A. `--put-file`  
B. `--get-file`  
C. `--chmod`  
D. `--enum-shares`  

### Question 11

Which NetExec option recursively enumerates exposed NFS share contents?

A. `--enum-shares`  
B. `--nla-screenshot`  
C. `--local-auth`  
D. `--key-file`  

### Question 12

Which NFS version does NetExec's current NFS file-operation implementation use?

A. NFSv2  
B. NFSv3  
C. NFSv4.1 only  
D. NFSv4.2 only  

### Answer Key

| Question | Correct Answer |
|---|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | D |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | B |
| 11 | A |
| 12 | B |

## 22. Key Takeaways

- VNC provides remote graphical desktop access.
- VNC uses the Remote Framebuffer protocol.
- TCP port 5900 is commonly used by VNC display `:0`.
- VNC security depends on its authentication and encryption configuration.
- NetExec can identify RFB versions and security types.
- NetExec supports VNC authentication testing and screenshot collection.
- NFS provides network-based file system access.
- NFS commonly uses TCP/UDP port 2049.
- RPC portmapper or rpcbind commonly uses port 111.
- NFSv3 commonly uses additional RPC services and dynamic ports.
- NFS exports define which directories are available to clients.
- UID and GID values influence NFSv3 access decisions.
- Root squashing helps prevent remote root identities from automatically retaining root privileges.
- NetExec supports NFS export enumeration, permission checks, recursive listing, and file operations.
- NetExec's current NFS file-operation implementation uses NFSv3.
- Incorrect VNC or NFS configurations can expose desktops, files, and sensitive information.

## 23. Next Lesson

**Lesson 16 — SMB Modules**

In the next lesson, we will begin studying NetExec modules in greater depth.

Topics will include:

- What NetExec modules are.
- Module architecture.
- Module discovery.
- Listing available SMB modules.
- Module options.
- Module execution workflow.
- Understanding module output.
- Security considerations when using modules.

## 24. References

1. NetExec Official Documentation — Selecting and Using Protocols  
   https://www.netexec.wiki/getting-started/selecting-and-using-a-protocol

2. NetExec Official Documentation — Using Credentials  
   https://www.netexec.wiki/getting-started/using-credentials

3. NetExec Official GitHub Repository — VNC Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/vnc.py

4. NetExec Official GitHub Repository — NFS Implementation  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/nfs.py

5. NetExec Official GitHub Repository — NFS Protocol Arguments  
   https://github.com/Pennyw0rth/NetExec/blob/main/nxc/protocols/nfs/proto_args.py

6. RFC 6143 — The Remote Framebuffer Protocol  
   https://www.rfc-editor.org/rfc/rfc6143

7. RFC 1813 — NFS Version 3 Protocol Specification  
   https://www.rfc-editor.org/rfc/rfc1813

8. RFC 7530 — Network File System (NFS) Version 4 Protocol  
   https://www.rfc-editor.org/rfc/rfc7530

9. RFC 8881 — Network File System (NFS) Version 4 Minor Version 1 Protocol  
   https://www.rfc-editor.org/rfc/rfc8881

10. Linux Manual — exports(5)  
    https://man7.org/linux/man-pages/man5/exports.5.html

11. Linux Manual — nfs(5)  
    https://man7.org/linux/man-pages/man5/nfs.5.html

---

<p align="center">
  <strong>NETEXEC MASTER ACADEMY</strong><br>
  Learn • Enumerate • Assess • Improve
</p>