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
- [assets/packages/ckeditor/lang/es.js](assets/packages/ckeditor/lang/es.js)
- [assets/packages/ckeditor/lang/zh-cn.js](assets/packages/ckeditor/lang/zh-cn.js)
</details>

# Configuration Options

LimeSurvey uses various configuration options to control the behavior of its frontend editor and rich text editing components. These options define how the application interacts with the backend, manages its internal state, and displays localized user interface elements. The configuration architecture is split between environment-level variables and application-level constants stored in the state cache.

Sources: [editor/README.md](editor/README.md), [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)

## Frontend Application Configuration

The frontend editor is a React-based single-page application (SPA). It uses environment variables and build-time configurations to determine its execution environment and routing strategy.

### Routing and Environment
The application uses hash-based routing via `createHashRouter`. This allows the PHP backend to own the main URL while the SPA manages internal navigation.

Sources: [editor/README.md:21-22](editor/README.md#L21-L22)

### Key Environment Variables
The following table summarizes the primary environment variables used by the editor:

| Variable | Type | Description |
| :--- | :--- | :--- |
| `REACT_APP_DEMO_MODE` | Boolean | Toggles demo mode. The app uses JSON fixtures instead of API calls when true. |
| `REACT_APP_RELEASE` | String | Defines the current release version for cache busting. |
| `STORYBOOK_DEV` | Boolean | Short-circuits hooks and services for Storybook development. |

Sources: [editor/README.md:24-27](editor/README.md#L24-L27), [editor/README.md:154](editor/README.md#L154)

```mermaid
graph TD
    ENV[Environment Variables] --> APP{Application Boot}
    APP -->|DEMO_MODE=true| FIXTURES[Load JSON Fixtures]
    APP -->|DEMO_MODE=false| API[Connect to REST v2 API]
    APP -->|STORYBOOK_DEV=true| SBOOK[Isolate Components]
```

The diagram shows how environment variables determine the data source and operational mode during application boot.

## State Management Configuration

LimeSurvey Editor uses TanStack React Query v5 as its universal state store. Configuration options for this store control data persistence and synchronization intervals.

### React Query Settings
The application configures specific timing and persistence parameters to optimize performance and user experience.

| Option | Value | Description |
| :--- | :--- | :--- |
| `staleTime` | `Infinity` | Data remains fresh until manually invalidated. |
| `cacheTime` | 30 Days | The duration the cache remains in memory or local storage. |
| `refetchInterval` | 10 Seconds | Specific services like version info poll the server at this interval. |

Sources: [editor/README.md:144-150](editor/README.md#L144-L150), [editor/README.md:118](editor/README.md#L118)

### Cache Persistence and Busting
Persistence is handled via `localStorage` using a `createSyncStoragePersister`. The system invalidates the cache automatically whenever a new release is detected.

Sources: [editor/README.md:151-154](editor/README.md#L151-L154)

```mermaid
flowchart TD
    CACHE[React Query Cache] --> PERSIST{Persistent?}
    PERSIST -->|meta.persist: true| STORAGE[LocalStorage]
    PERSIST -->|meta.persist: false| MEMORY[Memory Only]
    STORAGE --> BUSTER[Cache Buster Check]
    BUSTER -->|Release Changed| CLEAR[Discard Stale Cache]
```

The diagram illustrates the logic for persisting state to local storage and the automatic cache clearing mechanism.

## Rich Text Editor (CKEditor) Configuration

The editor embeds CKEditor for rich text manipulation. This component is configured through language files that define UI constants and operational parameters for various entities like images, forms, and tables.

### Common Configuration Keys
Language files provide the keys used to configure UI elements and help documentation within the editor.

- **Help Configuration**: `editorHelp` provides instructions when users press ALT 0.
- **Server Communication**: `browseServer` and `uploadSubmit` define the paths and actions for file management.
- **Entity Properties**: Configuration objects define attributes for `image`, `checkbox`, `radio`, and `textField`.

Sources: [assets/packages/ckeditor/lang/en.js:7-10](assets/packages/ckeditor/lang/en.js#L7-L10), [assets/packages/ckeditor/lang/zh-cn.js:7-10](assets/packages/ckeditor/lang/zh-cn.js#L7-L10)

### Localized Option Mapping
Configuration options are mapped across multiple languages to ensure a consistent experience for international users.

| Configuration Key | English Value | Chinese (CN) Value | Japanese Value |
| :--- | :--- | :--- | :--- |
| `application` | Rich Text Editor | 富文本编辑器 | Rich Text Editor |
| `targetNew` | New Window (_blank) | 新窗口 (_blank) | 新しいウインドウ (_blank) |
| `ok` | OK | 确定 | OK |
| `cancel` | Cancel | 取消 | キャンセル |

Sources: [assets/packages/ckeditor/lang/en.js:7-40](assets/packages/ckeditor/lang/en.js#L7-L40), [assets/packages/ckeditor/lang/zh-cn.js:7-40](assets/packages/ckeditor/lang/zh-cn.js#L7-L40), [assets/packages/ckeditor/lang/ja.js:7-40](assets/packages/ckeditor/lang/ja.js#L7-L40)

## Operation Buffer Configuration

Survey changes are managed through an operations buffer before being flushed to the backend. This pipeline uses debouncing to batch requests.

### Flushed Request Logic
The `surveyPatch` function is configured with a 1000 ms debounce. It batches rapid mutations into a single `PATCH` request to the `/survey/:id` endpoint.

Sources: [editor/README.md:200-205](editor/README.md#L200-L205)

### Refetch Guard Logic
The system blocks automatic re-fetches if the buffer contains pending operations. It sets a flag `STATES.SURVEY_REFRESH_REQUIRED` to trigger the fetch once the buffer is empty.

Sources: [editor/README.md:225-230](editor/README.md#L225-L230)

```mermaid
sequenceDiagram
    participant User as User Input
    participant Buffer as Operations Buffer
    participant Timer as Debounce Timer (1s)
    participant API as Backend API
    User->>Buffer: Add Operation
    Buffer->>Timer: Reset Timer
    Note over Timer: Wait 1 second
    Timer->>API: PATCH /survey/:id
    API-->>Buffer: Success Response
    Buffer->>Buffer: Clear Buffer
```

The sequence diagram shows how configuration-defined timing prevents excessive network traffic by batching survey edits.

## Summary

Configuration in the LimeSurvey Editor is hierarchical. Global environment variables define the high-level operating mode, while React Query settings govern state behavior and persistence. Localization files further extend configuration to specific UI elements within the Rich Text Editor. Together, these options allow the application to operate in diverse environments while maintaining data integrity through an operation buffer.

Sources: [editor/README.md](editor/README.md), [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
