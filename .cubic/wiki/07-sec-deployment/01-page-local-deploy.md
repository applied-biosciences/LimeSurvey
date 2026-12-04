---
title: "Local Docker Setup"
wiki_page_id: "page-local-deploy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)
- [README.md](README.md)
- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js)
- [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js)
</details>

# Local Docker Setup

The local Docker setup provides a containerized environment for the CALMOS white-label deployment of LimeSurvey. This deployment includes the CALMOS purple admin theme, specific branding marks, and pre-configured security policies. Developers use this setup for local smoke testing and feature development.

Sources: [CALMOS-DEPLOYMENT.md:1-5](CALMOS-DEPLOYMENT.md#L1-L5), [README.md:88-92](README.md#L88-L92)

## Container Architecture

The system operates as a multi-service stack managed by Docker Compose. It encapsulates the PHP backend, the MariaDB database, and the frontend assets required for the survey editor.

### Core Service Components

The local stack includes a web server and a database instance. The web server runs PHP and serves the LimeSurvey application. The database stores survey structures, responses, and user permissions.

| Component | Requirement / Role |
| :--- | :--- |
| Web Server | Apache ≥ 2.4 or Nginx ≥ 1.1 |
| PHP Engine | Version ≥ 8.1.29 with mbstring and PDO drivers |
| Database | MariaDB ≥ 10.3.38 or MySQL ≥ 8.0 |
| Frontend | React-based SPA Editor integrated via plugin |

Sources: [README.md:112-125](README.md#L112-L125), [editor/README.md:16-18](editor/README.md#L16-L18)

### Deployment Workflow

The following diagram illustrates the lifecycle of a local deployment from configuration to execution.

```mermaid
flowchart TD
    A[Copy .env.example to .env] --> B[Set CALMOS_ADMIN Credentials]
    B --> C[Run docker compose up --build]
    C --> D{First Run?}
    D -- Yes --> E[Container creates Admin user]
    D -- No --> F[Container starts services]
    E --> G[Access http://localhost:8090/admin]
    F --> G
```

This process ensures that the administrative environment is ready for testing immediately after the containers reach a running state.

Sources: [CALMOS-DEPLOYMENT.md:7-14](CALMOS-DEPLOYMENT.md#L7-L14), [README.md:94-102](README.md#L94-L102)

## Configuration and Environment

You manage the local deployment through environment variables defined in a `.env` file. These variables control initial user setup and database connectivity.

### Essential Environment Variables

The container initializes the first administrator account using specific values during the initial build.

| Variable | Description |
| :--- | :--- |
| `CALMOS_ADMIN_USER` | The username for the initial administrator. |
| `CALMOS_ADMIN_PASSWORD` | The password for the initial administrator account. |
| `CALMOS_ADMIN_EMAIL` | The contact email for the primary administrator. |

Sources: [CALMOS-DEPLOYMENT.md:10-12](CALMOS-DEPLOYMENT.md#L10-L12), [README.md:98-100](README.md#L98-L100)

## Frontend Integration

The LimeSurvey Editor is a React Single Page Application (SPA) embedded within the PHP backend. While Docker handles the PHP environment, the frontend must be compiled to be served.

### Build Pipeline

The editor uses `rsbuild` for compilation. In a production-like local setup, you must build the frontend so the `ReactEditor` plugin can load the assets.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant RS as Rsbuild
    participant PHP as PHP Server
    Dev->>RS: npm run build
    RS->>RS: Compile React SPA
    RS->>Dev: Output to build/ directory
    Dev->>PHP: docker compose up
    PHP->>PHP: Load ReactEditor Plugin
    PHP-->>Dev: Serve Editor at #/
```

Sources: [editor/README.md:58-64](editor/README.md#L58-L64), [editor/README.md:71-75](editor/README.md#L71-L75)

## Authentication and Security Policies

The CALMOS deployment enforces specific authentication rules to maintain a white-label standard.

### Local Security Constraints

*  **Authentication Method**: The system uses `Authdb` (username/password) as the primary login mechanism.
*  **TFA Blocking**: The `corePluginBlacklist` disables two-factor authentication for administrators to prevent lockout in test environments.
*  **Plugin Security**: Local plugin uploads are disabled to prevent accidental policy overrides.

Sources: [CALMOS-DEPLOYMENT.md:18-22](CALMOS-DEPLOYMENT.md#L18-L22)

### Localization Support

The containerized environment includes support for over 80 languages. Language files for UI components, such as CKEditor, are bundled in the deployment assets.

*  **Bulgarian**: Supported via `assets/packages/ckeditor/lang/bg.js`.
*  **Arabic**: Supported via `assets/packages/ckeditor/lang/ar.js`.

Sources: [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js), [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js), [README.md:54](README.md#L54)

## Summary

The local Docker setup facilitates a rapid development cycle for the CALMOS survey platform. By using Docker Compose, you ensure consistent environments across different development machines. The setup strictly separates configuration into environment variables and integrates a modern React frontend into a stable PHP backend.
