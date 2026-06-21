---
id: swiftdata.updates
type: concept
title: Updates
description: Mutating tracked properties on persisted model objects.
tags: [swiftdata, crud, updates]
prerequisites:
  - swiftdata.insertion
  - swiftdata.model_context
related:
  - swiftdata.save_semantics
  - swiftdata.reactive_updates
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Updates** modify stored properties on objects already registered in a context. SwiftData tracks property changes automatically; no separate update API is required beyond mutating fields.

## Mental model

Assignment to `trip.name` marks the object dirty. Relationship changes are updates too—reassigning `item.trip` rewires the graph. UI bound via `@Query` may refresh before save because the in-memory graph changed.

Batch property edits, then save once to reduce I/O.

## Example

```swift
trip.name = "Morocco 2026"
trip.items.append(BucketListItem(title: "Marrakesh"))
try context.save()
```

## Common mistakes

- Mutating objects not associated with the active context.
- Expecting cross-context edits to appear without merge or refetch.
- Replacing entire relationship arrays incorrectly, dropping inverse links.

## Related concepts

- [Save Semantics](/concepts/save_semantics.md)
- [Reactive Updates](/concepts/reactive_updates.md)
- [Insertion](/concepts/insertion.md)
