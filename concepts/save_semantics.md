---
id: swiftdata.save_semantics
type: concept
title: Save Semantics
description: Explicit persistence, error handling, and transactional behavior of ModelContext.save().
tags: [swiftdata, crud, save]
prerequisites:
  - swiftdata.insertion
  - swiftdata.updates
  - swiftdata.deletion
  - swiftdata.save_lifecycle
related:
  - swiftdata.synchronization
  - swiftdata.repositories
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

`save()` commits pending changes in a `ModelContext` to the persistent store. Saving is **explicit** in typical usage—SwiftData does not silently persist every property change unless configured to autosave in SwiftUI.

## Mental model

Treat `save()` as a transaction boundary. Inserts, updates, and deletes accumulate in the context until save. Errors mean the store may be unchanged while memory still reflects attempted edits. Rollback strategies are manual—re-fetch or discard the context.

Repositories often centralize save calls to enforce validation and error presentation.

## Example

```swift
func commit() throws {
  try context.save()
}
```

## Common mistakes

- Assuming property changes are immediately durable.
- Swallowing save errors in silent `try?` calls.
- Saving on every keystroke in text fields.

## Related concepts

- [Save Lifecycle](/concepts/save_lifecycle.md)
- [Synchronization](/concepts/synchronization.md)
- [Repositories](/concepts/repositories.md)
