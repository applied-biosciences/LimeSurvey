---
title: "Participants, Tokens & Invitations"
wiki_page_id: "page-participants"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
- [assets/packages/ckeditor/lang/en-ca.js](assets/packages/ckeditor/lang/en-ca.js)
- [assets/packages/ckeditor/lang/en-au.js](assets/packages/ckeditor/lang/en-au.js)
</details>

# Participants, Tokens & Invitations

The Participants, Tokens & Invitations system manages survey access, respondent identification, and the delivery of survey requests. Within the LimeSurvey Editor SPA (Single Page Application), this functionality is primarily encapsulated in the `SharingPanel` and its associated state management logic. The system controls who can take a survey, tracks their completion status via tokens, and facilitates communication through automated invitations.

Sources: [editor/README.md](editor/README.md)

## ## Sharing Architecture

The system operates as part of a single-page application built with React, which is embedded into the LimeSurvey PHP backend. It leverages a REST v2 API for data persistence and a universal state store for client-side management.

### ### The SharingPanel Component
The `SharingPanel` is a top-level page component responsible for the Participant and publication management UI. It handles the interface for adding participants, generating tokens, and configuring publication settings.

Sources: [editor/README.md:91-105](editor/README.md#L91-L105)

### ### State Management & Store
The application uses **TanStack React Query v5** as its universal state store. This store manages both server-side data (Participants, Tokens) and client-side UI state.

| State Key | Description |
| :--- | :--- |
| `STATES.AUTH` | Stores JWT tokens and user identification for authorized API calls. |
| `STATES.USER_PERMISSIONS` | Contains permission objects like `hasResponsesReadPermission`. |
| `STATES.BUFFER` | Queues pending unsaved participant or sharing operations. |

Sources: [editor/README.md:144-150](editor/README.md#L144-L150), [editor/README.md:183-200](editor/README.md#L183-L200)

## ## Access Control & Permissions

Participation management is strictly governed by user permissions fetched during the authentication phase. These permissions determine the visibility and editability of participant lists and invitation settings.

### ### Permissions Hierarchy
Permissions are derived from the `UserService` and stored globally. The system checks specific flags before allowing access to participant-related data.

| Permission Flag | Functional Impact |
| :--- | :--- |
| `hasResponsesReadPermission` | Allows viewing participant response status and token data. |
| `hasResponsesUpdatePermission` | Allows modifying participant records and token values. |
| `hasSurveyUpdatePermission` | Allows changing survey publication and sharing settings. |

Sources: [editor/README.md:120-125](editor/README.md#L120-L125)

## ## Data Flow for Participant Updates

Updates to participants or sharing settings are handled through an **Operations Buffer**. This ensures that multiple edits are batched into a single request to optimize network performance and maintain data integrity.

```mermaid
flowchart TD
    UI[User Edits Participant/Token] --> AddBuf[addToBuffer]
    AddBuf --> Val[Joi Schema Validation]
    Val --> Cache[Write to STATES.BUFFER Cache]
    Cache --> Patch[surveyPatch Debounce - 1s]
    Patch --> API[PATCH /survey/:id via RestClient]
    API --> Res[Update UI with Results]
    Res --> Clear[clearBuffer]
```

The diagram shows the pipeline where participant modifications are validated against a schema before being queued and flushed to the REST API.

Sources: [editor/README.md:273-305](editor/README.md#L273-L305)

## ## Invitation & Communication Logic

Communication with participants is managed through localized templates. The editor supports multiple languages to ensure invitations are delivered in the respondent's preferred tongue.

### ### Internationalization (i18n)
The system uses `i18next` to manage labels and messages for invitations. Language files (e.g., `en.js`, `en-gb.js`) provide the localized strings for headers, buttons, and error messages within the participant management interface.

| Category | Typical Labels |
| :--- | :--- |
| Common | "URL", "Protocol", "Upload", "Email Address" |
| Status | "Not set", "Invalid Value", "Required" |
| Interaction | "Confirm", "Cancel", "Save", "Delete" |

Sources: [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js), [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)

### ### Email Integration
While the frontend handles the UI for invitations, the `RestClient` centralizes auth headers required to trigger email delivery via the backend services. All image uploads for email templates are processed through the `FileService`.

Sources: [editor/README.md:107-118](editor/README.md#L107-L118)

## ## Summary

The Participants, Tokens & Invitations system provides a centralized interface for managing survey outreach. By combining React Query for state management with an asynchronous operations buffer, the system ensures a responsive experience for administrators managing large respondent pools. Access is secured through a granular permissions model that integrates the frontend SPA with the underlying PHP authorization logic.
