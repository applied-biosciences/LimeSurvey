---
title: "Testing Strategy & Implementation"
wiki_page_id: "page-testing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [phpunit.xml](phpunit.xml)
- [tests/bootstrap.php](tests/bootstrap.php)
- [editor/src/setupTests.js](editor/src/setupTests.js)
- [tests/unit/ExpressionManagerTest.php](tests/unit/ExpressionManagerTest.php)
- [editor/README.md](editor/README.md)
</details>

# Testing Strategy & Implementation

Testing Strategy & Implementation provides a framework for validating backend PHP logic and frontend React components. This system ensures code quality through automated unit and functional tests across the different architectural layers of the project.

The testing environment splits into two primary domains: a PHPUnit-based suite for the backend Yii framework and a Jest-based suite for the frontend single-page application (SPA). These suites allow developers to verify logic independently or through integrated functional test runs.

Sources: [editor/README.md](editor/README.md), [phpunit.xml:1-24](phpunit.xml#L1-L24)

## Backend Testing Strategy (PHP)

The backend testing infrastructure uses PHPUnit to execute unit and functional tests. The configuration defines specific suites to separate isolated logic tests from integrated functional tests.

### Configuration and Suites
The `phpunit.xml` file controls the execution parameters for the PHP backend. It enables colored output and identifies the bootstrap file necessary for environment initialization.

| Suite Name | Scope | Target Directory |
| :--- | :--- | :--- |
| unit | Isolated logic and class testing | `./tests/unit` |
| functional | Integrated feature and framework testing | `./tests/functional` |

Sources: [phpunit.xml:1-15](phpunit.xml#L1-L15)

### Backend Environment Bootstrapping
The PHP testing environment requires a specific bootstrap sequence to load the Yii framework components without starting a full web server session.

```mermaid
sequenceDiagram
    participant PHPUnit
    participant Bootstrap as "tests/bootstrap.php"
    participant Yii as "Yii Testing Core"
    participant Config as "Config Files"

    PHPUnit->>Bootstrap: Execute on Start
    Bootstrap->>Bootstrap: Define ROOT_PATH & BASEPATH
    Bootstrap->>Bootstrap: Set Error Reporting (E_ALL)
    Bootstrap->>Yii: Load yiit.php
    Yii->>Config: Read config-test.php
    Yii-->>Bootstrap: Initialize Web Application
    Bootstrap-->>PHPUnit: Ready to Execute Tests
```

The bootstrap process defines critical constants like `YII_DEBUG` and `BASEPATH` to ensure the application behaves correctly under test conditions. It also sets the error reporting level to `E_ALL` to capture all potential issues during execution.

Sources: [tests/bootstrap.php:1-51](tests/bootstrap.php#L1-L51)

### Unit Implementation: ExpressionManager
The `ExpressionManagerTest` provides a concrete example of backend unit testing. It validates the arithmetic and logical parsing capabilities of the `ExpressionManager` class. Tests cover basic math operations (addition, subtraction, multiplication, division) and complex logical comparisons.

Sources: [tests/unit/ExpressionManagerTest.php:1-68](tests/unit/ExpressionManagerTest.php#L1-L68)

## Frontend Testing Strategy (JavaScript/React)

The frontend editor employs a separate testing stack based on Jest and React Testing Library. This environment validates the SPA components and hooks in isolation.

### Frontend Test Setup
The frontend uses `setupTests.js` to configure the testing environment before running any test files. This includes extending Jest with custom DOM matchers to simplify assertions on React components.

```javascript
// editor/src/setupTests.js
import '@testing-library/jest-dom';
```

Sources: [editor/src/setupTests.js:5](editor/src/setupTests.js#L5)

### Testing Tools and Commands
The React editor utilizes several libraries to ensure component reliability and schema validation.

| Tool | Purpose |
| :--- | :--- |
| Jest | Core test runner and assertion library |
| React Testing Library | Component rendering and DOM interaction |
| Joi | Schema validation within the operations buffer |
| Storybook | Visual component testing and development |

You execute frontend tests using the following command within the `editor/` directory:
1. `npm test`: Runs the Jest test suite in headless mode using the project's demo fixtures.

Sources: [editor/README.md](editor/README.md)

## Implementation Workflow

The implementation workflow ensures that every operation, particularly in the frontend editor, is validated before being processed.

```mermaid
flowchart TD
    Start[Component Trigger] --> Buffer[addToBuffer]
    Buffer --> Validation{Joi Schema Validation}
    Validation -- Invalid --> Error[Raise Validation Error]
    Validation -- Valid --> Queue[Queue Operation]
    Queue --> Patch[lodash.debounce Patch Request]
    Patch --> API[PATCH /survey/:id]
    API --> Finish[Clear Buffer & Trigger Callbacks]
```

The operations buffer uses Joi schemas to validate operations before they are queued for the API pipeline. This prevents malformed data from reaching the backend.

Sources: [editor/README.md](editor/README.md)

## Conclusion
The combined testing strategy leverages PHPUnit for backend stability and Jest for frontend component integrity. By enforcing schema validation in the frontend buffer and utilizing a structured bootstrap process for the backend, the project maintains a high standard for data consistency and logic accuracy.
