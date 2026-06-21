---
id: swiftdata.model_context_ownership
type: concept
title: ModelContext Ownership
description: Rules for which code owns and operates on a given ModelContext.
tags: [swiftdata, concurrency, context]
prerequisites:
  - swiftdata.model_context
related:
  - swiftdata.main_actor_considerations
  - swiftdata.background_operations
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

Each **ModelContext** should have a clear owner—typically the main UI context from SwiftUI's environment or a dedicated background context for heavy work. Objects belong to one context; ownership rules prevent data races and inconsistent graphs.

## Mental model

Ownership = who may insert, mutate, fetch, and save. The UI context owns objects displayed on screen. Background contexts own temporary working sets that merge or discard results. Never assume two contexts share live object instances.

Pass `ModelContainer`, not contexts, across architectural boundaries when possible; create contexts locally from the container.

## Example

```swift
// UI layer: environment context
@Environment(\.modelContext) private var context

// Background: dedicated context
let background = ModelContext(container)
```

## Common mistakes

- Passing `ModelContext` between actors without isolation discipline.
- Using the main context inside long-running tasks.
- Creating unbounded contexts without disposal strategy.

## Related concepts

- [MainActor Considerations](/concepts/main_actor_considerations.md)
- [Background Operations](/concepts/background_operations.md)
- [Synchronization](/concepts/synchronization.md)
