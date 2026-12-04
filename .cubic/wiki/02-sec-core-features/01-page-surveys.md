---
title: "Survey Management"
wiki_page_id: "page-surveys"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Survey.php](application/models/Survey.php)
- [editor/README.md](editor/README.md)
- [application/helpers/admin/statistics_helper.php](application/helpers/admin/statistics_helper.php)
- [tests/data/sql/create-mysql.337.sql](tests/data/sql/create-mysql.337.sql)
- [themes/survey/fruity_twentythree/config.xml](themes/survey/fruity_twentythree/config.xml)
- [README.md](README.md)
</details>

# Survey Management

Survey Management encompasses the entire lifecycle of a survey within the LimeSurvey platform, including creation, configuration, theme customization, response collection, and statistical analysis. It utilizes a PHP backend based on the Yii framework and a modern React-based frontend SPA for editing survey structures.

The system handles core data through the `Survey` model, which manages survey properties such as anonymity, expiration, and activation status. Management tasks are split between the administrative PHP controllers and the React editor, which communicates via a REST v2 API to batch updates through an operations buffer.

Sources: [application/models/Survey.php](application/models/Survey.php), [editor/README.md](editor/README.md), [README.md](README.md)

## Core Architecture and Data Model

The `Survey` class serves as the primary data model for all survey operations. It handles database interactions for the `lime_surveys` table and manages relationships with languages, question groups, and quotas.

### Primary Data Structures
The database maintains survey configurations across several interconnected tables.

| Table Name | Description |
| :--- | :--- |
| `lime_surveys` | Stores core survey settings, ownership, and status. |
| `lime_surveys_languagesettings` | Contains localized titles, descriptions, and welcome/end texts. |
| `lime_surveymenu` | Defines the navigation structure within the administrative interface. |
| `lime_template_configuration` | Stores CSS, JS, and font packages associated with survey themes. |

Sources: [application/models/Survey.php:127-160](application/models/Survey.php#L127-L160), [tests/data/sql/create-mysql.337.sql:711-885](tests/data/sql/create-mysql.337.sql#L711-L885)

### Survey State Machine
A survey exists in one of several states determined by its `active` flag and date parameters.

```mermaid
graph TD
    A[Inactive] -->|Activate| B{Active?}
    B -->|Current Date < Start Date| C[Will Run]
    B -->|Current Date > Expiration| D[Expired]
    B -->|No Expiration OR Within Range| E[Running]
    E -->|Manually Stop| A
    D -->|Extend Date| E
```

The diagram shows the logic used by the system to determine the functional status of a survey based on the `active`, `startdate`, and `expires` database fields.

Sources: [application/models/Survey.php:1146-1180](application/models/Survey.php#L1146-L1180)

## Administrative Lifecycle Management

### Survey Creation and Deletion
You manage surveys using dedicated methods in the `Survey` model.

1.  **Creation**: The `insertNewSurvey` method generates a unique Survey ID (SID) and initializes default settings like base language and administrator details.
2.  **Expiration**: The `expire` method sets the expiration date to the current time minus one minute, effectively stopping new responses while keeping data accessible.
3.  **Deletion**: The `delete` method performs a recursive cleanup, dropping response tables (`lime_responses_{sid}`), timing tables, and token tables.

Sources: [application/models/Survey.php:1049-1110](application/models/Survey.php#L1049-L1110), [application/models/Survey.php:403-455](application/models/Survey.php#L403-L455)

### Frontend Update Pipeline
The React-based editor manages survey structure changes through an asynchronous pipeline. This prevents overwriting server state while local changes are pending.

```mermaid
flowchart TD
    A[User Edits Question/Group] --> B[addToBuffer]
    B --> C[OperationsBuffer]
    C --> D{Ready to Flush?}
    D -->|Yes| E[surveyPatch Debounce 1000ms]
    E --> F[REST API PATCH /survey/:id]
    F --> G[Clear Buffer & Trigger Callbacks]
    D -->|No| C
```

This diagram illustrates the flow from a UI interaction to a database update, highlighting the use of an in-memory buffer to batch mutations.

Sources: [editor/README.md:387-415](editor/README.md#L387-L415)

## Theme and Appearance Management

Survey appearance is controlled via XML manifests and the `TemplateConfiguration` model. Themes like `fruity_twentythree` define variations (e.g., Apple, Blueberry, Mango) that adjust primary brand colors and typography.

### Customization Options
Theme manifests allow administrators to toggle UI elements:
*  **Simple Options**: Toggling privacy info, popups, and the "Clear All" button.
*  **Appearance**: Selecting specific font packages (e.g., IBM Plex Sans, Noto) and color pickers for background and text.
*  **Engine Settings**: Defining which third-party packages to load, such as `moment`, `pjax`, or specific font loaders.

Sources: [themes/survey/fruity_twentythree/config.xml:90-180](themes/survey/fruity_twentythree/config.xml#L90-L180)

## Statistics and Response Analysis

LimeSurvey calculates and displays results using the `statistics_helper`. This system supports multiple output formats including HTML, PDF, and Excel.

### Statistical Calculations
For numerical inputs, the management system calculates:
*  **Descriptive Statistics**: Sum, standard deviation, and average.
*  **Quartiles**: Q1, Median (Q2), and Q3 calculated using the Minitab method.
*  **Visualizations**: Generation of Bar and Pie charts via the pChart library.

Sources: [application/helpers/admin/statistics_helper.php:400-500](application/helpers/admin/statistics_helper.php#L400-L500), [application/helpers/admin/statistics_helper.php:1270-1360](application/helpers/admin/statistics_helper.php#L1270-L1360)

### Multi-Choice Analysis Logic
The system handles complex question types by tallying sub-question selections.

```mermaid
sequenceDiagram
    participant Admin as Admin Interface
    participant Helper as statistics_helper
    participant DB as Survey Responses Table
    Admin->>Helper: Request Statistics for SID
    Helper->>DB: SELECT COUNT(*) WHERE sub_q = 'Y'
    DB-->>Helper: Count Result
    Helper->>Helper: Calculate Percentage (Count / Total Answers)
    Helper-->>Admin: Return Rendered Table/Graph
```

This sequence shows how the system processes individual sub-question fields to build a comprehensive view of multiple-choice responses.

Sources: [application/helpers/admin/statistics_helper.php:870-950](application/helpers/admin/statistics_helper.php#L870-L950)

## Summary of Survey Management Settings

| Setting | Data Type | Default / Inherit | Purpose |
| :--- | :--- | :--- | :--- |
| `active` | String (Y/N) | N | Determines if the survey is live for respondents. |
| `anonymized` | String (Y/N/I) | N | Controls whether respondent IP and identity are stored. |
| `format` | String (A/G/Q/I) | G | Determines question layout (All, Group-by-group, or Question-by-question). |
| `tokenlength` | Integer | 15 | Defines the length of participation access tokens. |
| `usecaptcha` | String | X | Manages CAPTCHA requirements for access, registration, or saving. |

Sources: [application/models/Survey.php:35-95](application/models/Survey.php#L35-L95), [application/models/Survey.php:260-310](application/models/Survey.php#L260-L310)
