---
title: "Introduction & CALMOS White-Label Features"
wiki_page_id: "page-intro"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/is.js](assets/packages/ckeditor/lang/is.js)
- [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js)
</details>

# Introduction & CALMOS White-Label Features

CALMOS Survey is a specialized fork of the LimeSurvey platform. This fork provides a branded deployment specifically for the Clinical Adaptive Learning Model. 

Sources: [README.md:113-115](README.md#L113-L115)

The project maintains core LimeSurvey functionalities while applying white-label modifications. These modifications include visual identity changes and restricted plugin configurations to meet clinical learning requirements.

Sources: [README.md:12-16](README.md#L12-L16), [README.md:113-116](README.md#L113-L116)

## White-Label Branding Components

The CALMOS deployment modifies the administrative interface to reflect the Clinical Adaptive Learning Model brand.

### Visual Identity
*  **Admin Theme**: The application applies a CALMOS purple administrative theme across the backend.
*  **Logo**: The interface displays the CALM logo instead of default branding.
*  **Multilingual Support**: The system supports over 80 languages through integrated localization files for the administrative editor.

Sources: [README.md:114-115](README.md#L114-L115), [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js), [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)

### Functional Restrictions
The white-label version modifies the default security and authentication flow:
*  **Login Method**: Users authenticate using a standard username and password system.
*  **Blocked Plugins**: The system explicitly blocks the `TwoFactorAdminLogin` plugin.

Sources: [README.md:115-116](README.md#L115-L116)

## Architecture and Deployment

The project supports both local development and cloud-based production environments via containerization.

### Deployment Flow
The following diagram illustrates the initialization process for a CALMOS deployment:

```mermaid
flowchart TD
    Start[Start Stack] --> Env[Load Environment Variables]
    Env --> AdminVars{CALMOS_ADMIN Variables Set?}
    AdminVars -- Yes --> Create[Create Local Administrator]
    AdminVars -- No --> Error[Initialization Error]
    Create --> Login[Standard Auth Flow]
    Login --> Blocked[Block TwoFactorAdminLogin]
    Blocked --> Dashboard[Branded Purple Admin UI]
```

This diagram shows how environment variables trigger the creation of a branded administrative environment.
Sources: [README.md:115-124](README.md#L115-L124)

### Environment Configuration
| Option | Type | Description |
| :--- | :--- | :--- |
| `CALMOS_ADMIN_USER` | String | Sets the initial administrator username. |
| `CALMOS_ADMIN_PW` | String | Sets the initial administrator password. |
| Admin Theme | CSS/Assets | Applies the purple clinical learning visual style. |
| TwoFactorAdminLogin | Plugin | Remains disabled/blocked in this fork. |

Sources: [README.md:115-124](README.md#L115-L124)

## Core System Requirements

The platform operates on standard web server stacks but requires specific architectures for production images.

### Minimal Infrastructure
*  **PHP**: Requires version 8.1.29 or higher with mbstring and PDO drivers.
*  **Database**: Supports MySQL 8.0+, PostgreSQL 14+, or MariaDB 10.3.38+.
*  **Web Server**: Compatible with Apache 2.4 or Nginx 1.1.

Sources: [README.md:132-136](README.md#L132-L136)

### Production AWS ECR Setup
The production environment uses specialized Amazon Elastic Container Registry (ECR) images.
*  **Architecture**: Images target Linux ARM64.
*  **Capacity**: Requires ARM64-compatible ECS, Fargate, or EC2 instances.

Sources: [README.md:126-130](README.md#L126-L130)

## Editor Localization

The system integrates CKEditor for rich text survey creation. Localization files provide translated interface strings for global clinical researchers.

| File Path | Language | Key Components Translated |
| :--- | :--- | :--- |
| `assets/packages/ckeditor/lang/th.js` | Thai | Application labels, common buttons, and help text. |
| `assets/packages/ckeditor/lang/ja.js` | Japanese | UI elements for the rich text editor panel. |
| `assets/packages/ckeditor/lang/ar.js` | Arabic | RTL (Right-to-Left) directionality and labels. |

Sources: [assets/packages/ckeditor/lang/th.js:1-10](assets/packages/ckeditor/lang/th.js#L1-L10), [assets/packages/ckeditor/lang/ja.js:1-10](assets/packages/ckeditor/lang/ja.js#L1-L10), [assets/packages/ckeditor/lang/ar.js:1-10](assets/packages/ckeditor/lang/ar.js#L1-L10)

## Local Development Setup

You can run the branded stack locally using Docker. 

1.  Clone the repository.
2.  Copy `.env.example` to `.env`.
3.  Modify `CALMOS_ADMIN_*` variables in the `.env` file.
4.  Execute `docker compose up --build`.
5.  Access the interface at `http://localhost:8090/admin`.

Sources: [README.md:119-124](README.md#L119-L124)

## Summary

The CALMOS white-label features transform LimeSurvey into a clinical learning tool. By applying specific themes, logos, and security restrictions, the project maintains a consistent brand identity for the Clinical Adaptive Learning Model. Deployment relies on containerized ARM64 images for production stability.
