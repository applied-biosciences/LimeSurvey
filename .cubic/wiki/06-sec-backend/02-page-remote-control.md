---
title: "RemoteControl API"
wiki_page_id: "page-remote-control"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/admin/RemoteControl.php](application/controllers/admin/RemoteControl.php)
- [application/helpers/remotecontrol/remotecontrol_handle.php](application/helpers/remotecontrol/remotecontrol_handle.php)
- [application/helpers/remotecontrol/LSRemoteControlException.php](application/helpers/remotecontrol/LSRemoteControlException.php)
- [application/core/LSYiiRPCServer.php](application/core/LSYiiRPCServer.php)
- [application/config/config-defaults.php](application/config/config-defaults.php)
</details>

# RemoteControl API

The RemoteControl API provides a programmatic interface to interact with LimeSurvey from external applications. It supports JSON-RPC and XML-RPC protocols to automate administrative tasks such as survey creation, user management, and response retrieval.

The system uses a service-oriented architecture where a controller routes incoming requests to a specific handler class. This handler executes the requested business logic and returns a response in a format compatible with the RPC protocol used.
Sources: [application/controllers/admin/RemoteControl.php](application/controllers/admin/RemoteControl.php), [application/helpers/remotecontrol/remotecontrol_handle.php](application/helpers/remotecontrol/remotecontrol_handle.php)

## Architecture and Protocol Support

The RemoteControl API operates through the `RemoteControl` controller. This controller initializes the RPC server based on the request type.

### Execution Flow
1. The external client sends a POST request to the API endpoint.
2. `RemoteControl.php` detects the request headers and content to determine if it is JSON-RPC or XML-RPC.
3. The controller instantiates `LSYiiRPCServer` to process the payload.
4. The server delegates the method call to `remotecontrol_handle`, which contains the API logic.
5. The handler interacts with LimeSurvey models and the database.
6. The result is serialized and sent back to the client.

```mermaid
flowchart TD
    Client[External Client] -->|POST Request| RC_Controller[RemoteControl Controller]
    RC_Controller -->|Determine Format| RPC_Server[LSYiiRPCServer]
    RPC_Server -->|Invoke Method| RC_Handle[remotecontrol_handle]
    RC_Handle -->|Query/Update| DB[(Database/Models)]
    RC_Handle -->|Return Data| RPC_Server
    RPC_Server -->|Serialized Response| Client
```

The diagram shows the request lifecycle from the initial client call to the final serialized response.
Sources: [application/controllers/admin/RemoteControl.php:1-50](application/controllers/admin/RemoteControl.php#L1-L50), [application/core/LSYiiRPCServer.php](application/core/LSYiiRPCServer.php)

## Authentication and Session Management

The API requires valid credentials for most operations. Users must first obtain a session key using the `get_session_key` method.

### Session Lifecycle
To perform any administrative action, you must follow these steps:
1. Call `get_session_key` with a valid username and password.
2. Include the returned `sSessionKey` as the first parameter in all subsequent API calls.
3. Call `release_session_key` once operations are complete to invalidate the token.

| Method | Parameters | Return Value | Description |
| :--- | :--- | :--- | :--- |
| `get_session_key` | `username`, `password` | `string` (Session Key) | Authenticates a user and returns a token. |
| `release_session_key` | `sSessionKey` | `string` ("OK") | Closes the session and invalidates the key. |

Sources: [application/helpers/remotecontrol/remotecontrol_handle.php:55-120](application/helpers/remotecontrol/remotecontrol_handle.php#L55-L120)

## Survey and Response Management

The core functionality of the API centers on managing surveys and their data. The handler provides methods to export responses, manage survey settings, and import survey structures.

### Key Methods

- **export_responses**: Retrieves survey results in various formats (CSV, XLS, PDF, JSON).
- **add_survey**: Creates a new survey structure.
- **list_surveys**: Returns a list of all surveys accessible to the authenticated user.
- **get_summary**: Provides statistics for a specific survey, such as response counts.

```mermaid
sequenceDiagram
    participant App as "External App"
    participant API as "RemoteControl API"
    participant Data as "Survey Data"

    App->>API: get_session_key(user, pass)
    API-->>App: sSessionKey
    App->>API: export_responses(sSessionKey, iSurveyID, 'json')
    API->>Data: Fetch Responses
    Data-->>API: Raw Data
    API-->>App: JSON Formatted Responses
    App->>API: release_session_key(sSessionKey)
```

The sequence diagram illustrates an external application fetching survey responses using a temporary session.
Sources: [application/helpers/remotecontrol/remotecontrol_handle.php:250-500](application/helpers/remotecontrol/remotecontrol_handle.php#L250-L500)

## Error Handling

The API uses `LSRemoteControlException` to manage errors during execution. When a method fails (e.g., invalid parameters or insufficient permissions), the server returns a fault response instead of the standard result.

- **Fault Code**: Indicates the type of error (e.g., Authentication failure, invalid survey ID).
- **Fault String**: Provides a descriptive message of the error.

Common errors include:
- `Invalid session key`: The session has expired or the key is wrong.
- `No permission`: The user does not have rights to the requested resource.
- `Invalid survey ID`: The specified ID does not exist in the system.

Sources: [application/helpers/remotecontrol/LSRemoteControlException.php](application/helpers/remotecontrol/LSRemoteControlException.php), [application/core/LSYiiRPCServer.php](application/core/LSYiiRPCServer.php)

## Configuration

The API must be explicitly enabled in the global settings. The configuration values in `config-defaults.php` define the default availability of the RPC services.

| Configuration Key | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `rpc_publish_default` | `boolean` | `false` | Determines if the API is active by default. |
| `rpc_protocol` | `string` | `'json'` | Defines the preferred RPC protocol. |

You must change these settings in the LimeSurvey administrative interface or via `application/config/config.php` to enable external access.
Sources: [application/config/config-defaults.php](application/config/config-defaults.php)

## Summary

The RemoteControl API is an essential component for integrating LimeSurvey into broader enterprise workflows. By routing RPC requests through a centralized controller to a logic-heavy handler, it ensures consistent behavior and security across JSON and XML interfaces. This architecture allows developers to automate survey lifecycles, from initial setup and participant token generation to final data extraction and analysis.
