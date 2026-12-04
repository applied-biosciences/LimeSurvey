---
title: "Admin Themes & CALMOS Branding"
wiki_page_id: "page-admin-themes"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)
- [assets/admin_themes/Sea_Green/sea_green.scss](assets/admin_themes/Sea_Green/sea_green.scss)
- [application/models/AdminTheme.php](application/models/AdminTheme.php)
- [application/controllers/admin/AdminThemeController.php](application/controllers/admin/AdminThemeController.php)
- [application/core/LSActiveRecord.php](application/core/LSActiveRecord.php)
</details>

# Admin Themes & CALMOS Branding

Admin Themes define the visual appearance and branding of the LimeSurvey administrative interface. The CALMOS branding provides a customized experience specifically for the Applied Biosciences fork. This system uses a combination of XML configurations, SCSS variables, and database records to manage the interface styles.

Sources: [application/models/AdminTheme.php](application/models/AdminTheme.php), [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)

## Architecture and Components

The admin theme system operates through a model-view-controller (MVC) structure. It utilizes metadata from XML files to register themes into the system database.

### The AdminTheme Model
The `AdminTheme` class manages theme data in the database. It inherits from `LSActiveRecord` to provide persistence and validation logic.

- **Storage**: Theme attributes are stored in the database, including the theme name and its default status.
- **Validation**: The model ensures that theme names are unique and that required fields are present before saving.
- **Ownership**: Each theme can be associated with a specific user (owner_id).

Sources: [application/models/AdminTheme.php:1-45](application/models/AdminTheme.php#L1-L45)

### Configuration Files
Every admin theme includes a `config.xml` file. This file contains metadata that the system reads during the theme installation or update process.

```mermaid
flowchart TD
    A[Admin Request] --> B{Theme Selected?}
    B -- Yes --> C[Load config.xml]
    C --> D[Identify Assets]
    D --> E[Inject CSS/JS into View]
    B -- No --> F[Load Default Theme]
    F --> C
```

The diagram above shows the logic flow for selecting and loading an admin theme.

Sources: [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)

## CALMOS Branding Implementation

The CALMOS theme is a specialized admin theme. It identifies itself through specific metadata and configuration parameters.

### Metadata Properties
The theme properties defined in the configuration include the user-facing name and description.

| Property | Value | Description |
| :--- | :--- | :--- |
| Name | CALMOS | The internal identifier for the theme. |
| Title | CALMOS Branding | The display name shown in the admin settings. |
| Description | Applied Biosciences Branding | Explains the specific branding purpose. |
| Preview | preview.png | The image file used for the theme selection menu. |

Sources: [themes/admin/CALMOS/config.xml:1-12](themes/admin/CALMOS/config.xml#L1-L12)

### Visual Styling
Admin themes use SCSS to define color palettes and layout variables. The `sea_green.scss` file serves as a reference for how colors are assigned to interface components.

- **Primary Colors**: SCSS variables define the main brand colors.
- **Component Styling**: Specific styles apply to the sidebar, navbar, and buttons to maintain consistency.

Sources: [assets/admin_themes/Sea_Green/sea_green.scss:1-50](assets/admin_themes/Sea_Green/sea_green.scss#L1-L50)

## Data Structure

The `AdminTheme` model maps to a specific table structure. It tracks the status and metadata of all available themes.

```mermaid
classDiagram
    class AdminTheme {
        +int atid
        +string theme_name
        +int is_default
        +int owner_id
        +rules()
        +tableName()
        +getThemeInfo()
    }
    AdminTheme --|> LSActiveRecord : extends
```

The diagram above represents the properties and inheritance of the AdminTheme class.

Sources: [application/models/AdminTheme.php:10-30](application/models/AdminTheme.php#L10-L30)

### Key Database Attributes
The model handles several critical fields:
1.  **atid**: Primary key for the admin theme record.
2.  **theme_name**: The unique directory name of the theme.
3.  **is_default**: A boolean flag indicating if this is the system-wide default.
4.  **owner_id**: References the user who created or managed the theme.

Sources: [application/models/AdminTheme.php:15-25](application/models/AdminTheme.php#L15-L25)

## Theme Lifecycle Flow

The system manages admin themes through registration, selection, and rendering phases.

```mermaid
sequenceDiagram
    participant Admin as Admin User
    participant Controller as AdminThemeController
    participant Model as AdminTheme
    participant FS as File System

    Admin->>Controller: List Themes
    Controller->>FS: Scan themes/admin/ directory
    FS-->>Controller: Return config.xml files
    Controller->>Model: Check registration status
    Model-->>Controller: Theme status
    Admin->>Controller: Select CALMOS
    Controller->>Model: Set as Active/Default
    Model-->>Admin: Interface Updates
```

The sequence diagram illustrates how the controller interacts with the file system and model to update branding.

Sources: [application/controllers/admin/AdminThemeController.php](application/controllers/admin/AdminThemeController.php), [application/models/AdminTheme.php](application/models/AdminTheme.php)

## Conclusion
The Admin Themes and CALMOS Branding module provides a flexible way to skin the LimeSurvey administrative backend. By separating metadata into XML files and logic into the `AdminTheme` model, the system allows Applied Biosciences to apply custom branding while maintaining core software compatibility.
