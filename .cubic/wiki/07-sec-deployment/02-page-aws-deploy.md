---
title: "AWS ECS & ECR Deployment"
wiki_page_id: "page-aws-deploy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/fa.js](assets/packages/ckeditor/lang/fa.js)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/is.js](assets/packages/ckeditor/lang/is.js)
</details>

# AWS ECS & ECR Deployment

AWS ECS (Elastic Container Service) and ECR (Elastic Container Registry) provide the infrastructure for hosting the LimeSurvey platform. The deployment process packages the application—including the React-based Editor SPA and the PHP backend—into container images stored in ECR, which are then orchestrated as tasks within ECS.

Sources: [editor/README.md:12-15](editor/README.md#L12-L15), [editor/README.md:65-68](editor/README.md#L65-L68)

## Deployment Architecture

The LimeSurvey deployment relies on a hybrid architecture where a React single-page application (SPA) is embedded within a PHP environment. This entire stack is containerized for AWS deployment.

### Component Interaction
1.  **ECR Repository**: Stores the Docker images containing the PHP backend and the compiled React Editor assets.
2.  **ECS Task Definition**: Defines the container configuration, including the image URI from ECR, CPU/memory limits, and environment variables.
3.  **ReactEditor Plugin**: Acts as the bridge in production, loading the SPA build assets from the container's file system and serving them to the user.

Sources: [editor/README.md:12-15](editor/README.md#L12-L15), [editor/README.md:65-70](editor/README.md#L65-L70)

### Build and Package Flow
The following diagram illustrates how the Editor SPA is prepared and bundled for container deployment.

```mermaid
flowchart TD
    A[Developer Changes] --> B[npm run build]
    B --> C{rsbuild}
    C --> D[build/ Directory]
    D --> E[postbuild.js Script]
    E --> F[Translation Manifest]
    F --> G[Docker Build Context]
    G --> H[ECR Push]
    H --> I[ECS Service Update]
    I --> J[ECS Task Running]
```

This flow ensures that all frontend updates are compiled and bundled before the container image is pushed to AWS. 

Sources: [editor/README.md:54-62](editor/README.md#L54-L62), [editor/README.md:65-70](editor/README.md#L65-L70)

## Build Pipeline Internals

The deployment artifact is generated using the `rsbuild` tool. The production build process is critical for ensuring the SPA integrates correctly with the AWS-hosted PHP backend.

### Key Build Commands
| Command | Action | Output/Result |
| :--- | :--- | :--- |
| `npm run build` | Compiles the React SPA for production. | Creates the `build/` directory. |
| `scripts/postbuild.js` | Runs automatically after compilation. | Copies assets and generates the translation manifest. |
| `npm run build-demo` | Builds a standalone version. | Used for testing without a backend. |

Sources: [editor/README.md:54-62](editor/README.md#L54-L62), [editor/README.md:78-83](editor/README.md#L78-L83)

### Asset Distribution
The deployment includes a massive collection of localized assets, such as CKEditor language files. These files are part of the containerized file system and must be accessible by the browser after deployment to ECS.

Sources: [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js), [assets/packages/ckeditor/lang/fa.js](assets/packages/ckeditor/lang/fa.js), [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js), [assets/packages/ckeditor/lang/is.js](assets/packages/ckeditor/lang/is.js)

## Runtime Configuration in ECS

Once the task is running in ECS, the application behavior is governed by environment variables and routing logic defined during the deployment.

### Environment Variables
Environment variables are injected via the ECS Task Definition. These variables control critical application modes:

*  **`REACT_APP_DEMO_MODE`**: If set to `true`, the app uses local JSON fixtures instead of API calls.
*  **API Base URL**: Configures the REST v2 API endpoint for the SPA to communicate with the PHP backend.
*  **`REACT_APP_RELEASE`**: Used as a cache buster for persistent state in the browser.

Sources: [editor/README.md:18-20](editor/README.md#L18-L20), [editor/README.md:168-172](editor/README.md#L168-L172)

### Routing and Integration
LimeSurvey utilizes hash-based routing (`createHashRouter`) because the PHP backend owns the top-level URL. In an AWS environment, the Load Balancer directs traffic to the ECS Service, which serves the PHP entry point. The PHP `ReactEditor` plugin then renders the container for the SPA.

```mermaid
sequenceDiagram
    participant User as "Web Browser"
    participant ALB as "AWS Load Balancer"
    participant ECS as "ECS Task (PHP)"
    participant ECR as "ECR Registry"
    
    User->>ALB: Request URL
    ALB->>ECS: Forward to Container
    ECS->>ECS: ReactEditor Plugin loads SPA assets
    ECS-->>User: Serve SPA (build/index.html)
    Note over ECS, ECR: Task defined by ECR Image URI
```

Sources: [editor/README.md:12-15](editor/README.md#L12-L15), [editor/README.md:65-70](editor/README.md#L65-L70)

## Versioning and Database Updates

A specialized service polls for version information to ensure the running ECS tasks are synchronized with the database schema.

### Polling Mechanism
`App.js` executes a 10-second interval timer that calls `VersionInfoService.getVersionInfo()`. If the deployment has introduced a version mismatch (indicated by `needsDbUpdate === true`), the user is redirected to the PHP admin panel to perform the necessary updates. This prevents the SPA from operating against an incompatible database state in a distributed ECS environment.

Sources: [editor/README.md:133-138](editor/README.md#L133-L138), [editor/README.md:148-150](editor/README.md#L148-L150)

## Summary
Deployment to AWS ECS and ECR involves a multi-stage pipeline where the React Editor is built into a production-ready SPA, integrated into a PHP plugin, and packaged into a Docker image. The use of ECR for image storage and ECS for task orchestration allows LimeSurvey to scale and maintain consistency between frontend assets and backend logic through automated build scripts and version polling.

Sources: [editor/README.md:12-15](editor/README.md#L12-L15), [editor/README.md:65-70](editor/README.md#L65-L70), [editor/README.md:148-150](editor/README.md#L148-L150)
