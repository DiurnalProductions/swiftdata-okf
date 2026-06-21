---
id: swiftdata.fetch_efficiency
type: concept
title: Fetch Efficiency
description: Patterns for minimizing store access and object materialization.
tags: [swiftdata, performance, queries]
prerequisites:
  - swiftdata.fetch_descriptors
  - swiftdata.relationship_costs
related:
  - swiftdata.filtering
  - swiftdata.memory_considerations
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Fetch efficiency** means requesting only the objects and properties needed for the current task—using predicates, limits, targeted descriptors, and avoiding redundant refetches.

## Mental model

Push work to the store with `#Predicate` and `fetchLimit`. Fetch by identity when opening detail screens instead of scanning entire tables. Background imports batch inserts with intermittent saves. Measure with Instruments if lists stutter.

Efficient fetching respects the object graph model—you still navigate relationships, but deliberately.

## Example

```swift
var descriptor = FetchDescriptor<BucketListItem>(
    predicate: #Predicate { $0.trip?.name == "Japan" },
    sortBy: [SortDescriptor(\.title)]
)
descriptor.fetchLimit = 100
```

## Common mistakes

- Using `@Query` without filters for massive datasets.
- Repeated identical fetches in hot code paths.
- Client-side aggregation over unbounded fetches.

## Related concepts

- [Filtering](/concepts/filtering.md)
- [Memory Considerations](/concepts/memory_considerations.md)
- [Background Operations](/concepts/background_operations.md)
