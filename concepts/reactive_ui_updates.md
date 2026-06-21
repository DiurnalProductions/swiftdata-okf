---
id: swiftdata.reactive_ui_updates
type: concept
title: Reactive UI Updates
description: Automatic SwiftUI refresh when SwiftData models change in the context.
tags: [swiftdata, swiftui, reactivity]
prerequisites:
  - swiftdata.reactive_updates
  - swiftdata.environment_propagation
related:
  - swiftdata.query_driven_views
  - swiftdata.state_interaction
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

SwiftUI views update when SwiftData publishes context changes. `@Query` lists refresh; views holding model references re-render when tracked properties mutate on the main context.

## Mental model

Reactivity bridges the object graph and declarative UI. You edit `trip.name`; `Text(trip.name)` updates without manual reload calls. This works when models belong to the environment context and changes occur on the MainActor.

Reactive updates are not magic across contexts—background saves need synchronization before UI reflects them.

## Example

```swift
struct TripRow: View {
    @Bindable var trip: Trip

    var body: some View {
        TextField("Name", text: $trip.name)
    }
}
```

## Common mistakes

- Copying model fields into `@State` and expecting live sync.
- Disabling updates by breaking identity with duplicate inserts.
- Heavy side effects in `body` triggered by frequent reactive refreshes.

## Related concepts

- [Query-Driven Views](/concepts/query_driven_views.md)
- [State Interaction](/concepts/state_interaction.md)
- [Reactive Updates](/concepts/reactive_updates.md)
