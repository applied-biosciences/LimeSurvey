---
title: "Architecture Overview"
wiki_page_id: "page-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [application/core/LSYii_Application.php](application/core/LSYii_Application.php)
- [application/core/LSYii_Controller.php](application/core/LSYii_Controller.php)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
</details>

# Architecture Overview

The LimeSurvey Editor is a hybrid system combining a legacy PHP backend with a modern React-based Single Page Application (SPA). The frontend powers survey building, response viewing, and sharing functionalities, communicating with the backend through a REST v2 API.

Sources: [editor/README.md:9-13](editor/README.md#L9-L13)

## Frontend Architecture

The frontend is a purely client-side React application. It integrates into the LimeSurvey Community Edition (CE) via the **ReactEditor** plugin, which redirects users to the SPA.

Sources: [editor/README.md:15-18](editor/README.md#L15-L18), [editor/README.md:73-75](editor/README.md#L73-L75)

### Core Technologies
The frontend uses several specific libraries to manage state, styling, and validation:

| Library | Role in Architecture |
| :--- | :--- |
| **TanStack React Query v5** | Universal state store for both server data and local UI state. |
| **rsbuild** | Build tool for development and production assets. |
| **Bootstrap 5 + SCSS** | Primary styling system using component-level SCSS. |
| **Joi** | Schema validation for the operations buffer. |

Sources: [editor/README.md:22-35](editor/README.md#L22-L35)

### Component and Service Layers
The application organizes logic into discrete layers. Components never call services directly; they interact with custom hooks that encapsulate business logic and API interactions.

```mermaid
flowchart TD
    UI[UI Components] --> Hooks[Custom Hooks]
    Hooks --> Services[Service Classes]
    Services --> REST[REST v2 API]
    REST --> Backend[PHP Backend]
```

The flow shows the dependency chain from the user interface down to the server-side API.

Sources: [editor/README.md:126-128](editor/README.md#L126-L128), [editor/README.md:130-145](editor/README.md#L130-L145)

## State Management

LimeSurvey Editor uses React Query as its single source of truth. It manages two distinct types of state within a shared cache.

- **Server State**: Data fetched from the API (e.g., survey details).
- **Client/UI State**: Transient local state (e.g., focused elements, authentication details).

Sources: [editor/README.md:104-118](editor/README.md#L104-L118)

### State Key Constants
Global state keys are defined in the `STATES` object to ensure consistency across the application.

| Key | Description |
| :--- | :--- |
| `STATES.SURVEY` | Full survey data object. |
| `STATES.BUFFER` | Instance of `OperationsBuffer` for pending changes. |
| `STATES.FOCUSED_ENTITY` | Tracks the survey element currently being edited. |
| `STATES.AUTH` | Stores JWT token, userId, and expiry. |

Sources: [editor/README.md:143-158](editor/README.md#L143-L158)

## Data Persistence Pipeline

Survey edits follow a buffered update pipeline. Changes are not sent to the server immediately. Instead, they accumulate in an in-memory queue to reduce network traffic and allow for deduplication.

### Survey Update Flow
When a user edits a survey, the application executes the following sequence:

```mermaid
sequenceDiagram
    participant User as User Interface
    participant Buffer as Operations Buffer
    participant Cache as React Query Cache
    participant Service as Survey Service
    participant API as REST API

    User->>Buffer: addOperation()
    Buffer->>Buffer: Validate with Joi
    Buffer->>Cache: Write updated buffer
    Note over Buffer,Cache: Wait for debounce (1000ms)
    Cache->>Service: surveyPatch(readyOperations)
    Service->>API: PATCH /survey/:id
    API-->>Service: Response (errors or success)
    Service-->>Buffer: clearBuffer()
```

This diagram represents the asynchronous synchronization of local edits to the remote database.

Sources: [editor/README.md:281-305](editor/README.md#L281-L305)

### Refetch Guard
To prevent data loss, the application implements a refetch guard. If the `OperationsBuffer` contains unsaved changes, the `useSurvey` hook cancels incoming background refetches. This prevents stale server data from overwriting local modifications.

Sources: [editor/README.md:307-311](editor/README.md#L307-L311)

## Global Context and Routing

The application uses hash-based routing (`createHashRouter`) because the PHP backend owns the primary URL. The frontend lives entirely within the URL fragments following the `#` symbol.

Sources: [editor/README.md:15-18](editor/README.md#L15-L18)

### Bootstrap Provider Nesting
The `App.js` root component nests several providers to initialize global services:
1. **AppErrorBoundary**: Catches top-level runtime errors.
2. **ThemeProvider**: Manages Bootstrap themes and breakpoints.
3. **PersistQueryClientProvider**: Handles state persistence via `localStorage`.
4. **I18Provider**: Initializes `i18next` for translations.
5. **RouterProvider**: Configures hash-based navigation.

Sources: [editor/README.md:94-100](editor/README.md#L94-L100)

## External Tool Integration

The architecture integrates external editors and plugins through established language modules and registry systems.

- **CKEditor Integration**: The project includes comprehensive language support for CKEditor, facilitating rich text editing in various locales.
- **Plugin Slot System**: A lightweight system allows for injecting third-party components into specific UI points like the `TOP_BAR_RIGHT` or `SHARING_PANEL_EXTRA_MENU` without modifying the core source code.

Sources: [assets/packages/ckeditor/lang/en.js:1-5](assets/packages/ckeditor/lang/en.js#L1-L5), [editor/README.md:84-91](editor/README.md#L84-L91)

## Summary

The LimeSurvey architecture emphasizes a decoupled React frontend that treats the backend as a data provider. By centralizing all state in React Query and utilizing an operations buffer, the system maintains high performance and data integrity during complex survey editing sessions.
