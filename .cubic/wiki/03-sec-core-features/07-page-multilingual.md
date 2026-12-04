---
title: "Multilingual Support & Localization"
wiki_page_id: "page-multilingual"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/controllers/admin/QuickTranslationController.php](application/controllers/admin/QuickTranslationController.php)
- [application/models/services/TranslationMoToJson.php](application/models/services/TranslationMoToJson.php)
- [editor/src/i18n/CustomI18nBackend.js](editor/src/i18n/CustomI18nBackend.js)
- [editor/README.md](editor/README.md)
- [assets/packages/ckeditor/lang/en.js](assets/packages/ckeditor/lang/en.js)
</details>

# Multilingual Support & Localization

Multilingual support and localization allow LimeSurvey to serve users in various languages across both administration and survey-taking interfaces. The system manages translations for survey content, interface strings, and external library components. It uses a hybrid approach involving Gettext files for the backend and JSON-based structures for frontend React components.

Sources: [editor/README.md](editor/README.md), [application/models/services/TranslationMoToJson.php:1-10](application/models/services/TranslationMoToJson.php#L1-L10)

## Translation Architecture

The localization system bridges PHP-based backend translations with JavaScript-based frontend components. The backend primary uses `.mo` (Machine Object) files, which the system converts to JSON to provide reactive translations for the Single Page Application (SPA) editor.

### Localization Flow Diagram
This diagram illustrates how translation data moves from source files to the user interface.

```mermaid
flowchart TD
    A[Gettext .mo Files] --> B[TranslationMoToJson Service]
    B --> C[JSON Translation Data]
    C --> D[CustomI18nBackend]
    D --> E[i18next Instance]
    E --> F[React Editor UI]
    G[Survey Database] --> H[QuickTranslationController]
    H --> I[Localized Survey Content]
```

Sources: [application/models/services/TranslationMoToJson.php:15-45](application/models/services/TranslationMoToJson.php#L15-L45), [editor/src/i18n/CustomI18nBackend.js:10-30](editor/src/i18n/CustomI18nBackend.js#L10-L30)

## Backend Translation Management

The backend handles the storage and retrieval of localized survey content through the `QuickTranslationController`. This controller allows administrators to manage multiple languages for a single survey simultaneously.

### Quick Translation Controller
The `QuickTranslationController` provides endpoints for fetching survey data in different languages and saving updates to those translations.

*  **Data Fetching**: The `actionGetSurveyData` method retrieves question, group, and answer text for specified languages.
*  **Saving**: The `actionSave` method persists updated translations back to the survey database.

Sources: [application/controllers/admin/QuickTranslationController.php:38-120](application/controllers/admin/QuickTranslationController.php#L38-L120)

### Gettext to JSON Conversion
The `TranslationMoToJson` class handles the technical conversion of standard Gettext binary files into a format readable by JavaScript. It uses the `Gettext_PHP` library to parse entries and generates a structured JSON object.

Sources: [application/models/services/TranslationMoToJson.php:20-80](application/models/services/TranslationMoToJson.php#L20-L80)

## Frontend Localization Strategy

The React-based editor uses `i18next` for internationalization. A custom backend, `CustomI18nBackend`, manages the loading and caching of these strings.

### Custom i18n Backend
The `CustomI18nBackend` class implements the loading logic for the frontend.

1.  **Read Operation**: It attempts to load namespaces from the server.
2.  **Missing Key Reporting**: In development mode, the `create` method reports missing translation keys to the server to assist developers in identifying untranslated strings.
3.  **Caching**: It works with a chained LocalStorage backend to minimize network requests.

Sources: [editor/src/i18n/CustomI18nBackend.js:15-55](editor/src/i18n/CustomI18nBackend.js#L15-L55), [editor/README.md](editor/README.md)

### Localization Components Table

| Component | Responsibility | Relevant Files |
| :--- | :--- | :--- |
| `TranslationMoToJson` | Converts backend `.mo` files to JSON format. | `TranslationMoToJson.php` |
| `CustomI18nBackend` | Fetches and manages JSON translations in the React SPA. | `CustomI18nBackend.js` |
| `I18Provider` | React provider that initializes `i18next` and manages language state. | `editor/README.md` |
| `QuickTranslationController` | Admin interface for managing survey-specific translations. | `QuickTranslationController.php` |

Sources: [editor/README.md](editor/README.md), [editor/src/i18n/CustomI18nBackend.js](editor/src/i18n/CustomI18nBackend.js), [application/models/services/TranslationMoToJson.php](application/models/services/TranslationMoToJson.php)

## Library and Asset Localization

LimeSurvey localizes third-party assets, such as CKEditor, by including language-specific definition files. These files map internal keys to translated strings for UI elements like buttons, dialogs, and tooltips.

### CKEditor Language Definition
Language files for assets follow a specific structure where strings are assigned to a language code key within a global object.

```javascript
// Example from assets/packages/ckeditor/lang/en.js
CKEDITOR.lang['en']={
    "application":"Rich Text Editor",
    "common":{
        "url":"URL",
        "protocol":"Protocol",
        "ok":"OK",
        "cancel":"Cancel"
    }
};
```

Sources: [assets/packages/ckeditor/lang/en.js:1-30](assets/packages/ckeditor/lang/en.js#L1-L30)

## Summary of Translation Processes

1.  **Survey Localization**: Managed via `QuickTranslationController` for database-stored content.
2.  **App UI Localization**: Backend strings are translated via Gettext, converted by `TranslationMoToJson`, and consumed by the React `I18Provider`.
3.  **Language Detection**: The system reads the user's preferred language from their profile via `UserService.getUserDetail`.
4.  **Language Fallbacks**: The frontend architecture defaults to English if a specific translation key is missing in the target language.

Sources: [editor/README.md](editor/README.md), [editor/src/i18n/CustomI18nBackend.js:40-60](editor/src/i18n/CustomI18nBackend.js#L40-L60)
