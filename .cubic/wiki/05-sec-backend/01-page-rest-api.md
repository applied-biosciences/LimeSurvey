---
title: "REST API v1"
wiki_page_id: "page-rest-api"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/libraries/Api/Rest/Endpoint.php](application/libraries/Api/Rest/Endpoint.php)
- [application/libraries/Api/Rest/V1/RestRendererV1.php](application/libraries/Api/Rest/V1/RestRendererV1.php)
- [application/controllers/RestController.php](application/controllers/RestController.php)
- [application/libraries/Api/Rest/Resource.php](application/libraries/Api/Rest/Resource.php)
- [application/libraries/Api/Rest/Request.php](application/libraries/Api/Rest/Request.php)
</details>

# REST API v1

REST API v1 provides a standardized interface for interacting with LimeSurvey resources via HTTP. This system allows external applications to perform CRUD (Create, Read, Update, Delete) operations on data entities like surveys and participants. 

The architecture separates request handling, business logic execution, and response formatting into distinct layers. This separation ensures that the API is maintainable and supports versioning through dedicated renderers.

## API Architecture and Request Flow

The API request lifecycle begins at the `RestController`. This controller acts as the central entry point for all RESTful communication.

### Request Handling Logic

`RestController` identifies the requested resource and version from the URL. It validates the HTTP method and authenticates the user before proceeding. If authentication fails, the controller returns a 401 Unauthorized response.

```mermaid
sequenceDiagram
    participant Client as "Client Application"
    participant RC as "RestController"
    participant Res as "Resource Object"
    participant EP as "Endpoint"
    participant Rend as "RestRendererV1"

    Client->>RC: HTTP GET /survey/1
    RC->>RC: Authenticate User
    RC->>Res: Initialize(survey)
    Res->>EP: Match Route
    EP->>EP: Execute Handler
    EP-->>RC: Return Data
    RC->>Rend: Render(data)
    Rend-->>Client: 200 OK (JSON)
```

The diagram shows the synchronous flow from the initial HTTP request to the final rendered output.
Sources: [application/controllers/RestController.php](application/controllers/RestController.php), [application/libraries/Api/Rest/V1/RestRendererV1.php](application/libraries/Api/Rest/V1/RestRendererV1.php)

## Core Components

### The Endpoint Class
The `Endpoint` class defines the specific logic for an API action. Each endpoint contains metadata regarding its route, supported HTTP methods, and required parameters.

| Property | Type | Description |
| :--- | :--- | :--- |
| `method` | String | The HTTP verb (GET, POST, PUT, DELETE). |
| `route` | String | The URI pattern for the endpoint. |
| `handler` | Callable | The function executed when the route matches. |
| `params` | Array | Requirements and types for input parameters. |

The `Endpoint` object executes the business logic and returns raw data to the controller.
Sources: [application/libraries/Api/Rest/Endpoint.php:10-50](application/libraries/Api/Rest/Endpoint.php#L10-L50)

### Resource Definitions
Resources represent LimeSurvey entities. A resource class groups related endpoints. For example, a Survey resource contains endpoints for listing, viewing, and updating surveys.
Sources: [application/libraries/Api/Rest/Resource.php](application/libraries/Api/Rest/Resource.php)

## Data Rendering and Versioning

The rendering layer transforms internal PHP data structures into a specific output format required by the API version.

### RestRendererV1
`RestRendererV1` implements version-specific formatting logic. It ensures that the output conforms to the v1 specification, primarily producing JSON responses. 

The renderer performs the following tasks:
1.  Wraps data in a standard response envelope.
2.  Sets appropriate HTTP status codes.
3.  Handles error formatting for API exceptions.

### Response Structure
Standard v1 responses follow a consistent JSON structure. This consistency allows clients to implement predictable parsing logic.

```json
{
  "status": "success",
  "data": {
    "id": 1,
    "name": "Employee Satisfaction Survey"
  },
  "errors": []
}
```

Sources: [application/libraries/Api/Rest/V1/RestRendererV1.php:20-80](application/libraries/Api/Rest/V1/RestRendererV1.php#L20-L80)

## Implementation Procedure

To add a new feature to the REST API v1, follow these steps:

1.  Identify the relevant resource class or create a new one in `application/libraries/Api/Rest/V1/Resources/`.
2.  Define a new `Endpoint` object within the resource.
3.  Assign an HTTP method and a unique route to the endpoint.
4.  Implement the handler method to perform the necessary database or logic operations.
5.  Return an array or object from the handler; the `RestRendererV1` will convert this to the final format.

## Error Handling

The system manages errors through a centralized exception mechanism. When a resource or endpoint throws an exception, the `RestController` catches it and passes the details to the renderer. 

`RestRendererV1` maps internal exception types to HTTP status codes:
-  `NotFoundException` results in a 404 code.
-  `ValidationException` results in a 400 code.
-  `UnauthorizedException` results in a 401 code.

Sources: [application/controllers/RestController.php](application/controllers/RestController.php), [application/libraries/Api/Rest/V1/RestRendererV1.php](application/libraries/Api/Rest/V1/RestRendererV1.php)

## Summary

REST API v1 serves as a robust bridge between external tools and LimeSurvey's internal data. By utilizing a modular architecture of Controllers, Resources, Endpoints, and versioned Renderers, the system provides a predictable and scalable environment for survey management and data retrieval. This design ensures that logic changes do not inadvertently break the API's contract with existing clients.
