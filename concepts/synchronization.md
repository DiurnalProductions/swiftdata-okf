---
id: swiftdata.synchronization
type: concept
title: Synchronization
description: Merging and reconciling changes across ModelContext instances.
tags: [swiftdata, concurrency, sync]
prerequisites:
  - swiftdata.background_operations
  - swiftdata.save_semantics
related:
  - swiftdata.model_identity
  - swiftdata.reactive_updates
resource: https://developer.apple.com/documentation/swiftdata
timestamp: 2026-01-01
---

## Summary

**Synchronization** keeps multiple contexts viewing the same store consistent after saves. The main UI context must observe background commits—via refetch, merge APIs, or automatic store notifications depending on configuration.

## Mental model

When a background context saves, persistent records update. The main context's in-memory objects may be stale until refreshed. Identity ties records together across contexts—re-fetch by persistent ID or rely on SwiftData's change propagation to update `@Query`.

Design features so the UI context is the final authority for displayed state.

## Example

```swift
try backgroundContext.save()
await MainActor.run {
    // Trigger UI refresh — @Query may update automatically
    try? mainContext.save()
}
```

## Common mistakes

- Assuming automatic cross-context object identity without refetch.
- Editing the same record concurrently in two contexts.
- Ignoring merge conflicts after parallel imports.

## Related concepts

- [Model Identity](/concepts/model_identity.md)
- [Reactive Updates](/concepts/reactive_updates.md)
- [Background Operations](/concepts/background_operations.md)
