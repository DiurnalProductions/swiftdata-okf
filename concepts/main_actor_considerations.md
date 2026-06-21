---
id: swiftdata.main_actor_considerations
type: concept
title: MainActor Considerations
description: Using ModelContext on the main actor for SwiftUI-safe persistence.
tags: [swiftdata, concurrency, mainactor]
prerequisites:
  - swiftdata.model_context_ownership
  - swift.async_await
related:
  - swiftdata.background_operations
  - swiftdata.environment_propagation
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

SwiftUI's environment `ModelContext` is **MainActor**-bound. UI mutations, `@Query`, and view-triggered saves should occur on the main actor to align with SwiftUI's threading model.

## Mental model

The main context is the source of truth for on-screen object graphs. Background work produces results that must hop back to the main actor before touching UI-bound models. Use `await MainActor.run` or `modelContext` only from `@MainActor` types for UI paths.

Async/await does not remove the need for context isolation—it clarifies where hops happen.

## Example

```swift
@MainActor
func renameTrip(_ trip: Trip, to name: String) {
    trip.name = name
    try? context.save()
}
```

## Common mistakes

- Mutating `@Query` models from `Task.detached` without MainActor.
- Blocking the main thread with large synchronous fetches.
- Assuming `@Model` classes are Sendable across actors.

## Related concepts

- [Background Operations](/concepts/background_operations.md)
- [Environment Propagation](/concepts/environment_propagation.md)
- [ModelContext Ownership](/concepts/model_context_ownership.md)
