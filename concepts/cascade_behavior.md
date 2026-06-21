---
id: swiftdata.cascade_behavior
type: concept
title: Cascade Behavior
description: Delete rules that govern what happens to related objects when a parent is removed.
tags: [swiftdata, relationships, deletion]
prerequisites:
  - swiftdata.one_to_one
  - swiftdata.one_to_many
  - swiftdata.inverse_relationships
related:
  - swiftdata.deletion
  - swiftdata.persistence_lifecycle
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Cascade behavior** (`deleteRule`) defines whether deleting a parent nullifies, removes, or denies deletion of related objects. Rules include `.cascade`, `.nullify`, `.deny`, and `.noAction`.

## Mental model

Delete rules express ownership in the graph. `.cascade` means children die with the parent—appropriate for owned detail rows. `.nullify` clears the inverse link but keeps children alive. `.deny` prevents deleting a parent while children exist.

Rules apply at save time when deletes propagate through the context.

## Example

```swift
@Relationship(deleteRule: .cascade, inverse: \BucketListItem.trip)
var items: [BucketListItem] = []
```

## Common mistakes

- Cascading many-to-many links and deleting shared objects unintentionally.
- Using `.nullify` when orphaned children violate domain rules.
- Ignoring delete rules during in-memory-only deletes before save.

## Related concepts

- [Deletion](/concepts/deletion.md)
- [Persistence Lifecycle](/concepts/persistence_lifecycle.md)
- [One-to-Many](/concepts/one_to_many.md)
