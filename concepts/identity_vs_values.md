---
id: swiftdata.identity_vs_values
type: concept
title: Identity vs Values
description: Persisted SwiftData objects have stable identity; value semantics do not apply to tracked instances.
tags: [swiftdata, identity, fundamentals]
prerequisites:
  - swiftdata.object_graphs
  - swift.classes
related:
  - swiftdata.model_identity
  - swiftdata.persistence_lifecycle
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Value types** (structs, enums) are copied; **identified objects** in a `ModelContext` are unique entities whose properties can change while identity remains stable. SwiftData relies on reference identity and persistent IDs, not structural equality.

## Mental model

A `Trip` instance in a context is like a row with a soul: you edit `name`, but it is still *that* trip. Relationships hold references to other identified objects, not embedded copies. Comparing two model instances with `==` is usually wrong unless you mean persistent identity.

When you pass a model object between views, you pass a reference to the same tracked instance—mutations are visible everywhere that shares the context.

## Example

```swift
let trip = Trip(name: "Iceland")
context.insert(trip)

trip.name = "Iceland 2026" // same object, updated property
```

## Common mistakes

- Using structs for entities that need relationships and independent lifecycle.
- Expecting `Codable` copy-in/copy-out semantics for `@Model` classes.
- Creating duplicate inserts for logically the same entity instead of fetching by identity.

## Related concepts

- [Model Identity](/concepts/model_identity.md)
- [Persistence Lifecycle](/concepts/persistence_lifecycle.md)
- [Object Graphs](/concepts/object_graphs.md)
