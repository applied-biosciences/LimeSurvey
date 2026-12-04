---
title: "Quotas Management"
wiki_page_id: "page-quotas"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/models/Quota.php](application/models/Quota.php)
- [application/models/QuotaMember.php](application/models/QuotaMember.php)
- [application/models/QuotaLanguageSetting.php](application/models/QuotaLanguageSetting.php)
- [application/controllers/admin/QuotasController.php](application/controllers/admin/QuotasController.php)
- [application/helpers/admin/quota_helper.php](application/helpers/admin/quota_helper.php)
</details>

# Quotas Management

Quotas Management controls the limit of survey responses based on specific criteria defined by the survey administrator. It enforces restrictions on the number of respondents for particular categories (e.g., gender, age group) to ensure survey samples remain representative or within resource constraints.

The system monitors incoming responses and compares them against predefined limits. If a response matches a quota and the limit is reached, the system executes a specific action, such as terminating the survey for that respondent and displaying a customized message.

## Architecture and Data Model

The Quotas system uses a relational structure involving multiple models to define limits, criteria, and localized messages.

### Core Entities

*  **Quota**: The primary record defining the limit and the action taken when that limit is reached.
*  **QuotaMember**: Connects a Quota to specific question answers. It defines the criteria for the quota.
*  **QuotaLanguageSetting**: Stores localized strings for quota-related messages (name, message, URL).

### Entity Relationships

```mermaid
erDiagram
    Quota ||--o{ QuotaMember : "has members"
    Quota ||--o{ QuotaLanguageSetting : "has settings"
    Quota {
        int id PK
        int sid FK "Survey ID"
        string name
        int qlimit "Limit value"
        int action "0: Terminate, 1: Warn"
        int active "Boolean status"
        string autoload_url "Redirect URL"
    }
    QuotaMember {
        int id PK
        int quota_id FK
        int sid FK
        int gid FK "Question Group ID"
        int qid FK "Question ID"
        string code "Answer Code"
    }
    QuotaLanguageSetting {
        int quotals_id PK
        int quotals_quota_id FK
        string quotals_language
        string quotals_name
        string quotals_message
        string quotals_url
    }
```

Sources: [Quota.php](Quota.php), [QuotaMember.php](QuotaMember.php), [QuotaLanguageSetting.php](QuotaLanguageSetting.php)

## Quota Enforcement Logic

The system validates quotas during the survey submission process. It counts existing "Completed" or "Screened Out" responses that match the member criteria.

### Process Flow

1.  A respondent submits a survey page.
2.  The system identifies all active quotas associated with the survey ID (`sid`).
3.  For each active quota, the system checks if the respondent's answers match the `QuotaMember` requirements.
4.  The system calculates the current count of existing matches in the database.
5.  If the count is greater than or equal to the `qlimit`, the quota action triggers.

```mermaid
flowchart TD
    Start[Submit Response] --> GetActive[Fetch Active Quotas]
    GetActive --> Loop[Loop through Quotas]
    Loop --> Match{Criteria Match?}
    Match -- No --> Next[Next Quota]
    Match -- Yes --> CheckLimit{Limit Reached?}
    CheckLimit -- No --> Next
    CheckLimit -- Yes --> TriggerAction[Execute Quota Action]
    TriggerAction --> End[Redirect or Terminate]
    Next --> Loop
```

Sources: [Quota.php:120-150](Quota.php#L120-L150), [QuotasController.php](QuotasController.php)

## Key Data Fields

### Quota Model Attributes
The `Quota` model defines the operational parameters for a response limit.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `sid` | integer | The Survey ID the quota belongs to. |
| `qlimit` | integer | Maximum number of responses allowed for this criteria. |
| `action` | integer | Action on limit: 1 = Terminate survey with warning; 2 = Terminate and mark as quota failure. |
| `active` | integer | 1 if the quota is currently being enforced; 0 otherwise. |
| `autoload_url` | boolean | If true, redirects the user automatically to the URL in language settings. |

Sources: [Quota.php:20-60](Quota.php#L20-L60)

### QuotaMember Attributes
The `QuotaMember` model links the quota to specific question logic.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `quota_id` | integer | ID of the parent Quota record. |
| `qid` | integer | Question ID used for filtering. |
| `code` | string | The specific answer code (response) that triggers the quota. |

Sources: [QuotaMember.php:15-45](QuotaMember.php#L15-L45)

## Administrative Operations

The `QuotasController` handles the lifecycle of quotas through the administrative interface. 

### Actions and Methods

1.  **index**: Lists all quotas for a given survey.
2.  **newquota**: Provides the form to create a new limit and its initial language settings.
3.  **editquota**: Updates existing limits or actions.
4.  **deletequota**: Removes the quota and its associated members and settings.
5.  **newquotamember**: Adds a question/answer condition to an existing quota.

### Logic for Complex Quotas
Quotas can be complex (multi-criteria). If a quota has multiple `QuotaMember` records, the respondent must match **all** criteria for the quota to trigger (AND logic). 

Sources: [QuotasController.php](QuotasController.php), [quota_helper.php](quota_helper.php)

## Conclusion

Quotas Management provides a critical control layer for survey sampling. By integrating `Quota`, `QuotaMember`, and `QuotaLanguageSetting`, LimeSurvey ensures that response limits are enforced accurately across multiple languages while providing survey administrators with flexible redirection and termination options.
_Sources: [Quota.php](Quota.php), [QuotaMember.php](QuotaMember.php), [QuotasController.php](QuotasController.php), [QuotaLanguageSetting.php](QuotaLanguageSetting.php), [quota_helper.php](quota_helper.php)_
