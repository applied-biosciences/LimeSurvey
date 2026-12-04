---
title: "Core Plugins"
wiki_page_id: "page-core-plugins"
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
- [assets/packages/ckeditor/lang/zh-cn.js](assets/packages/ckeditor/lang/zh-cn.js)
- [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js)
- [assets/packages/ckeditor/lang/ar.js](assets/packages/ckeditor/lang/ar.js)
</details>

# Core Plugins

Core plugins in LimeSurvey provide essential interface extensions and backend integrations, most notably the ReactEditor plugin which serves as the bridge between the PHP backend and the survey editor single-page application (SPA). These plugins manage complex state, handle bulk survey updates through buffered pipelines, and support comprehensive internationalization for global survey deployment. Sources: [editor/README.md:9-12](editor/README.md#L9-L12)

## ReactEditor Plugin Architecture

The ReactEditor plugin is a core component that embeds a React-based SPA within the LimeSurvey PHP environment. It leverages hash-based routing (`createHashRouter`) to ensure the PHP backend maintains ownership of the primary URL while the frontend operates independently within the `#/...` path. Sources: [editor/README.md:14-17](editor/README.md#L14-L17), [editor/README.md:68-72](editor/README.md#L68-L72)

### Integration Logic
The plugin performs a browser redirection to the built SPA located in the `build/` directory. It interfaces with the REST v2 API to synchronize survey data, user permissions, and site settings. Sources: [editor/README.md:12-15](editor/README.md#L12-L15), [editor/README.md:104-106](editor/README.md#L104-L106)

```mermaid
graph TD
    PHP[LimeSurvey PHP Backend] -->|Loads| REP[ReactEditor Plugin]
    REP -->|Redirects| SPA[React Editor SPA]
    SPA -->|Request Data| API[REST v2 API]
    API -->|JSON Response| SPA
    SPA -->|Operations| BUF[Operations Buffer]
    BUF -->|Flush PATCH| API
```

The diagram shows the interaction between the PHP backend, the ReactEditor plugin, and the update pipeline via the REST API. Sources: [editor/README.md:12-18](editor/README.md#L12-L18), [editor/README.md:238-268](editor/README.md#L238-L268)

## State Management and Data Persistence

The core editor utilizes **TanStack React Query v5** as a universal state store. Unlike traditional architectures using Redux or Context, LimeSurvey's editor stores both server-retrieved data and client-side UI state (e.g., focused elements, pending errors) within the React Query cache. Sources: [editor/README.md:30-34](editor/README.md#L30-L34), [editor/README.md:151-155](editor/README.md#L151-L155)

### Global State Keys (`STATES`)
State is accessed through typed keys defined in the `STATES` object to avoid hard-coded strings. Sources: [editor/README.md:185-188](editor/README.md#L185-L188)

| Key Name | Purpose | Persistence |
| :--- | :--- | :--- |
| `STATES.SURVEY` | Complete survey structure and data | Memory (Refetched) |
| `STATES.BUFFER` | Pending unsaved operations queue | Memory |
| `STATES.AUTH` | JWT tokens, userId, and expiry info | `localStorage` |
| `STATES.ERRORS` | Validation and API error maps | Memory |
| `STATES.ACTIVE_LANGUAGE` | Currently selected editor language | `localStorage` |

Sources: [editor/README.md:175-178](editor/README.md#L175-L178), [editor/README.md:191-205](editor/README.md#L191-L205)

## Survey Update Pipeline (Buffered Operations)

To minimize network traffic and prevent data loss, survey edits are processed through an operations buffer. Changes are not sent immediately; instead, they are accumulated, validated using Joi schemas, and deduplicated before being flushed as a single `PATCH` request. Sources: [editor/README.md:41-43](editor/README.md#L41-L43), [editor/README.md:238-245](editor/README.md#L238-L245)

### Pipeline Execution Flow
1. **Action**: User modifies a survey field.
2. **Buffer Entry**: Component calls `addToBuffer(operation)`.
3. **Validation**: `OperationsBuffer` validates the schema and merges properties with existing pending operations.
4. **Guard**: Incoming refetches are blocked if the buffer is non-empty (`STATES.SURVEY_REFRESH_REQUIRED`).
5. **Flush**: Batched operations are sent to `SurveyService.patchSurvey`.
6. **Callback**: Success triggers `triggerCallbacks` to update the UI (e.g., refocusing a new ID).

Sources: [editor/README.md:238-268](editor/README.md#L238-L268), [editor/README.md:270-274](editor/README.md#L270-L274)

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant BUF as Operations Buffer
    participant RQ as React Query Cache
    participant API as REST API
    UI->>BUF: addToBuffer(Op)
    BUF->>BUF: Joi Validation
    BUF->>RQ: Write Updated Buffer
    Note over RQ: Refetch Guard Active
    BUF->>API: PATCH /survey/:id (Batched)
    API-->>BUF: Response (Results/Errors)
    BUF->>UI: triggerCallbacks()
    BUF->>RQ: clearBuffer()
```

The sequence diagram illustrates the lifecycle of a survey update from the user interface through validation and the final API commit. Sources: [editor/README.md:238-268](editor/README.md#L238-L268)

## Internationalization (i18n) Core

LimeSurvey core plugins support a deep internationalization infrastructure. The editor uses `i18next` with a custom backend that fetches translations based on user preferences stored in `UserService`. Sources: [editor/README.md:123-127](editor/README.md#L123-L127)

### Asset Localization (CKEditor)
The core rich text editor component includes localized strings for over 50 languages. Each language file defines common UI elements, keyboard shortcuts, and accessibility labels. Sources: [assets/packages/ckeditor/lang/en-gb.js:6-10](assets/packages/ckeditor/lang/en-gb.js#L6-L10), [assets/packages/ckeditor/lang/zh-cn.js:6-10](assets/packages/ckeditor/lang/zh-cn.js#L6-L10)

| Feature | Description | File Context |
| :--- | :--- | :--- |
| **Common UI** | Labels for OK, Cancel, URL, and Protocol | `lang/en-gb.js`, `lang/ar.js` |
| **Accessibility** | Help prompts (e.g., ALT 0) and ARIA labels | `lang/bg.js`, `lang/en-gb.js` |
| **Keyboard** | Mapping for Backspace, Enter, and Command keys | `lang/zh-cn.js:35-45]` |

Sources: [assets/packages/ckeditor/lang/en-gb.js:10-40](assets/packages/ckeditor/lang/en-gb.js#L10-L40), [assets/packages/ckeditor/lang/ar.js:10-40](assets/packages/ckeditor/lang/ar.js#L10-L40)

## Plugin Slot System

The editor implements a lightweight "slot" system allowing third-party or enterprise components to be injected into the core UI without modifying the source code. Sources: [editor/README.md:131-133](editor/README.md#L131-L133)

- **`PluginManager`**: A singleton that reads from a `pluginRegistry`.
- **`PluginSlot`**: A React component that renders the registered plugin or a fallback.
- **`PLUGIN_SLOTS`**: Defined insertion points such as `TOP_BAR_RIGHT`, `SHARING_PANEL_EXTRA_MENU`, and `SURVEY_SETTINGS_BLOCK_TOKENS_BOTTOM`.

Sources: [editor/README.md:135-141](editor/README.md#L135-L141)

The core plugin architecture prioritizes a reactive, buffered approach to data management, ensuring that LimeSurvey remains performant and extensible while maintaining a consistent state across its complex survey-building interface. Sources: [editor/README.md:30-34](editor/README.md#L30-L34), [editor/README.md:238-245](editor/README.md#L238-L245)
