---
title: "Survey Creation & Management"
wiki_page_id: "page-surveys"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Survey.php](application/models/Survey.php)
- [application/controllers/admin/SurveymenuController.php](application/controllers/admin/SurveymenuController.php)
- [editor/src/components/Survey/Survey.js](editor/src/components/Survey/Survey.js)
- [editor/README.md](editor/README.md)
- [tests/data/sql/create-mysql.337.sql](tests/data/sql/create-mysql.337.sql)
</details>

# Survey Creation & Management

LimeSurvey provides a centralized system for designing, configuring, and organizing online surveys. The system utilizes a PHP backend based on the Yii framework to manage data persistence and a React-based Single Page Application (SPA) for the frontend editor interface.

Sources: [editor/README.md:14-20](editor/README.md#L14-L20), [application/models/Survey.php:15-30](application/models/Survey.php#L15-L30)

## Core Data Architecture

The survey structure relies on a hierarchical database schema. The primary entity is the survey, which contains question groups. Each group contains individual questions, and questions contain answer options or sub-questions.

### Database Schema
The database uses several key tables to store survey metadata and content:
*  `lime_surveys`: Stores global survey settings, including administrator details, active status, and expiration dates.
*  `lime_groups`: Contains question groups categorized by survey ID (`sid`) and language.
*  `lime_questions`: Holds the actual question text and types (e.g., Array, Text, Multiple Choice).
*  `lime_answers`: Stores predefined answer options for relevant question types.

Sources: [tests/data/sql/create-mysql.337.sql:430-550](tests/data/sql/create-mysql.337.sql#L430-L550), [tests/data/sql/create-mysql.337.sql:22-40](tests/data/sql/create-mysql.337.sql#L22-L40)

### Relationship Diagram
The following diagram illustrates the entity relationships within a survey:

```mermaid
erDiagram
    SURVEY ||--o{ QUESTION_GROUP : contains
    QUESTION_GROUP ||--o{ QUESTION : contains
    QUESTION ||--o{ ANSWER : "defines options"
    SURVEY {
        int sid PK
        string active
        string admin
        datetime expires
    }
    QUESTION_GROUP {
        int gid PK
        int sid FK
        string group_name
    }
    QUESTION {
        int qid PK
        int gid FK
        string type
        text question
    }
```

The system maintains data integrity by linking groups and questions back to the primary survey ID (`sid`).

Sources: [tests/data/sql/create-mysql.337.sql:430-680](tests/data/sql/create-mysql.337.sql#L430-L680)

## Frontend Editor Architecture

The LimeSurvey Editor is a React SPA embedded within the PHP backend. It communicates with the server via a REST v2 API.

### State Management
The editor uses **TanStack React Query v5** as the universal state store. This cache manages both server data (e.g., survey details) and client UI state (e.g., the currently focused question).

*  **Server State**: Fetched from API endpoints and cached under keys like `STATES.SURVEY`.
*  **UI State**: Managed via the `useAppState` hook, which writes transient data to the React Query cache.

Sources: [editor/README.md:145-165](editor/README.md#L145-L165), [editor/src/components/Survey/Survey.js:20-35](editor/src/components/Survey/Survey.js#L20-L35)

### The Update Pipeline
Survey edits do not sync to the server immediately. Instead, changes flow through an **operations buffer**.

```mermaid
flowchart TD
    A[User Edits Field] --> B[addToBuffer]
    B --> C{OperationsBuffer}
    C --> D[Validate with Joi]
    D --> E[Merge with Pending Changes]
    E --> F[Update React Query Cache]
    F --> G[Debounced surveyPatch Call]
    G --> H[PATCH /survey/:id]
    H --> I[Clear Buffer on Success]
```

The pipeline batches rapid mutations into a single `PATCH` request to optimize network traffic and prevent data collisions.

Sources: [editor/README.md:320-345](editor/README.md#L320-L345)

## Survey Management Logic

The `Survey` model and `SurveymenuController` handle the administrative logic for surveys.

### Permission and Status Management
The `Survey` PHP class determines survey accessibility and editability:
*  **Permissions**: The `getHasSurveyUpdatePermission` function checks if the current user has rights to modify survey content.
*  **Activation**: Surveys must be "Active" (`active == 'Y'`) to collect responses. The model includes logic to handle start and end dates.

Sources: [application/models/Survey.php:350-400](application/models/Survey.php#L350-L400)

### Menu and Navigation
The `SurveymenuController` manages the admin interface sidebars and top bars. You use this controller to create or reorder menu entries for survey settings.

| Action | Description |
| :--- | :--- |
| `reorder` | Changes the `ordering` value of menu entries in the `lime_surveymenu` table. |
| `delete` | Removes menu entries or entire submenus. |
| `update` | Modifies the title, icon, or link associated with a menu item. |

Sources: [application/controllers/admin/SurveymenuController.php:30-100](application/controllers/admin/SurveymenuController.php#L30-L100), [tests/data/sql/create-mysql.337.sql:750-800](tests/data/sql/create-mysql.337.sql#L750-L800)

## Buffer Implementation
The `OperationsBuffer` class deduplicates operations by matching the entity type and ID. If you change a question title twice before the buffer flushes, the system merges these into a single operation.

| Operation Property | Description |
| :--- | :--- |
| `id` | The database ID or temporary ID of the entity. |
| `op` | The type of operation (e.g., update, create, delete). |
| `entity` | The object type (e.g., `question`, `answer`). |

Sources: [editor/README.md:365-380](editor/README.md#L365-L380)

## Summary
Survey Creation & Management integrates database-driven configuration with a modern React editor. Data is structured hierarchically in MySQL, while the frontend utilizes a buffered update pipeline to ensure efficient communication with the REST API. Administrative control is maintained through a robust permission system and dynamic menu management.
