---
id: swiftdata.background_operations
type: concept
title: Background Operations
description: Performing persistence work off the main thread with isolated ModelContexts.
tags: [swiftdata, concurrency, background]
prerequisites:
  - swiftdata.model_context_ownership
  - swiftdata.main_actor_considerations
related:
  - swiftdata.synchronization
  - swiftdata.fetch_efficiency
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Background operations** use separate `ModelContext` instances—often created from the same `ModelContainer`—to import, transform, or fetch large datasets without blocking the UI.

## Mental model

Create a background context, perform inserts/fetches/saves on it, then merge results or notify the main context. Background contexts see the same persistent store but maintain their own object graph copies. Long imports batch inserts and save periodically.

Never pass background-context model objects directly to SwiftUI views.

## Example

```swift
func importTrips() async throws {
    let bg = ModelContext(container)
  for row in csvRows {
        bg.insert(Trip(name: row.name))
    }
    try bg.save()
    // Refresh UI context or merge as needed
}
```

## Common mistakes

- Touching UI `@Query` models from background contexts.
- Concurrent writes to multiple contexts without coordination.
- Huge single saves that spike memory and I/O.

## Related concepts

- [Synchronization](/concepts/synchronization.md)
- [Fetch Efficiency](/concepts/fetch_efficiency.md)
- [MainActor Considerations](/concepts/main_actor_considerations.md)
