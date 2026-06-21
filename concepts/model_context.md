---
id: swiftdata.model_context
type: concept
title: ModelContext
description: The active workspace for object graphs, changes, and fetches.
tags: [swiftdata, context, crud]
prerequisites:
  - swiftdata.model_container
related:
  - swiftdata.insertion
  - swiftdata.fetch_descriptors
  - swiftdata.model_context_ownership
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

`ModelContext` tracks inserted, updated, and deleted objects. All CRUD and fetches go through a context. Saving a context persists its pending changes to the container's store.

## Mental model

The context is your undo-aware scratchpad atop the container. Objects belong to exactly one context at a time in typical usage. The context broadcasts changes that `@Query` and other observers react to.

If the container is the database file, the context is the transaction and object cache you work in.

## Example

```swift
@Environment(\.modelContext) private var context

func addTrip() {
    let trip = Trip(name: "Patagonia")
    context.insert(trip)
}
```

## Common mistakes

- Sharing one context across concurrent background and UI work without isolation.
- Fetching in a background context and touching results on the main actor blindly.
- Forgetting that unsaved contexts lose work on termination.

## Related concepts

- [Insertion](/concepts/insertion.md)
- [Fetch Descriptors](/concepts/fetch_descriptors.md)
- [ModelContext Ownership](/concepts/model_context_ownership.md)
