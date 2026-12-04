---
title: "CKEditor & TinyMCE Configuration"
wiki_page_id: "page-ckeditor"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [assets/packages/ckeditor/config.js](assets/packages/ckeditor/config.js)
- [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js)
- [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js)
</details>

# CKEditor & TinyMCE Configuration

LimeSurvey integrates two major Rich Text Editors (RTE), CKEditor and TinyMCE, to provide WYSIWYG content creation capabilities for surveys, questions, and templates. The configuration management system defines the interface layout, enabled plugins, and localization mappings for these editors. Sources: [assets/packages/ckeditor/config.js](assets/packages/ckeditor/config.js), [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js)

## CKEditor Architecture and Configuration

CKEditor 4 utilizes a central configuration file to define global editor behavior. The `CKEDITOR.editorConfig` function receives a configuration object and applies settings to all instances initialized within the application. Sources: [assets/packages/ckeditor/config.js:10-12](assets/packages/ckeditor/config.js#L10-L12)

### Toolbar Grouping
The editor organizes tools into logical groups. This structure determines how buttons appear in the user interface. Sources: [assets/packages/ckeditor/config.js:13-33](assets/packages/ckeditor/config.js#L13-L33)

- **Clipboard/Undo**: Includes "clipboard" and "undo" functions.
- **Editing**: Contains "find", "selection", and "spellchecker".
- **Basic Styles**: Includes "bold", "italic", and other text decorations.
- **Paragraph**: Controls lists, alignment, and indentation.
- **Links**: Manages URL and anchor creation.
- **Insert**: Handles images, tables, and special characters.

### Button Restrictions
Specific buttons are explicitly removed from the interface to ensure a consistent editing experience or to prevent unsupported formatting. Sources: [assets/packages/ckeditor/config.js:37](assets/packages/ckeditor/config.js#L37)

| Removed Button | Category |
| :--- | :--- |
| Underline | Basic Styles |
| Subscript | Basic Styles |
| Superscript | Basic Styles |

### Content Formatting Tags
The `format_tags` parameter restricts the HTML elements available in the "Format" dropdown menu. Supported tags include `p`, `h1` through `h6`, `pre`, `address`, `div`. Sources: [assets/packages/ckeditor/config.js:40](assets/packages/ckeditor/config.js#L40)

```mermaid
graph TD
    A[CKEDITOR.editorConfig] --> B[Define toolbarGroups]
    B --> C[Configure removeButtons]
    C --> D[Set format_tags]
    D --> E[Editor Instance Applied]
```

The diagram shows the sequence in which configuration parameters are defined before application to the editor instance. Sources: [assets/packages/ckeditor/config.js:12-41](assets/packages/ckeditor/config.js#L12-L41)

## TinyMCE Integration

LimeSurvey implements TinyMCE as a React component. This component manages the editor lifecycle and synchronizes the content state with the application. Sources: [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js:1-10](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js#L1-L10)

### Initialization Parameters
The `TinyMCE` component uses an `init` configuration object to define the feature set. Sources: [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js:14-43](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js#L14-L43)

| Property | Value/Description |
| :--- | :--- |
| **height** | 500 (fixed height) |
| **menubar** | true (enables the top menu bar) |
| **plugins** | includes advlist, autolink, lists, link, image, media, table, code, fullscreen |
| **toolbar** | Defines specific tool buttons like undo, redo, styleselect, bold, italic |
| **content_style** | Sets default font-family and font-size for the editor body |

### Event Handling
The `setup` callback within the `init` object attaches listeners to the TinyMCE instance. These listeners handle internal changes and initialization events. Sources: [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js:35-42](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js#L35-L42)

1. **Change Event**: When content changes, the `onEditorChange` function updates the component state.
2. **Init Event**: Fires when the editor finishes loading.

```mermaid
sequenceDiagram
    participant App as "LimeSurvey React App"
    participant TComp as "TinyMCE Component"
    participant TLib as "TinyMCE Library"
    
    App->>TComp: Mount with props (value, onEditorChange)
    TComp->>TLib: Initialize with init settings
    TLib-->>TComp: editor instance ready
    Note over TComp, TLib: setup() listener attached
    TLib->>TComp: Change Event (User types)
    TComp->>App: Callback onEditorChange(newContent)
```

The diagram represents the flow of data between the LimeSurvey application state and the TinyMCE editor instance. Sources: [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js:11-44](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js#L11-L44)

## Localization and Language Support

Both editors rely on language definition files to map internal identifiers to localized strings. CKEditor uses a `CKEDITOR.lang` object indexed by language code. Sources: [assets/packages/ckeditor/lang/en.js:5-6](assets/packages/ckeditor/lang/en.js#L5-L6), [assets/packages/ckeditor/lang/bg.js:5-6](assets/packages/ckeditor/lang/bg.js#L5-L6)

### Standard Localization Structure
Each language file contains a nested object structure for UI elements. Sources: [assets/packages/ckeditor/lang/en.js:6-100](assets/packages/ckeditor/lang/en.js#L6-L100), [assets/packages/ckeditor/lang/ar.js:6-100](assets/packages/ckeditor/lang/ar.js#L6-L100)

- **Common**: Generic terms like "OK", "Cancel", "URL", "Protocol", and "Browse Server".
- **Notification**: Labels for the notification system.
- **Clipboard**: Localized error messages for copy/cut/paste operations.
- **Colorbutton**: Names for standard colors (Black, Maroon, etc.).
- **Forms**: Properties for buttons, checkboxes, and text fields.

The application selects the appropriate file based on the user's language setting. For example:
- English: `assets/packages/ckeditor/lang/en.js`
- Arabic: `assets/packages/ckeditor/lang/ar.js`
- Bulgarian: `assets/packages/ckeditor/lang/bg.js`

## Conclusion

Configuration for CKEditor and TinyMCE ensures that users interact with a standardized set of tools across different parts of the platform. While CKEditor uses a traditional global configuration object, TinyMCE is managed through a modern React integration, allowing for reactive data binding. Sources: [assets/packages/ckeditor/config.js](assets/packages/ckeditor/config.js), [editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js](editor/src/components/UIComponents/ContentEditor/TinyMCE/TinyMCE.js)
