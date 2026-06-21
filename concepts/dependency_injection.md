---
id: swiftdata.dependency_injection
type: concept
title: Dependency Injection
description: Supplying ModelContainer, ModelContext, and repositories to features.
tags: [swiftdata, architecture, di]
prerequisites:
  - swiftdata.repositories
  - swiftdata.model_container
related:
  - swiftdata.mvvm_integration
  - swiftdata.environment_integration
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Dependency injection** passes `ModelContainer`, contexts, or repositories into initializers rather than reaching for globals. SwiftUI environment handles view-layer context; app composition roots wire containers for tests and extensions.

## Mental model

The app creates one `ModelContainer` and registers it with `.modelContainer`. Feature modules receive protocol-typed repositories constructed with a context from that container. Previews inject in-memory configurations. Widgets and extensions may use shared app group containers injected at their entry point.

Injection enables swapping persistence for mocks without changing views.

## Example

```swift
@main
struct TravelApp: App {
    let container: ModelContainer

    init() {
        container = try! ModelContainer(for: Trip.self)
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(\.tripRepository, TripRepository(context: ModelContext(container)))
        }
        .modelContainer(container)
    }
}
```

## Common mistakes

- Singleton `ModelContext` accessed from static properties.
- Hard-coded container creation in every preview and test.
- Injecting concrete SwiftData types where protocols would enable testing.

## Related concepts

- [MVVM Integration](/concepts/mvvm_integration.md)
- [Environment Integration](/concepts/environment_integration.md)
- [Repositories](/concepts/repositories.md)
