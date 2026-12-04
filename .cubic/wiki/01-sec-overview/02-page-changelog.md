---
title: "Changelog & Version History"
wiki_page_id: "page-changelog"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [editor/public/tinymce/CHANGELOG.md](editor/public/tinymce/CHANGELOG.md)
- [assets/packages/ckeditor/CHANGES.md](assets/packages/ckeditor/CHANGES.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/pt-br.js](assets/packages/ckeditor/lang/pt-br.js)
</details>

# Changelog & Version History

The Changelog & Version History system tracks modifications, bug fixes, and feature additions across the LimeSurvey platform and its integrated third-party components. It provides a structured record of software evolution for developers and administrators to ensure system security and compatibility.

## Component History Architecture

LimeSurvey manages version history through discrete files located within specific sub-modules. Each major component maintains its own historical record to simplify dependency tracking.

### Core Platform History
The central [CHANGELOG.md](CHANGELOG.md) file records high-level changes to the LimeSurvey core application. It serves as the primary reference for version-over-version platform updates.

Sources: [CHANGELOG.md](CHANGELOG.md)

### Editor Component Tracking
The application integrates external Rich Text Editors, specifically CKEditor and TinyMCE. These components maintain independent version logs within the `assets/packages` and `editor/public` directories.

| Component | History File Path | Purpose |
| :--- | :--- | :--- |
| **CKEditor** | `assets/packages/ckeditor/CHANGES.md` | Tracks plugin updates, security patches, and editor API changes. |
| **TinyMCE** | `editor/public/tinymce/CHANGELOG.md` | Documents UI improvements and fixes for the TinyMCE implementation. |

Sources: [assets/packages/ckeditor/CHANGES.md](assets/packages/ckeditor/CHANGES.md), [editor/public/tinymce/CHANGELOG.md](editor/public/tinymce/CHANGELOG.md)

## Version Check Logic

Integrated components include automated version verification systems. The CKEditor module specifically implements a `versionCheck` mechanism to inform users when their current instance is outdated or insecure.

### Automated Notifications
The system uses localized strings to provide feedback across different environments (UI notifications, developer consoles, and "About" dialogs).

```mermaid
flowchart TD
    A[Start Editor Instance] --> B{Check Current Version}
    B -- Version Insecure --> C[Display Insecure Message]
    B -- Update Available --> D[Display Upgrade Message]
    C --> E[Log to Console]
    C --> F[Show UI Notification]
    D --> G[Show About Dialog]
```

*This diagram represents the version verification flow derived from localized language configurations.*

### Localized Feedback Attributes
The `versionCheck` object in the language files defines how versioning information is communicated. It uses variables like `%current`, `%latest`, and `%link` to dynamically populate messages.

- **notificationMessage**: Informs the user within the editor interface that the version is not secure.
- **consoleMessage**: Logs security warnings directly to the browser's developer console.
- **aboutDialogInsecureMessage**: Provides a detailed warning within the application's "About" modal.

Sources: [assets/packages/ckeditor/lang/en.js:81-84](assets/packages/ckeditor/lang/en.js#L81-L84), [assets/packages/ckeditor/lang/pt-br.js:81-84](assets/packages/ckeditor/lang/pt-br.js#L81-L84)

## About Metadata Management

The `about` configuration manages the metadata displayed to the user regarding the current software state. This section typically includes copyright ranges and version identifiers.

### Metadata Elements
Language files define standard labels for versioning displays:
- **dlgTitle**: Specifies the official title of the component version (e.g., "About CKEditor 4").
- **moreInfo**: Provides a link for licensing and detailed version documentation.
- **copy**: Manages the copyright string, often using `$1` as a placeholder for the year range.

Sources: [assets/packages/ckeditor/lang/en.js:86-88](assets/packages/ckeditor/lang/en.js#L86-L88), [assets/packages/ckeditor/lang/pt-br.js:86-88](assets/packages/ckeditor/lang/pt-br.js#L86-L88)

## Conclusion

LimeSurvey employs a distributed versioning strategy. By isolating the history of the core platform from specialized editor packages, the system ensures that third-party updates are documented alongside internal changes. The inclusion of an automated version check system reinforces security by proactively alerting users to necessary upgrades.
