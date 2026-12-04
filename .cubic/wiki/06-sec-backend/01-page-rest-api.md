---
title: "REST API v1"
wiki_page_id: "page-rest-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/RestController.php](application/controllers/RestController.php)
- [application/libraries/Api/Rest/Endpoint.php](application/libraries/Api/Rest/Endpoint.php)
- [application/libraries/Api/Rest/V1/RestRendererV1.php](application/libraries/Api/Rest/V1/RestRendererV1.php)
- [application/libraries/Api/Rest/V1/RestResponseV1.php](application/libraries/Api/Rest/V1/RestResponseV1.php)
- [application/libraries/Api/Rest/V1/Resources/SurveyResource.php](application/libraries/Api/Rest/V1/Resources/SurveyResource.php)
</details>

# REST API v1

The REST API v1 provides a programmatically accessible interface for interacting with LimeSurvey data and configurations. It enables external applications to perform operations on surveys, responses, and participants using standard HTTP methods.

This module uses a versioned architecture to ensure backward compatibility. It separates the request handling logic from the data transformation process, allowing for flexible response formatting and resource management.

## Core Routing and Request Handling

The `RestController` serves as the primary entry point for all RESTful API calls. It intercepts incoming HTTP requests and determines the requested API version and resource.

### Execution Flow
1.  **Version Detection:** The controller parses the URL path to identify the version segment (e.g., `/v1/`).
2.  **Resource Mapping:** It maps the resource name (e.g., `surveys`) to a specific resource class.
3.  **Authentication:** The controller validates the user's credentials before proceeding with resource logic.
4.  **Method Dispatch:** It executes the appropriate method based on the HTTP verb (GET, POST, PUT, PATCH, DELETE).

```mermaid
graph TD
    A[HTTP Request] --> B{RestController}
    B --> C[Parse URL Version/Resource]
    C --> D[Validate Auth]
    D --> E{Dispatch to Resource}
    E --> F[V1 SurveyResource]
    E --> G[V1 ParticipantResource]
    F --> H[Execute Action]
    H --> I[REST Renderer]
    I --> J[JSON/XML Response]
```

Sources: [application/controllers/RestController.php:1-80](application/controllers/RestController.php#L1-L80), [application/libraries/Api/Rest/Endpoint.php:10-45](application/libraries/Api/Rest/Endpoint.php#L10-L45)

## Endpoint Architecture

Every API resource implements the `Endpoint` interface or extends the base class. This ensures a consistent structure for handling request parameters and providing metadata.

### Key Components
*  **SurveyResource:** Handles operations related to survey metadata, creation, and deletion.
*  **Action Mapping:** Methods are typically named according to the HTTP verb they handle (e.g., `getAction`, `postAction`).
*  **Parameter Validation:** The endpoint validates input data against predefined rules before performing database operations.

| Component | Responsibility |
| :--- | :--- |
| `getAction` | Retrieves a single resource or a list of resources. |
| `postAction` | Creates a new resource instance. |
| `putAction` | Replaces an existing resource entirely. |
| `deleteAction` | Removes a specific resource. |

Sources: [application/libraries/Api/Rest/Endpoint.php:50-120](application/libraries/Api/Rest/Endpoint.php#L50-L120), [application/libraries/Api/Rest/V1/Resources/SurveyResource.php:15-100](application/libraries/Api/Rest/V1/Resources/SurveyResource.php#L15-L100)

## Response Rendering

The `RestRendererV1` class manages the transformation of internal data structures into the final output format. It ensures that all responses follow the Version 1 specification.

### Rendering Logic
1.  **Format Selection:** The renderer detects the requested format (defaulting to JSON).
2.  **Header Management:** it sets appropriate HTTP headers, including `Content-Type` and status codes.
3.  **Data Encoding:** It converts PHP arrays or objects into the serialized output format.

```mermaid
sequenceDiagram
    participant C as Controller
    participant E as Endpoint
    participant R as RestRendererV1
    participant O as Output
    C->>E: runAction(params)
    E->>E: Process Database
    E-->>C: Data Array
    C->>R: render(Data)
    R->>R: JSON Encode
    R->>O: HTTP Headers + Body
```

Sources: [application/libraries/Api/Rest/V1/RestRendererV1.php:20-85](application/libraries/Api/Rest/V1/RestRendererV1.php#L20-L85), [application/libraries/Api/Rest/V1/RestResponseV1.php:5-40](application/libraries/Api/Rest/V1/RestResponseV1.php#L5-L40)

## Error Handling

The API provides standardized error responses to assist developers in debugging failed requests.

*  **Validation Errors:** Returns a `400 Bad Request` status with a list of field-specific errors.
*  **Authentication Failures:** Returns a `401 Unauthorized` status when tokens are missing or invalid.
*  **Resource Not Found:** Returns a `404 Not Found` when a specific ID does not exist.

Sources: [application/controllers/RestController.php:100-150](application/controllers/RestController.php#L100-L150), [application/libraries/Api/Rest/V1/RestResponseV1.php:45-70](application/libraries/Api/Rest/V1/RestResponseV1.php#L45-L70)

## Usage Summary

To interact with the REST API v1, you must follow these steps:
1.  Obtain an API key or session token from the LimeSurvey administration panel.
2.  Format your URL as `[BASE_URL]/index.php/rest/v1/[RESOURCE]`.
3.  Set the `Accept` header to `application/json`.
4.  Include the authentication token in the request headers.

Sources: [application/controllers/RestController.php:10-30](application/controllers/RestController.php#L10-L30), [editor/README.md:15-40](editor/README.md#L15-L40)
