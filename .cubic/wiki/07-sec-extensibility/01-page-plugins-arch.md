---
title: "Plugins Architecture"
wiki_page_id: "page-plugins-arch"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [application/core/PluginManager.php](application/core/PluginManager.php)
- [application/libraries/PluginManager/PluginBase.php](application/libraries/PluginManager/PluginBase.php)
- [application/models/Plugin.php](application/models/Plugin.php)
- [assets/packages/ckeditor/plugins/a11yfirsthelp/README.md](assets/packages/ckeditor/plugins/a11yfirsthelp/README.md)
</details>

# Plugins Architecture

LimeSurvey uses a dual-layer plugin architecture to extend core functionality. The backend system facilitates integration with PHP business logic via an event-driven hook system, while the frontend editor provides a slot-based system for injecting React components. This architecture ensures that enterprise-grade features and third-party modifications can be integrated without altering the core codebase.

Sources: [editor/README.md:120-122](editor/README.md#L120-L122), [application/core/PluginManager.php](application/core/PluginManager.php)

## Frontend Plugin Architecture

The React-based editor application implements a lightweight plugin slot system. This system identifies specific insertion points in the UI where external components can be rendered.

### Core Frontend Components

The frontend plugin system relies on four primary structural elements:

1.  **Plugin Registry**: A central map (`pluginRegistry.js`) where external code registers its components.
2.  **Plugin Manager**: A singleton class that reads the registry at construction time and manages plugin retrieval via `getPlugin(slotName)`.
3.  **Plugin Slot**: A React component that acts as a placeholder in the UI. It renders the registered plugin or a defined fallback if no plugin is available for that slot.
4.  **Slots Definition**: A specific enum (`PLUGIN_SLOTS`) that defines valid insertion points across the application.

Sources: [editor/README.md:120-130](editor/README.md#L120-L130)

### Frontend Plugin Flow

This diagram illustrates how a plugin component moves from registration to rendering within the React editor.

```mermaid
flowchart TD
    Registry[pluginRegistry.js] -- "Register Component" --> Manager[PluginManager Singleton]
    UI[UI Component] -- "Requests Slot" --> Slot[PluginSlot.js]
    Slot -- "getPlugin(slotName)" --> Manager
    Manager -- "Returns Component" --> Slot
    Slot -- "Renders" --> FinalUI[Injected Component]
    Slot -- "If Empty" --> Fallback[Fallback Content]
```

The diagram shows the decoupled relationship between the core UI and injected plugins. Sources: [editor/README.md:120-130](editor/README.md#L120-L130)

### Available Frontend Slots

| Slot Name | Description |
| :--- | :--- |
| `TOP_BAR_RIGHT` | Injects components into the right side of the main navigation bar. |
| `SHARING_PANEL_EXTRA_MENU` | Adds custom menu items to the sharing and publication interface. |
| `SURVEY_SETTINGS_BLOCK_TOKENS_BOTTOM` | Extends the survey settings panel near token management. |
| `SHARING_OVERVIEW_BOTTOM_LEFT` | Adds UI elements to the bottom-left of the sharing overview page. |
| `SHARING_OVERVIEW_BOTTOM_RIGHT` | Adds UI elements to the bottom-right of the sharing overview page. |

Sources: [editor/README.md:127-130](editor/README.md#L127-L130)

## Backend Plugin Architecture

The backend architecture is built around the `PluginManager` and `PluginBase` classes. It manages the lifecycle of plugins and dispatches events that plugins can subscribe to.

### Lifecycle Management

Plugins are persisted in the database via the `Plugin` model. The manager handles the transition between states:

*  **Registration**: The system detects the plugin file.
*  **Installation**: The plugin creates necessary database schemas or initial configurations.
*  **Activation**: The plugin is enabled and the `PluginManager` starts routing relevant events to it.
*  **Deactivation/Uninstallation**: The plugin is disabled or removed from the system.

Sources: [application/models/Plugin.php](application/models/Plugin.php), [application/core/PluginManager.php](application/core/PluginManager.php)

### Plugin Development Structure

All backend plugins must extend `PluginBase` and implement required interface methods.

```mermaid
classDiagram
    class iPlugin {
        <<interface>>
        +init()
        +getName()
        +getDescription()
    }
    class PluginBase {
        <<abstract>>
        #storage
        #settings
        +subscribe(eventName)
        +getSettings()
    }
    class ConcretePlugin {
        +init()
        +onSomeEvent(PluginEvent event)
    }
    iPlugin <|.. PluginBase
    PluginBase <|-- ConcretePlugin
    PluginManager --> iPlugin : dispatches to
```

The class hierarchy ensures consistent access to storage and settings for all plugins. Sources: [application/libraries/PluginManager/PluginBase.php](application/libraries/PluginManager/PluginBase.php), [application/core/PluginManager.php](application/core/PluginManager.php)

## External Plugin Integrations

External plugins, such as those for CKEditor, follow their own localized architecture but are integrated into LimeSurvey through defined asset packages. For example, the `A11yFirst` suite uses a proactive validation model to ensure content accessibility during the authoring process.

### Features of Integrated UI Plugins
*  **Proactive Feedback**: Plugins provide real-time validation (e.g., prompting for `alt` text on images).
*  **Toolbar Extension**: Integration involves adding specific menu buttons to existing toolbars.
*  **Context Sensitivity**: Behavior changes based on the cursor position or active UI element.

Sources: [assets/packages/ckeditor/plugins/a11yfirsthelp/README.md](assets/packages/ckeditor/plugins/a11yfirsthelp/README.md)

## Summary

The Plugins Architecture in LimeSurvey provides a flexible environment for extending both the administrative backend and the frontend editor. By utilizing a singleton `PluginManager` in both environments and a formal `PluginBase` for PHP development, the project maintains a separation of concerns that allows for complex third-party integrations while preserving the stability of the core application.
