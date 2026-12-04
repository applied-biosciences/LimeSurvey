---
title: "Configuration Options"
wiki_page_id: "page-config"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/is.js](assets/packages/ckeditor/lang/is.js)
</details>

# Configuration Options

Configuration options in the LimeSurvey Editor govern the behavior of the React-based single-page application (SPA). These settings range from environment-level build flags to internal state management keys and localized rich-text editor defaults. The editor relies on static configurations for API interaction, build modes, and user interface preferences to ensure consistent operation within the LimeSurvey PHP backend.

Sources: [editor/README.md](editor/README.md), [assets/packages/ckeditor/lang/en.js:1-10](assets/packages/ckeditor/lang/en.js#L1-L10)

## Frontend Environment Configuration

The editor frontend uses environment variables to switch between operational modes. These variables are evaluated during the build process or at runtime to determine data sources and development behaviors.

| Variable | Description |
| :--- | :--- |
| `REACT_APP_DEMO_MODE` | Controls "Demo Mode". When enabled, the app reads local JSON fixtures instead of making REST v2 API calls. |
| `STORYBOOK_DEV` | Used for Storybook development. When set to `'true'`, hooks and services short-circuit to prevent live API side-effects. |
| `REACT_APP_RELEASE` | Used as a cache buster for the React Query persistence layer, combined with the git commit hash. |

Sources: [editor/README.md:12-25](editor/README.md#L12-L25), [editor/README.md:120-130](editor/README.md#L120-L130)

## State Management Configuration

LimeSurvey Editor uses TanStack React Query v5 as a universal state store. Configuration for global state is centralized through the `STATES` constant, which defines keys for both server-synchronized data and transient client-side UI state.

### Global State Keys (STATES)

Components subscribe to these keys to react to data changes without using typical React Context or Redux stores.

| Key | Purpose |
| :--- | :--- |
| `STATES.SURVEY` | Stores the full survey data object fetched from the API. |
| `STATES.BUFFER` | Manages the `OperationsBuffer` instance for pending unsaved changes. |
| `STATES.FOCUSED_ENTITY` | Tracks the survey element currently selected for editing. |
| `STATES.AUTH` | Stores JWT tokens, user IDs, and expiry information. |
| `STATES.ERRORS` | Maps validation and API errors to specific survey entities. |

The following diagram illustrates the relationship between the configuration keys and the application flow:

```mermaid
graph TD
    subgraph Storage
    STATES_AUTH[STATES.AUTH]
    STATES_SURVEY[STATES.SURVEY]
    STATES_BUFFER[STATES.BUFFER]
    end

    API[REST v2 API] -->|JWT| STATES_AUTH
    API -->|Survey Data| STATES_SURVEY
    User[User Interaction] -->|Field Edit| STATES_BUFFER
    STATES_BUFFER -->|Flush Operations| API
    STATES_SURVEY -->|Update View| UI[Editor Interface]
```

The diagram shows how configuration keys facilitate data flow between the API and the UI components.

Sources: [editor/README.md:100-115](editor/README.md#L100-L115), [editor/README.md:135-155](editor/README.md#L135-L155)

## Rich Text Editor (CKEditor) Localization

The editor utilizes CKEditor 4 for complex text fields. Configuration for this component is managed through per-language JavaScript files that define default labels, button groups, and accessibility settings.

### Common UI Configurations

Localization files provide the primary configuration for CKEditor's common dialogs and behaviors:

*  **Language Direction**: Configures `langDir` to `ltr` or `rtl` based on the locale.
*  **Protocol Defaults**: Sets default URL protocols for links and images.
*  **Toolbar Groups**: Defines logical categories for buttons, including `document`, `clipboard`, `editing`, `forms`, `basicstyles`, `paragraph`, `links`, `insert`, `styles`, `colors`, and `tools`.

### Localization Source Citations

| Language | File Path | Key Settings |
| :--- | :--- | :--- |
| English | `assets/packages/ckeditor/lang/en.js` | Base definitions for Editor and EditorPanel labels. |
| Thai | `assets/packages/ckeditor/lang/th.js` | Localized strings for file browsing and URL protocols. |
| Japanese | `assets/packages/ckeditor/lang/ja.js` | Japanese-specific typography labels like "斜体" (Italic). |
| Icelandic | `assets/packages/ckeditor/lang/is.js` | Localized Icelandic measurement units and CSS tooltips. |

Sources: [assets/packages/ckeditor/lang/en.js:1-50](assets/packages/ckeditor/lang/en.js#L1-L50), [assets/packages/ckeditor/lang/th.js:1-50](assets/packages/ckeditor/lang/th.js#L1-L50), [assets/packages/ckeditor/lang/ja.js:1-50](assets/packages/ckeditor/lang/ja.js#L1-L50), [assets/packages/ckeditor/lang/is.js:1-50](assets/packages/ckeditor/lang/is.js#L1-L50)

## Build and Pipeline Configuration

The editor build process is configured using **rsbuild** (as specified in `rsbuild.config.js`). The survey update pipeline follows a buffered configuration to reduce network overhead.

### Update Pipeline Logic

Changes to survey configuration are not sent immediately. They are queued based on the `OperationsBuffer` configuration:

1.  **Validation**: Operations are validated against **Joi** schemas before entering the queue.
2.  **Deduplication**: If an operation with the same ID, type, and entity exists, properties are merged using `lodash.merge`.
3.  **Debouncing**: The `surveyPatch` function is configured with a 1000ms debounce to batch rapid successive mutations.

```mermaid
flowchart TD
    A[Component Update] --> B{Buffer Full?}
    B -- No --> C[addToBuffer]
    C --> D[Joi Validation]
    D --> E[OperationsBuffer Merge]
    E --> F[React Query Hash Update]
    F --> G[Debounced surveyPatch 1s]
    G --> H[PATCH /survey/:id]
```

The flow diagram outlines the logic applied to configuration changes before they reach the server.

Sources: [editor/README.md:20-30](editor/README.md#L20-L30), [editor/README.md:245-265](editor/README.md#L245-L265)

## Summary

Configuration in LimeSurvey Editor is hierarchical. Static environment variables define the high-level operational mode (Demo vs. Production), while the React Query `STATES` object configures internal data routing. Localized UI configuration is offloaded to locale-specific CKEditor definitions, and data integrity is maintained through a debounced, schema-validated update pipeline. Significance lies in the removal of traditional state libraries in favor of a universal query-based configuration store.

Sources: [editor/README.md:1-10](editor/README.md#L1-L10), [editor/README.md:100-110](editor/README.md#L100-L110)
