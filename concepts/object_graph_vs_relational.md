---
id: swiftdata.object_graph_vs_relational
type: concept
title: Object Graph vs Relational Thinking
description: Why SwiftData favors navigable object graphs over table-oriented mental models.
tags: [swiftdata, comparison, mental-model]
prerequisites:
  - swiftdata.object_graphs
related:
  - swiftdata.swiftdata_vs_core_data
  - swiftdata.persistence_boundaries
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Relational thinking** organizes data as tables, joins, and keys. **Object graph thinking** organizes data as instances linked by references you traverse in code. SwiftData is designed for the latter—even though SQLite may store it relationally underneath.

## Mental model

In a graph mindset, you ask "starting from this trip, what items exist?" not "SELECT * FROM items WHERE trip_id = ?". Predicates filter objects; relationships navigate edges. Identity replaces manual join keys in application code.

SQL-first thinking leads to anemic models and redundant ID plumbing SwiftData already handles.

## Example

```swift
// Graph navigation
for item in trip.items {
    print(item.title)
}

// Relational anti-pattern in SwiftData-heavy code
// let tripId = trip.id; fetch items where foreignKey == tripId
```

## Common mistakes

- Duplicating foreign key fields when relationships already exist.
- Normalizing into many tiny models mirroring SQL schemas unnecessarily.
- Writing aggregation in Swift that belongs in fetch predicates.

## Related concepts

- [Object Graphs](/concepts/object_graphs.md)
- [SwiftData vs Core Data](/concepts/swiftdata_vs_core_data.md)
- [Persistence Boundaries](/concepts/persistence_boundaries.md)
