---
id: swiftdata.query_driven_views
type: concept
title: Query-Driven Views
description: Building SwiftUI interfaces primarily powered by @Query fetches.
tags: [swiftdata, swiftui, queries]
prerequisites:
  - swiftdata.query_macro
  - swiftdata.reactive_ui_updates
related:
  - swiftdata.state_interaction
  - swiftdata.filtering
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Query-driven views** use `@Query` as the source of truth for lists, pickers, and dashboards. User actions mutate the context; queries reflect changes reactively.

## Mental model

The view declares *what* objects it needs; SwiftData supplies *which* instances match now. Detail screens may accept a model reference from the list—same identity, same context. Add/delete flows insert or remove objects, not array manipulation on the query result.

This pattern keeps UI synchronized with persistence without manual reload timers.

## Example

```swift
struct ContentView: View {
    @Environment(\.modelContext) private var context
    @Query(sort: \Trip.name) private var trips: [Trip]

    var body: some View {
        List {
            ForEach(trips) { trip in
                NavigationLink(value: trip) {
                    Text(trip.name)
                }
            }
            .onDelete(perform: deleteTrips)
        }
    }

    private func deleteTrips(at offsets: IndexSet) {
        for index in offsets { context.delete(trips[index]) }
    }
}
```

## Common mistakes

- Rebuilding lists from manual `@State` arrays duplicated from queries.
- Navigation without passing stable model identity.
- Filtering in `ForEach` instead of predicate-based `@Query`.

## Related concepts

- [State Interaction](/concepts/state_interaction.md)
- [Filtering](/concepts/filtering.md)
- [@Query](/concepts/query_macro.md)
