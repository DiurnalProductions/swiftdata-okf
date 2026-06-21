---
id: swiftdata.persistence_lifecycle
type: concept
title: Persistence Lifecycle
description: Stages persisted objects pass through from creation to deletion.
tags: [swiftdata, lifecycle, fundamentals]
prerequisites:
  - swiftdata.object_graphs
  - swiftdata.identity_vs_values
  - swiftdata.persistence_layer
related:
  - swiftdata.insertion
  - swiftdata.deletion
  - swiftdata.save_lifecycle
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

Objects are **created** in a context, **tracked** while mutated, **saved** to become durable, **fetched** on subsequent launches, and **deleted** when no longer needed. Until saved, changes may be lost if the context is discarded.

## Mental model

Lifecycle states: *transient in memory* (inserted but unsaved) → *persistent* (committed) → *updated* (dirty tracked changes) → *deleted* (pending removal until save). Relationship objects participate in the same lifecycle; cascade rules determine whether children die with parents.

Understanding lifecycle prevents bugs like editing a fetched object in the wrong context or deleting without saving.

## Example

```swift
let item = BucketListItem(title: "Shibuya")
context.insert(item)           // tracked, not yet durable
try context.save()             // now persistent
item.title = "Shibuya Crossing"
try context.save()             // update persisted
context.delete(item)
try context.save()             // removal durable
```

## Common mistakes

- Inserting the same logical entity repeatedly across launches.
- Deleting parent objects without understanding cascade impact on children.
- Assuming relationship objects persist automatically without insert or inverse wiring.

## Related concepts

- [Insertion](/concepts/insertion.md)
- [Deletion](/concepts/deletion.md)
- [Save Lifecycle](/concepts/save_lifecycle.md)
