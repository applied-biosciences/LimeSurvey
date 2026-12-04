---
title: "Responses & Data Entry"
wiki_page_id: "page-responses"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Response.php](application/models/Response.php)
- [application/controllers/ResponsesController.php](application/controllers/ResponsesController.php)
- [application/models/services/SurveyResponseService.php](application/models/services/SurveyResponseService.php)
- [editor/README.md](editor/README.md)
- [README.md](README.md)
</details>

# Responses & Data Entry

The Responses & Data Entry system manages the collection, storage, and modification of survey participant data. It integrates a React-based single-page application (SPA) for administrative viewing with a PHP backend that handles database interactions, validation, and complex business logic.

Sources: [README.md:27](README.md#L27), [editor/README.md:12-14](editor/README.md#L12-L14)

## System Architecture

The architecture follows a decoupled pattern where a React frontend communicates with a REST v2 API. The PHP backend serves as the authority for data persistence and permission enforcement.

### Backend Components
*  **ResponsesController**: Routes requests for response browsing, individual data entry, and bulk operations.
*  **SurveyResponseService**: Encapsulates business logic for response processing, including pagination and filtering logic.
*  **Response Model**: Represents the database structure for a single survey response entry.

### Frontend Components
*  **ResponseService**: An ES6 class responsible for HTTP calls via `axios` for fetching and patching response data.
*  **useResponses Hook**: A custom React hook that provides paginated and filtered response data to UI components.

```mermaid
graph TD
    UI[React Response Viewer] --> Hook[useResponses Hook]
    Hook --> Service[ResponseService JS]
    Service --> API[REST v2 API]
    API --> Controller[ResponsesController PHP]
    Controller --> S_Service[SurveyResponseService PHP]
    S_Service --> Model[Response Model PHP]
    Model --> DB[(Database)]
```

This diagram shows the flow of a data request from the React UI through the service layers to the database.
Sources: [editor/README.md:100-105](editor/README.md#L100-L105), [application/controllers/ResponsesController.php](application/controllers/ResponsesController.php), [application/models/services/SurveyResponseService.php](application/models/services/SurveyResponseService.php)

## Data Entry & Update Pipeline

Data entry and modifications are processed through an asynchronous update pipeline. This system prevents direct database writes on every user interaction, instead utilizing an operations buffer to batch and validate changes.

### Operations Buffer
The system uses an in-memory queue (`OperationsBuffer`) to accumulate changes. This allows the application to deduplicate rapid successive edits to the same response field.

1.  **Validation**: Every operation is validated against a `Joi` schema before entering the queue.
2.  **Merging**: If an operation for the same entity and ID exists, the system merges the properties using `lodash.merge`.
3.  **Flushing**: The system batches mutations into a single `PATCH /survey/:id` or response-specific request after a 1000ms debounce period.

### Save States and Guards
To maintain data integrity, the system implements a refetch guard. If the operations buffer contains unsaved changes, the application blocks incoming server refetches to prevent stale data from overwriting local unsaved edits.

Sources: [editor/README.md:214-239](editor/README.md#L214-L239), [editor/README.md:241-244](editor/README.md#L241-L244)

## Response Management Features

The system provides comprehensive tools for handling large datasets collected via surveys.

| Feature | Description | Implementation |
| :--- | :--- | :--- |
| **Pagination** | Handles datasets by fetching data in chunks. | Managed by `SurveyResponseService` and `useResponses`. |
| **Filtering** | Allows administrators to isolate specific responses based on criteria. | Service-level filtering via API parameters. |
| **Archiving** | Manages historical response sets without deleting them. | Handled by `SurveyArchiveService`. |
| **Permissions** | Controls access to read or update response data. | Derived from `PermissionsProvider`. |

Sources: [editor/README.md:100-111](editor/README.md#L100-L111), [editor/README.md:73-77](editor/README.md#L73-L77)

## State Management

The React application uses **TanStack React Query v5** as the universal state store. Both server-side response data and client-side UI states (such as focused rows or filter configurations) live within the React Query cache.

### Key State Keys
*  `STATES.SURVEY`: Stores the full survey structure related to the responses.
*  `STATES.BUFFER`: Stores the `OperationsBuffer` instance with pending response edits.
*  `STATES.SAVE_STATE`: Tracks the status of ongoing data entry saves (e.g., "in-progress", "success", "error").

```mermaid
sequenceDiagram
    participant User as User Interface
    participant Cache as React Query Cache
    participant API as REST API
    participant DB as Database

    User->>Cache: Add edit to STATES.BUFFER
    Note over Cache: Debounce 1000ms
    Cache->>API: PATCH /responses (batched)
    API->>DB: UPDATE response tables
    DB-->>API: Success
    API-->>Cache: New response state
    Cache-->>User: Update UI View
```

This sequence diagram illustrates the batching and caching process during a response update.
Sources: [editor/README.md:133-145](editor/README.md#L133-L145), [editor/README.md:162-178](editor/README.md#L162-L178)

## Conclusion

The Responses & Data Entry system ensures high-performance handling of survey data by utilizing an asynchronous update pipeline and a centralized state management architecture. By decoupling UI interactions from database transactions through the Operations Buffer, the system provides a responsive experience for administrators while maintaining strict data integrity and permission controls on the PHP backend.

Sources: [editor/README.md:12-14](editor/README.md#L12-L14), [editor/README.md:214-220](editor/README.md#L214-L220)
