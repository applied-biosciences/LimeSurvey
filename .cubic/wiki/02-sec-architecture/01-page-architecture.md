---
title: "Architecture Overview"
wiki_page_id: "page-architecture"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/core/LSYii\_Application.php](application/core/LSYii_Application.php)
- [application/core/LSYii\_Controller.php](application/core/LSYii_Controller.php)
- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
</details>

# Architecture Overview

The LimeSurvey architecture consists of a PHP-based backend using the Yii framework and a modern React-based single-page application (SPA) for the survey editor. The editor is embedded within the PHP environment and communicates with a REST v2 API to manage survey structures, responses, and user permissions.

Sources: [editor/README.md:9-12](editor/README.md#L9-L12), [application/core/LSYii_Application.php](application/core/LSYii_Application.php), [application/core/LSYii_Controller.php](application/core/LSYii_Controller.php)

## Frontend Architecture

The LimeSurvey Editor is built as a client-side React application that handles complex UI states and real-time survey editing. It utilizes a hash-based routing system where the PHP backend owns the primary URL, and the frontend manages navigation within the `#/...` path.

Sources: [editor/README.md:14-17](editor/README.md#L14-L17)

### Core Technologies

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Framework** | React | Powers the SPA for survey building and response viewing. |
| **State Store** | TanStack React Query v5 | Acts as the universal store for both server data and local UI state. |
| **Build Tool** | rsbuild | Handles compilation and asset management. |
| **Styling** | Bootstrap 5 + SCSS | Primary styling system using utilities and component-level files. |
| **Rich Text** | CKEditor 4 | Integrated for formatted text entry with accessibility enhancements. |

Sources: [editor/README.md:23-34](editor/README.md#L23-L34), [assets/packages/ckeditor/lang/en.js:10-12](assets/packages/ckeditor/lang/en.js#L10-L12)

### System Interaction Flow
The following diagram illustrates how the React SPA integrates with the LimeSurvey backend and API.

```mermaid
graph TD
    User[User Browser] --> PHP[PHP Backend / Yii]
    PHP --> Plugin[ReactEditor Plugin]
    Plugin --> SPA[React SPA Editor]
    SPA --> Router[Hash Router]
    SPA --> State[React Query Cache]
    SPA --> API_Call[REST v2 API]
    API_Call --> PHP
```

Sources: [editor/README.md:14-55](editor/README.md#L14-L55)

## State Management Strategy

Unlike traditional React applications that use Redux or Context, LimeSurvey uses **TanStack React Query v5** as a universal state store. The system categorizes state into two patterns:

1.  **Server State:** Data originating from the API (e.g., survey details, question lists). This is cached and re-fetched based on window focus or intervals.
2.  **Client / UI State:** Transient state that exists only in the browser (e.g., focused elements, pending edits). This is managed via a custom `useAppState` hook that interacts directly with the React Query cache.

Sources: [editor/README.md:118-140](editor/README.md#L118-L140)

### Global State Keys (`STATES`)
The application references a centralized `STATES` object to maintain consistency across the cache.

| Key | Purpose |
| :--- | :--- |
| `STATES.SURVEY` | Holds the full survey data object. |
| `STATES.BUFFER` | Stores pending unsaved operations in an `OperationsBuffer` instance. |
| `STATES.AUTH` | Manages JWT tokens, user IDs, and expiration. |
| `STATES.ERRORS` | Maps per-entity validation and API errors. |

Sources: [editor/README.md:162-178](editor/README.md#L162-L178)

## Survey Update Pipeline

Survey edits follow a "buffer and flush" pattern. Changes are not sent immediately to the server; instead, they flow through an in-memory queue called the **Operations Buffer**.

Sources: [editor/README.md:275-278](editor/README.md#L275-L278)

### Buffer Mechanism
1.  **Validation:** Every operation is validated against a **Joi** schema before being queued.
2.  **Deduplication:** If an operation with the same ID, type, and entity exists, properties are merged using `lodash.merge`.
3.  **Batching:** Rapid mutations are batched into a single `PATCH /survey/:id` request using a debounced pipeline.

```mermaid
sequenceDiagram
    participant UI as Component UI
    participant Buffer as OperationsBuffer
    participant Cache as React Query Cache
    participant API as REST v2 API

    UI->>Buffer: addToBuffer(operation)
    Buffer->>Buffer: Validate (Joi)
    Buffer->>Buffer: Merge/Deduplicate
    Buffer->>Cache: Write to STATES.BUFFER
    Note over Cache: Trigger debounce (1000ms)
    Cache->>API: PATCH /survey/:id (Batched Ops)
    API-->>Cache: Status/Errors
    Cache->>Buffer: clearBuffer({ready: true})
```

Sources: [editor/README.md:280-310](editor/README.md#L280-L310)

## Content Authoring and Accessibility

LimeSurvey integrates **CKEditor 4** to provide rich text editing capabilities. A key component of this integration is the **A11yFirst** project, which modifies the editor to prioritize accessible content creation.

Sources: [assets/packages/ckeditor/lang/en.js:10](assets/packages/ckeditor/lang/en.js#L10), [assets/packages/ckeditor/lang/th.js:462-475](assets/packages/ckeditor/lang/th.js#L462-L475)

### A11yFirst Features
The system proactively guides authors to create accessible content through:
*  **Structured Headings:** Restricting heading levels based on cursor position to ensure proper nesting.
*  **Image Descriptions:** Prompting for alternative text and long descriptions for complex images.
*  **Semantic Lists:** Using specific list properties to convey hierarchical structures to screen readers.

Sources: [assets/packages/ckeditor/lang/en.js:462-520](assets/packages/ckeditor/lang/en.js#L462-L520), [assets/packages/ckeditor/lang/th.js:462-520](assets/packages/ckeditor/lang/th.js#L462-L520)

## Summary

The architecture of LimeSurvey balances a stable PHP backend with a high-performance React frontend. By leveraging React Query as a universal state manager and implementing an operations buffer, the system ensures efficient data synchronization and a responsive user experience. The integration of accessibility-focused tools like A11yFirst within CKEditor ensures that the resulting surveys are usable by all participants.

Sources: [editor/README.md:9-34](editor/README.md#L9-L34), [assets/packages/ckeditor/lang/en.js:462-475](assets/packages/ckeditor/lang/en.js#L462-L475)
