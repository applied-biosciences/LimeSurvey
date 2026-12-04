---
title: "UI Components & SCSS"
wiki_page_id: "page-ui-components"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
- [assets/packages/ckeditor/lang/en-ca.js](assets/packages/ckeditor/lang/en-ca.js)
- [assets/packages/ckeditor/lang/en-au.js](assets/packages/ckeditor/lang/en-au.js)
</details>

# UI Components & SCSS

The UI Components and SCSS architecture provides a modular, reusable design system for the LimeSurvey Editor. The system primarily relies on **Bootstrap 5** and **SCSS** for styling, avoiding modern abstractions like CSS Modules or Tailwind in favor of a centralized theme structure. Global UI state and component-level primitives are organized to ensure consistency across the survey builder and response viewer.

Sources: [editor/README.md:46-48](editor/README.md#L46-L48), [editor/README.md:387-392](editor/README.md#L387-L392)

## Styling Architecture

The project uses a centralized SCSS methodology. All styles reside within the `src/themes/` directory. A master entry point, `index.scss`, imports Bootstrap source files, custom variable overrides, and component-specific stylesheets.

### SCSS File Structure
The hierarchy ensures that design tokens (variables) are available to all downstream component styles.

```mermaid
flowchart TD
    Index[index.scss Master Entry] --> Variables[variables.scss Design Tokens]
    Index --> Utils[utils.scss Mixins/Helpers]
    Index --> Custom[customizations.scss Global Overrides]
    Index --> Bootstrap[Bootstrap 5 SCSS Source]
    Index --> ComponentStyles[Component Folders]
    ComponentStyles --> Accordion[accordion.scss]
    ComponentStyles --> TopBar[topbar.scss]
    ComponentStyles --> Modals[modals.scss]
```

Sources: [editor/README.md:395-404](editor/README.md#L395-L404)

### Load Order and Specificity
Stylesheets are imported in a specific order in `App.js` to manage CSS specificity:
1. Compiled Bootstrap utilities (`bootstrap.min.css`) for rapid prototyping.
2. The SCSS master file (`themes/index.scss`) for variable-aware component styling.
3. Icon fonts (`remixicon.css`).

Sources: [editor/README.md:428-435](editor/README.md#L428-L435)

## UI Primitives

Generic reusable UI components are housed in `editor/src/components/UIComponents/`. These include fundamental elements like buttons, inputs, and form controls. While the project includes **MUI Material v5**, it is reserved for legacy support. All new development must utilize the Bootstrap 5-based primitives and utility classes.

Sources: [editor/README.md:46-48](editor/README.md#L46-L48), [editor/README.md:144-156](editor/README.md#L144-L156)

### Design Tokens
The design system extends Bootstrap's variable system with a custom color palette and typography settings.

| Token Group | Values / Details | Role |
| :--- | :--- | :--- |
| **Primary Brand** | `$grape`, `$aubergine` | Brand identification and dark accents |
| **Secondary** | `$zucchini`, `$blueberry`, `$litschi` | UI accents and highlights |
| **Status** | `$orange`, `$banana`, `$apple` | Error, warning, and success indicators |
| **Grayscale** | `$g-100` to `$g-900` | Neutrals for backgrounds and borders |
| **Typography** | IBM Plex Sans (14px base) | Global font face and sizing |
| **Shape** | `$border-radius: 4px` | Standardized corner rounding |

Sources: [editor/README.md:406-426](editor/README.md#L406-L426)

## Editor Integration (CKEditor)

The UI includes a customized **CKEditor 4** instance, modified via the **A11yFirst** project to enforce accessibility. The editor UI provides standardized labels and tooltips across various localizations (English, GB, CA, AU).

### Standard UI Actions
The editor implements a set of common interface labels used in dialogs and panels.

| UI Element | Functionality |
| :--- | :--- |
| `common.ok` | Validates and submits a dialog |
| `common.cancel` | Dismisses changes and closes dialog |
| `common.preview` | Opens a read-only visual representation |
| `common.resize` | Allows manual adjustment of editor dimensions |

Sources: [assets/packages/ckeditor/lang/en.js:12-25](assets/packages/ckeditor/lang/en.js#L12-L25), [assets/packages/ckeditor/lang/en-gb.js:12-25](assets/packages/ckeditor/lang/en-gb.js#L12-L25)

### Accessibility Components
The **A11yFirst** modification introduces specific help components within the UI to guide users in creating accessible content.

```mermaid
graph TD
    A[A11yFirst Help Panel] --> B[Heading / Paragraph Logic]
    A --> C[List Management]
    A --> D[Accessible Image Descriptions]
    A --> E[Link Display Text Guidelines]
    
    B --> B1[H1-H6 Hierarchy Enforcement]
    C --> C1[Semantic Grouping]
    D --> D1[Alt Text & Long Descriptions]
```

Sources: [assets/packages/ckeditor/lang/en.js:145-155](assets/packages/ckeditor/lang/en.js#L145-L155), [assets/packages/ckeditor/lang/en-gb.js:145-155](assets/packages/ckeditor/lang/en-gb.js#L145-L155)

## State and State Indicators

The UI components do not use Redux or Context for shared state. Instead, they subscribe to the **TanStack React Query** cache. The UI provides visual feedback for background processes through specific state keys.

- **STATES.SAVE_STATE**: Indicates if a save is in progress or completed.
- **STATES.IS_PATCH_SURVEY_RUNNING**: Disables UI controls to prevent concurrent mutations.
- **STATES.ERRORS**: Maps validation and API errors to specific UI entities for field-level feedback.

Sources: [editor/README.md:200-217](editor/README.md#L200-L217)

### Save Status Sequence
The UI components trigger a debounced save operation when user input is detected.

```mermaid
sequenceDiagram
    participant User as User Interface
    participant Buffer as Operations Buffer
    participant API as Survey Service
    
    User->>Buffer: addToBuffer(operation)
    Note over Buffer: Validates with Joi
    Buffer-->>User: Update bufferHash (Signal re-render)
    Note over User: Wait 1000ms (Debounce)
    User->>API: surveyPatch(operations)
    API-->>User: setErrorsFromPatchResponse()
    User->>Buffer: clearBuffer({ ready: true })
```

Sources: [editor/README.md:347-367](editor/README.md#L347-L367)

## Iconography and Assets

The project integrates two main icon libraries through class-based application:
- **Remixicon**: The primary icon font for general UI actions.
- **FontAwesome**: Used for specific social or specialized symbols.

The standard font, **IBM Plex Sans**, is loaded via a Google Fonts import in `index.scss` to maintain a consistent root font size of 14px.

Sources: [editor/README.md:391-393](editor/README.md#L391-L393), [editor/README.md:419-421](editor/README.md#L419-L421)

The LimeSurvey UI architecture prioritizes **functional CSS** through Bootstrap and **reactive UI** through React Query, ensuring that styling remains decoupled from business logic while maintaining a single source of truth for the visual state.

Sources: [editor/README.md:183-185](editor/README.md#L183-L185)
