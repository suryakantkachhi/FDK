# FDK — Feature Development Kit

A feature is one isolated unit containing its **UI and business rules**, together with the contracts for the outside capabilities it needs. The host app supplies implementations for those contracts and composes the feature into the application.

The feature knows what it needs to accomplish. It does not need to know which networking client, database, or analytics SDK fulfills a dependency.

This repository demonstrates that direction with a Swift package, `SomeFDK`, and a host application, `SomeFDKApp`. The current sample is a small prototype: it loads a user name, displays an editable field, tracks a screen appearance, and navigates to a second internal screen.

## The feature boundary

The intended unit of ownership is the complete feature. Its views, state transitions, validation, and business decisions belong together inside the package. Dependencies describe the capabilities it needs from the outside.

```mermaid
flowchart LR
    subgraph Host["Host app — composition"]
        Wiring["Select and inject implementations"]
        Services["Services and adapters\nNetwork, storage, analytics"]
    end
    subgraph Feature["Feature package boundary"]
        Entry["Public entry point"]
        UI["Feature UI"]
        Rules["Feature behavior and business rules"]
        Contracts["Feature-owned dependency contracts"]
        Entry --> UI
        UI --> Rules
        Rules --> Contracts
    end
    Wiring -->|"launches"| Entry
    Wiring -->|"supplies closures"| Contracts
    Wiring -->|"selects"| Services
```

This is an ownership diagram. In this prototype, behavior lives alongside the SwiftUI view; the boxes do not imply separate targets or existing rule/service classes.

The host can fulfill a capability using a live service, cached data, or a test double while preserving its agreed contract. Those implementations may live in the app or in separate infrastructure packages. The app assembles them.

## How the sample establishes the boundary

| Part | Responsibility | Source |
| --- | --- | --- |
| `SomeFDK` library target | Compile the feature as a module | [Package.swift](SomeFDK/Package.swift) |
| `start(uiState:)` | Expose a public SwiftUI entry point | [Interface.swift](SomeFDK/Sources/SomeFDK/FDK/Interface.swift) |
| `SomeFeatureUIState` | Carry dependency closures, state, and a navigation binding in the prototype | [SomeFeatureView.swift](SomeFDK/Sources/SomeFDK/FDK/SomeFeatureView.swift) |
| `SomeFeatureView` | Render UI, load the user, record errors, track appearance, and initiate navigation | [SomeFeatureView.swift](SomeFDK/Sources/SomeFDK/FDK/SomeFeatureView.swift) |
| `SomeFirstFeatureScreen` | Provide the internal destination screen | [SomeFirstFeatureScreen.swift](SomeFDK/Sources/SomeFDK/FDK/SomeFirstFeatureScreen.swift) |
| `ContentView` / `AppState` | Supply dependencies, hold state and navigation, and launch the feature | [ContentView.swift](SomeFDKApp/SomeFDKApp/ContentView.swift) |

The package has no external package dependencies. The app imports `SomeFDK` and references it locally using `../SomeFDK` in its [Xcode project](SomeFDKApp/SomeFDKApp.xcodeproj/project.pbxproj).

Swift access control reinforces the module boundary: `start` and `SomeFeatureUIState` are public, while the concrete feature views and supporting types are internal. The host receives an opaque `some View` from `start`; it does not construct the internal screens.

## Dependency contracts versus implementations

The current feature declares capabilities using closures:

| Capability | Contract stored by the feature | Host implementation in the sample |
| --- | --- | --- |
| Fetch a user name | `() async throws -> String` | A synchronous closure returning `"Userrr"` |
| Track a screen | Optional `(String, [String: String]) -> Void` | An empty closure |
| Share navigation state | `Binding<NavigationPath>` | A binding to the app's path |

Closures act as dependency contracts here; protocols are another possible representation. The architectural boundary comes from depending on an agreed capability rather than a concrete provider.

```mermaid
flowchart TB
    App["SomeFDKApp"] -->|"imports"| Package["SomeFDK module"]
    App -->|"constructs"| State["Public SomeFeatureUIState"]
    App -->|"calls"| Start["Public start(uiState:)"]
    State -->|"passed as Binding"| Start
    Start --> View["Internal SomeFeatureView"]
    View -->|"invokes supplied capability"| Fetch["fetchUser closure"]
    View -->|"invokes supplied capability"| Track["track closure"]
    View --> Screen["Internal SomeFirstFeatureScreen"]
```

The arrows above show construction and runtime calls. At compile time, the host depends on the package. The package does not import the host app. Invoking an injected closure does not introduce a source dependency on the app that supplied it.

## What happens at runtime

1. The host creates `SomeFeatureUIState` with its navigation binding and dependency closures.
2. It passes a binding to that state into `start(uiState:)`.
3. The feature's `.task` invokes `fetchUser`; success updates the user field and failure records an error.
4. On appearance, the feature invokes the optional `track` closure with the screen name and attributes.
5. A button appends the internal destination to the supplied navigation path.

```mermaid
sequenceDiagram
    participant App as Host app
    participant Feature as SomeFDK feature
    participant Fetch as Injected fetchUser closure
    App->>Feature: start(uiState: binding)
    Note over App,Feature: Host supplies dependencies before use
    Feature->>Fetch: Fetch user name
    Fetch-->>Feature: User name or thrown error
    Feature->>Feature: Update user or error state
    Note over Feature: UI renders feature state
```

The sample's provider immediately returns a string. A network service and analytics SDK are possible implementations, but are not included in this repository.

## Where responsibilities belong

| Inside the feature | Supplied or composed outside the feature |
| --- | --- |
| Screens and presentation behavior | The application's choice of service providers |
| Feature-specific business decisions and validation | HTTP transport, persistence engines, and vendor SDKs |
| When a capability is needed and how its result affects the flow | Adapters translating provider data into the feature's contract |
| Internal state transitions and navigation decisions | App-wide routing and presentation of the feature |

For example, a rule requiring a valid user name before continuing belongs in the feature. Choosing an HTTP endpoint and decoding its transport response belong in the supplied service or adapter. That validation rule is an architectural example, not behavior implemented by the current sample.

An isolated feature still has dependencies. Isolation means its business behavior and UI can be understood and exercised through explicit contracts without requiring knowledge of each provider's implementation.

## Prototype limitations and next steps

The existing code illustrates the boundary, but does not fully encapsulate every part of feature ownership yet:

- **State and dependencies share one container.** `SomeFeatureUIState` combines closures, mutable values, and navigation. A future revision can separate these responsibilities internally while keeping one complete feature package.
- **The host holds feature state and the navigation path.** The feature makes internal navigation decisions, but the storage is supplied by the app. A stricter boundary could keep this state inside the feature and expose inputs and outcome events.
- **The fetch initializer is narrower than the stored contract.** The stored closure is `async throws`, but the public initializer accepts only `@escaping () -> String`. Supporting a real asynchronous, throwing provider requires changing that initializer.
- **The behavior is minimal.** Errors are stored without a visible error/retry UI, and the sample contains no substantial domain rules. The package test is a placeholder.

These are possible refinements, not APIs already present in the repository. The central design stays the same: **keep UI and business rules together as one feature, declare the outside capabilities it needs, and let the app provide their implementations.**

## Explore the sample

Open `SomeFDKApp/SomeFDKApp.xcodeproj` in Xcode and select the `SomeFDKApp` scheme with an installed iOS simulator. The library declares iOS 17 support and Swift tools 6.0; the demo app targets iOS 18.2.

Start with the host's `ContentView`, follow `start(uiState:)` into the package, and then inspect the `task()` and `analytics()` functions to see the dependency boundary in action.
