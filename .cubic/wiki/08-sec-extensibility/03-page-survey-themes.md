---
title: "Survey Themes & Templating"
wiki_page_id: "page-survey-themes"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/helpers/SurveyThemeHelper.php](application/helpers/SurveyThemeHelper.php)
- [themes/survey/fruity_twentythree/config.xml](themes/survey/fruity_twentythree/config.xml)
- [themes/survey/vanilla/config.xml](themes/survey/vanilla/config.xml)
- [themes/survey/bootswatch/config.xml](themes/survey/bootswatch/config.xml)
- [application/core/LSETwigViewRenderer.php](application/core/LSETwigViewRenderer.php)
- [assets/survey_themes/README.md](assets/survey_themes/README.md)
</details>

# Survey Themes & Templating

Survey Themes & Templating manage the visual appearance and user interaction of surveys. The system uses a hierarchical architecture where themes can extend base configurations, utilizing Twig for logic-driven rendering and XML for configuration management. Themes define everything from CSS and JavaScript assets to complex UI behavior like popups and progress bars.

The templating engine integrates with the PHP backend to provide a flexible environment for developers to create monochrome variations, responsive layouts, and specialized question renderers. This system ensures surveys remain accessible (WCAG 2.0 compliant) while allowing deep brand customization.

Sources: [assets/survey_themes/README.md](assets/survey_themes/README.md), [themes/survey/fruity_twentythree/config.xml:17-21](themes/survey/fruity_twentythree/config.xml#L17-L21), [README.md:32-35](README.md#L32-L35)

## Theme Hierarchy and Manifests

LimeSurvey themes utilize a parent-child relationship. A "mother" theme, such as `vanilla`, provides base CSS, JS, and Twig files. Extended themes like `fruity` or `bootswatch` inherit these files and can selectively add, remove, or replace them using a `config.xml` manifest.

### manifest Configuration
The `config.xml` file is the central source of truth for a theme. It contains metadata, compatibility versions, and specific asset management instructions.

| Section | Description |
| :--- | :--- |
| `metadata` | Defines theme name, title, author, and description. |
| `compatibility` | Lists supported LimeSurvey core versions (e.g., 6.0, 7.0). |
| `files` | Specifies CSS, JS, and Print CSS files to `add`, `remove`, or `replace`. |
| `options` | Defines theme-specific settings available in the administration panel. |
| `engine` | Configures the Twig view directory and asset packages to load. |

Sources: [themes/survey/vanilla/config.xml:13-33](themes/survey/vanilla/config.xml#L13-L33), [themes/survey/fruity_twentythree/config.xml:51-81](themes/survey/fruity_twentythree/config.xml#L51-L81)

### Inheritance Logic
When a theme extends another, it does not need to redefine assets present in the parent unless a replacement is required.
*  **Add/Replace**: Using `<add>` for a file name already in the mother theme triggers an automatic replacement.
*  **Remove**: The `<remove>` tag explicitly excludes a file from the parent theme.
*  **Inherit**: Files not mentioned are automatically loaded from the parent.

Sources: [themes/survey/vanilla/config.xml:43-52](themes/survey/vanilla/config.xml#L43-L52), [themes/survey/fruity_twentythree/config.xml:56-65](themes/survey/fruity_twentythree/config.xml#L56-L65)

## Asset Management and Build Pipeline

Themes process source assets like SCSS and ES6 JavaScript into production-ready CSS and JS bundles. This pipeline typically uses Gulp for automation and Browserify/Babel for script transpilation.

```mermaid
flowchart TD
    A[SCSS Templates] --> B{Gulp Build}
    C[JS Modules] --> B
    B --> D[Variation CSS]
    B --> E[Minified Theme JS]
    D --> F[Survey Runtime]
    E --> F
```

The diagram above shows how source templates and modules are processed into variations and runtime scripts.

### Color Variations
Themes like `fruity_twentythree` support single color variations. Developers use a base SCSS template where variables like `$base-color` are replaced at build time.

*  **Fruity variations**: Apple (#14AE5C), Blueberry (#5076FF), Grape (#8146F6), Mango (#ED5046).
*  **Vanilla options**: Focuses on web-safe and system-standard fonts like Arial, Courier New, and Georgia.

Sources: [assets/survey_themes/README.md:28-45](assets/survey_themes/README.md#L28-L45), [themes/survey/fruity_twentythree/config.xml:145-160](themes/survey/fruity_twentythree/config.xml#L145-L160)

## Rendering Engine (LSETwigViewRenderer)

The system uses Twig as its primary template engine. The `LSETwigViewRenderer` class handles the conversion of `.twig` files into HTML. It provides custom functions and filters specifically for LimeSurvey data, such as `gT()` for translations and `aSurveyInfo` for survey metadata.

### View Structure
Themes divide views into screens (e.g., `question`, `surveylist`, `welcome`, `completed`). Each screen maps to a specific layout and set of subviews.

```mermaid
graph TD
    S[Screen: Question] --> L[layout_global.twig]
    L --> C[./subviews/content/main.twig]
    L --> F[./subviews/footer/footer.twig]
    C --> Q[./subviews/survey/question.twig]
    Q --> A[./subviews/survey/question_subviews/answers.twig]
```

The diagram displays the nested Twig file structure for rendering a single question page.

Sources: [application/core/LSETwigViewRenderer.php](application/core/LSETwigViewRenderer.php), [themes/survey/fruity_twentythree/config.xml:187-210](themes/survey/fruity_twentythree/config.xml#L187-L210)

## Theme Helper Logic

The `SurveyThemeHelper` class manages the lifecycle and selection of themes. It identifies which theme is active for a survey based on SID (Survey ID) or global settings and resolves file paths across the inheritance chain.

### Key Responsibilities
1.  **Path Resolution**: Determining if a requested asset should come from the local theme folder or the mother theme.
2.  **Configuration Loading**: Reading `config.xml` and merging it with database overrides.
3.  **Package Management**: Injecting third-party packages (like `pjax`, `moment`, or `remixicon`) defined in the manifest.

Sources: [application/helpers/SurveyThemeHelper.php](application/helpers/SurveyThemeHelper.php), [themes/survey/fruity_twentythree/config.xml:175-182](themes/survey/fruity_twentythree/config.xml#L175-L182)

## Customization Options

Theme manifests define a set of options that administrators can toggle in the React-based theme editor. These options are injected into Twig views via the `aSurveyInfo.options` array.

| Option Name | Type | Purpose |
| :--- | :--- | :--- |
| `showpopups` | `buttons` | Controls if hints appear in popups or on the page. |
| `fixnumauto` | `buttons` | Automatically formats numeric values. |
| `font` | `dropdown` | Changes the typography of the survey. |
| `bodybackgroundcolor`| `colorpicker` | Sets the primary background color. |
| `brandlogo` | `buttons` | Toggles the display of the organizational logo. |

Sources: [themes/survey/fruity_twentythree/config.xml:87-120](themes/survey/fruity_twentythree/config.xml#L87-L120), [themes/survey/vanilla/config.xml:71-85](themes/survey/vanilla/config.xml#L71-L85)

## Conclusion

The Survey Themes & Templating system provides a robust framework for decoupling survey logic from presentation. By leveraging XML manifests for asset management and Twig for modular rendering, LimeSurvey allows for complex, multi-layered theme development. The build pipeline ensures performance through minification and variation-specific CSS, supporting highly customized and accessible survey experiences.
