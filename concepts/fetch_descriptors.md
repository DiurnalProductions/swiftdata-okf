---
id: swiftdata.fetch_descriptors
type: concept
title: Fetch Descriptors
description: Imperative configuration for fetching model objects from a context.
tags: [swiftdata, queries, fetch]
prerequisites:
  - swiftdata.model_context
related:
  - swiftdata.filtering
  - swiftdata.sorting
  - swiftdata.query_macro
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

`FetchDescriptor` describes *what* to fetch: entity type, predicate, sort order, and fetch limits. Use it with `modelContext.fetch(_:)` for imperative data access outside declarative `@Query`.

## Mental model

Descriptors are fetch recipes applied to the context's store. They return live model instances registered in that context—mutations affect the graph and can trigger UI updates if those objects are observed.

Prefer narrow predicates and limits for performance-critical paths.

## Example

```swift
var descriptor = FetchDescriptor<Trip>(
    predicate: #Predicate { $0.name.contains("Japan") },
    sortBy: [SortDescriptor(\.name)]
)
let trips = try context.fetch(descriptor)
```

## Common mistakes

- Fetching entire tables when a count or ID lookup suffices.
- Using descriptors across contexts without re-fetching.
- Building predicates that cannot be translated to efficient store queries.

## Related concepts

- [Filtering](/concepts/filtering.md)
- [Sorting](/concepts/sorting.md)
- [@Query](/concepts/query_macro.md)
