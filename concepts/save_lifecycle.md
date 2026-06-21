---
id: swiftdata.save_lifecycle
type: concept
title: Save Lifecycle
description: When context changes become durable and how save interacts with the UI.
tags: [swiftdata, save, lifecycle]
prerequisites:
  - swiftdata.model_context
related:
  - swiftdata.save_semantics
  - swiftdata.reactive_updates
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

Saving flushes pending inserts, updates, and deletes from a `ModelContext` to the store. SwiftUI may autosave in some configurations, but understanding explicit `save()` remains essential for error handling and batching.

## Mental model

Between saves, the context holds a dirty graph. `save()` is the commit boundary—failures leave the context dirty so you can retry or roll back. Coordinate saves with user actions (Done button) or scene phase changes, not after every keystroke unless necessary.

Failed saves do not automatically revert in-memory objects; handle errors explicitly.

## Example

```swift
do {
    try context.save()
} catch {
    // Present error; context still has unsaved changes
}
```

## Common mistakes

- Calling `save()` on every property change causing I/O churn.
- Ignoring save errors in production.
- Assuming child contexts auto-merge to parent without synchronization.

## Related concepts

- [Save Semantics](/concepts/save_semantics.md)
- [Reactive Updates](/concepts/reactive_updates.md)
- [ModelContext](/concepts/model_context.md)
