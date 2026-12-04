---
title: "Introduction & CALMOS White-Label Features"
wiki_page_id: "page-intro"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)
- [CHANGELOG.md](CHANGELOG.md)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
- [assets/packages/ckeditor/lang/en-ca.js](assets/packages/ckeditor/lang/en-ca.js)
</details>

# Introduction & CALMOS White-Label Features

The CALMOS Survey project is a specialized fork of LimeSurvey, an open-source online survey platform. This fork provides a branded deployment specifically tailored for the Clinical Adaptive Learning Model (CALMOS). It integrates core LimeSurvey functionalities with specific white-label modifications to meet the visual and functional requirements of the CALM initiative.

Sources: [README.md:1-12](README.md#L1-L12), [README.md:92-94](README.md#L92-L94)

## Core Platform Overview

LimeSurvey operates as the foundation for the CALMOS deployment. It allows users to create unlimited surveys and questions across 30+ question types. The platform includes an integrated editor for content creation and supports multilingual surveys in over 80 languages.

Key operational features include:
*  **Multilingual Support**: Uses language-specific assets to provide localized user interfaces.
*  **Editor Integration**: Incorporates the CKEditor for rich text manipulation within survey design.
*  **Security and Compliance**: Ensures GDPR compliance and supports data anonymization.
*  **Extensibility**: Supports plugins for survey themes and authentication modules.

Sources: [README.md:37-62](README.md#L37-L62), [assets/packages/ckeditor/lang/en-gb.js:1-5](assets/packages/ckeditor/lang/en-gb.js#L1-L5)

## CALMOS White-Label Features

The white-label deployment applies specific branding and security configurations to the base platform.

### Visual Branding
The system implements a custom admin theme named "CALMOS". This theme includes:
*  A purple color palette for the administrative interface.
*  The CALM project logo.
*  Support for on-brand survey elements including custom fonts, colors, and CSS.

Sources: [README.md:92-94](README.md#L92-L94), [README.md:46](README.md#L46)

### Authentication and Access Control
The fork modifies the standard LimeSurvey authentication flow. It uses standard username and password login but explicitly blocks the `TwoFactorAdminLogin` plugin for this specific deployment. Local administrators are initialized during the first stack start using environment variables.

```mermaid
graph TD
    A[User Access Request] --> B{Auth Method}
    B --> C[Standard Password Login]
    B -- Blocked --> D[Two-Factor Auth Plugin]
    C --> E[Admin Dashboard access]
    E --> F[Purple Theme Applied]
    E --> G[CALM Logo Displayed]
```

The diagram shows the authentication flow and subsequent UI branding application.
Sources: [README.md:92-98](README.md#L92-L98)

### Feature Configuration Summary

| Feature Category | Implementation Details |
| :--- | :--- |
| **Theme** | Custom "CALMOS" Purple admin theme |
| **Logo** | CALM Project Logo |
| **Login Security** | TwoFactorAdminLogin plugin is blocked |
| **Admin Setup** | Created from `CALMOS_ADMIN_*` variables |
| **Compliance** | WCAG 2.0 and GDPR compliant |

Sources: [README.md:55-57](README.md#L55-L57), [README.md:92-96](README.md#L92-L96)

## Deployment and Environment

The application runs within a Docker containerized environment. Initial setup relies on environment variables to configure core administrative credentials.

### Installation Requirements
The system requires a PHP-ready web server (Apache or Nginx) and a compatible database engine.

*  **PHP**: Version ≥ 8.1.29 with `mbstring` and `PDO` drivers.
*  **Database**: MySQL ≥ 8.0, PostgreSQL ≥ 14, MariaDB ≥ 10.3.38, or MSSQL ≥ 2019.
*  **Architecture**: The published AWS ECR image is built for Linux ARM64.

Sources: [README.md:104-110](README.md#L104-L110), [CALMOS-DEPLOYMENT.md](CALMOS-DEPLOYMENT.md)

### Local Execution Procedure
1.  Copy `.env.example` to `.env`.
2.  Replace default passwords in the `.env` file.
3.  Execute `docker compose up --build`.
4.  Access the interface at `http://localhost:8090/admin`.

Sources: [README.md:96-102](README.md#L96-L102)

## Content Editing System

The project includes CKEditor for content editing, using localized language files to manage the UI text. These files define mappings for common interface elements such as toolbars, buttons, and dialog messages.

```mermaid
flowchart TD
    subgraph Assets
        L1[en-gb.js]
        L2[en-ca.js]
    end
    Editor[CKEditor Instance] --> AssetLoad[Load Language File]
    AssetLoad --> L1
    AssetLoad --> L2
    L1 --> UI[Populate Toolbars/Labels]
```

The diagram illustrates how the editor leverages external language assets for its interface.
Sources: [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js), [assets/packages/ckeditor/lang/en-ca.js](assets/packages/ckeditor/lang/en-ca.js)

### Summary
The CALMOS deployment of LimeSurvey provides a standardized, clinically-branded survey environment. It prioritizes a specific visual identity through its purple theme and logo while enforcing a specific authentication policy by disabling two-factor login plugins in favor of standard credentials.
