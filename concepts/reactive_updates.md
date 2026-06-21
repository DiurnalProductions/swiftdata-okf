---
id: swiftdata.reactive_updates
type: concept
title: Reactive Updates
description: How SwiftData notifies SwiftUI when the object graph changes.
tags: [swiftdata, queries, swiftui, reactivity]
prerequisites:
  - swiftdata.query_macro
  - swiftdata.model_context
related:
  - swiftdata.reactive_ui_updates
  - swiftdata.save_lifecycle
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

When objects in a `ModelContext` change, SwiftData publishes updates that refresh `@Query` and other observers. Reactivity is context-scoped—views see changes for objects they observe through queries or held references.

## Mental model

Mutations mark objects dirty; after save or context processing, dependent views re-evaluate. This is not Combine manual wiring—it is built into SwiftData + SwiftUI integration. Background contexts do not update UI until merged or refetched on the main context.

Reactivity follows the object graph: changing a related object may invalidate queries that include it via predicates.

## Example

```swift
// Inserting updates the list automatically
context.insert(Trip(name: "New Zealand"))
try context.save()
// TripListView's @Query refreshes
```

## Common mistakes

- Expecting UI updates from a background context without synchronization.
- Holding stale copies of models from a discarded context.
- Bypassing context mutations (e.g., recreating container) and wondering why `@Query` is empty.

## Related concepts

- [Reactive UI Updates](/concepts/reactive_ui_updates.md)
- [Save Lifecycle](/concepts/save_lifecycle.md)
- [@Query](/concepts/query_macro.md)
