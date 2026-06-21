---
id: swiftdata.model_identity
type: concept
title: Model Identity
description: How SwiftData distinguishes and tracks individual model instances.
tags: [swiftdata, identity, models]
prerequisites:
  - swiftdata.identity_vs_values
  - swiftdata.model_macro
related:
  - swiftdata.object_graphs
  - swiftdata.synchronization
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

Each persisted object has a **stable persistent identity** within a store. Identity enables relationships, updates, and deletes to target the correct instance across fetches and app launches.

## Mental model

SwiftData assigns internal identifiers; you typically do not set primary keys manually unless using unique attributes for lookup. Identity is scoped to a store/container—objects fetched into different contexts are distinct managed copies tied to the same persistent record when configured correctly.

Relationship properties store references by identity, not by value equality of fields.

## Example

```swift
let a = Note(title: "A", body: "")
let b = Note(title: "A", body: "")
context.insert(a)
context.insert(b)
// Two distinct identities despite identical field values
```

## Common mistakes

- Using display names or hashes as surrogate keys in app logic.
- Passing model objects across context boundaries without re-fetching or transferring correctly.
- Assuming `Identifiable` conformance alone defines persistence identity.

## Related concepts

- [Identity vs Values](/concepts/identity_vs_values.md)
- [Synchronization](/concepts/synchronization.md)
- [Object Graphs](/concepts/object_graphs.md)
