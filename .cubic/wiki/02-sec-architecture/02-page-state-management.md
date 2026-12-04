---
title: "Frontend State Management (React Query)"
wiki_page_id: "page-state-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [editor/README.md](editor/README.md)
- [editor/src/queryClient.js](editor/src/queryClient.js)
- [editor/src/App.js](editor/src/App.js)
- [editor/src/hooks/useGlobalStates.js](editor/src/hooks/useGlobalStates.js)
- [editor/src/helpers/constants/constants.js](editor/src/helpers/constants/constants.js) (Referenced via constants usage in query hooks)
</details>

# Frontend State Management (React Query)

The LimeSurvey Editor implements **TanStack React Query v5** as a universal state store. The application avoids using Redux, Zustand, or React Context for shared state. Instead, it stores both server-side data and transient UI state within the React Query cache. This approach turns the cache into a reactive key-value store where components subscribe to specific keys for automatic re-renders.

Sources: [editor/README.md:44-48](editor/README.md#L44-L48), [editor/README.md:144-150](editor/README.md#L144-L150)

## Universal Store Architecture

The state management architecture classifies data into two categories: **Server State** and **Client/UI State**. Both reside in the same cache but use different access patterns.

### State Patterns

1.  **Server State**: Manages data originating from the REST v2 API, such as survey details. This state uses standard `useQuery` hooks with fetch functions.
2.  **Client / UI State**: Manages transient browser state like the focused element, operation buffer, and authentication tokens. This is managed via the `useAppState` hook, which wraps `useQuery` with infinite stale time and direct cache setters.

Sources: [editor/README.md:152-167](editor/README.md#L152-L167)

```mermaid
flowchart TD
    App[React Application] --> Hooks[Custom Hooks Layer]
    Hooks --> UseAppState[useAppState Hook]
    Hooks --> UseQuery[useQuery Hook]
    UseAppState --> Cache[(React Query Cache)]
    UseQuery --> Cache
    Cache -.-> Persistence[localStorage Persistence]
    API[(LimeSurvey API)] <--> UseQuery
```

The diagram shows the single-store architecture where all data flows through React Query hooks into a unified cache.

Sources: [editor/README.md:144-150](editor/README.md#L144-L150), [editor/src/queryClient.js:32-35](editor/src/queryClient.js#L32-L35)

## Query Client Configuration

The `queryClient.js` file configures the behavior of the state store. It prioritizes cache stability to prevent unexpected data overwrites during survey editing.

### Default Options
*  **staleTime**: Set to `Infinity`. Data remains fresh indefinitely unless manually invalidated.
*  **gcTime / cacheTime**: Set to 30 days (1000 * 60 * 60 * 24 * 30).
*  **refetchOnWindowFocus**: Enabled to keep the editor in sync when switching browser tabs.

### Persistence and Cache Busting
The application persists the cache to `localStorage` using `createSyncStoragePersister`. To prevent version conflicts, the system uses a **Cache Buster** string combined from the release version and the commit hash. If the release version changes, the existing `localStorage` cache is discarded.

Sources: [editor/src/queryClient.js:8-40](editor/src/queryClient.js#L8-L40), [editor/README.md:169-176](editor/README.md#L169-L176)

| Setting | Value | Description |
| :--- | :--- | :--- |
| `staleTime` | `Infinity` | Data is never stale by default. |
| `persist` | `meta.persist: true` | Only specific queries are saved to localStorage. |
| `buster` | Release + Commit Hash | Triggers cache clearance on new deployments. |

Sources: [editor/src/queryClient.js:8-25](editor/src/queryClient.js#L8-L25), [editor/README.md:169-176](editor/README.md#L169-L176)

## Global State Keys (STATES)

State entries are identified by unique keys defined in `src/helpers/constants/constants.js`. Components must never use hard-coded strings to access the cache.

| Key Name | Data Contained |
| :--- | :--- |
| `STATES.SURVEY` | Complete survey data object from the API. |
| `STATES.BUFFER` | Instance of `OperationsBuffer` for unsaved changes. |
| `STATES.AUTH` | JWT tokens and session expiration data. |
| `STATES.FOCUSED_ENTITY` | The survey element currently active in the UI. |
| `STATES.ERRORS` | Map of validation and API errors per entity. |

Sources: [editor/README.md:178-198](editor/README.md#L178-L198)

## Accessing Global State

The system provides specialized hooks to interact with the cache without direct boilerplate.

### useGlobalStates
The `useGlobalStates` hook provides a read-only snapshot of the entire cache. It consumes the `operationsBuffer` and `surveyHash` to return a flat object containing all major state slices.

```javascript
// Example usage in useGlobalStates.js
const buffer = queryClient.getQueryData(['appState', STATES.BUFFER]);
const auth = queryClient.getQueryData(['appState', STATES.AUTH]);
const errors = queryClient.getQueryData(['appState', STATES.ERRORS]);
```

Sources: [editor/src/hooks/useGlobalStates.js:15-35](editor/src/hooks/useGlobalStates.js#L15-L35)

### Application Bootstrap
The `App.js` file initializes the state management system by wrapping the component tree in the `PersistQueryClientProvider`.

```mermaid
sequenceDiagram
    participant Index as index.js
    participant App as App.js
    participant P as PersistQueryClientProvider
    participant QC as QueryClient
    Index->>App: Render Root
    App->>QC: Initialize QueryClient
    App->>P: Provide Client & Persister
    P->>App: Restore localStorage Cache
    App->>App: Start refetch intervals
```

The diagram illustrates the initialization sequence of the persistence layer during bootstrap.

Sources: [editor/src/App.js:101-115](editor/src/App.js#L101-L115), [editor/README.md:135-142](editor/README.md#L135-L142)

## Conclusion

React Query functions as the central nervous system for the LimeSurvey Editor. By treating UI state as cached data with an infinite shelf life, the application simplifies state logic and provides a robust foundation for the complex operations buffer used in the survey update pipeline.

Sources: [editor/README.md:44-48](editor/README.md#L44-L48), [editor/README.md:144-150](editor/README.md#L144-L150)
