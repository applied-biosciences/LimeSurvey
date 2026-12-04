---
title: "Plugin Architecture"
wiki_page_id: "page-plugins"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/core/PluginManager.php](application/core/PluginManager.php)
- [application/core/PluginBase.php](application/core/PluginBase.php)
- [application/core/PluginEvent.php](application/core/PluginManager.php)
- [application/views/admin/pluginmanager/overview.php](application/views/admin/pluginmanager/overview.php)
- [editor/README.md](editor/README.md)
</details>

# Plugin Architecture

The Plugin Architecture provides a modular system for extending the core functionality of the application. It enables the decoupling of secondary features from the main codebase by utilizing a centralized manager that dispatches events to registered extensions.

The architecture consists of three primary components: the `PluginManager`, which coordinates extension lifecycle and event dispatching; `PluginBase`, which serves as the foundation for all individual plugins; and `PluginEvent`, which encapsulates the data transferred during an extension point trigger.

Sources: [application/core/PluginManager.php](application/core/PluginManager.php), [application/core/PluginBase.php](application/core/PluginBase.php)

## Core Components

### PluginManager
The `PluginManager` acts as the central registry and controller for all extensions. It initializes active plugins and dispatches events to them when specific execution points are reached in the core system. It maintains a reference to the application object and manages the list of active plugin instances.

Key behaviors:
- Validates plugin compatibility and health status.
- Triggers events across all subscribed plugins.
- Stores instances of active plugins for use throughout the application lifecycle.

Sources: [application/core/PluginManager.php:1-50](application/core/PluginManager.php#L1-L50), [application/views/admin/pluginmanager/overview.php:57-80](application/views/admin/pluginmanager/overview.php#L57-L80)

### PluginBase
`PluginBase` is an abstract class that all plugins must extend. It provides default implementations for plugin metadata, configuration, and event handling. It allows plugins to define their own settings, which can be viewed or modified via the administration interface.

A plugin's metadata typically includes:
- **Name**: The display name of the extension.
- **Description**: A summary of functionality.
- **Version**: Current release identifier.
- **Compatibility**: Indicator of whether the plugin works with the current system version.

Sources: [application/core/PluginBase.php](application/core/PluginBase.php), [application/views/admin/pluginmanager/overview.php:10-55](application/views/admin/pluginmanager/overview.php#L10-L55)

### PluginEvent
`PluginEvent` objects carry state and context during event dispatching. When a core event occurs, the `PluginManager` creates a `PluginEvent` and passes it to each relevant plugin. Plugins can modify the contents of the event to return data back to the core system.

Sources: [application/core/PluginEvent.php](application/core/PluginEvent.php)

## Event Flow and Architecture

The following diagram illustrates the interaction between the Core System, the `PluginManager`, and individual plugins during an event trigger.

```mermaid
sequenceDiagram
    participant Core as Core System
    participant PM as PluginManager
    participant PE as PluginEvent
    participant P as Plugin (PluginBase)

    Core->>PM: dispatchEvent(eventName, data)
    PM->>PE: create(eventName, data)
    loop for each active Plugin
        PM->>P: handleEvent(PE)
        Note right of P: Plugin processes or<br/>modifies event data
        P-->>PM: return modified event
    end
    PM-->>Core: return results from PE
```

The diagram shows how the `PluginManager` iterates through active plugins to process a single event triggered by the core system.

Sources: [application/core/PluginManager.php](application/core/PluginManager.php), [application/core/PluginBase.php](application/core/PluginBase.php)

## Frontend Extension System

The frontend architecture, specifically for the React-based editor, utilizes a specialized "Plugin Slot" system. This allows for the injection of UI components at predefined insertion points without modifying core React components.

| Component | Responsibility |
| :--- | :--- |
| `pluginRegistry.js` | Maps external code to specific plugin implementations. |
| `PluginManager.js` | A singleton that retrieves registered plugins for specific slots. |
| `PluginSlot.js` | A React component that renders either a registered plugin or a fallback UI. |
| `slots.js` | Defines an enum (`PLUGIN_SLOTS`) of available insertion points. |

Defined UI insertion points include:
- `TOP_BAR_RIGHT`
- `SHARING_PANEL_EXTRA_MENU`
- `SURVEY_SETTINGS_BLOCK_TOKENS_BOTTOM`
- `SHARING_OVERVIEW_BOTTOM_LEFT`

Sources: [editor/README.md:120-140](editor/README.md#L120-L140)

## Plugin Management and Status

The system provides a view for administrators to monitor extension health and configuration. Plugins are evaluated based on their compatibility with the core version and their active status.

| Field | Description | Source |
| :--- | :--- | :--- |
| `isCompatible()` | Checks if the plugin is compatible with the current system. | `PluginBase` |
| `getStatus()` | Retrieves the current activation status (Active/Inactive). | `PluginBase` |
| `getHealthStatusText()` | Provides a human-readable string regarding the plugin's operational state. | `PluginBase` |

Sources: [application/views/admin/pluginmanager/overview.php:57-90](application/views/admin/pluginmanager/overview.php#L57-L90), [application/core/PluginBase.php](application/core/PluginBase.php)

## Summary

The Plugin Architecture establishes a robust framework for both backend event handling and frontend UI extensibility. By utilizing `PluginManager` to coordinate between the core system and modular extensions, the application maintains a high degree of flexibility. This design allows developers to add features such as custom question types or third-party integrations while preserving the integrity of the core codebase.
