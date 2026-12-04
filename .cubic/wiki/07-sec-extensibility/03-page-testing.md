---
title: "Testing Strategy & Implementation"
wiki_page_id: "page-testing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/bootstrap.php](tests/bootstrap.php)
- [phpunit.xml](phpunit.xml)
- [tests/functional/backend/AdminViewsTest.php](tests/functional/backend/AdminViewsTest.php)
- [tests/unit/api/ApiConfigTest.php](tests/unit/api/ApiConfigTest.php)
- [editor/README.md](editor/README.md)
</details>

# Testing Strategy & Implementation

The LimeSurvey project implements a multi-layered testing strategy that covers both backend PHP logic and frontend React components. The system utilizes PHPUnit for backend unit and functional testing, while the frontend editor employs Jest and Storybook for component-level verification and isolation.

The testing infrastructure ensures that core survey functionalities, API configurations, and administrative interfaces remain stable across updates. It relies on a strictly defined environment configuration that separates testing data from production data.

## Backend Testing Architecture

The backend testing framework is built on PHPUnit and integrates with the Yii framework. It is divided into Unit and Functional test suites to validate logic and user workflows separately.

### Environment Initialization
The system initializes the testing environment through `tests/bootstrap.php`. This file performs the following actions:
1.  Defines debugging constants like `YII_DEBUG`.
2.  Sets the `TEMP_PATH` for temporary test artifacts.
3.  Includes the Yii framework core.
4.  Configures path aliases for the application and test directories.
5.  Loads the application configuration specifically for testing.

Sources: [tests/bootstrap.php:1-40](tests/bootstrap.php#L1-L40)

### Test Suites Configuration
The `phpunit.xml` file organizes tests into two primary categories. The Unit suite focuses on isolated code components, while the Functional suite tests end-to-end features through a simulated browser environment.

```mermaid
graph TD
    A[PHPUnit Execution] --> B[Load phpunit.xml]
    B --> C[Execute Bootstrap]
    C --> D[Run Test Suites]
    D --> E[Unit Suite]
    D --> F[Functional Suite]
    E --> G[Component Logic]
    F --> H[Controller & View Flow]
    G --> I[Coverage Reports]
    H --> I
```

The diagram shows how the PHPUnit configuration triggers the environment setup and executes categorized test suites to produce coverage data.
Sources: [phpunit.xml:4-15](phpunit.xml#L4-L15), [tests/bootstrap.php:1-10](tests/bootstrap.php#L1-L10)

## Implementation Layers

### Functional Testing
Functional tests validate administrative views and user interfaces. The `AdminViewsTest` class extends `WebTestCase` to simulate browser interactions.

- **Authentication**: Tests verify that admin panels are protected. Unauthorized users are redirected to the login page.
- **Navigation**: The suite checks specific URLs like `admin/index`, `admin/survey/sa/listsurveys`, and `admin/usergroup/sa/index` to ensure they render without errors (HTTP 200).
- **CRUD Operations**: The system tests the creation and listing of surveys to verify database persistence through the web layer.

Sources: [tests/functional/backend/AdminViewsTest.php:7-60](tests/functional/backend/AdminViewsTest.php#L7-L60)

### Unit Testing
Unit tests target specific configuration elements and helper methods. For example, `ApiConfigTest` validates the REST API configuration. It ensures that API components are correctly defined within the Yii application tree and that necessary services are instantiated properly.

Sources: [tests/unit/api/ApiConfigTest.php:10-35](tests/unit/api/ApiConfigTest.php#L10-L35)

## Frontend Testing & Validation

The React-based editor uses a modern JavaScript testing stack focused on isolation and schema validation.

### Testing Tools
| Tool | Purpose |
| :--- | :--- |
| **Jest** | Primary test runner for headless unit and integration tests. |
| **Storybook** | Visual isolation for UI components, allowing development without a live backend. |
| **Joi** | Runtime schema validation for the operations buffer to prevent malformed survey updates. |

Sources: [editor/README.md:1-50](editor/README.md#L1-L50)

### Component Isolation
The frontend architecture supports a "Demo Mode" controlled by the `REACT_APP_DEMO_MODE` variable. In this mode, tests and Storybook instances read local JSON fixtures instead of making actual API calls. This allows developers to test UI states like "focused element" or "unsaved buffer" in a deterministic environment.

Sources: [editor/README.md:10-30](editor/README.md#L10-L30)

## Test Execution Details

### Database Configuration
The system uses dedicated environment variables for test databases to avoid side effects on production data. These are defined in the PHPUnit configuration.

| Variable | Description |
| :--- | :--- |
| `DB_DSN` | Connection string for the test database. |
| `DB_USER` | Username for database access. |
| `DB_PASS` | Password for database access. |

Sources: [phpunit.xml:25-35](phpunit.xml#L25-L35)

### Automation Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Jest as Jest Runner
    participant PHPUnit as PHPUnit Runner
    participant API as Mock/Test API
    
    Dev->>Jest: npm test
    Jest->>API: Load JSON Fixtures
    API-->>Jest: Return Mock Data
    Jest->>Dev: Frontend Results
    
    Dev->>PHPUnit: phpunit
    PHPUnit->>API: Execute Functional Tests
    API->>API: Connect to Test DB
    API-->>PHPUnit: Return HTML/Status
    PHPUnit->>Dev: Backend Results
```

The sequence illustrates the parallel testing paths for the frontend (using mock fixtures) and the backend (using a test database).
Sources: [editor/README.md:50-70](editor/README.md#L50-L70), [phpunit.xml:5-20](phpunit.xml#L5-L20)

## Conclusion
The project utilizes a split testing model. The PHP backend focuses on environment-specific functional suites and path coverage, while the React editor emphasizes component isolation and schema validation. This ensures that changes to the core PHP engine do not break administrative views and that the frontend editor remains robust during complex survey building operations.
