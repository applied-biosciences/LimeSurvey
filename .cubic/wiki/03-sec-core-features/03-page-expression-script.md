---
title: "Expression Script & Conditional Logic"
wiki_page_id: "page-expression-script"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/helpers/expressions/em_core_helper.php](application/helpers/expressions/em_core_helper.php)
- [application/libraries/Api/Rest/V1/SchemaFactoryExpressionScriptValidation.php](application/libraries/Api/Rest/V1/SchemaFactoryExpressionScriptValidation.php)
- [editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js](editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js)
- [editor/README.md](editor/README.md)
- [editor/src/hooks/useConditionDesigner.js](editor/src/hooks/useConditionDesigner.js)
</details>

# Expression Script & Conditional Logic

The Expression Script system enables dynamic survey behavior by evaluating logic, calculating equations, and managing visibility (relevance) of survey elements. It bridges the gap between the PHP-based Expression Manager (EM) core and the React-based survey editor.

## Architecture and Data Flow

The system operates across three distinct layers: the backend PHP core for evaluation, the REST API for validation, and the frontend React components for user interaction.

```mermaid
flowchart TD
    subgraph Frontend[React Editor SPA]
        UI[Condition Designer UI] --> Hook[useConditionDesigner]
        Hook --> Comp[ExpressionScript Component]
        Comp --> Buffer[Operations Buffer]
    end

    subgraph API[REST V2 API]
        Buffer --> Valid[ExpressionScript Validation]
    end

    subgraph Backend[PHP Backend]
        Valid --> EMCore[EM Core Helper]
        EMCore --> Process[Tokenize & Evaluate]
    end
```

This diagram represents the flow of logic from the user interface through validation to the core processing engine.
Sources: [editor/README.md](editor/README.md), [editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js](editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js)

## Expression Script Component

The `ExpressionScript` component provides the interface for writing and editing logic. It uses CodeMirror to provide a rich text editing experience, allowing users to input complex strings that define survey relevance and equations.

### Key Functional Aspects
- **CodeMirror Integration**: The component initializes a CodeMirror instance to handle user input with features like syntax highlighting and change tracking.
- **Error Handling**: The UI displays syntax errors or logic warnings returned from the validation layer, marking specific lines or blocks where expressions fail.
- **State Management**: It interfaces with the `useConditionDesigner` hook to sync the current script with the broader survey scenario.

Sources: [editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js:14-118](editor/src/components/ConditionDesigner/ExpressionScript/ExpressionScript.js#L14-L118)

## Logic Validation Schema

The REST API validates Expression Scripts using a structured schema. This ensures that scripts are syntactically correct and references to survey variables are valid before they are saved to the database.

| Field | Type | Description |
| :--- | :--- | :--- |
| `relevance` | String | The logic string determining visibility (e.g., `q1.NAOK == "Y"`). |
| `equation` | String | Calculations or assignments performed by the script. |
| `valid` | Boolean | Flag indicating if the script passed the EM parser. |
| `errors` | Array | Detailed messages explaining validation failures. |

Sources: [application/libraries/Api/Rest/V1/SchemaFactoryExpressionScriptValidation.php:21-72](application/libraries/Api/Rest/V1/SchemaFactoryExpressionScriptValidation.php#L21-L72)

## Backend Processing (EM Core)

The `em_core_helper.php` file contains the primary logic for the Expression Manager. It performs heavy-lifting tasks such as tokenization, substitution, and evaluation of expressions within the survey context.

### Core Responsibilities
1. **Tokenization**: Breaking down raw strings into variables, operators, and functions.
2. **Variable Substitution**: Replacing placeholders (like `{INSERTANS:1234X5X6}`) with live respondent data.
3. **Relevance Evaluation**: Determining if a question or group should be displayed based on previous answers.

```mermaid
sequenceDiagram
    participant API as REST API
    participant EM as EM Core Helper
    participant Parser as Logic Parser

    API->>EM: Validate(expressionString)
    EM->>Parser: Tokenize string
    Parser-->>EM: Array of Tokens
    EM->>Parser: Evaluate logic
    Parser-->>EM: Result (True/False/Error)
    EM-->>API: Validation Response (JSON)
```

This sequence shows how the backend validates a logic string sent from the editor API.
Sources: [application/helpers/expressions/em_core_helper.php](application/helpers/expressions/em_core_helper.php)

## Condition Designer and Scenarios

Conditional logic is organized into "Scenarios" through the `useConditionDesigner` hook. This hook manages the lifecycle of conditions and ensures that changes are queued into the frontend `OperationsBuffer`.

### Condition Lifecycle
- **Add Condition**: Appends a new logical requirement to a specific scenario.
- **Assembly**: Combines multiple conditions into a single Expression Script string using logical operators (e.g., AND/OR).
- **Syncing**: Updates the parent question or group attributes (`relevance`) based on the assembled script.

Sources: [editor/src/hooks/useConditionDesigner.js](editor/src/hooks/useConditionDesigner.js), [editor/README.md](editor/README.md)

## Summary
The Expression Script system allows for sophisticated survey branching and calculations. It relies on a React-based editor for user input, a structured API schema for validation, and a robust PHP helper engine to execute logic during survey runtime. This multi-layered approach ensures that complex conditional logic remains performant and error-free.
