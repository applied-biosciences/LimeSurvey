---
title: "Admin Themes & CALMOS Branding"
wiki_page_id: "page-admin-theme"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [assets/admin_themes/Sea_Green/sea_green.scss](assets/admin_themes/Sea_Green/sea_green.scss)
- [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)
- [application/models/AdminTheme.php](application/models/AdminTheme.php)
- [application/controllers/admin/AdminThemeController.php](application/controllers/admin/AdminThemeController.php)
- [application/helpers/admin/AdminThemeHelper.php](application/helpers/admin/AdminThemeHelper.php)
</details>

# Admin Themes & CALMOS Branding

Admin Themes provide the visual framework for the LimeSurvey administration interface. This system allows the platform to support multiple visual styles and specific organizational brandings, such as the CALMOS theme, by separating the backend logic from the presentation layer.

The branding system uses a combination of XML configuration files for metadata and SCSS/CSS for visual overrides. This architecture ensures that core administrative functionality remains consistent across different themes while allowing for deep customization of the user experience.

## Theme Architecture and Data Model

The `AdminTheme` model serves as the primary interface for managing administrative themes. It extends the core database functionality to track available themes, their installation status, and user-specific theme preferences.

### The AdminTheme Class

The `AdminTheme.php` file defines the attributes and methods required to discover and load themes from the `themes/admin/` directory.

- **Discovery**: The model scans the file system to identify theme directories containing a valid `config.xml`.
- **Validation**: It verifies that the theme contains required assets and follows the established folder structure.
- **Persistence**: While theme files reside on the disk, metadata and user assignments are often cached or stored in the database to optimize performance.

```mermaid
classDiagram
    class AdminTheme {
        +string folder
        +string title
        +string description
        +getAvailableAdminThemes()
        +getThemeMetadata()
        +install()
    }
    class LSActiveRecord {
        <<Core>>
    }
    AdminTheme --|> LSActiveRecord
```

The diagram shows the inheritance relationship between the AdminTheme model and the LimeSurvey core active record class.
Sources: [application/models/AdminTheme.php](application/models/AdminTheme.php)

## CALMOS Theme Configuration

The CALMOS theme represents a specific branding implementation. Its configuration is dictated by a `config.xml` file, which defines how LimeSurvey interacts with the theme assets.

### XML Structure
The `config.xml` file includes metadata and resource definitions:

| Element | Description |
| :--- | :--- |
| `<metadata>` | Contains the name, author, and version of the theme. |
| `<files>` | Lists CSS, JS, and image assets that must be loaded. |
| `<options>` | Defines theme-specific settings such as sidebar behavior or logo paths. |

Sources: [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)

```mermaid
flowchart TD
    A[Admin Request] --> B{Theme Controller}
    B --> C[Load Theme Setting]
    C --> D[Parse config.xml]
    D --> E[Register CSS/JS Assets]
    E --> F[Render Admin Layout]
```

This flowchart illustrates the sequence of operations performed when loading the CALMOS branded interface.
Sources: [application/controllers/admin/AdminThemeController.php](application/controllers/admin/AdminThemeController.php), [themes/admin/CALMOS/config.xml](themes/admin/CALMOS/config.xml)

## Styling and Branding (Sea Green)

Visual branding is achieved through SCSS files that define the color palette and typography. The `sea_green.scss` file provides a concrete example of how color variables are used to create a distinct visual identity within the admin interface.

### Visual Variables
The SCSS system utilizes variables to ensure consistency across the entire administrative dashboard. Key branding elements defined in `sea_green.scss` include:

- **Primary Colors**: Used for headers, primary buttons, and active menu states.
- **Backgrounds**: Define the contrast between the navigation sidebar and the main content area.
- **Alert States**: Specific shades for success, info, warning, and danger messages.

### Style Overrides
The branding system overrides default Bootstrap variables to align with organization-specific styles without modifying the core CSS of the application.

Sources: [assets/admin_themes/Sea_Green/sea_green.scss](assets/admin_themes/Sea_Green/sea_green.scss)

## Theme Management Workflow

Theme management is handled by the `AdminThemeController`, which processes user requests to switch themes or update branding options.

1.  **Selection**: The user selects a theme in the Global Settings or Profile.
2.  **Validation**: The controller validates that the directory exists and contains a valid configuration.
3.  **Application**: The application updates the user's preference and reloads the assets.

| Action | Component | Result |
| :--- | :--- | :--- |
| Set Default | AdminThemeController | Updates `Yii::app()->getConfig('admintheme')` |
| Preview | AdminThemeHelper | Temporarily registers theme assets for the current session |
| Metadata Scan | AdminTheme Model | Returns theme details to the UI |

Sources: [application/controllers/admin/AdminThemeController.php](application/controllers/admin/AdminThemeController.php), [application/helpers/admin/AdminThemeHelper.php](application/helpers/admin/AdminThemeHelper.php)

## Summary

The Admin Themes & CALMOS Branding system provides a robust mechanism for customizing the LimeSurvey administrative interface. By utilizing the `AdminTheme` model for discovery and XML-based configurations for specific brands like CALMOS, the system maintains a clean separation between core application code and visual presentation. Styling assets like `sea_green.scss` enable consistent color application across the dashboard through standardized SCSS variables.
