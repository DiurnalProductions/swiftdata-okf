---
id: swiftdata.object_graphs
type: concept
title: Object Graphs
description: SwiftData persists interconnected model objects as an object graph, not relational tables.
tags: [swiftdata, object-graph, fundamentals]
prerequisites:
  - swift.classes
related:
  - swiftdata.persistence_layer
  - swiftdata.identity_vs_values
  - swiftdata.object_graph_vs_relational
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

An **object graph** is a network of model instances connected by references. SwiftData tracks this graph in a `ModelContext`, persists it as a whole, and resolves relationships by object identity rather than foreign keys you manage manually.

## Mental model

Picture your app's data as nodes (model objects) and edges (relationship properties). When you insert a `Trip` and attach `BucketListItem` instances, SwiftData sees one connected structure—not three unrelated tables. The context is the live workspace holding this graph; the container is the durable store behind it.

Object graphs favor **navigation**: you follow `trip.bucketList` rather than joining tables. Identity matters: two `Trip` objects with the same title are still distinct instances unless they represent the same persisted identity.

## Example

```swift
@Model
final class Trip {
    var name: String
    @Relationship(deleteRule: .cascade)
    var bucketList: [BucketListItem] = []

    init(name: String) { self.name = name }
}

@Model
final class BucketListItem {
    var title: String
    var trip: Trip?

    init(title: String) { self.title = title }
}
```

Inserting a trip and items into the same `ModelContext` forms a graph SwiftData can save atomically.

## Common mistakes

- Modeling data as flat DTOs and manually syncing IDs like a SQL database.
- Duplicating objects across contexts and expecting them to share identity automatically.
- Treating relationship arrays as value-type copies instead of live object references.

## Related concepts

- [Persistence Layer](/concepts/persistence_layer.md)
- [Identity vs Values](/concepts/identity_vs_values.md)
- [Object Graph vs Relational Thinking](/concepts/object_graph_vs_relational.md)
