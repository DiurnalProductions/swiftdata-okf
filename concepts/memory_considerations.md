---
id: swiftdata.memory_considerations
type: concept
title: Memory Considerations
description: Keeping large object graphs and contexts within reasonable memory bounds.
tags: [swiftdata, performance, memory]
prerequisites:
  - swiftdata.lazy_loading
related:
  - swiftdata.relationship_costs
  - swiftdata.fetch_efficiency
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Memory considerations** arise because `ModelContext` retains registered objects and faulted relationships. Unbounded fetches and eager relationship traversal can grow the working set until performance degrades.

## Mental model

The context is an object cache. Everything inserted or fetched may stay alive until released. Batch processing should use limited fetch descriptors, periodic context reset, or background contexts discarded after import. Store large media outside the graph when possible—use paths or external storage references.

Transient properties help avoid persisting bulky derived data.

## Example

```swift
var descriptor = FetchDescriptor<Trip>()
descriptor.fetchLimit = 50
let page = try context.fetch(descriptor)
```

## Common mistakes

- Fetching entire tables into lists that paginate slowly.
- Keeping deleted contexts' objects referenced in closures.
- Storing large `Data` blobs on frequently fetched models.

## Related concepts

- [Relationship Costs](/concepts/relationship_costs.md)
- [Fetch Efficiency](/concepts/fetch_efficiency.md)
- [Transient Properties](/concepts/transient_properties.md)
