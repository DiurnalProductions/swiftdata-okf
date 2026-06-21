---
id: swiftdata.query_macro
type: concept
title: "@Query"
description: Declarative SwiftUI property wrapper that fetches and observes model data.
tags: [swiftdata, queries, swiftui]
prerequisites:
  - swiftdata.fetch_descriptors
  - swiftui.state
related:
  - swiftdata.reactive_updates
  - swiftdata.query_driven_views
  - swiftdata.filtering
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

`@Query` binds a SwiftUI view to a live fetch from the environment's `ModelContext`. When the underlying data changes, the view refreshes automatically—SwiftData's primary reactive integration point.

## Mental model

`@Query` is declarative fetch + subscription. You specify sort and filter; SwiftUI re-runs the fetch when the context publishes changes. The returned collection is read-only through the wrapper—mutate objects via `modelContext`, not by editing the query array directly.

Think of `@Query` as a lens into the object graph, not a separate data source.

## Example

```swift
struct TripListView: View {
    @Query(sort: \Trip.name) private var trips: [Trip]

    var body: some View {
        List(trips) { trip in
            Text(trip.name)
        }
    }
}
```

## Common mistakes

- Treating `@Query` results as independent copies safe to mutate offline from the context.
- Creating expensive predicates that re-fetch on every body evaluation without caching needs.
- Using `@Query` in non-view types where `FetchDescriptor` is appropriate.

## Related concepts

- [Reactive Updates](/concepts/reactive_updates.md)
- [Query-Driven Views](/concepts/query_driven_views.md)
- [Filtering](/concepts/filtering.md)
