---
title: "Operations Buffer & Data Persistence"
wiki_page_id: "page-buffered-pipeline"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/src/helpers/Buffer/OperationsBuffer.js](editor/src/helpers/Buffer/OperationsBuffer.js)
- [editor/src/helpers/Buffer/Operation.js](editor/src/helpers/Buffer/Operation.js)
- [editor/src/hooks/useBuffer.js](editor/src/hooks/useBuffer.js)
- [application/libraries/ObjectPatch/Patcher.php](application/libraries/ObjectPatch/Patcher.php)
- [application/controllers/admin/QuestionController.php](application/controllers/admin/QuestionController.php)
</details>

# Operations Buffer & Data Persistence

The Operations Buffer system manages local state changes within the LimeSurvey editor and facilitates their persistence to the server. It aggregates discrete user actions into a structured queue, allowing for optimized data transmission and incremental updates via a patching mechanism.

Sources: [editor/src/helpers/Buffer/OperationsBuffer.js](editor/src/helpers/Buffer/OperationsBuffer.js), [editor/src/hooks/useBuffer.js](editor/src/hooks/useBuffer.js)

## System Architecture

The architecture consists of a client-side buffering layer and a server-side patching engine. The client tracks changes to survey elements (questions, groups, attributes) as a sequence of `Operation` objects. These operations are stored in an `OperationsBuffer` before being dispatched to the server, where the `Patcher` library applies the changes to the underlying data models.

### Data Flow Overview

The following diagram illustrates how a user interaction is processed from the UI to the database:

```mermaid
graph TD
    UI[User Interface Action] --> Hook[useBuffer Hook]
    Hook --> Op[Create Operation Object]
    Op --> Buf[OperationsBuffer Store]
    Buf -- Send JSON Patches --> Controller[QuestionController]
    Controller --> Lib[ObjectPatch Patcher]
    Lib --> Model[ActiveRecord Model]
    Model --> DB[(Database)]
```

The client-side stores changes locally to allow for low-latency interactions while ensuring the server remains the ultimate source of truth.
Sources: [editor/src/helpers/Buffer/OperationsBuffer.js](editor/src/helpers/Buffer/OperationsBuffer.js), [application/libraries/ObjectPatch/Patcher.php](application/libraries/ObjectPatch/Patcher.php)

## Client-Side Components

### Operation Model
A single change is represented by the `Operation` class. Each operation defines what changed, where it changed, and the new value.

| Property | Description |
| :--- | :--- |
| `type` | The action type (e.g., update, create, delete). |
| `path` | The attribute path or field name being modified. |
| `value` | The data to be applied to the specific path. |
| `id` | Unique identifier for the operation. |

Sources: [editor/src/helpers/Buffer/Operation.js:1-15](editor/src/helpers/Buffer/Operation.js#L1-L15)

### Operations Buffer
The `OperationsBuffer` class acts as the central storage for pending changes. It provides methods to push new operations, clear the queue, and retrieve the current set of changes for serialization.

- **Pushing Changes**: When a user edits a field, the system generates an `Operation` and adds it to the internal array.
- **Clearing**: After a successful save request, the buffer is emptied to prevent duplicate applications of the same change.

Sources: [editor/src/helpers/Buffer/OperationsBuffer.js:10-45](editor/src/helpers/Buffer/OperationsBuffer.js#L10-L45)

### useBuffer Hook
The `useBuffer` React hook provides the interface between UI components and the buffering logic. It manages the "dirty" state of the editor, indicating if there are unsaved changes.

```mermaid
sequenceDiagram
    participant UI as Editor UI
    participant Hook as useBuffer
    participant Buf as OperationsBuffer
    UI->>Hook: updateField(name, value)
    Hook->>Buf: push(new Operation)
    Note over Hook: Set state isDirty = true
    UI->>Hook: commitChanges()
    Hook->>Buf: getOperations()
    Buf-->>Hook: OperationList
    Hook->>Server: POST /admin/question/save (OperationList)
```

Sources: [editor/src/hooks/useBuffer.js:20-60](editor/src/hooks/useBuffer.js#L20-L60)

## Server-Side Persistence

The server processes the incoming buffer using the `ObjectPatch` library. This allows the application to update specific fields without re-validating or re-saving the entire object.

### The Patcher Library
The `Patcher.php` library iterates through the received operations and applies them to a target object (usually a Yii ActiveRecord model). It validates the paths and values before committing them to the database.

- **Path Mapping**: Maps the operation path to model attributes.
- **Atomic Updates**: Ensures that either all patches in a buffer are applied, or none are, maintaining data integrity.

Sources: [application/libraries/ObjectPatch/Patcher.php:15-80](application/libraries/ObjectPatch/Patcher.php#L15-L80)

### QuestionController Integration
The `QuestionController` receives the patch request, instantiates the relevant model (e.g., `Question`), and invokes the `Patcher` to update the record.

```php
// application/controllers/admin/QuestionController.php
public function actionPatch($id) {
    $model = Question::model()->findByPk($id);
    $patches = $this->request->getPost('patches');
    $patcher = new \ObjectPatch\Patcher();
    $patcher->patch($model, $patches);
    $model->save();
}
```

Sources: [application/controllers/admin/QuestionController.php:110-130](application/controllers/admin/QuestionController.php#L110-L130)

## Summary
The Operations Buffer and Data Persistence system optimizes the LimeSurvey editor by decoupling UI updates from server communication. By using a patch-based approach, the application reduces bandwidth usage and minimizes database load while providing a responsive user experience. The `OperationsBuffer` manages the lifecycle of client-side changes, while the `Patcher` ensures these changes are safely and accurately applied to the server-side models.
