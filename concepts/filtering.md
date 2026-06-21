---
id: swiftdata.filtering
type: concept
title: Filtering
description: Selecting subsets of the object graph with predicates.
tags: [swiftdata, queries, predicates]
prerequisites:
  - swiftdata.fetch_descriptors
related:
  - swiftdata.sorting
  - swiftdata.query_macro
  - swiftdata.fetch_efficiency
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Filtering** narrows fetches using `#Predicate` macros compatible with SwiftData's query engine. Predicates express conditions on stored properties to limit materialized objects.

## Mental model

Predicates push selection into the store layer when possible—better than fetching all trips and filtering in Swift. They work with `FetchDescriptor` and `@Query` initializers. Keep predicates focused on persisted fields; transient properties are not queryable.

Dynamic UI filters should update query configuration or swap descriptor predicates deliberately.

## Example

```swift
@Query(filter: #Predicate<Trip> { $0.name.starts(with: "A") })
private var trips: [Trip]
```

## Common mistakes

- Filtering on relationships without considering fetch cost.
- Using unsupported Swift expressions inside `#Predicate`.
- Client-side filtering of large `@Query` results instead of predicate pushdown.

## Related concepts

- [Sorting](/concepts/sorting.md)
- [@Query](/concepts/query_macro.md)
- [Fetch Efficiency](/concepts/fetch_efficiency.md)
