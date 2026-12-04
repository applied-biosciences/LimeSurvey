---
title: "Survey Themes & Templating"
wiki_page_id: "page-survey-theme"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [themes/survey/vanilla/config.xml](themes/survey/vanilla/config.xml)
- [themes/survey/fruity/config.xml](themes/survey/fruity/config.xml)
- [themes/survey/fruity_twentythree/config.xml](themes/survey/fruity_twentythree/config.xml)
- [themes/survey/bootswatch/config.xml](themes/survey/bootswatch/config.xml)
- [themes/question/README.md](themes/question/README.md)
- [assets/survey_themes/README.md](assets/survey_themes/README.md)
- [editor/README.md](editor/README.md)

</details>

# Survey Themes & Templating

LimeSurvey provides a robust theme and templating system that separates survey logic from visual presentation. The system utilizes XML configuration files for metadata and options, Twig for HTML layout, and a Gulp-based pipeline for asset compilation. This architecture allows developers to create highly customizable survey interfaces by extending base themes like `vanilla`.

Sources: [themes/survey/vanilla/config.xml](themes/survey/vanilla/config.xml), [themes/survey/fruity/config.xml](themes/survey/fruity/config.xml), [assets/survey_themes/README.md](assets/survey_themes/README.md)

## Theme Architecture and Inheritance

The LimeSurvey theme system supports inheritance, where "extended" themes override or add to the files and configurations of a "mother" theme. The `vanilla` theme serves as the primary base for Bootstrap-based survey interfaces. Themes like `fruity` and `bootswatch` extend `vanilla` to provide additional features and styles.

```mermaid
graph TD
    Vanilla[Vanilla Base Theme]
    Fruity[Fruity Theme]
    Bootswatch[Bootswatch Theme]
    Fruity23[Fruity TwentyThree]

    Fruity -- extends --> Vanilla
    Bootswatch -- extends --> Vanilla
    Fruity23 -- extends --> Vanilla
```

The inheritance model ensures that if a file exists in the mother theme but is not redefined in the extended theme, the system uses the mother theme's version. Use the `<add>`, `<remove>`, or `<replace>` tags in the `config.xml` to manage theme files.

Sources: [themes/survey/vanilla/config.xml:1-20](themes/survey/vanilla/config.xml#L1-L20), [themes/survey/fruity/config.xml:1-30](themes/survey/fruity/config.xml#L1-L30), [themes/survey/bootswatch/config.xml:1-25](themes/survey/bootswatch/config.xml#L1-L25)

### The Manifest File (config.xml)
Every survey theme requires a `config.xml` file. This manifest is imported into the database during theme installation and defines four main sections:

1.  **Metadata**: Contains theme identity such as name, title, version, and author details.
2.  **Files**: Lists CSS and JavaScript files to include.
3.  **Options**: Defines administrator-editable settings (e.g., background color, font, logo).
4.  **Engine**: Specifies technical requirements like the CSS framework (Bootstrap) and required packages (e.g., pjax, moment).

Sources: [themes/survey/vanilla/config.xml:13-110](themes/survey/vanilla/config.xml#L13-L110), [themes/survey/fruity/config.xml:14-115](themes/survey/fruity/config.xml#L14-L115)

## Asset Build Pipeline

LimeSurvey uses a Gulp-based build system to manage SCSS and JavaScript assets for modern themes. This pipeline allows for the generation of multiple color variations from a single SCSS template.

| Theme | Build Command | Description |
| :--- | :--- | :--- |
| **fruity_twentythree** | `yarn gulp build_survey_theme_fruity_twentythree` | Compiles LTR/RTL CSS and bundles JS modules using Browserify and Babel. |
| **fruity** | `yarn gulp build_survey_theme_fruity` | Compiles monochrome SCSS variations into minified CSS. |

Sources: [assets/survey_themes/README.md:1-55](assets/survey_themes/README.md#L1-L55)

### Color Variations
Themes define base colors in their build configurations. For example, `fruity_twentythree` includes variations such as `apple` (#14AE5C) and `grape` (#8146F6). The Gulp task replaces the `$base-color` variable in `theme_template.scss` to produce variation-specific CSS files.

Sources: [assets/survey_themes/README.md:25-35, 45-55](assets/survey_themes/README.md#L25-L35)

## Theme Options and Customization

The `options` block in `config.xml` provides an interface for users to customize theme behavior without editing code. LimeSurvey renders these as UI elements in the admin backend.

| Option Type | Attribute Usage | Description |
| :--- | :--- | :--- |
| **buttons** | `options="on\|off"` | Renders a toggle switch for features like "Hide privacy info". |
| **colorpicker** | `type="colorpicker"` | Allows users to select HEX codes for backgrounds or fonts. |
| **dropdown** | `type="dropdown"` | Provides a list of fonts or theme variations. |
| **duration** | `type="duration"` | Configures milliseconds for animations. |

Extended themes often add specific customization categories. For instance, `fruity` includes a comprehensive "Animations" category using `animate.css` groups like "Attention Seekers" and "Fading Entrances".

Sources: [themes/survey/fruity/config.xml:65-350](themes/survey/fruity/config.xml#L65-L350), [themes/survey/fruity_twentythree/config.xml:90-150](themes/survey/fruity_twentythree/config.xml#L90-L150)

## Question Themes

Question themes allow for specialized rendering of specific question types. They follow a similar structure to survey themes but are contained within the `question_templates` directory.

### Question Theme Folder Structure
A question theme must adhere to a specific directory layout to load correctly:

```text
upload/question_templates/
└── [theme_name]/
    └── survey/
        └── questions/
            └── answer/
                └── [question_type]/
                    ├── answer.php
                    ├── assets/ (css, scripts, preview images)
                    ├── rows/ (Twig or PHP templates for rows)
                    └── config.xml
```

Sources: [themes/question/README.md:145-165](themes/question/README.md#L145-L165)

### Custom Attributes
Question themes can define unique attributes in their `config.xml`. These attributes appear in the question editor's sidebar. For example, a developer can define a `myCustomAttribute` with an `inputtype` of `text` to allow per-question settings.

Sources: [themes/question/README.md:55-85](themes/question/README.md#L55-L85)

## Technical Implementation Details

LimeSurvey uses an engine definition to load required third-party extensions.

```mermaid
flowchart TD
    Engine[Engine Definition] --> Packages[Packages: pjax, moment, fonts]
    Engine --> ViewDir[View Directory: views]
    Engine --> OptionsPage[Options Page: core or custom]
    Engine --> Framework[CSS Framework: bootstrap]
```

### Template Editor Screens
The `template_editor` block in the manifest defines which Twig files correspond to specific survey screens (e.g., `welcome`, `surveylist`, `question`). This enables the backend Theme Editor to provide the correct files for live editing.

Sources: [themes/survey/vanilla/config.xml:112-150](themes/survey/vanilla/config.xml#L112-L150), [themes/survey/fruity/config.xml:400-450](themes/survey/fruity/config.xml#L400-L450)

## Summary

The LimeSurvey templating system combines XML-based configuration with flexible inheritance to enable wide-ranging visual customizations. By leveraging the Bootstrap framework and a standardized asset pipeline, developers can create themes that range from simple color changes to complex, animated interfaces. The system further extends this flexibility to individual questions through dedicated question themes.
