---
title: "Statistics & Reporting"
wiki_page_id: "page-statistics"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/services/SurveyStatistics/StatisticsService.php](application/models/services/SurveyStatistics/StatisticsService.php)
- [application/controllers/admin/Statistics.php](application/controllers/admin/Statistics.php)
- [application/helpers/admin/statistics_helper.php](application/helpers/admin/statistics_helper.php)
- [editor/README.md](editor/README.md)
- [README.md](README.md)

</details>

# Statistics & Reporting

The Statistics & Reporting system provides tools for gathering, analyzing, and visualizing survey response data. It comprises a PHP backend for data processing and a React-based frontend for interactive data exploration. The module provides both "at-a-glance" summaries and deep-dive analysis tools to help users interpret survey outcomes.

Sources: [editor/README.md](editor/README.md), [README.md](README.md)

## System Architecture

The reporting module uses a decoupled architecture where a React single-page application (SPA) communicates with the LimeSurvey PHP backend via a REST v2 API. The PHP side handles database queries and complex statistical calculations, while the React side manages the presentation and user interaction.

### Backend Components
The PHP backend processes statistical requests through dedicated controllers and services:
- **Statistics Controller**: Manages administrative requests for survey data.
- **Statistics Service**: Implements logic for calculating full survey statistics and summary data.
- **Statistics Helper**: Provides utility functions for rendering and formatting statistical output.

Sources: [application/controllers/admin/Statistics.php](application/controllers/admin/Statistics.php), [application/models/services/SurveyStatistics/StatisticsService.php](application/models/services/SurveyStatistics/StatisticsService.php), [application/helpers/admin/statistics_helper.php](application/helpers/admin/statistics_helper.php)

### Frontend Components
The frontend architecture relies on a specialized service layer and custom React hooks to manage statistical data.

| Component | Type | Responsibility |
| :--- | :--- | :--- |
| `StatisticsService` | ES6 Class | Executes HTTP calls to `/statistics` API endpoints. |
| `useStatistics` | React Hook | Fetches and caches full survey statistics based on user filters. |
| `useStatisticsAtGlance` | React Hook | Fetches summary-level statistics for quick overviews. |

Sources: [editor/README.md:144-145](editor/README.md#L144-L145), [editor/README.md:238-240](editor/README.md#L238-L240)

## Data Flow for Reporting

Statistics data flows from the survey database through the REST API to the React application's state store. The application uses TanStack React Query v5 as a universal state store to manage server-originated statistical data.

```mermaid
flowchart TD
    A[User Interface] --> B[useStatistics Hook]
    B --> C[StatisticsService ES6]
    C --> D[REST v2 API]
    D --> E[Statistics PHP Controller]
    E --> F[StatisticsService PHP]
    F --> G[(Database)]
    G --> F
    F --> E
    E --> D
    D --> C
    C --> B
    B --> H[React Query Cache]
    H --> A
```

The diagram shows the data retrieval path from the user's interface through the multi-layered backend to the database and back.
Sources: [editor/README.md:15-20](editor/README.md#L15-L20), [editor/README.md:92-95](editor/README.md#L92-L95)

## Statistical Data Management

Statistical data is treated as "Server State" within the frontend. It is cached using specific keys to ensure data consistency and to prevent unnecessary network traffic.

### State Store Integration
Statistical queries use `staleTime: Infinity` by default in the React Query cache. This means data is not considered stale unless explicitly invalidated or refetched manually by the user.

### Fetching Procedures
1. You apply filters in the UI components (e.g., date ranges, question-based criteria).
2. The `useStatistics` hook triggers a request through the `StatisticsService`.
3. The service calls the REST v2 endpoint.
4. The React Query cache stores the resulting JSON object under a key related to the survey ID and filters.

Sources: [editor/README.md:112-118](editor/README.md#L112-L118), [editor/README.md:238-239](editor/README.md#L238-L239)

## Interaction and Visualization

The reporting interface is built using Bootstrap 5 and SCSS. It integrates with the React Editor SPA to provide a seamless experience between survey building and response analysis.

```mermaid
sequenceDiagram
    participant User as User
    participant Page as Pages/Responses
    participant Hook as useStatistics
    participant API as REST Client
    participant Server as StatisticsService.php

    User->>Page: Open Statistics Tab
    Page->>Hook: useStatistics(sid, filters)
    Hook->>API: GET /survey/:id/statistics
    API->>Server: Process Stats
    Server-->>API: Return JSON Stats
    API-->>Hook: Update Cache
    Hook-->>Page: Re-render UI
    Page->>User: Display Charts/Tables
```

The sequence diagram illustrates the reactive update loop when a user accesses the statistics page.
Sources: [editor/README.md:12-25](editor/README.md#L12-L25), [editor/README.md:238-240](editor/README.md#L238-L240)

## Reporting Features Summary

LimeSurvey reporting includes several advanced analysis capabilities:
- **At-a-glance Statistics**: Provides immediate summaries of completion rates and response counts.
- **Full Survey Statistics**: Offers detailed breakdowns of answers for every question in the survey.
- **Filtering**: Allows users to drill down into response data based on specific subsets.
- **Accessibility**: The system targets WCAG 2.0 compliance for generated reports.

Sources: [README.md:46-55](README.md#L46-L55), [editor/README.md:238-240](editor/README.md#L238-L240)

This Statistics & Reporting module ensures that survey creators can effectively transform raw response data into actionable insights through a modern, high-performance web architecture.
