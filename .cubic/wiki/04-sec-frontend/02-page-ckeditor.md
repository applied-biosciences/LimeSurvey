---
title: "CKEditor Configuration"
wiki_page_id: "page-ckeditor"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js)
- [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/pl.js](assets/packages/ckeditor/lang/pl.js)
</details>

# CKEditor Configuration

CKEditor 4 serves as the primary rich text editor for LimeSurvey, enabling users to format survey content, questions, and descriptions using a WYSIWYG interface. The configuration architecture integrates standard text processing features with specialized modules for accessibility, multimedia handling, and source code management.

The editor uses a plugin-based system where specific functionalities are controlled by localized configuration objects. Key modules identified in the configuration include **A11yFirst** for accessibility compliance, **CodeMirror** for source code editing, and **HTML5 Video** for media embedding.

Sources: [assets/packages/ckeditor/lang/en.js:1-10](assets/packages/ckeditor/lang/en.js#L1-L10), [assets/packages/ckeditor/lang/en.js:467](assets/packages/ckeditor/lang/en.js#L467)

## Localization and Internationalization (i18n)

The editor supports a wide array of languages through independent locale files. Each file populates the `CKEDITOR.lang` object with a specific language code. This architecture allows the system to map UI labels, help text, and plugin descriptions dynamically based on the user's interface language.

```mermaid
flowchart TD
    A[LimeSurvey UI Request] --> B{Detect Locale}
    B -->|Language: en| C[Load lang/en.js]
    B -->|Language: ja| D[Load lang/ja.js]
    B -->|Language: pl| E[Load lang/pl.js]
    C --> F[Populate CKEDITOR.lang['en']]
    D --> G[Populate CKEDITOR.lang['ja']]
    E --> H[Populate CKEDITOR.lang['pl']]
    F & G & H --> I[Editor UI Rendering]
```

The diagram shows how the system selects and loads specific language files to populate the global CKEditor language object.

Sources: [assets/packages/ckeditor/lang/en.js:5](assets/packages/ckeditor/lang/en.js#L5), [assets/packages/ckeditor/lang/ja.js:5](assets/packages/ckeditor/lang/ja.js#L5), [assets/packages/ckeditor/lang/pl.js:5](assets/packages/ckeditor/lang/pl.js#L5)

## Accessibility Configuration (A11yFirst)

The A11yFirst module is integrated to ensure that content created within the editor is perceivable and understandable by people with disabilities. It enforces structural integrity by managing heading levels and image attributes.

### Heading and Paragraph Semantics
The module restricts heading usage to ensure proper nesting (H1 through H6). It prohibits the use of heading levels for purely visual styling, recommending `Inline Style` options instead.
*  **H1**: Typically used once as the document title.
*  **H2 - H6**: Used for sections and subsections to establish a hierarchical relationship.

Sources: [assets/packages/ckeditor/lang/en.js:472-515](assets/packages/ckeditor/lang/en.js#L472-L515)

### Accessible Media Descriptions
The configuration mandates specific attributes for images to support screen readers:
*  **Alternative Text**: Succinctly describes function and content (maximum 100 characters).
*  **Long Descriptions**: Required for complex images like charts or scientific diagrams, placed adjacent to the image.
*  **Captions**: Utilizes the `figcaption` element within a `figure` container for visual labeling.

Sources: [assets/packages/ckeditor/lang/en.js:540-575](assets/packages/ckeditor/lang/en.js#L540-L575)

## Source Editing via CodeMirror

The CodeMirror plugin provides a specialized interface for editing raw HTML source code. It includes keyboard shortcuts for efficient development and automated formatting.

| Action | Shortcut (Windows/Linux) |
| :--- | :--- |
| Comment Selection | `CTRL + K` |
| Uncomment Selection | `CTRL + SHIFT + K` |
| Auto Format | `CTRL + ALT + K` |
| Expand/Collapse Code Block | `CTRL + Q` |
| Search Source | `CTRL + F` |
| Find Next | `CTRL + G` |
| Replace Code | `CTRL + SHIFT + F` |

Sources: [assets/packages/ckeditor/lang/en.js:634-644](assets/packages/ckeditor/lang/en.js#L634-L644)

## Multimedia and HTML5 Video

The editor supports native HTML5 video embedding, allowing for responsive media delivery within surveys.

### Supported Video Formats
The configuration recognizes specific file extensions for media assets:
*  MP4
*  WebM
*  Ogv

### Configurable Video Properties
Users can manage the following properties through the video dialog:
*  **Autoplay**: Determines if the video starts immediately.
*  **Loop**: Controls continuous playback.
*  **Responsive Width**: Adjusts video size based on the container.
*  **Controls**: Toggles the visibility of the native browser video player controls.
*  **Poster**: Defines a thumbnail URL to display before the video plays.

Sources: [assets/packages/ckeditor/lang/en.js:653-668](assets/packages/ckeditor/lang/en.js#L653-L668)

## Toolbar and Clipboard Logic

The editor organizes functionality into distinct toolbar groups, providing a consistent layout across different LimeSurvey modules.

```mermaid
graph TD
    subgraph ToolbarGroups
        Document[Document]
        Clipboard[Clipboard/Undo]
        Editing[Editing]
        Forms[Forms]
        BasicStyles[Basic Styles]
        Paragraph[Paragraph]
        Links[Links]
        Insert[Insert]
        Styles[Styles]
        Colors[Colors]
        Tools[Tools]
    end
```

The graph represents the logical grouping of editor tools defined in the common configuration.

### Clipboard Security
The editor logic handles browser security restrictions regarding automated clipboard operations. If a browser blocks automatic copying or cutting, the system instructs the user to use standard keyboard shortcuts (`Ctrl/Cmd+C` or `Ctrl/Cmd+X`).

Sources: [assets/packages/ckeditor/lang/en.js:122-132](assets/packages/ckeditor/lang/en.js#L122-L132), [assets/packages/ckeditor/lang/en.js:140-145](assets/packages/ckeditor/lang/en.js#L140-L145)
