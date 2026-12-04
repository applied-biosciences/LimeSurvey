---
title: "Authentication & Authorization"
wiki_page_id: "page-auth"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/User.php](application/models/User.php)
- [application/core/AuthPluginBase.php](application/core/AuthPluginBase.php)
- [application/controllers/admin/Authentication.php](application/controllers/admin/Authentication.php)
- [application/core/LSUserIdentity.php](application/core/LSUserIdentity.php)
- [application/models/Permission.php](application/models/Permission.php)
</details>

# Authentication & Authorization

Authentication and Authorization in LimeSurvey manage user identity verification and access control for administrative tasks and survey management. The system employs a modular, plugin-based architecture for authentication, allowing internal database verification or external provider integration (e.g., LDAP, WebServer). Authorization is enforced through a granular Permission model that maps users to specific actions across global and survey-specific scopes.

## Authentication System

The authentication system verifies user credentials and initiates sessions. It separates the presentation logic in controllers from the authentication logic in specialized components and plugins.

### Authentication Flow
The `Authentication.php` controller handles login requests. It interacts with `LSUserIdentity` to validate credentials. If external authentication is enabled, the system iterates through active plugins inheriting from `AuthPluginBase`.

```mermaid
sequenceDiagram
    participant U as User Interface
    participant C as Authentication Controller
    participant I as LSUserIdentity
    participant P as AuthPlugin
    participant DB as User Model (Database)

    U->>C: POST login credentials
    C->>I: authenticate()
    I->>P: beforeLogin() / newUserSession()
    alt Internal Authentication
        I->>DB: findByUsername()
        DB-->>I: User record & Hashed Password
        I->>I: password_verify()
    else External Authentication
        I->>P: authenticateUser()
        P-->>I: Success/Failure
    end
    I-->>C: Authentication Result
    C->>U: Redirect to Dashboard / Show Error
```

Sources: [application/controllers/admin/Authentication.php](application/controllers/admin/Authentication.php), [application/core/LSUserIdentity.php](application/core/LSUserIdentity.php)

### Authentication Plugins
LimeSurvey provides the `AuthPluginBase` class to standardize external authentication. Plugins override specific hooks to intercept the login process.

| Function | Description |
| :--- | :--- |
| `beforeLogin()` | Executes before credentials are checked; used for pre-authentication checks. |
| `newUserSession()` | Triggered after successful authentication to set up the environment. |
| `setAuthFailure()` | Sets the error code and message when authentication fails. |
| `getUserName()` | Retrieves the username from the authentication provider. |

Sources: [application/core/AuthPluginBase.php:20-80](application/core/AuthPluginBase.php#L20-L80)

## User Management Model

The `User` model represents administrative users. It manages password hashing, account status, and metadata.

### Key Data Attributes
- **users_name**: Unique identifier used for login.
- **password**: Securely hashed string using `password_hash()`.
- **parent_id**: Links a user to a creator, supporting hierarchical user management.
- **lang**: The preferred administrative interface language for the user.

Sources: [application/models/User.php:50-150](application/models/User.php#L50-L150)

## Authorization and Permissions

Authorization determines what an authenticated user can do. LimeSurvey uses a Role-Based Access Control (RBAC) system via the `Permission` model.

### Permission Structure
Permissions are divided into global and survey-specific levels. The system validates access by checking the `permissions` table for entries matching the user ID and the requested entity ID.

```mermaid
flowchart TD
    A[User Request Action] --> B{Is Admin?}
    B -- Yes --> C[Grant All Permissions]
    B -- No --> D{Check Global Permissions}
    D -- Found --> E[Authorize Action]
    D -- Not Found --> F{Check Entity Permissions}
    F -- Found --> E
    F -- Not Found --> G[Deny Access]
```

Sources: [application/models/Permission.php:30-100](application/models/Permission.php#L30-L100)

### Permission Levels
The following levels define the intensity of access granted to a user:

| Level | Description |
| :--- | :--- |
| `read` | Allows viewing of configurations or results. |
| `create` | Allows addition of new entities (users, surveys). |
| `update` | Allows modification of existing data. |
| `delete` | Allows removal of records. |
| `export` | Specialized permission for data extraction. |

Sources: [application/models/Permission.php:120-160](application/models/Permission.php#L120-L160)

## Security Implementation

LimeSurvey implements several security measures within the authentication layer:
1. **Password Hashing**: The `User` model ensures that passwords are never stored in plain text, utilizing PHP's secure hashing functions.
2. **Session Hijacking Prevention**: `Authentication.php` regenerates session IDs upon login to prevent fixation attacks.
3. **Plugin Priority**: Administrators can set the order of authentication plugins, ensuring the most secure or common method is tried first.

Sources: [application/models/User.php:200-220](application/models/User.php#L200-L220), [application/controllers/admin/Authentication.php:150-180](application/controllers/admin/Authentication.php#L150-L180)

The authentication and authorization systems provide a flexible framework that supports both local database users and complex enterprise identity providers while maintaining strict control over user actions within the application.
