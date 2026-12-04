---
title: "Responses, Data Entry & Statistics"
wiki_page_id: "page-responses"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Response.php](application/models/Response.php)
- [application/controllers/admin/ResponsesController.php](application/controllers/admin/ResponsesController.php)
- [editor/src/pages/Responses/Responses.js](editor/src/pages/Responses/Responses.js)
- [application/models/services/SurveyStatistics/StatisticsService.php](application/models/services/SurveyStatistics/StatisticsService.php)
- [editor/README.md](editor/README.md)
</details>

# Responses, Data Entry & Statistics

The Responses, Data Entry & Statistics module manages the lifecycle of survey data, from initial submission to administrative modification and final aggregate analysis. It provides a dual interface consisting of a React-based single-page application (SPA) for modern data viewing and a PHP-based backend for robust data modeling and statistical computation.

This system ensures that participant answers are stored securely, allows administrators to perform manual data entry or corrections, and generates detailed statistical reports based on collected metrics. It integrates directly with the Survey structure to map raw database fields back to human-readable question text.

Sources: [editor/README.md](editor/README.md), [application/models/Response.php](application/models/Response.php)

## Response Management Architecture

The architecture handles responses through a React frontend and a Yii-based PHP backend. The frontend utilizes TanStack Query for state management, while the backend employs ActiveRecord models for database interactions.

### Data Flow for Response Retrieval

When an administrator views responses, the system initiates a request from the React `Responses` component to the `ResponseService`.

```mermaid
sequenceDiagram
    participant UI as Responses.js (React)
    participant Service as ResponseService.js
    participant Controller as ResponsesController.php
    participant Model as Response.php
    participant DB as Survey Response Table

    UI->>Service: fetchResponses(surveyId, pagination, filters)
    Service->>Controller: GET /admin/responses?surveyId=X
    Controller->>Model: getResponsesWithFilters()
    Model->>DB: SELECT * FROM lime_survey_X
    DB-->>Model: Raw Data
    Model-->>Controller: Response Objects
    Controller-->>Service: JSON Payload
    Service-->>UI: Updated State (React Query)
```

The React frontend handles pagination, filtering, and sorting through custom hooks. Global state, including pending edits in the buffer, is maintained in the React Query cache.

Sources: [editor/src/pages/Responses/Responses.js](editor/src/pages/Responses/Responses.js), [editor/README.md](editor/README.md), [application/controllers/admin/ResponsesController.php](application/controllers/admin/ResponsesController.php)

## Data Entry & Modification

Administrators can modify responses or enter data manually. Edits made in the modern editor flow through an operations buffer to ensure efficiency and data integrity.

### Operations Buffer Pipeline

The editor does not send changes to the server immediately. It queues them in an `OperationsBuffer` to batch updates.

1.  **User Edit**: An administrator changes a field in the response grid.
2.  **Add to Buffer**: The `addToBuffer` helper validates the change using Joi schemas.
3.  **Deduplication**: If the same field is edited multiple times, the buffer merges the changes.
4.  **Batch PATCH**: The system flushes the buffer as a single `PATCH` request to the backend.

Sources: [editor/README.md:280-310](editor/README.md#L280-L310)

### Response Model (PHP)

The `Response` model represents a single submission. It dynamically targets the specific response table generated for each survey (e.g., `lime_survey_12345`).

| Feature | Implementation | Description |
| :--- | :--- | :--- |
| Table Mapping | `tableName()` | Returns the survey-specific table name based on survey ID. |
| Validation | `rules()` | Ensures data types match question requirements. |
| Access Control | `permissions()` | Checks if the user has `responsesRead` or `responsesUpdate` rights. |

Sources: [application/models/Response.php](application/models/Response.php), [editor/README.md:162-170](editor/README.md#L162-L170)

## Statistics & Analysis

The `StatisticsService` calculates aggregate data for survey analysis. It supports both "at-a-glance" summaries and full detailed statistics.

### Statistics Retrieval Flow

The system filters response data before calculating statistics to support sub-group analysis.

```mermaid
graph TD
    A[Request Statistics] --> B{Filters Applied?}
    B -- Yes --> C[Apply SQL WHERE clauses]
    B -- No --> D[Process All Responses]
    C --> E[Calculate Frequencies]
    D --> E
    E --> F[Calculate Percentages]
    F --> G[Generate Chart Data/JSON]
```

Key Responsibilities of `StatisticsService`:
- **Filtering**: Filters responses by date, completion status, or specific answer values.
- **Aggregation**: Totals responses for each question option.
- **Optimization**: Uses direct SQL queries for performance on large datasets instead of iterating over individual response models.

Sources: [application/models/services/SurveyStatistics/StatisticsService.php](application/models/services/SurveyStatistics/StatisticsService.php), [editor/README.md:144-145](editor/README.md#L144-L145)

## API Endpoints Summary

The system communicates primarily through REST v2 API endpoints handled by the `ResponsesController`.

| Method | Endpoint | Description | Parameters |
| :--- | :--- | :--- | :--- |
| GET | `/responses/:sid` | Fetches paginated response list. | `page`, `pageSize`, `filters`, `sort` |
| PATCH | `/responses/:sid` | Updates multiple responses from the buffer. | `operations` (Array) |
| GET | `/statistics/:sid` | Returns full survey statistics. | `filters` |
| GET | `/statistics-glance/:sid` | Returns summary statistics. | N/A |

Sources: [application/controllers/admin/ResponsesController.php](application/controllers/admin/ResponsesController.php), [editor/README.md:141-145](editor/README.md#L141-L145)

## Conclusion

The Responses, Data Entry & Statistics module provides a robust framework for handling high volumes of survey data. By utilizing a buffered update strategy in the React frontend and survey-specific dynamic tables in the PHP backend, the system maintains performance while ensuring granular data accuracy and comprehensive analytical capabilities.
