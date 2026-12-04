---
title: "RemoteControl API (XML-RPC/JSON-RPC)"
wiki_page_id: "page-remote-control"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/helpers/remotecontrol/remotecontrol_handle.php](application/helpers/remotecontrol/remotecontrol_handle.php)
- [application/controllers/admin/RemoteControl.php](application/controllers/admin/RemoteControl.php)
- [application/libraries/LSjsonRPCServer.php](application/libraries/LSjsonRPCServer.php)
- [application/config/config-defaults.php](application/config/config-defaults.php)
- [application/core/LSController.php](application/core/LSController.php)
</details>

# RemoteControl API (XML-RPC/JSON-RPC)

The RemoteControl API provides a standardized interface for external applications to manage LimeSurvey installations programmatically. It enables automation of survey creation, user management, and data retrieval without manual interaction with the administrative web interface.

The system supports two primary protocols: **JSON-RPC** and **XML-RPC**. These protocols allow developers to execute administrative functions remotely by sending structured requests to a specific endpoint. The API logic is centralized in a handler class, ensuring consistent behavior regardless of the transport protocol used.

## Architecture and Routing

The RemoteControl API follows a controller-service architecture. The entry point for all API requests is managed by the `RemoteControl` controller, which acts as a gateway and protocol negotiator.

### Request Flow
1. The external client sends a POST request to the API endpoint (typically `index.php/admin/remotecontrol`).
2. `RemoteControl.php` receives the request and determines the protocol based on the `Content-Type` header or request structure.
3. The controller initializes the appropriate server (e.g., `LSjsonRPCServer`).
4. The server maps the incoming method call to the `RemoteControlHandle` class.
5. `remotecontrol_handle.php` executes the requested logic and returns the data.

Sources: [application/controllers/admin/RemoteControl.php](application/controllers/admin/RemoteControl.php), [application/libraries/LSjsonRPCServer.php](application/libraries/LSjsonRPCServer.php)

### Component Relationship
The diagram below illustrates how the controller routes requests to the centralized handler.

```mermaid
graph TD
    Client[External Client] -->|HTTP POST| RC_Ctrl[RemoteControl Controller]
    RC_Ctrl -->|Identify Protocol| ServerType{Server Type}
    ServerType -->|JSON-RPC| JSON_Srv[LSjsonRPCServer]
    ServerType -->|XML-RPC| XML_Srv[XML-RPC Server]
    JSON_Srv -->|Invoke| Handle[RemoteControlHandle]
    XML_Srv -->|Invoke| Handle
    Handle -->|Database Ops| DB[(LimeSurvey DB)]
```

This architecture ensures that API logic remains independent of the transport layer.
Sources: [application/helpers/remotecontrol/remotecontrol_handle.php](application/helpers/remotecontrol/remotecontrol_handle.php), [application/controllers/admin/RemoteControl.php](application/controllers/admin/RemoteControl.php)

## Authentication and Session Management

The RemoteControl API implements a stateful session mechanism. Most methods require a valid `sSessionKey` as their first parameter.

### Obtaining a Session Key
You must call the `get_session_key` method with valid administrative credentials to begin an API session. This method authenticates the user and returns a unique identifier used for subsequent calls.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `sUsername` | string | The administrative username. |
| `sPassword` | string | The administrative password. |

### Session Lifecycle
*  **Initialization**: User calls `get_session_key`.
*  **Validation**: Every subsequent call checks if the provided key exists in the session table.
*  **Termination**: User calls `release_session_key` to explicitly invalidate the token and close the session.

Sources: [application/helpers/remotecontrol/remotecontrol_handle.php:50-95](application/helpers/remotecontrol/remotecontrol_handle.php#L50-L95), [application/controllers/admin/RemoteControl.php:110](application/controllers/admin/RemoteControl.php#L110)

```mermaid
sequenceDiagram
    participant Client
    participant API as RemoteControl API
    participant DB as Database
    Client->>API: get_session_key(user, pass)
    API->>DB: Validate Credentials
    DB-->>API: User Valid
    API->>DB: Store Session Key
    API-->>Client: Return sSessionKey
    Note right of Client: Subsequent API Calls
    Client->>API: some_method(sSessionKey, params)
    API->>DB: Check sSessionKey
    DB-->>API: Key Valid
    API-->>Client: Method Result
```

Sources: [application/helpers/remotecontrol/remotecontrol_handle.php](application/helpers/remotecontrol/remotecontrol_handle.php), [application/libraries/LSjsonRPCServer.php](application/libraries/LSjsonRPCServer.php)

## Core API Methods

The `RemoteControlHandle` class contains the implementation for all available remote functions. These functions cover four main categories: Survey Management, Token Management, User Management, and Response Export.

### Category: Survey Management
Methods in this category allow you to manipulate survey structures and properties.

| Method | Description |
| :--- | :--- |
| `add_survey` | Creates a new survey from an imported LSS, LSA, or TXT file. |
| `delete_survey` | Removes a survey and its associated tables. |
| `list_surveys` | Returns a list of all surveys visible to the authenticated user. |
| `activate_survey` | Activates a survey to begin collecting responses. |

Sources: [application/helpers/remotecontrol/remotecontrol_handle.php:150-400](application/helpers/remotecontrol/remotecontrol_handle.php#L150-L400)

### Category: Response and Participant Data
These methods handle the extraction of data and management of restricted survey participants.

| Method | Description |
| :--- | :--- |
| `export_responses` | Exports survey results in various formats (CSV, XLS, PDF). |
| `add_participants` | Adds entries to a survey's token/participant table. |
| `get_summary` | Provides statistical summaries of survey completion rates. |

Sources: [application/helpers/remotecontrol/remotecontrol_handle.php:600-850](application/helpers/remotecontrol/remotecontrol_handle.php#L600-L850)

## Configuration

The API is disabled by default for security. You must enable it in the LimeSurvey global settings or configuration file.

*  **API Enable**: Set `$config['rpc_enabled']` to `true`.
*  **Protocol Support**: You can selectively enable JSON-RPC or XML-RPC via the global settings interface.
*  **Publish WSDL**: If XML-RPC is used, the system can generate a WSDL for clients that require it.

Sources: [application/config/config-defaults.php](application/config/config-defaults.php)

## Error Handling

The API uses standard RPC error structures. JSON-RPC responses include an `error` object if a call fails, while XML-RPC returns a Fault structure.

Common error scenarios include:
1.  **Invalid Session Key**: The session has expired or the key is malformed.
2.  **Permission Denied**: The authenticated user lacks the specific rights for the requested object (e.g., trying to delete a survey owned by another user).
3.  **Invalid Parameters**: Missing required arguments or incorrect data types.

Sources: [application/libraries/LSjsonRPCServer.php](application/libraries/LSjsonRPCServer.php), [application/helpers/remotecontrol/remotecontrol_handle.php:120-145](application/helpers/remotecontrol/remotecontrol_handle.php#L120-L145)

## Conclusion
The RemoteControl API is a robust system for extending LimeSurvey capabilities to third-party integrations. By centralizing logic within `RemoteControlHandle` and utilizing a controller-based gateway, LimeSurvey maintains a secure and protocol-agnostic environment for remote administration. Success with the API depends on proper session management and ensuring the API is explicitly enabled within the system configuration.
