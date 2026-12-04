---
title: "Security, Privacy & GDPR"
wiki_page_id: "page-security"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SECURITY.md](SECURITY.md)
- [editor/README.md](editor/README.md)
- [application/models/services/IpAddressAnonymizer.php](application/models/services/IpAddressAnonymizer.php)
- [application/core/LSYii_HtmlPurifier.php](application/core/LSYii_HtmlPurifier.php)
- [application/core/LSYii_Validators.php](application/core/LSYii_Validators.php)
</details>

# Security, Privacy & GDPR

Security and privacy management within LimeSurvey encompasses vulnerability disclosure policies, server-side data sanitization, and compliance-driven features like IP address anonymization. This system protects survey data and ensures that administrators and participants interact with a secure environment.

Sources: [SECURITY.md](SECURITY.md), [editor/README.md](editor/README.md)

## Vulnerability Management and Disclosure

LimeSurvey implements a coordinated disclosure policy to manage security risks. Researchers and community members report vulnerabilities through specific channels based on the edition in use.

### Reporting Channels
- **Cloud/Website Issues:** Reports are directed to `support@limesurvey.org`.
- **Community Edition (CE):** Suspected vulnerabilities are reported via the official bug tracker with the severity set to "security".

Sources: [SECURITY.md:5-15](SECURITY.md#L5-L15)

### Response and Remediation
The development team follows a structured timeline for managing confirmed reports:
1. **Acknowledgement:** LimeSurvey responds within 48 hours.
2. **Triage:** The team assesses severity using the Common Vulnerability Scoring System (CVSS).
3. **Remediation:** Fixes for high-severity issues are typically released within a few days.
4. **Disclosure:** Fixes are publicized via security advisories after release or within 90 days.

Sources: [SECURITY.md:21-29](SECURITY.md#L21-L29)

```mermaid
flowchart TD
    A[Vulnerability Discovered] --> B{LimeSurvey Edition?}
    B -- "Cloud/Web" --> C[Email support@limesurvey.org]
    B -- "CE" --> D[Report on bugs.limesurvey.org]
    C --> E[Internal Triage]
    D --> E
    E --> F[Severity Assessment CVSS]
    F --> G[Remediation Fix Development]
    G --> H[Security Advisory Public Disclosure]
```

The diagram shows the lifecycle of a reported vulnerability from discovery to public disclosure.
Sources: [SECURITY.md:5-30](SECURITY.md#L5-L30)

## HTML Sanitization and XSS Prevention

LimeSurvey prevents Cross-Site Scripting (XSS) by using a server-side sanitization boundary. While client-side editors may perform initial filtering, the primary security boundary is enforced on the server.

### Server-Side Sanitization
The application uses the `HTMLPurifier` library to sanitize all admin-authored HTML, including question text, survey policies, and email templates. This process occurs during the record-saving operation through a Yii model validator.

Sources: [SECURITY.md:65-72](SECURITY.md#L65-L72), [application/core/LSYii_HtmlPurifier.php](application/core/LSYii_HtmlPurifier.php)

### Trust Boundaries
- **Standard Users:** All HTML input is passed through `HTMLPurifier` to remove malicious scripts.
- **Superadmins:** These users are intentionally exempt from the filter to allow for unrestricted script authoring, as they already possess full system capabilities by design.

Sources: [SECURITY.md:73-77](SECURITY.md#L73-L77)

```mermaid
flowchart TD
    A[Admin Input HTML] --> B{User Role?}
    B -- "Standard User" --> C[HTMLPurifier Sanitization]
    B -- "Superadmin" --> D[Bypass Filter]
    C --> E[Store in Database]
    D --> E
    E --> F[Rendered to Participant]
```

The diagram illustrates the flow of HTML input through the server-side security boundary.
Sources: [SECURITY.md:65-77](SECURITY.md#L65-L77)

## Privacy and Anonymization

To support GDPR compliance, LimeSurvey provides mechanisms to handle personal data sensitively, particularly IP addresses of survey respondents.

### IP Address Anonymizer
The `IpAddressAnonymizer` service masks respondent IP addresses before they are stored in the database. This ensures that survey results cannot be easily linked back to specific individuals through network metadata.

Sources: [application/models/services/IpAddressAnonymizer.php](application/models/services/IpAddressAnonymizer.php)

| Component | Function |
| :--- | :--- |
| `IpAddressAnonymizer` | Redacts segments of IPv4 or IPv6 addresses. |
| `LSYii_Validators` | Validates data formats before processing. |
| `ComfortUpdate` | Provides Software Bill of Materials (SBOM) for vulnerability assessment. |

Sources: [SECURITY.md:41-45](SECURITY.md#L41-L45), [application/models/services/IpAddressAnonymizer.php](application/models/services/IpAddressAnonymizer.php)

## Frontend Security Architecture

The React-based editor implements security through a structured permission system and token-based authentication.

### Authentication and Authorization
- **JWT Handling:** The `useAuth` hook manages JSON Web Tokens, initializing from cookies and handling automatic refreshes.
- **Permissions Provider:** Fetches user permissions and exposes flags like `hasSurveyUpdatePermission` to restrict UI actions based on roles.
- **REST Client:** Centralizes authentication headers for all API communication.

Sources: [editor/README.md:165-175](editor/README.md#L165-L175), [editor/README.md:265-270](editor/README.md#L265-L270)

### Data Integrity
The `OperationsBuffer` uses the `Joi` library for schema validation. Every operation is validated before it is queued for the server to ensure that only well-formed data is submitted via PATCH requests.

Sources: [editor/README.md:38-40](editor/README.md#L38-L40), [editor/README.md:320-325](editor/README.md#L320-L325)

```mermaid
sequenceDiagram
    participant User as User
    participant App as React Frontend
    participant API as REST API
    User->>App: Edit Survey Data
    App->>App: Validate with Joi Schema
    App->>App: Add to Operations Buffer
    App->>API: PATCH /survey/:id (JWT Auth)
    API->>API: LSYii_Validators Check
    API->>API: HTMLPurifier Sanitization
    API-->>App: Response (Status/Errors)
```

The sequence diagram details the multi-layered validation and sanitization process for survey updates.
Sources: [editor/README.md:295-315](editor/README.md#L295-L315), [SECURITY.md:65-72](SECURITY.md#L65-L72)

## Third-Party Component Security

LimeSurvey monitors bundled third-party libraries for known vulnerabilities. The current build includes CKEditor 4.22.1. While automated scanners may flag this version against CVEs found in later commercial "LTS" releases, LimeSurvey audits these against its specific configuration.

### CVE Risk Assessment
| CVE | Applicability | Justification |
| :--- | :--- | :--- |
| CVE-2024-43407 | No | GeSHi plugin is not bundled. |
| CVE-2024-37888 | No | `openlink` plugin is not used. |
| CVE-2024-43411 | No | `versionCheck` is explicitly disabled. |
| CVE-2024-24815 | No | Server-side `HTMLPurifier` acts as the primary boundary. |

Sources: [SECURITY.md:50-63](SECURITY.md#L50-L63)

## Summary
LimeSurvey integrates security at both the architectural level (server-side sanitization, JWT auth) and the feature level (IP anonymization). By maintaining a clear trust boundary for Superadmins and enforcing strict purification for standard input, the project mitigates common web vulnerabilities like XSS while facilitating compliance with data privacy regulations.

Sources: [SECURITY.md](SECURITY.md), [editor/README.md](editor/README.md)
