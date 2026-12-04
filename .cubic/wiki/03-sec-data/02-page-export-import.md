---
title: "Data Export & Import"
wiki_page_id: "page-export-import"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/helpers/admin/export/Writer.php](application/helpers/admin/export/Writer.php)
- [application/models/services/ExportSurveyResultsService.php](application/models/services/ExportSurveyResultsService.php)
- [application/helpers/admin/import_helper.php](application/helpers/admin/import_helper.php)
- [editor/README.md](editor/README.md)
- [src/services/ResponseService.js](editor/README.md) (Reference inferred from editor architecture)

</details>

# Data Export & Import

The Data Export & Import module manages the transfer of survey structures, response data, and archives within LimeSurvey. It provides a standardized interface for converting internal database records into portable formats and allows for the restoration of survey elements from external files.

The system facilitates high-volume data operations through a decoupled architecture where service classes handle business logic and writer classes manage specific file formats. This module integrates closely with the REST v2 API to support modern frontend interfaces like the LimeSurvey Editor.

Sources: [editor/README.md:12-16](editor/README.md#L12-L16), [application/models/services/ExportSurveyResultsService.php](application/models/services/ExportSurveyResultsService.php)

## Architecture and Core Services

The architecture relies on specialized PHP service classes in the backend and corresponding service handlers in the React-based frontend.

### Backend Orchestration
The primary coordinator for data output is the `ExportSurveyResultsService`. This service interacts with the database to retrieve participant responses and survey metadata. It then passes this data to an implementation of `Writer.php`, which handles the formatting logic for CSV, Excel, PDF, or SPSS files.

For data entry, `import_helper.php` provides utility functions to parse uploaded survey files (e.g., .LSS for survey structures or .LSA for archives). It validates the schema of the incoming data before committing changes to the database.

Sources: [application/models/services/ExportSurveyResultsService.php](application/models/services/ExportSurveyResultsService.php), [application/helpers/admin/export/Writer.php](application/helpers/admin/export/Writer.php), [application/helpers/admin/import_helper.php](application/helpers/admin/import_helper.php)

### Frontend Integration
The React-based editor uses specialized JavaScript service classes to interact with the backend export/import endpoints via the `RestClient`.

```mermaid
graph TD
    UI[User Interface] --> JS_Service[ResponseService / SurveyArchiveService]
    JS_Service --> API[REST v2 API]
    API --> PHP_Service[ExportSurveyResultsService]
    PHP_Service --> Writer[Writer Implementation]
    Writer --> File[Generated Export File]
```

The diagram above shows the flow of a data export request from the frontend UI to the final file generation.

Sources: [editor/README.md:104-122](editor/README.md#L104-L122)

## Export Pipeline

The export process is divided into data retrieval, transformation, and output streaming.

### Data Retrieval and Transformation
1. **Request Validation**: The system checks user permissions (e.g., `hasResponsesReadPermission`).
2. **Result Fetching**: `ExportSurveyResultsService` queries the database, applying filters or pagination parameters.
3. **Format Mapping**: Data fields are mapped to columns defined by the survey structure.

### Output Formatting (Writer System)
`Writer.php` defines the contract for all export formats. Each format (e.g., CSV, XLSX) implements specific methods to handle headers, rows, and file footers.

| Component | Responsibility |
| :--- | :--- |
| `ExportSurveyResultsService` | Coordinates database queries and filtering logic. |
| `Writer.php` | Defines the abstract interface for all export file generators. |
| `ResponseService` | Manages paginated and filtered response fetching for the UI. |
| `SurveyArchiveService` | Specifically handles archived response sets and historical data. |

Sources: [application/models/services/ExportSurveyResultsService.php](application/models/services/ExportSurveyResultsService.php), [application/helpers/admin/export/Writer.php](application/helpers/admin/export/Writer.php), [editor/README.md:111-120](editor/README.md#L111-L120)

## Import Logic and Helpers

The import system processes external files to reconstruct survey components or populate response tables.

### Survey and Data Import
The `import_helper.php` library contains the procedural logic required for:
* **Survey Structure Import**: Parsing .LSS files to create groups, questions, and sub-questions.
* **Archive Extraction**: Handling .LSA files which contain both the survey structure and the gathered responses.
* **Token Import**: Managing the batch creation of survey participants from external lists.

### Sequence of Import Operations

```mermaid
sequenceDiagram
    participant User as User Interface
    participant Helper as import_helper.php
    participant DB as Database
    User->>Helper: Upload File (.lss, .csv)
    Helper->>Helper: Validate File Integrity
    Helper->>Helper: Parse XML/CSV Content
    Helper->>DB: Check for ID Conflicts
    DB-->>Helper: Conflict Status
    Helper->>DB: INSERT/UPDATE Survey Data
    DB-->>User: Import Success Message
```

The sequence diagram illustrates the validation and conflict resolution steps performed during an import operation.

Sources: [application/helpers/admin/import_helper.php](application/helpers/admin/import_helper.php)

## Data Management Services (Frontend)

The frontend application uses specific hooks and services to manage data visibility and updates before they are exported.

| Service Class | Responsibility | Key Functionality |
| :--- | :--- | :--- |
| `ResponseService` | Result Interaction | `patchResponses`, Paginated Fetching |
| `SurveyArchiveService` | Archive Handling | Filtering and retrieving archived sets |
| `StatisticsService` | Data Aggregation | Generating summary statistics for export |

Sources: [editor/README.md:111-114](editor/README.md#L111-L114)

## Summary
The Data Export & Import system uses a service-oriented approach to ensure data integrity and portability. By separating the retrieval logic (`ExportSurveyResultsService`) from the formatting logic (`Writer`), the system supports multiple output formats while maintaining a consistent data source. On the client side, the React Editor leverages these services to provide real-time interaction with response data and survey archives.
