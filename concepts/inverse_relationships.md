---
id: swiftdata.inverse_relationships
type: concept
title: Inverse Relationships
description: Pairing relationship properties so both sides of a link stay consistent.
tags: [swiftdata, relationships]
prerequisites:
  - swiftdata.one_to_many
related:
  - swiftdata.one_to_one
  - swiftdata.many_to_many
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

An **inverse** declares the opposite navigation path in the object graph. When you set `item.trip = trip`, SwiftData can update `trip.items` automatically when inverses are configured.

## Mental model

Inverses are bookkeeping for the graph—SwiftData uses them to maintain referential integrity in memory and on disk. Specify inverses with key paths like `inverse: \BucketListItem.trip`. Both properties must agree on cardinality.

Without inverses, you may update one side while the other shows stale relationships until refetched.

## Example

```swift
@Relationship(deleteRule: .cascade, inverse: \BucketListItem.trip)
var items: [BucketListItem] = []
```

## Common mistakes

- Defining only one side of a bidirectional link.
- Mismatched cardinality (array on one side, scalar on the other incorrectly).
- Circular strong references without understanding retention in the graph.

## Related concepts

- [One-to-One](/concepts/one_to_one.md)
- [Many-to-Many](/concepts/many_to_many.md)
- [Cascade Behavior](/concepts/cascade_behavior.md)
