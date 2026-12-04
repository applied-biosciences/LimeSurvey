---
title: "Question Types & Management"
wiki_page_id: "page-questions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [themes/question/README.md](themes/question/README.md)
- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
- [assets/packages/ckeditor/lang/id.js](assets/packages/ckeditor/lang/id.js)
- [assets/packages/ckeditor/lang/en-ca.js](assets/packages/ckeditor/lang/en-ca.js)
</details>

# Question Types & Management

LimeSurvey provides a flexible system for creating and managing survey questions through a combination of a PHP backend and a React-based single-page application (SPA) editor. The system allows developers to define custom question templates via XML configuration and provides survey administrators with a real-time interface for structural modifications.

Sources: [themes/question/README.md](themes/question/README.md), [editor/README.md](editor/README.md)

## Question Templates and Configuration

Starting with version 3.x, LimeSurvey enables the creation of custom question types and alternative views using a template-driven approach. Each question template is defined by a dedicated folder structure and a mandatory `config.xml` file.

### Template Directory Structure
Question templates must reside in `upload/question_templates/`. They follow a specific hierarchy to ensure the framework can locate assets and logic files correctly.

```tree
upload/
└── question_templates/
    └── [template_name]
        └── survey
            └── questions
                └── answer
                    └── [question_type]
                        ├── answer.php
                        ├── assets/
                        │   ├── css/
                        │   └── scripts/
                        ├── columns/
                        ├── rows/
                        └── config.xml
```

Sources: [themes/question/README.md:154-177](themes/question/README.md#L154-L177)

### The config.xml File
The `config.xml` file serves as the manifest for the question view. It defines metadata, required files, and custom attributes available in the survey backend.

| Tag | Description |
| :--- | :--- |
| `<metadata>` | Contains the theme code (`name`), display title (`title`), author details, and versioning. |
| `<files>` | Lists specific CSS and JS files to load. Includes a `<preview>` tag for the backend accordion. |
| `<attributes>` | Defines custom settings (e.g., width, height, or greetings) visible in the question edit view. |
| `<engine>` | Instructions for LimeSurvey on how to load core assets and where to display the template. |

Sources: [themes/question/README.md:15-115](themes/question/README.md#L15-L115)

## Frontend Editor Architecture

The frontend editor is a React SPA that communicates with a REST v2 API. It uses a hash-based router where the PHP backend owns the primary URL and the React app manages the state within the `#/...` segment.

### State Management with React Query
LimeSurvey uses **TanStack React Query v5** as a universal state store. Both server data (survey structure) and transient UI state (focused elements, errors) reside in the React Query cache.

```mermaid
graph TD
    A[React Query Cache] --> B[Server State]
    A --> C[UI/Client State]
    B --> D[STATES.SURVEY]
    C --> E[STATES.FOCUSED_ENTITY]
    C --> F[STATES.BUFFER]
    C --> G[STATES.ERRORS]
```

The diagram shows how React Query centralizes all data types, eliminating the need for Redux or Context.

Sources: [editor/README.md:146-195](editor/README.md#L146-L195)

### The Operations Buffer
Edits to questions are not sent to the server immediately. Changes flow through an `OperationsBuffer` that batches mutations into a single `PATCH` request.

1.  **Validation**: Every operation is validated against a Joi schema before queuing.
2.  **Merging**: Successive edits to the same entity property are merged using `lodash.merge`.
3.  **Flushing**: A debounced (1000ms) pipeline sends the operations via `SurveyService.patchSurvey`.

Sources: [editor/README.md:235-265](editor/README.md#L235-L265)

## Question Management Hooks

Business logic for question manipulation is encapsulated in custom React hooks. These hooks manage the lifecycle of question components and their children.

### useQuestionChildren
This hook manages sub-questions and answer sets. It handles:
*  Adding and deleting child elements.
*  Reordering via sort-order management.
*  Automatic answer code generation.
*  Dual-scale separation for complex matrix questions.

Sources: [editor/README.md:215-219](editor/README.md#L215-L219)

### useFocused
This hook controls which survey element (group, question, or answer) is currently active in the editor. It synchronizes this state with URL search parameters to allow deep-linking and state restoration upon page reloads.

Sources: [editor/README.md:207-210](editor/README.md#L207-L210)

## Integration with Rich Text Editing

Questions utilize CKEditor for content authoring. The management system integrates common form primitives used in question construction, which are localized across multiple languages.

| UI Element | Description |
| :--- | :--- |
| `checkbox` | Used for multiple-choice selections. |
| `radio` | Used for single-choice selections. |
| `textField` | Single-line text input for short answers. |
| `textarea` | Multi-line input for long-form responses. |
| `select` | Dropdown list/menu selection. |

Sources: [assets/packages/ckeditor/lang/en-gb.js:10-18](assets/packages/ckeditor/lang/en-gb.js#L10-L18), [assets/packages/ckeditor/lang/id.js:10-18](assets/packages/ckeditor/lang/id.js#L10-L18)

## Summary
Question types and management in LimeSurvey involve a template-based definition system and a robust React-based editing pipeline. By utilizing an XML-configured manifest and a debounced operations buffer, the system maintains a high degree of extensibility while ensuring data integrity during real-time structural updates.

Sources: [themes/question/README.md:1-12](themes/question/README.md#L1-L12), [editor/README.md:14-23](editor/README.md#L14-L23)
