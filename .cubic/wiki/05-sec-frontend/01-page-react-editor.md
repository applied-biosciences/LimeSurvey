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

The LimeSurvey Editor is a single-page application (SPA) integrated into the LimeSurvey PHP backend. It facilitates survey building, response viewing, and management through a modern React-based interface. The editor communicates with the backend via a REST v2 API and utilizes a hash-based routing system where the PHP backend owns the primary URL and the frontend operates within the `#/` path.

Sources: [editor/README.md:10-18](editor/README.md#L10-L18)

## Frontend Architecture

The frontend uses a specialized tech stack to manage complex survey structures and state. Key architectural choices prioritize unified state management and efficient update pipelines.

### Core Technology Stack

| Library | Role in Integration |
| :--- | :--- |
| **React Query v5** | Acts as the universal state store for both server data and UI state. |
| **rsbuild** | Serves as the build tool (replaces Create React App/Vite). |
| **Bootstrap 5 + SCSS** | Provides the primary styling system and UI utilities. |
| **Joi** | Validates every operation before it enters the operations buffer. |

Sources: [editor/README.md:28-44](editor/README.md#L28-L44)

### State Management Strategy
The application employs TanStack React Query as its single source of truth. It manages two types of data:
1.  **Server State**: Data originating from the API (e.g., survey details).
2.  **Client/UI State**: Transient browser state (e.g., focused elements, errors) managed via a custom `useAppState` hook.

Sources: [editor/README.md:148-166](editor/README.md#L148-L166)

## Survey Update Pipeline

Survey modifications do not trigger immediate API requests. Instead, they flow through an in-memory queue called the **Operations Buffer**. This system ensures high performance and prevents data corruption during rapid edits.

### Buffer Flow Logic
The following diagram illustrates how a user edit traverses the system to reach the server:

```mermaid
flowchart TD
    A[User Edits Field] --> B[addToBuffer Method]
    B --> C[OperationsBuffer Class]
    C --> D{Validate with Joi}
    D -- Valid --> E[Merge or Append Operation]
    E --> F[Update React Query Cache]
    F --> G[surveyPatch Debounce 1000ms]
    G --> H[SurveyService.patchSurvey]
    H --> I[PATCH /survey/:id]
    I --> J[Clear Buffer & Trigger Callbacks]
```

This pipeline deduplicates changes. If a user modifies the same entity multiple times before a flush, the buffer merges the properties.

Sources: [editor/README.md:280-310](editor/README.md#L280-L310)

### Refetch Guard
To prevent local changes from being overwritten by stale server data, the integration implements a refetch guard. If the operations buffer contains pending items, any incoming background refetches are cancelled. A deferred refetch is triggered only after the buffer is successfully flushed.

Sources: [editor/README.md:313-318](editor/README.md#L313-L318)

## Rich Text Editor (CKEditor) Integration

The React Editor integrates CKEditor 4 to handle formatting for question text, descriptions, and other content fields. This integration is heavily localized to support LimeSurvey's global user base.

### Localization and Language Support
The integration utilizes language manifests to configure the CKEditor UI. These files define toolbar labels, dialog options, and accessibility help in multiple languages.

| File | Language | Usage |
| :--- | :--- | :--- |
| `en.js` | English | Default UI strings and accessibility (A11yFirst) help. |
| `zh-cn.js` | Chinese (Simplified) | Localized labels for "Rich Text Editor" (富文本编辑器). |
| `ja.js` | Japanese | Localized labels for "Rich Text Editor" (リッチテキストエディタ). |
| `pt-br.js` | Portuguese (Brazil) | Localized labels for "Rich Text Editor" (Editor de Rich Text). |

Sources: [assets/packages/ckeditor/lang/en.js:5-10](assets/packages/ckeditor/lang/en.js#L5-L10), [assets/packages/ckeditor/lang/zh-cn.js:5-10](assets/packages/ckeditor/lang/zh-cn.js#L5-L10), [assets/packages/ckeditor/lang/ja.js:5-10](assets/packages/ckeditor/lang/ja.js#L5-L10), [assets/packages/ckeditor/lang/pt-br.js:5-10](assets/packages/ckeditor/lang/pt-br.js#L5-L10)

### Integrated Editor Capabilities
CKEditor within the SPA provides specific modules for survey creation:
*  **A11yFirst**: A modification to CKEditor that ensures accessible content creation by prompting authors for image descriptions and proper heading nesting.
*  **Media Support**: Handlers for HTML5 video insertion and image uploads.
*  **Source Editing**: A CodeMirror plugin allows developers to edit the raw HTML source of question content directly.

Sources: [assets/packages/ckeditor/lang/en.js:335-350](assets/packages/ckeditor/lang/en.js#L335-L350), [assets/packages/ckeditor/lang/en.js:590-605](assets/packages/ckeditor/lang/en.js#L590-L605)

## Build and PHP Integration

The React SPA is served by a specific PHP plugin within LimeSurvey.

```mermaid
sequenceDiagram
    participant PHP as LimeSurvey PHP Backend
    participant Plugin as ReactEditor Plugin
    participant SPA as React SPA (index.html)
    participant API as REST v2 API

    PHP->>Plugin: Load Editor Request
    Plugin->>SPA: Redirect/Serve Build Output
    SPA->>API: GET /survey-detail/:id
    API-->>SPA: Survey JSON
    Note over SPA: User performs edits
    SPA->>API: PATCH /survey/:id
```

### Production Deployment
In production, the PHP backend serves the built assets from the `build/` directory. Developers must run `npm run build` to propagate changes from the `src/` directory to the LimeSurvey environment. The `postbuild.js` script handles asset copying and translation manifest generation.

Sources: [editor/README.md:58-70](editor/README.md#L58-L70)

## Conclusion
The React Editor Integration transforms the survey creation experience by combining a reactive React frontend with a robust operations buffer and localized rich text editing. The architecture relies on React Query to maintain synchronization between the client and server while ensuring that background data updates do not conflict with active user modifications.
