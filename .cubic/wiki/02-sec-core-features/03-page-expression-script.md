---
title: "Expression Script & Logic"
wiki_page_id: "page-expression-script"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/helpers/expressions/em_core_helper.php](application/helpers/expressions/em_core_helper.php)
- [application/helpers/expressions/emcache/em_cache_helper.php](application/helpers/expressions/emcache/em_cache_helper.php)
- [application/models/services/Proxy/ProxyExpressionManager.php](application/models/services/Proxy/ProxyExpressionManager.php)
- [editor/README.md](editor/README.md)
- [application/helpers/expressions/em_common_helper.php](application/helpers/expressions/em_common_helper.php)
</details>

# Expression Script & Logic

The Expression Script system (formerly Expression Manager) provides the logic engine for LimeSurvey. It evaluates complex expressions, manages survey branching through relevance, and performs real-time calculations and validations. The system operates across both the PHP backend and the React-based frontend editor to ensure consistent logic application during survey design and execution.

Sources: [application/helpers/expressions/em_core_helper.php](application/helpers/expressions/em_core_helper.php), [editor/README.md](editor/README.md)

## Core Architecture

The system utilizes a service-oriented architecture to bridge data models and evaluation logic. The `ProxyExpressionManager` acts as an intermediary, allowing different parts of the application to access Expression Manager (EM) features without direct coupling to the core helper functions.

### Backend Engine
The backend logic resides primarily in `em_core_helper.php`. This file contains the recursive parser and the evaluation environment. It processes variables, mathematical operators, and LimeSurvey-specific functions.

```mermaid
graph TD
    A[Application Request] --> B[ProxyExpressionManager]
    B --> C{Cache Hit?}
    C -- Yes --> D[Retrieve from em_cache_helper]
    C -- No --> E[em_core_helper Parser]
    E --> F[Generate PHP/JS Logic]
    F --> G[Update em_cache_helper]
    G --> H[Return Result]
    D --> H
```

The engine converts human-readable expressions into executable PHP for server-side processing and JavaScript for client-side browser behavior.
Sources: [application/models/services/Proxy/ProxyExpressionManager.php:20-80](application/models/services/Proxy/ProxyExpressionManager.php#L20-L80), [application/helpers/expressions/em_core_helper.php:45-120](application/helpers/expressions/em_core_helper.php#L45-L120)

### Frontend Integration
The React editor utilizes a Condition Designer to visually construct relevance and validation logic. The frontend architecture manages these changes through an operations buffer before syncing with the PHP backend.
Sources: [editor/README.md:140-160](editor/README.md#L140-L160)

## Expression Evaluation Logic

The evaluation process follows a strict sequence to ensure data integrity and accurate branching.

1.  **Tokenization**: The system identifies variables (e.g., `{Q01.shown}`), constants, and operators.
2.  **Substitution**: It replaces variable tokens with current response values or metadata.
3.  **Calculation**: It executes mathematical and logical operations.
4.  **Formatting**: It applies tailoring or conditional text based on the result.

### Variables and Attributes
Expression Script supports various attributes for survey elements:
*  `.NAOK`: Allows evaluation even if the variable is "Not Applicable".
*  `.shown`: Retrieves the answer text shown to the user.
*  `.value`: Retrieves the raw database value.

Sources: [application/helpers/expressions/em_core_helper.php:1500-1800](application/helpers/expressions/em_core_helper.php#L1500-L1800), [application/helpers/expressions/em_common_helper.php](application/helpers/expressions/em_common_helper.php)

## Performance and Caching

Evaluation is resource-intensive, especially for large surveys. The `em_cache_helper` manages a persistent cache of parsed survey structures.

### Cache Management Flow

```mermaid
flowchart TD
    Start[Load Survey] --> CheckCache[Check em_cache_helper]
    CheckCache -- Valid --> Load[Load Pre-parsed Logic]
    CheckCache -- Invalid/Empty --> Parse[Scan Survey Structure]
    Parse --> Extract[Extract Expressions]
    Extract --> Save[Save to Cache Table]
    Save --> Load
    Load --> Ready[Ready for Evaluation]
```

The system invalidates the cache whenever a user modifies a question, group, or survey setting through the editor.
Sources: [application/helpers/expressions/emcache/em_cache_helper.php:10-150](application/helpers/expressions/emcache/em_cache_helper.php#L10-L150)

## Logic Components Table

| Component | Responsibility | Relevant Files |
| :--- | :--- | :--- |
| **Relevance** | Controls question/group visibility (Branching). | `em_core_helper.php` |
| **Validation** | Checks data types and range constraints. | `em_core_helper.php` |
| **Tailoring** | Dynamic text replacement in labels/descriptions. | `ProxyExpressionManager.php` |
| **Equations** | Stores calculated values in the database. | `em_core_helper.php` |
| **Condition Designer** | UI for building logic scenarios. | `editor/README.md`, `useConditionDesigner.js` |

Sources: [application/helpers/expressions/em_core_helper.php](application/helpers/expressions/em_core_helper.php), [editor/README.md:180-210](editor/README.md#L180-L210)

## Data Update Pipeline

When expressions are updated in the editor, they pass through a deduplication pipeline to prevent concurrent write errors.

1.  The user edits a logic field in the `ConditionDesigner`.
2.  The `useBuffer` hook adds the change to the `OperationsBuffer`.
3.  The buffer merges multiple edits into a single `PATCH` request.
4.  `SurveyService.patchSurvey` sends the expressions to the backend.
5.  `ProxyExpressionManager` validates the syntax before committing to the database.

Sources: [editor/README.md:250-300](editor/README.md#L250-L300), [application/models/services/Proxy/ProxyExpressionManager.php:50-90](application/models/services/Proxy/ProxyExpressionManager.php#L50-L90)

## Summary

Expression Script & Logic integrates deep PHP parsing with modern React state management. The backend engine provides the "source of truth" for evaluation, while the frontend editor provides a transactional buffer for building these complex logic strings. Caching layers ensure that survey performance remains stable despite recursive evaluation of relevance and validation rules.
