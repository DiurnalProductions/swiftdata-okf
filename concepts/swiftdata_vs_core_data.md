---
id: swiftdata.swiftdata_vs_core_data
type: concept
title: SwiftData vs Core Data
description: Conceptual differences between SwiftData and Core Data persistence models.
tags: [swiftdata, comparison, core-data]
prerequisites:
  - swiftdata.object_graphs
  - swiftdata.persistence_layer
related:
  - swiftdata.object_graph_vs_relational
  - swiftdata.persistence_boundaries
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

SwiftData and Core Data both persist object graphs, but SwiftData uses Swift macros, native Swift types, and deep SwiftUI integration. Core Data remains mature for advanced stack customization; SwiftData prioritizes Swift-native ergonomics on Apple platforms.

## Mental model

SwiftData is not "Core Data with nicer syntax." It is a modern layer with `@Model`, `#Predicate`, and `ModelContainer` designed for SwiftUI-first apps. Core Data's `NSManagedObject` and `.xcdatamodeld` give finer control some enterprises still need. Both think in object graphs under the hood.

Choose SwiftData for new SwiftUI projects; plan explicit migration when coexisting with Core Data stores.

## Example

```swift
// SwiftData: macro-defined model
@Model final class Item { var name: String }

// Core Data: NSManagedObject subclass + model file
// (separate Core Data knowledge pack)
```

## Common mistakes

- Assuming API parity and porting Core Data patterns literally.
- Mixing stacks in one store without a migration strategy.
- Dismissing SwiftData as immature without evaluating app requirements.

## Related concepts

- [Object Graph vs Relational Thinking](/concepts/object_graph_vs_relational.md)
- [Persistence Boundaries](/concepts/persistence_boundaries.md)
- [Persistence Layer](/concepts/persistence_layer.md)
