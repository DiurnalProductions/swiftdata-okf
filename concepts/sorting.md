---
id: swiftdata.sorting
type: concept
title: Sorting
description: Ordering fetch and query results with sort descriptors.
tags: [swiftdata, queries]
prerequisites:
  - swiftdata.fetch_descriptors
related:
  - swiftdata.filtering
  - swiftdata.query_macro
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Sorting** orders fetched objects using `SortDescriptor` key paths. Apply sort order in `FetchDescriptor` or `@Query` to control list presentation and stable iteration.

## Mental model

Sort descriptors map to store-level ordering when supported. Multi-level sorts chain descriptors—primary by date, secondary by name. Sorting affects which objects appear in `@Query` collections but does not change identity or relationships.

For user-toggleable sort, drive `@Query` with dynamic sort parameters or maintain separate queries.

## Example

```swift
@Query(sort: \Trip.name, order: .forward)
private var trips: [Trip]

// Multiple sorts
@Query(sort: [SortDescriptor(\Trip.startDate, order: .reverse)])
private var recentTrips: [Trip]
```

## Common mistakes

- Sorting large datasets in Swift after an unbounded fetch.
- Sorting on transient or computed properties not backed by storage.
- Assuming default sort order when none is specified.

## Related concepts

- [Filtering](/concepts/filtering.md)
- [@Query](/concepts/query_macro.md)
- [Fetch Descriptors](/concepts/fetch_descriptors.md)
