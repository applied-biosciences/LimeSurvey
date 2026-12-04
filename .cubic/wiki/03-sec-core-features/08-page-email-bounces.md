---
title: "Email Templates & Bounce Processing"
wiki_page_id: "page-email-bounces"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/admin/EmailTemplates.php](application/controllers/admin/EmailTemplates.php)
- [application/controllers/FailedEmailController.php](application/controllers/FailedEmailController.php)
- [application/models/FailedEmail.php](application/models/FailedEmail.php)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
- [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)
</details>

# Email Templates & Bounce Processing

The Email Templates and Bounce Processing system manages all survey-related outgoing communications and tracks delivery failures. It enables administrators to define localized templates for invitations, reminders, and confirmations while providing a mechanism to handle non-delivery reports (NDRs) automatically.

The system consists of administrative controllers for template management, specialized controllers for processing failed delivery notifications, and data models to persist failure logs.

## Email Template Management

The `EmailTemplates` controller manages the lifecycle of survey email templates. Administrators use this interface to create and modify content for different survey stages. The system relies on the CKEditor package to provide a rich-text editing environment for these templates.

### Template Components
Each email template contains standard fields for addressing and content. The localized interface defines these components as follows:

| Field | Description | Localization Key |
| :--- | :--- | :--- |
| Email Address | The recipient's destination address. | `emailAddress` |
| Email Subject | The summary line for the invitation or reminder. | `emailSubject` |
| Message Body | The primary content of the email communication. | `emailBody` |

Sources: [application/controllers/admin/EmailTemplates.php](application/controllers/admin/EmailTemplates.php), [assets/packages/ckeditor/lang/en.js:388-390](assets/packages/ckeditor/lang/en.js#L388-L390)

### Editor Integration
The template system integrates CKEditor to allow HTML formatting. The editor properties include link management, image insertion, and template-specific configuration.

```mermaid
flowchart TD
    Admin[Administrator] -->|Access UI| ETC[EmailTemplates Controller]
    ETC -->|Load Assets| CK[CKEditor Package]
    CK -->|Fetch Lang| Lang[Language Files /en.js/]
    CK -->|Render| UI[Rich Text Interface]
    UI -->|Save Content| DB[(Database)]
```

The diagram shows the interaction between the administrative controller, the CKEditor assets, and the localization files during template editing.
Sources: [assets/packages/ckeditor/lang/en.js:1-10](assets/packages/ckeditor/lang/en.js#L1-L10), [application/controllers/admin/EmailTemplates.php](application/controllers/admin/EmailTemplates.php)

## Bounce Processing Logic

Bounce processing identifies and logs emails that fail to reach their destination. The `FailedEmailController` acts as the primary endpoint for processing these failures, often triggered by mailbox provider callbacks or internal mailer reports.

### Failure Tracking
The `FailedEmail` model defines the structure for logging non-delivery events. It captures essential metadata to allow survey administrators to prune invalid contacts from their token lists.

| Attribute | Purpose |
| :--- | :--- |
| `survey_id` | Identifies which survey the failed email belonged to. |
| `recipient_email` | The address that caused the bounce. |
| `error_code` | The specific SMTP or system error code. |
| `timestamp` | When the failure was recorded. |

Sources: [application/models/FailedEmail.php](application/models/FailedEmail.php), [application/controllers/FailedEmailController.php](application/controllers/FailedEmailController.php)

### Bounce Workflow
When an email delivery fails, the system executes a sequence to update the failure logs.

```mermaid
sequenceDiagram
    participant MTA as Mail Server
    participant FEC as FailedEmailController
    participant FEM as FailedEmail Model
    participant DB as Database

    MTA->>FEC: POST /failedemail/report
    activate FEC
    FEC->>FEM: Create failure record
    activate FEM
    FEM->>DB: INSERT INTO failed_emails
    DB-->>FEM: Success
    deactivate FEM
    FEC-->>MTA: 200 OK
    deactivate FEC
```

This diagram illustrates the flow from a Mail Transfer Agent (MTA) reporting a failure to the permanent storage of that record in the LimeSurvey database.
Sources: [application/controllers/FailedEmailController.php](application/controllers/FailedEmailController.php), [application/models/FailedEmail.php](application/models/FailedEmail.php)

## System Architecture

The interaction between templates and bounce processing ensures that survey communication remains efficient. The controllers bridge the gap between user-defined content and automated delivery feedback.

### Key Classes and Roles

- **EmailTemplates Controller**: Handles the CRUD operations for survey invitation and reminder templates.
- **FailedEmailController**: Processes incoming error reports and manages the failed email queue.
- **FailedEmail Model**: Provides the interface for the `failed_emails` database table.
- **CKEditor Assets**: Provides the frontend editor logic and localization strings for the template UI.

Sources: [application/controllers/admin/EmailTemplates.php](application/controllers/admin/EmailTemplates.php), [application/controllers/FailedEmailController.php](application/controllers/FailedEmailController.php), [application/models/FailedEmail.php](application/models/FailedEmail.php), [assets/packages/ckeditor/lang/en-gb.js](assets/packages/ckeditor/lang/en-gb.js)

## Conclusion

The Email Templates & Bounce Processing system provides a robust framework for managing survey communications. By combining localized rich-text editing through CKEditor with an automated feedback loop for failed deliveries, LimeSurvey ensures that administrators can maintain clean participant lists and high-quality outreach. Tracking these failures via the `FailedEmail` model allows for data-driven cleanup of survey tokens and improves overall survey deliverability rates.
