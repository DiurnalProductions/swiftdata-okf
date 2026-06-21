---
id: swiftdata.state_interaction
type: concept
title: State Interaction
description: Combining @Query, @State, @Bindable, and modelContext in SwiftUI views.
tags: [swiftdata, swiftui, state]
prerequisites:
  - swiftdata.query_driven_views
  - swiftui.state
related:
  - swiftdata.reactive_ui_updates
  - swiftdata.updates
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**State interaction** clarifies which UI state lives in SwiftData models versus ephemeral `@State`, and how `@Bindable` enables two-way editing of persisted objects.

## Mental model

Persist domain state in `@Model` objects; use `@State` for sheet presentation, search text, or selection UI chrome. `@Bindable var trip` projects bindings to model properties that write through to the context. `@Query` supplies collections; do not duplicate them in `@State`.

On dismiss, save the context if edits should be durable immediately.

## Example

```swift
struct Editor: View {
    @Bindable var trip: Trip
    @State private var showingSheet = false

    var body: some View {
        TextField("Name", text: $trip.name)
        Button("Notes") { showingSheet = true }
            .sheet(isPresented: $showingSheet) {
                NotesSheet(trip: trip)
            }
    }
}
```

## Common mistakes

- Mirroring every model field in `@State` at view init.
- Losing edits by discarding context without save.
- Using `@State` for data that should survive view recreation and sync across screens.

## Related concepts

- [Reactive UI Updates](/concepts/reactive_ui_updates.md)
- [Updates](/concepts/updates.md)
- [Query-Driven Views](/concepts/query_driven_views.md)
