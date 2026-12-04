---
title: "Security, Privacy & GDPR Compliance"
wiki_page_id: "page-security"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [SECURITY.md](SECURITY.md)
- [README.md](README.md)
- [assets/packages/ckeditor/lang/th.js](assets/packages/ckeditor/lang/th.js)
- [assets/packages/ckeditor/lang/ja.js](assets/packages/ckeditor/lang/ja.js)
- [assets/packages/ckeditor/lang/fa.js](assets/packages/ckeditor/lang/fa.js)
</details>

# Security, Privacy & GDPR Compliance

LimeSurvey provides a secure environment for data collection by implementing strict input sanitization, vulnerability management protocols, and privacy-enhancing features. The application ensures GDPR compliance through data anonymization tools, two-factor authentication, and transparent security policies.

Sources: [README.md:32-35](README.md#L32-L35), [SECURITY.md:3-5](SECURITY.md#L3-L5)

## Vulnerability Management and Reporting

LimeSurvey handles security vulnerabilities through a coordinated disclosure process. Users and researchers report suspected issues through specific channels based on the version used.

### Reporting Channels
- **LimeSurvey Cloud and Websites**: Users contact support@limesurvey.org for issues related to the cloud platform or official websites.
- **LimeSurvey Community Edition (CE)**: Users report vulnerabilities via the bug tracker at https://bugs.limesurvey.org, marking the report with a "Security" severity or category.

Sources: [SECURITY.md:7-14](SECURITY.md#L7-L14)

### Incident Response Timeline
The LimeSurvey team acknowledges reports within 48 hours. They perform a triage using CVSS (Common Vulnerability Scoring System) to assess severity. Confirmed high-severity issues typically receive fixes within a few days. The project maintains a 90-day coordinated disclosure window before public release of details.

Sources: [SECURITY.md:21-27](SECURITY.md#L21-L27)

```mermaid
flowchart TD
    A[Vulnerability Discovered] --> B{Version?}
    B -- Cloud/Website --> C[Email Support]
    B -- Community Edition --> D[Bug Tracker Security Category]
    C --> E[Acknowledgement < 48h]
    D --> E
    E --> F[Triage & CVSS Assessment]
    F --> G[Fix Development]
    G --> H[Coordinated Disclosure < 90 Days]
    H --> I[Security Advisory Published]
```

The diagram shows the lifecycle of a security report from discovery to public advisory.
Sources: [SECURITY.md:7-30](SECURITY.md#L7-L30)

## Data Privacy and Input Security

### Server-Side Sanitization
LimeSurvey does not rely on client-side filters for security boundaries. All administrator-authored HTML—including question text, welcome messages, and email templates—passes through a server-side sanitizer. The application uses `HTMLPurifier`, invoked via a Yii model validator, to strip malicious scripts.

Sources: [SECURITY.md:65-72](SECURITY.md#L65-L72)

### Trust Boundaries
The application establishes a deliberate trust boundary for Superadmins. Content authored by a Superadmin is exempt from the `HTMLPurifier` filter. This design reflects the Superadmin's existing unrestricted capabilities within the application. Standard user roles remain subject to mandatory server-side sanitization to prevent stored or reflected XSS.

Sources: [SECURITY.md:72-76](SECURITY.md#L72-L76)

```mermaid
sequenceDiagram
    participant Admin as "Standard Admin"
    participant Super as "Superadmin"
    participant App as "LimeSurvey Server"
    participant HP as "HTMLPurifier (Yii Validator)"
    participant DB as "Database"

    Admin->>App: Save HTML Content
    App->>HP: Validate Input
    HP-->>App: Sanitized HTML
    App->>DB: Store Safe Content

    Super->>App: Save HTML Content
    Note right of App: Bypass Sanitizer (Trust Boundary)
    App->>DB: Store Unrestricted HTML
```

Sanitization logic based on user roles and trust boundaries.
Sources: [SECURITY.md:65-76](SECURITY.md#L65-L76)

## Third-Party Component Security

LimeSurvey monitors bundled dependencies for known vulnerabilities. Each release includes a Software Bill of Materials (SBOM) as part of the ComfortUpdate Extension.

### CKEditor 4 Risk Mitigation
LimeSurvey bundles CKEditor 4.22.1. While automated scanners may flag this version for CVEs fixed in newer LTS (Commercial) releases, LimeSurvey assesses applicability based on internal configuration.

| Vulnerability | Impact | Mitigation in LimeSurvey |
| :--- | :--- | :--- |
| CVE-2024-43407 | XSS via GeSHi library | Code Snippet/GeSHi plugin is not bundled or enabled. |
| CVE-2024-37888 | XSS via javascript: URIs | Only standard link plugin is used; openlink is disabled. |
| CVE-2024-43411 | XSS via version-check | `versionCheck` feature is explicitly disabled. |
| CVE-2024-24815 | ACF Bypass | Blocked by server-side `HTMLPurifier` validation. |

Sources: [SECURITY.md:38-63](SECURITY.md#L38-L63)

## GDPR and Compliance Features

LimeSurvey includes built-in tools to help users meet GDPR requirements. These features focus on data minimization and technical security measures.

- **Data Anonymization**: Tools to remove personally identifiable information from survey responses.
- **IP Address Anonymization**: Services specifically designed to mask respondent IP addresses.
- **Two-Factor Authentication (2FA)**: Strengthens administrative access security.
- **Content Accessibility**: Integration of the A11yFirst editor helps authors create accessible content, supporting legal accessibility requirements (e.g., WCAG 2.0).

Sources: [README.md:32-35](README.md#L32-L35), [assets/packages/ckeditor/lang/th.js:gettingStarted.content](assets/packages/ckeditor/lang/th.js:gettingStarted.content)

### Accessibility Components
The application emphasizes structured content through:
- **Proper Heading Nesting**: Enables navigation for assistive technologies.
- **Alternative Text**: Mandatory prompts for images to assist visually impaired users.
- **Descriptive Links**: Guidelines to avoid ambiguous link text.

Sources: [assets/packages/ckeditor/lang/ja.js:headingHelp.content](assets/packages/ckeditor/lang/ja.js:headingHelp.content), [assets/packages/ckeditor/lang/fa.js:imageHelp.content](assets/packages/ckeditor/lang/fa.js:imageHelp.content)

## Conclusion
LimeSurvey maintains security through a combination of proactive component monitoring, strict server-side validation, and a defined vulnerability disclosure policy. By integrating privacy features like IP anonymization and accessibility tools directly into the core platform, it provides a framework for GDPR-compliant and inclusive data collection.
