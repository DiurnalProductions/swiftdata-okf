---
id: swiftdata.lazy_loading
type: concept
title: Lazy Loading
description: Deferred materialization of relationship data in the object graph.
tags: [swiftdata, performance, relationships]
prerequisites:
  - swiftdata.one_to_many
  - swiftdata.model_context
related:
  - swiftdata.relationship_costs
  - swiftdata.fetch_efficiency
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Lazy loading** means related objects may not be fetched until accessed. Traversing `trip.items` can trigger faulting that loads children from the store into the context.

## Mental model

Fetching a parent does not always load every relationship edge immediately. First access to a relationship property may hit the store. This keeps initial fetches light but makes naive loops over relationships expensive.

Design fetches knowing which edges you will walk soon.

## Example

```swift
let trips = try context.fetch(FetchDescriptor<Trip>())
// items may not be loaded yet
let count = trip.items.count // may fault items into memory
```

## Common mistakes

- Iterating all parents and touching all children in one screen load.
- Assuming `count` is free for large relationships.
- Prefetching nothing when a detail view always needs children.

## Related concepts

- [Relationship Costs](/concepts/relationship_costs.md)
- [Fetch Efficiency](/concepts/fetch_efficiency.md)
- [Memory Considerations](/concepts/memory_considerations.md)
