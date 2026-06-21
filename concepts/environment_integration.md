---
id: swiftdata.environment_integration
type: concept
title: Environment Integration
description: Connecting ModelContainer and ModelContext to the SwiftUI environment.
tags: [swiftdata, swiftui, environment]
prerequisites:
  - swiftdata.model_context
  - swiftui.environment
related:
  - swiftdata.environment_propagation
  - swiftdata.query_macro
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

SwiftUI receives SwiftData through `.modelContainer` and propagates `\.modelContext` automatically. Views use `@Environment(\.modelContext)` and `@Query` without manual context plumbing in most apps.

## Mental model

Attach the container at the `App` or scene root. Child views inherit context and can issue queries. This mirrors SwiftUI's environment pattern—persistence becomes ambient capability, not a global singleton.

Feature modules can receive a container via injection while still using environment for context in views.

## Example

```swift
@main
struct TravelApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: Trip.self)
    }
}
```

## Common mistakes

- Instantiating containers in previews without in-memory configuration.
- Multiple competing `.modelContainer` modifiers in one hierarchy.
- Expecting `@Query` to work without a container in the environment.

## Related concepts

- [Environment Propagation](/concepts/environment_propagation.md)
- [@Query](/concepts/query_macro.md)
- [ModelContainer](/concepts/model_container.md)
