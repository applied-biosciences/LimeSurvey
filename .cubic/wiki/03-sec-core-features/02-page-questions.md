---
title: "Question Types & Management"
wiki_page_id: "page-questions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/core/QuestionTypes/LoadQuestionTypes.php](application/core/QuestionTypes/LoadQuestionTypes.php)
- [application/models/Question.php](application/models/Question.php)
- [editor/src/components/QuestionTypes/index.js](editor/src/components/QuestionTypes/index.js)
- [editor/src/components/QuestionSettings/QuestionSettings.js](editor/src/components/QuestionSettings/QuestionSettings.js)
- [themes/question/README.md](themes/question/README.md)
- [editor/README.md](editor/README.md)
</details>

# Question Types & Management

The Question Types & Management system handles the definition, rendering, and life cycle of survey questions. It integrates a PHP-based backend for data persistence and metadata management with a React-based frontend editor for real-time survey construction.

Sources: [editor/README.md:16-20](editor/README.md#L16-L20), [themes/question/README.md:1-5](themes/question/README.md#L1-L5)

## Architecture Overview

The system architecture follows a decoupled model where the PHP backend provides a REST v2 API and core question type definitions, while the React SPA manages the user interface and state.

### Backend Question Loading
The backend utilizes `LoadQuestionTypes.php` to register and initialize available question types within the system. This allows the core engine to recognize standard types and extended views provided by themes.

Sources: [application/core/QuestionTypes/LoadQuestionTypes.php](application/core/QuestionTypes/LoadQuestionTypes.php)

### Frontend Editor Architecture
The React editor utilizes TanStack React Query v5 as a universal state store. It manages both server state (fetched question data) and UI state (focused questions, pending edits).

- **Hash-based Routing**: The PHP backend owns the URL, while the frontend operates within a `#/...` hash route.
- **Operations Buffer**: Edits to questions are batched in an in-memory queue to prevent excessive server requests.

Sources: [editor/README.md:24-34](editor/README.md#L24-L34), [editor/README.md:139-145](editor/README.md#L139-L145)

## Question Templates and Configuration

Starting with version 3.X, LimeSurvey supports custom question templates defined through XML and HTML. These templates allow developers to create alternative views for standard question types.

### The config.xml Structure
Custom question views require a `config.xml` file to define metadata, assets, and custom attributes.

| Component | Description |
| :--- | :--- |
| `<metadata>` | Defines the unique name, title, author, and version of the question view. |
| `<files>` | Lists CSS, JavaScript, and preview images specific to the question type. |
| `<attributes>` | Defines custom editable fields (e.g., image dimensions) visible in the backend. |
| `<engine>` | Controls system behavior, such as loading core CSS/JS or visibility as a template. |

Sources: [themes/question/README.md:7-130](themes/question/README.md#L7-L130)

### Question Template Folder Structure
A strict folder hierarchy is required for the system to correctly load template files.

```mermaid
graph TD
    Root[upload/question_templates/] --> Template[my_awesome_template/]
    Template --> Survey[survey/questions/answer/]
    Survey --> QType[multiplechoice/]
    QType --> Config[config.xml]
    QType --> Assets[assets/css/js/]
    QType --> Views[rows/columns/answer.php]
```

This structure ensures that the framework can locate the XML configuration and corresponding Twig or PHP view files.

Sources: [themes/question/README.md:132-154](themes/question/README.md#L132-L154)

## Frontend Management Logic

Management of questions in the editor is driven by a series of React components and custom hooks that handle the display and modification of question attributes.

### Question Settings Components
The `QuestionSettings` component serves as the right-panel editor. It dynamically displays attributes based on the currently focused question. It coordinates settings across several tabs:
- **General Settings**: Basic question data.
- **Display**: Visual configuration.
- **Logic**: Branching and validation rules.

Sources: [editor/src/components/QuestionSettings/QuestionSettings.js:10-50](editor/src/components/QuestionSettings/QuestionSettings.js#L10-L50)

### The Update Pipeline
Edits made in the UI do not sync to the server immediately. They follow a defined data flow through the operations buffer.

```mermaid
sequenceDiagram
    participant User as "User Interface"
    participant Buffer as "Operations Buffer"
    participant Cache as "React Query Cache"
    participant API as "REST API"

    User->>>Buffer: Edit field (addToBuffer)
    Buffer->>Buffer: Validate with Joi schema
    Buffer->>Cache: Update STATES.BUFFER
    Note over User,Cache: Batches changes for 1000ms
    Cache->>>API: PATCH /survey/:id
    API-->>Cache: Response + Field Errors
    Cache->>Buffer: clearBuffer({ready: true})
```

This pipeline ensures data integrity by validating operations before they are queued and deduplicating rapid successive changes to the same field.

Sources: [editor/README.md:227-258](editor/README.md#L227-L258)

## Question Data Model

The `Question` model in PHP represents the database structure and relationships for individual survey questions.

### Key Data Fields
The model defines the properties that govern how a question behaves and relates to other entities.

| Field | Type | Description |
| :--- | :--- | :--- |
| `qid` | integer | Primary key. |
| `parent_qid` | integer | Used for sub-questions or dual-scale scales. |
| `sid` | integer | Survey ID the question belongs to. |
| `gid` | integer | Group ID containing the question. |
| `type` | string | Question type code (e.g., 'M', 'L'). |
| `title` | string | The internal code for the question. |
| `question` | text | The actual text shown to respondents. |

Sources: [application/models/Question.php:20-80](application/models/Question.php#L20-L80)

### Entity Relationships
Questions are central nodes in the survey hierarchy, linking groups to specific answer options.

```mermaid
erDiagram
    SURVEY ||--o{ QUESTION_GROUP : contains
    QUESTION_GROUP ||--o{ QUESTION : contains
    QUESTION ||--o{ ANSWER : has
    QUESTION ||--o{ SUB_QUESTION : contains
    QUESTION ||--o{ CONDITION : depends_on
```

Sources: [application/models/Question.php:120-150](application/models/Question.php#L120-L150), [editor/README.md:118-125](editor/README.md#L118-L125)

## Conclusion

Question Types & Management in LimeSurvey is a hybrid system combining the flexibility of XML-driven templates with the responsiveness of a React-based editor. By utilizing an operations buffer and a centralized state store, the system maintains performance and data consistency during complex survey building tasks.

Sources: [editor/README.md:9-15](editor/README.md#L9-L15), [themes/question/README.md:1-6](themes/question/README.md#L1-L6)
