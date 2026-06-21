---
id: swiftdata.environment_propagation
type: concept
title: Environment Propagation
description: How ModelContainer and ModelContext flow through the SwiftUI view hierarchy.
tags: [swiftdata, swiftui, environment]
prerequisites:
  - swiftdata.environment_integration
  - swiftui.environment
related:
  - swiftdata.reactive_ui_updates
  - swiftdata.query_driven_views
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Environment propagation** delivers `ModelContainer` and `ModelContext` to descendant views. Child views read `\.modelContext` and issue `@Query` without explicit parameter passing.

## Mental model

`.modelContainer(for:)` at the root installs storage; SwiftUI injects a context into the environment. Sheets and navigation destinations inherit the same environment unless overridden. Previews and tests can substitute in-memory containers via environment modifiers.

Propagation is downward-only—sibling views do not share custom context overrides unless scoped under the same ancestor.

## Example

```swift
NavigationStack {
    TripListView()
        .navigationDestination(for: Trip.self) { trip in
            TripDetailView(trip: trip) // inherits modelContext
        }
}
```

## Common mistakes

- Missing `.modelContainer` in previews causing empty `@Query` results.
- Overriding environment mid-tree unintentionally with a second container.
- Expecting environment to propagate upward to parents.

## Related concepts

- [Reactive UI Updates](/concepts/reactive_ui_updates.md)
- [Query-Driven Views](/concepts/query_driven_views.md)
- [Environment Integration](/concepts/environment_integration.md)
