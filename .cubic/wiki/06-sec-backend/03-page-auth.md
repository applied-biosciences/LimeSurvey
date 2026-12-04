---
title: "Authentication & Authorization (RBAC)"
wiki_page_id: "page-auth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/admin/Authentication.php](application/controllers/admin/Authentication.php)
- [application/core/AuthPluginBase.php](application/core/AuthPluginBase.php)
- [application/models/User.php](application/models/User.php)
- [application/models/Permission.php](application/models/Permission.php)
- [editor/README.md](editor/README.md)
</details>

# Authentication & Authorization (RBAC)

The LimeSurvey system implements a centralized authentication and authorization framework to secure the administrative interface and the survey editor. It utilizes a JSON Web Token (JWT) mechanism for session management and a Role-Based Access Control (RBAC) model to enforce granular permissions across different entities such as surveys, responses, and user profiles.

Sources: [editor/README.md:20-22](editor/README.md#L20-L22), [editor/README.md:144-147](editor/README.md#L144-L147)

## Authentication System

LimeSurvey manages user sessions through the `AuthService` and the `useAuth` hook. The authentication state is stored globally and persisted across browser sessions via the React Query cache.

### Core Components
- **AuthService**: Provides methods for `login`, `refresh`, and `logout` by communicating with the `/auth` REST v2 API endpoints.
- **useAuth Hook**: Manages the local JWT state. It initializes the authentication token from the `LS_AUTH_INIT` cookie during the application bootstrap.
- **Token Refresh**: The system automatically refreshes the JWT every 60 seconds if the current token is older than 30 minutes to maintain an active session.

Sources: [editor/README.md:129](editor/README.md#L129), [editor/README.md:233-238](editor/README.md#L233-L238)

### Authentication Flow
The following diagram illustrates the token initialization and refresh process.

```mermaid
sequenceDiagram
    participant Browser as Browser/Cookie
    participant useAuth as useAuth Hook
    participant API as REST v2 API (/auth)
    participant Cache as React Query Cache

    Browser->>useAuth: Provide LS_AUTH_INIT cookie
    useAuth->>Cache: Initialize STATES.AUTH
    
    loop Every 60 Seconds
        useAuth->>useAuth: Check token age
        alt Age > 30 minutes
            useAuth->>API: POST /refresh
            API-->>useAuth: Return new JWT
            useAuth->>Cache: Update STATES.AUTH
        end
    end
```

Sources: [editor/README.md:233-238](editor/README.md#L233-L238)

## Authorization and RBAC

The authorization layer enforces access control by mapping raw permission objects from the backend to high-level UI permissions. This process is managed by the `PermissionsProvider`.

### PermissionsProvider
The `PermissionsProvider` wraps all authenticated routes within the application. It triggers a fetch of user permissions whenever the authentication token changes. It uses the `UserService` to retrieve raw permission data and stores the processed results in the global state.

Sources: [editor/README.md:144-147](editor/README.md#L144-L147), [editor/README.md:167-168](editor/README.md#L167-L168)

### Derived UI Permissions
The system converts complex backend permission sets into simple boolean flags used to toggle UI features.

| Permission Flag | Description |
| :--- | :--- |
| `hasSurveyReadPermission` | Grants view access to the survey structure and settings. |
| `hasSurveyUpdatePermission` | Allows modification of question groups, questions, and attributes. |
| `hasResponsesReadPermission` | Permits viewing and filtering of collected survey responses. |
| `hasResponsesUpdatePermission` | Allows manual editing or patching of existing responses. |

Sources: [editor/README.md:144-147](editor/README.md#L144-L147)

## State Management of Security Entities

Security-related data is stored in the React Query cache under specific keys defined in the `STATES` constant. This ensures that any change in authentication or permission status automatically triggers a re-render of protected UI components.

### Global Security States
- **STATES.AUTH**: Stores the current JWT token, the `userId`, and the token expiry timestamp.
- **STATES.USER_DETAIL**: Contains the logged-in user's profile information, including their preferred language.
- **STATES.USER_PERMISSIONS**: Holds the raw permission objects returned by the `UserService.getUserPermissions` method.

Sources: [editor/README.md:204-207](editor/README.md#L204-L207), [editor/README.md:151-155](editor/README.md#L151-L155)

## Backend Architecture (RBAC)

The backend PHP framework provides the foundation for the security layer through core controllers and models.

### Authentication Controller
The `Authentication.php` controller handles the logic for validating user credentials. it interacts with the `User` model to verify password hashes and identity. It is responsible for issuing the initial authentication cookies and tokens used by the frontend.

Sources: [application/controllers/admin/Authentication.php](application/controllers/admin/Authentication.php), [application/models/User.php](application/models/User.php)

### Permission Logic
- **AuthPluginBase**: Acts as the base class for authentication plugins, allowing for LDAP, OAuth, or internal database verification.
- **Permission Model**: Manages the database relationships between users, user groups, and specific survey resources. It defines the constraints and scopes (e.g., global vs. survey-specific) for each permission entry.

Sources: [application/core/AuthPluginBase.php](application/core/AuthPluginBase.php), [application/models/Permission.php](application/models/Permission.php)

```mermaid
erDiagram
    USER ||--o{ PERMISSION : possesses
    USER_GROUP ||--o{ PERMISSION : assigned_to
    USER }|--|| USER_GROUP : belongs_to
    PERMISSION ||--o| SURVEY : scoped_to
    
    USER {
        int id
        string username
        string password
    }
    PERMISSION {
        int id
        string entity_name
        string permission_type
    }
```

Sources: [application/models/User.php](application/models/User.php), [application/models/Permission.php](application/models/Permission.php)

## Summary

The Authentication and Authorization system in LimeSurvey ensures a secure environment by combining JWT-based sessions with a robust RBAC implementation. The `PermissionsProvider` ensures that users only see and interact with features they are authorized to use, while the backend models maintain the integrity of the data access layer. Significant security events, such as token expiration or permission changes, are handled reactively to maintain a seamless user experience.
