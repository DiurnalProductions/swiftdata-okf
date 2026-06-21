---
id: swiftdata.relationship_costs
type: concept
title: Relationship Costs
description: Memory and I/O impact of traversing and maintaining relationship edges.
tags: [swiftdata, performance, relationships]
prerequisites:
  - swiftdata.one_to_many
  - swiftdata.lazy_loading
related:
  - swiftdata.memory_considerations
  - swiftdata.fetch_efficiency
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Relationship costs** accumulate when large graphs fault into memory, inverses synchronize, and deletes cascade. Each edge has lifecycle and storage overhead beyond the parent object.

## Mental model

Relationships are convenient navigation but not free. Many-to-many tags on thousands of articles create dense graphs. Cascade deletes walk subtrees. Profile memory by counting objects materialized in the context, not just top-level fetch rows.

Sometimes denormalized stored fields beat deep walks for read-heavy UI.

## Example

```swift
// Expensive: every trip loads all items eagerly when accessed
for trip in trips {
    print(trip.items.map(\.title))
}
```

## Common mistakes

- Modeling everything as deep object graphs when flat queries suffice.
- Loading full relationship collections for badge counts only.
- Ignoring cascade delete costs on large trees.

## Related concepts

- [Memory Considerations](/concepts/memory_considerations.md)
- [Fetch Efficiency](/concepts/fetch_efficiency.md)
- [Lazy Loading](/concepts/lazy_loading.md)
