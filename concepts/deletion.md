---
type: Concept
title: Deletion
description: Removing model instances from the context and store.
tags: [swiftdata, crud, deletion]
prerequisites:
  - concepts/model_context
  - concepts/one_to_many
related:
  - concepts/cascade_behavior
  - concepts/save_semantics
resource: "https://developer.apple.com/documentation/swiftdata"
timestamp: 2026-01-01
---

## Summary

**Deletion** removes objects from the active graph via `context.delete(_:)`. Related objects react according to delete rules. Removal becomes durable only after a successful save.

## Mental model

Deleting is a staged operation: the object is marked deleted in the context, relationships update per rules, and `@Query` may reflect the change immediately. If save fails, understand what state the context retains.

Deleting a parent with `.cascade` children removes the whole subtree from the store on save.

## Example

```swift
context.delete(trip)
try context.save()
```

## Common mistakes

- Deleting shared many-to-many partners with cascade enabled.
- Holding references to deleted objects in `@State`.
- Forgetting to save after delete, then being surprised on relaunch.

## Related concepts

- [Cascade Behavior](/concepts/cascade_behavior.md)
- [Save Semantics](/concepts/save_semantics.md)
- [Persistence Lifecycle](/concepts/persistence_lifecycle.md)
