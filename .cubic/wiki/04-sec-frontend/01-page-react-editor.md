---
title: "React Editor Integration"
wiki_page_id: "page-react-editor"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/zh-cn.js](assets/packages/ckeditor/lang/zh-cn.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/pt-br.js](assets/packages/ckeditor/lang/pt-br.js)
</details>

# React Editor Integration

The LimeSurvey Editor is a client-side Single-Page Application (SPA) built with React. It powers the survey builder, response viewer, and sharing panel features. The system integrates into the existing LimeSurvey PHP backend via the **ReactEditor** plugin and communicates with the server through a REST v2 API.

Sources: [editor/README.md:14-18](editor/README.md#L14-L18)

## Architecture and Tech Stack

The application runs entirely on the client side without server-side rendering. It uses hash-based routing via `createHashRouter` to prevent conflicts with the PHP backend's URL management.

### Primary Technologies
| Tool | Usage |
| :--- | :--- |
| **TanStack React Query v5** | Acts as the universal state store for both server and UI state. |
| **rsbuild** | Serves as the build tool for the frontend application. |
| **Bootstrap 5 + SCSS** | Provides the primary styling system and UI utilities. |
| **Joi** | Validates survey operations within the update buffer. |

Sources: [editor/README.md:19-58](editor/README.md#L19-L58)

### System Data Flow
The diagram below illustrates how the React SPA interacts with the PHP backend and the API layer.

```mermaid
graph TD
    subgraph PHP_Backend
        RE[ReactEditor Plugin]
    end
    
    subgraph React_SPA
        HR[Hash Router] --> PC[QueryClient Store]
        PC --> UI[UI Components]
        UI --> OB[Operations Buffer]
    end
    
    RE -->|Redirects/Loads| HR
    OB -->|Debounced PATCH| API[REST v2 API]
    API -->|Data Response| PC
```

This diagram shows the integration flow from the PHP plugin to the React state management and API communication.
Sources: [editor/README.md:14-25](editor/README.md#L14-L25), [editor/README.md:154-170](editor/README.md#L154-L170)

## State Management Strategy

This project uses **TanStack React Query v5** as its single source of truth. It manages both server data and local UI state (such as focused elements or errors), eliminating the need for Redux or React Context.

### State Patterns
1.  **Server State:** Data originating from the API (e.g., survey details). Components subscribe to these queries and re-render when the cache updates.
2.  **Client/UI State:** Managed via `useAppState`, which wraps React Query. It stores transient data like `FOCUSED_ENTITY` or `ACTIVE_LANGUAGE` in the cache under the `['appState', key]` query key.

Sources: [editor/README.md:104-124](editor/README.md#L104-L124)

### Key Global States
| State Constant | Description |
| :--- | :--- |
| `STATES.SURVEY` | Holds the full survey data object. |
| `STATES.BUFFER` | Contains the `OperationsBuffer` instance for pending changes. |
| `STATES.ERRORS` | Maps validation and API errors to specific survey entities. |
| `STATES.AUTH` | Stores JWT tokens, userId, and session expiry data. |

Sources: [editor/README.md:133-149](editor/README.md#L133-L149)

## Operations Buffer and Update Pipeline

The application employs an **Operations Buffer** to handle survey edits. Changes are not sent immediately to the server; instead, they are queued, deduplicated, and flushed in batches.

### The Pipeline Process
1.  **Input:** A component calls `addToBuffer(operation)`.
2.  **Validation:** `OperationsBuffer.addOperation` validates the change using Joi schemas.
3.  **Merge:** If an operation for the same entity and ID exists, properties are merged using `lodash.merge`.
4.  **Debounce:** The `surveyPatch` hook uses a 1000ms debounce to batch rapid mutations.
5.  **Synchronization:** The `SurveyService` sends a single `PATCH /survey/:id` request.
6.  **Resolution:** Upon success, the buffer is cleared, and UI callbacks (like refocusing) are triggered.

Sources: [editor/README.md:154-184](editor/README.md#L154-L184), [editor/README.md:195-205](editor/README.md#L195-L205)

### Update Pipeline Flow
The following sequence diagram represents the lifecycle of a user edit.

```mermaid
sequenceDiagram
    participant User as User UI
    participant Buffer as Operations Buffer
    participant Cache as React Query Cache
    participant API as REST API
    
    User->>Buffer: Edit field (addToBuffer)
    Buffer->>Buffer: Joi Validation
    Buffer->>Cache: Update STATES.BUFFER
    Note over Cache: Wait 1000ms (Debounce)
    Cache->>API: PATCH /survey/:id
    API-->>Cache: 200 OK / Results
    Cache->>Buffer: clearBuffer({ready: true})
    Cache->>User: Trigger UI Callbacks
```

This diagram depicts the asynchronous batching of updates from the user interface to the persistent server storage.
Sources: [editor/README.md:154-170](editor/README.md#L154-L170)

## Localization and Rich Text Support

The editor integrates **CKEditor 4** for rich text editing. Localization is handled through a custom `i18next` implementation that integrates with the user's preferred language settings.

### Language Configuration
Language files (e.g., `en.js`, `zh-cn.js`, `ja.js`) define UI labels for the editor interface, covering common tasks like:
*  **Common Actions:** Save, Cancel, Preview, and Resize.
*  **Form Elements:** Text fields, Textareas, Checkboxes, and Radio buttons.
*  **Formatting:** Bold, Italic, Strikethrough, and Sub/Superscript.
*  **Accessibility:** The `a11yfirsthelp` plugin provides accessibility guidance for authors.

Sources: [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js), [assets/packages/ckeditor/lang/zh-cn.js](assets/packages/ckeditor/lang/zh-cn.js), [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)

### Styling Strategy
Styles are implemented using **SCSS** only, with no CSS modules or Tailwind.
*  **Base:** IBM Plex Sans font.
*  **Layout:** Bootstrap 5 utilities.
*  **Themes:** Component-specific files located in `src/themes/`.
*  **Customization:** `variables.scss` extends Bootstrap with custom tokens like `$grape` and `$aubergine`.

Sources: [editor/README.md:214-235](editor/README.md#L214-L235)

## Conclusion

The React Editor integration provides a modern, reactive interface for LimeSurvey while maintaining compatibility with the PHP-based Core environment. By utilizing TanStack React Query for state and an operations buffer for API communication, it ensures high performance and reliable data synchronization.
