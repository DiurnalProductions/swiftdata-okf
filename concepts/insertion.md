---
id: swiftdata.insertion
type: concept
title: Insertion
description: Adding new model instances to a ModelContext and object graph.
tags: [swiftdata, crud, insertion]
prerequisites:
  - swiftdata.model_context
related:
  - swiftdata.updates
  - swiftdata.save_semantics
  - swiftdata.persistence_lifecycle
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Insertion** registers a new model instance with a `ModelContext` via `insert(_:)`. Until inserted, objects are ordinary instances; after insertion, changes are tracked and can be persisted on save.

## Mental model

Create the object, wire relationships, then `insert` into the context holding the graph you intend to save. Insert parents and children into the same context. Insertion does not imply durability—`save()` does.

Bulk inserts batch in one save for efficiency.

## Example

```swift
let trip = Trip(name: "Morocco")
let item = BucketListItem(title: "Sahara")
item.trip = trip
context.insert(trip)
context.insert(item)
try context.save()
```

## Common mistakes

- Forgetting to insert related children, leaving orphan transient objects.
- Double-inserting the same instance.
- Inserting into the wrong context from a background task.

## Related concepts

- [Updates](/concepts/updates.md)
- [Save Semantics](/concepts/save_semantics.md)
- [Persistence Lifecycle](/concepts/persistence_lifecycle.md)
