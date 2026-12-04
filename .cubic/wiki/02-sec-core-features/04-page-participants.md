---
title: "Tokens & Participants"
wiki_page_id: "page-participants"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Token.php](application/models/Token.php)
- [application/models/Participant.php](application/models/Participant.php)
- [application/controllers/admin/tokens.php](application/controllers/admin/tokens.php)
- [application/models/ParticipantShare.php](application/models/ParticipantShare.php)
- [application/models/ParticipantAttributeName.php](application/models/ParticipantAttributeName.php)
</details>

# Tokens & Participants

The Tokens and Participants systems manage survey invitation access and central participant data. Tokens provide restricted access to specific surveys, while the Participant system maintains a global database of potential respondents across multiple surveys.

The system ensures that survey administrators can track response statuses, manage email invitations, and share participant information with other users. Tokens are survey-specific entries that link a unique access code to participant details, whereas Participants represent unique global entities identified by a `participant_id`.

## Participant Management

The Participant model manages the central database of individuals. It stores core identifying information and handles the relationship between global participants and survey-specific tokens.

### Data Model and Relationships
Participants are identified by a unique `participant_id`. They contain fields for personal details, language preferences, and a "blacklisted" status that prevents survey invitations.

```mermaid
erDiagram
    PARTICIPANT ||--o{ TOKEN : "links to"
    PARTICIPANT ||--o{ PARTICIPANT_SHARE : "shared via"
    PARTICIPANT ||--o{ PARTICIPANT_ATTRIBUTE : "has extra"
    PARTICIPANT {
        string participant_id PK
        string firstname
        string lastname
        string email
        string language
        string blacklisted
        string owner_id
    }
    TOKEN {
        int tid PK
        string token
        string participant_id FK
        string completed
    }
```

*The diagram shows how a global participant entity maps to survey-specific tokens and sharing permissions.*
Sources: [application/models/Participant.php](application/models/Participant.php), [application/models/Token.php](application/models/Token.php)

### Core Attributes
Participants support dynamic attributes through the `ParticipantAttributeName` model. This allows administrators to define custom data fields (e.g., "Department" or "Region") that are not part of the hardcoded schema.
Sources: [application/models/ParticipantAttributeName.php](application/models/ParticipantAttributeName.php)

## Token System

The Token system controls survey access. When a survey is set to restricted mode, the system requires a valid entry in the survey-specific token table to allow a response.

### Token Behavior and Validation
The `Token` model represents an entry in a survey's participant table. It tracks whether an invitation was sent, reminders sent, and the completion status of the respondent.

| Field | Description |
| :--- | :--- |
| `token` | Unique alphanumeric string used for survey access. |
| `participant_id` | Foreign key linking the token back to the global participant database. |
| `completed` | Date/time stamp or 'N' indicating survey completion status. |
| `usesleft` | Integer defining how many times the token can still be used. |
| `validfrom` / `validuntil` | Date range constraints for survey access. |

Sources: [application/models/Token.php:30-100](application/models/Token.php#L30-L100)

### Token Logic Flow
When a user attempts to access a survey, the system validates the token against several criteria:

```mermaid
flowchart TD
    A[User enters Token] --> B{Token exists?}
    B -- No --> C[Access Denied]
    B -- Yes --> D{Uses left > 0?}
    D -- No --> C
    D -- Yes --> E{Within Date Range?}
    E -- No --> C
    E -- Yes --> F[Allow Survey Access]
```

*The flow demonstrates the multi-step validation logic for survey tokens.*
Sources: [application/models/Token.php:120-150](application/models/Token.php#L120-L150)

## Administrative Actions

The `Tokens` controller provides the administrative interface for managing survey access lists. It handles importing, exporting, and mass-mailing functions.

### Key Controller Functions
- **index**: Displays the list of tokens for a specific survey.
- **add**: Creates a new token entry manually.
- **import**: Processes CSV or LDAP sources to populate the token table.
- **email**: Manages the transmission of invitation and reminder emails to participants.
- **bounce**: Handles undeliverable email notifications.

Sources: [application/controllers/admin/tokens.php:50-200](application/controllers/admin/tokens.php#L50-L200)

## Participant Sharing and Permissions

The system allows participants to be shared between different administrative users through the `ParticipantShare` model.

### Sharing Logic
A participant has an owner (`owner_id`). To allow another user to see or use a participant in their surveys, a record must be created in the `participant_shares` table.

- **Private**: Only the owner can view or use the participant.
- **Shared**: The participant appears in the shared pool for authorized users.
- **Global**: Depending on configuration, some participants may be visible to all admins.

Sources: [application/models/ParticipantShare.php](application/models/ParticipantShare.php), [application/models/Participant.php:150-180](application/models/Participant.php#L150-L180)

## Summary

The relationship between Tokens and Participants is central to LimeSurvey's respondent management. While the Participant system acts as a CRM for respondent data, the Token system applies that data to specific survey instances, enforcing access controls and tracking respondent progress. The administration is handled via a dedicated controller that coordinates database operations with external communication tools like email.
