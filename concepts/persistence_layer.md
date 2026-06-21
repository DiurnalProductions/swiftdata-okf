---
id: swiftdata.persistence_layer
type: concept
title: Persistence Layer
description: Where SwiftData fits between your app logic, SwiftUI, and on-disk storage.
tags: [swiftdata, architecture, fundamentals]
prerequisites:
  - swiftdata.object_graphs
related:
  - swiftdata.model_container
  - swiftdata.persistence_boundaries
  - swiftdata.swiftdata_vs_core_data
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

The **persistence layer** is the boundary where in-memory object graphs become durable state. SwiftData provides `ModelContainer` (storage + schema) and `ModelContext` (working set + change tracking) so application code manipulates objects, not SQL.

## Mental model

Your UI and domain logic sit above the context. The context talks to the container's backing store (SQLite under the hood, but you rarely interact with SQL directly). Changes flow downward: mutate objects → context tracks diffs → `save()` commits to disk.

Keep business rules in repositories or view models; let SwiftData handle identity, relationship wiring, and change propagation.

## Example

```swift
let container = try ModelContainer(for: Trip.self, BucketListItem.self)
let context = ModelContext(container)

let trip = Trip(name: "Japan")
context.insert(trip)
try context.save()
```

## Common mistakes

- Leaking fetch predicates and save calls into every SwiftUI view.
- Assuming autosave—SwiftData requires explicit `save()` unless you configure otherwise.
- Bypassing `ModelContext` with raw SQLite for performance and breaking graph consistency.

## Related concepts

- [ModelContainer](/concepts/model_container.md)
- [Persistence Boundaries](/concepts/persistence_boundaries.md)
- [SwiftData vs Core Data](/concepts/swiftdata_vs_core_data.md)
