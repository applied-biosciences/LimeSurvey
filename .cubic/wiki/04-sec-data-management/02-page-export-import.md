---
title: "Data Export & Import"
wiki_page_id: "page-export-import"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/bg.js](assets/packages/ckeditor/lang/bg.js)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
</details>

# Data Export & Import

The Data Export and Import system within the LimeSurvey Editor facilitates the transfer of survey structures, responses, and media between the client-side single-page application (SPA) and the REST v2 API. The system manages structural survey updates through an operations buffer and retrieves response data using dedicated service classes.

## Data Exchange Services
The frontend architecture relies on several specialized services to handle data retrieval and submission.

### Response and Archive Management
You use the `ResponseService` to fetch paginated and filtered responses from the server. This service also supports `patchResponses` to push updates back to the database. For historical data, the `SurveyArchiveService` manages the retrieval and filtering of archived response sets.

### Media and Document Handling
The `FileService` handles survey image uploads, serving as the primary import mechanism for media assets. On the export side, the editor integrates `exportpdf` capabilities within the rich text environment, providing a toolbar interface for generating PDF documents from editor content.

Sources: [editor/README.md:151-161](editor/README.md#L151-L161), [assets/packages/ckeditor/lang/en.js:133](assets/packages/ckeditor/lang/en.js#L133), [assets/packages/ckeditor/lang/th.js:140](assets/packages/ckeditor/lang/th.js#L140)

| Service | Primary Role | Key Methods |
| :--- | :--- | :--- |
| `SurveyService` | Structural Updates | `getSurveyDetail`, `patchSurvey` |
| `ResponseService` | Response Data | `patchResponses`, Paginated fetch |
| `FileService` | Media Import | Survey image upload |
| `SurveyArchiveService` | Historical Data | Archived response set fetch/filter |

Sources: [editor/README.md:148-161](editor/README.md#L148-L161)

## Survey Update Pipeline (Structural Import)
Survey structural changes do not reach the server immediately. You modify fields in the UI, and the system routes these changes through an in-memory operations buffer.

### Operations Buffer Logic
The `OperationsBuffer` class accumulates, deduplicates, and validates changes before flushing them as a single `PATCH` request.
1. **Validation**: Every operation is validated against a `Joi` schema before entering the queue.
2. **Merging**: If an operation for the same entity and ID already exists, the system merges the properties using `lodash.merge`.
3. **Flushing**: The `surveyPatch` function, which is debounced by 1000ms, sends the "ready" operations to the `/survey/:id` endpoint.

### Refetch Guard
To prevent data loss, the system blocks automatic re-fetches (such as those triggered by window focus) if the buffer contains unsaved changes. The system sets a `STATES.SURVEY_REFRESH_REQUIRED` flag and executes the deferred fetch only after you successfully flush the buffer.

Sources: [editor/README.md:280-315](editor/README.md#L280-L315)

### Data Flow Diagram: Update Pipeline
The following diagram illustrates how structural data moves from user input to the server.

```mermaid
flowchart TD
    A[User Edits Field] --> B[addToBuffer]
    B --> C{OperationsBuffer}
    C -->|Validate Joi| D[Merge or Append Op]
    D --> E[Update React Query Cache]
    E --> F[surveyPatch Debounce 1s]
    F --> G[SurveyService.patchSurvey]
    G --> H[PATCH /survey/:id]
    H --> I[Clear Ready Buffer]
    I --> J{Refresh Required?}
    J -->|Yes| K[Fetch Survey Detail]
```

The pipeline ensures that rapid UI changes are batched into efficient network requests. Sources: [editor/README.md:284-306](editor/README.md#L284-L306)

## Import/Export UI Components
The user interface provides specific panels for managing the movement of data.

### Sharing and Publication
The Sharing Panel UI manages participant and publication data. It interfaces with the backend to synchronize participant lists and survey status. The `PublishSettings` component specifically handles the workflow for activating a survey, which transitions the data structure into a collection-ready state.

Sources: [editor/README.md:120-128](editor/README.md#L120-L128)

### Statistics and Summary Export
The `StatisticsService` provides methods for fetching full survey statistics and at-a-glance summaries. This data is typically exported to the UI for visualization or further processing in the sharing and responses pages.

Sources: [editor/README.md:152-153](editor/README.md#L152-L153)

## Technical Implementation Details
The system uses `TanStack React Query v5` as the universal state store for both server-provided data and transient UI states.

### State Persistence
Data that must survive browser reloads, such as authentication tokens or specific user settings, is marked with `meta.persist: true` and written to `localStorage`. The system discards stale cache data upon every new release to prevent schema mismatches during data import from the cache.

Sources: [editor/README.md:200-225](editor/README.md#L200-L225)

### Buffering Sequence
The sequence below shows the interaction between the UI, the Buffer, and the API.

```mermaid
sequenceDiagram
    participant UI as UI Component
    participant B as OperationsBuffer
    participant S as SurveyService
    participant API as REST API

    UI->>B: addToBuffer(operation)
    Note over B: Validate with Joi
    B-->>UI: Update BufferHash (Re-render)
    Note over S: Debounce 1000ms
    B->>S: getOperations(ready)
    S->>API: PATCH /survey/:id (operations)
    API-->>S: 200 OK / Results
    S->>B: clearBuffer(ready)
```

Sources: [editor/README.md:280-305](editor/README.md#L280-L305)

This architecture ensures high performance and data integrity by minimizing network overhead and protecting local modifications from being overwritten by server state.
