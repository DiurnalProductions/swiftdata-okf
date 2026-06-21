---
id: swiftdata.transient_properties
type: concept
title: Transient Properties
description: Non-persisted state on model objects.
tags: [swiftdata, models, properties]
prerequisites:
  - swiftdata.model_macro
  - swiftdata.stored_properties
related:
  - swiftdata.stored_properties
  - swiftdata.memory_considerations
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Transient** properties hold UI-only or derived state that should not be written to disk. Use `@Transient` or computed properties without persistence backing to keep schemas stable.

## Mental model

Transient state resets when objects are re-fetched or contexts recreated. Use it for formatting caches, selection flags, or derived values computable from stored fields. Do not rely on transient data surviving app restarts.

Keeping heavy or session-specific data transient reduces migration surface and store size.

## Example

```swift
@Model
final class TaskItem {
    var title: String
    @Transient var isEditing: Bool = false

    var displayTitle: String { isEditing ? "✎ \(title)" : title }
}
```

## Common mistakes

- Storing business-critical state only in transient properties.
- Using transient fields to avoid schema migrations for data that must persist.
- Caching large derived collections transiently on many objects.

## Related concepts

- [Stored Properties](/concepts/stored_properties.md)
- [Memory Considerations](/concepts/memory_considerations.md)
