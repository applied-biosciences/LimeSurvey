---
title: "Local Docker Setup"
wiki_page_id: "page-local-deploy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [compose.yaml](compose.yaml)
- [deploy/calmos-entrypoint.sh](deploy/calmos-entrypoint.sh)
- [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)
- [README.md](https://github.com/community/limesurvey/blob/31b60384aff4a18588d6e80f4eb3c622220600b5/README.md)
- [editor/README.md](editor/README.md)
</details>

# Local Docker Setup

The local Docker setup provides a containerized environment for running a branded, white-label version of LimeSurvey. This deployment uses a custom purple admin theme and specific security policies for the Clinical Adaptive Learning Model (CALM).

Sources: [CALMOS-DEPLOYMENT.md:1-5](CALMOS-DEPLOYMENT.md#L1-L5), [README.md:83-88](README.md#L83-L88)

## Architecture Overview

The local environment consists of two primary services orchestrated by Docker Compose. The `app` service runs the LimeSurvey PHP application on Apache. The `db` service provides a MariaDB database for survey data storage.

```mermaid
flowchart TD
    User[User Browser] -->|Port 8090| AppContainer[App Service: LimeSurvey/Apache]
    AppContainer -->|Internal Link| DBContainer[DB Service: MariaDB]
    AppContainer -.->|Persistent Data| Volume[Uploads Volume]
```

The application handles requests on port 8090. It communicates with the database using internal container networking. Persistent files, such as survey uploads, are stored in a dedicated directory.

Sources: [compose.yaml](compose.yaml), [README.md:92-94](README.md#L92-L94), [CALMOS-DEPLOYMENT.md:10-12](CALMOS-DEPLOYMENT.md#L10-L12)

## Setup and Initialization

To run the environment, you must use Docker Compose. The initialization process creates an administrator account automatically during the first launch.

### Procedures
1. Copy `.env.example` to `.env`.
2. Set unique passwords in the `.env` file.
3. Execute `docker compose up --build`.
4. Navigate to `http://localhost:8090/admin`.

Sources: [CALMOS-DEPLOYMENT.md:7-10](CALMOS-DEPLOYMENT.md#L7-L10), [README.md:92-94](README.md#L92-L94)

### Initial Administrator Credentials
The setup script configures a default administrator based on environment variables. These values are required for the initial login.

| Variable | Description | Usage |
| :--- | :--- | :--- |
| `CALMOS_ADMIN_USER` | Initial admin username | Login identifier |
| `CALMOS_ADMIN_PASSWORD` | Initial admin password | Authentication secret |
| `CALMOS_ADMIN_EMAIL` | Admin contact email | System notifications |

Sources: [CALMOS-DEPLOYMENT.md:10-14](CALMOS-DEPLOYMENT.md#L10-L14), [README.md:94-96](README.md#L94-L96), [deploy/calmos-entrypoint.sh](deploy/calmos-entrypoint.sh)

## Container Entrypoint Logic

The custom entrypoint script `calmos-entrypoint.sh` manages the environment preparation. It handles database connectivity checks, applies branding, and enforces authentication policies before the web server starts.

```mermaid
flowchart TD
    Start[Start Container] --> Env[Load Environment Variables]
    Env --> DBWait[Wait for MariaDB]
    DBWait --> DBCheck{Database Ready?}
    DBCheck -->|No| DBWait
    DBCheck -->|Yes| Install[Initialize/Update LimeSurvey]
    Install --> Admin[Create CALMOS Admin User]
    Admin --> Policy[Apply Auth/Plugin Restrictions]
    Policy --> Server[Execute apache2-foreground]
```

The script ensures that the database is reachable. It then creates the administrator defined in the configuration and enforces security restrictions.

Sources: [deploy/calmos-entrypoint.sh](deploy/calmos-entrypoint.sh), [CALMOS-DEPLOYMENT.md:10-12](CALMOS-DEPLOYMENT.md#L10-L12)

## Authentication and Security Policies

The CALMOS deployment modifies standard LimeSurvey security settings to align with organizational requirements.

- **Login Mechanism**: Uses standard username/password authentication via `Authdb`.
- **Two-Factor Authentication**: Blocked via `corePluginBlacklist`. Users are not prompted for TFA.
- **Plugin Management**: Plugin uploads are disabled to prevent accidental policy changes.
- **Theme**: Forced to the `CALMOS` purple admin theme.

Sources: [CALMOS-DEPLOYMENT.md:16-20](CALMOS-DEPLOYMENT.md#L16-L20), [README.md:83-88](README.md#L83-L88)

## Frontend Development Integration

The LimeSurvey Editor is a React single-page application (SPA) embedded within the PHP backend. While the Docker environment runs the production build, developers can run a separate dev server for frontend work.

| Action | Command | Environment |
| :--- | :--- | :--- |
| Install Dependencies | `npm install` | Local Node.js |
| Start Dev Server | `npm start` | Local (Port 3001) |
| Production Build | `npm run build` | Local |

The production build output resides in `build/`. The Docker `app` service serves these static files via the **ReactEditor** plugin.

Sources: [editor/README.md:60-70](editor/README.md#L60-L70), [editor/index.html](editor/index.html)

## Summary

The local Docker setup facilitates rapid deployment of a branded LimeSurvey instance using Docker Compose. It automates administrator creation and enforces specific security constraints such as disabling two-factor authentication. Developers must use environment variables for configuration and can integrate frontend changes by building the React editor into the PHP application directory.

Sources: [README.md:92-100](README.md#L92-L100), [CALMOS-DEPLOYMENT.md:7-15](CALMOS-DEPLOYMENT.md#L7-L15)
