---
title: "Quotas Management"
wiki_page_id: "page-quotas"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/admin/QuotasController.php](application/controllers/admin/QuotasController.php)
- [application/models/Quota.php](application/models/Quota.php)
- [application/models/services/Quotas.php](application/models/services/Quotas.php)
- [editor/README.md](editor/README.md)
- [README.md](README.md)
</details>

# Quotas Management

Quotas Management controls response limits and conditional survey logic within the LimeSurvey platform. This system ensures surveys gather data according to specific demographic or logic-based requirements. The feature integrates with the frontend Condition Designer to manage complex branching and limit participant numbers based on defined criteria.

Sources: [README.md:15-25](README.md#L15-L25), [editor/README.md:12-18](editor/README.md#L12-L18)

## ## System Architecture

The Quotas Management system utilizes a split architecture between a PHP backend and a React-based single-page application (SPA). The frontend powers the Condition Designer and survey structure editor, while the backend handles data persistence and quota enforcement.

### ### Frontend Logic and State
The SPA manages survey structure through a universal state store. It uses TanStack React Query v5 to store both server data and transient UI state. The application avoids Redux or React Context, opting for a reactive cache.

- **State Store**: React Query cache serves as the single source of truth.
- **Routing**: Employs hash-based routing (`createHashRouter`) to live within the PHP-owned URL structure.
- **Communication**: Interacts with the backend via a REST v2 API using the `RestClient` wrapper.

Sources: [editor/README.md:12-25](editor/README.md#L12-L25), [editor/README.md:144-155](editor/README.md#L144-L155)

### ### The Survey Update Pipeline
Survey edits, including quota-related logic, do not reach the server immediately. They pass through an operations buffer that accumulates and deduplicates changes.

```mermaid
flowchart TD
    A[User Edits Logic] --> B[component calls addToBuffer]
    B --> C[OperationsBuffer validates with Joi]
    C --> D[Merge existing operations]
    D --> E[Write to React Query Cache]
    E --> F[lodash.debounce 1000ms]
    F --> G[SurveyService.patchSurvey]
    G --> H[PATCH /survey/:id]
```

The diagram shows the asynchronous flow of logic updates from the user interface to the backend database.

Sources: [editor/README.md:280-310](editor/README.md#L280-L310)

## ## Core Components

### ### Condition Designer
The Condition Designer encapsulates the business logic for adding, removing, and updating survey conditions. Quotas often rely on these conditions to trigger response limits for specific participant paths.

- **Payload Assembly**: Assembles API payloads for scenario changes.
- **Syncing**: Synchronizes parent questions with scenario updates.
- **Persistence**: Writes buffer operations for create, update, and delete actions.

Sources: [editor/README.md:245-255](editor/README.md#L245-L255)

### ### Operations Buffer
The `OperationsBuffer` class manages the queue of pending unsaved changes. It prevents concurrent patch requests and ensures data integrity during rapid editing sessions.

| Member | Description |
| :--- | :--- |
| `operations[]` | Array containing pending logic or quota operation objects. |
| `bufferHash` | A random string that changes to trigger UI re-renders. |
| `addOperation` | Main entry point that validates and merges updates. |
| `getOperations` | Filters operations based on their "ready" status. |

Sources: [editor/README.md:315-325](editor/README.md#L315-L325)

## ## State Management Keys
The system uses specific string constants on the `STATES` object to manage the lifecycle of survey logic and quotas.

| Key | Purpose |
| :--- | :--- |
| `STATES.SURVEY` | Contains the full survey data object. |
| `STATES.BUFFER` | Stores the active `OperationsBuffer` instance. |
| `STATES.ERRORS` | Maps per-entity validation and API errors. |
| `STATES.SAVE_STATE` | Indicates if a save operation is currently in progress. |

Sources: [editor/README.md:175-195](editor/README.md#L175-L195)

## ## Data Flow and Refetching
To prevent overwriting local changes with stale server data, the system employs a refetch guard. While the operations buffer contains data, the system cancels incoming background fetches.

```mermaid
sequenceDiagram
    participant UI as User Interface
    participant Buf as Operations Buffer
    participant RQ as React Query Cache
    participant API as REST API

    UI->>Buf: Add Logic Change
    Buf->>RQ: Update STATES.BUFFER
    Note right of Buf: Refetch Guard Active
    RQ-xAPI: Cancel refetch (Buffer not empty)
    Buf->>API: PATCH /survey/:id
    API-->>Buf: Response 200 OK
    Buf->>RQ: clearBuffer()
    Note right of Buf: Refetch Guard Released
    RQ->>API: GET /survey-detail
```

The diagram illustrates how the refetch guard protects local unsaved logic changes from being overwritten.

Sources: [editor/README.md:305-312](editor/README.md#L305-L312)

## ## Integration and Security
The system enforces permissions via a `PermissionsProvider`. This derives specific rights, such as `hasSurveyUpdatePermission`, before allowing modifications to quotas or branching logic. All API calls include centralized authentication headers managed by the `RestClient` service.

Sources: [editor/README.md:95-105](editor/README.md#L95-L105), [editor/README.md:120-125](editor/README.md#L120-L125)

Quotas Management relies on a robust frontend buffer pipeline to ensure complex survey logic remains consistent across distributed sessions. By batching updates and guarding against stale state, LimeSurvey maintains high data integrity for response limit enforcement.
